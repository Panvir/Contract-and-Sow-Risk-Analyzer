# Datasets Used in This Project — Complete Guide

This project uses three legal datasets, all under `Data_sets_hackathon/challenge-4-contract-sow-risk-analyzer/data/`.

---

## 1. ContractNLI

### What is it?
A dataset created by Stanford NLP. NLI stands for **Natural Language Inference** — the task of deciding whether one text **supports**, **contradicts**, or **does not mention** another text.

ContractNLI contains **423 real NDA (Non-Disclosure Agreement) documents** and **17 legal hypotheses** — statements that may or may not be true given what the NDA says.

### What does the data look like?

The dataset has two parts:

**Part 1 — The NDA documents.** Each document is a full NDA contract like this (document ID 34, UNHCR NDA):
```
NON-DISCLOSURE AND CONFIDENTIALITY AGREEMENT
This NON-DISCLOSURE AND CONFIDENTIALITY AGREEMENT ("Agreement") is made by
and between: (i) the Office of the United Nations High Commissioner for
Refugees... and (ii) ________________________, a company established in
accordance with the laws of...

5. All Confidential Information in any form and any medium, including all
copies thereof, disclosed to the Recipient shall be returned to UNHCR or
destroyed: (a) if a business relationship is not entered into with UNHCR on
or before the date which is three (3) months after the date both Parties
have signed the Agreement; or (b) promptly upon request by the UNHCR at any time.
```

**Part 2 — The 17 hypotheses.** These are standardized legal claims:

| Hypothesis ID | What it claims |
|---|---|
| nda-1 | All Confidential Information shall be expressly identified by the Disclosing Party |
| nda-2 | Confidential Information shall only include technical information |
| nda-3 | Confidential Information may include verbally conveyed information |
| nda-4 | Receiving Party shall not use any Confidential Information for any purpose other than the purposes stated |
| nda-5 | Receiving Party may share some Confidential Information with some of its employees |
| nda-7 | Receiving Party may share some Confidential Information with third-parties (consultants, agents, advisors) |
| nda-8 | Receiving Party shall notify Disclosing Party if required by law to disclose |
| nda-10 | Receiving Party shall not disclose the fact that Agreement was agreed or negotiated |
| nda-11 | Receiving Party shall not reverse engineer any objects embodying Confidential Information |
| nda-12 | Receiving Party may independently develop similar information |
| nda-13 | Receiving Party may acquire similar information from a third party |
| nda-15 | Agreement shall not grant Receiving Party any right to Confidential Information |
| nda-16 | Receiving Party shall destroy or return some Confidential Information upon termination |
| nda-17 | Receiving Party may create a copy of some Confidential Information |
| nda-18 | Receiving Party shall not solicit some of Disclosing Party's representatives |
| nda-19 | Some obligations of Agreement may survive termination |
| nda-20 | Receiving Party may retain some Confidential Information even after return or destruction |

**Part 3 — The labels.** For every document+hypothesis pair, an expert lawyer labelled it:
- **Entailment** — the NDA supports this claim (e.g. the NDA explicitly allows sharing with employees → nda-5 is entailed)
- **Contradiction** — the NDA contradicts this claim (e.g. the NDA says "copies must be destroyed" → nda-20 "may retain" is contradicted)
- **NotMentioned** — the NDA doesn't say anything about it

### Real contradiction example from the dataset

**Hypothesis nda-20:** "Receiving Party may retain some Confidential Information even after the return or destruction of Confidential Information."

**The NDA clause (Section 5, UNHCR document):** "All Confidential Information in any form and any medium, including all copies thereof, disclosed to the Recipient shall be **returned** to UNHCR **or destroyed**..."

**Label: Contradiction** — because the NDA says everything must be returned or destroyed, which directly contradicts the claim that some can be retained.

### How we use it
We use ContractNLI only for **benchmarking** — measuring how accurate our contradiction detector is. We:
1. Take only the **"Contradiction"** labelled pairs (841 total across the dataset)
2. Run our detector on each pair
3. Count how many we correctly identify as contradictions
4. Report the percentage as our accuracy score

The 423 documents and 17 hypotheses create ~7,191 total annotation pairs. We use stratified sampling to pick 34 representative pairs across all 12 hypothesis types that have at least one contradiction.

**Current benchmark score: 38–41%** with production Gemini model (zero-shot). Fine-tuned models achieve 85-90%.

**File:** `data/contract_nli/contract-nli/train.json` (~5 MB)

---

## 2. LEDGAR

### What is it?
A dataset of **60,000 individual contract clauses**, each labelled with its clause type (Payment, Termination, Confidentiality, etc.). It comes from 60,000 real SEC (US Securities and Exchange Commission) filings — contracts that public companies are required to submit publicly.

There are **100 different clause types** (called labels). Each row is one single clause — just a few sentences, not a full contract.

### What does the data look like?

Each row has just two fields: the text of the clause, and its label.

**Example — Label: Confidentiality**
```
You agree to hold the facts and circumstances surrounding the execution
of this Agreement and the Supplemental Release in strictest confidence.
```

**Example — Label: Payments**
```
Interest is payable monthly on the last calendar day of each month and
shall be computed on the basis of a 360-day year for the actual number of
days elapsed. In computing interest, all payments received after 12:00 p.m.
Pacific time on any day shall be deemed received on the next succeeding
business day.
```

**Example — Label: Terminations**
```
Either party may cancel or terminate this Agreement by giving writing
notice if the other party (i) becomes insolvent, is the subject of
bankruptcy or administration proceedings that are not dismissed within
ninety (90) days of filing or makes an assignment for the benefit of
creditors...
```

