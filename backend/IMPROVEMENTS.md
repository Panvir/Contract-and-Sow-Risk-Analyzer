# Component 2 & 3 — Post-Integration Improvements

> These improvements are **not yet implemented**. Build them after the core
> pipeline (Components 1–5) is integrated and working end-to-end.
> Each item is marked with effort and demo impact so you can prioritise quickly.

---

## Component 2 — AI Clause Extraction

### 1. Quantitative Conflict Pre-Filter
**File to edit:** `ai/clause_extractor.py` or new `ai/conflict_prefilter.py`  
**Effort:** Low | **Demo impact:** Very High  

Before sending any pair to Gemini (Component 4), scan both clause texts with
regex for conflicting numbers, durations, and amounts:

```
"30 days"  vs "45 days"  → NUMERIC_CONFLICT   (zero latency, no API call)
"$500,000" vs "$250,000" → AMOUNT_CONFLICT
"shall"    vs "may"      → OBLIGATION_MISMATCH
```

Patterns to look for:
- `(\d+)\s*days` — payment / notice periods
- `\$[\d,]+` — monetary caps
- `\b(shall|must|may|should)\b` — obligation strength keywords

Return a `pre_conflict` field on each pair so Component 4 can skip Gemini for
pairs already flagged, saving API quota.

---

### 2. Obligation Party + Strength Extraction
**File to edit:** `ai/clause_extractor.py` — post-process step after Gemini returns  
**Effort:** Low | **Demo impact:** High  

Add two fields to every extracted clause using pure regex (no extra API call):

- `obligation_party` — `"Provider"` / `"Recipient"` / `"Both"` / `"None"`
- `obligation_strength` — `"SHALL"` / `"MAY"` / `"MUST"` / `"SHOULD"` / `"None"`

Extract from `clause["text"]` after Gemini extraction completes. This enables
obligation-mismatch detection: MSA says Provider **SHALL** deliver; SOW says
Provider **MAY** deliver → flag without any Gemini call.

---

### 3. Section Hierarchy Tree
**File to edit:** `ai/clause_extractor.py` — new `_build_hierarchy()` post-process  
**Effort:** Medium | **Demo impact:** Medium  

After extraction, post-process the flat clause list into a parent-child tree:

```
§ 4  (Confidentiality)
  ├── § 4.1  (Definition of Confidential Information)
  ├── § 4.2  (Return of Confidential Information)
  └── § 4.3  (Survival of Obligations)
```

Add `parent_section` field to each clause. The PS requires *"exact clause,
page, section hierarchy"* in source citations — this field directly satisfies it.

In the graph, parent sections become container nodes in the Vis.js output.

---

