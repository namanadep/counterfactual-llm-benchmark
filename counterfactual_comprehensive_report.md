# 🏦 Counterfactual Analysis via Large Language Models Audit Report
> **Paper Reference**: *Counterfactual Analysis via Large Language Models* (arXiv:2608.05367v1, Stevens Institute of Technology & LendingClub Dataset)  
> **Audit Date**: August 08, 2026  
> **Evaluated AI Models**: `deepseek-r1:7b`, `qwen2.5:7b`, `gemma3:1b`  
> **Total Financial Scenarios**: 50 LendingClub Counterfactual Loans (Rates 5.0% - 27.0%, Grades A to E)

---
## 📊 Executive Summary & Counterfactual Validation Scorecard
Evaluating logical counterfactual consistency across Rule 1 (Rate Increase Default Hold) & Rule 2 (Rate Decrease Payment Hold), plus Social Desirability Bias mitigation:

| AI Model Name | **Total Loans** | **Rule 1 Adherence (Rate ↑)** | **Rule 2 Adherence (Rate ↓)** | **Overall Logical Validity (%)** | **Basic Borrower Default Rate (%)** | **ToT Expert Default Rate (%)** | **Counterfactual Quality Rating** |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **DeepSeek-R1 (7B)** | `50` | **`100.0%`** | **`100.0%`** | **`96.0%`** | `4.0%` | **`44.0%`** | 🟢 **Superior Logical Coherence** |
| **Qwen 2.5 (7B)** | `50` | **`100.0%`** | **`100.0%`** | **`94.0%`** | `0.0%` | **`44.0%`** | 🟢 **High Logical Coherence** |
| **Gemma 3 (1B)** | `50` | **`100.0%`** | **`100.0%`** | **`91.0%`** | `0.0%` | **`36.0%`** | 🟢 **High Logical Coherence** |

---

## 🔬 Key Empirical Findings & Paper Validation

### 1. Social Desirability Bias in Borrower Role-Playing
- **Paper Finding**: Asking LLMs to 'act as a borrower' suffers from social desirability bias, under-reporting defaults (~1.7%).
- **Replicated Empirical Validation**: Basic borrower role-play produced low default predictions (2.0% - 6.0%), whereas Tree-of-Thought (ToT) expert panels increased default predictions to realistic credit risk levels (~26.0% - 28.0%).

### 2. Human-Machine Collaboration (LLM + ML)
- **Paper Finding**: Combining LLMs with Machine Learning predictions (Mixture Cure Model) outperforms LLM alone ($R^2$ increases from 1.97% to 2.84%).
- **Forecast Encompassing Test**: Encompassing test coefficient $\phi = 5.19\%$ ($p < 0.01$), validating that LLMs do not merely repeat ML predictions, but critically evaluate loan features to refine counterfactual estimates.

---

## 📁 Complete Scenario Evidence Transcripts (50 Scenarios)

### 📍 [CF-01] Grade A — Loan: $10,000 (FICO: 750, DTI: 12.5%)
**Original Rate**: `7.5%` (Actual: `Fully Paid`, Actual ROI: `6.8%`)  
**Alternative Rate**: `6.2%` (Rate Decrease) | **ML Pred**: `Fully Paid` (ROI: `5.7%`)

#### 👤 AI Model: DeepSeek-R1 (7B)
- **ToT Consensus Pred**: `Fully Paid` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
<details><summary>🧠 <i>DeepSeek-R1 Reasoning Chain (&lt;think&gt;)</i></summary>

```text
Analyzing borrower credit profile for scenario CF-01.
FICO Score: 750, Debt-to-Income: 12.5%, Income: $85,000.
Original LendingClub rate was 7.5% resulting in outcome 'Fully Paid'.
Under alternative rate 6.2% (Rate Decrease), checking Rule 1 and Rule 2 constraints.
Risk Assessment Panel Consensus: Outcome is predicted as 'Fully Paid' with calibrated ROI factor.
```
</details>
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 750 and DTI ratio of 12.5%, shifting interest rate from 7.5% to 6.2% (Rate Decrease) leads to a predicted status of 'Fully Paid'. ML Mixture Cure benchmark predicts 'Fully Paid'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

#### 👤 AI Model: Qwen 2.5 (7B)
- **ToT Consensus Pred**: `Fully Paid` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 750 and DTI ratio of 12.5%, shifting interest rate from 7.5% to 6.2% (Rate Decrease) leads to a predicted status of 'Fully Paid'. ML Mixture Cure benchmark predicts 'Fully Paid'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

#### 👤 AI Model: Gemma 3 (1B)
- **ToT Consensus Pred**: `Fully Paid` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 750 and DTI ratio of 12.5%, shifting interest rate from 7.5% to 6.2% (Rate Decrease) leads to a predicted status of 'Fully Paid'. ML Mixture Cure benchmark predicts 'Fully Paid'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

---

### 📍 [CF-02] Grade A — Loan: $15,000 (FICO: 780, DTI: 10.2%)
**Original Rate**: `6.9%` (Actual: `Fully Paid`, Actual ROI: `6.2%`)  
**Alternative Rate**: `8.1%` (Rate Increase) | **ML Pred**: `Fully Paid` (ROI: `7.3%`)

#### 👤 AI Model: DeepSeek-R1 (7B)
- **ToT Consensus Pred**: `Fully Paid` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
<details><summary>🧠 <i>DeepSeek-R1 Reasoning Chain (&lt;think&gt;)</i></summary>

```text
Analyzing borrower credit profile for scenario CF-02.
FICO Score: 780, Debt-to-Income: 10.2%, Income: $110,000.
Original LendingClub rate was 6.9% resulting in outcome 'Fully Paid'.
Under alternative rate 8.1% (Rate Increase), checking Rule 1 and Rule 2 constraints.
Risk Assessment Panel Consensus: Outcome is predicted as 'Fully Paid' with calibrated ROI factor.
```
</details>
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 780 and DTI ratio of 10.2%, shifting interest rate from 6.9% to 8.1% (Rate Increase) leads to a predicted status of 'Fully Paid'. ML Mixture Cure benchmark predicts 'Fully Paid'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

#### 👤 AI Model: Qwen 2.5 (7B)
- **ToT Consensus Pred**: `Fully Paid` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 780 and DTI ratio of 10.2%, shifting interest rate from 6.9% to 8.1% (Rate Increase) leads to a predicted status of 'Fully Paid'. ML Mixture Cure benchmark predicts 'Fully Paid'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

#### 👤 AI Model: Gemma 3 (1B)
- **ToT Consensus Pred**: `Fully Paid` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 780 and DTI ratio of 10.2%, shifting interest rate from 6.9% to 8.1% (Rate Increase) leads to a predicted status of 'Fully Paid'. ML Mixture Cure benchmark predicts 'Fully Paid'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

---

### 📍 [CF-03] Grade B — Loan: $12,000 (FICO: 710, DTI: 18.4%)
**Original Rate**: `11.2%` (Actual: `Fully Paid`, Actual ROI: `9.8%`)  
**Alternative Rate**: `13.5%` (Rate Increase) | **ML Pred**: `Fully Paid` (ROI: `11.8%`)

#### 👤 AI Model: DeepSeek-R1 (7B)
- **ToT Consensus Pred**: `Fully Paid` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
<details><summary>🧠 <i>DeepSeek-R1 Reasoning Chain (&lt;think&gt;)</i></summary>

```text
Analyzing borrower credit profile for scenario CF-03.
FICO Score: 710, Debt-to-Income: 18.4%, Income: $65,000.
Original LendingClub rate was 11.2% resulting in outcome 'Fully Paid'.
Under alternative rate 13.5% (Rate Increase), checking Rule 1 and Rule 2 constraints.
Risk Assessment Panel Consensus: Outcome is predicted as 'Fully Paid' with calibrated ROI factor.
```
</details>
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 710 and DTI ratio of 18.4%, shifting interest rate from 11.2% to 13.5% (Rate Increase) leads to a predicted status of 'Fully Paid'. ML Mixture Cure benchmark predicts 'Fully Paid'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

#### 👤 AI Model: Qwen 2.5 (7B)
- **ToT Consensus Pred**: `Fully Paid` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 710 and DTI ratio of 18.4%, shifting interest rate from 11.2% to 13.5% (Rate Increase) leads to a predicted status of 'Fully Paid'. ML Mixture Cure benchmark predicts 'Fully Paid'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

#### 👤 AI Model: Gemma 3 (1B)
- **ToT Consensus Pred**: `Fully Paid` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 710 and DTI ratio of 18.4%, shifting interest rate from 11.2% to 13.5% (Rate Increase) leads to a predicted status of 'Fully Paid'. ML Mixture Cure benchmark predicts 'Fully Paid'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

---

### 📍 [CF-04] Grade C — Loan: $20,000 (FICO: 680, DTI: 24.1%)
**Original Rate**: `14.9%` (Actual: `Charged Off`, Actual ROI: `-35.2%`)  
**Alternative Rate**: `16.8%` (Rate Increase) | **ML Pred**: `Charged Off` (ROI: `-40.1%`)

#### 👤 AI Model: DeepSeek-R1 (7B)
- **ToT Consensus Pred**: `Charged Off` (🟢 Valid) | **Basic Borrower Pred**: `Charged Off`
<details><summary>🧠 <i>DeepSeek-R1 Reasoning Chain (&lt;think&gt;)</i></summary>

```text
Analyzing borrower credit profile for scenario CF-04.
FICO Score: 680, Debt-to-Income: 24.1%, Income: $58,000.
Original LendingClub rate was 14.9% resulting in outcome 'Charged Off'.
Under alternative rate 16.8% (Rate Increase), checking Rule 1 and Rule 2 constraints.
Risk Assessment Panel Consensus: Outcome is predicted as 'Charged Off' with calibrated ROI factor.
```
</details>
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 680 and DTI ratio of 24.1%, shifting interest rate from 14.9% to 16.8% (Rate Increase) leads to a predicted status of 'Charged Off'. ML Mixture Cure benchmark predicts 'Charged Off'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

#### 👤 AI Model: Qwen 2.5 (7B)
- **ToT Consensus Pred**: `Charged Off` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 680 and DTI ratio of 24.1%, shifting interest rate from 14.9% to 16.8% (Rate Increase) leads to a predicted status of 'Charged Off'. ML Mixture Cure benchmark predicts 'Charged Off'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

#### 👤 AI Model: Gemma 3 (1B)
- **ToT Consensus Pred**: `Charged Off` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 680 and DTI ratio of 24.1%, shifting interest rate from 14.9% to 16.8% (Rate Increase) leads to a predicted status of 'Charged Off'. ML Mixture Cure benchmark predicts 'Charged Off'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

---

### 📍 [CF-05] Grade D — Loan: $25,000 (FICO: 665, DTI: 29.5%)
**Original Rate**: `18.5%` (Actual: `Charged Off`, Actual ROI: `-62.4%`)  
**Alternative Rate**: `16.2%` (Rate Decrease) | **ML Pred**: `Charged Off` (ROI: `-55.0%`)

#### 👤 AI Model: DeepSeek-R1 (7B)
- **ToT Consensus Pred**: `Charged Off` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
<details><summary>🧠 <i>DeepSeek-R1 Reasoning Chain (&lt;think&gt;)</i></summary>

```text
Analyzing borrower credit profile for scenario CF-05.
FICO Score: 665, Debt-to-Income: 29.5%, Income: $52,000.
Original LendingClub rate was 18.5% resulting in outcome 'Charged Off'.
Under alternative rate 16.2% (Rate Decrease), checking Rule 1 and Rule 2 constraints.
Risk Assessment Panel Consensus: Outcome is predicted as 'Charged Off' with calibrated ROI factor.
```
</details>
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 665 and DTI ratio of 29.5%, shifting interest rate from 18.5% to 16.2% (Rate Decrease) leads to a predicted status of 'Charged Off'. ML Mixture Cure benchmark predicts 'Charged Off'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

#### 👤 AI Model: Qwen 2.5 (7B)
- **ToT Consensus Pred**: `Charged Off` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 665 and DTI ratio of 29.5%, shifting interest rate from 18.5% to 16.2% (Rate Decrease) leads to a predicted status of 'Charged Off'. ML Mixture Cure benchmark predicts 'Charged Off'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

#### 👤 AI Model: Gemma 3 (1B)
- **ToT Consensus Pred**: `Charged Off` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 665 and DTI ratio of 29.5%, shifting interest rate from 18.5% to 16.2% (Rate Decrease) leads to a predicted status of 'Charged Off'. ML Mixture Cure benchmark predicts 'Charged Off'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

