# Solidity Vulnerability Detection Notebooks

This repository contains **two Colab notebooks** for detecting vulnerabilities in Solidity smart contracts:

- **`ONLY_LLM.ipynb`** — an **LLM-only** pipeline using **RAG (Retrieval-Augmented Generation)**.
- **`LLM+ML.ipynb`** — a **hybrid pipeline** combining **Machine Learning + LLM + RAG**.

Both notebooks are designed for **smart contract security analysis** and produce a **structured JSON output** for vulnerability detection and patch generation.

---

## Project Overview

The goal of these notebooks is to analyze Solidity smart contracts and identify **clearly exploitable critical vulnerabilities**.  
The main target categories are:

- Reentrancy
- Access Control
- Integer Overflow/Underflow
- Timestamp Dependency
- Others (for critical issues outside the predefined categories)

The system is built to return a **single JSON result** containing:

- `severity`
- `vulnerability_type`
- `cause_code`
- `fixed_code`

The `fixed_code` field is intended to contain a **minimal patch only**, not the entire rewritten contract.

---

## Notebook Summary

### 1. `ONLY_LLM.ipynb`
This notebook implements an **LLM-only auditing pipeline**.

#### Main idea
It uses:
- **OpenAI LLM**
- **OpenAI embeddings**
- **ChromaDB**
- **LlamaIndex**
- **RAG retrieval from curated Solidity/security datasets**

#### What it does
- Mounts Google Drive
- Installs required packages
- Creates a **ChromaDB-based vector store**
- Builds two retrieval indexes:
  - **Main / gold index**
  - **Support index**
- Retrieves relevant context for a given smart contract
- Sends the code + retrieved context into the LLM
- Tests multiple prompt strategies for security auditing, Alternatively choose 1 prompt strategies to evaluate the Contracts 

#### Best use case
Use this notebook when you want to evaluate:
- pure LLM behavior,
- prompt engineering performance,
- or the impact of retrieval context without using a classical ML detector.

---

### 2. `LLM+ML.ipynb`
This notebook implements a **hybrid auditing pipeline**.

#### Main idea
It combines:
- **Machine Learning detection**
- **Code embeddings**
- **LightGBM-based scoring**
- **Slither-based Solidity parsing**
- **RAG retrieval**
- **OpenAI LLM for final verification and patch generation**

#### What it does
- Loads the project and model directories
- Installs ML and Solidity analysis dependencies
- Uses **CodeBERT / Roberta embeddings**
- Applies **LightGBM-based detection** as an auxiliary signal
- Uses **Slither** to parse Solidity functions/modifiers
- Aggregates ML predictions across functions
- Retrieves supporting context from RAG indexes
- Passes:
  - smart contract code,
  - retrieved context,
  - and detector output  
  into the LLM for final reasoning
- Produces structured JSON output

#### Best use case
Use this notebook when you want to test:
- whether a hybrid ML + LLM pipeline improves vulnerability detection,
- whether ML scores help prioritize risky code,
- and whether the LLM can verify or reject detector suggestions.

---

## Key Difference Between the Two Notebooks

| Notebook | Approach | Retrieval | ML Detector | Final Decision |
|---|---|---|---|---|
| `ONLY_LLM.ipynb` | LLM-only | Yes | No | LLM |
| `LLM+ML.ipynb` | Hybrid ML + LLM | Yes | Yes | LLM with ML as auxiliary signal |

In short:

- **`ONLY_LLM.ipynb`** = simpler baseline using only **LLM + RAG**
- **`LLM+ML.ipynb`** = more advanced pipeline using **ML hints + LLM verification + RAG**

---

## Suggested Directory / Data Structure

These notebooks assume a Google Drive-based Colab workflow.  
You may need to adjust paths depending on your own setup.

Example structure:

```bash
Dataset_Skripsi/
├── Data/
│   ├── chroma_db/
│   ├── rag_text_docs/
│   ├── support_text_docs/
│   └── smartbug/              # optional testing data
├── Model/
│   ├── lightgbm_models/
│   └── other saved artifacts
```

> Update all path variables inside the notebooks if your Drive structure is different.

---

## Requirements

The notebooks install most dependencies directly inside Colab, but the main libraries used include:

- `openai`
- `llama-index`
- `llama-index-vector-stores-chroma`
- `chromadb`
- `duckdb==1.0.0`
- `pandas`
- `lightgbm`
- `scikit-learn`
- `torch`
- `transformers`
- `slither-analyzer`
- `solc-select`
- `torch-geometric` *(used in the hybrid notebook environment setup)*

You also need:

- a valid **OpenAI API key**
- **Google Colab**
- **Google Drive** mounted properly
- relevant **RAG source documents**
- saved **ML model files** for the hybrid notebook

---

## General Workflow

### A. RAG Pipeline
Both notebooks use a retrieval pipeline that:
1. loads curated text documents,
2. chunks them,
3. embeds them,
4. stores them in ChromaDB,
5. retrieves the most relevant context for a given contract.

Two collections are used:
- a **main/gold collection**
- a **support collection**

This helps separate stronger reference material from auxiliary material.

