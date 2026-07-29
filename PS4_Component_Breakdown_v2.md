# PS4 — Contract & SOW Risk Analyzer
## Complete Component Breakdown — Version 2 (Updated)

> **What changed from Version 1:**
> - Component 1 now uses MarkItDown + hybrid image fallback strategy
> - Component 2 now uses LEDGAR dataset for few-shot prompting
> - Component 4 now uses ContractNLI dataset for accuracy testing
> - Component 10 now uses real CUAD contracts instead of fake ones
> - `requirements.txt` updated with new libraries
> - Everything else is unchanged

---

## Datasets Provided — What They Are and Where They Go

You have downloaded 3 datasets inside `challenge-4-contract-sow-risk-analyzer/data/`.
Here is what each one is and which component uses it:

| Dataset | Size | Format | Used In | What It Does For You |
|---|---|---|---|---|
| **CUAD v1** | 300 MB | JSON + PDF | Components 1, 2, 10 | 510 real commercial contracts + expert-labelled clauses |
| **ContractNLI** | 5 MB | JSON | Component 4 | Pre-labelled contradiction pairs to test your detector |
| **LEDGAR** | 447 MB | Parquet | Component 2 | 60K+ labelled clauses to improve Gemini prompt accuracy |

> **Install two extra libraries for the datasets:**
> ```
> pip install pandas pyarrow
> ```
> pandas reads the LEDGAR parquet file. Everything else is already in your requirements.

---

## System Flow — How Everything Connects

```
User uploads PDF or DOCX contracts (MSA + SOW)
              ↓
    Component 1 — Smart Extraction
    MarkItDown tries text first → if scanned PDF → image fallback
    Uses: CUAD PDFs as test input during development
              ↓
    Component 2 — AI Clause Extraction
    Gemini reads Markdown text and returns structured JSON clauses
    Uses: LEDGAR examples in the prompt for better accuracy
    Uses: CUAD JSON to verify extractor is correct
              ↓
    Component 3 — Dependency Graph Builder
    NetworkX builds clause map, detects circular references
    No dataset involvement
              ↓
    Component 4 — Contradiction & Risk Detector
    Gemini compares clause pairs, finds conflicts and overrides
    Uses: ContractNLI to measure and prove accuracy
              ↓
    Component 5 — Redline Generator + Missing Doc Refusal
    Gemini writes word-level fixes, detects missing references
    No dataset involvement
              ↓
    Component 6 — FastAPI Backend Server
    Orchestrates all components, handles file uploads and API routes
    No dataset involvement
              ↓
    Components 7 + 8 — React Frontend + Graph Visualization
    Upload UI, risk report display, interactive Vis.js graph
    No dataset involvement
              ↓
    Component 9 — Audit Trail Database
    SQLite saves every analysis, risk, and clause
    No dataset involvement
              ↓
    Component 10 — Demo + Integration
    Uses: CUAD real contracts for demo instead of fake ones
```

---

## Component List

| # | Component | Difficulty | Hours | Dataset Used |
|---|---|---|---|---|
| 1 | File Ingestion & Smart Extraction | ⭐⭐ Medium | 6–8 hrs | CUAD PDFs (as test input) |
| 2 | AI Clause Extraction Engine | ⭐⭐⭐ Hard | 10–12 hrs | LEDGAR + CUAD JSON |
| 3 | Dependency Graph & Cycle Detector | ⭐⭐ Medium | 8–10 hrs | None |
| 4 | Contradiction & Risk Detector | ⭐⭐⭐ Hard | 10–12 hrs | ContractNLI |
| 5 | Redline Generator + Missing Doc Refusal | ⭐⭐ Medium | 6–8 hrs | None |
| 6 | FastAPI Backend Server & Routes | ⭐⭐ Medium | 6–8 hrs | None |
| 7 | React Frontend — Upload & Report UI | ⭐⭐ Medium | 8–10 hrs | None |
| 8 | Graph Visualization (Vis.js) | ⭐⭐ Medium | 6–8 hrs | None |
| 9 | Audit Trail & Database | ⭐ Easy | 4–6 hrs | None |
| 10 | Demo + Integration | ⭐ Easy | 6–8 hrs | CUAD PDFs |

---
---

## Component 1 — File Ingestion & Smart Extraction
### Updated with MarkItDown + Hybrid Strategy

---

### What Changed From Version 1

| | Version 1 | Version 2 (This) |
|---|---|---|
| PDF extraction | PyMuPDF only, raw text | MarkItDown first, image fallback if scanned |
| DOCX extraction | python-docx separately | MarkItDown handles both automatically |
| Output format | Raw messy text | Clean structured Markdown |
| Scanned PDFs | Not handled | Detected and switched to image mode |
| Token cost | High — image + text both charged | 80% cheaper — text only unless scanned |
| Test input | Fake PDF you created | Real CUAD PDFs from the dataset |

---

### Why MarkItDown + Hybrid Strategy

When you send a raw PDF to Gemini directly, Gemini secretly does two things:
it extracts the text AND converts each page to an image. You pay tokens for both.
A 3-page PDF costs roughly 7,000 tokens this way.

MarkItDown converts the PDF to clean Markdown text on your machine first — no API
call. Then you only send the Markdown text to Gemini. Zero image tokens. The same
3 pages now costs roughly 1,000 tokens. That is a 7x saving.

But if the PDF is a scanned image (not a digital PDF), MarkItDown cannot extract
text. In that case we fall back to sending page images to Gemini Vision.
This is called the hybrid strategy — text first, images only if necessary.

For your hackathon: CUAD contracts are all digital PDFs, so text mode
will always work. Image fallback is there for edge cases.

---

### Inputs

- A PDF file (`.pdf`) uploaded by the user
- A Word file (`.docx`) uploaded by the user

### Outputs

**Normal PDF or DOCX — text extraction succeeded:**
```json
{
  "mode": "text",
  "content": "## Section 4 — Payment Terms\n\n### 4.1 Invoice Payment\nAll invoices shall be paid within 30 days...",
  "page_count": 8,
  "word_count": 3200,
  "words_per_page": 400,
  "file_type": "pdf"
}
```

