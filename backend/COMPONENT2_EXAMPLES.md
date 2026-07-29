# Component 2 — Input & Output Examples

> This file shows exactly what Component 2 receives and what it produces,
> with real-looking examples so you can understand every field.

---

## The Simple Idea

Component 2 takes a **wall of legal text** and breaks it into **structured
objects** that the rest of the system can read, compare, and graph.

```
Raw contract text  →  Component 2  →  List of clause objects
```

Think of it like parsing an unstructured PDF resume into a structured database
record with fields like `name`, `email`, `experience`. Component 2 does the
same for legal contracts.

---

## Example 1 — A Payment Clause

### Input (raw contract text)

```
4. PAYMENT TERMS

4.1 Invoicing
All invoices shall be submitted by Provider to Customer on a monthly basis.
Customer shall pay all undisputed amounts within thirty (30) days of receipt
of invoice. Late payments shall accrue interest at 1.5% per month.

4.2 Disputed Invoices
If Customer disputes any invoice, Customer shall notify Provider in writing
within ten (10) days of receipt, referencing Section 4.1 and Exhibit B
(Dispute Resolution Procedures).
```

### Output (what Component 2 returns)

```json
[
  {
    "section_number": "4.1",
    "title": "Invoicing",
    "text": "All invoices shall be submitted by Provider to Customer on a monthly basis. Customer shall pay all undisputed amounts within thirty (30) days of receipt of invoice. Late payments shall accrue interest at 1.5% per month.",
    "document_type": "MSA",
    "clause_type": "payment",
    "references_to": [],
    "has_obligation": true
  },
  {
    "section_number": "4.2",
    "title": "Disputed Invoices",
    "text": "If Customer disputes any invoice, Customer shall notify Provider in writing within ten (10) days of receipt, referencing Section 4.1 and Exhibit B (Dispute Resolution Procedures).",
    "document_type": "MSA",
    "clause_type": "payment",
    "references_to": ["4.1", "Exhibit B"],
    "has_obligation": true
  }
]
```

---

## Example 2 — Termination Clauses

### Input

```
8. TERMINATION

8.1 Termination for Convenience
Either party may terminate this Agreement upon sixty (60) days prior written
notice to the other party. Upon termination, all outstanding invoices under
Section 4.1 become immediately due.

8.2 Termination for Cause
Either party may terminate this Agreement immediately upon written notice if
the other party materially breaches this Agreement and fails to cure such
breach within thirty (30) days after receiving written notice thereof.
```

### Output

```json
[
  {
    "section_number": "8.1",
    "title": "Termination for Convenience",
    "text": "Either party may terminate this Agreement upon sixty (60) days prior written notice to the other party. Upon termination, all outstanding invoices under Section 4.1 become immediately due.",
    "document_type": "MSA",
    "clause_type": "termination",
    "references_to": ["4.1"],
    "has_obligation": false
  },
  {
    "section_number": "8.2",
    "title": "Termination for Cause",
    "text": "Either party may terminate this Agreement immediately upon written notice if the other party materially breaches this Agreement and fails to cure such breach within thirty (30) days after receiving written notice thereof.",
    "document_type": "MSA",
    "clause_type": "termination",
    "references_to": [],
    "has_obligation": false
  }
]
```

---

## Example 3 — Confidentiality Clause

### Input

```
6. CONFIDENTIALITY

6.1 Non-Disclosure
Each party agrees to hold the other party's Confidential Information in strict
confidence and shall not disclose such information to any third party without
prior written consent. This obligation survives termination of the Agreement
per Section 8.1 for a period of five (5) years.
```

### Output

```json
[
  {
    "section_number": "6.1",
    "title": "Non-Disclosure",
    "text": "Each party agrees to hold the other party's Confidential Information in strict confidence and shall not disclose such information to any third party without prior written consent. This obligation survives termination of the Agreement per Section 8.1 for a period of five (5) years.",
    "document_type": "MSA",
    "clause_type": "confidentiality",
    "references_to": ["8.1"],
    "has_obligation": true
  }
]
```

---

## Example 4 — Financial Table

