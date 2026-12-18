# 🚨 CrisisLens – Intelligent Emergency Message Understanding System

**Turning crisis-related messages into meaningful humanitarian insights.**

CrisisLens is an NLP-based system designed to analyze crisis-related social media messages, identify potentially important emergency information, and classify humanitarian needs using Machine Learning and Natural Language Processing techniques.

The system follows a **two-stage classification approach** to filter irrelevant messages and identify the type of humanitarian information being shared. It also uses confidence-based predictions and cosine similarity to support more meaningful message analysis.

## 🎯 Project Objectives

- Identify relevant crisis-related messages from social media.
- Filter out unrelated or irrelevant content.
- Classify humanitarian messages into meaningful categories.
- Highlight potentially actionable emergency information.
- Identify similar messages using cosine similarity.
- Flag uncertain predictions for human verification.

## Key Features

- **Two-Stage Classification:** Separates crisis relevance detection from humanitarian category classification.
- **TF-IDF Feature Extraction:** Converts text into numerical features using word-level and character-level representations.
- **Machine Learning:** Uses calibrated Linear Support Vector Machine (Linear SVM) models for classification.
- **Cosine Similarity:** Finds similar or near-duplicate messages.
- **Confidence-Based Predictions:** Routes uncertain messages to an Unverified category instead of making unreliable predictions.
- **Interactive Web Interface:** Provides an easy-to-use interface built with Gradio.

## ⚙️ How It Works

CrisisLens processes messages through two main stages:

1. **Stage 1 – Crisis Relevance Detection:** Classifies messages as On-topic or Off-topic to identify whether they are related to a crisis.
2. **Stage 2 – Humanitarian Classification:** Classifies relevant messages into one of the 10 humanitarian categories available in the HumAID dataset.

Based on classification results and confidence thresholds, the system produces one of three final outcomes:

- **Emergency:** A potentially actionable crisis-related message.
- **Not Emergency:** An irrelevant or informational message that does not meet the system's emergency criteria.
- **Unverified:** A message requiring further human verification due to insufficient confidence or information.

## Datasets

This project uses two publicly available datasets:

| Dataset | Purpose |
|---|---|
| CrisisLexT6 | Crisis-related and unrelated message classification |
| HumAID | Humanitarian information classification |

Both datasets are used for their respective classification stages.

## Model Performance

The selected models were evaluated on separate test datasets.

| Evaluation | Accuracy | Macro F1-Score |
|---|---:|---:|
| Stage 1 – Crisis Relevance | 95.18% | 95.18% |
| Stage 2 – Humanitarian Classification | 74.87% | 71.43% |

*Performance reflects the evaluated test datasets and does not guarantee accuracy on real-world emergency messages.*

## Technologies Used

- Python
- Google Colab / Jupyter Notebook
- Pandas and NumPy
- Scikit-learn
- Natural Language Processing (NLP)
- TF-IDF Vectorization
- Linear Support Vector Machine (Linear SVM)
- Cosine Similarity
- Gradio
- Matplotlib

## Author

**Eesha Aousaf**  
Natural Language Processing Project  

---
⭐ **CrisisLens – Making crisis information easier to understand, classify, and act upon.**

*Disclaimer: This project is developed for academic and educational purposes. Its predictions should not be treated as verified emergency reports.*
