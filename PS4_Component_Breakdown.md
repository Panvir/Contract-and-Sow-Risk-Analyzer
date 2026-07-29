# PS4 — Contract & SOW Risk Analyzer
## Component Breakdown for Team of 5

> **How to use this file:**
> Read all components first. Then each team member picks 1 or 2 components based on their interest and comfort level. Every component is independent — you build yours, test it alone, then the team connects everything together at integration time.

---

## Quick Overview — What We Are Building

```
User uploads contracts (PDF/Word)
        ↓
Backend reads and extracts text
        ↓
AI (Gemini) breaks text into clauses
        ↓
Graph engine maps clause relationships
        ↓
AI detects contradictions and risks
        ↓
AI generates fix suggestions (redlines)
        ↓
Frontend shows report + visual graph
        ↓
Database saves everything (audit trail)
```

---

## Component List

| # | Component Name | Difficulty | Estimated Hours | Claude Helpfulness |
|---|---------------|------------|-----------------|-------------------|
| 1 | File Ingestion & Text Extraction | ⭐⭐ Medium | 6–8 hrs | 90% — Claude writes most of it |
| 2 | AI Clause Extraction Engine | ⭐⭐⭐ Hard | 10–12 hrs | 80% — needs prompt tuning |
| 3 | Dependency Graph & Cycle Detector | ⭐⭐ Medium | 8–10 hrs | 85% — Claude knows NetworkX well |
| 4 | Contradiction & Risk Detector | ⭐⭐⭐ Hard | 10–12 hrs | 80% — needs prompt tuning |
| 5 | Redline Generator + Missing Doc Refusal | ⭐⭐ Medium | 6–8 hrs | 90% — Claude writes most of it |
| 6 | FastAPI Backend Server & Routes | ⭐⭐ Medium | 6–8 hrs | 90% — Claude writes most of it |
| 7 | React Frontend — Upload & Report UI | ⭐⭐ Medium | 8–10 hrs | 90% — Claude writes most of it |
| 8 | Graph Visualization (Vis.js) | ⭐⭐ Medium | 6–8 hrs | 90% — Claude writes most of it |
| 9 | Audit Trail & Database | ⭐ Easy | 4–6 hrs | 95% — Claude writes almost all of it |
| 10 | Sample Data + Demo + Integration | ⭐ Easy | 6–8 hrs | 85% — Claude helps with script |

> **Note:** "Claude Helpfulness" means how much of the code Claude can write for you if you give it a good prompt. Even at 80%, you still need to test, debug, and connect things — but you are not writing from scratch.

---

---

## Component 1 — File Ingestion & Text Extraction

### What This Component Does
This is the very first step in the whole system. When a user uploads a PDF or Word file, something needs to **read it and pull out all the text**. That is what this component does.

Think of it like this: a PDF is not just text — it is a complex file format. You cannot just open it like a text file. This component uses special Python libraries to open the file and extract all the readable text from it, page by page.

### Inputs
- A PDF file (`.pdf`) uploaded by the user
- A Word file (`.docx`) uploaded by the user

### Outputs
- Plain text string extracted from the PDF
- Plain text string extracted from the Word file
- Page numbers preserved so we know which page each section is on
- Error message if the file is empty, corrupted, or password-protected

### Exact Tasks to Complete

**Task 1 — PDF text extraction**
- Install and import `PyMuPDF` (also called `fitz`)
- Write a function `extract_pdf_text(file_path)` that opens a PDF and returns all text
- Make it return a dictionary: `{ page_number: text_on_that_page }`
- Handle the case where a page has no text (scanned image — return a warning)

**Task 2 — Word file text extraction**
- Install and import `python-docx`
- Write a function `extract_docx_text(file_path)` that opens a `.docx` and returns all text
- Extract paragraphs and table cell contents both
- Return text as a single string with section headings preserved

**Task 3 — File type detection**
- Write a function `extract_text(file_path)` that automatically detects if the file is PDF or DOCX and calls the right function
- Raise a clear error if the file is neither PDF nor DOCX

**Task 4 — Error handling**
- If file is empty → return error: `"File is empty"`
- If file is password protected → return error: `"File is password protected — cannot read"`
- If file has no extractable text (scanned image PDF) → return warning: `"PDF appears to be a scanned image. Text extraction may be incomplete."`

### Files to Create
```
backend/
  ingestion/
    __init__.py
    pdf_extractor.py      ← Task 1
    docx_extractor.py     ← Task 2
    file_handler.py       ← Task 3 + Task 4
    test_ingestion.py     ← Test with a sample PDF and DOCX
```

### Claude Prompt to Get Started
```
I am building a contract analyzer. Write me a Python module with these functions:

1. extract_pdf_text(file_path) — uses PyMuPDF (fitz) to extract text from a PDF.
   Returns a dict of {page_number: text}. Handles empty pages gracefully.

2. extract_docx_text(file_path) — uses python-docx to extract text from a Word file.
   Returns a single string with all paragraphs and table cells included.

3. extract_text(file_path) — detects file type by extension and calls the right function.
   Raises ValueError with a clear message if file is not PDF or DOCX.

Include proper error handling for empty files, corrupted files, and password-protected PDFs.
Add a simple test at the bottom that reads a file called "test.pdf" and prints the output.
```

### How to Test Your Component
1. Find any PDF on your computer (even a random one)
2. Run your `extract_text("yourfile.pdf")` function
3. Print the output — you should see readable text
4. Try with a `.docx` file too
5. Try with a `.jpg` file — should give a clear error

### How It Connects to Other Components
- **Feeds into Component 2** — the extracted text gets sent to the AI clause extractor
- **Called by Component 6** — the FastAPI server calls this when a file is uploaded

---

---

## Component 2 — AI Clause Extraction Engine

### What This Component Does
This is the **brain of the system**. After we have the raw text from a contract, we need to break it into individual clauses — each with its section number, title, what it says, and whether it references any other sections.

This component talks to the **Gemini AI API** and uses a carefully written prompt to make Gemini read the contract text and return a structured list of clauses as JSON.

This is the hardest component because you need to write prompts that reliably produce clean JSON output every time. But Claude can help you with the prompts heavily.

### Inputs
- Raw text string from a contract (output of Component 1)
- Label for which document it is: `"MSA"` or `"SOW"`

### Outputs
A JSON list of clause objects, each looking like this:
```json
[
  {
    "section_number": "4.1",
    "title": "Payment Terms",
    "text": "All invoices shall be paid within thirty (30) days...",
    "document_type": "MSA",
    "page_number": 4,
    "references_to": ["8.2", "12"],
    "clause_type": "payment"
  }
]
```

### Exact Tasks to Complete

**Task 1 — Set up Gemini API**
- Install `google-generativeai` library
- Set up API key from environment variable (never hardcode it)
- Write a basic `call_gemini(prompt)` function that sends a prompt and returns text
- Test it with a simple "say hello" prompt