If the contract contains a Markdown table (preserved by Component 1's PDF parser):

### Input

```
| Milestone        | Amount   | Due Date   |
|------------------|----------|------------|
| Design Complete  | $25,000  | 2024-03-01 |
| UAT Sign-off     | $50,000  | 2024-06-01 |
| Go Live          | $25,000  | 2024-09-01 |
```

### Output

Tables are **extracted before Gemini** and returned as a special clause type.
They are NOT sent to Gemini — their structure is preserved exactly.

```json
{
  "section_number": "TABLE-1",
  "title": "Financial Table",
  "text": "| Milestone | Amount | Due Date |\n|---|---|---|\n| Design Complete | $25,000 | 2024-03-01 |\n| UAT Sign-off | $50,000 | 2024-06-01 |\n| Go Live | $25,000 | 2024-09-01 |",
  "clause_type": "financial_table",
  "document_type": "MSA",
  "references_to": [],
  "is_financial": true
}
```

In the dependency graph this node appears in **grey** — visually separate from
legal text clauses.

---

## What Every Field Means

| Field | Example Value | What it does |
|-------|---------------|--------------|
| `section_number` | `"4.1"` | Becomes the graph node ID (`MSA-4.1`). Must match exactly what's in the contract. |
| `title` | `"Invoicing"` | The section heading. Shown as the label on the graph node. |
| `text` | `"All invoices shall..."` | Full clause text verbatim. Component 4 reads this to detect contradictions. |
| `document_type` | `"MSA"` or `"SOW"` | Determines node colour in graph — purple = MSA, teal = SOW. |
| `clause_type` | `"payment"` | Used to pair MSA and SOW clauses of the same type for contradiction checking. |
| `references_to` | `["4.1", "Exhibit B"]` | These become directed arrows in the dependency graph. |
| `has_obligation` | `true` | `true` = clause uses "shall/must" (binding). `false` = uses "may/can" (permissive). |

---

## The 11 Clause Types

Gemini classifies every clause into one of these:

| Type | What it covers | Example language |
|------|----------------|-----------------|
| `payment` | Fees, invoices, billing cycles | "Customer shall pay within 30 days..." |
| `termination` | How/when the contract ends | "Either party may terminate upon 60 days notice..." |
| `liability` | Who bears responsibility for damages | "Provider shall indemnify Customer against..." |
| `liability_cap` | Maximum limit of liability | "In no event shall liability exceed $500,000..." |
| `confidentiality` | NDA obligations, data handling | "Each party shall hold in strict confidence..." |
| `ip` | Who owns intellectual property | "All work product shall be the sole property of..." |
| `governing_law` | Which state/country's law applies | "This Agreement shall be governed by the laws of..." |
| `warranties` | Guarantees about quality | "Provider warrants that the Services will perform..." |
| `dispute` | Arbitration, mediation process | "Any dispute shall be resolved by binding arbitration..." |
| `non_compete` | Non-solicitation, restrictions | "During the Term, neither party shall solicit..." |
| `other` | Everything else — boilerplate, definitions | "This Agreement constitutes the entire agreement..." |

---

## The Most Important Scenario — MSA vs SOW Conflict

This is the whole reason Component 2 exists.

Suppose the **MSA** (the master contract, uploaded by your teammate) says:

```json
{
  "section_number": "4.1",
  "document_type": "MSA",
  "clause_type": "payment",
  "text": "Customer shall pay all invoices within thirty (30) days of receipt."
}
```

And the **SOW** (the specific work order, uploaded separately) says:

```json
{
  "section_number": "2.2",
  "document_type": "SOW",
  "clause_type": "payment",
  "text": "All invoices shall be paid within forty-five (45) days of the invoice date."
}
```

### What happens next

**Component 3** sees two `payment` clauses — one from MSA, one from SOW — and
creates a topic pair:

```
MSA-4.1  ←→  SOW-2.2   (same type: payment)
```

**Component 4** receives both texts and flags:

```
CONTRADICTION DETECTED
MSA § 4.1 says: 30 days
SOW § 2.2 says: 45 days
→ SOW payment term contradicts the MSA. MSA governs — 30 days applies.
```

Without Component 2 turning the raw text into structured objects with
`clause_type` and `document_type`, this comparison is impossible.

---

## What "References To" Looks Like in the Graph

When a clause has `"references_to": ["4.1", "8.1"]`, Component 3 draws arrows:

```
[SOW § 2.2]  ──────→  [MSA § 4.1]
[SOW § 2.2]  ──────→  [MSA § 8.1]
```

Blue arrows = cross-document reference (SOW pointing to MSA)
Grey arrows  = same-document reference (MSA section pointing to another MSA section)
Red dashed   = "Notwithstanding" override (SOW overriding an MSA rule)

The richer the `references_to` lists Component 2 produces, the more accurate
and complete the dependency graph becomes.

---

## Full Real-World Output (Condensed)

For a 30-page MSA, Component 2 typically returns something like this:

```
34 clause objects total:
  - 8  payment clauses      (billing, fees, late payments, disputes)
  - 5  termination clauses  (convenience, cause, insolvency, notice)
  - 4  liability clauses    (indemnification, IP infringement)
  - 3  confidentiality      (NDA, data handling, return of info)
  - 3  ip clauses           (ownership, license grants, work for hire)
  - 2  warranties           (service quality, no malware)
  - 2  dispute resolution   (arbitration, governing law)
  - 7  other                (definitions, entire agreement, notices)
  - 0  financial tables     (no tables in this contract)
```

For a 50-page SOW:

```
114 clause objects total:
  - 22 payment clauses      (milestone schedule, invoicing, expenses)
  - 10 termination clauses
  - 18 other
  - 0  financial tables
  + 3  financial_table objects  (milestone payment table, SLA table, penalty table)
```

These two lists combined = 148 clauses → fed into Component 3 to build the
dependency graph.
