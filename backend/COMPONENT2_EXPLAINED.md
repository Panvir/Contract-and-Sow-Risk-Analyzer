# Component 2 — AI Clause Extraction Engine

> A complete technical explanation of what Component 2 does, why every part
> exists, and how all the pieces connect. Written for someone who built it and
> needs to explain or extend it confidently.

---

## What Is Component 2?

Component 2 is the **AI brain** of the Contract Risk Analyzer. Its job is to
take a raw legal contract (a wall of text) and transform it into a structured
list of **clause objects** — each clause having a type, section number, full
text, cross-references, and whether it creates a binding obligation.

**Input:** Raw contract text (from Component 1's parser)  
**Output:** A list of structured clause dictionaries, ready for Component 3 (graph) and Component 4 (contradiction detection)

Without Component 2, all other components are useless — Component 3 cannot
build a dependency graph without knowing what the clauses are, and Component 4
cannot find contradictions without knowing what each clause says.

---

## Why Is It Hard Without AI?

Legal contracts are not structured data. They are written in natural language
with:

- Nested sections and sub-sections (`§ 4.1(a)(ii)`)
- Deliberate ambiguity and complex sentence structures
- Implicit references ("as specified above", "notwithstanding the foregoing")
- 100+ different clause types with overlapping language
- Tables embedded inside prose (penalty schedules, fee structures)
- Inconsistent numbering styles across firms (`Article III`, `3.`, `SECTION 3`)

A rule-based keyword matcher would fail on any moderately complex contract.
Component 2 uses Gemini — a large language model — to understand the legal
intent of each clause, not just its surface words.

---

## Files and Their Roles

```
backend/ai/
├── clause_extractor.py   ← main entry point — orchestrates everything
├── gemini_client.py      ← talks to the Gemini API
├── prompts.py            ← builds the instruction prompt for Gemini
├── ledgar_loader.py      ← loads real clause examples from the LEDGAR dataset
├── reference_finder.py   ← finds cross-references with regex
├── table_detector.py     ← extracts financial tables before Gemini sees them
└── cache.py              ← disk cache so same file = instant result
```

---

## The Pipeline — Step by Step

When `extract_clauses()` is called, it runs through these steps in order:

```
Contract text
     │
     ▼
[Step 0] Cache check — have we seen this exact file before?
     │  YES → return cached clauses instantly (0.04s)
     │  NO  → continue
     ▼
[Step 1] Strip financial tables — extract before Gemini sees them
     │
     ▼
[Step 2] Split into chunks at section boundaries (not arbitrary positions)
     │
     ▼
[Step 3] Send each chunk to Gemini with LEDGAR few-shot examples
     │
     ▼
[Step 4] Deduplicate + enrich cross-references with regex
     │
     ▼
[Step 5] Re-attach financial tables as their own clause objects
     │
     ▼
     Output: list of clause dicts
```

---

## File 1: `clause_extractor.py` — The Orchestrator

**What it does:** Coordinates all the other modules. Takes the contract,
decides how to split it, sends it to Gemini, and assembles the final result.

**Key constants:**

| Constant | Value | Reason |
|----------|-------|--------|
| `CHUNK_SIZE` | 12,000 chars | Stays well inside Gemini's context limit, keeps each call fast |
| `MAX_WORKERS` | 1 | Free tier has 15 RPM limit. Change to 3 on a paid account. |

### Why chunking?

A long contract (50+ pages) has 100,000+ characters. Sending it all in one
Gemini call is unreliable — the model may miss sections near the end (a known
issue called "lost in the middle"). Splitting into ~12,000 char chunks and
sending each separately gives more reliable extraction.

### Why section-boundary splitting?

Naive chunking at exactly N characters will cut a clause in half mid-sentence.
`_split_at_sections()` uses a regex to find section heading lines and only
splits there:

```python
_SECTION_HEADING = re.compile(
    r"(?m)^(?=#{1,4}\s|\d{1,2}\.\s|\bArticle\s+[IVXLC\d]+|\bSection\s+\d)",
)
```

This matches:
- Markdown headings (`# Introduction`, `## 4.1 Payment`)
- Numbered sections (`4.`, `12.`)
- `Article III`, `Article 5`
- `Section 4`, `Section 12`

The result: every chunk starts at a legal section boundary. No clause is ever
split across two Gemini calls.

### The output format — a Clause Object

Every clause Gemini returns has this shape:

```json
{
  "section_number": "4.1",
  "title": "Payment Terms",
  "text": "All invoices shall be paid within thirty (30) days...",
  "document_type": "MSA",
  "clause_type": "payment",
  "references_to": ["8.2", "Exhibit A"],
  "has_obligation": true
}
```

| Field | What it means |
|-------|---------------|
| `section_number` | The `§ 4.1` identifier from the contract. Component 3 uses this to build graph nodes. |
| `title` | Section heading. Used as the node label in the Vis.js graph. |
| `text` | Full clause text verbatim. Component 4 reads this to detect contradictions. |
| `document_type` | `"MSA"` or `"SOW"` — which contract this came from. Critical for cross-doc analysis. |
| `clause_type` | One of 11 types (see below). Used to pair MSA clauses with SOW clauses of the same type. |
| `references_to` | List of section numbers this clause points to. Becomes graph edges in Component 3. |
| `has_obligation` | `true` if the clause creates a binding duty ("shall", "must"). Used for risk flagging. |

### The 11 Clause Types

```
payment         — fee terms, invoice, billing schedules
termination     — how/when the contract ends
liability       — indemnification, who bears responsibility
liability_cap   — maximum liability limits
confidentiality — NDA-style obligations, data handling
ip              — intellectual property ownership, licensing
governing_law   — which state/country's law applies
warranties      — guarantees about quality or fitness
dispute         — arbitration, mediation, jurisdiction
non_compete     — non-solicitation, non-disparagement
other           — anything else (boilerplate, definitions)
```

---

## File 2: `gemini_client.py` — The API Wrapper

**What it does:** Handles all communication with the Gemini API, including
retry logic for rate limits.

### Why `google-genai` and not `google-generativeai`?

The `google-generativeai` package is deprecated. The new SDK is `google-genai`
(`from google import genai`). The old package would raise import errors on
newer setups.

### Why JSON mode?

```python
_JSON_CONFIG = types.GenerateContentConfig(
    response_mime_type="application/json",
    max_output_tokens=8192,
)
```

Setting `response_mime_type="application/json"` tells Gemini to **guarantee**
its response is valid JSON. Without this, Gemini wraps the JSON in markdown
code fences (` ```json ... ``` `) which breaks `json.loads()`. With this flag,
`response.text` is always parseable directly — no regex stripping needed.

### Why `gemini-3.1-flash-lite`?

Multiple models were tested:

| Model | Result |
|-------|--------|
| `gemini-2.0-flash` | Daily quota exhausted on free tier |
| `gemini-2.5-flash` | 404 — not available to new users |
| `gemini-1.5-pro` | 404 on v1beta endpoint |
| `gemini-3.1-flash-lite` | **Works — separate quota bucket, fast** |

`gemini-3.1-flash-lite` is the model that reliably works on the free API key.

### Smart Rate-Limit Retry

When Gemini responds with HTTP 429 (rate limited), the error message contains
the exact wait time, e.g.: `"retry after 45 seconds"`. The client parses this
with regex instead of using a fixed sleep:

```python
def _parse_retry_delay(error_msg: str) -> int:
    m = re.search(r"retry[_ ](?:in|after)\s+(\d+)", error_msg, re.IGNORECASE)
    if m:
        return int(m.group(1)) + 2  # +2s buffer
    return 30  # safe default
```

This avoids sleeping too long (wasting demo time) or too short (hitting the
limit again immediately).

---

## File 3: `prompts.py` — Telling Gemini What to Do

**What it does:** Builds the full text instruction that gets sent to Gemini
for each chunk.

A Gemini prompt is just a string — but its quality directly determines
extraction accuracy. The prompt has three parts:

### Part 1 — Task definition

```
"Extract all clauses from this MSA contract.
Return a JSON array where each element is a clause object."
```

Clear, specific, tells Gemini exactly what format to return.

### Part 2 — LEDGAR few-shot examples

```
PAYMENT examples from real contracts:
  1. "All invoices shall be paid within thirty (30) days..."
  2. "Customer agrees to pay the fees set forth in Exhibit A..."

TERMINATION examples from real contracts:
  1. "Either party may terminate this Agreement upon 30 days written notice..."
  ...
```

These are real examples from the LEDGAR dataset (60,000 labelled legal
clauses). By showing Gemini what a `payment` clause actually looks like from
real contracts, we get far more consistent classification than just describing
the types in words. This is called **few-shot prompting**.

### Part 3 — Rules and constraints

```
RULES:
  - Include EVERY section, even boilerplate.
  - If clause says 'Notwithstanding Section X', add X to references_to.
  - Preserve exact section numbers as they appear in the document.
  - If no clear section number exists, use 'PREAMBLE' or 'RECITAL-N'.
```

These rules correct the most common Gemini mistakes — skipping boilerplate,
mishandling "Notwithstanding" references, and inventing section numbers.

---

## File 4: `ledgar_loader.py` — Real Training Data as Examples

**What it does:** Loads 2 real clause examples per type from the LEDGAR
dataset and stores them in memory for the prompt builder to use.

### What is LEDGAR?

LEDGAR is a public legal dataset containing ~60,000 clauses extracted from
real SEC-filed contracts, each labelled with a clause type. It was created by
Stanford and is used to train legal NLP models.

We use it differently — not to train anything, but to grab real examples of
each clause type and inject them into the Gemini prompt. This dramatically
improves classification accuracy without any model fine-tuning.

### The Arrow File Format

LEDGAR is stored in Apache Arrow stream format (HuggingFace's default):

```
ledgar/train/data-00000-of-00001.arrow   ← the clause data
ledgar/train/dataset_info.json           ← label name mapping
```

**Critical detail:** The file uses Arrow **stream** format, not file format.
This means you must use `pa.ipc.open_stream()` not `pa.ipc.open_file()`.
Using the wrong function raises `"Not an Arrow file"` error.

```python
reader = pa.ipc.open_stream(_ARROW_FILE)   # CORRECT
reader = pa.ipc.open_file(_ARROW_FILE)     # WRONG — raises ArrowInvalid
```

### Label Mapping

Arrow stores clause types as **integers** (0, 1, 2, ...). The human-readable
names are in `dataset_info.json`:

```json
{
  "features": {
    "label": {
      "names": ["Agreements", "Amendments", "Arbitration", "Assignments", ...]
    }
  }
}
```

`CLAUSE_TYPES` maps our internal names to LEDGAR's exact label names:

```python
CLAUSE_TYPES = {
    "payment":         "Payments",
    "termination":     "Terminations",
    "liability":       "Indemnifications",
    "liability_cap":   "Indemnity",
    "confidentiality": "Confidentiality",
    "ip":              "Intellectual Property",
    "governing_law":   "Governing Laws",
    "warranties":      "Warranties",
    "dispute":         "Arbitration",
    "non_compete":     "Non-Disparagement",
}
```

The names on the right must **exactly** match the strings in `dataset_info.json`
— a single character difference means no examples are found for that type.

### Loaded Once, Reused Forever

```python
# Bottom of ledgar_loader.py
LEDGAR_EXAMPLES = load_ledgar_examples()
```

This runs at Python import time — once per server startup. After that, every
call to `build_clause_extraction_prompt()` reads from the in-memory dict
`LEDGAR_EXAMPLES` with zero file I/O. Loading takes ~2 seconds once; every
subsequent prompt build takes microseconds.

---

## File 5: `reference_finder.py` — Cross-Reference Detection

**What it does:** Scans clause text with regex to find references to other
sections and documents. Used to enrich Gemini's output — Gemini sometimes
misses references, regex never does.

### Why Both AI and Regex?

Gemini populates `references_to` from understanding the text. Regex scans the
same text for patterns. The final references list is the **union** of both:

```python
merged = sorted(set(existing) | set(found))
```

If Gemini found `["8.2"]` and regex found `["4.1", "8.2"]`, the result is
`["4.1", "8.2"]`. Nothing is lost.

### Pattern Groups

**Numeric section references** — captures just the number, not the word:
```
"Section 4.1"   → "4.1"
"Clause 3"      → "3"
"Article 5.2"   → "5.2"
"§ 8.2(a)"      → "8.2(a)"
"Paragraph 2"   → "2"
```

**Named document references** — captures the full name:
```
"Exhibit A"     → "Exhibit A"    (not just "A")
"Schedule B-2"  → "Schedule B-2"
"Appendix C"    → "Appendix C"
"Annex 1"       → "Annex 1"
```

The named patterns capture the full string (e.g. `"Exhibit A"`) because just
capturing `"A"` would be meaningless and create false graph edges.

### Self-Reference Removal

A clause saying "as described in this Section 4.1" would produce `"4.1"` in
its own `references_to` — a self-loop in the graph. `remove_self_references()`
strips these:

```python
def remove_self_references(references, own_section):
    clean = own_section.rstrip(".")
    return [r for r in references if r.rstrip(".") != clean]
```

The `.rstrip(".")` handles the common case where section numbers appear with
a trailing period in the document (`"4.1."`) but without one in the reference
(`"4.1"`).

---

## File 6: `table_detector.py` — Financial Table Preservation

**What it does:** Detects and extracts Markdown tables from the contract text
before it goes to Gemini. Tables are returned as special clause objects.

### Why Extract Tables Before Sending to Gemini?

The Problem Statement explicitly requires:
> *"Preserve table structures for complex terms such as penalties, fees,
> milestones, and service levels."*

Gemini handles prose well but is unreliable with embedded Markdown tables — it
sometimes flattens the rows into a single string, losing the structure. By
extracting tables first, Component 1's PyMuPDF output (which preserves table
structure in Markdown) is saved intact before Gemini can corrupt it.

### What a Financial Table Clause Looks Like

```json
{
  "section_number": "TABLE-1",
  "title": "Financial Table",
  "text": "| Milestone | Amount | Due Date |\n|---|---|---|\n| Delivery | $50,000 | Q1 2024 |",
  "clause_type": "financial_table",
  "references_to": [],
  "is_financial": true,
  "char_offset": 4821
}
```

`is_financial` is `true` if the table contains words like `penalty`, `fee`,
`milestone`, `SLA`, `payment`, etc. Non-financial tables (e.g. a comparison
table) still get extracted but are marked `is_financial: false`.

In the Vis.js graph, financial table nodes appear in **grey** so they are
visually distinct from legal clause nodes.

---

## File 7: `cache.py` — Disk Cache for Demo Performance

**What it does:** Stores extraction results on disk, keyed by a hash of the
file contents. Same file → same hash → skip Gemini entirely.

### Why SHA-256 Hash?

The cache key is the **content hash** of the uploaded file, not the filename.
This means:
- Renaming a file does not invalidate the cache
- Uploading a different file with the same name correctly invalidates the cache
- Two identical files uploaded under different names share one cache entry

```python
def get_file_hash(file_path: str) -> str:
    h = hashlib.sha256()
    with open(file_path, "rb") as f:
        for chunk in iter(lambda: f.read(8192), b""):
            h.update(chunk)
    return h.hexdigest()[:20]   # first 20 chars is enough for uniqueness
```

### Cache File Location

```
backend/.clause_cache/
└── a3f7b2c1d4e5f6a7b8c9_MSA.json   ← {hash}_{doc_type}.json
└── a3f7b2c1d4e5f6a7b8c9_SOW.json
```

The `doc_type` is part of the key because the same file uploaded as MSA vs SOW
would produce different results (the `document_type` field inside every clause
changes).

### Demo Impact

First run: ~30 seconds (9 Gemini calls for a large contract)  
Second run: **0.04 seconds** (single JSON file read from disk)

For the hackathon demo, pre-run the analysis on the two CUAD demo contracts
before the presentation. The live demo will appear instant.

---

## How All Files Connect — Full Data Flow

```
User uploads contract.pdf
         │
         ▼
  Component 1 (not your code)
  Converts PDF → Markdown text with preserved tables
         │
         ▼
  extract_clauses(result, "MSA", file_path)
         │
         ├─── cache.py: get_file_hash(file_path)
         │              load_cached_clauses(hash, "MSA")
         │              → CACHE HIT: return immediately
         │              → CACHE MISS: continue below
         │
         ├─── table_detector.py: strip_tables_from_text(markdown)
         │    Returns: (clean_text_without_tables, [table_clause_objects])
         │
         ├─── _split_at_sections(clean_text, 12000)
         │    Returns: ["chunk1...", "chunk2...", ..., "chunk9..."]
         │
         ├─── For each chunk (parallel if MAX_WORKERS > 1):
         │    ├─── prompts.py: build_clause_extraction_prompt(chunk, "MSA")
         │    │    Reads: LEDGAR_EXAMPLES (already in memory from startup)
         │    │    Returns: full prompt string with few-shot examples
         │    │
         │    └─── gemini_client.py: call_gemini_json(prompt)
         │         Sends to: gemini-3.1-flash-lite with JSON mode
         │         Returns: list of raw clause dicts from Gemini
         │
         ├─── _deduplicate(all_clauses)
         │    Removes duplicate section numbers (same section in two chunks)
         │
         ├─── _enrich_references(clauses)
         │    For each clause:
         │    └─── reference_finder.py: find_references(clause.text)
         │         Merges regex findings with Gemini's findings
         │         Removes self-references
         │
         ├─── Append table_clause_objects to clause list
         │
         ├─── cache.py: save_cached_clauses(hash, "MSA", clauses)
         │
         └─── Return: [clause_dict, clause_dict, ..., table_clause_dict]
```

---

## Configuration — `config.py`

All paths are resolved relative to the `backend/` directory at startup:

```python
LEDGAR_DIR  → .../data/ledgar/
CUAD_DIR    → .../data/cuad/
CACHE_DIR   → backend/.clause_cache/
```

`GEMINI_API_KEY` is read from `backend/.env` via `python-dotenv`. The `.env`
file is never committed to git (it is in `.gitignore`). Use `.env.example` as
the template — it contains only a placeholder key.

---

## Common Errors and Their Fixes

| Error | Cause | Fix |
|-------|-------|-----|
| `Not an Arrow file` | Using `pa.ipc.open_file()` | Change to `pa.ipc.open_stream()` |
| `429 Resource exhausted` | Daily quota used up | Switch API key or wait until quota resets |
| `404 models/gemini-X not found` | Model not available to new users | Use `gemini-3.1-flash-lite` |
| `JSONDecodeError` | Gemini returned markdown fences | Ensure `response_mime_type="application/json"` is set |
| Self-references in `references_to` | `§ 4.1` clause has `"4.1"` in its own refs | `remove_self_references()` handles this |
| Trailing period in section number | `"4.1."` vs `"4.1"` mismatch | `.rstrip(".")` applied in both finder and dedup |
| `"Exhibit A"` → bare `"A"` | Wrong regex group | `_DOC_PATTERNS` capture full `"Exhibit A"` |
| Unicode error on Windows terminal | Box-drawing chars fail in cp1252 | Run `$env:PYTHONIOENCODING="utf-8"` first |

---

## How to Run Component 2 Standalone

```bash
cd backend

# Set UTF-8 encoding on Windows
$env:PYTHONIOENCODING="utf-8"

# Run the test script
python ai/test_component2.py
```

Expected output:
```
[LEDGAR] Loading few-shot examples...
[LEDGAR] Ready — 20 examples across 10 clause types
[Extractor] Cache hit — 34 clauses returned instantly
...
All Component 2 tests passed!
```

On the first run (no cache), the CUAD contract will be sent to Gemini in 9
chunks. On all subsequent runs, the cache hits instantly.

---

## What Component 2 Produces for Components 3 and 4

**For Component 3 (Dependency Graph):**
- `section_number` → becomes the graph node ID
- `document_type` → determines node colour (purple=MSA, teal=SOW)
- `references_to` → becomes directed edges in the graph
- `has_obligation` → used for risk flagging

**For Component 4 (Contradiction Detection):**
- `clause_type` → used to pair MSA payment clause vs SOW payment clause
- `text` → sent to Gemini for side-by-side contradiction analysis
- `document_type` → determines which clause is the "governing" one (MSA takes precedence)

Component 2 is the foundation. If its clause list is wrong or incomplete,
every downstream component is working with bad data.