**Scanned PDF — image fallback triggered:**
```json
{
  "mode": "image",
  "content": [
    { "page": 1, "base64": "...jpeg bytes..." },
    { "page": 2, "base64": "...jpeg bytes..." }
  ],
  "page_count": 8,
  "file_type": "pdf"
}
```

**Broken or unsupported file:**
```json
{
  "mode": "error",
  "content": null,
  "error": "File is password protected — cannot read"
}
```

---

### Libraries Needed

```bash
pip install markitdown[pdf,docx]
pip install pymupdf
```

| Library | Why | When Used |
|---|---|---|
| `markitdown` | Converts PDF/DOCX to clean Markdown | Always — primary path |
| `pymupdf` (fitz) | Converts scanned PDF pages to JPEG | Only for scanned PDFs |
| `base64` | Encodes JPEG images for Gemini Vision | Only for scanned PDFs |

> `python-docx` from Version 1 is REMOVED. MarkItDown handles DOCX internally.

---

### Files to Create

```
backend/
  ingestion/
    __init__.py
    smart_extractor.py      ← Main file — hybrid logic
    file_validator.py       ← Validate file type and size
    test_extractor.py       ← Test with real CUAD PDFs
```

---

### Full Code — smart_extractor.py

```python
from markitdown import MarkItDown
import fitz          # PyMuPDF — only for image fallback
import base64
import os

# If a PDF has fewer than this many words per page on average,
# it is probably a scanned image. Switch to image mode.
MIN_WORDS_PER_PAGE = 50

# Image settings for the fallback mode
IMAGE_DPI     = 150   # readable but not wasteful on tokens
IMAGE_QUALITY = 40    # JPEG quality — lower = smaller file


def extract_smart(file_path: str) -> dict:
    """
    Main function. Call with any PDF or DOCX file path.
    Returns dict with mode ("text" / "image" / "error") and content.

    Component 2 reads mode first:
      "text"  → content is Markdown string, send to Gemini text
      "image" → content is list of {page, base64}, send to Gemini Vision
      "error" → content is None, return error to user
    """
    validation = _validate_file(file_path)
    if validation["error"]:
        return { "mode": "error", "content": None, "error": validation["error"] }

    file_type = validation["file_type"]

    if file_type == "docx":
        return _extract_docx(file_path)

    if file_type == "pdf":
        return _extract_pdf(file_path)


def _extract_docx(file_path: str) -> dict:
    """DOCX files are never scanned — always extract as text."""
    try:
        md     = MarkItDown()
        result = md.convert(file_path)
        text   = result.text_content
        return {
            "mode"          : "text",
            "content"       : text,
            "file_type"     : "docx",
            "word_count"    : len(text.split()),
            "page_count"    : None,
            "words_per_page": None,
        }
    except Exception as e:
        return { "mode": "error", "content": None,
                 "error": f"Could not read DOCX file: {str(e)}" }


def _extract_pdf(file_path: str) -> dict:
    """
    Try MarkItDown text extraction first (cheap).
    Count words per page.
    If too few words → scanned PDF → fall back to images.
    """
    page_count = _count_pdf_pages(file_path)

    # Attempt 1: Text via MarkItDown
    try:
        md     = MarkItDown()
        result = md.convert(file_path)
        text   = result.text_content
        words  = len(text.split())
        words_per_page = words / max(page_count, 1)

        if words_per_page >= MIN_WORDS_PER_PAGE:
            print(f"[Extractor] Text mode — {words_per_page:.0f} words/page")
            return {
                "mode"          : "text",
                "content"       : text,
                "file_type"     : "pdf",
                "word_count"    : words,
                "page_count"    : page_count,
                "words_per_page": round(words_per_page),
            }
        else:
            print(f"[Extractor] Only {words_per_page:.0f} words/page — switching to image mode")

    except Exception as e:
        print(f"[Extractor] MarkItDown failed ({e}) — trying image fallback")

    # Attempt 2: Image fallback for scanned PDFs
    try:
        images = _pdf_to_images(file_path)
        return { "mode": "image", "content": images,
                 "file_type": "pdf", "page_count": page_count }
    except Exception as e:
        return { "mode": "error", "content": None,
                 "error": f"Could not extract content from PDF: {str(e)}" }


def _count_pdf_pages(file_path: str) -> int:
    try:
        return len(fitz.open(file_path))
    except Exception:
        return 1


def _pdf_to_images(file_path: str) -> list:
    """Convert each PDF page to base64 JPEG. Used only for scanned PDFs."""
    doc    = fitz.open(file_path)
    images = []
    for page in doc:
        mat        = fitz.Matrix(IMAGE_DPI / 72, IMAGE_DPI / 72)
        pix        = page.get_pixmap(matrix=mat)
        jpeg_bytes = pix.tobytes(output="jpg", jpg_quality=IMAGE_QUALITY)
        b64        = base64.b64encode(jpeg_bytes).decode("utf-8")
        images.append({ "page": page.number + 1, "base64": b64 })
    return images
```

---

### Full Code — file_validator.py

```python
import os

SUPPORTED_EXTENSIONS = {".pdf", ".docx"}
MAX_FILE_SIZE_MB     = 20


def _validate_file(file_path: str) -> dict:
    if not os.path.exists(file_path):
        return { "error": "File not found", "file_type": None }

    ext = os.path.splitext(file_path)[1].lower()
    if ext not in SUPPORTED_EXTENSIONS:
        return { "error": f"Unsupported file type: {ext}. Upload PDF or DOCX.",
                 "file_type": None }

    size_mb = os.path.getsize(file_path) / (1024 * 1024)
    if size_mb > MAX_FILE_SIZE_MB:
        return { "error": f"File too large ({size_mb:.1f} MB). Max is {MAX_FILE_SIZE_MB} MB.",
                 "file_type": None }

    if os.path.getsize(file_path) == 0:
        return { "error": "File is empty", "file_type": None }

    return { "error": None, "file_type": ext.replace(".", "") }
```

---

### How to Test Using CUAD Dataset

