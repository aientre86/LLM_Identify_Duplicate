# Aviation Cyber Threat Incident Tagger (Hybrid NLP + Local Ollama)

A lightweight, 100% local Python tool that scans an Excel cyber-incident log and tags Column `T` (`Analyst Review`) as:

- **`Yes`** — first occurrence of a unique cyber incident, victim disclosure, or advisory
- **`duplicate`** — subsequent entries describing the same incident (even when titles/descriptions are paraphrased, omit the victim's name, or appear in follow-ups/roundups)

Instead of deleting rows, the script preserves your entire raw dataset and writes a reviewed copy (`<input>_reviewed.xlsx`) with optional audit columns (`Matched Row` and `Duplicate Reason`) so analysts can quickly filter `Analyst Review = "Yes"` and verify any flagged duplicate.

---

## Why Hybrid (Blocking + Local LLM)?

Simple string matching fails on real-world threat-intel feeds because:
- Different outlets paraphrase the same incident or omit victim names in headlines (e.g., *"One of the World's Busiest Airports..."* vs. *"Changi Airport..."*).
- Organisation names vary (`Changi Airport`, `Changi Airport Group (CAG)`, `Singapore Changi Airport`).
- Dates mix Excel serial numbers (`46366`) and free text (`2026-12-06 (Date detected...)`).
- Multi-incident roundups and policy follow-up articles reference an already-logged breach.

This script solves that in two fast stages at **$0 API cost** and **100% data privacy**:

```mermaid
flowchart LR
    A[Read Excel RawData] --> B[Normalize Dates, Text & Entities]
    B --> C[Local TF-IDF + Entity/Number Blocking]
    C -->|No candidate >= min-sim| D[Fast-path: Mark 'Yes']
    C -->|Top 1-3 candidates| E[Local Ollama LLM JSON Judge]
    E -->|is_duplicate = true| F[Mark 'duplicate' + Matched Row]
    E -->|is_duplicate = false| G[Mark 'Yes' & Add to Seen]
    D --> H[Save *_reviewed.xlsx]
    F --> H
    G --> H
```

---

## How It Works Under the Hood

### 1. Data Normalization

Before any comparison happens, each row's noisy fields are cleaned and standardized into comparable features:

- **Date Normalization (`parse_date`):**
  Excel sheets often mix date formats in Column `C`. The script normalizes all of them into a standard `YYYY-MM-DD` date:
  - Native Excel `date` / `datetime` objects are used directly.
  - Excel 1900 serial numbers (e.g., `46366`) are converted via `1899-12-30 + N days`.
  - Free-text dates (e.g., `2026-12-06 (Date detected; initial compromise date not disclosed)`) are extracted with a `YYYY-MM-DD` / `YYYY/MM/DD` regex.
  - If Column `C` is empty or unparseable, the script falls back to extracting a publication date embedded in Column `A` (`title`).

- **Text & Number Normalization (`extract_features`):**
  Columns `A` (`title`), `D` (`desc`), and `H` (`Organisation`) are combined and lowercased, then normalized for common reporting variations:
  - **Scale / unit normalization:** `1.7 million`, `1.7 mn.`, and `1.7m` are all unified to `1.7m`.
  - **Comma-separated numbers:** `46,000` becomes `46000`.
  - **Domain stopword removal:** Both standard English stopwords and generic aviation/cyber terms (`cyberattack`, `breach`, `ransomware`, `airline`, `airport`, `passenger`, `warning`, `infrastructure`, etc.) are stripped so two unrelated aviation ransomware stories don't look artificially similar.
  - **Unigrams + Bigrams:** The script builds a token frequency counter of single words and consecutive word pairs (e.g., `changi_airport`, `passport_details`) to preserve phrase context.

- **Organisation Entity Extraction:**
  Distinctive tokens are extracted from Column `H` (`Organisation`) after filtering out generic sector words (`airport`, `airlines`, `group`, `international`, `european`, `authority`, `transport`, `control`, etc.). As a result, `Changi Airport`, `Singapore Changi Airport`, and `Changi Airport Group (CAG)` all converge on the core entity token `changi`.

---

### 2. TF-IDF + Entity/Number Blocking

Sending every new row with all previously seen rows to an LLM would be slow, expensive in context length, and error-prone on 8B models. **Blocking** is a fast, deterministic local filter that narrows the search space down to only the **top K (default: 3)** most plausible earlier `"Yes"` incidents:

1. **Date-Window Filter:**
   Only compares the new row against earlier `"Yes"` rows within `--date-window` days (default: **±45 days**). If either row has no parseable date, it is kept eligible rather than dropped.

2. **TF-IDF Cosine Similarity (`compute_idf` & `cosine_tfidf`):**
   - Computes smoothed Inverse Document Frequency across all populated rows:
     `idf(t) = ln((N + 1) / (df(t) + 1)) + 1`
   - Rare, incident-specific tokens (`changi`, `amadeus`, `airblue`, `cairn`, `46000`) automatically receive high weight, while frequent words receive low weight.
   - Computes the cosine similarity between the new row's TF-IDF vector and each eligible candidate's vector.

3. **Entity & Distinctive-Number Boost (`similarity_score`):**
   Paraphrased headlines or multi-incident roundups can have modest overall text overlap even when they refer to the exact same breach. To ensure those rows still reach the LLM, the script adds small, capped bonuses on top of TF-IDF cosine similarity:
   - **Shared Organisation token boost:** `+0.10` per shared distinctive org token (capped at `+0.18`).
   - **Shared Distinctive Number boost:** Extracts non-year numbers (e.g., `1.7m`, `46000`, `618000`, `433000`, excluding calendar years `2020–2039`) and adds `+0.08` per shared number (capped at `+0.12`).
   - **Combined score:** `min(1.0, cosine_tfidf + org_boost + number_boost)`

   **Worked example** — comparing *"Changi Airport: cyber-attack exposes passport details of 1.7M passengers"* against *"One of the World's Busiest Airports Was Hit by a Data Breach Exposing 1.7 Million Travelers..."*:

   | Component | Match Found | Score |
   | :--- | :--- | :---: |
   | Raw TF-IDF cosine | Modest word overlap (*passport*, *exposed*, etc.) | `0.12` |
   | Org token boost | Both share `changi` in Column `H` | `+0.10` |
   | Number boost | Both share `1.7m` (*"1.7M"* / *"1.7 Million"*) | `+0.08` |
   | **Final blocking score** | `0.12 + 0.10 + 0.08` | **`0.30`** |

   Without the boost (`0.12 < 0.18`), the paraphrased row would skip the LLM and be missed; with the boost (`0.30 >= 0.18`), it passes the gate so Ollama can inspect it. **Important:** the boost *never* marks a row as `"duplicate"` on its own — it only decides which candidates are worth showing to the LLM (for example, two *different* FAA stories share `faa` and get sent to Ollama, which still marks them `"Yes"`).

4. **Fast-Path vs. LLM Verification (`find_candidates`):**
   - Candidates scoring below `--min-sim` (default: `0.18`) are discarded.
   - If **no candidates** clear the threshold, the row takes the **fast-path** and is immediately marked `"Yes"` with zero LLM calls.
   - Otherwise, only the top `--top-k` (default: `3`) candidates are passed to the local Ollama model (`temperature: 0`, strict boolean JSON schema `is_duplicate: true | false`) for final semantic verification.

---

## Features

- **100% Local & Free:** Runs on local models via [Ollama](https://ollama.com/) (`llama3.1:8b`, `llama3:8b`, `qwen2.5:7b`, etc.) — no cloud API keys required and sensitive threat-intel data never leaves your machine.
- **Zero Heavy ML Dependencies:** Only requires `openpyxl` and `requests` (blocking uses pure-Python TF-IDF + bigram cosine similarity + entity/number boosts).
- **Non-Destructive & Safe While Open:** Reads the workbook into memory (works even if Excel currently has the file open) and writes to a new `*_reviewed.xlsx` file preserving formatting and formulas.
- **Incremental Runs:** Previously tagged rows in Column `T` are preserved automatically; re-running on updated sheets only evaluates newly added blank rows against existing `"Yes"` incidents.
- **Auditable Output:** Writes the matched earlier row number (Column `X`) and a 1-sentence reason (Column `Y`) for every decision.

---

## Prerequisites

1. **Python 3.10+**
2. **[Ollama](https://ollama.com/)** installed and running locally (`http://localhost:11434`)
3. A local chat model pulled in Ollama (recommended: `llama3.1:8b` or `qwen2.5:7b`; `llama3:8b` is also supported):
   ```bash
   ollama pull llama3.1:8b
   ```

---

## Installation

Clone the repository and install the two Python dependencies:

```bash
pip install openpyxl requests
```

---

## Expected Excel Layout

By default, the script reads the `RawData` worksheet and expects the following columns (header on Row 1, data starting on Row 2):

| Column | Header | Used For |
| :---: | :--- | :--- |
| `A` | `title` | Headline / incident title |
| `C` | `datetime` | Incident or publication date (Excel serial date or text) |
| `D` | `desc` | Incident description / summary |
| `H` | `Organisation` | Victim or affected organisation(s) |
| `J` | `Attack Type` | Attack category (e.g., Data Breach, Ransomware) |
| `T` | `Analyst Review` | **Output:** `"Yes"` or `"duplicate"` |
| `X` | `Matched Row` | **Optional Audit Output:** Row number of the matching `"Yes"` entry |
| `Y` | `Duplicate Reason` | **Optional Audit Output:** Brief LLM explanation |

---

## Usage

### Basic Run
```bash
python tag_duplicates_ollama.py "aviation cyber threat landscape (1).xlsx"
```
This creates `aviation cyber threat landscape (1)_reviewed.xlsx` in the same folder.

### Common Options
```bash
# Use llama3:8b instead of the default llama3.1:8b
python tag_duplicates_ollama.py "data.xlsx" --model llama3:8b

# Higher recall for multi-incident news roundups (lower similarity threshold)
python tag_duplicates_ollama.py "data.xlsx" --min-sim 0.14

# Collapse different victim airlines in the same 3rd-party breach (e.g. Amadeus) into one "Yes"
python tag_duplicates_ollama.py "data.xlsx" --merge-supply-chain

# Write only Column T without adding audit columns X & Y
python tag_duplicates_ollama.py "data.xlsx" --no-audit

# Quick test on the first 25 populated rows
python tag_duplicates_ollama.py "data.xlsx" --limit 25
```

### All CLI Flags

| Flag | Default | Description |
| :--- | :--- | :--- |
| `excel_path` | *(required)* | Path to the input `.xlsx` workbook |
| `--output` | `<input>_reviewed.xlsx` | Output `.xlsx` file path |
| `--sheet` | `RawData` | Worksheet name to process |
| `--model` | `llama3.1:8b` | Ollama model name |
| `--ollama-url` | `http://localhost:11434` | Ollama API base URL |
| `--date-window` | `45` | Date window (in days) for candidate blocking |
| `--top-k` | `3` | Maximum candidate `"Yes"` rows sent to the LLM per entry |
| `--min-sim` | `0.18` | Minimum similarity score required to invoke the LLM |
| `--merge-supply-chain` | `false` | Treat different victim organisations in the same upstream 3rd-party breach as duplicates |
| `--overwrite` | `false` | Re-evaluate rows even if Column `T` already has a value |
| `--no-audit` | `false` | Skip writing `Matched Row` (Col `X`) and `Duplicate Reason` (Col `Y`) |
| `--limit` | `0` *(all)* | Process only the first `N` populated rows |

---

## Tuning Tips

- **Supply-chain breaches:** By default, each distinct victim airline disclosing impact from a shared vendor breach (e.g., Amadeus) is kept as `"Yes"`. Pass `--merge-supply-chain` if you want all disclosures from the same upstream breach grouped under a single `"Yes"`.
- **Multi-incident roundups:** If your sheet includes broad news digests that mention an aviation breach alongside unrelated stories, lowering `--min-sim` to `0.14` ensures those diluted rows still reach the LLM judge.
- **Model selection:** `llama3.1:8b` or `qwen2.5:7b` follow strict JSON schemas more reliably than older 8B checkpoints. All decisions use `temperature: 0` and a strict boolean JSON schema (`is_duplicate: true | false`) to prevent label confusion.

---

## License

MIT