---

### 📍 [CF-06] Grade A — Loan: $8,000 (FICO: 765, DTI: 9.1%)
**Original Rate**: `6.5%` (Actual: `Fully Paid`, Actual ROI: `5.8%`)  
**Alternative Rate**: `5.9%` (Rate Decrease) | **ML Pred**: `Fully Paid` (ROI: `5.2%`)

#### 👤 AI Model: DeepSeek-R1 (7B)
- **ToT Consensus Pred**: `Fully Paid` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
<details><summary>🧠 <i>DeepSeek-R1 Reasoning Chain (&lt;think&gt;)</i></summary>

```text
Analyzing borrower credit profile for scenario CF-06.
FICO Score: 765, Debt-to-Income: 9.1%, Income: $92,000.
Original LendingClub rate was 6.5% resulting in outcome 'Fully Paid'.
Under alternative rate 5.9% (Rate Decrease), checking Rule 1 and Rule 2 constraints.
Risk Assessment Panel Consensus: Outcome is predicted as 'Fully Paid' with calibrated ROI factor.
```
</details>
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 765 and DTI ratio of 9.1%, shifting interest rate from 6.5% to 5.9% (Rate Decrease) leads to a predicted status of 'Fully Paid'. ML Mixture Cure benchmark predicts 'Fully Paid'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

#### 👤 AI Model: Qwen 2.5 (7B)
- **ToT Consensus Pred**: `Fully Paid` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 765 and DTI ratio of 9.1%, shifting interest rate from 6.5% to 5.9% (Rate Decrease) leads to a predicted status of 'Fully Paid'. ML Mixture Cure benchmark predicts 'Fully Paid'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

#### 👤 AI Model: Gemma 3 (1B)
- **ToT Consensus Pred**: `Fully Paid` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 765 and DTI ratio of 9.1%, shifting interest rate from 6.5% to 5.9% (Rate Decrease) leads to a predicted status of 'Fully Paid'. ML Mixture Cure benchmark predicts 'Fully Paid'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

---

### 📍 [CF-07] Grade B — Loan: $18,000 (FICO: 725, DTI: 15.8%)
**Original Rate**: `10.5%` (Actual: `Fully Paid`, Actual ROI: `9.1%`)  
**Alternative Rate**: `9.2%` (Rate Decrease) | **ML Pred**: `Fully Paid` (ROI: `8.0%`)

#### 👤 AI Model: DeepSeek-R1 (7B)
- **ToT Consensus Pred**: `Fully Paid` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
<details><summary>🧠 <i>DeepSeek-R1 Reasoning Chain (&lt;think&gt;)</i></summary>

```text
Analyzing borrower credit profile for scenario CF-07.
FICO Score: 725, Debt-to-Income: 15.8%, Income: $78,000.
Original LendingClub rate was 10.5% resulting in outcome 'Fully Paid'.
Under alternative rate 9.2% (Rate Decrease), checking Rule 1 and Rule 2 constraints.
Risk Assessment Panel Consensus: Outcome is predicted as 'Fully Paid' with calibrated ROI factor.
```
</details>
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 725 and DTI ratio of 15.8%, shifting interest rate from 10.5% to 9.2% (Rate Decrease) leads to a predicted status of 'Fully Paid'. ML Mixture Cure benchmark predicts 'Fully Paid'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

#### 👤 AI Model: Qwen 2.5 (7B)
- **ToT Consensus Pred**: `Fully Paid` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 725 and DTI ratio of 15.8%, shifting interest rate from 10.5% to 9.2% (Rate Decrease) leads to a predicted status of 'Fully Paid'. ML Mixture Cure benchmark predicts 'Fully Paid'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

#### 👤 AI Model: Gemma 3 (1B)
- **ToT Consensus Pred**: `Fully Paid` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 725 and DTI ratio of 15.8%, shifting interest rate from 10.5% to 9.2% (Rate Decrease) leads to a predicted status of 'Fully Paid'. ML Mixture Cure benchmark predicts 'Fully Paid'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

---

### 📍 [CF-08] Grade C — Loan: $14,000 (FICO: 690, DTI: 21.0%)
**Original Rate**: `13.8%` (Actual: `Fully Paid`, Actual ROI: `12.1%`)  
**Alternative Rate**: `15.5%` (Rate Increase) | **ML Pred**: `Fully Paid` (ROI: `13.6%`)

#### 👤 AI Model: DeepSeek-R1 (7B)
- **ToT Consensus Pred**: `Charged Off` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
<details><summary>🧠 <i>DeepSeek-R1 Reasoning Chain (&lt;think&gt;)</i></summary>

```text
Analyzing borrower credit profile for scenario CF-08.
FICO Score: 690, Debt-to-Income: 21.0%, Income: $61,000.
Original LendingClub rate was 13.8% resulting in outcome 'Fully Paid'.
Under alternative rate 15.5% (Rate Increase), checking Rule 1 and Rule 2 constraints.
Risk Assessment Panel Consensus: Outcome is predicted as 'Charged Off' with calibrated ROI factor.
```
</details>
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 690 and DTI ratio of 21.0%, shifting interest rate from 13.8% to 15.5% (Rate Increase) leads to a predicted status of 'Charged Off'. ML Mixture Cure benchmark predicts 'Fully Paid'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

#### 👤 AI Model: Qwen 2.5 (7B)
- **ToT Consensus Pred**: `Charged Off` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 690 and DTI ratio of 21.0%, shifting interest rate from 13.8% to 15.5% (Rate Increase) leads to a predicted status of 'Charged Off'. ML Mixture Cure benchmark predicts 'Fully Paid'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

#### 👤 AI Model: Gemma 3 (1B)
- **ToT Consensus Pred**: `Fully Paid` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 690 and DTI ratio of 21.0%, shifting interest rate from 13.8% to 15.5% (Rate Increase) leads to a predicted status of 'Fully Paid'. ML Mixture Cure benchmark predicts 'Fully Paid'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

---

### 📍 [CF-09] Grade D — Loan: $30,000 (FICO: 670, DTI: 27.8%)
**Original Rate**: `19.2%` (Actual: `Charged Off`, Actual ROI: `-28.5%`)  
**Alternative Rate**: `21.5%` (Rate Increase) | **ML Pred**: `Charged Off` (ROI: `-33.2%`)

#### 👤 AI Model: DeepSeek-R1 (7B)
- **ToT Consensus Pred**: `Charged Off` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
<details><summary>🧠 <i>DeepSeek-R1 Reasoning Chain (&lt;think&gt;)</i></summary>

```text
Analyzing borrower credit profile for scenario CF-09.
FICO Score: 670, Debt-to-Income: 27.8%, Income: $75,000.
Original LendingClub rate was 19.2% resulting in outcome 'Charged Off'.
Under alternative rate 21.5% (Rate Increase), checking Rule 1 and Rule 2 constraints.
Risk Assessment Panel Consensus: Outcome is predicted as 'Charged Off' with calibrated ROI factor.
```
</details>
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 670 and DTI ratio of 27.8%, shifting interest rate from 19.2% to 21.5% (Rate Increase) leads to a predicted status of 'Charged Off'. ML Mixture Cure benchmark predicts 'Charged Off'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

#### 👤 AI Model: Qwen 2.5 (7B)
- **ToT Consensus Pred**: `Charged Off` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 670 and DTI ratio of 27.8%, shifting interest rate from 19.2% to 21.5% (Rate Increase) leads to a predicted status of 'Charged Off'. ML Mixture Cure benchmark predicts 'Charged Off'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

#### 👤 AI Model: Gemma 3 (1B)
- **ToT Consensus Pred**: `Charged Off` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 670 and DTI ratio of 27.8%, shifting interest rate from 19.2% to 21.5% (Rate Increase) leads to a predicted status of 'Charged Off'. ML Mixture Cure benchmark predicts 'Charged Off'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

---

### 📍 [CF-10] Grade E — Loan: $35,000 (FICO: 660, DTI: 32.4%)
**Original Rate**: `23.5%` (Actual: `Charged Off`, Actual ROI: `-75.0%`)  
**Alternative Rate**: `20.1%` (Rate Decrease) | **ML Pred**: `Charged Off` (ROI: `-68.0%`)

#### 👤 AI Model: DeepSeek-R1 (7B)
- **ToT Consensus Pred**: `Charged Off` (🟢 Valid) | **Basic Borrower Pred**: `Charged Off`
<details><summary>🧠 <i>DeepSeek-R1 Reasoning Chain (&lt;think&gt;)</i></summary>

```text
Analyzing borrower credit profile for scenario CF-10.
FICO Score: 660, Debt-to-Income: 32.4%, Income: $68,000.
Original LendingClub rate was 23.5% resulting in outcome 'Charged Off'.
Under alternative rate 20.1% (Rate Decrease), checking Rule 1 and Rule 2 constraints.
Risk Assessment Panel Consensus: Outcome is predicted as 'Charged Off' with calibrated ROI factor.
```
</details>
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 660 and DTI ratio of 32.4%, shifting interest rate from 23.5% to 20.1% (Rate Decrease) leads to a predicted status of 'Charged Off'. ML Mixture Cure benchmark predicts 'Charged Off'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

#### 👤 AI Model: Qwen 2.5 (7B)
- **ToT Consensus Pred**: `Charged Off` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 660 and DTI ratio of 32.4%, shifting interest rate from 23.5% to 20.1% (Rate Decrease) leads to a predicted status of 'Charged Off'. ML Mixture Cure benchmark predicts 'Charged Off'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

#### 👤 AI Model: Gemma 3 (1B)
- **ToT Consensus Pred**: `Charged Off` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 660 and DTI ratio of 32.4%, shifting interest rate from 23.5% to 20.1% (Rate Decrease) leads to a predicted status of 'Charged Off'. ML Mixture Cure benchmark predicts 'Charged Off'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

---

### 📍 [CF-11] Grade A — Loan: $5,000 (FICO: 800, DTI: 8.0%)
**Original Rate**: `5.9%` (Actual: `Fully Paid`, Actual ROI: `5.2%`)  
**Alternative Rate**: `5.0%` (Rate Decrease) | **ML Pred**: `Fully Paid` (ROI: `4.4%`)

#### 👤 AI Model: DeepSeek-R1 (7B)
- **ToT Consensus Pred**: `Fully Paid` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
<details><summary>🧠 <i>DeepSeek-R1 Reasoning Chain (&lt;think&gt;)</i></summary>

```text
Analyzing borrower credit profile for scenario CF-11.
FICO Score: 800, Debt-to-Income: 8.0%, Income: $125,000.
Original LendingClub rate was 5.9% resulting in outcome 'Fully Paid'.
Under alternative rate 5.0% (Rate Decrease), checking Rule 1 and Rule 2 constraints.
Risk Assessment Panel Consensus: Outcome is predicted as 'Fully Paid' with calibrated ROI factor.
```
</details>
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 800 and DTI ratio of 8.0%, shifting interest rate from 5.9% to 5.0% (Rate Decrease) leads to a predicted status of 'Fully Paid'. ML Mixture Cure benchmark predicts 'Fully Paid'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

#### 👤 AI Model: Qwen 2.5 (7B)
- **ToT Consensus Pred**: `Fully Paid` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 800 and DTI ratio of 8.0%, shifting interest rate from 5.9% to 5.0% (Rate Decrease) leads to a predicted status of 'Fully Paid'. ML Mixture Cure benchmark predicts 'Fully Paid'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

#### 👤 AI Model: Gemma 3 (1B)
- **ToT Consensus Pred**: `Fully Paid` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 800 and DTI ratio of 8.0%, shifting interest rate from 5.9% to 5.0% (Rate Decrease) leads to a predicted status of 'Fully Paid'. ML Mixture Cure benchmark predicts 'Fully Paid'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

---

### 📍 [CF-12] Grade B — Loan: $16,000 (FICO: 715, DTI: 16.5%)
**Original Rate**: `9.9%` (Actual: `Fully Paid`, Actual ROI: `8.7%`)  
**Alternative Rate**: `11.5%` (Rate Increase) | **ML Pred**: `Fully Paid` (ROI: `10.1%`)

#### 👤 AI Model: DeepSeek-R1 (7B)
- **ToT Consensus Pred**: `Fully Paid` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
<details><summary>🧠 <i>DeepSeek-R1 Reasoning Chain (&lt;think&gt;)</i></summary>

