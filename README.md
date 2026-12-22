# 🎬 RNN for Sentiment Analysis

A Deep Learning project that uses a Recurrent Neural Network (RNN) built with PyTorch to classify IMDB movie reviews into Positive and Negative sentiments.

## 📌 Project Overview

Sentiment Analysis is a Natural Language Processing (NLP) technique used to identify the emotional tone of text.

In this project, I implemented a Vanilla Recurrent Neural Network (RNN) to perform binary sentiment classification on movie reviews from the IMDB dataset.

The model processes text reviews through preprocessing, TF-IDF feature extraction and an RNN-based classification architecture to predict whether a review is positive or negative.

## 🎯 Objectives

- Understand the fundamentals of Recurrent Neural Networks.
- Perform text preprocessing and cleaning.
- Convert textual reviews into numerical features using TF-IDF.
- Implement an RNN using PyTorch.
- Train and evaluate a binary sentiment classification model.

## 🗂️ Dataset

**IMDB Movie Reviews Dataset**

- Total reviews: 50,000
- Positive reviews: Positive sentiment
- Negative reviews: Negative sentiment
- Features: Review text and sentiment label.
- Training data: 80% (40,000 reviews)
- Testing data: 20% (10,000 reviews)

Dataset file expected: `IMDB Dataset.csv`

## 🛠️ Technologies & Libraries Used

- Python
- PyTorch
- Pandas
- NumPy
- Scikit-learn
- NLTK
- Regular Expressions (re)
- Jupyter Notebook

## ⚙️ Project Workflow

### 1. Data Loading and Exploration
- Loaded the IMDB dataset using Pandas.
- Examined dataset dimensions and sample reviews.
- Checked for missing values.
- Removed duplicate records.

### 2. Text Preprocessing

Applied the following preprocessing techniques:

- Lowercase conversion
- URL removal
- Punctuation removal
- HTML tag removal
- Stopword removal
- Stemming using Porter Stemmer

### 3. Label Encoding

Converted sentiment labels into numerical values using Scikit-learn's LabelEncoder.

- Negative: 0
- Positive: 1

### 4. Text Vectorization

Used TF-IDF (Term Frequency–Inverse Document Frequency) to transform text reviews into numerical feature vectors.

- Maximum features: 5,000

### 5. Dataset Splitting

Split the dataset into training and testing sets using an 80:20 ratio.

### 6. RNN Model Architecture

Implemented a Vanilla RNN using PyTorch.

**Architecture:**

- Input Layer: 5,000 features
- RNN Hidden Layer: 128 hidden units
- Number of RNN Layers: 1
- Fully Connected Layer: 1 output neuron
- Activation: Sigmoid
- Loss Function: Binary Cross Entropy (BCELoss)
- Optimizer: Adam

### 7. Model Training

- Epochs: 10
- Batch Size: 64
- Optimizer: Adam
- Loss Function: BCELoss

The model learns to classify reviews into positive and negative sentiment categories.

### 8. Model Evaluation

Evaluated the trained model on the test dataset using classification accuracy.



⭐ If you find this project useful, consider giving it a star!

## 📊 Results

| Metric | Result |
|---|---:|
| Dataset Size | 50,000 |
| Training Samples | 40,000 |
| Testing Samples | 10,000 |
| TF-IDF Features | 5,000 |
| Epochs | 10 |
| Hidden Units | 128 |
| Test Accuracy | **85.05%** |

## 🚀 Installation and Execution

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/RNN-Sentiment-Analysis.git
```

### 2. Navigate to the project directory

```bash
cd RNN-Sentiment-Analysis
```

### 3. Install dependencies

```bash
pip install pandas numpy scikit-learn nltk torch torchvision torchaudio jupyter
```

### 4. Add the dataset

Place `IMDB Dataset.csv` in the project directory.

### 5. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open `RNN_for_sentimentanalysis.ipynb` and execute the cells.

## 📁 Project Structure

```text
RNN-Sentiment-Analysis/
│
├── RNN_for_sentimentanalysis.ipynb
├── IMDB Dataset.csv
├── requirements.txt
└── README.md
```

## 📚 Concepts Learned

- Natural Language Processing (NLP)
- Text preprocessing
- TF-IDF Vectorization
- Label Encoding
- Recurrent Neural Networks
- Forward Propagation
- Backpropagation Through Time (BPTT)
- Binary Classification
- Model Training and Evaluation
- PyTorch and GPU Computing

## 🔮 Future Improvements

- Experiment with LSTM and GRU architectures.
- Implement word embeddings using Word2Vec or GloVe.
- Use sequence-based tokenization instead of TF-IDF features.
- Evaluate precision, recall and F1-score.
- Experiment with dropout and hyperparameter tuning.
- Compare RNN, LSTM and GRU performance.

## 👨‍💻 Author

**Uday**

Information Technology Engineering Student | Interested in Deep Learning, Machine Learning and AI.

---
