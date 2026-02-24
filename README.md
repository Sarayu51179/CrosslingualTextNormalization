# Cross-Lingual Text Normalization (Hinglish → English)

## 📌 Project Overview

This project focuses on **cross-lingual text normalization and translation** for code-mixed Hinglish (Hindi-English) text.

The pipeline:
1. Downloads a Hinglish cyberbullying dataset from Kaggle.
2. Cleans and normalizes noisy code-mixed text.
3. Translates Hindi components into English using a pretrained Transformer model.
4. Produces clean, normalized English output.

This is useful for:
- NLP preprocessing pipelines
- Sentiment analysis
- Cyberbullying detection
- Social media text normalization
- Cross-lingual NLP research

---

## 📂 Dataset

**Dataset Used:**  
Hinglish Cyberbullying Dataset (25,000 samples)

Source: Kaggle  
Dataset contains code-mixed Hindi-English social media text.

---

## 🧠 Methodology

### Step 1 — Dataset Download
- Kaggle API is used to download the dataset.
- ZIP file is extracted locally.

### Step 2 — Text Column Detection
- Automatically identifies the text column.
- Handles flexible column naming.

### Step 3 — Text Normalization
Preprocessing includes:
- Lowercasing
- URL removal
- Mention removal (@user)
- Hashtag cleaning
- Removing repeated punctuation
- Keeping:
  - English letters
  - Devanagari script
  - Numbers
- Basic tokenization (NLTK)

### Step 4 — Translation (Hindi → English)

Model used:
Helsinki-NLP/opus-mt-hi-en


Using:
- HuggingFace Transformers
- MarianMTModel
- MarianTokenizer
- Pipeline API

The model:
- Translates Hindi words to English
- Keeps English words unchanged
- Produces clean English text

### Step 5 — Post-processing
- Removes extra spaces
- Cleans formatting issues

---

## 🛠️ Tech Stack

- Python 3.10+
- Transformers (HuggingFace)
- MarianMT
- NLTK
- Pandas
- Datasets
- TQDM
- Kaggle API

📊 Output

The final DataFrame contains:

Column	Description
code_mixed	Original Hinglish text
clean	Normalized text
translated	English translated output

🚀 Applications

Cyberbullying detection

Sentiment analysis

Social media analytics

Code-mixed NLP research

Multilingual preprocessing pipelines


Future Improvements

Add language detection before translation

Train custom Hinglish normalization model

Add evaluation metrics (BLEU / ROUGE)

Deploy as API

Build web demo

👩‍💻 Author

Sarayu
B.Tech Student — AI & Deep Learning Enthusiast