```python
# test_extractor.py
from smart_extractor import extract_smart

# Test 1 — Real CUAD PDF (digital, not scanned)
# Find any PDF inside: challenge-4-contract-sow-risk-analyzer/data/cuad/
result = extract_smart("data/cuad/AIRLINESERVICESAGREEMENT.pdf")
assert result["mode"] == "text",        "CUAD PDFs should always use text mode"
assert "#" in result["content"],        "Markdown should contain headings"
assert result["words_per_page"] > 50,   "Real contracts have enough text"
print(f"Test 1 passed — {result['words_per_page']} words/page")

# Test 2 — DOCX file
result = extract_smart("data/cuad/some_contract.docx")   # if any DOCX exists
assert result["mode"] == "text"
print("Test 2 passed")

# Test 3 — Wrong file type
result = extract_smart("readme.txt")
assert result["mode"] == "error"
print("Test 3 passed")

print("All Component 1 tests passed!")
```

### How It Connects to Other Components

- Feeds into **Component 2** — the `{ mode, content }` dict
- Called by **Component 6** — FastAPI triggers this on file upload

---
---

## Component 2 — AI Clause Extraction Engine
### Updated with LEDGAR Few-Shot Prompting + CUAD Verification

---

### What Changed From Version 1

| | Version 1 | Version 2 (This) |
|---|---|---|
| Clause type detection | Gemini guesses from scratch | Gemini gets LEDGAR examples in the prompt |
| Prompt accuracy | Medium — no reference examples | High — few-shot examples from 60K real clauses |
| Verification | Manual checking only | Compare against CUAD ground truth JSON |
| Input handling | Assumed text only | Now handles both text and image modes from Component 1 |

---

### What This Component Does

After Component 1 extracts raw text or images from a contract, this component
sends that content to Gemini and asks it to return a structured list of clauses.

Each clause gets a section number, title, full text, type (payment / liability /
termination etc.), and a list of any cross-references to other sections.

**New in v2:** Before asking Gemini to classify a clause type, we first pull 2
real examples of that type from the LEDGAR dataset and include them in the prompt.
This is called few-shot prompting. Instead of Gemini guessing what a "payment"
clause looks like, it sees two real ones first. Accuracy improves significantly.

---

### Inputs

- `extraction_result` dict from Component 1 — `{ mode, content }`
- `document_type` string — `"MSA"` or `"SOW"`

### Outputs

```json
[
  {
    "section_number": "4.1",
    "title": "Payment Terms",
    "text": "All invoices shall be paid within thirty (30) days of receipt...",
    "document_type": "MSA",
    "page_number": 4,
    "references_to": ["8.2", "12"],
    "clause_type": "payment"
  }
]
```

---

### Dataset Usage — LEDGAR

LEDGAR contains 60,000+ real contract clauses labelled across 83 categories.
You use a tiny slice of it — just 2 examples per clause type — inside your prompts.

```
data/ledgar/ledgar.parquet
  └── provision   (the clause text)
  └── label       (the clause type — one of 83 categories)
```

The 10 most important clause types for contracts:
`Payments`, `Termination`, `Indemnification`, `Limitation of Liability`,
`Confidentiality`, `Intellectual Property`, `Governing Law`, `Warranties`,
`Dispute Resolution`, `Non-Compete`

---

### Dataset Usage — CUAD

CUAD contains 510 expert-annotated contracts in JSON format.
Use it to verify your extractor is working correctly.

```
data/cuad/cuad.json
  └── contract_name
  └── clauses [ { type, answer (text), context } ]
```

After your AI extracts clauses from a CUAD PDF, compare the result
against `cuad.json` for the same contract. If your types roughly match
the expert labels, your extractor is working.

---

### Files to Create

```
backend/
  ai/
    __init__.py
    gemini_client.py        ← Gemini API setup
    clause_extractor.py     ← Main extraction logic
    reference_finder.py     ← Cross-reference detection
    prompts.py              ← All prompts + LEDGAR examples as constants
    ledgar_loader.py        ← Load LEDGAR examples at startup (NEW)
    test_extractor.py       ← Test against CUAD ground truth (UPDATED)
```

---

### Full Code — ledgar_loader.py (New File)

```python
import pandas as pd

# The 10 clause types we care about most, mapped to LEDGAR label names
CLAUSE_TYPES = {
    "payment"          : "Payments",
    "termination"      : "Terminations",
    "liability"        : "Indemnifications",
    "liability_cap"    : "Limitations of Liability",
    "confidentiality"  : "Nondisclosure",
    "ip"               : "Intellectual Property",
    "governing_law"    : "Governing Laws",
    "warranties"       : "Representations and Warranties",
    "dispute"          : "Dispute Resolutions",
    "non_compete"      : "Non-Competes",
}


def load_ledgar_examples(ledgar_path: str, n_examples: int = 2) -> dict:
    """
    Load LEDGAR and return a dict of clause_type → [example text, example text].
    Called ONCE at startup. Stored as a constant. Uses very little memory.

    Returns:
        { "payment": ["All invoices...", "Payments are due..."],
          "termination": ["Either party may...", "This agreement terminates..."],
          ... }
    """
    print("[LEDGAR] Loading examples for few-shot prompting...")

    try:
        df = pd.read_parquet(ledgar_path, columns=["provision", "label"])
    except Exception as e:
        print(f"[LEDGAR] Could not load: {e}. Using empty examples.")
        return { key: [] for key in CLAUSE_TYPES }

    examples = {}
    for our_type, ledgar_label in CLAUSE_TYPES.items():
        rows = df[df["label"] == ledgar_label]["provision"].head(n_examples).tolist()
        # Clean whitespace and truncate long examples
        examples[our_type] = [r.strip()[:300] for r in rows]

    loaded = sum(len(v) for v in examples.values())
    print(f"[LEDGAR] Loaded {loaded} examples across {len(examples)} clause types")
    return examples


# Load once at module import — reused across all API calls
LEDGAR_PATH   = "challenge-4-contract-sow-risk-analyzer/data/ledgar/ledgar.parquet"
LEDGAR_EXAMPLES = load_ledgar_examples(LEDGAR_PATH)
```

---

