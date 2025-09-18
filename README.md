# 🛡 Phishing Detection System (Deep Learning with CNN)

This project implements a *Convolutional Neural Network (CNN)* in TensorFlow/Keras to detect *phishing messages* in emails/SMS.  
It uses natural language processing (NLP) techniques to classify text as *legitimate* or *phishing*.

---

## 🚀 Features
- Preprocess text using *Tokenizer* and *Padding*
- Word embedding layer for text representation
- Convolutional Neural Network (CNN) for classification
- Binary output (0 = legitimate, 1 = phishing)
- Plots training/validation loss & accuracy

---

## 📂 Dataset
- Dataset: spam.csv or phishing-labelled dataset  
- Common sources:
  - [UCI SMS Spam Collection](https://archive.ics.uci.edu/dataset/228/sms%2Bspam%2Bcollection)  
  - [Kaggle: SMS Spam Collection Dataset](https://www.kaggle.com/datasets/uciml/sms-spam-collection-dataset)  

Place the dataset file (spam.csv or similar phishing dataset) in your project root.

---

## ⚙ Installation
Clone the repository and install dependencies:
```bash
git clone https://github.com/your-username/phishing-detection.git
cd phishing-detection
pip install -r requirements.txt

Usage

Run the notebook in Jupyter/Colab:

jupyter notebook "Phishing Detection System.ipynb"

Or execute as Python script:

python phishing_detection.py 
