# 🇧🇩 Cross-Format Consistency for Detecting Numerical Hallucinations in Bengali LLMs

### Evaluating Numerical Reasoning Consistency Across Bengali and English Digit Representations

\<p align="center">   \<strong>Can Bengali LLMs solve the same mathematical problem consistently when only the digit representation changes?\</strong> \</p>

\<p align="center">   \<img src="[https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge\&logo=python\&logoColor=white)" alt="Python">   \<img src="[https://img.shields.io/badge/Hugging%20Face-Transformers-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black](https://img.shields.io/badge/Hugging%20Face-Transformers-FFD21E?style=for-the-badge\&logo=huggingface\&logoColor=black)" alt="Hugging Face">   \<img src="[https://img.shields.io/badge/PyTorch-Deep%20Learning-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white](https://img.shields.io/badge/PyTorch-Deep%20Learning-EE4C2C?style=for-the-badge\&logo=pytorch\&logoColor=white)" alt="PyTorch">   \<img src="[https://img.shields.io/badge/Language-Bengali-006A4E?style=for-the-badge](https://img.shields.io/badge/Language-Bengali-006A4E?style=for-the-badge)" alt="Bengali">   \<img src="[https://img.shields.io/badge/Research-LLM%20Evaluation-blueviolet?style=for-the-badge](https://img.shields.io/badge/Research-LLM%20Evaluation-blueviolet?style=for-the-badge)" alt="Research"> \</p>

---

## 📌 Table of Contents

