# DGA Domain Detection with AI

Part B practical for *Artificial Intelligence in Cyber Security (2200)*.
It compares a **Random Forest** (lexical features) with a **character-level CNN+LSTM** for detecting botnet DGA domains.

## Run

Open `DGA_Detection.ipynb` in Google Colab, then click **Runtime → Run all** (about 10–15 minutes). The data downloads automatically.

## Data

- DGA domains: [baderj/domain_generation_algorithms](https://github.com/baderj/domain_generation_algorithms) (commit `0faef45`)
- Benign domains: [CrUX top 1M websites, October 2026](https://github.com/zakird/crux-top-lists)
- Word list: [google-10000-english](https://github.com/first20hours/google-10000-english)

## Results (test set)

| | Random Forest | CNN+LSTM |
|---|---|---|
| Accuracy | 92.11% | 92.61% |
| Recall | 88.71% | 89.32% |
| False positive rate | 5.30% | 4.87% |
| ROC AUC | 0.978 | 0.980 |

## Files

- `DGA_Detection.ipynb`: code and outputs
- `data/`: generated dataset
- `figures/`: charts and system diagram
- `results/`: metrics (CSV/JSON)
