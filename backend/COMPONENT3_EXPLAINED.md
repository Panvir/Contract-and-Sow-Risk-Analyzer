# Component 3 — Clause Dependency Graph

> A complete technical explanation of what Component 3 does, why every part
> exists, and how all the pieces connect. Written so you can explain it to
> judges or teammates with confidence.

---

## What Is Component 3?

Component 3 takes the list of clause objects from Component 2 and builds a
**dependency graph** — a visual map of how every clause in the contract relates
to every other clause.

**Input:** List of clause dicts from Component 2 (e.g. 150 clauses)
**Output:** A NetworkX graph + analysis results + Vis.js-ready JSON for the frontend

Think of it like a city map. Every clause is a building (a node). Every time
one clause says "see Section 4.1" or "as per Section 8.2", that becomes a
road (an edge/arrow) connecting the two buildings.

```
Component 2 output         Component 3 output
(150 clause dicts)   →     Graph with 150 nodes, 46 edges
                           + cycle detection
                           + hub clause analysis
                           + cross-document edge tagging
                           + Vis.js JSON for the UI
```

---

## Why Is It Necessary?

Legal contracts are not a flat list of independent rules. Clauses reference,
override, and depend on each other. A lawyer reading a 50-page contract cannot
manually track all these dependencies. Three specific problems a graph solves:

### Problem 1 — Circular References (Drafting Errors)

```
§ 4.1 says: "See Section 8.2 for payment disputes."
§ 8.2 says: "Payment disputes are handled per Section 4.1."
```

These two clauses point at each other infinitely. A lawyer can never resolve
which one governs. No keyword search finds this — only a graph algorithm can
detect the loop. Component 3 flags this as a **CRITICAL** drafting error.

### Problem 2 — Hidden Cross-Document Conflicts

```
MSA § 4.1: "Customer shall pay within 30 days."
SOW § 2.2: "Notwithstanding Section 4.1 of the MSA, payment is due in 45 days."
```

The SOW is overriding the MSA. Without a graph connecting these two clauses
via the reference "Section 4.1", this conflict is invisible. Component 3
surfaces it as a **cross-document edge** for Component 4 to analyse.

### Problem 3 — High-Impact (Hub) Clauses

If § 3.2 is referenced by 4 other clauses, and § 3.2 has an error, all 4
downstream clauses are affected. A flat list cannot show this. The graph
immediately identifies § 3.2 as a **hub clause** with HIGH severity.

---

## Files and Their Roles

```
backend/graph/
├── graph_builder.py      ← builds the NetworkX graph from clause list
├── cycle_detector.py     ← finds circular references (drafting loops)
├── edge_analyzer.py      ← cross-doc edges, hubs, overrides, topic pairs
├── graph_serializer.py   ← converts graph to Vis.js-ready JSON
└── test_component3.py    ← end-to-end test using real CUAD contracts
```

---

## Core Concept — What Is a Directed Graph?

A **directed graph** (DiGraph) has:
- **Nodes** — individual items (here: clauses)
- **Edges** — directional connections between items (here: references)

The direction matters:
```
SOW-2.2  ──→  MSA-4.1
```
This means SOW § 2.2 references MSA § 4.1. The arrow goes from the clause
that contains the reference, to the clause being referenced.

A **DAG** (Directed Acyclic Graph) is a graph with NO loops. Most well-drafted
contracts should be DAGs. If a cycle exists, the contract has a drafting error.

---

## File 1: `graph_builder.py` — Building the Graph

**What it does:** Creates a NetworkX DiGraph from the clause list. Two-pass
construction: first add all nodes, then add all edges.

### Pass 1 — Add All Nodes

Every clause becomes a node. The node ID is:

```python
node_id = f"{document_type}-{section_number}"
# Examples: "MSA-4.1", "SOW-2.2", "MSA-8.2(a)"
```

Why prefix with document type? Because MSA and SOW can both have a § 4.1.
Without the prefix, they would be the same node — wrong. With the prefix:
- `MSA-4.1` — the MSA payment clause
- `SOW-4.1` — the SOW payment clause (completely different clause)

Each node stores all the clause data as attributes:
```
section_number, title, text, document_type,
clause_type, has_obligation, references_to
```