**Task 2 — Write the clause extraction prompt**
- Write a prompt that tells Gemini: "Here is a contract. Extract every clause as a JSON list."
- The prompt must instruct Gemini to return ONLY valid JSON — no extra text, no markdown backticks
- Include the expected JSON structure in the prompt as an example
- Test with a real contract section and verify the JSON is valid

**Task 3 — Parse and validate the response**
- Write a function that takes Gemini's response text and parses it as JSON
- If JSON is invalid, retry once with a corrected prompt
- Validate that each clause has all required fields
- Fill in missing fields with sensible defaults (e.g., empty `references_to` list)

**Task 4 — Handle large contracts**
- Some contracts are very long — longer than Gemini's input limit
- Split long contracts into chunks of max 8000 characters
- Run extraction on each chunk separately
- Merge the results into one final clause list

**Task 5 — Identify cross-references**
- After extraction, scan each clause text for patterns like "Section 4", "§ 8", "Clause 12"
- Add any found references to the `references_to` field
- This is critical for Component 3 (the graph)

### Files to Create
```
backend/
  ai/
    __init__.py
    gemini_client.py      ← Task 1 — Gemini API setup
    clause_extractor.py   ← Task 2, 3, 4 — main extraction logic
    reference_finder.py   ← Task 5 — cross-reference detection
    prompts.py            ← Store all AI prompts as constants here
    test_extractor.py     ← Test with a sample contract text
```

### Claude Prompt to Get Started
```
I am building a contract risk analyzer. Write me a Python module for AI clause extraction:

1. A gemini_client.py file that:
   - Imports google.generativeai and configures it with an API key from os.environ["GEMINI_API_KEY"]
   - Has a function call_gemini(prompt, max_tokens=2000) that sends a prompt and returns the response text
   - Handles API errors with a try/except and returns None on failure

2. A clause_extractor.py file that:
   - Has a function extract_clauses(contract_text, document_type) where document_type is "MSA" or "SOW"
   - Sends the contract text to Gemini with a prompt asking it to return a JSON list of clauses
   - Each clause must have: section_number, title, text, document_type, references_to (list), clause_type
   - Parses the JSON response and returns the list
   - If the text is longer than 8000 characters, splits it into chunks and merges results

3. A prompts.py file with a constant CLAUSE_EXTRACTION_PROMPT that instructs Gemini to:
   - Return ONLY valid JSON with no extra text or markdown
   - Extract every numbered section as a separate clause
   - Look for cross-references like "Section X", "§ X", "Clause X" and include them in references_to

Include a test at the bottom using a sample contract paragraph.
```

### How to Test Your Component
1. Copy a few paragraphs from any real contract (search "sample MSA PDF" online)
2. Pass the text to `extract_clauses(text, "MSA")`
3. Print the result — you should see a clean JSON list
4. Check: does each clause have a section number? Does it find cross-references?

### How It Connects to Other Components
- **Receives input from Component 1** — the raw text
- **Feeds into Component 3** — clause list goes to the graph builder
- **Feeds into Component 4** — clause pairs go to contradiction detector
- **Called by Component 6** — FastAPI triggers this after file upload

---

---

## Component 3 — Dependency Graph & Cycle Detector

### What This Component Does
Once we have a list of clauses, we need to map **who points to who**. Clause 4.1 might say "see Section 8" — that means there is an arrow from Clause 4.1 to Clause 8. This component builds that map using a library called NetworkX.

After building the map, it automatically checks if there are any **circular loops** — for example, Clause 5 points to Clause 9, and Clause 9 points back to Clause 5. This is a legal drafting error and your system catches it automatically.

### Inputs
- List of clause objects (output of Component 2)
- Each clause has a `section_number` and `references_to` list

### Outputs
```json
{
  "nodes": [
    { "id": "MSA-4.1", "label": "MSA § 4.1", "title": "Payment Terms", "document_type": "MSA" },
    { "id": "SOW-2.3", "label": "SOW § 2.3", "title": "Milestones", "document_type": "SOW" }
  ],
  "edges": [
    { "from": "SOW-2.3", "to": "MSA-4.1", "type": "reference" }
  ],
  "circular_references": [
    {
      "cycle_path": ["SOW-5", "SOW-9", "SOW-5"],
      "severity": "CRITICAL",
      "description": "SOW § 5 and SOW § 9 reference each other creating an unresolvable loop"
    }
  ]
}
```

### Exact Tasks to Complete

**Task 1 — Build the graph**
- Install `networkx`
- Write a function `build_graph(clauses)` that creates a directed graph
- Each clause becomes a node with its section number as the ID
- Each item in `references_to` becomes a directed edge (arrow)
- Add all clause metadata as node attributes (title, text, document_type)

**Task 2 — Detect circular references**
- Write a function `find_cycles(graph)` that uses `nx.find_cycle()` to detect loops
- For each cycle found, extract the path of nodes involved
- Return a list of cycle objects with the path and a description
- Mark severity as CRITICAL for all cycles

**Task 3 — Detect cross-document edges**
- After building the graph, find all edges that go from an SOW clause to an MSA clause
- These are the most important edges — they represent overrides
- Tag these edges with `"type": "cross_document_reference"`
- These pairs get sent to Component 4 for contradiction checking

**Task 4 — Convert to frontend format**
- Write a function `graph_to_json(graph, cycles)` that converts the NetworkX graph to a JSON format
- Nodes list and edges list that Component 8 (Vis.js) can directly render
- Include all the cycle information

**Task 5 — Find clauses covering the same topic**
- Write a function `find_topic_pairs(clauses)` that groups clauses by their `clause_type`
- If MSA has a "payment" clause and SOW also has a "payment" clause, they are a pair
- Return these pairs — they also get sent to Component 4

### Files to Create
```
backend/
  graph/
    __init__.py
    graph_builder.py      ← Task 1 — build NetworkX graph
    cycle_detector.py     ← Task 2 — find circular references
    edge_analyzer.py      ← Task 3, 5 — cross-doc and topic pairs
    graph_serializer.py   ← Task 4 — convert to JSON for frontend
    test_graph.py         ← Test with dummy clause list
```

### Claude Prompt to Get Started
```
I am building a contract risk analyzer. Write me a Python module for graph analysis:

1. graph_builder.py with a function build_graph(clauses) that:
   - Takes a list of clause dicts, each with section_number, title, text, document_type, references_to
   - Creates a NetworkX DiGraph (directed graph)
   - Adds each clause as a node with all its metadata as attributes
   - Adds a directed edge for each item in references_to
   - Node IDs should be formatted as "DOCUMENT_TYPE-section_number" e.g. "MSA-4.1"
   - Returns the NetworkX graph object

2. cycle_detector.py with a function find_cycles(graph) that:
   - Uses nx.find_cycle() to detect all circular references
   - Returns a list of dicts, each with: cycle_path (list of node IDs), severity ("CRITICAL"), description (human readable explanation)
   - Handles the case where no cycles exist (return empty list)

3. graph_serializer.py with a function graph_to_json(graph, cycles) that:
   - Converts the NetworkX graph to a JSON-serializable dict
   - Returns { nodes: [...], edges: [...], circular_references: [...] }
   - Nodes have: id, label, title, document_type, text
   - Edges have: from, to, type ("reference" or "cross_document")
   - Cross-document edges (MSA→SOW or SOW→MSA) should be tagged as "cross_document"

Include a test using dummy clause data.
```