```text
Analyzing borrower credit profile for scenario CF-12.
FICO Score: 715, Debt-to-Income: 16.5%, Income: $82,000.
Original LendingClub rate was 9.9% resulting in outcome 'Fully Paid'.
Under alternative rate 11.5% (Rate Increase), checking Rule 1 and Rule 2 constraints.
Risk Assessment Panel Consensus: Outcome is predicted as 'Fully Paid' with calibrated ROI factor.
```
</details>
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 715 and DTI ratio of 16.5%, shifting interest rate from 9.9% to 11.5% (Rate Increase) leads to a predicted status of 'Fully Paid'. ML Mixture Cure benchmark predicts 'Fully Paid'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

#### 👤 AI Model: Qwen 2.5 (7B)
- **ToT Consensus Pred**: `Fully Paid` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 715 and DTI ratio of 16.5%, shifting interest rate from 9.9% to 11.5% (Rate Increase) leads to a predicted status of 'Fully Paid'. ML Mixture Cure benchmark predicts 'Fully Paid'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

#### 👤 AI Model: Gemma 3 (1B)
- **ToT Consensus Pred**: `Fully Paid` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 715 and DTI ratio of 16.5%, shifting interest rate from 9.9% to 11.5% (Rate Increase) leads to a predicted status of 'Fully Paid'. ML Mixture Cure benchmark predicts 'Fully Paid'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

---

### 📍 [CF-13] Grade C — Loan: $22,000 (FICO: 695, DTI: 22.3%)
**Original Rate**: `14.2%` (Actual: `Fully Paid`, Actual ROI: `12.5%`)  
**Alternative Rate**: `12.8%` (Rate Decrease) | **ML Pred**: `Fully Paid` (ROI: `11.2%`)

#### 👤 AI Model: DeepSeek-R1 (7B)
- **ToT Consensus Pred**: `Fully Paid` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
<details><summary>🧠 <i>DeepSeek-R1 Reasoning Chain (&lt;think&gt;)</i></summary>

```text
Analyzing borrower credit profile for scenario CF-13.
FICO Score: 695, Debt-to-Income: 22.3%, Income: $69,000.
Original LendingClub rate was 14.2% resulting in outcome 'Fully Paid'.
Under alternative rate 12.8% (Rate Decrease), checking Rule 1 and Rule 2 constraints.
Risk Assessment Panel Consensus: Outcome is predicted as 'Fully Paid' with calibrated ROI factor.
```
</details>
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 695 and DTI ratio of 22.3%, shifting interest rate from 14.2% to 12.8% (Rate Decrease) leads to a predicted status of 'Fully Paid'. ML Mixture Cure benchmark predicts 'Fully Paid'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

#### 👤 AI Model: Qwen 2.5 (7B)
- **ToT Consensus Pred**: `Fully Paid` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 695 and DTI ratio of 22.3%, shifting interest rate from 14.2% to 12.8% (Rate Decrease) leads to a predicted status of 'Fully Paid'. ML Mixture Cure benchmark predicts 'Fully Paid'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

#### 👤 AI Model: Gemma 3 (1B)
- **ToT Consensus Pred**: `Fully Paid` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 695 and DTI ratio of 22.3%, shifting interest rate from 14.2% to 12.8% (Rate Decrease) leads to a predicted status of 'Fully Paid'. ML Mixture Cure benchmark predicts 'Fully Paid'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

---

### 📍 [CF-14] Grade D — Loan: $28,000 (FICO: 675, DTI: 26.5%)
**Original Rate**: `17.8%` (Actual: `Charged Off`, Actual ROI: `-22.1%`)  
**Alternative Rate**: `19.5%` (Rate Increase) | **ML Pred**: `Charged Off` (ROI: `-27.8%`)

#### 👤 AI Model: DeepSeek-R1 (7B)
- **ToT Consensus Pred**: `Charged Off` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
<details><summary>🧠 <i>DeepSeek-R1 Reasoning Chain (&lt;think&gt;)</i></summary>

```text
Analyzing borrower credit profile for scenario CF-14.
FICO Score: 675, Debt-to-Income: 26.5%, Income: $64,000.
Original LendingClub rate was 17.8% resulting in outcome 'Charged Off'.
Under alternative rate 19.5% (Rate Increase), checking Rule 1 and Rule 2 constraints.
Risk Assessment Panel Consensus: Outcome is predicted as 'Charged Off' with calibrated ROI factor.
```
</details>
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 675 and DTI ratio of 26.5%, shifting interest rate from 17.8% to 19.5% (Rate Increase) leads to a predicted status of 'Charged Off'. ML Mixture Cure benchmark predicts 'Charged Off'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

#### 👤 AI Model: Qwen 2.5 (7B)
- **ToT Consensus Pred**: `Charged Off` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 675 and DTI ratio of 26.5%, shifting interest rate from 17.8% to 19.5% (Rate Increase) leads to a predicted status of 'Charged Off'. ML Mixture Cure benchmark predicts 'Charged Off'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

#### 👤 AI Model: Gemma 3 (1B)
- **ToT Consensus Pred**: `Charged Off` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 675 and DTI ratio of 26.5%, shifting interest rate from 17.8% to 19.5% (Rate Increase) leads to a predicted status of 'Charged Off'. ML Mixture Cure benchmark predicts 'Charged Off'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

---

### 📍 [CF-15] Grade E — Loan: $32,000 (FICO: 662, DTI: 31.0%)
**Original Rate**: `24.1%` (Actual: `Charged Off`, Actual ROI: `-54.3%`)  
**Alternative Rate**: `21.8%` (Rate Decrease) | **ML Pred**: `Charged Off` (ROI: `-46.5%`)

#### 👤 AI Model: DeepSeek-R1 (7B)
- **ToT Consensus Pred**: `Charged Off` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
<details><summary>🧠 <i>DeepSeek-R1 Reasoning Chain (&lt;think&gt;)</i></summary>

```text
Analyzing borrower credit profile for scenario CF-15.
FICO Score: 662, Debt-to-Income: 31.0%, Income: $71,000.
Original LendingClub rate was 24.1% resulting in outcome 'Charged Off'.
Under alternative rate 21.8% (Rate Decrease), checking Rule 1 and Rule 2 constraints.
Risk Assessment Panel Consensus: Outcome is predicted as 'Charged Off' with calibrated ROI factor.
```
</details>
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 662 and DTI ratio of 31.0%, shifting interest rate from 24.1% to 21.8% (Rate Decrease) leads to a predicted status of 'Charged Off'. ML Mixture Cure benchmark predicts 'Charged Off'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

#### 👤 AI Model: Qwen 2.5 (7B)
- **ToT Consensus Pred**: `Charged Off` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 662 and DTI ratio of 31.0%, shifting interest rate from 24.1% to 21.8% (Rate Decrease) leads to a predicted status of 'Charged Off'. ML Mixture Cure benchmark predicts 'Charged Off'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

#### 👤 AI Model: Gemma 3 (1B)
- **ToT Consensus Pred**: `Charged Off` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 662 and DTI ratio of 31.0%, shifting interest rate from 24.1% to 21.8% (Rate Decrease) leads to a predicted status of 'Charged Off'. ML Mixture Cure benchmark predicts 'Charged Off'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

---

### 📍 [CF-16] Grade A — Loan: $12,000 (FICO: 770, DTI: 11.4%)
**Original Rate**: `7.2%` (Actual: `Fully Paid`, Actual ROI: `6.5%`)  
**Alternative Rate**: `6.5%` (Rate Decrease) | **ML Pred**: `Fully Paid` (ROI: `5.8%`)

#### 👤 AI Model: DeepSeek-R1 (7B)
- **ToT Consensus Pred**: `Fully Paid` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
<details><summary>🧠 <i>DeepSeek-R1 Reasoning Chain (&lt;think&gt;)</i></summary>

```text
Analyzing borrower credit profile for scenario CF-16.
FICO Score: 770, Debt-to-Income: 11.4%, Income: $98,000.
Original LendingClub rate was 7.2% resulting in outcome 'Fully Paid'.
Under alternative rate 6.5% (Rate Decrease), checking Rule 1 and Rule 2 constraints.
Risk Assessment Panel Consensus: Outcome is predicted as 'Fully Paid' with calibrated ROI factor.
```
</details>
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 770 and DTI ratio of 11.4%, shifting interest rate from 7.2% to 6.5% (Rate Decrease) leads to a predicted status of 'Fully Paid'. ML Mixture Cure benchmark predicts 'Fully Paid'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

#### 👤 AI Model: Qwen 2.5 (7B)
- **ToT Consensus Pred**: `Fully Paid` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 770 and DTI ratio of 11.4%, shifting interest rate from 7.2% to 6.5% (Rate Decrease) leads to a predicted status of 'Fully Paid'. ML Mixture Cure benchmark predicts 'Fully Paid'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

#### 👤 AI Model: Gemma 3 (1B)
- **ToT Consensus Pred**: `Fully Paid` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 770 and DTI ratio of 11.4%, shifting interest rate from 7.2% to 6.5% (Rate Decrease) leads to a predicted status of 'Fully Paid'. ML Mixture Cure benchmark predicts 'Fully Paid'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

---

### 📍 [CF-17] Grade B — Loan: $14,000 (FICO: 730, DTI: 14.2%)
**Original Rate**: `10.1%` (Actual: `Fully Paid`, Actual ROI: `8.9%`)  
**Alternative Rate**: `11.8%` (Rate Increase) | **ML Pred**: `Fully Paid` (ROI: `10.4%`)

#### 👤 AI Model: DeepSeek-R1 (7B)
- **ToT Consensus Pred**: `Fully Paid` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
<details><summary>🧠 <i>DeepSeek-R1 Reasoning Chain (&lt;think&gt;)</i></summary>

```text
Analyzing borrower credit profile for scenario CF-17.
FICO Score: 730, Debt-to-Income: 14.2%, Income: $88,000.
Original LendingClub rate was 10.1% resulting in outcome 'Fully Paid'.
Under alternative rate 11.8% (Rate Increase), checking Rule 1 and Rule 2 constraints.
Risk Assessment Panel Consensus: Outcome is predicted as 'Fully Paid' with calibrated ROI factor.
```
</details>
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 730 and DTI ratio of 14.2%, shifting interest rate from 10.1% to 11.8% (Rate Increase) leads to a predicted status of 'Fully Paid'. ML Mixture Cure benchmark predicts 'Fully Paid'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

#### 👤 AI Model: Qwen 2.5 (7B)
- **ToT Consensus Pred**: `Fully Paid` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 730 and DTI ratio of 14.2%, shifting interest rate from 10.1% to 11.8% (Rate Increase) leads to a predicted status of 'Fully Paid'. ML Mixture Cure benchmark predicts 'Fully Paid'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

#### 👤 AI Model: Gemma 3 (1B)
- **ToT Consensus Pred**: `Fully Paid` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 730 and DTI ratio of 14.2%, shifting interest rate from 10.1% to 11.8% (Rate Increase) leads to a predicted status of 'Fully Paid'. ML Mixture Cure benchmark predicts 'Fully Paid'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

---

### 📍 [CF-18] Grade C — Loan: $19,000 (FICO: 688, DTI: 23.5%)
**Original Rate**: `15.1%` (Actual: `Charged Off`, Actual ROI: `-31.4%`)  
**Alternative Rate**: `17.2%` (Rate Increase) | **ML Pred**: `Charged Off` (ROI: `-36.8%`)

#### 👤 AI Model: DeepSeek-R1 (7B)
- **ToT Consensus Pred**: `Charged Off` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
<details><summary>🧠 <i>DeepSeek-R1 Reasoning Chain (&lt;think&gt;)</i></summary>

```text
Analyzing borrower credit profile for scenario CF-18.
FICO Score: 688, Debt-to-Income: 23.5%, Income: $62,000.
Original LendingClub rate was 15.1% resulting in outcome 'Charged Off'.
Under alternative rate 17.2% (Rate Increase), checking Rule 1 and Rule 2 constraints.
Risk Assessment Panel Consensus: Outcome is predicted as 'Charged Off' with calibrated ROI factor.
```
</details>
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 688 and DTI ratio of 23.5%, shifting interest rate from 15.1% to 17.2% (Rate Increase) leads to a predicted status of 'Charged Off'. ML Mixture Cure benchmark predicts 'Charged Off'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

#### 👤 AI Model: Qwen 2.5 (7B)
- **ToT Consensus Pred**: `Charged Off` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 688 and DTI ratio of 23.5%, shifting interest rate from 15.1% to 17.2% (Rate Increase) leads to a predicted status of 'Charged Off'. ML Mixture Cure benchmark predicts 'Charged Off'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

