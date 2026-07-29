# Pending Work — Integration & Post-Integration Tasks

> This file tracks everything that still needs to be done.
> Update it as tasks are completed.
> Owner column = who is responsible.

---

## Status Key
- `[ ]` — Not started
- `[~]` — In progress
- `[x]` — Done

---

## Phase 1 — Integration (Do This First)

These are blockers — nothing works end-to-end without them.

### Component 6 — FastAPI Server (teammate's work)
- [ ] Build `POST /upload` endpoint that accepts MSA + SOW files
- [ ] Call Component 1 → Component 2 → Component 3 → Component 4 → Component 5 in order
- [ ] Return the final JSON (graph + risks + redlines) to the frontend
- [ ] Wire up `GET /history` and `GET /analysis/{id}` from Component 9
- **Owner:** Component 6 person

### Component 3 → Component 6 integration (your work)
- [ ] Confirm `graph_to_json()` output from `graph_serializer.py` matches what
  Component 6 returns to the frontend
- [ ] The `graph_to_json()` call needs `risks` list from Component 4 passed in
  so risk nodes turn red — currently called without risks in the test file
- **Owner:** You (Aryan Jain)

### Frontend — Wire up real API (Issue 3 — deferred from Component 8 review)
- [ ] Create `frontend/src/api/contractApi.js` with:
  ```js
  export async function analyzeContracts(msaFile, sowFile) { ... }
  export async function getHistory() { ... }
  ```
- [ ] Create `frontend/src/pages/UploadPage.jsx`:
  - Two file upload boxes (MSA + SOW)
  - "Analyze" button disabled until both files selected
  - Loading spinner during API call
  - On success → navigate to graph view
- [ ] Replace `MOCK_NODES`, `MOCK_EDGES`, `MOCK_RISKS`, `MOCK_CYCLES` in
  `frontend/src/App.jsx` with real data from the `/upload` API response
- [ ] Add React Router: `UploadPage` → `ResultsPage` (graph view)
- **Owner:** Component 7/8 person (aryan_Kataria)
- **Blocked by:** Component 6 `/upload` endpoint being ready

---

## Phase 2 — Component 4 Integration (After Phase 1)

- [ ] Confirm Component 4 `detect_all_contradictions()` accepts the
  `topic_pairs` list from our `find_topic_pairs()` exactly as-is
- [ ] Confirm Component 4 `detect_overrides()` accepts our clause list format
- [ ] Component 4 risks must include `clause_a_section` and `clause_b_section`
  as node IDs (e.g. `"MSA-4.1"`) so `graph_serializer.py` can colour the
  nodes red — verify this matches
- **Owner:** Component 4 person

---

## Phase 3 — Improvements (After Everything Works End-to-End)

These are from `backend/IMPROVEMENTS.md`. Pick up after integration is stable.

> Full details with file paths and code snippets are in `backend/IMPROVEMENTS.md`.

| Priority | Improvement | File to edit | Effort |
|----------|-------------|--------------|--------|
| 1 | Smart pair prioritisation — rank 140 pairs by graph risk, cap at top 20 | `graph/edge_analyzer.py` | Medium |
| 2 | Quantitative conflict pre-filter — catch "30 days vs 45 days" with regex, no API call | new `ai/conflict_prefilter.py` | Low |
| 3 | Obligation party + strength extraction — add `obligation_party` and `obligation_strength` fields via regex | `ai/clause_extractor.py` | Low |
| 4 | Contract health score — single 0–100 score in graph stats | `graph/graph_serializer.py` | Low |
| 5 | Impact radius per clause — `nx.descendants()` on node click | `graph/edge_analyzer.py` | Low |
| 6 | Section hierarchy tree — parent-child structure for clauses | `ai/clause_extractor.py` | Medium |
| 7 | Weighted risk edges — contradiction edges thicker after Component 4 | `graph/graph_serializer.py` | Medium |
| 8 | Streaming output — show clauses as each chunk completes | API layer (Component 6) | Medium |
| 9 | Graph PDF export | `graph/graph_serializer.py` | Low |
| 10 | CUAD ground-truth accuracy number | new `ai/cuad_evaluator.py` | High |

---

## Fixes Already Done

- [x] **Issue 1** — `smart_extractor.py` import path fixed:
  `from backend.ingestion.file_validator` → `from ingestion.file_validator`
- [x] **Issue 2** — `ClauseGraph.jsx` edge type mismatch fixed:
  - Added `"override"` edge type (red dashed, label "OVERRIDE")
  - Fixed `"cross_document"` label from "OVERRIDE" to "CROSS-DOC"

---

## Edge Type Contract (Components 3 ↔ 8)

This is the agreed mapping so both sides stay in sync:

| `graph_serializer.py` outputs | `ClauseGraph.jsx` renders |
|-------------------------------|--------------------------|
| `edge_type: "reference"` | grey thin solid arrow |
| `edge_type: "cross_document"` | blue solid arrow, label "CROSS-DOC" |
| `edge_type: "override"` | red dashed arrow, label "OVERRIDE" |
| *(from Component 4)* `edge_type: "contradiction"` | pink dashed arrow, label "CONFLICT" |
| *(from Component 4)* `edge_type: "circular"` | dark red dotted arrow, label "LOOP" |

> `contradiction` and `circular` edge types come from Component 4 / Component 6
> — not from our graph builder. Component 6 needs to merge them in before
> sending the final graph JSON to the frontend.

---

## Node Field Contract (Components 3 ↔ 8)

Fields our `graph_serializer.py` sends that `ClauseGraph.jsx` uses:

| Field | Used by frontend? |
|-------|------------------|
| `id` | ✅ yes |
| `section_number` | ✅ yes |
| `document_type` | ✅ yes (for colour) |
| `title` | ✅ yes |
| `text` | ✅ yes (tooltip + side panel) |
| `clause_type` | ✅ yes |
| `has_risk` | ✅ yes (turns node red) |
| `in_cycle` | ❌ frontend recalculates from `circularReferences` prop |
| `is_hub` | ❌ not used by frontend yet |
| `color` | ❌ frontend builds its own colour |
| `shape` | ❌ frontend uses "circle", ignores our "box" |

> The frontend uses `"circle"` shaped nodes, our serializer sends `"box"`.
> This is cosmetic — no crash — but worth aligning after integration.