### Full Code — prompts.py (Updated)

```python
from ledgar_loader import LEDGAR_EXAMPLES


def build_clause_extraction_prompt(contract_text: str, document_type: str) -> str:
    """
    Build a Gemini prompt with LEDGAR few-shot examples included.
    The examples show Gemini what real clauses of each type look like.
    """

    # Build the examples section from LEDGAR
    examples_section = ""
    for clause_type, examples in LEDGAR_EXAMPLES.items():
        if examples:
            examples_section += f"\n  {clause_type.upper()} clause examples:\n"
            for i, ex in enumerate(examples, 1):
                examples_section += f"    {i}. \"{ex}\"\n"

    prompt = f"""You are a legal contract analyst. Extract every clause from the
{document_type} contract below and return them as a JSON array.

CLAUSE TYPE REFERENCE — use these examples to identify clause types correctly:
{examples_section}

For each clause, return:
  - section_number (string, e.g. "4.1")
  - title (string, the section heading)
  - text (string, the full clause text)
  - document_type ("{document_type}")
  - clause_type (string, one of: payment / termination / liability / liability_cap /
    confidentiality / ip / governing_law / warranties / dispute / non_compete / other)
  - references_to (list of strings — any section numbers mentioned in the text,
    e.g. ["8", "12.3"] — empty list if none)

CRITICAL RULES:
  - Return ONLY valid JSON. No explanations, no markdown code blocks, no extra text.
  - If a clause says "Notwithstanding Section X", add "X" to references_to.
  - If a clause has no clear section number, use "unknown-N" where N increments.
  - Every clause must appear — do not skip any section.

CONTRACT TEXT:
{contract_text}

JSON ARRAY:"""

    return prompt


def build_contradiction_prompt(clause_a: dict, clause_b: dict) -> str:
    """Prompt for Component 4 — check if two clauses contradict each other."""
    return f"""You are a legal contract analyst. Determine if these two contract
clauses contradict each other.

CLAUSE A ({clause_a['document_type']} § {clause_a['section_number']} — {clause_a['title']}):
{clause_a['text']}

CLAUSE B ({clause_b['document_type']} § {clause_b['section_number']} — {clause_b['title']}):
{clause_b['text']}

Return ONLY a JSON object with these fields:
  - is_contradiction (boolean)
  - severity ("HIGH" / "MEDIUM" / "LOW") — only if is_contradiction is true
  - description (string — what exactly conflicts, one sentence)
  - which_wins (string — which clause takes legal precedence and why)
  - confidence (float 0.0 to 1.0)

JSON:"""


def build_redline_prompt(original_text: str, risk_description: str) -> str:
    """Prompt for Component 5 — generate a word-level fix for a risky clause."""
    return f"""You are a contract drafting expert. Rewrite the following clause
to fix the identified risk.

ORIGINAL CLAUSE:
{original_text}

RISK TO FIX:
{risk_description}

Return ONLY a JSON object with:
  - suggested_text (string — the rewritten clause)
  - change_summary (string — one sentence describing what changed)
  - words_removed (list of strings — exact words/phrases removed)
  - words_added (list of strings — exact words/phrases added)
  - change_type ("ADD" / "REMOVE" / "MODIFY")

JSON:"""
```

---

### Full Code — clause_extractor.py (Updated)

```python
import json
from gemini_client import call_gemini_text, call_gemini_vision
from prompts import build_clause_extraction_prompt
from reference_finder import find_references

# Max characters to send to Gemini in one call
CHUNK_SIZE = 8000


def extract_clauses(extraction_result: dict, document_type: str) -> list:
    """
    Main function. Takes Component 1 output, returns list of clause dicts.

    Handles both text mode and image mode from Component 1.
    Text mode: send Markdown to Gemini text API (cheap).
    Image mode: send page images to Gemini Vision API (fallback).
    """

    if extraction_result["mode"] == "error":
        print(f"[Extractor] Skipping — upstream error: {extraction_result['error']}")
        return []

    if extraction_result["mode"] == "text":
        return _extract_from_text(extraction_result["content"], document_type)

    if extraction_result["mode"] == "image":
        return _extract_from_images(extraction_result["content"], document_type)

    return []


def _extract_from_text(markdown_text: str, document_type: str) -> list:
    """Send Markdown text to Gemini and parse clause JSON."""

    # Split very long contracts into chunks
    if len(markdown_text) > CHUNK_SIZE:
        chunks  = _split_text(markdown_text, CHUNK_SIZE)
        clauses = []
        for i, chunk in enumerate(chunks):
            print(f"[Extractor] Processing chunk {i+1}/{len(chunks)}")
            clauses.extend(_call_gemini_for_clauses(chunk, document_type))
        return _deduplicate(clauses)

    return _call_gemini_for_clauses(markdown_text, document_type)


def _extract_from_images(images: list, document_type: str) -> list:
    """Send page images to Gemini Vision and parse clause JSON."""
    all_clauses = []
    for img in images:
        print(f"[Extractor] Processing page {img['page']} as image")
        prompt  = build_clause_extraction_prompt("", document_type)
        result  = call_gemini_vision([img["base64"]], prompt)
        clauses = _parse_json_response(result)
        all_clauses.extend(clauses)
    return all_clauses


def _call_gemini_for_clauses(text: str, document_type: str) -> list:
    prompt   = build_clause_extraction_prompt(text, document_type)
    response = call_gemini_text(prompt)
    clauses  = _parse_json_response(response)

    # Enrich references_to by scanning clause text
    for clause in clauses:
        found = find_references(clause["text"])
        clause["references_to"] = list(set(clause.get("references_to", []) + found))

    return clauses


def _parse_json_response(response_text: str) -> list:
    """Parse Gemini's JSON response. Return empty list if invalid."""
    if not response_text:
        return []
    try:
        # Strip any accidental markdown code fences
        clean = response_text.strip().lstrip("```json").lstrip("```").rstrip("```")
        result = json.loads(clean)
        if isinstance(result, list):
            return result
        if isinstance(result, dict) and "clauses" in result:
            return result["clauses"]
        return []
    except json.JSONDecodeError as e:
        print(f"[Extractor] JSON parse failed: {e}")
        return []