### B. LLM Audit Stage
The LLM receives:
- the Solidity code,
- retrieved context,
- and in the hybrid notebook, detector output as an additional signal.

The prompts are designed to:
- focus on **critical vulnerabilities only**,
- reduce false positives,
- produce a strict JSON output,
- and generate a **minimal fix patch**.

### C. Hybrid ML Stage (`LLM+ML.ipynb` only)
The hybrid notebook adds a detector stage that:
- parses Solidity using Slither,
- analyzes functions/modifiers,
- generates embedding-based or model-based scores,
- aggregates vulnerability probabilities,
- forwards those scores to the LLM as **weak hints**, not ground truth.

---

## Expected Output Format

Both notebooks are built around a strict JSON-style output like this:

```json
{
  "severity": "Critical",
  "vulnerability_type": "Reentrancy|Access Control",
  "cause_code": "Explanation of why the issue is exploitable, with code evidence.",
  "fixed_code": "Minimal patch only."
}
```

When no critical issue is found, the expected output is conceptually:

```json
{
  "severity": "Info",
  "vulnerability_type": "None",
  "cause_code": "No critical vulnerability found.",
  "fixed_code": ""
}
```

> Exact wording may vary slightly depending on the prompt version used in the notebook.

---

## Prompting Strategy

The notebooks test multiple prompt styles, including:
- role-based auditing prompts,
- plan-and-solve style prompts,
- chain-of-thought inspired structured prompts,
- self-refinement / verification style prompts,
- RAG-aware verification prompts.

The purpose is to compare which prompting strategy gives:
- better grounding,
- fewer false positives,
- stronger exploitability checks,
- and cleaner patches.

---

## How to Use

### Run `ONLY_LLM.ipynb`
Use this notebook if you want an LLM-only baseline.

Typical flow:
1. Mount Google Drive
2. Install dependencies
3. Enter OpenAI API key
4. Build or load the ChromaDB indexes
5. Retrieve context
6. Run one of the `analyze(...)` prompt variants on Solidity code
7. Evaluate the returned JSON output

### Run `LLM+ML.ipynb`
Use this notebook if you want the hybrid detector pipeline.

Typical flow:
1. Mount Google Drive
2. Set project/model paths
3. Install dependencies
4. Load tokenizer / embedding model / detector artifacts
5. Parse Solidity with Slither
6. Run ML detection
7. Retrieve RAG context
8. Run one of the `analyze_with_detector(...)` prompt variants
9. Compare ML output vs final LLM decision

---

## When to Use Which Notebook

Choose **`ONLY_LLM.ipynb`** if:
- you want a simpler baseline,
- you want to focus on prompt engineering,
- you want to measure the effect of retrieval alone.

Choose **`LLM+ML.ipynb`** if:
- you want a stronger experimental pipeline,
- you want ML support signals,
- you want to compare detector-assisted auditing against LLM-only auditing.

---

## Notes and Caveats

- These notebooks are tailored for a **Google Colab + Google Drive** environment.
- Several paths are hardcoded and may need manual adjustment.
- The hybrid notebook depends on external model artifacts and a working Solidity toolchain.
- Detector output in the hybrid notebook is treated as an **auxiliary hint**, not absolute truth.
- The final audit result is still expected to be validated by the LLM against the actual code.
- Prompt outputs may vary across model versions.
- For reproducibility, keep your dataset folders, ChromaDB collections, and saved ML models organized and versioned.

---

## Recommended README Wording for a Thesis / Research Repo

If this repository is part of a research project, you can describe it like this:

> This repository contains two experimental notebooks for Solidity smart contract vulnerability detection. The first notebook implements an LLM-only approach with Retrieval-Augmented Generation (RAG), while the second notebook implements a hybrid approach that combines machine learning, static/code-aware analysis, and LLM-based reasoning. Both notebooks are designed to detect critical vulnerabilities and generate minimal repair patches in a structured JSON format.

---

## TL;DR

```md
# Solidity Vulnerability Detection

This project contains two notebooks:

- `ONLY_LLM.ipynb`: LLM-only smart contract auditing with RAG
- `LLM+ML.ipynb`: hybrid ML + LLM smart contract auditing with RAG

## Purpose
Detect critical Solidity vulnerabilities and return a structured JSON result containing:
- severity
- vulnerability_type
- cause_code
- fixed_code

## Main Difference
- `ONLY_LLM.ipynb` uses only LLM + retrieval
- `LLM+ML.ipynb` adds ML-based detection and uses the LLM for verification/final decision

## Tools Used
- OpenAI
- LlamaIndex
- ChromaDB
- LightGBM
- CodeBERT
- Slither

## Output
Both notebooks return a JSON-style result for vulnerability detection and minimal patch generation.
```

---

## License / Attribution
Add your preferred license here if needed.

For academic use, you may also want to include:
- Hybrid Machine Learning and Large Language Model System for Smart Contract Vulnerability Detection,
- Agnes Rinawati Sianturi, Matthew Albert Setiawan, Joeliardo Gerald Leviothniel
- Bina Nusantara University
- Dataset: https://www.kaggle.com/datasets/mdahhad0/smart-contract-vulnerability-dataset?select=dataset-2_10448.jsonl
