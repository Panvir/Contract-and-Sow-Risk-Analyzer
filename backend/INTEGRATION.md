# Components 5 & 6 — Work Summary & Integration Guide

**Author:** owner of Component 5 (Redline Generator + Missing-Doc Refusal) and
Component 6 (FastAPI Server & Orchestration).

This document explains what these two components do, how they are built, and the
**exact steps + interfaces** the rest of the team needs to plug in Components
1–4 & 9. If you own one of those components, jump to
[What each teammate must expose](#what-each-teammate-must-expose).

> **Aligned to Component Breakdown v2.** Component 5 is unchanged from v1.
> Component 6 v2 changes applied: LEDGAR warm-up import in `main.py` (guarded so
> the server still boots standalone), `requirements.txt` now uses
> `markitdown[pdf,docx]` (replacing `python-docx`) plus `pandas`/`pyarrow`, and
> the orchestration consumes Component 1's new `extract_smart(path) →
> ExtractionResult {mode, content, …}` shape.

---

## 1. What I built

| Component | Responsibility | Location |
|-----------|----------------|----------|
| **5 — Redline Generator** | For each risk, ask Gemini for a precise word-level fix (like Track Changes). | `output/redline_generator.py`, `output/prompts.py` |
| **5 — Missing-Doc Refusal** | Detect clauses that reference an un-uploaded document (Exhibit/Schedule/Appendix/…) and refuse to evaluate them. | `output/missing_doc_detector.py` |
| **5 — Output formatter** | Merge risks + refusals and sort by severity for the frontend. | `output/output_formatter.py` |
| **6 — FastAPI server** | HTTP API + CORS the frontend talks to. | `main.py`, `routes/` |
| **6 — Orchestration** | Runs the whole pipeline C1→C2→C3→C4→C5→C9 in order. | `pipeline.py` |

Everything runs **standalone today** because Components 1–4 & 9 are currently
faked by `mocks/` (returning data in the agreed formats). Integration = swapping
those mocks for the real modules; see [Section 5](#5-integration-steps).

Status: **code-complete and verified end-to-end with live Gemini** (real redlines,
missing-doc refusal, circular reference, history persistence).

---

## 2. Data flow

```
POST /upload  (msa_file, sow_file)
      │
      ▼
routes/upload.py ──► pipeline.run_analysis()
      │
      ├─ 1. C1  extract_smart(path) -> {mode,content,…}   ── teammate
      ├─ 2. C2  extract_clauses(extraction_result, doc)   ── teammate
      ├─ 3. C3  build_graph_json(all_clauses)             ── teammate
      ├─ 4. C4  detect_contradictions(all_clauses, graph) ── teammate
      ├─ 5. C5  generate_redlines(risks)                  ── MINE
      │         find_missing_documents(clauses, files)    ── MINE
      │         format_output(...)                        ── MINE
      └─ 6. C9  save_analysis(record)                     ── teammate
      │
      ▼
JSON response ──► React frontend (C7) + graph (C8)
```

---

## 3. File structure

```
backend/
  main.py               # FastAPI app, CORS, /health
  config.py             # env loading: GEMINI_API_KEY, GEMINI_MODEL, USE_MOCKS
  pipeline.py           # run_analysis() — THE orchestration + integration swap point
  routes/
    upload.py           # POST /upload
    history.py          # GET /history, GET /analysis/{id}
  output/               # ===== COMPONENT 5 (mine) =====
    prompts.py
    redline_generator.py
    missing_doc_detector.py
    output_formatter.py
    test_redlines.py
  ai/
    gemini_client.py    # call_gemini(): real Gemini if key set, else deterministic mock
  mocks/                # ===== temporary stubs for C1-4 & 9 =====
    sample_payloads.py  # canned clauses/risks/graph (agreed formats)
    mock_pipeline.py    # fake extract_text/extract_clauses/build_graph_json/…
  .env.example
  requirements.txt
```

---

## 4. API reference (Component 6)

| Method | Path | Body / Params | Returns |
|--------|------|---------------|---------|
| `GET` | `/health` | — | `{"status":"ok"}` |
| `POST` | `/upload` | form-data: `msa_file`, `sow_file` | full analysis JSON (below) |
| `GET` | `/history` | — | list of analysis summaries |
| `GET` | `/analysis/{id}` | path `id` | one full analysis, or 404 |

**`/upload` response shape:**
```json
{
  "analysis_id": 1,
  "summary": {"blocker":1,"critical":0,"high":4,"medium":0,"low":0,"total":5},
  "results": [ ...severity-sorted risks + missing-doc refusals... ],
  "risks": [ ...RiskObjects with redlines attached... ],
  "missing_docs": [ ...MISSING_DOCUMENT refusals... ],
  "graph": { "nodes":[...], "edges":[...], "circular_references":[...] }
}
```

**Error responses:** missing file → `400`; wrong file type → `400`; AI
unavailable/quota → `503`; other pipeline failure → `422`; unknown analysis id
→ `404`. The server never crashes on bad input.

---

## 5. Integration steps

When teammates' modules are ready, integration is **two edits**:

### Step 1 — turn off mocks
In `backend/.env`:
```
USE_MOCKS=false
```

### Step 2 — point the indirection import at the real modules
In `pipeline.py`, there is exactly **one** place that imports the teammate
components:

```python
if config.USE_MOCKS:
    from mocks import mock_pipeline as _C
else:
    from mocks import mock_pipeline as _C   # <-- CHANGE THIS LINE
```

Replace the `else` line with a small adapter module (e.g. `adapters.py`) that
imports the real components and re-exports the seven functions below under the
same names. Nothing else in `pipeline.py`, `routes/`, or Component 5 changes.

Example `adapters.py`:
```python
from ingestion.smart_extractor import extract_smart                # C1
from ai import clause_extractor                                    # C2
from graph.graph_serializer import graph_to_json                   # C3
from analysis.contradiction_detector import detect_all             # C4
from database import save_functions, load_functions                # C9

# C1 is already extract_smart(path) -> ExtractionResult, so re-export directly.
extract_smart = extract_smart

def extract_clauses(extraction_result, document_type):
    return clause_extractor.extract_clauses(extraction_result, document_type)

def build_graph_json(all_clauses):
    g = graph_builder.build_graph(all_clauses)
    return graph_to_json(g, cycle_detector.find_cycles(g))

def detect_contradictions(all_clauses, graph):
    return detect_all(graph["clause_pairs_to_check"])

def save_analysis(record):        return save_functions.save_analysis(record)
def get_all_analyses():           return load_functions.get_all_analyses()
def get_analysis_by_id(a_id):     return load_functions.get_analysis_by_id(a_id)
```

Adjust the imports to match teammates' actual module/function names — the point
is that Component 6 only ever calls the seven functions in the next section.

---

## 6. What each teammate must expose

Component 6 calls exactly these functions. As long as your component provides a
function with this behaviour (directly or via the adapter), integration is clean.

| Component | Function (as C6 calls it) | Input | Output |
|-----------|---------------------------|-------|--------|
| **1** | `extract_smart(path)` | file path | `ExtractionResult` `{mode, content, …}` |
| **2** | `extract_clauses(extraction_result, document_type)` | ExtractionResult, `"MSA"`/`"SOW"` | `list[ClauseObject]` |
| **3** | `build_graph_json(all_clauses)` | full clause list | `GraphObject` |
| **4** | `detect_contradictions(all_clauses, graph)` | clauses + graph | `list[RiskObject]` |
| **9** | `save_analysis(record)` | analysis dict | `int` (new id) |
| **9** | `get_all_analyses()` | — | `list` of summary dicts |
| **9** | `get_analysis_by_id(id)` | id | full analysis dict or `None` |

### Agreed object formats

**ExtractionResult** (C1 output → C2 input; v2). `mode` is `"text"`,
`"image"`, or `"error"`. `pipeline.py` aborts with a clear error if `mode ==
"error"`:
```json
{
  "mode": "text",
  "content": "## Section 4 — Payment Terms\n\n### 4.1 …",
  "file_type": "pdf",
  "word_count": 3200,
  "page_count": 8,
  "words_per_page": 400
}
```

**ClauseObject** (C2 output — what C5 needs to scan for missing docs):
```json
{
  "section_number": "4.1",
  "title": "Payment Terms",
  "text": "Full clause text …",
  "document_type": "MSA",
  "page_number": 4,
  "references_to": ["8.2"],
  "clause_type": "payment"
}
```

**RiskObject** (C4 output — what C5 turns into redlines). ⚠️ **C5 requires
`original_text` on every risk** (the offending clause text) so it can generate a
fix. Leave `suggested_text`/`change_summary` empty — C5 fills them:
```json
{
  "risk_id": "RISK-001",
  "type": "CONTRADICTION",
  "severity": "HIGH",
  "clause_a_section": "MSA-4.1",
  "clause_b_section": "SOW-2.2",
  "description": "Payment term conflict …",
  "original_text": "All milestone payments are due within forty-five (45) days …",
  "suggested_text": "",
  "change_summary": "",
  "confidence": 0.95
}
```
After C5 runs, each risk also gains a `redline` sub-object:
`{ "words_removed": [...], "words_added": [...], "change_type": "MODIFY" }`.

**GraphObject** (C3 output):
```json
{
  "nodes": [{"id":"MSA-4.1","label":"MSA § 4.1","title":"Payment Terms","document_type":"MSA","text":"…"}],
  "edges": [{"from":"SOW-2.2","to":"MSA-4.1","edge_type":"contradiction"}],
  "circular_references": [{"cycle_path":["SOW-5","SOW-9","SOW-5"],"severity":"CRITICAL","description":"…"}]
}
```

**MISSING_DOCUMENT** (produced by C5, appears in `results`/`missing_docs`):
```json
{
  "type": "MISSING_DOCUMENT",
  "severity": "BLOCKER",
  "clause_section": "SOW-3.1",
  "referenced_document": "Schedule 1 – Project Scope Document",
  "message": "Cannot evaluate SOW § 3.1 — Schedule 1 … was not uploaded …",
  "affected_clause_text": "Deliverables are as specified in Schedule 1 …"
}
```

### ✅ Format notes (resolved in v2)
1. **RiskObject** — v2 confirms the **flat** `clause_a_section` /
   `clause_b_section` form, and C4 must include `original_text` on every risk so
   C5 can redline it. My code matches.
2. **Graph edges** — v2 standardizes on `edge_type`. `pipeline.py` still
   normalizes a stray `type` → `edge_type` defensively.

---

## 7. How to run & test (for anyone)

```bash
cd backend
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env          # add GEMINI_API_KEY (optional — mock used if absent)

python -m output.test_redlines   # Component 5 unit tests
uvicorn main:app --reload        # then open http://localhost:8000/docs
```

- **Live AI vs mock:** with a `GEMINI_API_KEY` set you get real redlines; without
  one, `ai/gemini_client.py` returns deterministic mock redlines so the demo
  still works offline.
- **Model / quota:** default model is `gemini-flash-lite-latest`. Free-tier daily
  quota is small; override with `GEMINI_MODEL=gemini-2.0-flash` in `.env` if a
  model's quota is exhausted, or set `USE_MOCKS=true` for a zero-API demo.
- **Verified result:** the full `/upload` flow surfaces all six built-in demo
  issues — 45-vs-30-day payment (HIGH), IP override (HIGH), liability override
  (HIGH), 7-vs-30-day termination (HIGH), Schedule 1 missing-doc (BLOCKER), and
  the SOW §5↔§9 circular reference (in the graph).