### How to Test Your Component
1. Create a dummy list of 4–5 clause objects manually (no AI needed)
2. Include at least one where clause A references clause B and B references A (to test cycle detection)
3. Call `build_graph(clauses)` and `find_cycles(graph)` and print the results
4. Check: did it find the cycle? Does the JSON output look right?

### How It Connects to Other Components
- **Receives input from Component 2** — the clause list
- **Feeds into Component 4** — cross-document edge pairs go to contradiction detector
- **Feeds into Component 8** — the JSON graph goes to Vis.js for display
- **Called by Component 6** — FastAPI triggers this after clause extraction

---

---

## Component 4 — Contradiction & Risk Detector

### What This Component Does
This is where the **magic happens**. Given a pair of clauses that cover the same topic — one from the MSA and one from the SOW — this component asks Gemini: "Do these two clauses contradict each other?"

It also detects override language like "Notwithstanding Section X" — which silently overrides another clause — and flags it with its severity.

### Inputs
- List of clause pairs to compare (from Component 3)
  - Each pair: `{ clause_a: {...}, clause_b: {...} }`

### Outputs
```json
[
  {
    "risk_id": "RISK-001",
    "type": "CONTRADICTION",
    "severity": "HIGH",
    "clause_a": { "section": "MSA-4.1", "text": "Payment in 30 days..." },
    "clause_b": { "section": "SOW-2.3", "text": "Payment in 45 days..." },
    "description": "Payment term conflict: SOW specifies 45-day window vs MSA's 30-day requirement",
    "which_wins": "MSA takes precedence unless SOW explicitly overrides",
    "confidence": 0.95
  }
]
```

### Exact Tasks to Complete

**Task 1 — Write the contradiction detection prompt**
- Write a Gemini prompt that takes two clause texts and asks: "Do these contradict?"
- Prompt must return JSON only: `{ is_contradiction: bool, severity: "HIGH/MEDIUM/LOW", description: string, which_wins: string, confidence: float }`
- Test with a known contradiction (30-day vs 45-day payment)
- Test with two non-contradicting clauses (should return `is_contradiction: false`)

**Task 2 — Write the override detection logic**
- Scan each SOW clause text for the phrase "Notwithstanding"
- When found, extract which MSA section it is overriding
- Create a risk object automatically: `{ type: "OVERRIDE", severity: "HIGH", ... }`
- This does not need Gemini — it is simple text pattern matching

**Task 3 — Write the table/penalty risk detector**
- Contracts often have penalty tables (fees, service levels, milestones)
- Write a function that identifies clauses with numbers, percentages, or monetary amounts
- Flag these as needing extra human review: `{ type: "FINANCIAL_CLAUSE", severity: "MEDIUM", ... }`
- Again, this is pattern matching — no AI needed

**Task 4 — Batch processing**
- You may have 20+ clause pairs to check
- Do not send them all at once — that will hit API rate limits
- Write a function `detect_all_contradictions(pairs)` that processes pairs one at a time
- Add a small delay (0.5 seconds) between each Gemini call to avoid rate limiting
- Collect all results and return the full list

**Task 5 — Risk scoring and ranking**
- After collecting all risks, sort them by severity: HIGH first, then MEDIUM, then LOW
- Assign a unique risk ID to each: RISK-001, RISK-002, etc.
- Return the final sorted and numbered risk list

### Files to Create
```
backend/
  analysis/
    __init__.py
    contradiction_detector.py   ← Task 1, 4 — AI contradiction detection
    override_detector.py        ← Task 2 — Notwithstanding pattern matching
    financial_risk_detector.py  ← Task 3 — table and penalty detection
    risk_ranker.py              ← Task 5 — sorting and ID assignment
    test_detector.py            ← Test with known contradicting clauses
```

### Claude Prompt to Get Started
```
I am building a contract risk analyzer. Write me a Python module for contradiction detection:

1. contradiction_detector.py with a function detect_contradiction(clause_a, clause_b) that:
   - Takes two clause dicts, each with section_number, text, document_type
   - Sends both clause texts to Gemini API with a prompt asking if they contradict
   - The prompt must tell Gemini to return ONLY a JSON object with:
     is_contradiction (bool), severity ("HIGH"/"MEDIUM"/"LOW"), description (string),
     which_wins (string explaining which clause takes precedence), confidence (0.0-1.0)
   - Parses the response and returns the dict
   - Returns { is_contradiction: false } if the API call fails

2. override_detector.py with a function detect_overrides(clauses) that:
   - Scans each clause text for the word "Notwithstanding" (case-insensitive)
   - When found, extracts which section is being overridden using regex
   - Returns a list of override risk objects with type "OVERRIDE", severity "HIGH",
     the overriding clause, the overridden section, and a description

3. risk_ranker.py with a function rank_risks(risks) that:
   - Takes a list of risk objects
   - Sorts them: HIGH severity first, then MEDIUM, then LOW
   - Assigns sequential IDs: RISK-001, RISK-002, etc.
   - Returns the sorted list with IDs assigned

Include sample prompts and test cases.
```

### How to Test Your Component
1. Create two clause dicts manually — one saying "pay in 30 days", one saying "pay in 45 days"
2. Call `detect_contradiction(clause_a, clause_b)`
3. Check: does it return `is_contradiction: true` with HIGH severity?
4. Create a clause with "Notwithstanding Section 8" in the text
5. Call `detect_overrides([clause])` — should find the override

### How It Connects to Other Components
- **Receives input from Component 3** — clause pairs to compare
- **Feeds into Component 5** — risks go to redline generator
- **Called by Component 6** — FastAPI triggers this after graph building

---

---

## Component 5 — Redline Generator + Missing Doc Refusal

### What This Component Does
Two important features live here:

**Redlines:** For every risk found, this component asks Gemini to write the exact word-by-word fix. Like Track Changes in Microsoft Word — it shows the original text with specific words crossed out and replacement words suggested.

**Missing Document Refusal:** When a clause references an external document that was not uploaded (like "as per Exhibit A"), this component detects that and generates a clear refusal message instead of guessing.

### Inputs
- List of risk objects from Component 4
- List of all clauses (to scan for missing document references)
- List of uploaded document names (to know what was and was not provided)

### Outputs

For redlines:
```json
{
  "risk_id": "RISK-001",
  "original_text": "Payment shall be due within forty-five (45) days",
  "suggested_text": "Payment shall be due within thirty (30) days, per MSA Section 4.1",
  "change_summary": "Replace '45 days' with '30 days' to align with MSA",
  "change_type": "MODIFY",
  "words_removed": ["forty-five (45)"],
  "words_added": ["thirty (30)"]
}
```

