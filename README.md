# Multilingual Sentiment NLP Pipeline

This repository contains a Natural Language Processing (NLP) pipeline for multilingual sentiment analysis. It explores the dataset through Exploratory Data Analysis (EDA) and implements a Transformer-based model for sentiment classification.

## Project Structure

The project is organized into notebooks and data folders:

- **`notebooks/`**:
    - `01_eda_baseline.ipynb`: Performs Exploratory Data Analysis (EDA) on the dataset. It includes data cleaning, visualization of label distributions, and basic text statistics.
    - `02_transformer_multilingual.ipynb`: Implements a deep learning model using the `cardiffnlp/twitter-xlm-roberta-base-sentiment` transformer. It handles tokenization, dataset preparation, and model fine-tuning using the Hugging Face `transformers` library.
- **`data/`**: Directory for storing the raw and processed datasets.
- **`models/`**: Directory for saving trained model artifacts.
- **`requirements.txt`**: List of Python dependencies required to run the project.

## Installation

1.  Clone the repository:
    ```bash
    git clone https://github.com/sakib00799/mulilingual-sentiment-nlp-pipeline.git
    cd mulilingual-sentiment-nlp-pipeline
    ```

2.  Create and activate a virtual environment (optional but recommended):
    ```bash
    python -m venv .venv
    # Windows
    .venv\Scripts\activate
    # Linux/Mac
    source .venv/bin/activate
    ```

3.  Install dependencies:
    ```bash
    pip install -r requirements.txt
    ```

## Usage

You can run the interactive notebooks using Jupyter Lab or Jupyter Notebook:

```bash
jupyter lab
```

Navigate to the `notebooks/` directory and open `01_eda_baseline.ipynb` to see the data analysis or `02_transformer_multilingual.ipynb` to train/evaluate the model.

## Model Details

This project utilizes the **XLM-RoBERTa** model (`cardiffnlp/twitter-xlm-roberta-base-sentiment`), which is fine-tuned for multilingual sentiment analysis.