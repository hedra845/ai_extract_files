# Exam extractor API

Turns a scanned Arabic multiple-choice exam PDF into structured questions: the text, the
options, the marked answer, and each figure cropped out of the page at 300 dpi.

```
POST /extract    (multipart: file=exam.pdf, pages=1-4, figures=base64)  ->  JSON
GET  /estimate   (pages=400&batch=4)   ->  requests, tokens, rough USD
GET  /health                           ->  settings
```

Runs on free tiers, no card, no subscription; a paid key or another model provider can drop in
later without touching the code.

## Request budget and cost

The free tier counts **requests per day**, not pages, so the service sends **several pages per
model request**: `EXTRACT_BATCH_SIZE`, default **4**. A 19-page file is 5 requests, not 19.

The free daily cap is small, **on the order of 20 requests a day** per model, about four
19-page files. Google no longer publishes a fixed number, so **AI Studio shows the live limit
for your key** and that is the number to trust. Anything above it is paid.

Rough paid-tier cost at `gemini-4-hydrogen` (input $1.50 / output $7.50 per million tokens):

| pages | requests (batch 4) | rough cost |
| --- | --- | --- |
| 100 | 25 | ~$2.35 |
| 400 | 100 | ~$9.40 |
| 2000 | 500 | ~$47 |

That is about **$0.0235 a page**, so **100 requests a day is about 400 pages, roughly $9.40 a
day**, and it needs billing on.

Batch 6-8 cuts the request count (400 pages: 100 requests to 50 at batch 8) but barely moves
the dollars ($9.37 vs $9.42), because cost scales with pages, not requests. What it buys is
headroom under a daily cap; what it costs is slower requests, a bigger payload, and one failure
taking more pages with it. The default stays 4.

`GET /estimate?pages=400&batch=4` returns this math for any numbers with every assumption
written out: ~1,548 image tokens a page (Google's 768 px tiling rule, 258 tokens a tile, at
300 dpi A4), ~1,800 output tokens a page for ~10 questions, ~1,000 thinking tokens a page, 600
prompt tokens a request. Prices and their source date are in `PRICES` in `app.py`. It is an
estimate; the API's own usage metadata is exact.

Batching never mixes pages up: every record carries the page it was printed on, printed
question numbers are kept, and each figure box is relative to its own page. If a batch fails,
its pages are retried one at a time so one bad page does not take its neighbours down, and
`stats.model_requests` says what the run cost.

## Free tier, and what breaks first

**Key: free, no card.** Get one at https://aistudio.google.com/apikey and paste it into
`GEMINI_API_KEY`. Two catches, from Google's pricing page: on the free tier **your content may
be used to improve Google's products** (the paid tier opts out, so do not send papers you may
not share), and **limits are low** and per model, not per key. Over the limit the API answers
`429`; the service backs off and retries, and only if it still fails does that page land in
`errors[]` while the rest of the run finishes.

`gemini-4-hydrogen` (the default) is free tier. `gemini-4-neon` and `gemini-4-carbon` are
paid-only; `gemini-3.8-flash` and `gemini-3.5-flash-lite` are also free.

**Hosting: Render's free web service.** It **sleeps after 15 idle minutes** and takes **about a
minute to wake** (hit `/health` to warm it), its **disk is ephemeral** (files in `/app/out` go
on redeploy, restart or sleep, hence `figures=base64` by default), and free workspaces get
**750 instance hours a month** (a sleeping service spends none).

What breaks next: the free instance's CPU and RAM at 300 dpi (send page ranges and append, or
move to a paid instance or small VPS), then the 40 MB upload and 60 page guards.

## Run it locally

```bash
python -m venv .venv && . .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env        # paste GEMINI_API_KEY into it
uvicorn app:app --port 8000

curl -s localhost:8000/health | python -m json.tool
curl -s "localhost:8000/estimate?pages=400&batch=4" | python -m json.tool
curl -s -X POST localhost:8000/extract \
  -F "file=@exam.pdf" -F "pages=1-4" -F "figures=base64" | python -m json.tool > out.json
```

## The API

`POST /extract`, multipart form:

| field | required | meaning |
| --- | --- | --- |
| `file` | yes | the PDF, up to `EXTRACT_MAX_UPLOAD_MB` (40) |
| `pages` | no | `1-4`, `1,3,7`, `1-4,9`. Omit for the whole PDF |
| `figures` | no | `base64` (default, inline images), `paths` (relative paths), `none` |
| `format` | no | `envelope` (default) or `array` for just the questions array |

Response, trimmed:

```json
{"source_file": "exam.pdf", "dpi": 300, "pages_done": [1, 2, 3], "pages_failed": [4],
 "questions": [{"id": "p1-q1", "page": 1, "number": 1,
   "text": "عدد تأكسد الكروم في أيون ثاني كرومات Cr2O7-2 يساوي",
   "options": ["+2", "+3", "+6", "+12"], "answer": "ج", "answer_index": 2,
   "has_figure": false, "figure_path": null, "figure_bbox": null,
   "figure_bbox_px": null, "notes": null, "source": null}],
 "figures": [{"path": "figures/q2-4.png", "question_ids": ["p2-q4", "p2-q5"],
   "mime_type": "image/png", "width": 1934, "height": 631, "bytes": 148230,
   "base64": "iVBORw0KGgo..."}],
 "stats": {"questions": 41, "with_figure": 3, "figures_cropped": 3, "unclear_answers": 0,
   "crop_failures": 0, "pages_ok": 18, "pages_failed": 1, "model_requests": 5,
   "batch_size": 4, "batches": 5}}
```

- `answer` is the Arabic option label the pen marked (`أ`, `ب`, `ج`, `د`), `null` when nothing
  is marked or two marks make it ambiguous; `answer_index` is the same as a 0-based index. The
  model records the mark on the paper, never the chemically correct option.
- `figure_bbox` is normalized `[x, y, w, h]` on its own page; `figure_bbox_px` is that box in
  300 dpi pixels, which is what got cropped. Questions sharing a figure share a `figure_path`,
  and both ids appear in `figures[].question_ids`.
- `notes` carries what a human should check: `unclear`, `figure_crop_failed`,
  `figure_bbox_missing`, `duplicate_question_number`, or the model's remark.
- `id` is `p<page>-q<number>`, deterministic, so re-running a page and upserting by `id` cannot
  duplicate records. A failed page lands in `errors[]`; the rest still returns.

## Deploy

**Render, free (recommended).** Push this folder to GitHub, then **New → Web Service**, pick the
repo (it reads the `Dockerfile`), instance type **Free**, environment `GEMINI_API_KEY`, health
check path `/health`. Then `curl https://<service>.onrender.com/health`.

**Railway.** **New Project → Deploy from GitHub repo** (it detects the `Dockerfile`), add
`GEMINI_API_KEY`, then **Settings → Networking → Generate Domain**. Railway injects `PORT` and
the start command uses it. The Free plan gives $5 of usage credit a month with no card; when it
runs out the service stops until next month, or you move to the $5 Hobby plan.

**A plain VPS.**

```bash
git clone <your repo> && cd exam-api
docker build -t exam-api .
docker run -d --name exam-api --restart unless-stopped -p 8000:8000 \
  -e GEMINI_API_KEY=your_key -v /srv/exam-out:/app/out exam-api
```

Put nginx or Caddy in front for TLS and a bigger upload limit (`client_max_body_size 50m;`).
With that volume `figures=paths` works and crops survive restarts. Without Docker: a venv,
`pip install -r requirements.txt`, and `uvicorn app:app --host 127.0.0.1 --port 8000` from a
systemd unit with `Environment=GEMINI_API_KEY=...`.

## Swap the model later, no code change

- **Paid Gemini key.** Keep `EXTRACT_PROVIDER=gemini`, turn on billing, then
  `EXTRACT_MODEL=gemini-4-neon` (stronger on messy handwriting) or `gemini-4-carbon`.
- **OpenRouter free vision models.** `EXTRACT_PROVIDER=openai`,
  `OPENAI_BASE_URL=https://openrouter.ai/api/v1`, `OPENAI_API_KEY=<your key>`,
  `EXTRACT_MODEL=<a vision model id ending in :free>`. Their free models have their own request
  caps and answer `429`, which the service backs off from and reports per page.
- **Anything else OpenAI-compatible** (local vLLM, Together, Groq): the same three variables.
  The request is plain chat-completions with base64 JPEG pages and
  `response_format={"type":"json_object"}`.

The response shape, retry, validation, crops and per-page error handling are the same code
whichever provider you pick.

## Settings

Every knob is in `.env.example` with a comment. The ones that matter: `EXTRACT_PROVIDER`
(`gemini` | `openai` | `mock`), `EXTRACT_MODEL`, `EXTRACT_BATCH_SIZE` (the request-budget
lever), `EXTRACT_MAX_CONCURRENCY` and `EXTRACT_DPI`. `GET /health` reports the live values plus
whether the key is set: the fastest way to see why a deploy misbehaves.

## What is tested, and what is not

Tested end to end on the real 19-page PDF with the model mocked (`python tests/mock_run.py
exam.pdf`), at batch size 2: real 300 dpi renders and crops, records tagged with their own page,
Arabic answers resolved with an unmarked one kept at `null`, two questions sharing a
`figure_path`, a `429` retried after backoff, broken JSON retried once, a failing batch retried
page by page so its neighbour survives, `stats.model_requests` matching what was sent, the
`/estimate` numbers, the OpenAI-compatible request shape with `httpx.post` stubbed, and the 400s.

Not tested: the live Gemini call, because there is no key here. The code is written against the
current `google-genai` SDK (3.9.0, `interactions.create` with a JSON schema) and the model name
is checked against Google's model list. On the first real run the two things that could need a
touch are the model id if Google renames it, and prompt wording for a particular book's
handwriting; the prompt itself was validated by hand on pages 1-4 of this PDF (41 questions, 3
figures).

#   a i _ e x t r a c t _ f i l e s  
 