# NL2SHACL-LLM-Eval

[![License: CC BY-SA 4.0](https://img.shields.io/badge/License-CC%20BY--SA%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-sa/4.0/)
[![Benchmark](https://img.shields.io/badge/Benchmark-NL2SHACL--Bench-green)](https://de-tum.github.io/NL2SHACL-Bench)

This repository contains the prompts, raw LLM outputs, and evaluation results for the NL2SHACL-Bench experiments. Four state-of-the-art LLMs are evaluated on the NL2SHACL task across six datasets: CHEMROF, DCAT, ePO, Invoice, SNIK, and DBpedia.

**Models evaluated:**
- Gemini 3.1 Pro Preview (`google/gemini-3.1-pro-preview`)
- Claude Opus 4.7 (`anthropic/claude-opus-4.7`)
- GLM-5.1 (`z-ai/glm-5.1`)
- Qwen3.5-397B-A17B (`qwen/qwen3.5-397b-a17b`)

---

## Repository Structure

```
NL2SHACL-LLM-Eval/
├── nl2shacl-prompts/          # Input prompts for all subsets and models
│   ├── chemrof-prompts.jsonl
│   ├── dcat-prompts.jsonl
│   ├── epo-prompts.jsonl
│   ├── invoice-prompts.jsonl
│   ├── snik-prompts.jsonl
│   ├── dbpedia-prompts.jsonl
│   └── example-prompt.txt     # A complete example prompt illustrating the prompt format
├── llm-output/                # Raw model outputs, one file per (subset, model)
├── evaluation-output/         # Per-record evaluation results and semantic failure logs
└── eval-logs/                 # Dataset-level diagnostic logs and per-model summaries
```

---

## Prompts

The `nl2shacl-prompts/` folder contains one `.jsonl` file per subset. Each line is a JSON record with the following fields:

| Field | Description |
|-------|-------------|
| `id` | Record identifier (e.g. `snik-1`) |
| `system_prompt` | Fixed task instruction for the model |
| `user_prompt` | Natural language description, ontology terms, prefixes, and a one-shot example |

The file `example-prompt.txt` shows a complete prompt for one record, illustrating the full prompt structure including the one-shot example format.

---

## LLM Output

The `llm-output/` folder contains one `.jsonl` file per (subset, model) combination, named `<subset>_<model>.jsonl`. Each line contains:

| Field | Description |
|-------|-------------|
| `id` | Record identifier |
| `output` | Raw model output (`null` on error) |
| `runtime_sec` | Inference time in seconds |
| `token_stats` | Prompt, completion, and total token counts |

---

## Evaluation Output

The `evaluation-output/` folder contains one `_eval.jsonl` file per (subset, model) combination with per-record evaluation results across validity, structural, and semantic dimensions. Records for which semantic evaluation failed (e.g. due to complex logical constraints) are additionally logged in `_semantic_failures.csv` files. The `semantic-errors/` and `validity-errors/` subfolders contain further diagnostic files grouping error cases by model and error type.

---

## Eval Logs

The `eval-logs/` folder contains diagnostic logs with dataset-level metric counts per (subset, model) file, as well as per-model summary logs aggregated across all subsets.