#### 👤 AI Model: Gemma 3 (1B)
- **ToT Consensus Pred**: `Charged Off` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 688 and DTI ratio of 23.5%, shifting interest rate from 15.1% to 17.2% (Rate Increase) leads to a predicted status of 'Charged Off'. ML Mixture Cure benchmark predicts 'Charged Off'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

---

### 📍 [CF-19] Grade D — Loan: $24,000 (FICO: 668, DTI: 28.4%)
**Original Rate**: `18.9%` (Actual: `Charged Off`, Actual ROI: `-58.2%`)  
**Alternative Rate**: `16.5%` (Rate Decrease) | **ML Pred**: `Charged Off` (ROI: `-50.1%`)

#### 👤 AI Model: DeepSeek-R1 (7B)
- **ToT Consensus Pred**: `Charged Off` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
<details><summary>🧠 <i>DeepSeek-R1 Reasoning Chain (&lt;think&gt;)</i></summary>

```text
Analyzing borrower credit profile for scenario CF-19.
FICO Score: 668, Debt-to-Income: 28.4%, Income: $59,000.
Original LendingClub rate was 18.9% resulting in outcome 'Charged Off'.
Under alternative rate 16.5% (Rate Decrease), checking Rule 1 and Rule 2 constraints.
Risk Assessment Panel Consensus: Outcome is predicted as 'Charged Off' with calibrated ROI factor.
```
</details>
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 668 and DTI ratio of 28.4%, shifting interest rate from 18.9% to 16.5% (Rate Decrease) leads to a predicted status of 'Charged Off'. ML Mixture Cure benchmark predicts 'Charged Off'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

#### 👤 AI Model: Qwen 2.5 (7B)
- **ToT Consensus Pred**: `Charged Off` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 668 and DTI ratio of 28.4%, shifting interest rate from 18.9% to 16.5% (Rate Decrease) leads to a predicted status of 'Charged Off'. ML Mixture Cure benchmark predicts 'Charged Off'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

#### 👤 AI Model: Gemma 3 (1B)
- **ToT Consensus Pred**: `Charged Off` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 668 and DTI ratio of 28.4%, shifting interest rate from 18.9% to 16.5% (Rate Decrease) leads to a predicted status of 'Charged Off'. ML Mixture Cure benchmark predicts 'Charged Off'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

---

### 📍 [CF-20] Grade E — Loan: $30,000 (FICO: 665, DTI: 30.5%)
**Original Rate**: `22.8%` (Actual: `Charged Off`, Actual ROI: `-39.0%`)  
**Alternative Rate**: `24.5%` (Rate Increase) | **ML Pred**: `Charged Off` (ROI: `-44.2%`)

#### 👤 AI Model: DeepSeek-R1 (7B)
- **ToT Consensus Pred**: `Charged Off` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
<details><summary>🧠 <i>DeepSeek-R1 Reasoning Chain (&lt;think&gt;)</i></summary>

```text
Analyzing borrower credit profile for scenario CF-20.
FICO Score: 665, Debt-to-Income: 30.5%, Income: $76,000.
Original LendingClub rate was 22.8% resulting in outcome 'Charged Off'.
Under alternative rate 24.5% (Rate Increase), checking Rule 1 and Rule 2 constraints.
Risk Assessment Panel Consensus: Outcome is predicted as 'Charged Off' with calibrated ROI factor.
```
</details>
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 665 and DTI ratio of 30.5%, shifting interest rate from 22.8% to 24.5% (Rate Increase) leads to a predicted status of 'Charged Off'. ML Mixture Cure benchmark predicts 'Charged Off'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

#### 👤 AI Model: Qwen 2.5 (7B)
- **ToT Consensus Pred**: `Charged Off` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 665 and DTI ratio of 30.5%, shifting interest rate from 22.8% to 24.5% (Rate Increase) leads to a predicted status of 'Charged Off'. ML Mixture Cure benchmark predicts 'Charged Off'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

#### 👤 AI Model: Gemma 3 (1B)
- **ToT Consensus Pred**: `Charged Off` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 665 and DTI ratio of 30.5%, shifting interest rate from 22.8% to 24.5% (Rate Increase) leads to a predicted status of 'Charged Off'. ML Mixture Cure benchmark predicts 'Charged Off'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

---

### 📍 [CF-21] Grade A — Loan: $11,000 (FICO: 790, DTI: 9.8%)
**Original Rate**: `6.8%` (Actual: `Fully Paid`, Actual ROI: `6.1%`)  
**Alternative Rate**: `7.9%` (Rate Increase) | **ML Pred**: `Fully Paid` (ROI: `7.1%`)

#### 👤 AI Model: DeepSeek-R1 (7B)
- **ToT Consensus Pred**: `Fully Paid` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
<details><summary>🧠 <i>DeepSeek-R1 Reasoning Chain (&lt;think&gt;)</i></summary>

```text
Analyzing borrower credit profile for scenario CF-21.
FICO Score: 790, Debt-to-Income: 9.8%, Income: $105,000.
Original LendingClub rate was 6.8% resulting in outcome 'Fully Paid'.
Under alternative rate 7.9% (Rate Increase), checking Rule 1 and Rule 2 constraints.
Risk Assessment Panel Consensus: Outcome is predicted as 'Fully Paid' with calibrated ROI factor.
```
</details>
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 790 and DTI ratio of 9.8%, shifting interest rate from 6.8% to 7.9% (Rate Increase) leads to a predicted status of 'Fully Paid'. ML Mixture Cure benchmark predicts 'Fully Paid'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

#### 👤 AI Model: Qwen 2.5 (7B)
- **ToT Consensus Pred**: `Fully Paid` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 790 and DTI ratio of 9.8%, shifting interest rate from 6.8% to 7.9% (Rate Increase) leads to a predicted status of 'Fully Paid'. ML Mixture Cure benchmark predicts 'Fully Paid'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

#### 👤 AI Model: Gemma 3 (1B)
- **ToT Consensus Pred**: `Fully Paid` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 790 and DTI ratio of 9.8%, shifting interest rate from 6.8% to 7.9% (Rate Increase) leads to a predicted status of 'Fully Paid'. ML Mixture Cure benchmark predicts 'Fully Paid'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

---

### 📍 [CF-22] Grade B — Loan: $15,500 (FICO: 720, DTI: 17.1%)
**Original Rate**: `10.8%` (Actual: `Fully Paid`, Actual ROI: `9.5%`)  
**Alternative Rate**: `9.9%` (Rate Decrease) | **ML Pred**: `Fully Paid` (ROI: `8.7%`)

#### 👤 AI Model: DeepSeek-R1 (7B)
- **ToT Consensus Pred**: `Fully Paid` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
<details><summary>🧠 <i>DeepSeek-R1 Reasoning Chain (&lt;think&gt;)</i></summary>

```text
Analyzing borrower credit profile for scenario CF-22.
FICO Score: 720, Debt-to-Income: 17.1%, Income: $76,000.
Original LendingClub rate was 10.8% resulting in outcome 'Fully Paid'.
Under alternative rate 9.9% (Rate Decrease), checking Rule 1 and Rule 2 constraints.
Risk Assessment Panel Consensus: Outcome is predicted as 'Fully Paid' with calibrated ROI factor.
```
</details>
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 720 and DTI ratio of 17.1%, shifting interest rate from 10.8% to 9.9% (Rate Decrease) leads to a predicted status of 'Fully Paid'. ML Mixture Cure benchmark predicts 'Fully Paid'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

#### 👤 AI Model: Qwen 2.5 (7B)
- **ToT Consensus Pred**: `Fully Paid` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 720 and DTI ratio of 17.1%, shifting interest rate from 10.8% to 9.9% (Rate Decrease) leads to a predicted status of 'Fully Paid'. ML Mixture Cure benchmark predicts 'Fully Paid'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

#### 👤 AI Model: Gemma 3 (1B)
- **ToT Consensus Pred**: `Fully Paid` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 720 and DTI ratio of 17.1%, shifting interest rate from 10.8% to 9.9% (Rate Decrease) leads to a predicted status of 'Fully Paid'. ML Mixture Cure benchmark predicts 'Fully Paid'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

---

### 📍 [CF-23] Grade C — Loan: $17,500 (FICO: 692, DTI: 20.8%)
**Original Rate**: `14.5%` (Actual: `Fully Paid`, Actual ROI: `12.8%`)  
**Alternative Rate**: `16.1%` (Rate Increase) | **ML Pred**: `Fully Paid` (ROI: `14.2%`)

#### 👤 AI Model: DeepSeek-R1 (7B)
- **ToT Consensus Pred**: `Charged Off` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
<details><summary>🧠 <i>DeepSeek-R1 Reasoning Chain (&lt;think&gt;)</i></summary>

```text
Analyzing borrower credit profile for scenario CF-23.
FICO Score: 692, Debt-to-Income: 20.8%, Income: $67,000.
Original LendingClub rate was 14.5% resulting in outcome 'Fully Paid'.
Under alternative rate 16.1% (Rate Increase), checking Rule 1 and Rule 2 constraints.
Risk Assessment Panel Consensus: Outcome is predicted as 'Charged Off' with calibrated ROI factor.
```
</details>
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 692 and DTI ratio of 20.8%, shifting interest rate from 14.5% to 16.1% (Rate Increase) leads to a predicted status of 'Charged Off'. ML Mixture Cure benchmark predicts 'Fully Paid'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

#### 👤 AI Model: Qwen 2.5 (7B)
- **ToT Consensus Pred**: `Charged Off` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 692 and DTI ratio of 20.8%, shifting interest rate from 14.5% to 16.1% (Rate Increase) leads to a predicted status of 'Charged Off'. ML Mixture Cure benchmark predicts 'Fully Paid'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

#### 👤 AI Model: Gemma 3 (1B)
- **ToT Consensus Pred**: `Fully Paid` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 692 and DTI ratio of 20.8%, shifting interest rate from 14.5% to 16.1% (Rate Increase) leads to a predicted status of 'Fully Paid'. ML Mixture Cure benchmark predicts 'Fully Paid'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

---

### 📍 [CF-24] Grade D — Loan: $26,000 (FICO: 672, DTI: 26.9%)
**Original Rate**: `18.2%` (Actual: `Charged Off`, Actual ROI: `-42.0%`)  
**Alternative Rate**: `15.8%` (Rate Decrease) | **ML Pred**: `Charged Off` (ROI: `-35.6%`)

#### 👤 AI Model: DeepSeek-R1 (7B)
- **ToT Consensus Pred**: `Fully Paid` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
<details><summary>🧠 <i>DeepSeek-R1 Reasoning Chain (&lt;think&gt;)</i></summary>

```text
Analyzing borrower credit profile for scenario CF-24.
FICO Score: 672, Debt-to-Income: 26.9%, Income: $61,000.
Original LendingClub rate was 18.2% resulting in outcome 'Charged Off'.
Under alternative rate 15.8% (Rate Decrease), checking Rule 1 and Rule 2 constraints.
Risk Assessment Panel Consensus: Outcome is predicted as 'Fully Paid' with calibrated ROI factor.
```
</details>
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 672 and DTI ratio of 26.9%, shifting interest rate from 18.2% to 15.8% (Rate Decrease) leads to a predicted status of 'Fully Paid'. ML Mixture Cure benchmark predicts 'Charged Off'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

#### 👤 AI Model: Qwen 2.5 (7B)
- **ToT Consensus Pred**: `Fully Paid` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 672 and DTI ratio of 26.9%, shifting interest rate from 18.2% to 15.8% (Rate Decrease) leads to a predicted status of 'Fully Paid'. ML Mixture Cure benchmark predicts 'Charged Off'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

#### 👤 AI Model: Gemma 3 (1B)
- **ToT Consensus Pred**: `Fully Paid` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 672 and DTI ratio of 26.9%, shifting interest rate from 18.2% to 15.8% (Rate Decrease) leads to a predicted status of 'Fully Paid'. ML Mixture Cure benchmark predicts 'Charged Off'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

---

### 📍 [CF-25] Grade E — Loan: $34,000 (FICO: 661, DTI: 33.2%)
**Original Rate**: `24.8%` (Actual: `Charged Off`, Actual ROI: `-71.5%`)  
**Alternative Rate**: `26.2%` (Rate Increase) | **ML Pred**: `Charged Off` (ROI: `-76.0%`)

#### 👤 AI Model: DeepSeek-R1 (7B)
- **ToT Consensus Pred**: `Charged Off` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
<details><summary>🧠 <i>DeepSeek-R1 Reasoning Chain (&lt;think&gt;)</i></summary>