For missing documents:
```json
{
  "type": "MISSING_DOCUMENT",
  "severity": "BLOCKER",
  "clause_section": "SOW-7",
  "referenced_document": "Schedule 1 – Pricing Table",
  "message": "Cannot evaluate SOW § 7 — Schedule 1 – Pricing Table was not uploaded. Please provide this document to complete the analysis.",
  "affected_clause_text": "Pricing shall be as defined in Schedule 1..."
}
```

### Exact Tasks to Complete

**Task 1 — Write the redline generation prompt**
- Write a Gemini prompt that takes: original clause text + the risk description + what the fix should be
- Ask Gemini to return the corrected clause text
- Also ask it to identify exactly which words were removed and which were added
- Return JSON: `{ suggested_text, change_summary, words_removed, words_added }`

**Task 2 — Generate redlines for all risks**
- Write a function `generate_redlines(risks)` that loops through all risks
- For each HIGH or MEDIUM severity risk, call Gemini to generate a redline
- Attach the redline to the risk object as a `redline` field
- LOW severity risks get a simple note: "Review recommended" without a full redline

**Task 3 — Detect missing document references**
- Write a function `find_missing_documents(clauses, uploaded_filenames)`
- Scan each clause text for patterns like: "Exhibit A", "Schedule 1", "Appendix B", "Attachment C"
- Use regex to find these patterns
- Check if the referenced document name appears in the list of uploaded filenames
- If not found → generate a MISSING_DOCUMENT refusal object

**Task 4 — Format the combined output**
- Combine all risks (with redlines attached) and all missing document refusals into one final list
- Sort: BLOCKER (missing docs) first, then HIGH, then MEDIUM, then LOW
- This is the final output sent to the frontend

### Files to Create
```
backend/
  output/
    __init__.py
    redline_generator.py        ← Task 1, 2 — AI redline generation
    missing_doc_detector.py     ← Task 3 — missing document detection
    output_formatter.py         ← Task 4 — combine and sort all outputs
    test_redlines.py            ← Test with a sample risk object
```

### Claude Prompt to Get Started
```
I am building a contract risk analyzer. Write me two Python modules:

1. redline_generator.py with a function generate_redline(original_text, risk_description, suggested_change) that:
   - Sends the original clause text and risk description to Gemini API
   - Asks Gemini to rewrite the clause fixing the identified risk
   - Asks Gemini to return ONLY JSON with: suggested_text (string), change_summary (string),
     words_removed (list of strings), words_added (list of strings), change_type ("ADD"/"REMOVE"/"MODIFY")
   - Parses and returns the JSON

2. missing_doc_detector.py with a function find_missing_documents(clauses, uploaded_filenames) that:
   - Takes a list of clause objects and a list of strings (the names of uploaded files)
   - Uses regex to find references to external documents in clause text
   - Patterns to look for: "Exhibit [A-Z]", "Schedule [0-9]", "Appendix [A-Z]",
     "Attachment [A-Z0-9]", "Annex [A-Z0-9]"
   - For each reference found, checks if that document name appears in uploaded_filenames
   - If not found, creates a refusal object with: type "MISSING_DOCUMENT", severity "BLOCKER",
     clause_section, referenced_document, and a clear message saying it cannot evaluate without the document
   - Returns the list of refusal objects

Include tests for both functions.
```

### How to Test Your Component
1. Take one of the risks from Component 4's test output
2. Call `generate_redline(original_text, risk_description, "fix payment term to 30 days")`
3. Check: does the suggested text look correct?
4. Create a clause with "as per Exhibit A" in its text
5. Call `find_missing_documents([clause], ["MSA.pdf", "SOW.pdf"])`
6. Check: does it return a MISSING_DOCUMENT refusal?

### How It Connects to Other Components
- **Receives input from Component 4** — risk list
- **Feeds into Component 6** — final output goes to FastAPI for sending to frontend
- **Feeds into Component 9** — output is saved to the audit trail database

---

---

## Component 6 — FastAPI Backend Server & Routes

### What This Component Does
This is the **central server** that connects everything. When the frontend sends files, this server receives them and calls Components 1 → 2 → 3 → 4 → 5 in order. When done, it sends the results back to the frontend.

Think of it as the traffic controller. It does not do AI work itself — it just coordinates the other components.

### Inputs
- HTTP requests from the React frontend
- Uploaded files (PDF/DOCX)

### Outputs
- JSON responses back to the frontend

### API Endpoints to Build

| Method | URL | What It Does |
|--------|-----|-------------|
| `POST` | `/upload` | Accepts MSA + SOW files, runs full analysis, returns results |
| `GET` | `/health` | Returns `{ status: "ok" }` — used to check if server is running |
| `GET` | `/history` | Returns list of past analyses from the database |
| `GET` | `/analysis/{id}` | Returns one specific past analysis by ID |

### Exact Tasks to Complete

**Task 1 — Set up FastAPI project**
- Create the FastAPI app with CORS enabled (so React can call it)
- Set up folder structure
- Make sure `uvicorn main:app --reload` starts the server
- Test the `/health` endpoint returns `{ "status": "ok" }`

**Task 2 — Build the `/upload` endpoint**
- Accept two file uploads: `msa_file` and `sow_file`
- Save files temporarily to a local folder
- Call Component 1 to extract text from each file
- Call Component 2 to extract clauses from the text
- Call Component 3 to build the dependency graph
- Call Component 4 to detect contradictions
- Call Component 5 to generate redlines and find missing docs
- Return the complete JSON result
- Delete temporary files after processing

**Task 3 — Error handling for the upload endpoint**
- If only one file is uploaded → return error: `"Please upload both MSA and SOW files"`
- If file extraction fails → return error with which file failed and why
- If Gemini API is unavailable → return error: `"AI service temporarily unavailable, please try again"`
- Wrap everything in try/except and never let the server crash

**Task 4 — Build the `/history` and `/analysis/{id}` endpoints**
- Call Component 9 (database) to get past analyses
- Return them as JSON lists

**Task 5 — Set up environment variables**
- Load `GEMINI_API_KEY` from a `.env` file using `python-dotenv`
- Never hardcode API keys in code
- Create a `.env.example` file showing what variables are needed

### Files to Create
```
backend/
  main.py                   ← Task 1 — FastAPI app setup
  routes/
    __init__.py
    upload.py               ← Task 2, 3 — upload and analyze endpoint
    history.py              ← Task 4 — history endpoints
  config.py                 ← Task 5 — environment variable loading
  .env.example              ← Template for environment variables
  requirements.txt          ← All pip packages needed
```

