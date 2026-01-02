# Employee Sentiment Analysis - LLM Assessment

## 📋 Project Overview
This project serves as a comprehensive solution for analyzing employee sentiment using **Large Language Models (LLMs)**. It moves beyond simple keyword matching to understanding context and nuance in employee communications. The pipeline covers data cleaning, EDA, sentiment scoring with DistilBERT, ranking employees by sentiment, identifying flight risks, and predicting future sentiment trends.

## 🚀 How to Run

### Prerequisites
- Python 3.8+
- Jupyter Notebook or JupyterLab

### Installation
1.  **Clone the repository:**
    ```bash
    git clone https://github.com/ramdev2025/ramdevcalope-llm_assessment.git
    ```

2.  **Install Dependencies:**
    Use the provided `requirements.txt` to install all necessary Python packages.
    ```bash
    pip install -r requirements.txt
    ```

3.  **Launch the Notebook:**
    ```bash
    jupyter notebook ESA_ramdev.ipynb
    ```
    Execute the cells sequentially to run the full analysis pipeline.

## 🔬 Process & Methodology

The project is structured into 6 key tasks:

### 1. Sentiment Labeling (LLM-Based)
-   **Model:** Utilized the `distilbert-base-uncased-finetuned-sst-2-english` model from Hugging Face for state-of-the-art sentiment classification.
-   **Method:** Applied a confidence-based threshold (0.75) to classify messages as **Positive**, **Negative**, or **Neutral**.

### 2. Exploratory Data Analysis (EDA)
-   Analyzed sentiment distribution.
-   Visualized monthly sentiment trends.
-   Identified top senders and common words using Word Clouds and Bar Charts.

### 3. Employee Score Calculation
-   **Logic:** Aggregated sentiment scores monthly for each employee.
-   **Scoring:** Positive (+1), Negative (-1), Neutral (0).

### 4. Employee Ranking
-   Generated monthly leaderboards identifying the **Top 3 Positive** and **Top 3 Negative** employees based on their aggregated scores.

### 5. Flight Risk Identification
-   **Criteria:** Employees with **4 or more** negative interactions within any rolling **30-day window**.
-   **Goal:** To proactively identify employees who might be disengaged or dissatisfied.

### 6. Predictive Modeling
-   **Model:** Linear Regression.
-   **Features:** Message frequency, average message length, and total word count.
-   **Target:** `Monthly_Sentiment_Score`.
-   **Outcome:** A model to predict future sentiment trends based on communication patterns.

## 📁 Project Structure
```
├── ESA_ramdev.ipynb          # Main Jupyter Notebook
├── README.md                 # Project Documentation
├── requirements.txt          # Python Dependencies
├── data/
│   ├── test(in).csv          # Raw Data
│   ├── test_clean.csv        # Processed Data
```

## 🛠️ Tech Stack
-   **Python**: Core programming language.
-   **Pandas/NumPy**: Data manipulation and aggregation.
-   **Matplotlib/Seaborn**: Visualization.
-   **Hugging Face Transformers**: LLM integration.
-   **Scikit-Learn**: Predictive modeling.

---
*Created by Ramdev Calope for Springer Capital LLM Assessment.*