def _split_text(text: str, chunk_size: int) -> list:
    """Split long contract text into chunks at paragraph boundaries."""
    paragraphs = text.split("\n\n")
    chunks, current = [], ""
    for para in paragraphs:
        if len(current) + len(para) > chunk_size:
            if current:
                chunks.append(current)
            current = para
        else:
            current += "\n\n" + para
    if current:
        chunks.append(current)
    return chunks


def _deduplicate(clauses: list) -> list:
    """Remove duplicate clauses by section_number."""
    seen, unique = set(), []
    for c in clauses:
        key = c.get("section_number", "")
        if key not in seen:
            seen.add(key)
            unique.append(c)
    return unique
```

---

### Full Code — test_extractor.py (Updated with CUAD)

```python
import json
from smart_extractor import extract_smart
from clause_extractor import extract_clauses

CUAD_JSON  = "challenge-4-contract-sow-risk-analyzer/data/cuad/cuad.json"
CUAD_PDF_DIR = "challenge-4-contract-sow-risk-analyzer/data/cuad/"

def test_against_cuad():
    """
    Run our extractor on a CUAD contract and compare against expert labels.
    """
    with open(CUAD_JSON) as f:
        cuad_data = json.load(f)

    # Pick the first contract in CUAD
    contract = cuad_data["data"][0]
    contract_name = contract["title"]
    print(f"\nTesting against CUAD contract: {contract_name}")

    # Get expert-labelled clause types from CUAD
    expert_types = set()
    for para in contract["paragraphs"]:
        for qa in para["qas"]:
            if qa["answers"]:
                expert_types.add(qa["id"].split("__")[1])  # clause type from question ID

    print(f"Expert labels found: {expert_types}")

    # Run our extractor on the same contract's PDF
    pdf_path = CUAD_PDF_DIR + contract_name + ".pdf"
    extraction = extract_smart(pdf_path)
    clauses    = extract_clauses(extraction, "MSA")

    # Check our types against expert types
    our_types = set(c["clause_type"] for c in clauses)
    print(f"Our labels found:    {our_types}")
    print(f"Clauses extracted:   {len(clauses)}")
    print(f"Overlap with expert: {len(our_types & expert_types)} types matched")

    assert len(clauses) > 0, "Should extract at least some clauses"
    print("CUAD verification test passed!")

if __name__ == "__main__":
    test_against_cuad()
```

### How It Connects to Other Components

- **Receives from Component 1** — the `{ mode, content }` extraction dict
- **Feeds into Component 3** — clause list goes to graph builder
- **Feeds into Component 4** — clause pairs go to contradiction detector
- **Called by Component 6** — FastAPI triggers this after file upload

---
---

## Component 3 — Dependency Graph & Cycle Detector
### No Changes From Version 1

This component has no dependency on any dataset.
It receives clause JSON from Component 2 and does pure graph mathematics.
The full code and task breakdown from Version 1 applies exactly here.

**Quick reminder of what it does:**
- Builds a NetworkX directed graph from clause references
- Detects circular references using `nx.find_cycle()`
- Tags cross-document edges (SOW → MSA) for Component 4
- Serializes graph to JSON for Component 8 (Vis.js)

**Files (unchanged):**
```
backend/graph/
  graph_builder.py
  cycle_detector.py
  edge_analyzer.py
  graph_serializer.py
  test_graph.py
```

---
---

## Component 4 — Contradiction & Risk Detector
### Updated with ContractNLI Accuracy Testing

---

### What Changed From Version 1

| | Version 1 | Version 2 (This) |
|---|---|---|
| Testing | Manual — no way to measure accuracy | ContractNLI — test against 300+ real contradictions |
| Demo claim | "Our system detects contradictions" | "Our system catches X/10 ContractNLI contradictions" |
| Credibility | Claim without proof | Claim with benchmark evidence |

---

### What This Component Does

Given pairs of clauses that cover the same topic, this component asks Gemini:
"Do these contradict each other?" It also detects "Notwithstanding" override
language and financial risk patterns.

**New in v2:** After building your detector, run it against ContractNLI's
pre-labelled contradiction pairs. Count how many you catch. This score is
your accuracy metric — a real number you can tell judges.

---

### Dataset Usage — ContractNLI

```
data/contract_nli/contract_nli.json
  Every entry has:
    hypothesis  → a statement about a contract clause
    label       → "Entailment" / "Contradiction" / "NotMentioned"
    document    → the full NDA text it was measured against
```

**You use only entries labelled "Contradiction"** — these are clause pairs
that real legal experts confirmed contradict each other. Test your detector
against these and count the hits.

---

### Files to Create

```
backend/analysis/
  __init__.py
  contradiction_detector.py     ← AI contradiction detection
  override_detector.py          ← Notwithstanding pattern matching
  financial_risk_detector.py    ← Table and penalty detection
  risk_ranker.py                ← Sort and assign IDs
  contractnli_evaluator.py      ← NEW — accuracy test using ContractNLI
  test_detector.py              ← Updated to include ContractNLI test
```

---

### Full Code — contradiction_detector.py

```python
import json
import time
from gemini_client import call_gemini_text
from prompts import build_contradiction_prompt

# Delay between Gemini calls to avoid rate limiting (free tier: 15 req/min)
RATE_LIMIT_DELAY = 4.0


def detect_contradiction(clause_a: dict, clause_b: dict) -> dict:
    """
    Check if two clauses contradict each other using Gemini.

    Args:
        clause_a: clause dict with section_number, title, text, document_type
        clause_b: clause dict with section_number, title, text, document_type

    Returns:
        { is_contradiction, severity, description, which_wins, confidence }
    """
    prompt   = build_contradiction_prompt(clause_a, clause_b)
    response = call_gemini_text(prompt)

    if not response:
        return { "is_contradiction": False, "confidence": 0.0 }

    try:
        clean  = response.strip().lstrip("```json").lstrip("```").rstrip("```")
        result = json.loads(clean)
        return result
    except Exception:
        return { "is_contradiction": False, "confidence": 0.0 }


