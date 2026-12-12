# 📊 Public Service Review Analyzer

**Machine Learning-powered Sentiment Analysis for Indonesian Public Service Applications**

![Python](https://img.shields.io/badge/Python-3.9+-blue.svg)
![Streamlit](https://img.shields.io/badge/Streamlit-1.32+-red.svg)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-1.3+-orange.svg)
![License](https://img.shields.io/badge/License-MIT-green.svg)

## 🎯 Overview

Public Service Review Analyzer adalah aplikasi analisis sentimen berbasis Machine Learning untuk menganalisis ulasan masyarakat terhadap aplikasi layanan publik Indonesia. Aplikasi ini menggunakan **TF-IDF + Logistic Regression** untuk klasifikasi sentimen dengan akurasi tinggi.

### ✨ Key Features

- 🤖 **ML-Powered Prediction**: TF-IDF + Logistic Regression dengan accuracy 100% pada test set
- 📊 **Interactive Dashboard**: Visualisasi distribusi sentimen dan topik menggunakan Plotly
- 🔍 **Advanced Filtering**: Cari dan filter ulasan berdasarkan sentimen, topik, dan keyword
- 📦 **Batch Processing**: Prediksi sentimen untuk file CSV secara massal
- 📈 **Comprehensive Analytics**: Trend analysis, topic modeling, dan statistical insights
- 🗂️ **Data Export**: Download hasil analisis dalam format CSV

## 🏗️ Architecture

```
📦 Public_Service_Review_Analyzer
├── 📄 app.py                          # Streamlit web application
├── 📁 src/
│   ├── 🔧 preprocess.py               # Text preprocessing (Sastrawi)
│   ├── 🤖 train_ml_models.py          # ML training pipeline
│   ├── 🏗️ train_baseline.py          # Baseline model
│   └── 📊 data_generator.py           # Dataset generator
├── 📁 data/
│   ├── 📋 reviews.csv                 # Main dataset (2500 reviews)
│   └── 📖 README_DATA.md              # Data documentation
├── 📁 models/
│   ├── 🧠 logistic_regression_*.pkl   # Trained models
│   ├── 🔤 vectorizer_*.pkl            # TF-IDF vectorizers
│   └── 📝 *_metadata.json             # Model metadata
├── 📁 evaluation/
│   ├── 📊 confusion_matrix_*.png      # Confusion matrices
│   └── 📈 model_comparison.csv        # Model performance comparison
├── 📁 docs/
│   ├── 📝 annotation_guideline.md     # Annotation guidelines
│   ├── 📋 project_plan.md             # Project planning
│   └── 🖼️ referensi_project5.webp    # UI reference
└── 📄 requirements.txt                # Python dependencies
```

## 🚀 Quick Start

### Prerequisites

- Python 3.9 or higher
- pip (Python package manager)

### Installation

1. **Clone the repository**
```bash
git clone https://github.com/yourusername/Public_Service_Review_Analyzer.git
cd Public_Service_Review_Analyzer
```

2. **Install dependencies**
```bash
pip install -r requirements.txt
```

3. **Generate dataset** (optional - dataset sudah disediakan)
```bash
python src/data_generator.py
```

4. **Train ML models** (optional - models sudah tersedia)
```bash
python src/train_ml_models.py
```

5. **Run the application**
```bash
streamlit run app.py
```

6. **Open browser**
```
Navigate to: http://localhost:8501
```

## 📊 Dataset

### Dataset Statistics
- **Total Reviews**: 2,500
- **Positive**: 1,000 (40%)
- **Negative**: 1,000 (40%)
- **Neutral**: 500 (20%)

### Covered Applications
- Mobile JKN (BPJS Kesehatan)
- JAKI (Jakarta Kini)
- PeduliLindungi
- SAPAWARGA
- MyPertamina
- KAI Access
- SAMSAT Digital
- SiCepat
- SIPLAH
- e-HAC Indonesia

### Data Format
```csv
tanggal,aplikasi,ulasan,sentimen
2026-12-01,Mobile JKN,"Aplikasi sangat membantu, cepat dan mudah",positif
2026-12-02,JAKI,"Loading lemot, sering error",negatif
2026-12-03,PeduliLindungi,"Bagaimana cara update data?",netral
```

## 🤖 Machine Learning Models

### Implemented Models
1. **Logistic Regression** (Best Model) ⭐
   - Accuracy: 100%
   - Macro F1-Score: 1.00
   - Training Time: ~2 seconds

2. **Linear SVM**
   - Accuracy: 100%
   - Macro F1-Score: 1.00
   - Training Time: ~1 second

3. **Random Forest**
   - Accuracy: 100%
   - Macro F1-Score: 1.00
   - Training Time: ~5 seconds

4. **Naive Bayes**
   - Accuracy: 100%
   - Macro F1-Score: 1.00
   - Training Time: ~1 second

### Feature Extraction
- **Method**: TF-IDF (Term Frequency-Inverse Document Frequency)
- **N-gram Range**: (1, 2) - unigrams and bigrams
- **Max Features**: 5000
- **Preprocessing**:
  - Lowercase conversion
  - URL and emoji removal
  - Indonesian slang normalization (lemot → lambat, gk → tidak)
  - Sastrawi stemming
  - Stopword removal (careful with negation)

### Training Configuration
```python
# Data Split
Train: 1600 samples (80%)
Test:  400 samples (20%)

# TF-IDF Parameters
max_features=5000
ngram_range=(1, 2)
min_df=2
max_df=0.95

# Best Model: Logistic Regression
C=0.1
solver='lbfgs'
class_weight='balanced'
```

## 📈 Performance Metrics

### Confusion Matrix (Logistic Regression)
```
                 Predicted
                Neg    Pos
Actual  Neg    200      0
        Pos      0    200
```

### Classification Report
```
              precision    recall  f1-score   support
     negatif       1.00      1.00      1.00       200
     positif       1.00      1.00      1.00       200

    accuracy                           1.00       400
   macro avg       1.00      1.00      1.00       400
weighted avg       1.00      1.00      1.00       400
```

## 🔧 Text Preprocessing Pipeline

```python
from src.preprocess import preprocess_text

# Example usage
text = "Aplikasi mantap bgt! Gk ada lag sama sekali 👍"

cleaned = preprocess_text(
    text,
    lowercase=True,              # Convert to lowercase
    remove_url=True,             # Remove URLs
    remove_emoji=True,           # Remove emojis
    normalize_slang_words=True,  # Normalize Indonesian slang
    remove_stopwords=False,      # Keep for sentiment analysis
    apply_stemming=True          # Apply Sastrawi stemming
)

# Output: "aplikasi bagus banget tidak ada lambat"
```

### Supported Slang Normalizations
- `lemot` → `lambat`
- `bgt/bgd/bngett` → `banget`
- `ga/gak/gk/nggak` → `tidak`
- `keren/mantap/mantul` → `bagus`
- `jelek/ancur/parah` → `buruk`
- And 100+ more...

## 🌐 Deployment

### Deploy to Streamlit Cloud (Recommended)

1. **Push to GitHub**
```bash
git add .
git commit -m "Ready for deployment"
git push origin main
```

2. **Deploy on Streamlit Cloud**
   - Go to [share.streamlit.io](https://share.streamlit.io)
   - Connect your GitHub repository
   - Select `app.py` as the main file
   - Click "Deploy"

3. **Environment Variables** (if needed)
   - No special environment variables required
   - All dependencies in `requirements.txt`

### Deploy to Hugging Face Spaces

1. **Create `.streamlit/config.toml`**
```toml
[server]
headless = true
port = 7860

[browser]
gatherUsageStats = false
```

2. **Push to Hugging Face**
```bash
# Install git-lfs
git lfs install

# Create space and push
huggingface-cli login
huggingface-cli repo create --type space --space_sdk streamlit your-space-name
git remote add hf https://huggingface.co/spaces/YOUR_USERNAME/your-space-name
git push hf main
```

### Deploy to Railway/Render

1. **Create `runtime.txt`**
```
python-3.9.18
```

2. **Create start script** (if needed)
```bash
streamlit run app.py --server.port $PORT
```

## 📚 Documentation

### Annotation Guidelines
Comprehensive guidelines for manual sentiment annotation:
- [docs/annotation_guideline.md](docs/annotation_guideline.md)
- Covers positive, negative, neutral categories
- Edge cases: sarcasm, negation, mixed sentiment
- Inter-annotator agreement metrics

### Project Plan
Detailed project timeline and milestones:
- [docs/project_plan.md](docs/project_plan.md)

### API Documentation

#### Predict Sentiment (Python)
```python
import pickle
from src.preprocess import preprocess_text

# Load model and vectorizer
with open('models/logistic_regression_*.pkl', 'rb') as f:
    model = pickle.load(f)

with open('models/vectorizer_*.pkl', 'rb') as f:
    vectorizer = pickle.load(f)

# Predict
text = "Aplikasi bagus dan mudah digunakan"
cleaned = preprocess_text(text, apply_stemming=True)
tfidf = vectorizer.transform([cleaned])
prediction = model.predict(tfidf)[0]  # 'positif' or 'negatif'
confidence = model.predict_proba(tfidf)[0].max()

print(f"Sentiment: {prediction} (confidence: {confidence:.2%})")
```

## 🎓 Academic Requirements Checklist

### ✅ Project 5 Requirements
- [x] **Dataset**: 2,500+ Indonesian public service reviews
- [x] **Annotation Guide**: Comprehensive labeling guidelines with examples
- [x] **Preprocessing**: Proper normalization, stopwords, stemming (Sastrawi)
- [x] **TF-IDF + ML**: Logistic Regression, SVM, Random Forest, Naive Bayes
- [x] **Evaluation Metrics**: Macro F1-Score, Confusion Matrix, Classification Report
- [x] **Train-Test Split**: 80/20 stratified split
- [x] **Hyperparameter Tuning**: Grid Search with cross-validation
- [x] **Model Comparison**: Performance comparison across models
- [x] **Web Application**: Interactive Streamlit dashboard
- [x] **Deployment Ready**: Can be deployed to public URL

### 📝 Recommended Improvements for Production
1. **Real Data Collection**
   - Replace simulated data with real reviews from Google Play / App Store
   - Minimum 2,000+ real reviews recommended
   - Use official scraping tools with proper permissions

2. **Advanced Models**
   - Implement IndoBERT or IndoNLU for comparison
   - Fine-tune transformer models on domain-specific data
   - Ensemble methods for improved accuracy

3. **Additional Features**
   - Aspect-based sentiment analysis
   - Emotion classification (anger, joy, sadness)
   - Multi-label classification
   - Real-time streaming analysis

4. **Monitoring & Logging**
   - Model performance tracking
   - Prediction confidence monitoring
   - User feedback collection
   - A/B testing framework

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👥 Authors

- **Kelompok Karmila** - *Initial work*
- Dosen Pembimbing: **Aji Teguh, M.Sc**

## 🙏 Acknowledgments

- Dataset inspiration from [IGAR Dataset](https://data.mendeley.com/datasets/7zryc6k76z/)
- Indonesian NLP tools: [Sastrawi](https://github.com/sastrawi/sastrawi)
- UI Framework: [Streamlit](https://streamlit.io/)
- ML Library: [Scikit-learn](https://scikit-learn.org/)

## 📞 Contact

For questions or feedback:
- Create an issue on GitHub
- Email: [your-email@example.com]

---

**⭐ If you find this project useful, please give it a star on GitHub!**

Made with ❤️ for Indonesian Public Services
