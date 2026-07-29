# Components 5 & 6 — Explained (branch: `feature/component-5-and-6`)

This branch adds **Component 5 (Redline Generator + Missing-Doc Refusal)** and
**Component 6 (FastAPI Server & Orchestration)** to the existing backend, next to
Component 2 (`ai/`) and Component 3 (`graph/`).

- **Component 5** = the "fixer": for every risk found, it asks Gemini to write the
  exact word-level fix (like Track Changes), and if a clause references a document
  that wasn't uploaded (e.g. "Schedule 1"), it **refuses** to evaluate it and
  flags a BLOCKER instead of guessing.
- **Component 6** = the "manager": the FastAPI server that receives the uploaded
  files and runs the whole pipeline (C1 → C2 → C3 → C4 → C5 → C9) in order, then
  returns the combined JSON to the frontend.

---

## What I added (all NEW files — nothing of yours was overwritten)

```
backend/
  main.py                       # C6 — FastAPI app: CORS, /health, mounts routes
  pipeline.py                   # C6 — run_analysis(): the orchestration + swap point
  requirements.txt              # deps for the server + Component 5
  smoke_test.sh                 # one-command end-to-end test of all endpoints
  routes/
    upload.py                   # C6 — POST /upload  (+ validation, error handling)
    history.py                  # C6 — GET /history, GET /analysis/{id}
  output/                       # ===== COMPONENT 5 =====
    prompts.py                  # redline prompts (single + batched)
    redline_generator.py        # generate_redlines() — AI word-level fixes
    missing_doc_detector.py     # find_missing_documents() — BLOCKER refusals
    output_formatter.py         # merge + severity-sort (BLOCKER>HIGH>MED>LOW)
    test_redlines.py            # unit tests (synthetic)
    test_cuad.py                # runs C5 on real CUAD contract text
  ai/
    redline_client.py           # C5's own Gemini text-client (+ offline mock)
  mocks/                        # temporary stubs for C1/C4/C9 (not yet in repo)
    sample_payloads.py          # canned data with the 6 built-in demo issues
    mock_pipeline.py            # "canned" stub
    cuad_pipeline.py            # "cuad" stub — parses the real uploaded file
```

Two shared files were **merged, not replaced**:
- `config.py` — appended `GEMINI_MODEL`, `USE_MOCKS`, `PIPELINE_SOURCE`,
  `CORS_ORIGINS` after your existing settings.
- `.env.example` — appended the three new vars.

> **Why `ai/redline_client.py` and not `ai/gemini_client.py`?** Your
> `gemini_client.py` exposes `call_gemini_json()` (returns parsed JSON). Component
> 5 needs a plain-text call **plus an offline mock** so it runs without a key. To
> avoid clobbering your file, I kept a separate thin client. At final integration
> it can delegate to your `call_gemini_json` — see the note at the top of that file.

---

## How to run it

```bash
cd backend
pip install -r requirements.txt
cp .env.example .env          # add your GEMINI_API_KEY (optional — mock used if absent)

python -m output.test_redlines   # Component 5 unit tests
./smoke_test.sh                  # full endpoint + error-path test (auto-managed server)
uvicorn main:app --reload        # serve → http://localhost:8000/docs
```

Runs **standalone today** because C1/C4/C9 aren't in the repo yet — they're
mocked. With `GEMINI_API_KEY` set you get real AI redlines; without one, a
deterministic mock keeps everything working offline.

**Test on real contract text** (parses the actual uploaded file):
```bash
USE_MOCKS=true PIPELINE_SOURCE=cuad uvicorn main:app --reload
```

---

## The `/upload` response (what the frontend gets)

```jsonc
{
  "analysis_id": 1,
  "summary": {"blocker":1,"high":4,"total":5},   // Component 5 counts
  "results": [ /* risks + missing-doc refusals, severity-sorted */ ],
  "risks":   [ /* RiskObjects WITH redlines attached (suggested_text, redline) */ ],
  "missing_docs": [ /* MISSING_DOCUMENT / BLOCKER refusals */ ],
  "graph":   { "nodes":[...], "edges":[...], "circular_references":[...] }  // passthrough
}
```

---

## How this plugs into YOUR components (integration)

Component 6 calls the pipeline through a **single indirection point** in
`pipeline.py`. Today it points at the mocks; at integration you change ~6 imports
to the real modules. The functions Component 6 expects:

| Component | Function C6 calls | Status |
|-----------|-------------------|--------|
| 1 | `extract_smart(path)` → `{mode, content, …}` | not in repo yet (mocked) |
| 2 | `extract_clauses(extraction_result, document_type)` | **you have this** (`ai/clause_extractor.py`) |
| 3 | `build_graph_json(all_clauses)` → GraphObject | **you have this** (`graph/`) |
| 4 | `detect_contradictions(all_clauses, graph)` → `[RiskObject]` | not in repo yet (mocked) |
| 9 | `save_analysis`, `get_all_analyses`, `get_analysis_by_id` | not in repo yet (mocked) |

**Two things your components must provide for Component 5 to work:**
1. **Every RiskObject (from C4) must include `original_text`** — the clause C5
   rewrites. Also use the flat `clause_a_section` / `clause_b_section` fields.
2. Graph edges should use `edge_type` (pipeline normalizes a stray `type` anyway).

Full interface details + the exact adapter recipe are in **`INTEGRATION.md`**, and
a deep file-by-file reference is in **`CODEBASE.md`**.

---

## One-line summary

> Teammates' components **find** the problems; Component 5 **writes the fixes** and
> **refuses on missing documents**; Component 6 is the **server that runs the whole
> pipeline** and returns the report.
