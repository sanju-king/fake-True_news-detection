# Fake News Detection

Classify news articles as **fake** or **real** from their text.

## Data
| File | Rows | Columns |
|------|------|---------|
| `fake.csv` | 23,481 | title, text, subject, date |
| `true.csv` | 21,417 | title, text, subject, date |

## Approach
Text cleaning (lowercase, remove punctuation and links) → TF-IDF features → compare
Logistic Regression, Decision Tree, Gradient Boosting, and Random Forest.
Results (accuracy, classification reports) are inside the notebook.

## Run
```bash
pip install -r requirements.txt
jupyter notebook fake-news-detection.ipynb
```
The notebook reads `fake.csv` and `true.csv` from this folder.
