# Codebase Guide — Backend (Components 5 & 6)

A detailed walkthrough of every part of this backend: what each file does, how a
request flows through it, the configuration modes, and how to run and extend it.

- **Component 5** — Redline Generator + Missing-Doc Refusal (`output/`)
- **Component 6** — FastAPI Server & Orchestration (`main.py`, `pipeline.py`, `routes/`)

Everything else (Components 1–4 & 9) is teammate-owned and currently **stubbed**
in `mocks/` so this backend runs and is testable standalone.

---

## 1. Tech stack

| Concern | Choice |
|---------|--------|
| Web framework | FastAPI + Uvicorn |
| AI | Google Gemini (`google-generativeai`) with a mock fallback |
| File parsing (real) | PyMuPDF (`fitz`), MarkItDown — used by the CUAD stub / real C1 |
| Config | `python-dotenv` (`.env`) |
| Language | Python 3.11+ (uses `X | None` syntax) |

Install: `pip install -r requirements.txt`.

---

## 2. Directory map

```
backend/
├── main.py                 # C6 — FastAPI app: CORS, /health, router mounting, LEDGAR warm-up
├── config.py               # env/config: GEMINI_API_KEY, GEMINI_MODEL, USE_MOCKS, PIPELINE_SOURCE
├── pipeline.py             # C6 — run_analysis(): the orchestration + the mock/real swap point
│
├── routes/
│   ├── upload.py           # C6 — POST /upload (+ validation, temp files, error handling)
│   └── history.py          # C6 — GET /history, GET /analysis/{id}
│
├── output/                 # ===== COMPONENT 5 (my real code) =====
│   ├── prompts.py          # REDLINE_PROMPT (JSON-only instruction to Gemini)
│   ├── redline_generator.py# generate_redline() / generate_redlines()
│   ├── missing_doc_detector.py # find_missing_documents()
│   ├── output_formatter.py # format_output() + summarize()
│   ├── test_redlines.py    # unit tests (synthetic inputs)
│   └── test_cuad.py        # runs C5 on real CUAD dataset text
│
├── ai/
│   └── gemini_client.py    # call_gemini(): real Gemini if key set, else deterministic mock
│
├── mocks/                  # ===== temporary stubs for C1-4 & 9 =====
│   ├── sample_payloads.py  # canned clauses/risks/graph — the 6 built-in demo issues
│   ├── mock_pipeline.py    # "canned" stub: returns fixed demo data
│   └── cuad_pipeline.py    # "cuad" stub: reads & parses the REAL uploaded file
│
├── smoke_test.sh           # one-command end-to-end test of all endpoints
├── requirements.txt
├── .env.example            # template; copy to .env
├── README.md               # quick run instructions
├── INTEGRATION.md          # exact interfaces + steps for teammates
└── CODEBASE.md             # this file
```

---

## 3. Configuration & run modes (`config.py`)

All behaviour is controlled by four env vars (set in `.env` or inline):

| Variable | Default | Meaning |
|----------|---------|---------|
| `GEMINI_API_KEY` | *(none)* | If set → real Gemini redlines. If absent → deterministic mock redlines. |
| `GEMINI_MODEL` | `gemini-flash-lite-latest` | Which Gemini model to call. Overridable when a model's free-tier quota runs out. |
| `USE_MOCKS` | `true` | `true` → Components 1–4 & 9 are stubbed. `false` → real modules (integration). |
| `PIPELINE_SOURCE` | `canned` | Which stub set when `USE_MOCKS=true` (see below). |

**Two mock modes** (only relevant while `USE_MOCKS=true`):

| `PIPELINE_SOURCE` | `/upload` behaviour | Use for |
|-------------------|---------------------|---------|
| `canned` | Returns fixed demo data with the 6 built-in issues, ignoring file content | Reliable demo, deterministic tests |
| `cuad` | **Reads and parses the real uploaded file**, so C5/C6 run on real contract text | Testing on real dataset content |

`config.py` also exposes `CORS_ORIGINS` (React dev servers) and `UPLOAD_DIR`
(temp folder for uploads).

---

## 4. How a request flows (`POST /upload`)