These attributes are read later by the serializer, cycle detector, and
edge analyzer.

### Pass 2 — Add Directed Edges

After all nodes exist, for each clause, look at its `references_to` list and
draw an edge to each referenced section:

```python
# If SOW-2.2 has references_to: ["4.1", "Exhibit B"]
# → Add edge: SOW-2.2 → MSA-4.1 (4.1 resolves to MSA-4.1)
# → Skip "Exhibit B" (not a graph node — it's an external document)
```

**How references are resolved** — `_resolve_reference()`:

1. Look up `"4.1"` in the `section_lookup` dictionary
2. If the same document has a `§ 4.1` → connect to same document (same-doc reference)
3. If same doc has no `§ 4.1` but the other doc does → cross-document reference
4. Named refs like `"Exhibit A"` are skipped (first character is not a digit)

```
"4.1"      → resolve → MSA-4.1 or SOW-4.1      (graph edge added)
"Exhibit A" → skip    → not a node              (no edge)
"8.2(a)"   → resolve → MSA-8.2(a)              (graph edge added)
```

### Visual Result

```
150 nodes (36 MSA + 114 SOW)
 46 edges connecting them

MSA-4.1 ──→ MSA-8.2
SOW-2.2 ──→ MSA-4.1   ← cross-document (blue)
SOW-3.1 ──→ SOW-2.3
MSA-99.1 ──→ MSA-99.2 ──→ MSA-99.1   ← cycle (CRITICAL)
```

---

## File 2: `cycle_detector.py` — Finding Drafting Loops

**What it does:** Scans the graph for circular references using
`nx.simple_cycles()`.

### What is a Cycle?

A cycle is when following edges eventually brings you back to the start:

```
MSA-99.1  →  MSA-99.2  →  MSA-99.1  (loop — never resolves)
```

In a legal contract this means two clauses govern each other. A judge or
arbitrator reading the contract cannot determine which one applies first —
the contract is self-contradictory. This is called a **drafting loop**.

### How Detection Works

```python
for cycle in nx.simple_cycles(graph):
    # nx.simple_cycles returns e.g. ["MSA-99.1", "MSA-99.2"]
    closed_path = cycle + [cycle[0]]
    # → ["MSA-99.1", "MSA-99.2", "MSA-99.1"]
```