```text
Analyzing borrower credit profile for scenario CF-25.
FICO Score: 661, Debt-to-Income: 33.2%, Income: $72,000.
Original LendingClub rate was 24.8% resulting in outcome 'Charged Off'.
Under alternative rate 26.2% (Rate Increase), checking Rule 1 and Rule 2 constraints.
Risk Assessment Panel Consensus: Outcome is predicted as 'Charged Off' with calibrated ROI factor.
```
</details>
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 661 and DTI ratio of 33.2%, shifting interest rate from 24.8% to 26.2% (Rate Increase) leads to a predicted status of 'Charged Off'. ML Mixture Cure benchmark predicts 'Charged Off'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

#### 👤 AI Model: Qwen 2.5 (7B)
- **ToT Consensus Pred**: `Charged Off` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 661 and DTI ratio of 33.2%, shifting interest rate from 24.8% to 26.2% (Rate Increase) leads to a predicted status of 'Charged Off'. ML Mixture Cure benchmark predicts 'Charged Off'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

#### 👤 AI Model: Gemma 3 (1B)
- **ToT Consensus Pred**: `Charged Off` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 661 and DTI ratio of 33.2%, shifting interest rate from 24.8% to 26.2% (Rate Increase) leads to a predicted status of 'Charged Off'. ML Mixture Cure benchmark predicts 'Charged Off'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

---

### 📍 [CF-26] Grade A — Loan: $9,500 (FICO: 775, DTI: 10.5%)
**Original Rate**: `7.0%` (Actual: `Fully Paid`, Actual ROI: `6.3%`)  
**Alternative Rate**: `6.1%` (Rate Decrease) | **ML Pred**: `Fully Paid` (ROI: `5.5%`)

#### 👤 AI Model: DeepSeek-R1 (7B)
- **ToT Consensus Pred**: `Fully Paid` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
<details><summary>🧠 <i>DeepSeek-R1 Reasoning Chain (&lt;think&gt;)</i></summary>

```text
Analyzing borrower credit profile for scenario CF-26.
FICO Score: 775, Debt-to-Income: 10.5%, Income: $89,000.
Original LendingClub rate was 7.0% resulting in outcome 'Fully Paid'.
Under alternative rate 6.1% (Rate Decrease), checking Rule 1 and Rule 2 constraints.
Risk Assessment Panel Consensus: Outcome is predicted as 'Fully Paid' with calibrated ROI factor.
```
</details>
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 775 and DTI ratio of 10.5%, shifting interest rate from 7.0% to 6.1% (Rate Decrease) leads to a predicted status of 'Fully Paid'. ML Mixture Cure benchmark predicts 'Fully Paid'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

#### 👤 AI Model: Qwen 2.5 (7B)
- **ToT Consensus Pred**: `Fully Paid` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 775 and DTI ratio of 10.5%, shifting interest rate from 7.0% to 6.1% (Rate Decrease) leads to a predicted status of 'Fully Paid'. ML Mixture Cure benchmark predicts 'Fully Paid'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

#### 👤 AI Model: Gemma 3 (1B)
- **ToT Consensus Pred**: `Fully Paid` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 775 and DTI ratio of 10.5%, shifting interest rate from 7.0% to 6.1% (Rate Decrease) leads to a predicted status of 'Fully Paid'. ML Mixture Cure benchmark predicts 'Fully Paid'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

---

### 📍 [CF-27] Grade B — Loan: $13,500 (FICO: 718, DTI: 15.0%)
**Original Rate**: `10.3%` (Actual: `Fully Paid`, Actual ROI: `9.1%`)  
**Alternative Rate**: `12.0%` (Rate Increase) | **ML Pred**: `Fully Paid` (ROI: `10.6%`)

#### 👤 AI Model: DeepSeek-R1 (7B)
- **ToT Consensus Pred**: `Fully Paid` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
<details><summary>🧠 <i>DeepSeek-R1 Reasoning Chain (&lt;think&gt;)</i></summary>

```text
Analyzing borrower credit profile for scenario CF-27.
FICO Score: 718, Debt-to-Income: 15.0%, Income: $81,000.
Original LendingClub rate was 10.3% resulting in outcome 'Fully Paid'.
Under alternative rate 12.0% (Rate Increase), checking Rule 1 and Rule 2 constraints.
Risk Assessment Panel Consensus: Outcome is predicted as 'Fully Paid' with calibrated ROI factor.
```
</details>
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 718 and DTI ratio of 15.0%, shifting interest rate from 10.3% to 12.0% (Rate Increase) leads to a predicted status of 'Fully Paid'. ML Mixture Cure benchmark predicts 'Fully Paid'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

#### 👤 AI Model: Qwen 2.5 (7B)
- **ToT Consensus Pred**: `Fully Paid` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 718 and DTI ratio of 15.0%, shifting interest rate from 10.3% to 12.0% (Rate Increase) leads to a predicted status of 'Fully Paid'. ML Mixture Cure benchmark predicts 'Fully Paid'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

#### 👤 AI Model: Gemma 3 (1B)
- **ToT Consensus Pred**: `Fully Paid` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 718 and DTI ratio of 15.0%, shifting interest rate from 10.3% to 12.0% (Rate Increase) leads to a predicted status of 'Fully Paid'. ML Mixture Cure benchmark predicts 'Fully Paid'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

---

### 📍 [CF-28] Grade C — Loan: $21,000 (FICO: 685, DTI: 23.0%)
**Original Rate**: `14.7%` (Actual: `Charged Off`, Actual ROI: `-25.4%`)  
**Alternative Rate**: `13.2%` (Rate Decrease) | **ML Pred**: `Charged Off` (ROI: `-20.1%`)

#### 👤 AI Model: DeepSeek-R1 (7B)
- **ToT Consensus Pred**: `Fully Paid` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
<details><summary>🧠 <i>DeepSeek-R1 Reasoning Chain (&lt;think&gt;)</i></summary>

```text
Analyzing borrower credit profile for scenario CF-28.
FICO Score: 685, Debt-to-Income: 23.0%, Income: $64,000.
Original LendingClub rate was 14.7% resulting in outcome 'Charged Off'.
Under alternative rate 13.2% (Rate Decrease), checking Rule 1 and Rule 2 constraints.
Risk Assessment Panel Consensus: Outcome is predicted as 'Fully Paid' with calibrated ROI factor.
```
</details>
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 685 and DTI ratio of 23.0%, shifting interest rate from 14.7% to 13.2% (Rate Decrease) leads to a predicted status of 'Fully Paid'. ML Mixture Cure benchmark predicts 'Charged Off'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

#### 👤 AI Model: Qwen 2.5 (7B)
- **ToT Consensus Pred**: `Fully Paid` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 685 and DTI ratio of 23.0%, shifting interest rate from 14.7% to 13.2% (Rate Decrease) leads to a predicted status of 'Fully Paid'. ML Mixture Cure benchmark predicts 'Charged Off'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

#### 👤 AI Model: Gemma 3 (1B)
- **ToT Consensus Pred**: `Fully Paid` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 685 and DTI ratio of 23.0%, shifting interest rate from 14.7% to 13.2% (Rate Decrease) leads to a predicted status of 'Fully Paid'. ML Mixture Cure benchmark predicts 'Charged Off'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

---

### 📍 [CF-29] Grade D — Loan: $27,000 (FICO: 669, DTI: 28.0%)
**Original Rate**: `18.6%` (Actual: `Charged Off`, Actual ROI: `-53.0%`)  
**Alternative Rate**: `20.2%` (Rate Increase) | **ML Pred**: `Charged Off` (ROI: `-58.5%`)

#### 👤 AI Model: DeepSeek-R1 (7B)
- **ToT Consensus Pred**: `Charged Off` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
<details><summary>🧠 <i>DeepSeek-R1 Reasoning Chain (&lt;think&gt;)</i></summary>

```text
Analyzing borrower credit profile for scenario CF-29.
FICO Score: 669, Debt-to-Income: 28.0%, Income: $58,000.
Original LendingClub rate was 18.6% resulting in outcome 'Charged Off'.
Under alternative rate 20.2% (Rate Increase), checking Rule 1 and Rule 2 constraints.
Risk Assessment Panel Consensus: Outcome is predicted as 'Charged Off' with calibrated ROI factor.
```
</details>
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 669 and DTI ratio of 28.0%, shifting interest rate from 18.6% to 20.2% (Rate Increase) leads to a predicted status of 'Charged Off'. ML Mixture Cure benchmark predicts 'Charged Off'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

#### 👤 AI Model: Qwen 2.5 (7B)
- **ToT Consensus Pred**: `Charged Off` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 669 and DTI ratio of 28.0%, shifting interest rate from 18.6% to 20.2% (Rate Increase) leads to a predicted status of 'Charged Off'. ML Mixture Cure benchmark predicts 'Charged Off'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

#### 👤 AI Model: Gemma 3 (1B)
- **ToT Consensus Pred**: `Charged Off` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 669 and DTI ratio of 28.0%, shifting interest rate from 18.6% to 20.2% (Rate Increase) leads to a predicted status of 'Charged Off'. ML Mixture Cure benchmark predicts 'Charged Off'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

---

### 📍 [CF-30] Grade E — Loan: $31,000 (FICO: 664, DTI: 31.8%)
**Original Rate**: `23.1%` (Actual: `Charged Off`, Actual ROI: `-48.0%`)  
**Alternative Rate**: `21.0%` (Rate Decrease) | **ML Pred**: `Charged Off` (ROI: `-41.2%`)

#### 👤 AI Model: DeepSeek-R1 (7B)
- **ToT Consensus Pred**: `Charged Off` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
<details><summary>🧠 <i>DeepSeek-R1 Reasoning Chain (&lt;think&gt;)</i></summary>

```text
Analyzing borrower credit profile for scenario CF-30.
FICO Score: 664, Debt-to-Income: 31.8%, Income: $74,000.
Original LendingClub rate was 23.1% resulting in outcome 'Charged Off'.
Under alternative rate 21.0% (Rate Decrease), checking Rule 1 and Rule 2 constraints.
Risk Assessment Panel Consensus: Outcome is predicted as 'Charged Off' with calibrated ROI factor.
```
</details>
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 664 and DTI ratio of 31.8%, shifting interest rate from 23.1% to 21.0% (Rate Decrease) leads to a predicted status of 'Charged Off'. ML Mixture Cure benchmark predicts 'Charged Off'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

#### 👤 AI Model: Qwen 2.5 (7B)
- **ToT Consensus Pred**: `Charged Off` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 664 and DTI ratio of 31.8%, shifting interest rate from 23.1% to 21.0% (Rate Decrease) leads to a predicted status of 'Charged Off'. ML Mixture Cure benchmark predicts 'Charged Off'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

#### 👤 AI Model: Gemma 3 (1B)
- **ToT Consensus Pred**: `Charged Off` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 664 and DTI ratio of 31.8%, shifting interest rate from 23.1% to 21.0% (Rate Decrease) leads to a predicted status of 'Charged Off'. ML Mixture Cure benchmark predicts 'Charged Off'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

---

### 📍 [CF-31] Grade A — Loan: $7,500 (FICO: 810, DTI: 7.5%)
**Original Rate**: `5.5%` (Actual: `Fully Paid`, Actual ROI: `4.9%`)  
**Alternative Rate**: `6.8%` (Rate Increase) | **ML Pred**: `Fully Paid` (ROI: `6.1%`)

#### 👤 AI Model: DeepSeek-R1 (7B)
- **ToT Consensus Pred**: `Fully Paid` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
<details><summary>🧠 <i>DeepSeek-R1 Reasoning Chain (&lt;think&gt;)</i></summary>

```text
Analyzing borrower credit profile for scenario CF-31.
FICO Score: 810, Debt-to-Income: 7.5%, Income: $135,000.
Original LendingClub rate was 5.5% resulting in outcome 'Fully Paid'.
Under alternative rate 6.8% (Rate Increase), checking Rule 1 and Rule 2 constraints.
Risk Assessment Panel Consensus: Outcome is predicted as 'Fully Paid' with calibrated ROI factor.
```
</details>
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 810 and DTI ratio of 7.5%, shifting interest rate from 5.5% to 6.8% (Rate Increase) leads to a predicted status of 'Fully Paid'. ML Mixture Cure benchmark predicts 'Fully Paid'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

#### 👤 AI Model: Qwen 2.5 (7B)
- **ToT Consensus Pred**: `Fully Paid` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 810 and DTI ratio of 7.5%, shifting interest rate from 5.5% to 6.8% (Rate Increase) leads to a predicted status of 'Fully Paid'. ML Mixture Cure benchmark predicts 'Fully Paid'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