```
Client (React / curl / Swagger)
   │  multipart: msa_file, sow_file
   ▼
routes/upload.py
   • reject if a file is missing (400) or wrong extension (400)
   • save both to uploads/<uuid>.<ext>
   ▼
pipeline.run_analysis(msa_path, sow_path, msa_name, sow_name)
   1. C1  _C.extract_smart(path)            → ExtractionResult {mode, content, …}
          └ if mode == "error" → raises → 422
   2. C2  _C.extract_clauses(extraction, doc)→ list[ClauseObject]
   3. C3  _C.build_graph_json(all_clauses)  → GraphObject (edges normalised to edge_type)
   4. C4  _C.detect_contradictions(...)     → list[RiskObject]
   5. C5  generate_redlines(risks)          → risks + word-level redlines   ← MY CODE
          find_missing_documents(clauses,names)→ BLOCKER refusals            ← MY CODE
          format_output(...) / summarize(...) → sorted results + counts      ← MY CODE
   6. C9  _C.save_analysis(record)          → analysis_id
   ▼
routes/upload.py
   • return the result dict
   • finally: delete both temp files
   ▼
Client receives JSON:
   { analysis_id, summary, results, risks, missing_docs, graph }
```

`_C` is the single indirection handle chosen in `pipeline.py` based on
`USE_MOCKS` / `PIPELINE_SOURCE`. **This is the only place that changes at
integration.**

---

## 5. File-by-file reference

### Component 6 — server & orchestration

**`main.py`**
Creates the `FastAPI` app, adds CORS for the React dev servers, mounts the
`upload` and `history` routers, and defines `GET /health → {"status":"ok"}`.
Also performs a **guarded LEDGAR warm-up import** (`from ai.ledgar_loader import
LEDGAR_EXAMPLES`) — wrapped in try/except so the server still boots before that
teammate module exists (v2 requirement).

**`config.py`**
Loads `.env` and exposes typed constants (see §3). `_as_bool()` parses truthy
strings for the boolean flags.

**`pipeline.py`**
The heart of Component 6.
- Chooses `_C` (the teammate-components handle): `cuad_pipeline`, `mock_pipeline`,
  or — at integration — the real adapter.
- `run_analysis(...)` runs the 6-step chain above and assembles the response.
- `_normalize_graph()` renames any stray edge `type` → `edge_type` and ensures
  `nodes`/`edges`/`circular_references` keys exist.
- `list_history()` / `get_history(id)` pass through to C9.

**`routes/upload.py`**
`POST /upload`. Files are declared optional (`File(None)`) so a missing file
returns a friendly **400 "Please upload both MSA and SOW files"** instead of
FastAPI's default 422. Validates extension (`.pdf`/`.docx`/`.txt`), saves to a
uuid temp path, calls `run_analysis`, and cleans up in a `finally`. Maps
failures to status codes: AI/quota keywords → **503**, other errors → **422**.

**`routes/history.py`**
`GET /history` → list of past analyses. `GET /analysis/{id}` → one full analysis
or **404**.

### Component 5 — redlines & refusals (my real code)

**`output/prompts.py`**
`REDLINE_PROMPT` — instructs Gemini to return **only** a JSON object
(`suggested_text`, `change_summary`, `words_removed`, `words_added`,
`change_type`) with a worked example to stabilise output.

