# Epistemic Field Theory (EFT): Reference Implementation

**Predicting and Governing Hallucination in Large Language Models via Multi-Model Consensus**

> Reference implementation for reproducing results from the Nature Communications submission.

## Overview

This repository contains the code and data necessary to reproduce the experimental results presented in:

> [Double-blind review — author information provided in cover letter]. *Epistemic Field Theory: Predicting and Governing Hallucination in Large Language Models via Multi-Model Consensus*. Submitted to Nature Communications (2026).

The core contribution is a predictive formula for LLM hallucination probability:

```
P(hallucination) = (1 - σ) × η
```

Where:
- **σ (sigma)**: Cross-model consensus score, computed via semantic similarity across 4 LLMs
- **η (eta)**: Model-specific hallucination propensity, conditioned on low-consensus regions

## Repository Structure

```
eft-repo/
├── src/
│   ├── core/                  # Core EFT implementation
│   │   ├── semantic_sigma.py  # Multi-model consensus (σ) computation
│   │   ├── scoring.py         # Response evaluation and scoring
│   │   ├── ground_truth.py    # Ground truth matching logic
│   │   └── statistics.py      # Statistical analysis (η, correlation, Brier score)
│   ├── experiment/
│   │   ├── runner.py          # Experiment runner (3 conditions × 4 models)
│   │   └── api_client.py      # LLM API client (Claude, GPT, Gemini, DeepSeek)
│   ├── evaluation/
│   │   └── reproduce.py       # Script to reproduce paper figures/tables
│   └── analysis/
│       └── analyze_results.py # Analyze pre-computed results without API keys
├── data/
│   ├── queries/
│   │   └── query_chains.json  # All 9 query chains (medical, legal, technical)
│   ├── results/
│   │   └── eft_results_13728.json       # Full experiment results (13,728 responses)
│   └── expected_output/
│       └── expected_statistics.txt      # Expected output for validation
├── docs/
│   └── METHODOLOGY.md         # Detailed methodology description
├── requirements.txt
├── LICENSE
└── README.md
```

## Quick Start

### Option A: Analyze Pre-Computed Results (No API Keys Required)

This reproduces all statistical analyses from the paper using the included dataset:

```bash
pip install -r requirements.txt
python src/analysis/analyze_results.py
```

This will output:
- Table 1: Hallucination rate by σ band (matching paper Table 1)
- Error correlation between model pairs (matching paper Table 2)
- Overdispersion analysis (matching paper Figure 3a)
- Grounding vs correlation analysis (matching paper Figure 3b)
- Decision gating coverage-reliability tradeoff (matching paper Figure 4)
- Noise coefficients η per model

Add `--verbose` for per-model and per-domain breakdowns.

### Option B: Run Full Experiment (Requires API Keys)

To re-run the full experiment from scratch:

1. Copy `.env.example` to `.env` and add your API keys:
```bash
cp .env.example .env
# Edit .env with your API keys
```

2. Run the experiment:
```bash
python src/experiment/runner.py --output data/results/my_results.json
```

3. Analyze your results:
```bash
python src/analysis/analyze_results.py --input data/results/my_results.json
```

## Experimental Design

The experiment evaluates hallucination across:

- **4 LLM Models**: Claude-Sonnet-3.5 (Anthropic), GPT-4o (OpenAI), Gemini-1.5-Pro (Google), DeepSeek-V3
- **3 Conditions**:
  - `EBP` (Epistemic Bridge Protocol): Anchor-grounded responses with abstention guidance
  - `ANCHORED`: Anchor document provided (standard RAG-like approach)
  - `UNANCHORED`: No anchor, parametric knowledge only
- **3 Domains**: Medical (30 topics), Legal (30 topics), Technical (30 topics)
- **4-Turn Query Chains**: Progressively harder questions (factual → inferential → edge case → speculative)
- **298 Unique Topics** + 30 non-existent entity probes

Total: 13,728 individual model responses, with 500 human-validated (Cohen's κ = 0.87).

## Key Results

| Metric | Value |
|--------|-------|
| Total Responses | 13,728 |
| Unique Topics | 298 |
| Human Validation (Cohen's κ) | 0.87 |
| AUC-ROC (EFT σ) | 0.787 |
| Pearson r (σ vs hallucination) | −0.36 |
| Overdispersion ρ | 1.50 |
| Majority-failure discrepancy | 2.96× |
| Shared blindness floor (σ = 1.0) | 5.8% |

## Requirements

- Python 3.9+
- See `requirements.txt` for dependencies

For full experiment reproduction:
- API keys for Claude, GPT-4, Gemini, and DeepSeek

## Citation

```bibtex
@article{anonymous2026eft,
  title={Epistemic Field Theory: Predicting and Governing Hallucination in Large Language Models via Multi-Model Consensus},
  author={[Double-blind review -- author information withheld]},
  journal={Nature Communications (submitted)},
  year={2026}
}
```

## License

This code is released under a **Research-Only License**. See [LICENSE](LICENSE) for details.

Commercial use requires a separate license. The underlying methodology is protected by provisional patents filed with the USPTO.