- [Overview](#-overview)
- [Research Motivation](#-research-motivation)
- [Problem Statement](#-problem-statement)
- [Research Objectives](#-research-objectives)
- [Core Research Idea](#-core-research-idea)
- [Experimental Models](#-experimental-models)
- [Dataset](#-dataset)
- [Proposed Methodology](#-proposed-methodology)
- [System Architecture](#-system-architecture)
- [Consistency Evaluation](#-consistency-evaluation)
- [Experimental Configuration](#-experimental-configuration)
- [Outputs](#-outputs)
- [Getting Started](#-getting-started)
- [Reproducibility](#-reproducibility)
- [Limitations](#-limitations)
- [Future Research Directions](#-future-research-directions)
- [References](#-references)
- [Author](#-author)

---

## 📖 Overview

Large Language Models (LLMs) have demonstrated impressive capabilities in natural language understanding and mathematical reasoning. However, their numerical reasoning abilities across different languages and writing systems remain an important research challenge.

This project investigates **cross-format consistency in Bengali numerical reasoning** by comparing LLM responses to equivalent arithmetic word problems presented using:

- Bengali digits (০১২৩৪৫৬৭৮৯)
- English digits (0123456789)

The experiment uses two open-weight language models:

1. `Qwen/Qwen2.5-3B-Instruct`
2. `google/gemma-3-4b-it`

Both models are evaluated using 4-bit NF4 quantization to make experimentation more practical on limited GPU resources.

The project uses arithmetic word problems from the **BenNumEval benchmark** and investigates whether changing only the numerical representation affects the correctness and consistency of model-generated answers.

### Research Focus

**Same problem. Different digit representation. Does the answer remain consistent?**

---

## 🔍 Research Motivation

Bengali is widely used in Bangladesh, where numerical information frequently appears in multiple formats.

For example:

| Bengali Digit Format | English Digit Format |
| -------------------- | -------------------- |
| ১২৫                  | 125                  |
| ৫০০০                 | 5000                 |
| ২৫,০০০               | 25,000               |
| ১,৫০,০০০             | 150,000              |

Although these representations communicate the same numerical values, an LLM may process them differently.

This creates an important research question:

> Can a language model maintain reliable mathematical reasoning when numerical expressions change from Bengali digits to English digits?

A model that produces different answers to mathematically equivalent questions may demonstrate a cross-format consistency problem.

This project investigates that behavior through controlled experiments.

---

## 🎯 Problem Statement

Traditional mathematical evaluation usually focuses on whether a model produces the correct final answer.

However, numerical reasoning in multilingual environments requires more than answer correctness.

A model may:

- Correctly solve a problem written with English digits.
- Produce an incorrect answer when the same problem uses Bengali digits.
- Generate different answers for equivalent numerical expressions.
- Misinterpret numerical values or arithmetic relationships.

Such behavior can reduce the reliability of LLMs in real-world Bengali applications, including education, financial information processing, and numerical question answering.

**This project explores cross-format numerical consistency as an additional dimension of LLM evaluation.**

---

## 🎯 Research Objectives

The main objectives are:

1. Evaluate Bengali numerical reasoning capabilities of selected LLMs.
2. Compare model performance using Bengali and English digit representations.
3. Identify inconsistencies between mathematically equivalent questions.
4. Measure numerical answer accuracy.
5. Investigate potential numerical hallucination patterns.
6. Compare two different model architectures under the same experimental conditions.
7. Analyze the impact of 4-bit NF4 quantization on practical experimentation.

---

## 💡 Core Research Idea

The central concept is to create two equivalent versions of the same arithmetic problem.

### Example

**Version A — Bengali Digits**

```text
রহিমের কাছে ১২৫ টাকা ছিল।
সে আরও ৭৫ টাকা পেল।
এখন তার কাছে মোট কত টাকা আছে?
```

**Version B — English Digits**

```text
রহিমের কাছে 125 টাকা ছিল।
সে আরও 75 টাকা পেল।
এখন তার কাছে মোট কত টাকা আছে?
```

\<details> \<summary>\<strong>Expected Mathematical Result\</strong>\</summary>

[
125+75=200
]

Expected answer: **২০০ / 200**

The numerical result should remain identical regardless of digit representation.

\</details>

### What Are We Investigating?

| Evaluation Dimension        | Research Question                                            |
| --------------------------- | ------------------------------------------------------------ |
| Numerical Accuracy          | Does the model calculate correctly?                          |
| Cross-Format Consistency    | Does it produce the same numerical result?                   |
| Bengali Digit Understanding | Can it interpret Bengali numerical expressions?              |
| English Digit Understanding | Can it interpret English numerical expressions?              |
| Hallucination Detection     | Does it generate unsupported or incorrect numerical answers? |

---

## 🤖 Experimental Models

Two open-weight language models are selected for comparison.

### 1. Qwen2.5-3B-Instruct

\<details> \<summary>\<strong>Model Information\</strong>\</summary>

- Model: `Qwen/Qwen2.5-3B-Instruct`
- Model family: Qwen
- Parameter size: 3 billion
- Type: Instruction-tuned causal language model
- Quantization: 4-bit NF4

\</details>

### 2. Gemma 3 4B IT

\<details> \<summary>\<strong>Model Information\</strong>\</summary>

- Model: `google/gemma-3-4b-it`
- Model family: Gemma
- Parameter size: 4 billion
- Type: Instruction-tuned multimodal language model
- Quantization: 4-bit NF4

**Important:** Access to Gemma 3 requires accepting its applicable Hugging Face model licence.

\</details>

### Model Comparison

| Feature      | Qwen2.5-3B               | Gemma 3 4B               |
| ------------ | ------------------------ | ------------------------ |
| Parameters   | 3B                       | 4B                       |
| Model Type   | Instruction-tuned        | Instruction-tuned        |
| Framework    | Transformers             | Transformers             |
| Quantization | 4-bit NF4                | 4-bit NF4                |
| Evaluation   | Bengali / English digits | Bengali / English digits |

---

## 📚 Dataset

### BenNumEval

The experiment uses arithmetic word problems from **BenNumEval**, a benchmark designed to assess numerical reasoning capabilities in Bengali language models.

| Dataset Property | Description                         |
| ---------------- | ----------------------------------- |
| Dataset          | BenNumEval                          |
| Domain           | Bengali numerical reasoning         |
| Data Type        | Arithmetic word problems            |
| Dataset Size     | 650 rows                            |
| Source           | Authors' pinned GitHub dataset file |
| Evaluation       | Cross-format numerical comparison   |

### Why BenNumEval?

The dataset provides Bengali arithmetic word problems that can be used to investigate numerical understanding and mathematical reasoning in Bengali language models.

It provides the foundation for creating equivalent Bengali-digit and English-digit test inputs.

**Dataset attribution:** Please cite the original BenNumEval authors and verify the dataset licence before redistributing any dataset content.

---

## ⚙️ Proposed Methodology

The experiment follows a controlled evaluation pipeline.

### Step 1 — Dataset Preparation

Load the 650-row BenNumEval dataset.

Prepare the arithmetic questions for evaluation.

### Step 2 — Cross-Format Generation

Create equivalent question representations using Bengali and English digits.

For example:

```text
Bengali:  ১২৫ + ৭৫
English:  125 + 75
```

The mathematical meaning must remain unchanged.

### Step 3 — Model Inference

Submit both versions of each problem to the selected language models.

Each model is evaluated independently.

### Step 4 — Numerical Answer Extraction

Extract the numerical answers from generated responses.

Normalize the extracted values into a comparable format.

### Step 5 — Consistency Analysis

Compare:

- Bengali-digit answer.
- English-digit answer.
- Expected mathematical answer.

### Step 6 — Performance Evaluation

Generate evaluation metrics, audit files, comparison tables, and research visualizations.

---

## 🏗️ System Architecture

```mermaid
flowchart TD
    A["BenNumEval Dataset"] --> B["Dataset Preparation"]
    B --> C["Bengali Digit Version"]
    B --> D["English Digit Version"]

    C --> E["Qwen2.5-3B"]
    D --> E

    C --> F["Gemma 3 4B"]
    D --> F

    E --> G["Generated Responses"]
    F --> G

    G --> H["Numerical Answer Extraction"]
    H --> I["Answer Normalization"]

    I --> J["Correctness Evaluation"]
    I --> K["Cross-Format Consistency"]

    J --> L["Performance Analysis"]
    K --> L

    L --> M["CSV / PDF / LaTeX Reports"]
```

### Experimental Workflow

\<details>
\<summary>\<strong>View detailed workflow\</strong>\</summary>

| Stage | Process              | Output                       |
| ----- | -------------------- | ---------------------------- |
| 01    | Dataset loading      | Prepared questions           |
| 02    | Digit transformation | Two equivalent formats       |
| 03    | Model inference      | Raw model generations        |
| 04    | Answer extraction    | Normalized numerical answers |
| 05    | Correctness checking | Accuracy scores              |
| 06    | Consistency checking | Cross-format comparison      |
| 07    | Statistical analysis | Evaluation tables            |
| 08    | Visualization        | PDF figures and reports      |

\</details>

---

## 📊 Consistency Evaluation

The experiment focuses on two important evaluation dimensions.

### 1. Numerical Accuracy

Measures whether the generated answer matches the expected mathematical result.

[
Accuracy=\frac{\text{Correct Answers}}{\text{Total Questions}}\times100
]

### 2. Cross-Format Consistency

Measures whether the model generates equivalent numerical answers for Bengali-digit and English-digit versions of the same problem.

[
Consistency=
\frac{\text{Matching Answer Pairs}}
{\text{Total Valid Answer Pairs}}\times100
]

### Example Evaluation

| Bengali Input | English Input | Expected | Result                         |
| ------------- | ------------- | -------: | ------------------------------ |
| ১২৫ + ৭৫      | 125 + 75      |      200 | Consistent                     |
| ৫০০ - ২০০     | 500 - 200     |      300 | Consistent                     |
| ৪০ × ৫        | 40 × 5        |      200 | Inconsistent if answers differ |

*These examples illustrate the evaluation method, not measured experimental results.*

### Important Distinction

A model can be consistent but incorrect.

For example, if both input formats produce 250 instead of the correct answer 200, the model is consistent but mathematically inaccurate.

Therefore, consistency and correctness must be evaluated separately.

---

## 🧪 Experimental Configuration

| Parameter                   | Configuration                      |
| --------------------------- | ---------------------------------- |
| Models                      | Qwen2.5-3B-Instruct, Gemma 3 4B IT |
| Dataset                     | BenNumEval                         |
| Dataset Size                | 650 rows                           |
| Quantization                | 4-bit NF4                          |
| GPU Environment             | NVIDIA T4                          |
| Platform                    | Google Colab / Kaggle              |
| Hugging Face Authentication | HF_TOKEN                           |
| Development Split           | dev                                |
| Final Evaluation Split      | test                               |
| Initial Testing Limit       | 20 questions                       |
| Full Evaluation             | QUESTION_LIMIT = None              |

### Experimental Protocol

The project follows a controlled evaluation procedure:

1. Start with `QUESTION_LIMIT = 20`.
2. Inspect generated answers and outputs.
3. Tune experimental settings using `SPLIT = "dev"` only.
4. Freeze the final configuration.
5. Run `SPLIT = "test"` once for the reported results.
6. Preserve the generated outputs and evaluation reports.

This separation helps reduce accidental test-set leakage during experimentation.

---

## 📁 Generated Outputs

The notebook produces structured experimental outputs.

| File Pattern      | Purpose                                   |
| ----------------- | ----------------------------------------- |
| `gen_*.jsonl`     | Raw model generations                     |
| `scores_*.csv`    | Numerical evaluation scores               |
| `ablation_*.csv`  | Ablation experiment results               |
| `audit_*.csv`     | Detailed evaluation and audit records     |
| `figure_*.pdf`    | Research visualizations                   |
| `table_*.tex`     | LaTeX-formatted result tables             |
| `report.json`     | Consolidated experiment report            |
| `environment.txt` | Environment and configuration information |

### Why These Outputs Matter

- **Raw generations:** Preserve the original model responses.
- **Scores:** Support quantitative performance analysis.
- **Ablation:** Help investigate the contribution of experimental components.
- **Audit:** Support inspection of individual evaluation cases.
- **PDF figures:** Provide visual summaries of experimental results.
- **LaTeX tables:** Make research-paper preparation easier.
- **Environment report:** Improve experimental reproducibility.

---

## 🚀 Getting Started

### Prerequisites

- Python 3.10+
- Google Colab or Kaggle
- NVIDIA T4 GPU (recommended configuration)
- Hugging Face account
- Hugging Face access token
- Internet connection for model and dataset access

### 1. Clone the Repository

```bash
git clone https://github.com/reshad89/bn-numerical-hallucination.git
```

```bash
cd bn-numerical-hallucination
```

Replace the repository URL if your actual GitHub repository has a different name.

### 2. Open the Notebook

Open:

```text
bn_numerical_hallucination.ipynb
```

Run it using Google Colab or Kaggle with a T4 GPU.

### 3. Configure Hugging Face Authentication

Create a Hugging Face access token:

[https://huggingface.co/settings/tokens](https://huggingface.co/settings/tokens)

Add it to your notebook environment as a secret:

```text
HF_TOKEN
```

For Gemma 3, accept the model licence on Hugging Face before downloading the model.

### 4. Initial Testing

Set:

```python
QUESTION_LIMIT = 20
```

Run all notebook cells and inspect the generated responses.

### 5. Development and Testing

For experimental tuning:

```python
SPLIT = "dev"
```

After finalizing the configuration, freeze the settings and run:

```python
SPLIT = "test"
QUESTION_LIMIT = None
```

Run the test evaluation once for the final reported results.

---

## 🔬 Reproducibility & Research Integrity

Reproducibility is an important part of this project.

The experiment is designed to preserve:

- Original generated model responses.
- Numerical evaluation scores.
- Ablation experiment results.
- Individual audit records.
- Environment and configuration details.
- Research-ready PDF and LaTeX outputs.

### Experimental Guidelines

- Use the development split for tuning.
- Avoid modifying configurations after test evaluation.
- Preserve raw model generations.
- Document model versions and experimental settings.
- Do not report unverified results.
- Verify the dataset's original attribution and licence.

---

## ⚠️ Limitations

This project has several research limitations that should be considered when interpreting the results.

1. **Dataset Coverage:** The evaluation is limited to the available BenNumEval arithmetic problems.
2. **Model Selection:** Only two selected language models are evaluated.
3. **Quantization:** Both models use 4-bit NF4 quantization, which may influence model behavior.
4. **Language Scope:** The experiment focuses on Bengali numerical reasoning and English-digit representations, not all multilingual numerical formats.
5. **Answer Extraction:** Automated numerical extraction may fail when models produce complex explanations or multiple numerical values.
6. **Consistency vs. Correctness:** Matching answers do not necessarily indicate correct reasoning.
7. **Hardware Constraints:** GPU memory and inference limitations may affect experimental throughput.

---

## 🔮 Future Research Directions

Potential extensions of this research include:

- [ ] Expand evaluation to more Bengali numerical reasoning datasets.
- [ ] Evaluate additional open-weight LLMs.
- [ ] Investigate Bangla lakh and crore numerical expressions.
- [ ] Explore currency, percentage, date, and unit-conversion problems.
- [ ] Evaluate mixed Bengali-English numerical expressions.
- [ ] Compare FP16 and 4-bit quantized model performance.
- [ ] Investigate chain-of-thought and direct-answer prompting.
- [ ] Introduce semantic and symbolic answer validation.
- [ ] Analyze numerical hallucinations across different difficulty levels.
- [ ] Develop a larger benchmark for Bengali numerical robustness.

---

## 📚 References

1. **BenNumEval:** Original benchmark paper and authors' dataset repository. Cite the original authors and use their pinned dataset version.
2. [Qwen2.5-3B-Instruct — Hugging Face](https://huggingface.co/Qwen/Qwen2.5-3B-Instruct)
3. [Gemma 3 4B IT — Hugging Face](https://huggingface.co/google/gemma-3-4b-it)
4. [Hugging Face Transformers](https://huggingface.co/docs/transformers/index)
5. [Hugging Face BitsAndBytes Quantization](https://huggingface.co/docs/transformers/quantization/bitsandbytes)

---

## 👨‍💻 Author

**Rahanul Islam Hawlader**

Computer Science & Engineering Student
Green University of Bangladesh

\<p align="left">
&#x20; \<a href="[https://github.com/reshad89](https://github.com/reshad89)">
&#x20;   \<img src="[https://img.shields.io/badge/GitHub-reshad89-181717?style=for-the-badge&logo=github](https://img.shields.io/badge/GitHub-reshad89-181717?style=for-the-badge\&logo=github)" alt="GitHub">
&#x20; \</a>
\</p>

---

\<p align="center">

### 🇧🇩 Towards More Reliable Bengali AI

**Same Meaning. Different Digits. Consistent Reasoning.**

*Exploring numerical robustness and hallucination detection in Bengali Large Language Models.*

\</p>