**`output/redline_generator.py`**
- `generate_redline(original_text, risk_description, suggested_change)` — calls
  Gemini, strips accidental ```` ```json ```` fences, parses/validates, and on any
  failure returns a **safe fallback** (keeps original text, "Manual review
  recommended"). Never raises.
- `generate_redlines(risks)` — HIGH/MEDIUM → full redline written back onto the
  RiskObject (`suggested_text`, `change_summary`, plus a `redline` sub-dict of
  `words_removed`/`words_added`/`change_type`); LOW → "Review recommended", no
  API call. Sleeps 0.5s between calls to respect rate limits.

**`output/missing_doc_detector.py`**
`find_missing_documents(clauses, uploaded_filenames)` — regex-scans clause text
for `Exhibit A` / `Schedule 1` / `Appendix B` / `Attachment C` / `Annex N`. For
any reference **not** matched among the uploaded filenames, emits a
`MISSING_DOCUMENT` / `BLOCKER` refusal (with a human message and the referenced
document's fuller name when the clause spells it out). De-dupes on
`(clause_section, referenced_document)`.

**`output/output_formatter.py`**
- `format_output(risks, missing_docs)` — merges and **stable-sorts** by severity:
  `BLOCKER > CRITICAL > HIGH > MEDIUM > LOW`.
- `summarize(items)` — counts per severity + total, for the frontend summary bar.

**`output/test_redlines.py`** — 5 unit tests on synthetic inputs (redline output,
severity handling, missing-doc detection, "provided doc not flagged", ordering).

**`output/test_cuad.py`** — loads a real CUAD `.txt` contract, splits it into
clauses, and runs the missing-doc detector + redline generator on real text.
Configurable via `CUAD_DIR`.

### AI layer

**`ai/gemini_client.py`**
`call_gemini(prompt)` returns Gemini's text, or a **deterministic mock JSON**
redline when no key/model is available (so demos work offline), or `None` on a
real API error (callers fall back). `is_mock()` reports which path is active.
Model name comes from `config.GEMINI_MODEL`. The mock parses the prompt's
ORIGINAL TEXT / SUGGESTED CHANGE and applies known demo substitutions
(e.g. "forty-five (45)" → "thirty (30)").

### Mocks (temporary stand-ins)

**`mocks/sample_payloads.py`** — hardcoded `ClauseObject`s, `RiskObject`s, and a
`GraphObject` reproducing the six demo issues (payment 30-vs-45, IP override,
liability override, termination 30-vs-7, Schedule 1 missing doc, SOW §5↔§9
cycle) in the agreed formats.

**`mocks/mock_pipeline.py`** ("canned") — returns the payloads above regardless
of input; includes an in-memory store faking the C9 database.

**`mocks/cuad_pipeline.py`** ("cuad") — the dataset-backed stub: `extract_smart`
actually reads the uploaded `.txt`/`.pdf`; `extract_clauses` splits real text
into clauses via a heading regex; `detect_contradictions` derives a few real
risks (override / time-period clauses) so C5 redlines real language. A
lightweight heuristic — **not** a substitute for the teammates' real AI, only a
way to exercise C5/C6 on real data.

---

## 6. Response shape (`/upload`)

```json
{
  "analysis_id": 1,
  "summary": {"blocker":1,"critical":0,"high":4,"medium":0,"low":0,"total":5},
  "results": [ /* risks + refusals, severity-sorted */ ],
  "risks":   [ /* RiskObjects with redlines attached */ ],
  "missing_docs": [ /* MISSING_DOCUMENT refusals */ ],
  "graph": { "nodes":[...], "edges":[...], "circular_references":[...] }
}
```

Agreed object formats (ExtractionResult, ClauseObject, RiskObject, GraphObject,
MISSING_DOCUMENT) are documented in **`INTEGRATION.md §6`**.

---

## 7. Running & testing

```bash
cd backend
pip install -r requirements.txt
cp .env.example .env                # add GEMINI_API_KEY (optional)

python -m output.test_redlines      # C5 unit tests
python -m output.test_cuad          # C5 on real CUAD text
./smoke_test.sh                     # full endpoint + error-path test (auto-managed server)

uvicorn main:app --reload           # serve; docs at http://localhost:8000/docs
# test on real files end-to-end:
USE_MOCKS=true PIPELINE_SOURCE=cuad uvicorn main:app --reload --port 8001
```

> Note: if port 8000 is busy, pass `--port 8001`. `smoke_test.sh` accepts
> `PORT=` and `GEMINI_MODEL=` overrides.

---

## 8. Path to integration

1. Set `USE_MOCKS=false` in `.env`.
2. In `pipeline.py`, repoint the `else` import to a real `adapters.py` that
   re-exports the seven functions C6 calls (`extract_smart`, `extract_clauses`,
   `build_graph_json`, `detect_contradictions`, `save_analysis`,
   `get_all_analyses`, `get_analysis_by_id`).
3. Nothing else changes. Full recipe + example adapter in **`INTEGRATION.md §5`**.

---

## 9. Notable design decisions

- **Standalone-first:** mocks let Components 5 & 6 be built and fully tested
  before any teammate delivers; integration is a ~6-line import swap.
- **Never crash:** every AI call and the whole `/upload` handler degrade to safe
  fallbacks / clear HTTP errors — important for a live demo.
- **Provider mock fallback:** the app runs with no API key (deterministic mock),
  so a dead key or no internet doesn't break the demo.
- **One swap point:** all teammate calls funnel through `_C` in `pipeline.py`.
- **Defensive formats:** graph edges normalised; RiskObject read tolerantly.