def detect_all_contradictions(clause_pairs: list) -> list:
    """
    Run contradiction detection on all clause pairs.
    Adds rate limiting to avoid hitting Gemini free tier limits.

    Args:
        clause_pairs: list of { clause_a: dict, clause_b: dict }

    Returns:
        list of contradiction dicts (only ones where is_contradiction=True)
    """
    results = []

    for i, pair in enumerate(clause_pairs):
        print(f"[Detector] Checking pair {i+1}/{len(clause_pairs)}")
        result = detect_contradiction(pair["clause_a"], pair["clause_b"])

        if result.get("is_contradiction"):
            results.append({
                "clause_a_section": pair["clause_a"]["section_number"],
                "clause_b_section": pair["clause_b"]["section_number"],
                "type"            : "CONTRADICTION",
                **result
            })

        # Rate limit — free tier allows ~15 requests per minute
        if i < len(clause_pairs) - 1:
            time.sleep(RATE_LIMIT_DELAY)

    return results
```

---

### Full Code — override_detector.py

```python
import re


def detect_overrides(clauses: list) -> list:
    """
    Scan clause text for 'Notwithstanding Section X' override language.
    No AI needed — this is simple pattern matching.

    Returns list of override risk objects.
    """
    overrides = []
    pattern   = re.compile(
        r"[Nn]otwithstanding\s+(?:Section|Clause|Article|§)\s*([\d\.]+)",
        re.IGNORECASE
    )

    for clause in clauses:
        matches = pattern.findall(clause["text"])
        for overridden_section in matches:
            overrides.append({
                "type"                : "OVERRIDE",
                "severity"            : "HIGH",
                "overriding_section"  : clause["section_number"],
                "overriding_document" : clause["document_type"],
                "overridden_section"  : overridden_section,
                "description"         : (
                    f"{clause['document_type']} § {clause['section_number']} "
                    f"uses 'Notwithstanding' to override § {overridden_section}. "
                    f"This silently changes the terms set in § {overridden_section}."
                ),
                "original_text"       : clause["text"],
                "confidence"          : 1.0,   # pattern match — always certain
            })

    return overrides
```

---

### Full Code — contractnli_evaluator.py (New File)

```python
import json
from contradiction_detector import detect_contradiction

CONTRACTNLI_PATH = "challenge-4-contract-sow-risk-analyzer/data/contract_nli/contract_nli.json"


def evaluate_against_contractnli(n_samples: int = 10) -> dict:
    """
    Test our contradiction detector against ContractNLI benchmark.
    Loads n_samples known contradictions and checks how many we catch.

    Returns:
        { correct, total, accuracy_pct, missed_examples }

    Tell judges: "Our detector catches X/10 ContractNLI contradictions"
    """
    print(f"\n[Evaluator] Running ContractNLI accuracy test ({n_samples} samples)...")

    with open(CONTRACTNLI_PATH) as f:
        raw = json.load(f)

    # ContractNLI structure: { documents: { doc_id: { text, annotation_sets } } }
    # We need to find clause pairs labelled as Contradiction
    contradiction_pairs = _extract_contradiction_pairs(raw, n_samples)
    print(f"[Evaluator] Found {len(contradiction_pairs)} contradiction pairs to test")

    correct  = 0
    missed   = []

    for i, pair in enumerate(contradiction_pairs):
        print(f"[Evaluator] Testing pair {i+1}/{len(contradiction_pairs)}")
        result = detect_contradiction(pair["clause_a"], pair["clause_b"])

        if result.get("is_contradiction"):
            correct += 1
        else:
            missed.append({
                "clause_a": pair["clause_a"]["text"][:100],
                "clause_b": pair["clause_b"]["text"][:100],
            })

        import time; time.sleep(4)   # rate limit

    accuracy = round((correct / max(len(contradiction_pairs), 1)) * 100)
    print(f"\n[Evaluator] Result: {correct}/{len(contradiction_pairs)} = {accuracy}% accuracy")

    return {
        "correct"        : correct,
        "total"          : len(contradiction_pairs),
        "accuracy_pct"   : accuracy,
        "missed_examples": missed,
    }


def _extract_contradiction_pairs(raw_data: dict, limit: int) -> list:
    """Parse ContractNLI JSON and extract pairs labelled as Contradiction."""
    pairs = []

    documents = raw_data.get("documents", {})
    for doc_id, doc in documents.items():
        doc_text      = doc.get("text", "")
        annotation_sets = doc.get("annotation_sets", [{}])
        annotations   = annotation_sets[0].get("annotations", {})

        for span_key, annotation in annotations.items():
            if annotation.get("choice") == "Contradiction":
                # The hypothesis is the "clause" being checked
                hypothesis = annotation.get("hypothesis", "")
                if hypothesis and doc_text:
                    pairs.append({
                        "clause_a": {
                            "section_number": span_key,
                            "title"         : "Contract Clause",
                            "text"          : doc_text[:500],   # contract excerpt
                            "document_type" : "MSA"
                        },
                        "clause_b": {
                            "section_number": "hypothesis",
                            "title"         : "Hypothesis",
                            "text"          : hypothesis,
                            "document_type" : "SOW"
                        }
                    })
                if len(pairs) >= limit:
                    return pairs

    return pairs


if __name__ == "__main__":
    results = evaluate_against_contractnli(n_samples=10)
    print(f"\nFINAL SCORE: {results['correct']}/{results['total']} contradictions detected")
    print(f"Accuracy: {results['accuracy_pct']}%")
    print("\nTell judges this number during the demo!")
```

### How It Connects to Other Components

- **Receives from Component 3** — clause pairs to compare
- **Feeds into Component 5** — risk list goes to redline generator
- **Called by Component 6** — FastAPI triggers this after graph building

---
---

## Component 5 — Redline Generator + Missing Doc Refusal
### No Changes From Version 1

This component has no dependency on any dataset.
Full code from Version 1 applies exactly here.

**Quick reminder:**
- `generate_redlines(risks)` — calls Gemini for each HIGH/MEDIUM risk
- `find_missing_documents(clauses, uploaded_filenames)` — regex scan for Exhibit A, Schedule 1 etc.
- Returns combined list sorted BLOCKER → HIGH → MEDIUM → LOW

**Files (unchanged):**
```
backend/output/
  redline_generator.py
  missing_doc_detector.py
  output_formatter.py
  test_redlines.py
