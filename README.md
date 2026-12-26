# Cross-Format Consistency for Detecting Numerical Hallucinations in Bengali LLMs

Code for comparing model answers to the same arithmetic word problem written with Bengali and with English digits.

## Data
Arithmetic word problems from BenNumEval (650 rows in the authors' pinned GitHub file). Cite the dataset authors and check their licence before redistributing any of it.

## Models
`Qwen/Qwen2.5-3B-Instruct` and `google/gemma-3-4b-it`, 4-bit NF4. Gemma requires accepting its licence on Hugging Face.

## Running
1. Open `bn_numerical_hallucination.ipynb` on Colab or Kaggle with a T4 GPU.
2. Add an `HF_TOKEN` secret.
3. Run all cells with `QUESTION_LIMIT = 20`, inspect the outputs, then set it to `None`.
4. Tune only with `SPLIT = "dev"`. Then freeze the settings and run `SPLIT = "test"` once for the reported results.

## Outputs
`gen_*.jsonl` (raw generations), `scores_*.csv`, `ablation_*.csv`, `audit_*.csv`, `figure_*.pdf`, `table_*.tex`, `report.json`, `environment.txt`.
