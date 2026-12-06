# CSE475 Fall2026 Group 05

## Group details

| Student ID | Name | Main contribution |
|---|---|---|
| 2022-3-60-126 | Nafiz Ibna Mahobub | Data preparation, EDA, split, mBERT and XLM-R fine-tuning, evaluation, error analysis, notebook, repository, and report |

**Section:** 03  
**Assigned dataset:** Bangla and Banglish E-Commerce Reviews Dataset for Aspect-Based Sentiment Analysis  
**Task:** Aspect-conditioned sentiment classification (negative, neutral, positive)  
**Language:** Code-mixed (Bangla, Banglish, and mixed text)

## Kaggle notebook

[Public Kaggle notebook](https://www.kaggle.com/code/mdnafizmahobub/cse475-fall2026-group-05)

## Results

| Model | Test accuracy | Test macro-F1 | Test weighted-F1 |
|---|---:|---:|---:|
| mBERT (bert-base-multilingual-cased) | 90.95% | 78.41% | 90.45% |
| XLM-R (xlm-roberta-base) | 93.06% | 84.97% | 93.25% |

Both models exceed 70% on held-out test accuracy and macro-F1. XLM-R was selected as the approved second model for the code-mixed dataset.

## Repository contents

- notebooks/: executed notebook with saved outputs.
- report/: final PDF report.
- source/: place for the editable LaTeX or Word report source.
- results/metrics/: test summary, per-class metrics, and confusion matrices as CSV.
- results/plots/: plots exported from the executed notebook.
- requirements.txt: Python packages used by the notebook.

## Dataset source

Mendeley Data, Bangla and Banglish E-Commerce Reviews Dataset for Aspect-Based Sentiment Analysis, DOI: [10.17632/n4n5y34p3s.1](https://doi.org/10.17632/n4n5y34p3s.1).