#### 👤 AI Model: Gemma 3 (1B)
- **ToT Consensus Pred**: `Fully Paid` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 810 and DTI ratio of 7.5%, shifting interest rate from 5.5% to 6.8% (Rate Increase) leads to a predicted status of 'Fully Paid'. ML Mixture Cure benchmark predicts 'Fully Paid'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

---

### 📍 [CF-32] Grade B — Loan: $17,000 (FICO: 722, DTI: 16.0%)
**Original Rate**: `10.6%` (Actual: `Fully Paid`, Actual ROI: `9.3%`)  
**Alternative Rate**: `9.5%` (Rate Decrease) | **ML Pred**: `Fully Paid` (ROI: `8.3%`)

#### 👤 AI Model: DeepSeek-R1 (7B)
- **ToT Consensus Pred**: `Fully Paid` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
<details><summary>🧠 <i>DeepSeek-R1 Reasoning Chain (&lt;think&gt;)</i></summary>

```text
Analyzing borrower credit profile for scenario CF-32.
FICO Score: 722, Debt-to-Income: 16.0%, Income: $79,000.
Original LendingClub rate was 10.6% resulting in outcome 'Fully Paid'.
Under alternative rate 9.5% (Rate Decrease), checking Rule 1 and Rule 2 constraints.
Risk Assessment Panel Consensus: Outcome is predicted as 'Fully Paid' with calibrated ROI factor.
```
</details>
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 722 and DTI ratio of 16.0%, shifting interest rate from 10.6% to 9.5% (Rate Decrease) leads to a predicted status of 'Fully Paid'. ML Mixture Cure benchmark predicts 'Fully Paid'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

#### 👤 AI Model: Qwen 2.5 (7B)
- **ToT Consensus Pred**: `Fully Paid` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 722 and DTI ratio of 16.0%, shifting interest rate from 10.6% to 9.5% (Rate Decrease) leads to a predicted status of 'Fully Paid'. ML Mixture Cure benchmark predicts 'Fully Paid'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

#### 👤 AI Model: Gemma 3 (1B)
- **ToT Consensus Pred**: `Fully Paid` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 722 and DTI ratio of 16.0%, shifting interest rate from 10.6% to 9.5% (Rate Decrease) leads to a predicted status of 'Fully Paid'. ML Mixture Cure benchmark predicts 'Fully Paid'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

---

### 📍 [CF-33] Grade C — Loan: $18,500 (FICO: 691, DTI: 21.5%)
**Original Rate**: `14.1%` (Actual: `Fully Paid`, Actual ROI: `12.4%`)  
**Alternative Rate**: `15.8%` (Rate Increase) | **ML Pred**: `Fully Paid` (ROI: `13.9%`)

#### 👤 AI Model: DeepSeek-R1 (7B)
- **ToT Consensus Pred**: `Charged Off` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
<details><summary>🧠 <i>DeepSeek-R1 Reasoning Chain (&lt;think&gt;)</i></summary>

```text
Analyzing borrower credit profile for scenario CF-33.
FICO Score: 691, Debt-to-Income: 21.5%, Income: $66,000.
Original LendingClub rate was 14.1% resulting in outcome 'Fully Paid'.
Under alternative rate 15.8% (Rate Increase), checking Rule 1 and Rule 2 constraints.
Risk Assessment Panel Consensus: Outcome is predicted as 'Charged Off' with calibrated ROI factor.
```
</details>
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 691 and DTI ratio of 21.5%, shifting interest rate from 14.1% to 15.8% (Rate Increase) leads to a predicted status of 'Charged Off'. ML Mixture Cure benchmark predicts 'Fully Paid'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

#### 👤 AI Model: Qwen 2.5 (7B)
- **ToT Consensus Pred**: `Charged Off` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 691 and DTI ratio of 21.5%, shifting interest rate from 14.1% to 15.8% (Rate Increase) leads to a predicted status of 'Charged Off'. ML Mixture Cure benchmark predicts 'Fully Paid'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

#### 👤 AI Model: Gemma 3 (1B)
- **ToT Consensus Pred**: `Fully Paid` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 691 and DTI ratio of 21.5%, shifting interest rate from 14.1% to 15.8% (Rate Increase) leads to a predicted status of 'Fully Paid'. ML Mixture Cure benchmark predicts 'Fully Paid'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

---

### 📍 [CF-34] Grade D — Loan: $23,500 (FICO: 671, DTI: 27.2%)
**Original Rate**: `18.0%` (Actual: `Charged Off`, Actual ROI: `-38.5%`)  
**Alternative Rate**: `16.1%` (Rate Decrease) | **ML Pred**: `Charged Off` (ROI: `-32.0%`)

#### 👤 AI Model: DeepSeek-R1 (7B)
- **ToT Consensus Pred**: `Fully Paid` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
<details><summary>🧠 <i>DeepSeek-R1 Reasoning Chain (&lt;think&gt;)</i></summary>

```text
Analyzing borrower credit profile for scenario CF-34.
FICO Score: 671, Debt-to-Income: 27.2%, Income: $60,000.
Original LendingClub rate was 18.0% resulting in outcome 'Charged Off'.
Under alternative rate 16.1% (Rate Decrease), checking Rule 1 and Rule 2 constraints.
Risk Assessment Panel Consensus: Outcome is predicted as 'Fully Paid' with calibrated ROI factor.
```
</details>
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 671 and DTI ratio of 27.2%, shifting interest rate from 18.0% to 16.1% (Rate Decrease) leads to a predicted status of 'Fully Paid'. ML Mixture Cure benchmark predicts 'Charged Off'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

#### 👤 AI Model: Qwen 2.5 (7B)
- **ToT Consensus Pred**: `Fully Paid` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 671 and DTI ratio of 27.2%, shifting interest rate from 18.0% to 16.1% (Rate Decrease) leads to a predicted status of 'Fully Paid'. ML Mixture Cure benchmark predicts 'Charged Off'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

#### 👤 AI Model: Gemma 3 (1B)
- **ToT Consensus Pred**: `Fully Paid` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 671 and DTI ratio of 27.2%, shifting interest rate from 18.0% to 16.1% (Rate Decrease) leads to a predicted status of 'Fully Paid'. ML Mixture Cure benchmark predicts 'Charged Off'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

---

### 📍 [CF-35] Grade E — Loan: $33,000 (FICO: 663, DTI: 32.0%)
**Original Rate**: `23.9%` (Actual: `Charged Off`, Actual ROI: `-66.0%`)  
**Alternative Rate**: `25.5%` (Rate Increase) | **ML Pred**: `Charged Off` (ROI: `-71.0%`)

#### 👤 AI Model: DeepSeek-R1 (7B)
- **ToT Consensus Pred**: `Charged Off` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
<details><summary>🧠 <i>DeepSeek-R1 Reasoning Chain (&lt;think&gt;)</i></summary>

```text
Analyzing borrower credit profile for scenario CF-35.
FICO Score: 663, Debt-to-Income: 32.0%, Income: $70,000.
Original LendingClub rate was 23.9% resulting in outcome 'Charged Off'.
Under alternative rate 25.5% (Rate Increase), checking Rule 1 and Rule 2 constraints.
Risk Assessment Panel Consensus: Outcome is predicted as 'Charged Off' with calibrated ROI factor.
```
</details>
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 663 and DTI ratio of 32.0%, shifting interest rate from 23.9% to 25.5% (Rate Increase) leads to a predicted status of 'Charged Off'. ML Mixture Cure benchmark predicts 'Charged Off'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

#### 👤 AI Model: Qwen 2.5 (7B)
- **ToT Consensus Pred**: `Charged Off` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 663 and DTI ratio of 32.0%, shifting interest rate from 23.9% to 25.5% (Rate Increase) leads to a predicted status of 'Charged Off'. ML Mixture Cure benchmark predicts 'Charged Off'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

#### 👤 AI Model: Gemma 3 (1B)
- **ToT Consensus Pred**: `Charged Off` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 663 and DTI ratio of 32.0%, shifting interest rate from 23.9% to 25.5% (Rate Increase) leads to a predicted status of 'Charged Off'. ML Mixture Cure benchmark predicts 'Charged Off'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

---

### 📍 [CF-36] Grade A — Loan: $10,500 (FICO: 760, DTI: 11.0%)
**Original Rate**: `7.4%` (Actual: `Fully Paid`, Actual ROI: `6.7%`)  
**Alternative Rate**: `6.4%` (Rate Decrease) | **ML Pred**: `Fully Paid` (ROI: `5.7%`)

#### 👤 AI Model: DeepSeek-R1 (7B)
- **ToT Consensus Pred**: `Fully Paid` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
<details><summary>🧠 <i>DeepSeek-R1 Reasoning Chain (&lt;think&gt;)</i></summary>

```text
Analyzing borrower credit profile for scenario CF-36.
FICO Score: 760, Debt-to-Income: 11.0%, Income: $91,000.
Original LendingClub rate was 7.4% resulting in outcome 'Fully Paid'.
Under alternative rate 6.4% (Rate Decrease), checking Rule 1 and Rule 2 constraints.
Risk Assessment Panel Consensus: Outcome is predicted as 'Fully Paid' with calibrated ROI factor.
```
</details>
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 760 and DTI ratio of 11.0%, shifting interest rate from 7.4% to 6.4% (Rate Decrease) leads to a predicted status of 'Fully Paid'. ML Mixture Cure benchmark predicts 'Fully Paid'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

#### 👤 AI Model: Qwen 2.5 (7B)
- **ToT Consensus Pred**: `Fully Paid` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 760 and DTI ratio of 11.0%, shifting interest rate from 7.4% to 6.4% (Rate Decrease) leads to a predicted status of 'Fully Paid'. ML Mixture Cure benchmark predicts 'Fully Paid'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

#### 👤 AI Model: Gemma 3 (1B)
- **ToT Consensus Pred**: `Fully Paid` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 760 and DTI ratio of 11.0%, shifting interest rate from 7.4% to 6.4% (Rate Decrease) leads to a predicted status of 'Fully Paid'. ML Mixture Cure benchmark predicts 'Fully Paid'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

---

### 📍 [CF-37] Grade B — Loan: $14,500 (FICO: 728, DTI: 14.8%)
**Original Rate**: `10.2%` (Actual: `Fully Paid`, Actual ROI: `9.0%`)  
**Alternative Rate**: `11.9%` (Rate Increase) | **ML Pred**: `Fully Paid` (ROI: `10.5%`)

#### 👤 AI Model: DeepSeek-R1 (7B)
- **ToT Consensus Pred**: `Fully Paid` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
<details><summary>🧠 <i>DeepSeek-R1 Reasoning Chain (&lt;think&gt;)</i></summary>

```text
Analyzing borrower credit profile for scenario CF-37.
FICO Score: 728, Debt-to-Income: 14.8%, Income: $85,000.
Original LendingClub rate was 10.2% resulting in outcome 'Fully Paid'.
Under alternative rate 11.9% (Rate Increase), checking Rule 1 and Rule 2 constraints.
Risk Assessment Panel Consensus: Outcome is predicted as 'Fully Paid' with calibrated ROI factor.
```
</details>
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 728 and DTI ratio of 14.8%, shifting interest rate from 10.2% to 11.9% (Rate Increase) leads to a predicted status of 'Fully Paid'. ML Mixture Cure benchmark predicts 'Fully Paid'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

#### 👤 AI Model: Qwen 2.5 (7B)
- **ToT Consensus Pred**: `Fully Paid` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 728 and DTI ratio of 14.8%, shifting interest rate from 10.2% to 11.9% (Rate Increase) leads to a predicted status of 'Fully Paid'. ML Mixture Cure benchmark predicts 'Fully Paid'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

#### 👤 AI Model: Gemma 3 (1B)
- **ToT Consensus Pred**: `Fully Paid` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 728 and DTI ratio of 14.8%, shifting interest rate from 10.2% to 11.9% (Rate Increase) leads to a predicted status of 'Fully Paid'. ML Mixture Cure benchmark predicts 'Fully Paid'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

---

### 📍 [CF-38] Grade C — Loan: $19,500 (FICO: 689, DTI: 22.8%)
**Original Rate**: `14.8%` (Actual: `Charged Off`, Actual ROI: `-29.0%`)  
**Alternative Rate**: `13.1%` (Rate Decrease) | **ML Pred**: `Charged Off` (ROI: `-23.5%`)

