# 🚫 YouTube Spam Comment Detection Using Transformer-Based Deep Learning

## 📌 Overview

This project presents an advanced **YouTube Spam Comment Detection System** that leverages **Transformer-based Natural Language Processing (NLP)** models to automatically classify comments as **Spam** or **Non-Spam**. The system compares multiple state-of-the-art transformer architectures and introduces an ensemble learning approach to improve classification stability and accuracy.

By combining text preprocessing, SMOTE-based class balancing, transformer fine-tuning, and ensemble prediction, the project delivers a highly accurate and scalable solution for automated content moderation on YouTube.

---

# 🎯 Problem Statement

Spam comments reduce the quality of online discussions, spread malicious links, and negatively impact user experience. Traditional machine learning methods often struggle to understand contextual meaning and semantic relationships in text.

This project aims to build an intelligent spam detection system capable of accurately identifying spam comments using modern transformer-based deep learning models.

---

# 💡 Proposed Solution

The proposed system follows a complete NLP pipeline:

- Merge multiple YouTube spam datasets
- Perform text preprocessing
- Balance the dataset using SMOTE
- Fine-tune multiple transformer models
- Compare model performance
- Build an ensemble using the top-performing models
- Predict whether a comment is Spam or Not Spam

---

# ✨ Key Features

- Automatic Spam Detection
- Transformer-Based NLP Models
- Multi-Model Performance Comparison
- Ensemble Learning
- SMOTE-Based Dataset Balancing
- TF-IDF Feature Engineering
- Advanced Text Preprocessing
- High Classification Accuracy
- Scalable Deep Learning Pipeline

---

# 🏗️ Project Workflow

```text
YouTube Comments
        │
        ▼
Data Collection
        │
        ▼
Text Cleaning
(Remove URLs, Stopwords,
Punctuation, Lowercase)
        │
        ▼
TF-IDF Feature Extraction
        │
        ▼
SMOTE Oversampling
        │
        ▼
Transformer Tokenization
        │
        ▼
Model Training
 ├── DeBERTa
 ├── RoBERTa
 ├── DistilBERT
 └── ModernBERT
        │
        ▼
Model Comparison
        │
        ▼
Top-3 Ensemble
        │
        ▼
Spam / Not Spam Prediction
```

---

# 🤖 Transformer Models

The project evaluates multiple transformer architectures:

- DeBERTa
- RoBERTa
- DistilBERT
- ModernBERT

An ensemble model combines the predictions of the top-performing transformers to improve robustness and prediction consistency.

---

# 📊 Dataset

**Dataset:** YouTube Spam Collection Dataset (UCI Machine Learning Repository)

### Dataset Statistics

- Total Comments: **1,956**
- Balanced Dataset (After SMOTE): **2,010**
- Original Features: **5**

### Features

- Comment ID
- Author
- Date
- Comment Text
- Target Label

Target Classes:

- **1 → Spam**
- **0 → Not Spam**

---

# ⚙️ Technologies Used

### Programming Language

- Python

### Deep Learning

- Hugging Face Transformers
- PyTorch

### NLP

- TF-IDF Vectorization
- Tokenization
- Stopword Removal
- Lemmatization

### Machine Learning

- SMOTE (Imbalanced-Learn)

### Libraries

- Scikit-learn
- Pandas
- NumPy
- Matplotlib
- Seaborn

### Development Environment

- Google Colab
- Jupyter Notebook

---

# 📈 Model Performance

| Model | Accuracy | F1 Score |
|--------|----------|----------|
| **DeBERTa** | **95.66%** | **95.70%** |
| RoBERTa | 95.41% | 95.45% |
| DistilBERT | 94.90% | 94.92% |
| ModernBERT | 94.64% | 94.66% |
| Ensemble Model | 95.15% | 95.19% |

### Best Model

🏆 **DeBERTa** achieved the highest overall performance with **95.66% accuracy** and **95.70% F1 Score**, demonstrating superior contextual understanding and semantic representation.

---

# 📌 Experimental Analysis

The project evaluated models under two different scenarios:

### Before SMOTE

- Dataset contained class imbalance
- Lower overall performance
- Reduced model stability

### After SMOTE

- Balanced dataset
- Improved accuracy
- Better F1 scores
- More consistent predictions across all transformer models

---

# 📂 Project Structure

```text
YouTube-Spam-Detection/
│
├── dataset/
├── notebooks/
├── preprocessing/
├── models/
├── tokenizer/
├── results/
├── train.py
├── predict.py
├── requirements.txt
└── README.md
```

---

# 🚀 Future Improvements

- Real-time YouTube API integration
- Multilingual spam detection
- Explainable AI (SHAP/LIME)
- Deployment using FastAPI or Flask
- Cloud deployment on AWS or Azure
- Support for multiple social media platforms
- Continual learning for evolving spam patterns

---

# 🎯 Skills Demonstrated

- Natural Language Processing (NLP)
- Deep Learning
- Transformer Models
- Text Classification
- Ensemble Learning
- Data Preprocessing
- Feature Engineering
- Imbalanced Data Handling (SMOTE)
- Model Evaluation
- Python
- PyTorch
- Hugging Face Transformers

---

# 👩‍💻 Developed By

**Shamini G**

B.Tech – Information Technology  
Vellore Institute of Technology (VIT), Vellore

---

# ⭐ Conclusion

This project demonstrates the effectiveness of transformer-based deep learning models for YouTube spam detection. By combining comprehensive text preprocessing, SMOTE-based class balancing, multiple transformer architectures, and ensemble learning, the system achieved **95.66% accuracy** with the DeBERTa model. The solution highlights the practical application of modern NLP techniques for automated content moderation and can be extended to support multilingual spam detection and real-time deployment.
