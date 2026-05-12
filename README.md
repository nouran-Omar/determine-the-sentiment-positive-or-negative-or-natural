# Sentiment Analysis using TextBlob

This repository contains a Python-based sentiment analysis tool that evaluates text files and determines whether their sentiment is **Positive**, **Negative**, or **Neutral**. It utilizes the `TextBlob` library for Natural Language Processing (NLP).

## 🚀 Features

- Analyzes large text files to determine overall sentiment.
- Fine-tuned polarity scoring (Thresholds adjusted for extremely neutral phrasing).
- Designed for both local execution and **Google Colab**.
- Supports batch processing of multiple text files.

## 📂 Project Structure

- `determine_the_sentiment.ipynb`: A Jupyter Notebook ready for Google Colab, featuring an interactive file upload widget.
- `positive.txt`, `negative.txt`, `neutral.txt`: Sample text files containing varied sentiments for testing.

## 🛠️ Installation

If you are running this locally, you need to install the required dependency:

```bash
pip install textblob
```

_Note: If you are running this on Google Colab, `textblob` is pre-installed._

## 💻 Usage

### Option 1: Running on Google Colab (Recommended)

1. Open the `determine_the_sentiment.ipynb` file in [Google Colab](https://colab.research.google.com/).
2. Run the first cell to install dependencies (if necessary).
3. Run the analysis cell. It will prompt you to upload test files.
4. Select `positive.txt`, `negative.txt`, and `neutral.txt`.
5. The notebook will process the text and display the sentiment score and final result for each file.

### Option 2: Running Locally (Python Script)

You can write a simple Python script to use the underlying logic:

```python
from textblob import TextBlob

with open('positive.txt', 'r', encoding='utf-8') as f:
    text = f.read()

blob = TextBlob(text)
score = blob.sentiment.polarity

print(f"Polarity Score: {score}")
```

## 📊 How the Scoring Works

The `TextBlob` polarity score ranges from `-1.0` (Highly Negative) to `1.0` (Highly Positive). To ensure maximum accuracy and avoid false positives on highly neutral text, the threshold logic is defined as:

- **Positive:** Score > `0.1`
- **Negative:** Score < `-0.1`
- **Neutral:** `-0.1` <= Score <= `0.1`