### 4. Streaming Output for Demo
**File to edit:** `api/routes/extract.py` (Component 1's API layer)  
**Effort:** Medium | **Demo impact:** High  

Replace the single-response extraction endpoint with a FastAPI
`StreamingResponse`. Emit one JSON line per completed chunk:

```
{"chunk": 1, "of": 9, "clauses": [...]}
{"chunk": 2, "of": 9, "clauses": [...]}
...
{"done": true, "total_clauses": 114}
```

The frontend can render each batch as it arrives — judges see live progress
instead of a 30-second spinner. The cache path is unaffected (still instant on
second call).

---

### 5. CUAD Ground-Truth Accuracy Number
**File to edit:** new `ai/cuad_evaluator.py`  
**Effort:** High | **Demo impact:** Very High  

CUAD's `CUAD_v1.json` contains expert-annotated clause labels for the same
contracts we're extracting. Run a comparison at demo time:

```
Our extractor found: 28/34 expert-labelled clauses ← say this number out loud
```

Judges respond to concrete accuracy metrics more than feature descriptions.
This is a one-time evaluation script, not production code.

---

## Component 3 — Dependency Graph

### 6. Smart Pair Prioritisation for Component 4
**File to edit:** `graph/edge_analyzer.py` — modify `find_topic_pairs()`  
**Effort:** Medium | **Demo impact:** High  

Right now `find_topic_pairs()` returns all 140 pairs blindly. Rank them by
graph risk before handing off, then cap at top 20:

| Priority | Condition | Reason |
|----------|-----------|--------|
| 1 | Cross-document edge exists | SOW explicitly references MSA section |
| 2 | One clause is a HUB (in-degree ≥ 3) | High cascading impact |
| 3 | Clause is near a cycle node | Drafting error zone |
| 4 | Generic same-type pair | Low priority, mostly noise |

This cuts Component 4 API calls by ~85% while sending it the most dangerous
pairs first. Algorithmically sophisticated — judges notice.

---

### 7. Contract Health Score
**File to edit:** `graph/graph_serializer.py` — add to `graph_to_json()` return  
**Effort:** Low | **Demo impact:** Very High  

Compute a single 0–100 score and include it in the serialised output:

```python
score = 100
score -= 20 * len(cycles)          # each circular reference
score -= 10 * len(override_chains) # each unresolved multi-hop override
score -= 5  * missing_exhibits     # each missing exhibit reference
score -= 2  * len(hub_clauses)     # each hub clause (high blast radius)
health_score = max(0, score)
```

Add `"health_score": health_score` to the `stats` dict. Gives the demo a
clear narrative: *"A perfect contract scores 100. This one scores 68 — here's
why."*

---

### 8. Impact Radius per Clause
**File to edit:** `graph/edge_analyzer.py` — new `get_impact_radius()` function  
**Effort:** Low | **Demo impact:** High  

For any selected clause node, use `nx.descendants()` to compute all clauses
that depend on it. Surface this in the side panel when a judge clicks a node:

```
"If § 3.1 is wrong or contradicted, it cascades to these 7 clauses:
 SOW-3.2, SOW-4.1, MSA-5.1, ..."
```

```python
def get_impact_radius(graph: nx.DiGraph, node_id: str) -> list:
    return list(nx.descendants(graph, node_id))
```

---

### 9. Weighted Risk Edges After Component 4
**File to edit:** `graph/graph_serializer.py` — add edge weight from Component 4 results  
**Effort:** Medium | **Demo impact:** Medium  

Once Component 4 returns contradictions, feed them back into the graph:

- Contradiction edges → thick red solid lines (`width: 4`, `color: #E24B4A`)
- Override edges → dashed orange (`dashes: [6,3]`, `color: #F59E0B`)
- Normal reference edges → thin grey (current default)

The graph becomes a real risk heat map rather than just a structural diagram.

---

### 10. Graph Export to DOT / PDF
**File to edit:** `graph/graph_serializer.py` — new `export_graph_pdf()` function  
**Effort:** Low | **Demo impact:** Medium  

One-line export using pydot (requires `pip install pydot`):

```python
import networkx.drawing.nx_pydot as nx_pydot
nx_pydot.to_pydot(graph).write_pdf("contract_graph.pdf")
```

Physical PDF deliverable for the legal team. Impressive in a demo — download
button → PDF opens with the full dependency graph.

---

## Implementation Order (after integration)

| # | Improvement | Effort | Impact | Implements PS Requirement |
|---|-------------|--------|--------|--------------------------|
| 6 | Smart pair prioritisation | Medium | Very High | Contradiction detection accuracy |
| 1 | Quantitative pre-filter | Low | Very High | Contradiction detection (fast path) |
| 2 | Obligation party + strength | Low | High | "Parse obligations" |
| 7 | Health score | Low | Very High | Risk summary |
| 8 | Impact radius | Low | High | "Resolve nested conditions" |
| 3 | Section hierarchy | Medium | Medium | "Section hierarchy" in citations |
| 9 | Weighted risk edges | Medium | Medium | Visual risk heat map |
| 4 | Streaming output | Medium | High | Demo UX |
| 10 | Graph PDF export | Low | Medium | Legal team deliverable |
| 5 | CUAD accuracy number | High | Very High | Measurable accuracy metric |

> Start with #6 and #1 — they directly reduce Component 4 latency and quota
> usage, which benefits the whole team. Then #2 and #7 since they're pure
> logic with no dependencies.