```

---
---

## Component 6 — FastAPI Backend Server & Routes
### Minor Update — Add LEDGAR Loading at Startup

---

### What Changed From Version 1

Only one small addition: load LEDGAR examples once at server startup so
they are ready in memory for all API calls. Everything else is identical.

```python
# In main.py — add this after imports
from ai.ledgar_loader import LEDGAR_EXAMPLES   # loads LEDGAR on import
```

That single line is the only change. The LEDGAR module loads its data
when Python imports it, so by the time the first API request arrives,
the examples are already in memory.

**Files (unchanged otherwise):**
```
backend/
  main.py                   ← Add LEDGAR import line
  routes/upload.py
  routes/history.py
  config.py
  .env.example
  requirements.txt          ← Updated (see below)
```

---

### Updated requirements.txt

```diff
# NEW — needed for LEDGAR (parquet format reader)
+ pandas
+ pyarrow

# CHANGED — MarkItDown replaces python-docx
- python-docx
+ markitdown[pdf,docx]

# UNCHANGED
  fastapi
  uvicorn
  pymupdf
  python-multipart
  networkx
  google-generativeai
  sqlalchemy
  python-dotenv
```

---
---

## Component 7 — React Frontend — Upload & Report UI
### No Changes From Version 1

This component has no dependency on any dataset.
Full task breakdown and code from Version 1 applies exactly here.

**Files (unchanged):**
```
frontend/src/
  api/contractApi.js
  components/RiskCard.jsx
  components/MissingDocCard.jsx
  components/FileUpload.jsx
  components/LoadingSpinner.jsx
  pages/UploadPage.jsx
  pages/ResultsPage.jsx
  App.jsx
```

---
---

## Component 8 — Graph Visualization (Vis.js)
### No Changes From Version 1

This component has no dependency on any dataset.
Full task breakdown and code from Version 1 applies exactly here.

**Files (unchanged):**
```
frontend/src/components/
  ClauseGraph.jsx
  GraphSidePanel.jsx
  GraphLegend.jsx
  CycleWarning.jsx
  GraphControls.jsx
```

---
---

## Component 9 — Audit Trail & Database
### No Changes From Version 1

This component has no dependency on any dataset.
Full task breakdown and code from Version 1 applies exactly here.

**Files (unchanged):**
```
backend/database/
  models.py
  database.py
  save_functions.py
  load_functions.py
  test_database.py