### Claude Prompt to Get Started
```
I am building a contract analyzer. Write me a FastAPI backend:

1. main.py that:
   - Creates a FastAPI app
   - Adds CORS middleware allowing requests from http://localhost:5173 (React dev server)
   - Includes a GET /health endpoint returning { "status": "ok" }
   - Loads environment variables from a .env file using python-dotenv

2. routes/upload.py with a POST /upload endpoint that:
   - Accepts two file uploads using UploadFile: msa_file and sow_file
   - Saves both files temporarily to an "uploads/" folder
   - Returns a placeholder response: { "status": "received", "msa": filename, "sow": filename }
   - Handles errors if files are missing or wrong type
   - Cleans up uploaded files after processing using try/finally

3. A requirements.txt file listing all needed packages:
   fastapi, uvicorn, python-multipart, pymupdf, python-docx, networkx,
   google-generativeai, sqlalchemy, python-dotenv

4. A .env.example file with: GEMINI_API_KEY=your_key_here

Include instructions for running the server.
```

### How to Test Your Component
1. Start the server: `uvicorn main:app --reload`
2. Open browser at `http://localhost:8000/health` — should show `{"status":"ok"}`
3. Open `http://localhost:8000/docs` — FastAPI gives you a free interactive API explorer
4. Use the API explorer to upload two test files and see what comes back

### How It Connects to Other Components
- **Calls Component 1** — file text extraction
- **Calls Component 2** — clause extraction
- **Calls Component 3** — graph building
- **Calls Component 4** — contradiction detection
- **Calls Component 5** — redline generation
- **Calls Component 9** — saves results to database
- **Receives requests from Component 7** — the React frontend calls this

---

---

## Component 7 — React Frontend — Upload & Report UI

### What This Component Does
This is **what the judges and users see**. A clean web page where they can upload contract files, click a button, and see the full risk report displayed nicely.

It has two main screens:
1. **Upload screen** — drag and drop two files, click Analyze
2. **Results screen** — see the list of risks, each with severity, description, original text, and suggested fix

### Inputs
- User clicking and uploading files
- JSON response from Component 6 (FastAPI server)

### Outputs
- A rendered web page showing the analysis results

### Pages and Components to Build

**Page 1 — Upload Page**
- Title: "Contract & SOW Risk Analyzer"
- Two upload boxes side by side — one for MSA, one for SOW
- Each box shows filename after file is selected
- "Analyze Contracts" button (disabled until both files are selected)
- Loading state: button shows "Analyzing..." with a spinner while waiting
- Error state: show error message if analysis fails

**Page 2 — Results Page**
- Summary bar at the top: "3 HIGH risks, 2 MEDIUM risks, 1 LOW risk"
- List of RiskCards (see below)
- Sidebar or tab for the dependency graph (from Component 8)
- "Download Report" button (optional)
- "Analyze Another Contract" button to go back to upload

**RiskCard Component**
- Severity badge (RED for HIGH, YELLOW for MEDIUM, GREEN for LOW, BLACK for BLOCKER)
- Risk type (CONTRADICTION / OVERRIDE / MISSING_DOCUMENT / FINANCIAL_CLAUSE)
- Location: which sections are involved (e.g., "MSA § 4.1 vs SOW § 2.3")
- Description text
- Expandable section: show original text and suggested fix side by side
- Original text with a strikethrough on changed words
- Suggested text with changed words highlighted in green

**MissingDocCard Component**
- Red/black border to distinguish from normal risks
- Clear message: "Cannot evaluate — [Document Name] not uploaded"
- Icon showing a blocked/refused state

### Exact Tasks to Complete

**Task 1 — Project setup**
- Create React + Vite project
- Install TailwindCSS, Axios, react-hot-toast
- Create folder structure: `src/pages/`, `src/components/`, `src/api/`
- Make sure `npm run dev` works and shows a blank page

**Task 2 — API service layer**
- Create `src/api/contractApi.js`
- Write a function `analyzeContracts(msaFile, sowFile)` that sends files to `POST /upload`
- Write a function `getHistory()` that calls `GET /history`
- Handle loading states and errors

**Task 3 — Upload page**
- Build `src/pages/UploadPage.jsx`
- Two FileUpload components with drag-and-drop
- Analyze button with loading spinner
- On success, navigate to Results page with data

**Task 4 — RiskCard component**
- Build `src/components/RiskCard.jsx`
- Takes a risk object as props
- Shows all fields described above
- Expandable "Show Details" section for original vs suggested text
- Color-coded by severity

**Task 5 — Results page**
- Build `src/pages/ResultsPage.jsx`
- Summary counts at top
- Map over risks and render a RiskCard for each
- Separate section for MISSING_DOCUMENT refusals
- Placeholder area for the graph (Component 8 will fill this in)

### Files to Create
```
frontend/
  src/
    api/
      contractApi.js        ← Task 2
    components/
      RiskCard.jsx          ← Task 4
      MissingDocCard.jsx    ← Task 4
      FileUpload.jsx        ← Task 3
      LoadingSpinner.jsx    ← Task 3
    pages/
      UploadPage.jsx        ← Task 3
      ResultsPage.jsx       ← Task 5
    App.jsx                 ← routing between pages
    main.jsx
```

### Claude Prompt to Get Started
```
I am building a React frontend with Tailwind CSS for a contract risk analyzer hackathon project.

Write me these components:

1. FileUpload.jsx — a drag-and-drop file upload component that:
   - Has a dashed border box with a file icon and text "Drop your MSA here or click to browse"
   - Accepts only .pdf and .docx files
   - Shows the filename after a file is selected
   - Has a label prop for "Upload MSA" or "Upload SOW"
   - Calls an onChange prop with the selected file

2. RiskCard.jsx — a card component showing a contract risk that:
   - Takes props: severity ("HIGH"/"MEDIUM"/"LOW"/"BLOCKER"), type, location, description,
     original_text, suggested_text, change_summary
   - Shows a colored badge: HIGH=red, MEDIUM=yellow, LOW=green, BLOCKER=black
   - Has an expandable "Show Details" section that reveals original_text and suggested_text side by side
   - Uses Tailwind for all styling

3. UploadPage.jsx — a page with:
   - A title "Contract & SOW Risk Analyzer"
   - Two FileUpload components side by side
   - An "Analyze Contracts" button that is disabled until both files are selected
   - When clicked, calls POST http://localhost:8000/upload with both files using Axios FormData
   - Shows a loading spinner during the API call
   - On success, stores the result in state and shows a success message

Use Tailwind CSS classes for all styling. Keep it clean and professional.
```

### How to Test Your Component
1. Run `npm run dev` — see the upload page
2. Select two files — button should become enabled
3. Click Analyze — should show loading spinner
4. Even if the backend is not ready, check: does the spinner show? Does the error message show if backend is down?

### How It Connects to Other Components
- **Sends files to Component 6** — FastAPI server
- **Displays output from Component 6** — the risk JSON
- **Hosts Component 8** — the graph visualization lives inside the Results page

---

---

## Component 8 — Graph Visualization (Vis.js)

### What This Component Does
This is the **visual wow factor** for the demo. It takes the clause dependency graph (JSON from Component 3) and draws it as an interactive network diagram in the browser.

Judges can click on nodes to see the full clause text, zoom in and out, and drag nodes around. Contradictions show up as red edges. Missing connections show up as dashed lines.