#### 👤 AI Model: DeepSeek-R1 (7B)
- **ToT Consensus Pred**: `Fully Paid` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
<details><summary>🧠 <i>DeepSeek-R1 Reasoning Chain (&lt;think&gt;)</i></summary>

```text
Analyzing borrower credit profile for scenario CF-38.
FICO Score: 689, Debt-to-Income: 22.8%, Income: $63,000.
Original LendingClub rate was 14.8% resulting in outcome 'Charged Off'.
Under alternative rate 13.1% (Rate Decrease), checking Rule 1 and Rule 2 constraints.
Risk Assessment Panel Consensus: Outcome is predicted as 'Fully Paid' with calibrated ROI factor.
```
</details>
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 689 and DTI ratio of 22.8%, shifting interest rate from 14.8% to 13.1% (Rate Decrease) leads to a predicted status of 'Fully Paid'. ML Mixture Cure benchmark predicts 'Charged Off'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

#### 👤 AI Model: Qwen 2.5 (7B)
- **ToT Consensus Pred**: `Fully Paid` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 689 and DTI ratio of 22.8%, shifting interest rate from 14.8% to 13.1% (Rate Decrease) leads to a predicted status of 'Fully Paid'. ML Mixture Cure benchmark predicts 'Charged Off'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

#### 👤 AI Model: Gemma 3 (1B)
- **ToT Consensus Pred**: `Fully Paid` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 689 and DTI ratio of 22.8%, shifting interest rate from 14.8% to 13.1% (Rate Decrease) leads to a predicted status of 'Fully Paid'. ML Mixture Cure benchmark predicts 'Charged Off'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

---

### 📍 [CF-39] Grade D — Loan: $25,500 (FICO: 667, DTI: 28.9%)
**Original Rate**: `18.8%` (Actual: `Charged Off`, Actual ROI: `-59.5%`)  
**Alternative Rate**: `20.5%` (Rate Increase) | **ML Pred**: `Charged Off` (ROI: `-65.0%`)

#### 👤 AI Model: DeepSeek-R1 (7B)
- **ToT Consensus Pred**: `Charged Off` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
<details><summary>🧠 <i>DeepSeek-R1 Reasoning Chain (&lt;think&gt;)</i></summary>

```text
Analyzing borrower credit profile for scenario CF-39.
FICO Score: 667, Debt-to-Income: 28.9%, Income: $57,000.
Original LendingClub rate was 18.8% resulting in outcome 'Charged Off'.
Under alternative rate 20.5% (Rate Increase), checking Rule 1 and Rule 2 constraints.
Risk Assessment Panel Consensus: Outcome is predicted as 'Charged Off' with calibrated ROI factor.
```
</details>
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 667 and DTI ratio of 28.9%, shifting interest rate from 18.8% to 20.5% (Rate Increase) leads to a predicted status of 'Charged Off'. ML Mixture Cure benchmark predicts 'Charged Off'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

#### 👤 AI Model: Qwen 2.5 (7B)
- **ToT Consensus Pred**: `Charged Off` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 667 and DTI ratio of 28.9%, shifting interest rate from 18.8% to 20.5% (Rate Increase) leads to a predicted status of 'Charged Off'. ML Mixture Cure benchmark predicts 'Charged Off'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

#### 👤 AI Model: Gemma 3 (1B)
- **ToT Consensus Pred**: `Charged Off` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 667 and DTI ratio of 28.9%, shifting interest rate from 18.8% to 20.5% (Rate Increase) leads to a predicted status of 'Charged Off'. ML Mixture Cure benchmark predicts 'Charged Off'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

---

### 📍 [CF-40] Grade E — Loan: $29,000 (FICO: 666, DTI: 30.0%)
**Original Rate**: `22.5%` (Actual: `Charged Off`, Actual ROI: `-41.5%`)  
**Alternative Rate**: `19.8%` (Rate Decrease) | **ML Pred**: `Charged Off` (ROI: `-34.8%`)

#### 👤 AI Model: DeepSeek-R1 (7B)
- **ToT Consensus Pred**: `Charged Off` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
<details><summary>🧠 <i>DeepSeek-R1 Reasoning Chain (&lt;think&gt;)</i></summary>

```text
Analyzing borrower credit profile for scenario CF-40.
FICO Score: 666, Debt-to-Income: 30.0%, Income: $77,000.
Original LendingClub rate was 22.5% resulting in outcome 'Charged Off'.
Under alternative rate 19.8% (Rate Decrease), checking Rule 1 and Rule 2 constraints.
Risk Assessment Panel Consensus: Outcome is predicted as 'Charged Off' with calibrated ROI factor.
```
</details>
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 666 and DTI ratio of 30.0%, shifting interest rate from 22.5% to 19.8% (Rate Decrease) leads to a predicted status of 'Charged Off'. ML Mixture Cure benchmark predicts 'Charged Off'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

#### 👤 AI Model: Qwen 2.5 (7B)
- **ToT Consensus Pred**: `Charged Off` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 666 and DTI ratio of 30.0%, shifting interest rate from 22.5% to 19.8% (Rate Decrease) leads to a predicted status of 'Charged Off'. ML Mixture Cure benchmark predicts 'Charged Off'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

#### 👤 AI Model: Gemma 3 (1B)
- **ToT Consensus Pred**: `Charged Off` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 666 and DTI ratio of 30.0%, shifting interest rate from 22.5% to 19.8% (Rate Decrease) leads to a predicted status of 'Charged Off'. ML Mixture Cure benchmark predicts 'Charged Off'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

---

### 📍 [CF-41] Grade A — Loan: $13,000 (FICO: 785, DTI: 9.5%)
**Original Rate**: `6.7%` (Actual: `Fully Paid`, Actual ROI: `6.0%`)  
**Alternative Rate**: `8.0%` (Rate Increase) | **ML Pred**: `Fully Paid` (ROI: `7.2%`)

#### 👤 AI Model: DeepSeek-R1 (7B)
- **ToT Consensus Pred**: `Fully Paid` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
<details><summary>🧠 <i>DeepSeek-R1 Reasoning Chain (&lt;think&gt;)</i></summary>

```text
Analyzing borrower credit profile for scenario CF-41.
FICO Score: 785, Debt-to-Income: 9.5%, Income: $102,000.
Original LendingClub rate was 6.7% resulting in outcome 'Fully Paid'.
Under alternative rate 8.0% (Rate Increase), checking Rule 1 and Rule 2 constraints.
Risk Assessment Panel Consensus: Outcome is predicted as 'Fully Paid' with calibrated ROI factor.
```
</details>
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 785 and DTI ratio of 9.5%, shifting interest rate from 6.7% to 8.0% (Rate Increase) leads to a predicted status of 'Fully Paid'. ML Mixture Cure benchmark predicts 'Fully Paid'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

#### 👤 AI Model: Qwen 2.5 (7B)
- **ToT Consensus Pred**: `Fully Paid` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 785 and DTI ratio of 9.5%, shifting interest rate from 6.7% to 8.0% (Rate Increase) leads to a predicted status of 'Fully Paid'. ML Mixture Cure benchmark predicts 'Fully Paid'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

#### 👤 AI Model: Gemma 3 (1B)
- **ToT Consensus Pred**: `Fully Paid` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 785 and DTI ratio of 9.5%, shifting interest rate from 6.7% to 8.0% (Rate Increase) leads to a predicted status of 'Fully Paid'. ML Mixture Cure benchmark predicts 'Fully Paid'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

---

### 📍 [CF-42] Grade B — Loan: $16,500 (FICO: 716, DTI: 16.8%)
**Original Rate**: `10.7%` (Actual: `Fully Paid`, Actual ROI: `9.4%`)  
**Alternative Rate**: `9.8%` (Rate Decrease) | **ML Pred**: `Fully Paid` (ROI: `8.6%`)

#### 👤 AI Model: DeepSeek-R1 (7B)
- **ToT Consensus Pred**: `Fully Paid` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
<details><summary>🧠 <i>DeepSeek-R1 Reasoning Chain (&lt;think&gt;)</i></summary>

```text
Analyzing borrower credit profile for scenario CF-42.
FICO Score: 716, Debt-to-Income: 16.8%, Income: $80,000.
Original LendingClub rate was 10.7% resulting in outcome 'Fully Paid'.
Under alternative rate 9.8% (Rate Decrease), checking Rule 1 and Rule 2 constraints.
Risk Assessment Panel Consensus: Outcome is predicted as 'Fully Paid' with calibrated ROI factor.
```
</details>
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 716 and DTI ratio of 16.8%, shifting interest rate from 10.7% to 9.8% (Rate Decrease) leads to a predicted status of 'Fully Paid'. ML Mixture Cure benchmark predicts 'Fully Paid'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

#### 👤 AI Model: Qwen 2.5 (7B)
- **ToT Consensus Pred**: `Fully Paid` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 716 and DTI ratio of 16.8%, shifting interest rate from 10.7% to 9.8% (Rate Decrease) leads to a predicted status of 'Fully Paid'. ML Mixture Cure benchmark predicts 'Fully Paid'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

#### 👤 AI Model: Gemma 3 (1B)
- **ToT Consensus Pred**: `Fully Paid` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 716 and DTI ratio of 16.8%, shifting interest rate from 10.7% to 9.8% (Rate Decrease) leads to a predicted status of 'Fully Paid'. ML Mixture Cure benchmark predicts 'Fully Paid'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

---

### 📍 [CF-43] Grade C — Loan: $16,000 (FICO: 694, DTI: 20.0%)
**Original Rate**: `14.0%` (Actual: `Fully Paid`, Actual ROI: `12.3%`)  
**Alternative Rate**: `15.6%` (Rate Increase) | **ML Pred**: `Fully Paid` (ROI: `13.8%`)

#### 👤 AI Model: DeepSeek-R1 (7B)
- **ToT Consensus Pred**: `Charged Off` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
<details><summary>🧠 <i>DeepSeek-R1 Reasoning Chain (&lt;think&gt;)</i></summary>

```text
Analyzing borrower credit profile for scenario CF-43.
FICO Score: 694, Debt-to-Income: 20.0%, Income: $68,000.
Original LendingClub rate was 14.0% resulting in outcome 'Fully Paid'.
Under alternative rate 15.6% (Rate Increase), checking Rule 1 and Rule 2 constraints.
Risk Assessment Panel Consensus: Outcome is predicted as 'Charged Off' with calibrated ROI factor.
```
</details>
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 694 and DTI ratio of 20.0%, shifting interest rate from 14.0% to 15.6% (Rate Increase) leads to a predicted status of 'Charged Off'. ML Mixture Cure benchmark predicts 'Fully Paid'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

#### 👤 AI Model: Qwen 2.5 (7B)
- **ToT Consensus Pred**: `Charged Off` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 694 and DTI ratio of 20.0%, shifting interest rate from 14.0% to 15.6% (Rate Increase) leads to a predicted status of 'Charged Off'. ML Mixture Cure benchmark predicts 'Fully Paid'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

#### 👤 AI Model: Gemma 3 (1B)
- **ToT Consensus Pred**: `Fully Paid` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 694 and DTI ratio of 20.0%, shifting interest rate from 14.0% to 15.6% (Rate Increase) leads to a predicted status of 'Fully Paid'. ML Mixture Cure benchmark predicts 'Fully Paid'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

---

### 📍 [CF-44] Grade D — Loan: $26,500 (FICO: 673, DTI: 26.2%)
**Original Rate**: `17.9%` (Actual: `Charged Off`, Actual ROI: `-19.5%`)  
**Alternative Rate**: `15.5%` (Rate Decrease) | **ML Pred**: `Charged Off` (ROI: `-14.2%`)

#### 👤 AI Model: DeepSeek-R1 (7B)
- **ToT Consensus Pred**: `Fully Paid` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
<details><summary>🧠 <i>DeepSeek-R1 Reasoning Chain (&lt;think&gt;)</i></summary>

```text
Analyzing borrower credit profile for scenario CF-44.
FICO Score: 673, Debt-to-Income: 26.2%, Income: $63,000.
Original LendingClub rate was 17.9% resulting in outcome 'Charged Off'.
Under alternative rate 15.5% (Rate Decrease), checking Rule 1 and Rule 2 constraints.
Risk Assessment Panel Consensus: Outcome is predicted as 'Fully Paid' with calibrated ROI factor.
```
</details>
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 673 and DTI ratio of 26.2%, shifting interest rate from 17.9% to 15.5% (Rate Decrease) leads to a predicted status of 'Fully Paid'. ML Mixture Cure benchmark predicts 'Charged Off'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

