# AI Customer Feedback Evaluation

## Project Overview
A Python-based AI application that analyses customer feedback using OpenAI's GPT model. It classifies customer sentiment and feedback categories, generates structured JSON responses, and evaluates classification performance.

## Objectives
- Analyse customer feedback using an LLM.
- Classify sentiment as Positive, Negative or Neutral.
- Categorise feedback into Delivery, Payment, Product Quality or Refund.
- Generate structured JSON responses.
- Evaluate AI predictions against expected labels.
- Measure performance using Accuracy, Precision, Recall and F1-score.

## Technologies Used
- Python
- Pandas
- OpenAI API
- JSON
- Scikit-learn
- Jupyter Notebook

## Project Structure
- `data/` – Customer feedback dataset.
- `notebooks/` – Project development and analysis.
- `results/` – AI predictions and evaluation metrics.
- `src/` – Application source code.

## Evaluation Results
Initial evaluation on 8 customer feedback records:

| Metric | Sentiment | Category |
|---|---:|---:|
| Accuracy | 100% | 100% |
| Precision | 100% | 100% |
| Recall | 100% | 100% |
| F1-score | 100% | 100% |

Note: These results are based on a small sample dataset and do not establish real-world model performance.

## How It Works
1. Load customer feedback using Pandas.
2. Send feedback to the OpenAI API.
3. Classify sentiment and category using an LLM.
4. Receive structured JSON responses.
5. Compare AI predictions against expected labels.
6. Calculate evaluation metrics.
7. Save predictions and evaluation reports.

## Author
Developed as a practical Python and AI application project.