### Inputs
- Graph JSON from Component 6: `{ nodes: [...], edges: [...], circular_references: [...] }`

### Outputs
- An interactive network graph rendered in the browser

### Visual Design Rules
| Node Type | Color | Shape |
|-----------|-------|-------|
| MSA clause | Purple (#7F77DD) | Box |
| SOW clause | Teal (#1D9E75) | Box |
| Clause with HIGH risk | Red (#E24B4A) | Box with red border |

| Edge Type | Color | Style |
|-----------|-------|-------|
| Normal reference | Gray | Solid arrow |
| Cross-document reference | Blue | Solid arrow, thicker |
| Contradiction detected | Red | Dashed arrow |
| Circular reference | Dark Red | Dotted arrow |

### Exact Tasks to Complete

**Task 1 — Set up Vis.js in React**
- Install `vis-network` and `vis-data`
- Create a `ClauseGraph.jsx` component that renders a Vis.js network
- Use a `useRef` and `useEffect` to initialize the network on a `<div>` container
- Pass `nodes` and `edges` as props
- Make sure the graph renders with default settings first

**Task 2 — Apply contract-specific styling**
- Color MSA nodes purple, SOW nodes teal
- Color contradiction edges red and make them dashed
- Color circular reference edges dark red and dotted
- Add node labels showing section number (e.g., "MSA § 4.1")
- Set physics options so nodes space themselves out nicely

**Task 3 — Click interaction — show clause details**
- When a user clicks a node, show a side panel with the full clause text
- Side panel should show: section number, title, full text, document type
- If the clause has a risk attached, show the risk severity badge too
- Add a close button to hide the side panel

**Task 4 — Highlight circular references**
- If there are circular references, add a red warning banner at the top of the graph
- Show the cycle path: "Circular loop: SOW § 5 → SOW § 9 → SOW § 5"
- The nodes involved in the cycle should have a red glowing border

**Task 5 — Graph controls**
- Add a "Fit to screen" button that resets the zoom and centers the graph
- Add a legend showing what each color means
- Add a filter: checkboxes to show/hide MSA nodes, SOW nodes, or only contradiction edges

### Files to Create
```
frontend/
  src/
    components/
      ClauseGraph.jsx       ← Task 1, 2 — main graph component
      GraphSidePanel.jsx    ← Task 3 — clause detail panel
      GraphLegend.jsx       ← Task 5 — color legend
      CycleWarning.jsx      ← Task 4 — circular reference banner
      GraphControls.jsx     ← Task 5 — fit/filter buttons
```

### Claude Prompt to Get Started
```
I am building a React component for a contract analyzer that visualizes clause dependencies.

Write me ClauseGraph.jsx that:
- Uses the vis-network library to render an interactive network graph
- Takes props: nodes (array) and edges (array)
- Each node has: id, label, title (hover tooltip), document_type ("MSA" or "SOW"), text, has_risk (bool)
- Each edge has: from, to, edge_type ("reference"/"cross_document"/"contradiction"/"circular")
- Renders MSA nodes as purple boxes (#7F77DD background, white text)
- Renders SOW nodes as teal boxes (#1D9E75 background, white text)
- Renders contradiction edges as red dashed arrows
- Renders circular reference edges as dark red dotted arrows
- When a node is clicked, calls an onNodeClick(nodeId) prop with the clicked node's ID
- Uses useRef to hold the network instance and useEffect to initialize it
- Sets physics: hierarchicalRepulsion layout so nodes don't overlap

Also write GraphSidePanel.jsx that:
- Takes props: clause (object with section_number, title, text, document_type) and onClose (function)
- Shows the clause details in a fixed panel on the right side
- Has a close button that calls onClose
- Shows severity badge if clause.risk exists

Use Tailwind CSS for panel styling.
```

### How to Test Your Component
1. Create a dummy graph JSON with 5 nodes and 4 edges (do not need real contract data)
2. Include one contradiction edge (red) and one circular reference
3. Render `<ClauseGraph nodes={...} edges={...} />` in your app
4. Check: do colors look right? Does clicking a node open the side panel?

### How It Connects to Other Components
- **Receives data from Component 6** — the graph JSON from the analysis
- **Lives inside Component 7** — the Results page renders this component
- **Displays output from Component 3** — the dependency graph data

---

---

## Component 9 — Audit Trail & Database

### What This Component Does
Every time an analysis runs, the system needs to **save everything** — the original files, the clauses found, the risks detected, and the AI suggestions. This lets a human reviewer come back later and see exactly what the AI decided and why.

This is the simplest component technically — just database tables and save/load functions.

### Inputs
- Complete analysis result (risks, clauses, graph, redlines)
- Filenames of the uploaded documents
- Timestamp of when analysis ran

### Outputs
- Saved records in SQLite database
- Functions to retrieve past analyses

### Database Tables

**Table: analyses**
| Column | Type | Description |
|--------|------|-------------|
| id | INTEGER PRIMARY KEY | Auto-increment ID |
| timestamp | DATETIME | When the analysis ran |
| msa_filename | TEXT | Name of MSA file uploaded |
| sow_filename | TEXT | Name of SOW file uploaded |
| total_risks | INTEGER | Total number of risks found |
| high_count | INTEGER | Number of HIGH severity risks |
| medium_count | INTEGER | Number of MEDIUM severity risks |
| low_count | INTEGER | Number of LOW severity risks |
| status | TEXT | "COMPLETE" or "ERROR" |

**Table: risks**
| Column | Type | Description |
|--------|------|-------------|
| id | INTEGER PRIMARY KEY | Auto-increment ID |
| analysis_id | INTEGER | Foreign key to analyses table |
| risk_id | TEXT | e.g. "RISK-001" |
| type | TEXT | "CONTRADICTION", "OVERRIDE", etc. |
| severity | TEXT | "HIGH", "MEDIUM", "LOW", "BLOCKER" |
| clause_a_section | TEXT | First clause section number |
| clause_b_section | TEXT | Second clause section number |
| description | TEXT | What the risk is |
| original_text | TEXT | Original clause text |
| suggested_text | TEXT | AI's suggested fix |
| change_summary | TEXT | One-line summary of the change |

**Table: clauses**
| Column | Type | Description |
|--------|------|-------------|
| id | INTEGER PRIMARY KEY | Auto-increment ID |
| analysis_id | INTEGER | Foreign key to analyses table |
| section_number | TEXT | e.g. "4.1" |
| document_type | TEXT | "MSA" or "SOW" |
| title | TEXT | Section title |
| text | TEXT | Full clause text |
| clause_type | TEXT | "payment", "liability", etc. |

### Exact Tasks to Complete

**Task 1 — Set up SQLite database with SQLAlchemy**
- Create database models for the three tables above
- Write a `create_tables()` function that initializes the database
- Database file should be `contract_analyzer.db` in the backend folder

**Task 2 — Write save functions**
- `save_analysis(msa_filename, sow_filename, risks, clauses)` — saves a complete analysis
- Returns the analysis ID so it can be referenced later
- Save all risks and clauses linked to the analysis ID

**Task 3 — Write load functions**
- `get_all_analyses()` — returns list of all past analyses (summary only, not full data)
- `get_analysis_by_id(analysis_id)` — returns one complete analysis with all risks and clauses
- Format results as clean dictionaries ready to be sent as JSON

**Task 4 — Add to FastAPI routes**
- Call `save_analysis(...)` at the end of the `/upload` endpoint (in Component 6)
- Wire up the `/history` endpoint to call `get_all_analyses()`
- Wire up the `/analysis/{id}` endpoint to call `get_analysis_by_id(id)`

### Files to Create
```
backend/
  database/
    __init__.py
    models.py               ← Task 1 — SQLAlchemy models
    database.py             ← Task 1 — DB connection and create_tables()
    save_functions.py       ← Task 2 — save analysis results
    load_functions.py       ← Task 3 — retrieve past analyses
    test_database.py        ← Test save and load
```

### Claude Prompt to Get Started
```
I am building a contract analyzer. Write me a SQLite database module using SQLAlchemy:

1. models.py with three SQLAlchemy models:
   - Analysis: id, timestamp, msa_filename, sow_filename, total_risks, high_count,
     medium_count, low_count, status
   - Risk: id, analysis_id (FK), risk_id, type, severity, clause_a_section,
     clause_b_section, description, original_text, suggested_text, change_summary
   - Clause: id, analysis_id (FK), section_number, document_type, title, text, clause_type
   Use SQLAlchemy declarative base. All string fields use TEXT type.

2. database.py that:
   - Creates a SQLite engine connecting to "contract_analyzer.db"
   - Creates a SessionLocal factory
   - Has a create_tables() function that creates all tables if they don't exist
   - Has a get_db() dependency function for FastAPI

3. save_functions.py with save_analysis(db, msa_filename, sow_filename, risks, clauses) that:
   - Creates an Analysis record
   - Creates Risk records for each risk in the list
   - Creates Clause records for each clause in the list
   - Commits everything and returns the analysis ID

4. load_functions.py with:
   - get_all_analyses(db) returning a list of analysis summaries (no clause/risk details)
   - get_analysis_by_id(db, analysis_id) returning the full analysis with risks and clauses

Include a test that saves a dummy analysis and reads it back.
```

### How to Test Your Component
1. Run `create_tables()` — check that `contract_analyzer.db` file is created
2. Call `save_analysis(...)` with dummy data
3. Call `get_all_analyses()` — should return your saved analysis
4. Call `get_analysis_by_id(1)` — should return full details
5. Open the `.db` file with any SQLite viewer to confirm data is there

### How It Connects to Other Components
- **Receives data from Component 5** — final output to save
- **Called by Component 6** — FastAPI triggers saves and loads

---

---

## Component 10 — Sample Data + Demo + Integration

### What This Component Does
This component has three jobs:

1. **Sample contracts** — Create two realistic contract files (MSA + SOW) with deliberate contradictions built in, so the demo always works
2. **Integration** — Connect all components together and make sure data flows correctly from Component 1 through to Component 7
3. **Demo script** — Prepare and rehearse the 3-minute presentation for judges

This is the least technical component but the most important for winning.

### Exact Tasks to Complete

**Task 1 — Create the sample MSA document**

Create a Word document (or PDF) called `Sample_MSA.docx` with these sections:

```
MASTER SERVICES AGREEMENT

Section 1 — Definitions
[standard definitions paragraph]

Section 2 — Scope of Services
Services shall be provided as defined in any applicable Statement of Work.

Section 3 — Term
This agreement is effective for 12 months from signing date.

Section 4 — Payment Terms
4.1 All invoices shall be paid within thirty (30) days of receipt.
4.2 Late payments shall incur a fee of 1.5% per month.
4.3 No late fees shall be waived under any circumstances.

Section 5 — Intellectual Property
All work product created under this agreement is owned by the Client.

Section 6 — Confidentiality
Both parties agree to keep all information confidential for 3 years.

Section 7 — Liability
7.1 Total liability of either party shall not exceed the total value of the contract.
7.2 Neither party shall be liable for indirect or consequential damages.

Section 8 — Termination
8.1 Either party may terminate this agreement with thirty (30) days written notice.
8.2 Termination does not affect any outstanding SOW obligations.

Section 9 — Governing Law
This agreement is governed by the laws of India.
```

**Task 2 — Create the sample SOW document**

Create `Sample_SOW.docx` with these deliberate contradictions:

```
STATEMENT OF WORK — Software Development Project

Section 1 — Project Overview
[project description paragraph]

Section 2 — Payment Schedule
2.1 Payments shall be made in milestones as follows:
    - 30% on project kickoff
    - 40% on delivery of beta version
    - 30% on final delivery
2.2 All milestone payments are due within forty-five (45) days of invoice.
[CONTRADICTION WITH MSA SECTION 4.1 — 30 days vs 45 days]

Section 3 — Deliverables
3.1 Deliverables are as specified in Schedule 1 – Project Scope Document.
[MISSING DOCUMENT REFERENCE — Schedule 1 is not uploaded]

Section 4 — Timeline
Project shall be completed within 6 months of kickoff.

Section 5 — Penalties
5.1 Late delivery penalties are as defined in Section 9.
[START OF CIRCULAR REFERENCE]

Section 6 — Intellectual Property
Notwithstanding MSA Section 5, all developed code remains property of the Vendor
for a period of 6 months post-delivery.
[OVERRIDE — contradicts MSA Section 5]

Section 7 — Liability
Notwithstanding MSA Section 7, liability for data breaches shall be uncapped.
[OVERRIDE — contradicts MSA Section 7]

Section 8 — Termination
Either party may terminate this SOW with seven (7) days notice.
[CONTRADICTION WITH MSA SECTION 8.1 — 7 days vs 30 days]

Section 9 — Penalty Amounts
9.1 Penalty amounts are determined based on Section 5 of this SOW.
[CIRCULAR REFERENCE COMPLETE — Section 5 references Section 9, Section 9 references Section 5]
```

**Task 3 — Integration testing**
- Run the full system with the sample contracts
- Upload both files through the React UI
- Confirm the system finds all 5 built-in issues:
  - Contradiction 1: payment 30 days vs 45 days (HIGH)
  - Missing doc: Schedule 1 not uploaded (BLOCKER)
  - Circular ref: Section 5 ↔ Section 9 (CRITICAL)
  - Override 1: IP ownership (HIGH)
  - Override 2: liability cap (HIGH)
  - Contradiction 2: termination 30 days vs 7 days (HIGH)
- If any are missed, report the issue to the relevant component owner

**Task 4 — Fix integration bugs**
- The most common integration issue: data format mismatch
- Component 2 outputs clause JSON → Component 3 expects a specific format
- Check that the shape of data flowing between each component matches
- Act as the person who tests and reports bugs — not the person who fixes them (that is the component owner's job)

**Task 5 — Prepare the demo script**

Practice this exact 3-minute script:

```
[0:00 - 0:30] — Introduction
"We built a Contract and SOW Risk Analyzer. Every company signs hundreds of contracts every year.
 Hidden contradictions between the Master Agreement and the Statement of Work cause legal disputes
 that cost millions. Our system finds these automatically in seconds."

[0:30 - 1:00] — Upload
"I am uploading a Master Services Agreement and a Statement of Work now.
 Notice the MSA says 30-day payment terms. Let us see what the SOW says."

[1:00 - 1:45] — Results
"The system found 6 issues. Let me show you the most important one.
 HIGH SEVERITY: The SOW specifies 45-day payment window — that directly contradicts
 the MSA's 30-day requirement. The system tells us which clause wins and gives us
 the exact word-level fix to apply."

[1:45 - 2:15] — Override and Missing Doc
"Here is something even more dangerous — a hidden override. The SOW says
 'Notwithstanding MSA Section 7, liability is uncapped.' Our system catches this
 automatically because it builds a dependency graph of all clause relationships.
 And here — the SOW references Schedule 1 which we did not upload.
 The system REFUSES to evaluate it rather than guessing. This is a critical safety feature."

[2:15 - 2:45] — Graph
"This is our dependency graph. Purple nodes are MSA clauses, teal are SOW.
 Red edges show contradictions. You can see the circular reference here —
 Section 5 and Section 9 point to each other, making both clauses legally unenforceable."

[2:45 - 3:00] — Close
"Everything is saved in an audit trail so lawyers can review every AI decision.
 No assumptions, no hallucinations — if a document is missing, we say so.
 That is the Contract Risk Analyzer."
```

**Task 6 — Prepare slides**
Create 5 slides:
1. Title slide: "Contract & SOW Risk Analyzer"
2. Problem slide: "Contradiction costs companies millions" (add one real statistic from Google)
3. Solution slide: the 6-step pipeline diagram
4. Demo slide: screenshot of the risk report output
5. Tech stack slide: list of all free tools used

### Files to Create
```
demo/
  Sample_MSA.docx           ← Task 1
  Sample_SOW.docx           ← Task 2
  integration_test.md       ← Task 3 — checklist of what to verify
  demo_script.md            ← Task 5 — word-for-word demo script
  slides_outline.md         ← Task 6 — slide content

backend/
  test_integration.py       ← Task 3, 4 — automated integration test
```

### Claude Prompt to Get Started
```
I am preparing demo materials for a hackathon project — a Contract Risk Analyzer.

Write me two things:

1. The full text of a sample Master Services Agreement with these sections:
   Definitions, Scope, Term, Payment Terms (Net-30, 1.5% late fee, no waivers),
   IP Ownership (client owns all), Confidentiality, Liability Cap (capped at contract value),
   Termination (30-day notice), Governing Law. Make it sound like a real professional legal document.

2. The full text of a sample Statement of Work that deliberately contradicts the MSA in these ways:
   - Payment terms say 45 days (contradicts MSA's 30 days)
   - References "Schedule 1 – Project Scope Document" without it being provided
   - Section 5 references Section 9 and Section 9 references Section 5 (circular reference)
   - Says "Notwithstanding MSA Section on IP, code stays with Vendor for 6 months" (override)
   - Says "Notwithstanding MSA Section on Liability, data breach liability is uncapped" (override)
   - Termination says 7 days notice (contradicts MSA's 30 days)

Format both as realistic, professional legal document text.
```

### How It Connects to Other Components
- **Tests all components** — is the integration glue
- **Provides input to all components** — the sample contracts are used to test everything
- **Owns the demo** — this person presents in front of judges

---

---

## Integration Points — How Components Talk to Each Other

```
Component 1 (File Extraction)
    └── outputs: { msa_text: string, sow_text: string }
    └── consumed by: Component 2

Component 2 (Clause Extraction)
    └── outputs: { msa_clauses: [ClauseObject], sow_clauses: [ClauseObject] }
    └── consumed by: Component 3, Component 4

Component 3 (Graph Builder)
    └── outputs: { nodes, edges, circular_references, clause_pairs_to_check }
    └── consumed by: Component 4, Component 8

Component 4 (Contradiction Detector)
    └── outputs: [RiskObject]
    └── consumed by: Component 5

Component 5 (Redline Generator)
    └── outputs: { risks_with_redlines: [RiskObject], missing_docs: [RefusalObject] }
    └── consumed by: Component 6, Component 9

Component 6 (FastAPI Server)
    └── orchestrates all of the above
    └── sends final JSON to Component 7

Component 7 (React UI)
    └── displays everything to user
    └── hosts Component 8

Component 8 (Graph Visualization)
    └── renders inside Component 7

Component 9 (Database)
    └── saves output from Component 5
    └── called by Component 6
```

---

## Agreed Data Formats — Read This Before You Start

Everyone must use these exact formats so data flows correctly between components.

### ClauseObject
```json
{
  "section_number": "4.1",
  "title": "Payment Terms",
  "text": "Full clause text here...",
  "document_type": "MSA",
  "page_number": 4,
  "references_to": ["8.2", "12"],
  "clause_type": "payment"
}
```

### RiskObject
```json
{
  "risk_id": "RISK-001",
  "type": "CONTRADICTION",
  "severity": "HIGH",
  "clause_a_section": "MSA-4.1",
  "clause_b_section": "SOW-2.3",
  "description": "Payment term conflict",
  "original_text": "Payment in 45 days...",
  "suggested_text": "Payment in 30 days...",
  "change_summary": "Change 45 to 30 days",
  "confidence": 0.95
}
```

### GraphObject
```json
{
  "nodes": [
    { "id": "MSA-4.1", "label": "MSA § 4.1", "title": "Payment Terms", "document_type": "MSA", "text": "..." }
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

## Picking Your Component — Quick Guide

| If you are good at... | Pick Component |
|----------------------|----------------|
| Python + AI/API calls | 2 or 4 (hardest, most important) |
| Python + general coding | 1, 3, or 6 |
| JavaScript / React | 7 or 8 |
| Databases / SQL | 9 |
| Organizing + presenting | 10 |
| Any Python beginner | 1, 5, or 9 (easiest with Claude) |
| Any JS beginner | 7 (Claude writes 90% of it) |

> **Team of 5 suggested split:**
> - Person A: Components 2 + 4 (AI prompts — one person should own all Gemini calls)
> - Person B: Components 1 + 6 (file parsing + server)
> - Person C: Component 7 (full frontend)
> - Person D: Components 3 + 8 (graph backend + graph UI)
> - Person E: Components 5 + 9 + 10 (redlines + database + demo)

---

## The Most Important Rule

> **Build your component so it works alone first.**
> Test it with dummy input before connecting to other components.
> When all components work alone, integration takes 2 hours instead of 10.

---

*Last updated for Hackathon PS4 — Contract & SOW Risk Analyzer*
*Total estimated build time across all components: 42–52 hours across 5 people*