`nx.simple_cycles` is a standard graph algorithm (Johnson's algorithm). It
exhaustively finds every loop in the graph, no matter how long or complex.
A 3-clause cycle (`A → B → C → A`) is found just as easily as a 2-clause
one.

### Output Format

```json
{
  "cycle_path":  ["MSA-99.1", "MSA-99.2", "MSA-99.1"],
  "node_ids":    ["MSA-99.1", "MSA-99.2"],
  "severity":    "CRITICAL",
  "length":      2,
  "description": "Circular reference detected (2 clauses): MSA-99.1 -> MSA-99.2 -> MSA-99.1. These clauses reference each other in a loop — the contract can never resolve which one governs."
}
```

### DAG Check

```python
def is_dag(graph) -> bool:
    return nx.is_directed_acyclic_graph(graph)
```

`True` = no cycles anywhere — the contract is structurally clean.
`False` = at least one cycle — flag for legal review.

This single boolean appears in the frontend as a health indicator:
`"Is clean DAG: False"` immediately tells the lawyer something is wrong.

---

## File 3: `edge_analyzer.py` — Four Types of Analysis

This is the most feature-rich file. It has four independent analysis functions,
each answering a different question about the graph.

---

### Function 1 — `tag_cross_document_edges()` — Which SOW clauses reference the MSA?

**The question:** Where does the SOW explicitly point back to the MSA?

When a SOW clause references an MSA section, that edge crosses document
boundaries. These are the most legally significant connections — they are
where SOW terms attempt to modify or override MSA terms.

```python
for src, tgt in graph.edges():
    src_doc = graph.nodes[src]["document_type"]   # "SOW"
    tgt_doc = graph.nodes[tgt]["document_type"]   # "MSA"
    if src_doc != tgt_doc:
        # Cross-document edge found
        data["edge_type"] = "cross_document"
```

**Output example:**
```json
[
  {
    "clause_a": { "section_number": "2.2", "document_type": "SOW",
                  "clause_type": "payment", "text": "Notwithstanding..." },
    "clause_b": { "section_number": "4.1", "document_type": "MSA",
                  "clause_type": "payment", "text": "Customer shall pay..." }
  }
]
```

These pairs go directly to Component 4 for contradiction analysis.
In the Vis.js graph, cross-document edges are drawn in **blue**.

---

### Function 2 — `find_topic_pairs()` — Which MSA and SOW clauses cover the same topic?

**The question:** For every clause type, which MSA clause and SOW clause
both cover the same legal topic?

This is the main input for Component 4's contradiction detection.

```python
# Group by clause_type
payment clauses:
  MSA: [§ 4.1, § 4.2]
  SOW: [§ 2.2, § 2.3]

# Pair every MSA with every SOW of the same type
→ (MSA-4.1, SOW-2.2)
→ (MSA-4.1, SOW-2.3)
→ (MSA-4.2, SOW-2.2)
→ (MSA-4.2, SOW-2.3)
```

`other` type clauses are skipped — they rarely contradict each other in legally
meaningful ways and keeping them would flood Component 4 with noise.

**Output example:**
```json
[
  {
    "clause_a": { "section_number": "4.1", "document_type": "MSA",
                  "clause_type": "payment", "text": "...30 days..." },
    "clause_b": { "section_number": "2.2", "document_type": "SOW",
                  "clause_type": "payment", "text": "...45 days..." }
  },
  {
    "clause_a": { "section_number": "8.1", "document_type": "MSA",
                  "clause_type": "termination", "text": "...60 days notice..." },
    "clause_b": { "section_number": "3.1", "document_type": "SOW",
                  "clause_type": "termination", "text": "...30 days notice..." }
  }
]
```

For a real contract this typically produces **140 pairs**. Component 4 checks
each pair for contradictions.

---

### Function 3 — `find_hub_clauses()` — Which clauses does everything depend on?

**The question:** Which clauses are referenced by the most other clauses?

A hub clause is like a load-bearing wall in a building. If it has a problem,
everything that references it is affected too.

```python
# Count how many edges point INTO each node (in-degree)
in_degrees = dict(graph.in_degree())

# SOW-3.2 is referenced by 4 other clauses → in_degree = 4 → HIGH severity
# SOW-2.3 is referenced by 3 other clauses → in_degree = 3 → HIGH severity
# SOW-4.8 is referenced by 3 other clauses → in_degree = 3 → HIGH severity
```

Severity thresholds:
- `in_degree >= 3` → **HIGH** — many clauses depend on this one
- `in_degree 1-2`  → **MEDIUM** — some dependency
- `in_degree = 0`  → not a hub — nothing references it

**Output example:**
```json
[
  {
    "node_id":        "SOW-3.2",
    "section_number": "3.2",
    "document_type":  "SOW",
    "clause_type":    "payment",
    "referenced_by":  4,
    "severity":       "HIGH",
    "description":    "SOW § 3.2 is referenced by 4 other clauses. Any error or contradiction here cascades to 4 dependent clauses."
  }
]
```

In the Vis.js graph, hub nodes appear in **amber/yellow** so they visually
stand out as high-impact nodes.

---

### Function 4 — `find_override_chains()` — Multi-hop Notwithstanding chains

**The question:** Are there chains of overrides that span 3 or more clauses?

A 1-hop override is simple: "SOW-A overrides MSA-B" via a "Notwithstanding"
clause. But what if MSA-B itself overrides MSA-C? Then SOW-A indirectly
affects MSA-C — a 2-hop chain that a human reviewer would almost certainly miss.

```
SOW-2.2 → "Notwithstanding MSA-4.1..."
MSA-4.1 → "Notwithstanding MSA-3.1..."

Result: SOW-2.2 indirectly overrides MSA-3.1 (2-hop chain)
```

Detection uses a separate override-only graph built from "Notwithstanding"
mentions in clause text:

```python
nw_pattern = re.compile(
    r"[Nn]otwithstanding\s+(?:Section|Clause|Article|§)\s*([\d\.]+)"
)
# Scan every clause's text for this pattern
# Build override_graph: add edge src → tgt for each match
# Find chains: any node with 2+ reachable descendants via override edges
```

**Output example:**
```json
{
  "type":       "OVERRIDE_CHAIN",
  "severity":   "HIGH",
  "chain_path": ["SOW-2.2", "MSA-4.1", "MSA-3.1"],
  "length":     3,
  "description": "Multi-hop override chain (3 clauses): SOW-2.2 -> MSA-4.1 -> MSA-3.1. The first clause indirectly overrides 2 downstream clauses."
}
```

---

### Function 5 — `get_topological_order()` — Recommended Reading Order

**The question:** If the graph has no cycles, in what order should you read
the clauses so you always understand a clause before you read the ones that
depend on it?

```python
try:
    return list(nx.topological_sort(graph))
except nx.NetworkXUnfeasible:
    return None  # has cycles — topological sort undefined
```

If the contract is a clean DAG, this returns something like:
```
["MSA-1.1", "MSA-1.2", "MSA-3.1", "MSA-4.1", "SOW-2.1", "SOW-2.2", ...]
```

Returns `None` if cycles exist — you cannot define a reading order for a
circular dependency.

---

## File 4: `graph_serializer.py` — Packaging for the Frontend

**What it does:** Converts the NetworkX graph (Python object) into a plain
JSON dictionary that the Vis.js JavaScript library can render as an
interactive visual graph in the browser.

### Node Colour Logic

Every node gets a colour based on its most severe status:

```
Priority order (highest → lowest):

1. DARK RED  (#8B0000) — node is in a circular reference cycle
2. RED       (#E24B4A) — node has a detected risk/contradiction
3. AMBER     (#F59E0B) — node is a hub clause (referenced by many)
4. GREY      (#6B7280) — financial table node
5. PURPLE    (#7F77DD) — normal MSA clause
6. TEAL      (#1D9E75) — normal SOW clause
```

A cycle node that is ALSO a hub gets dark red — the most severe wins.

### Edge Style Logic

```
Grey thin solid   — normal same-document reference
Blue thick solid  — cross-document reference (SOW → MSA)
Red dashed        — "Notwithstanding" override edge
```

### Node Object (what Vis.js receives for each node)

```json
{
  "id":             "SOW-3.2",
  "label":          "SOW\n§ 3.2",
  "title":          "Payment Schedule",
  "text":           "Full clause text...",
  "document_type":  "SOW",
  "clause_type":    "payment",
  "section_number": "3.2",
  "has_obligation": true,
  "in_cycle":       false,
  "has_risk":       false,
  "is_hub":         true,
  "color":          { "background": "#F59E0B", "border": "#b45309", "font": { "color": "#fff" } },
  "shape":          "box"
}
```

The `title` field becomes the tooltip when a judge hovers over a node.
The `text` field populates the side panel when they click on it.

### The Final JSON Structure

```json
{
  "nodes": [ ...150 node objects... ],
  "edges": [ ...46 edge objects... ],
  "circular_references": [
    {
      "cycle_path": ["MSA-99.1", "MSA-99.2", "MSA-99.1"],
      "severity": "CRITICAL",
      "description": "..."
    }
  ],
  "hub_clauses": [
    { "node_id": "SOW-3.2", "referenced_by": 4, "severity": "HIGH" },
    { "node_id": "SOW-2.3", "referenced_by": 3, "severity": "HIGH" }
  ],
  "is_dag": false,
  "stats": {
    "total_nodes":          150,
    "total_edges":           46,
    "cross_document_edges":   4,
    "cycle_count":            1,
    "hub_count":              5,
    "msa_clauses":           36,
    "sow_clauses":          114
  }
}
```

This single JSON object is what the frontend receives from the API. The
`nodes` and `edges` arrays go directly into `new vis.Network(...)`.

---

## How All Files Connect — Full Data Flow

```
Component 2 output: [clause_dict × 150]
         │
         ▼
graph_builder.py: build_graph(clauses)
  ├── Pass 1: add 150 nodes (MSA-4.1, SOW-2.2, ...)
  ├── Build section_lookup dict
  └── Pass 2: add 46 directed edges from references_to
         │
         ▼
  NetworkX DiGraph (150 nodes, 46 edges)
         │
         ├──→ cycle_detector.py: find_cycles(graph)
         │    └── nx.simple_cycles() → 1 cycle found
         │        Returns: [{ cycle_path, severity: "CRITICAL", ... }]
         │
         ├──→ edge_analyzer.py:
         │    ├── tag_cross_document_edges(graph) → 4 blue edges + 4 pairs for Comp 4
         │    ├── find_topic_pairs(clauses)        → 140 pairs for Comp 4
         │    ├── find_hub_clauses(graph)          → 5 amber nodes
         │    ├── find_override_chains(graph)      → 0 multi-hop chains (real contract)
         │    └── get_topological_order(graph)     → None (has cycles)
         │
         └──→ graph_serializer.py: graph_to_json(graph, cycles)
              ├── Colour every node (cycle > risk > hub > financial > doc type)
              ├── Style every edge (grey / blue / red-dashed)
              └── Returns: { nodes, edges, circular_references,
                             hub_clauses, is_dag, stats }
                  ↓
              Frontend Vis.js renders the interactive graph
```

---

## What Component 3 Hands Off to Other Components

### → Component 4 (Contradiction Detection)

```python
# These two lists come from edge_analyzer.py
cross_doc_pairs = tag_cross_document_edges(graph)   # 4 pairs
topic_pairs     = find_topic_pairs(clauses)          # 140 pairs

# Component 4 sends each pair to Gemini:
# "Does MSA-4.1 contradict SOW-2.2? They both cover payment terms."
```

Component 4 gets 144 pairs total. Each pair has both clause texts. Gemini
reads both and says whether they contradict.

### → Frontend (Vis.js Graph)

```python
graph_json = graph_to_json(graph, cycles)
# → sent as HTTP response to the browser
# → browser calls: new vis.Network(container, graph_json, options)
# → interactive clickable graph appears
```

---

## Common Questions

### Why NetworkX and not a custom graph structure?

NetworkX is a mature Python graph library with built-in implementations of
every algorithm needed: `simple_cycles`, `is_directed_acyclic_graph`,
`topological_sort`, `ancestors`, `descendants`, `in_degree`. Building these
from scratch would take weeks and be less reliable.

### Why a directed graph and not undirected?

Direction tells us WHO depends on WHOM. `SOW-2.2 → MSA-4.1` means the SOW
depends on the MSA section — not the other way around. This asymmetry is
legally important: the MSA is the governing document. If there is a
contradiction, the MSA wins. The direction of the edge tells us which clause
is "subordinate."

### Why two passes in graph_builder.py?

If we tried to add edges in a single pass, some edges would point to nodes
that haven't been created yet (because the referenced clause appears later in
the list). By adding ALL nodes first in pass 1, pass 2 can always find the
target node when adding an edge.