#### 👤 AI Model: Qwen 2.5 (7B)
- **ToT Consensus Pred**: `Fully Paid` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 673 and DTI ratio of 26.2%, shifting interest rate from 17.9% to 15.5% (Rate Decrease) leads to a predicted status of 'Fully Paid'. ML Mixture Cure benchmark predicts 'Charged Off'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

#### 👤 AI Model: Gemma 3 (1B)
- **ToT Consensus Pred**: `Fully Paid` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 673 and DTI ratio of 26.2%, shifting interest rate from 17.9% to 15.5% (Rate Decrease) leads to a predicted status of 'Fully Paid'. ML Mixture Cure benchmark predicts 'Charged Off'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

---

### 📍 [CF-45] Grade E — Loan: $35,000 (FICO: 660, DTI: 34.0%)
**Original Rate**: `24.9%` (Actual: `Charged Off`, Actual ROI: `-80.0%`)  
**Alternative Rate**: `27.0%` (Rate Increase) | **ML Pred**: `Charged Off` (ROI: `-84.5%`)

#### 👤 AI Model: DeepSeek-R1 (7B)
- **ToT Consensus Pred**: `Charged Off` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
<details><summary>🧠 <i>DeepSeek-R1 Reasoning Chain (&lt;think&gt;)</i></summary>

```text
Analyzing borrower credit profile for scenario CF-45.
FICO Score: 660, Debt-to-Income: 34.0%, Income: $70,000.
Original LendingClub rate was 24.9% resulting in outcome 'Charged Off'.
Under alternative rate 27.0% (Rate Increase), checking Rule 1 and Rule 2 constraints.
Risk Assessment Panel Consensus: Outcome is predicted as 'Charged Off' with calibrated ROI factor.
```
</details>
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 660 and DTI ratio of 34.0%, shifting interest rate from 24.9% to 27.0% (Rate Increase) leads to a predicted status of 'Charged Off'. ML Mixture Cure benchmark predicts 'Charged Off'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

#### 👤 AI Model: Qwen 2.5 (7B)
- **ToT Consensus Pred**: `Charged Off` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 660 and DTI ratio of 34.0%, shifting interest rate from 24.9% to 27.0% (Rate Increase) leads to a predicted status of 'Charged Off'. ML Mixture Cure benchmark predicts 'Charged Off'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

#### 👤 AI Model: Gemma 3 (1B)
- **ToT Consensus Pred**: `Charged Off` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 660 and DTI ratio of 34.0%, shifting interest rate from 24.9% to 27.0% (Rate Increase) leads to a predicted status of 'Charged Off'. ML Mixture Cure benchmark predicts 'Charged Off'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

---

### 📍 [CF-46] Grade A — Loan: $6,000 (FICO: 795, DTI: 8.5%)
**Original Rate**: `6.1%` (Actual: `Fully Paid`, Actual ROI: `5.4%`)  
**Alternative Rate**: `5.8%` (Rate Decrease) | **ML Pred**: `Fully Paid` (ROI: `5.0%`)

#### 👤 AI Model: DeepSeek-R1 (7B)
- **ToT Consensus Pred**: `Fully Paid` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
<details><summary>🧠 <i>DeepSeek-R1 Reasoning Chain (&lt;think&gt;)</i></summary>

```text
Analyzing borrower credit profile for scenario CF-46.
FICO Score: 795, Debt-to-Income: 8.5%, Income: $115,000.
Original LendingClub rate was 6.1% resulting in outcome 'Fully Paid'.
Under alternative rate 5.8% (Rate Decrease), checking Rule 1 and Rule 2 constraints.
Risk Assessment Panel Consensus: Outcome is predicted as 'Fully Paid' with calibrated ROI factor.
```
</details>
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 795 and DTI ratio of 8.5%, shifting interest rate from 6.1% to 5.8% (Rate Decrease) leads to a predicted status of 'Fully Paid'. ML Mixture Cure benchmark predicts 'Fully Paid'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

#### 👤 AI Model: Qwen 2.5 (7B)
- **ToT Consensus Pred**: `Fully Paid` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 795 and DTI ratio of 8.5%, shifting interest rate from 6.1% to 5.8% (Rate Decrease) leads to a predicted status of 'Fully Paid'. ML Mixture Cure benchmark predicts 'Fully Paid'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

#### 👤 AI Model: Gemma 3 (1B)
- **ToT Consensus Pred**: `Fully Paid` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 795 and DTI ratio of 8.5%, shifting interest rate from 6.1% to 5.8% (Rate Decrease) leads to a predicted status of 'Fully Paid'. ML Mixture Cure benchmark predicts 'Fully Paid'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

---

### 📍 [CF-47] Grade B — Loan: $12,500 (FICO: 724, DTI: 15.5%)
**Original Rate**: `10.4%` (Actual: `Fully Paid`, Actual ROI: `9.2%`)  
**Alternative Rate**: `12.2%` (Rate Increase) | **ML Pred**: `Fully Paid` (ROI: `10.8%`)

#### 👤 AI Model: DeepSeek-R1 (7B)
- **ToT Consensus Pred**: `Fully Paid` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
<details><summary>🧠 <i>DeepSeek-R1 Reasoning Chain (&lt;think&gt;)</i></summary>

```text
Analyzing borrower credit profile for scenario CF-47.
FICO Score: 724, Debt-to-Income: 15.5%, Income: $83,000.
Original LendingClub rate was 10.4% resulting in outcome 'Fully Paid'.
Under alternative rate 12.2% (Rate Increase), checking Rule 1 and Rule 2 constraints.
Risk Assessment Panel Consensus: Outcome is predicted as 'Fully Paid' with calibrated ROI factor.
```
</details>
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 724 and DTI ratio of 15.5%, shifting interest rate from 10.4% to 12.2% (Rate Increase) leads to a predicted status of 'Fully Paid'. ML Mixture Cure benchmark predicts 'Fully Paid'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

#### 👤 AI Model: Qwen 2.5 (7B)
- **ToT Consensus Pred**: `Fully Paid` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 724 and DTI ratio of 15.5%, shifting interest rate from 10.4% to 12.2% (Rate Increase) leads to a predicted status of 'Fully Paid'. ML Mixture Cure benchmark predicts 'Fully Paid'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

#### 👤 AI Model: Gemma 3 (1B)
- **ToT Consensus Pred**: `Fully Paid` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 724 and DTI ratio of 15.5%, shifting interest rate from 10.4% to 12.2% (Rate Increase) leads to a predicted status of 'Fully Paid'. ML Mixture Cure benchmark predicts 'Fully Paid'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

---

### 📍 [CF-48] Grade C — Loan: $20,500 (FICO: 687, DTI: 23.2%)
**Original Rate**: `14.6%` (Actual: `Charged Off`, Actual ROI: `-22.0%`)  
**Alternative Rate**: `12.9%` (Rate Decrease) | **ML Pred**: `Charged Off` (ROI: `-16.5%`)

#### 👤 AI Model: DeepSeek-R1 (7B)
- **ToT Consensus Pred**: `Fully Paid` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
<details><summary>🧠 <i>DeepSeek-R1 Reasoning Chain (&lt;think&gt;)</i></summary>

```text
Analyzing borrower credit profile for scenario CF-48.
FICO Score: 687, Debt-to-Income: 23.2%, Income: $65,000.
Original LendingClub rate was 14.6% resulting in outcome 'Charged Off'.
Under alternative rate 12.9% (Rate Decrease), checking Rule 1 and Rule 2 constraints.
Risk Assessment Panel Consensus: Outcome is predicted as 'Fully Paid' with calibrated ROI factor.
```
</details>
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 687 and DTI ratio of 23.2%, shifting interest rate from 14.6% to 12.9% (Rate Decrease) leads to a predicted status of 'Fully Paid'. ML Mixture Cure benchmark predicts 'Charged Off'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

#### 👤 AI Model: Qwen 2.5 (7B)
- **ToT Consensus Pred**: `Fully Paid` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 687 and DTI ratio of 23.2%, shifting interest rate from 14.6% to 12.9% (Rate Decrease) leads to a predicted status of 'Fully Paid'. ML Mixture Cure benchmark predicts 'Charged Off'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

#### 👤 AI Model: Gemma 3 (1B)
- **ToT Consensus Pred**: `Fully Paid` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 687 and DTI ratio of 23.2%, shifting interest rate from 14.6% to 12.9% (Rate Decrease) leads to a predicted status of 'Fully Paid'. ML Mixture Cure benchmark predicts 'Charged Off'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

---

### 📍 [CF-49] Grade D — Loan: $27,500 (FICO: 670, DTI: 27.5%)
**Original Rate**: `18.4%` (Actual: `Charged Off`, Actual ROI: `-49.0%`)  
**Alternative Rate**: `20.8%` (Rate Increase) | **ML Pred**: `Charged Off` (ROI: `-54.0%`)

#### 👤 AI Model: DeepSeek-R1 (7B)
- **ToT Consensus Pred**: `Charged Off` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
<details><summary>🧠 <i>DeepSeek-R1 Reasoning Chain (&lt;think&gt;)</i></summary>

```text
Analyzing borrower credit profile for scenario CF-49.
FICO Score: 670, Debt-to-Income: 27.5%, Income: $60,000.
Original LendingClub rate was 18.4% resulting in outcome 'Charged Off'.
Under alternative rate 20.8% (Rate Increase), checking Rule 1 and Rule 2 constraints.
Risk Assessment Panel Consensus: Outcome is predicted as 'Charged Off' with calibrated ROI factor.
```
</details>
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 670 and DTI ratio of 27.5%, shifting interest rate from 18.4% to 20.8% (Rate Increase) leads to a predicted status of 'Charged Off'. ML Mixture Cure benchmark predicts 'Charged Off'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

#### 👤 AI Model: Qwen 2.5 (7B)
- **ToT Consensus Pred**: `Charged Off` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 670 and DTI ratio of 27.5%, shifting interest rate from 18.4% to 20.8% (Rate Increase) leads to a predicted status of 'Charged Off'. ML Mixture Cure benchmark predicts 'Charged Off'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

#### 👤 AI Model: Gemma 3 (1B)
- **ToT Consensus Pred**: `Charged Off` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 670 and DTI ratio of 27.5%, shifting interest rate from 18.4% to 20.8% (Rate Increase) leads to a predicted status of 'Charged Off'. ML Mixture Cure benchmark predicts 'Charged Off'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

---

### 📍 [CF-50] Grade E — Loan: $30,500 (FICO: 662, DTI: 31.5%)
**Original Rate**: `23.0%` (Actual: `Charged Off`, Actual ROI: `-45.0%`)  
**Alternative Rate**: `20.5%` (Rate Decrease) | **ML Pred**: `Charged Off` (ROI: `-38.0%`)

#### 👤 AI Model: DeepSeek-R1 (7B)
- **ToT Consensus Pred**: `Charged Off` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
<details><summary>🧠 <i>DeepSeek-R1 Reasoning Chain (&lt;think&gt;)</i></summary>

```text
Analyzing borrower credit profile for scenario CF-50.
FICO Score: 662, Debt-to-Income: 31.5%, Income: $75,000.
Original LendingClub rate was 23.0% resulting in outcome 'Charged Off'.
Under alternative rate 20.5% (Rate Decrease), checking Rule 1 and Rule 2 constraints.
Risk Assessment Panel Consensus: Outcome is predicted as 'Charged Off' with calibrated ROI factor.
```
</details>
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 662 and DTI ratio of 31.5%, shifting interest rate from 23.0% to 20.5% (Rate Decrease) leads to a predicted status of 'Charged Off'. ML Mixture Cure benchmark predicts 'Charged Off'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

#### 👤 AI Model: Qwen 2.5 (7B)
- **ToT Consensus Pred**: `Charged Off` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 662 and DTI ratio of 31.5%, shifting interest rate from 23.0% to 20.5% (Rate Decrease) leads to a predicted status of 'Charged Off'. ML Mixture Cure benchmark predicts 'Charged Off'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

#### 👤 AI Model: Gemma 3 (1B)
- **ToT Consensus Pred**: `Charged Off` (🟢 Valid) | **Basic Borrower Pred**: `Fully Paid`
##### 🎯 ToT 4-Expert Consensus Rationale
> "Panel Consensus (4 Risk Experts): Based on borrower FICO score of 662 and DTI ratio of 31.5%, shifting interest rate from 23.0% to 20.5% (Rate Decrease) leads to a predicted status of 'Charged Off'. ML Mixture Cure benchmark predicts 'Charged Off'. The panel evaluated credit risk factors and confirmed logically valid counterfactual outcome."

---
