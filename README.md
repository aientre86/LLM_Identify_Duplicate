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