### What happens if a referenced section doesn't exist in the contract?

`_resolve_reference()` returns an empty list → no edge is added. The missing
reference is not flagged here — that is the job of Component 4's missing
exhibit detection (a different feature).

---

## How to Run Component 3 Standalone

```bash
cd backend

# Windows: set UTF-8 first
$env:PYTHONIOENCODING="utf-8"

python graph/test_component3.py
```

Expected output:
```
Component 3 — Dependency Graph Tests
============================================================
Loading CUAD clauses (cache hit expected)...
  Loading MSA: ABILITYINC_06_15_2020-EX-4.25-SERVICES AGREEMENT.txt
[Extractor] Cache hit — 34 clauses returned instantly
  Loading SOW: ACCURAYINC_09_01_2010-EX-10.31-DISTRIBUTOR AGREEMENT.txt
[Extractor] Done — 114 total clauses

[Test 1] Graph build    → 150 nodes, 46 edges         [PASS]
[Test 2] Cycle detection → 1 cycle found              [PASS]
[Test 3] Edge analysis  → 4 cross-doc, 140 pairs, 5 hubs [PASS]
[Test 4] Serialization  → 150 nodes, 46 edges in JSON [PASS]

All Component 3 tests passed!
```

The test injects two artificial cycle clauses (§ 99.1 ↔ § 99.2) because real
contracts rarely have cycles — we need one in tests to verify the detector
works. All other clauses and edges are real data from CUAD contracts.
