# 🌞 Solar Energy Level Classification Using Weather Data

> A machine learning project that classifies daily solar PV energy generation into **Low**, **Medium**, and **High** levels using historical weather data from Aswan, Egypt.

---

## 📌 Project Overview

Solar energy generation is highly dependent on weather conditions, making it difficult for grid operators to balance supply and demand. This project addresses that challenge by building a multi-class classification system that predicts daily solar energy output levels from weather features — enabling smarter energy storage planning and grid stability.

**Target Variable:** Solar energy level (Low / Medium / High) derived from `Solar(PV)` using quantile-based binning.

---

## 👥 Team

| Student ID | Name |
|------------|------|
| 320230008 | Mohamed Hussein Kamal |
| 320230025 | Ziad Elsayed Fouad |

**Supervisors:** Dr. Ahmed Anter · Eng. Sama Alqasaby

---

## 📂 Project Structure

```
solar-energy-classification/
│
├── Phase1.ipynb                    # Phase I: EDA, preprocessing, baseline models
├── phase2.ipynb                    # Phase II: Advanced analysis, feature reduction, full evaluation
├── Phase_II_Documentation.pdf      # Full technical documentation
├── Solar_Energy_Final_Presentation.pptx  # Presentation slides (technical + business strategy)
├── AswanData_weatherdata.csv       # Dataset (Aswan historical weather data)
└── README.md
```

---

## 🗂️ Dataset

**Source:** Historical weather data collected from Aswan, Egypt

| Feature | Description |
|---------|-------------|
| `AvgTemperature` | Daily average temperature |
| `AverageDew` | Dew point (correlated with humidity) |
| `Humidity` | Relative humidity percentage |
| `Wind` | Wind speed |
| `Pressure` | Atmospheric pressure |
| `Solar(PV)` | Daily solar energy output *(target — binned into classes)* |

---

## 🔬 Methodology

### Phase I
- Data loading and cleaning (mean imputation for missing values)
- Target engineering: `pd.qcut(q=3)` → Low / Medium / High classes
- Exploratory Data Analysis (EDA)
- Baseline classification models

### Phase II

#### Statistical Analysis
- Descriptive statistics (min, max, mean, variance, skewness, kurtosis)
- Covariance and correlation matrices + heatmap
- ANOVA tests (feature significance per class)
- Chi-Square test (feature–target dependency)

#### Feature Reduction
| Technique | Purpose |
|-----------|---------|
| PCA | Linear dimensionality reduction |
| Kernel PCA (RBF) | Non-linear structure capture |
| LDA | Supervised class separability |
| SVD | Matrix factorization / latent features |

#### Models Evaluated
| Model | Type |
|-------|------|
| Gaussian Naive Bayes | Probabilistic |
| Decision Tree (Entropy) | Rule-based |
| KNN – Euclidean | Distance-based |
| KNN – Manhattan | Distance-based |
| LDA Classifier | Linear boundary |
| MLP Neural Network | Deep learning |
| Logistic Regression | Linear probabilistic |
| Linear Regression | Regression baseline |

---

## 📊 Results

| Model | Test Accuracy |
|-------|--------------|
| MLP Neural Network | **~95%** |
| Logistic Regression | ~92% |
| KNN (Euclidean) | ~91% |
| KNN (Manhattan) | ~90% |
| LDA | ~89% |
| Decision Tree | ~88% |
| Naive Bayes | ~85% |

**Validation:** 10-Fold Cross-Validation (stratified 80/20 train-test split)

**Evaluation Metrics:** Accuracy, Error Rate, Precision, Recall, F1-Score, ROC/AUC, Confusion Matrix, MAE, RMSE, R²

---

## 💼 Business Strategy

This project proposes **SolarIQ** — a daily solar forecasting decision system targeting:

- **National Grid Operators** (e.g., EEHC) — reduce balancing costs by up to 25%
- **Solar Farm Investors** — improve ROI forecasting accuracy
- **Energy Storage Providers** — optimize charge/discharge cycles
- **Government & Regulators** — evidence-based renewable energy policy

### Revenue Model
| Tier | Price | Features |
|------|-------|----------|
| Starter | $500/mo | Single-site, daily classification + weekly report |
| Professional | $1,500/mo | Multi-site, API access, custom alerts |
| Enterprise | Custom | Full SCADA integration |

---

## ⚙️ How to Run

```bash
# 1. Clone the repository
git clone https://github.com/<your-username>/solar-energy-classification.git
cd solar-energy-classification

# 2. Install dependencies
pip install pandas numpy matplotlib seaborn scikit-learn scipy

# 3. Run Phase II notebook
jupyter notebook phase2.ipynb
```

> ⚠️ Make sure `AswanData_weatherdata.csv` is in the same directory as the notebooks.

---

## 📦 Dependencies

```
pandas
numpy
matplotlib
seaborn
scikit-learn
scipy
jupyter
```

---

## 📚 References

1. Bishop, C. M. (2006). *Pattern Recognition and Machine Learning*. Springer.
2. Hastie, T., Tibshirani, R., & Friedman, J. (2009). *The Elements of Statistical Learning*. Springer.
3. Scikit-learn Documentation. https://scikit-learn.org
4. Egyptian Electricity Holding Company (EEHC). https://www.eehc.gov.eg

---

## 📄 License

This project was developed as part of the **GCI World 2026 April** internship program at the University of Tokyo Global Consumer Intelligence Course.