The 100 clause types include: Adjustments, Agreements, Amendments, Anti-Corruption Laws, Applicable Laws, Approvals, Arbitration, Assignments, Authority, Base Salary, Benefits, Binding Effects, Capitalization, Change In Control, Closings, Compliance With Laws, Confidentiality, Governing Laws, Indemnifications, Indemnity, Intellectual Property, Non-Disparagement, Payments, Terminations, Warranties, and 75 more.

### How we use it
We use LEDGAR to build **few-shot examples** for Gemini. When we ask Gemini to extract clauses from a user's uploaded contract, we show it 2 real examples of each clause type so it understands exactly what a "Payment clause" or "Confidentiality clause" looks like.

```
[Component 2 — AI Clause Extraction]
Prompt to Gemini includes:
  "Here are examples of Payment clauses from real contracts:
   Example 1: 'Interest is payable monthly on the last calendar day...'
   Example 2: '...'
   Now extract all Payment clauses from this contract: [user's contract text]"
```

This is called **few-shot prompting** — giving the model a few real examples before asking it to do the task. It significantly improves extraction accuracy vs asking with no examples.

**File format:** Apache Arrow IPC stream (`.arrow`) — a binary columnar format, not a text file. Read using PyArrow library.
**Files:**
- `data/ledgar/train/data-00000-of-00001.arrow` — the 60,000 clause rows
- `data/ledgar/train/dataset_info.json` — metadata with the 100 label names

---

## 3. CUAD (Contract Understanding Atticus Dataset)

### What is it?
A dataset created by the Atticus Project — a group of lawyers and ML researchers. It contains **510 real commercial contracts** (MSAs, NDAs, Service Agreements, Employment Agreements, etc.) with **expert-annotated clause labels** for 41 different clause types.

What makes CUAD special: the annotations were done by **trained lawyers**, not crowdworkers. Each clause answer is a direct text span from the contract — you can see exactly which sentence the lawyer highlighted.

### What does the data look like?

**The contract files** are plain `.txt` files, real commercial agreements filed with the SEC. For example:

`SERVICES AGREEMENT.txt`:
```
EXHIBIT 4.25 INFORMATION IN THIS EXHIBIT IDENTIFIED BY [***] IS CONFIDENTIAL
AND HAS BEEN EXCLUDED...

SERVICES AGREEMENT This Services Agreement (this "Agreement") is entered into
on October 1, 2019 and is made effective as of November 1, 2019 (the
"Effective Date"), by and between... [26,000+ characters of full contract]
```

**The annotation file** (`CUAD_v1.json`) is in SQuAD format — the same format used for reading comprehension benchmarks. For each contract and each clause type, it lists the exact text spans the lawyer identified:

```json
{
  "data": [
    {
      "title": "LIMEENERGYCO_09_09_1999-EX-10-DISTRIBUTOR AGREEMENT",
      "paragraphs": [
        {
          "qas": [
            {
              "id": "LIMEENERGYCO__Document Name",
              "question": "What is the document name?",
              "answers": [
                { "text": "DISTRIBUTOR AGREEMENT", "answer_start": 42 }
              ]
            },
            {
              "id": "LIMEENERGYCO__Governing Law",
              "question": "Which state/country's law governs this contract?",
              "answers": [
                { "text": "laws of the State of Illinois", "answer_start": 8291 }
              ]
            }
          ]
        }
      ]
    }
  ]
}
```

**Total stats:**
- 510 contracts (199 `.txt` files are available locally)
- 41 clause types annotated
- Examples: Document Name, Governing Law, Termination for Convenience, Limitation of Liability, Non-Compete, Change of Control, IP Ownership Assignment, Anti-Assignment

### How we use it
CUAD is used for **testing Component 2 (AI Clause Extraction) and Component 3 (Dependency Graph)**:

**Component 2 test:** Feed a real CUAD contract into our clause extractor and check whether the clause types our extractor finds match the clause types the lawyers annotated in `CUAD_v1.json`.

**Component 3 test:** Load two CUAD contracts — treating the first as an MSA and the second as a SOW — and run them through the dependency graph builder to verify it correctly detects cross-document dependencies.

**Files:**
- `data/cuad/CUAD_v1/full_contract_txt/**/*.txt` — 510 plain-text contracts
- `data/cuad/CUAD_v1/CUAD_v1.json` — lawyer annotations in SQuAD format

---

## Quick Summary

| Dataset | Size | Type of data | How we use it |
|---|---|---|---|
| **ContractNLI** | 423 NDAs, 17 hypotheses, ~7k annotation pairs | Full NDA contracts + legal expert labels (Contradiction / Entailment / NotMentioned) | **Benchmark** — measure accuracy of our contradiction detector |
| **LEDGAR** | 60,000 clauses, 100 clause types | Individual contract clauses from SEC filings | **Few-shot examples** — injected into Gemini prompts so it knows what each clause type looks like |
| **CUAD** | 510 contracts, 41 clause type labels | Full commercial contracts + lawyer-annotated clause spans | **Testing** — verify Component 2 (extraction) and Component 3 (graph) against real contracts |

---

## Why We Can't Commit These to Git

All three datasets are excluded from git via `.gitignore` because:
1. They are large (LEDGAR Arrow file alone is hundreds of MB)
2. They are research datasets with their own licenses — we cannot redistribute them
3. The real NDA documents in ContractNLI contain sensitive business language from actual companies
4. Our `backend/.env` with the Gemini API key is also excluded for security — never commit API keys

The datasets live in `Data_sets_hackathon/` which is a separate directory excluded in `.gitignore`.