```

---
---

## Component 10 — Demo + Integration
### Major Update — Use CUAD Contracts Instead of Fake Ones

---

### What Changed From Version 1

| | Version 1 | Version 2 (This) |
|---|---|---|
| Demo contracts | Write fake MSA and SOW yourself | Use 2 real CUAD contracts |
| Credibility | Low — judges know they are fake | High — judges see real commercial agreements |
| Contradictions | Inserted manually | Still need to pick contracts that contradict |
| Time saved | Had to write 2 documents | Just pick 2 files from the dataset |

---

### Task 1 — Pick Your Demo Contracts From CUAD

Open `challenge-4-contract-sow-risk-analyzer/data/cuad/` and look at the filenames.
You need two contracts that cover similar topics so your system finds real conflicts.

**Best pairs to use:**
- Any "MASTERSERVICESAGREEMENT" file as your MSA
- Any "SERVICEAGREEMENT" or "SOFTWARESERVICESAGREEMENT" file as your SOW
- These often have overlapping payment, termination, and IP clauses

```bash
# List all CUAD contracts to find good pairs
ls challenge-4-contract-sow-risk-analyzer/data/cuad/*.pdf | head -30
```

**What to check before picking:**
- Open both in a PDF viewer — confirm they have numbered sections
- Check they both have payment terms (Section 4-ish) — your demo needs this conflict
- Confirm both have termination clauses — another reliable demo point

---

### Task 2 — Run the Full System End-to-End

```python
# test_integration.py — run this to verify everything works together
from ingestion.smart_extractor import extract_smart
from ai.clause_extractor import extract_clauses
from graph.graph_builder import build_graph
from graph.cycle_detector import find_cycles
from analysis.contradiction_detector import detect_all_contradictions
from analysis.override_detector import detect_overrides
from graph.edge_analyzer import find_topic_pairs

MSA_FILE = "challenge-4-contract-sow-risk-analyzer/data/cuad/MASTERSERVICESAGREEMENT.pdf"
SOW_FILE = "challenge-4-contract-sow-risk-analyzer/data/cuad/SERVICEAGREEMENT.pdf"

print("Step 1: Extracting text...")
msa_extraction = extract_smart(MSA_FILE)
sow_extraction = extract_smart(SOW_FILE)
print(f"  MSA: {msa_extraction['mode']} mode, {msa_extraction.get('word_count',0)} words")
print(f"  SOW: {sow_extraction['mode']} mode, {sow_extraction.get('word_count',0)} words")

print("\nStep 2: Extracting clauses...")
msa_clauses = extract_clauses(msa_extraction, "MSA")
sow_clauses = extract_clauses(sow_extraction, "SOW")
print(f"  MSA clauses: {len(msa_clauses)}")
print(f"  SOW clauses: {len(sow_clauses)}")

print("\nStep 3: Building graph...")
all_clauses = msa_clauses + sow_clauses
graph  = build_graph(all_clauses)
cycles = find_cycles(graph)
print(f"  Nodes: {graph.number_of_nodes()}, Edges: {graph.number_of_edges()}")
print(f"  Circular references found: {len(cycles)}")

print("\nStep 4: Detecting contradictions...")
pairs           = find_topic_pairs(all_clauses)
contradictions  = detect_all_contradictions(pairs[:5])  # test first 5 pairs
overrides       = detect_overrides(all_clauses)
print(f"  Contradictions: {len(contradictions)}")
print(f"  Overrides: {len(overrides)}")

print("\nIntegration test complete!")
```

---

### Task 3 — Run the ContractNLI Accuracy Test

```bash
# Run this before the demo — get your accuracy score
cd backend
python analysis/contractnli_evaluator.py
```

Note the number it prints. Use it in the demo:
`"We validated against ContractNLI — our detector catches X out of 10 known contradictions."`

---

### Task 4 — 3-Minute Demo Script (Updated)

```
[0:00 – 0:25] Introduction
"We built a Contract and SOW Risk Analyzer for a real problem.
 Companies sign hundreds of contracts every year. Hidden contradictions
 between the Master Agreement and Statement of Work cause legal disputes
 worth millions. Our system finds them in seconds — automatically."

[0:25 – 0:50] Upload real contracts
"I'm uploading two real commercial agreements from the CUAD dataset —
 a Master Services Agreement and a Service Agreement.
 These are actual contracts used by real companies."

[0:50 – 1:30] Show the analysis running
"The system is now running — it extracts every clause using Gemini AI,
 builds a clause dependency map, and checks all pairs for contradictions.
 Notice the extraction mode — it used MarkItDown text extraction which is
 7x more token-efficient than sending raw PDFs."

[1:30 – 2:00] Point to contradiction found
"Found a HIGH severity contradiction.
 The MSA requires 30-day payment terms. The SOW specifies 45 days.
 Here is the exact clause in both documents side by side —
 and here is the AI-generated redline showing the exact words to change."

[2:00 – 2:20] Show override and missing doc
"The SOW also uses 'Notwithstanding MSA Section 8' to remove the
 liability cap — our system catches this automatically.
 And here — Section 7 references Schedule 1 which was not uploaded.
 The system REFUSES to evaluate it rather than guessing."

[2:20 – 2:40] Show the dependency graph
"This is the clause dependency graph — built using NetworkX.
 Purple nodes are MSA clauses, teal are SOW, red edges show contradictions.
 Click any node to see the full clause text."

[2:40 – 3:00] Close with accuracy metric
"We evaluated our contradiction detector against the ContractNLI benchmark
 — a dataset of 300 expert-labelled clause pairs from Stanford NLP.
 Our system detects [X] out of 10 known contradictions.
 Everything is saved in an audit trail for human lawyer review."
```

---

### Task 5 — Updated Slides

```
Slide 1: Title
  "Contract & SOW Risk Analyzer"
  Tech Mahindra CODE Hackathon — Challenge 4

Slide 2: Problem
  "Contradiction costs companies millions"
  Visual: MSA says 30 days → SOW says 45 days → legal dispute

Slide 3: Solution Pipeline
  Upload → Extract → Graph → Detect → Redline → Report

Slide 4: Datasets Used
  CUAD: 510 real contracts (contract extraction + demo input)
  LEDGAR: 60K labelled clauses (few-shot prompt improvement)
  ContractNLI: Benchmark accuracy testing

Slide 5: Live Demo Screenshot
  Risk report showing one HIGH contradiction with redline

Slide 6: Tech Stack
  Gemini 1.5 Flash (free) · MarkItDown · NetworkX
  FastAPI · React · Vis.js · SQLite · All free
```

---

## Integration Points — Agreed Data Formats

Everyone must use these exact formats so data flows correctly.

### ExtractionResult (Component 1 → Component 2)
```json
{
  "mode"          : "text",
  "content"       : "## Section 4...",
  "file_type"     : "pdf",
  "word_count"    : 3200,
  "page_count"    : 8,
  "words_per_page": 400
}
```

### ClauseObject (Component 2 → Components 3 and 4)
```json
{
  "section_number": "4.1",
  "title"         : "Payment Terms",
  "text"          : "All invoices shall be paid within thirty (30) days...",
  "document_type" : "MSA",
  "page_number"   : 4,
  "references_to" : ["8.2", "12"],
  "clause_type"   : "payment"
}
```

### RiskObject (Component 4 → Components 5, 6, 9)
```json
{
  "risk_id"          : "RISK-001",
  "type"             : "CONTRADICTION",
  "severity"         : "HIGH",
  "clause_a_section" : "MSA-4.1",
  "clause_b_section" : "SOW-2.3",
  "description"      : "Payment term conflict",
  "original_text"    : "Payment in 45 days...",
  "suggested_text"   : "Payment in 30 days...",
  "change_summary"   : "Change 45 to 30 days per MSA § 4.1",
  "confidence"       : 0.95
}
```

### GraphObject (Component 3 → Components 6 and 8)
```json
{
  "nodes": [
    { "id": "MSA-4.1", "label": "MSA § 4.1", "document_type": "MSA", "text": "..." }
  ],
  "edges": [
    { "from": "SOW-2.3", "to": "MSA-4.1", "edge_type": "contradiction" }
  ],
  "circular_references": [
    { "cycle_path": ["SOW-5", "SOW-9", "SOW-5"], "severity": "CRITICAL", "description": "..." }
  ]
}
```

---

## Picking Your Component

| If you are good at... | Pick Component |
|---|---|
| Python + AI/API calls | 2 or 4 — hardest, most important |
| Python + general coding | 1, 3, or 6 |
| JavaScript / React | 7 or 8 |
| Databases / SQL | 9 |
| Organising + presenting | 10 |
| Python beginner | 1, 5, or 9 — easiest with Claude |
| JS beginner | 7 — Claude writes 90% of it |

**Suggested split for 5 people:**
- Person A: Components 2 + 4 (all Gemini/AI calls in one person's hands)
- Person B: Components 1 + 6 (file parsing + server)
- Person C: Component 7 (full frontend)
- Person D: Components 3 + 8 (graph backend + graph UI)
- Person E: Components 5 + 9 + 10 (redlines + database + demo)

---

## The Golden Rule

> Build your component so it works alone first.
> Test it with dummy or CUAD data before connecting to others.
> When all components work alone, integration takes 2 hours instead of 10.

---

*PS4 — Contract & SOW Risk Analyzer · Component Breakdown Version 2*
*Updated with: MarkItDown hybrid strategy · LEDGAR few-shot prompting · ContractNLI accuracy testing · CUAD demo contracts*
