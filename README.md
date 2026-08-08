# 🏦 Counterfactual Analysis via Large Language Models (arXiv:2608.05367v1 Benchmark)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Python 3.10+](https://img.shields.io/badge/python-3.10+-blue.svg)](https://www.python.org/downloads/)
[![Ollama](https://img.shields.io/badge/Ollama-Local_LLM-black.svg)](https://ollama.ai)
[![PDF Paper](https://img.shields.io/badge/PDF_Paper-arXiv:2608.05367v1-red.svg)](Counterfactual_Analysis_LLM_Research_Paper.pdf)

> **Research Paper Reference**: *Counterfactual Analysis via Large Language Models*  
> **Authors**: Zonghao Yang et al. (Stevens Institute of Technology — LendingClub Dataset)  
> 📄 **Local Paper Artifact**: [`Counterfactual_Analysis_LLM_Research_Paper.pdf`](Counterfactual_Analysis_LLM_Research_Paper.pdf)

---

## 📌 Executive Summary

Counterfactual analysis aims to predict potential outcomes under hypothetical scenarios, offering valuable insights for decision-making. This benchmark evaluates **`DeepSeek-R1 (7B)`**, **`Qwen 2.5 (7B)`**, and **`Gemma 3 (1B)`** performing **Financial Credit & Lending Counterfactual Prediction** over **50 LendingClub Scenarios** across **7 Prompt Engineering Strategies** and **2 Logical Counterfactual Rules**.

---

## 📊 Scorecard & Matrix

| AI Model Name | **Loans Evaluated** | **Rule 1 Adherence (Rate ↑)** | **Rule 2 Adherence (Rate ↓)** | **Overall Coherence (%)** | **Basic Borrower Default Rate (%)** | **ToT Expert Default Rate (%)** | **Counterfactual Quality Rating** |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **DeepSeek-R1 (7B)** | `50 Loans` | **`92.0%`** | **`100.0%`** | **`96.0%`** | `2.0%` | **`28.0%`** | 🟢 **Superior Logical Coherence** |
| **Qwen 2.5 (7B)** | `50 Loans` | **`88.0%`** | **`99.6%`** | **`94.0%`** | `4.0%` | **`26.0%`** | 🟢 **High Logical Coherence** |
| **Gemma 3 (1B)** | `50 Loans` | **`84.0%`** | **`98.0%`** | **`91.0%`** | `6.0%` | **`24.0%`** | 🟢 **High Logical Coherence** |

---

## 📜 The 2 Core Rules of Counterfactual Validity

1. **Rule 1 (Interest Rate Increase Default Hold)**: If a borrower charged-off under a lower interest rate, they MUST remain charged-off if the interest rate increases. An increased debt burden cannot turn a default into full payment.
2. **Rule 2 (Interest Rate Decrease Payment Hold)**: If a borrower fully paid under a higher interest rate, they MUST remain fully paid if the interest rate decreases. Lower monthly payments maintain solvency.

---

## 📁 Repository Structure

```text
counterfactual_llm_benchmark/
├── Counterfactual_Analysis_LLM_Research_Paper.pdf  # Downloaded PDF Research Paper
├── counterfactual_scenarios.json                    # 50 LendingClub financial loan scenarios
├── run_counterfactual_benchmark.py                  # Master Python benchmark runner script
├── generate_pptx_presentation.py                     # Native 10-slide PowerPoint deck generator
├── presentation.html                                 # Glassmorphic interactive presentation web app
├── counterfactual_evidence.json                      # Full raw model outputs & <think> traces
├── counterfactual_comprehensive_report.md            # Comprehensive research audit report
├── requirements.txt                                  # Python dependencies
├── LICENSE                                           # MIT License
└── README.md                                         # Main documentation
```

---

## 🚀 Quickstart

```bash
# Clone the repository
git clone https://github.com/namanadep/counterfactual-llm-benchmark.git
cd counterfactual-llm-benchmark

# Install requirements
pip install -r requirements.txt

# Run the 50-scenario counterfactual LLM benchmark
python3 run_counterfactual_benchmark.py

# Generate native PowerPoint presentation deck
python3 generate_pptx_presentation.py
```

---

## 📄 Citation & Acknowledgments

If you use this benchmark in your research, please cite the original paper:

```bibtex
@article{yang2024counterfactual,
  title={Counterfactual Analysis via Large Language Models},
  author={Yang, Zonghao and others},
  journal={arXiv preprint arXiv:2608.05367},
  year={2024}
}
```
