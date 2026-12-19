# 🏥 HealthBridge Hospitals — Explainable Disease Prediction & Symptom Checker

An AI-powered disease prediction and symptom-checking prototype designed to support clinical decision-making using Machine Learning, Explainable AI (XAI), Natural Language Processing, FastAPI and Streamlit.

## 1. Project Overview

The HealthBridge project aims to develop an intelligent healthcare system that predicts possible diseases based on patient symptoms and clinical measurements while providing transparent explanations for model predictions.

### Project Objectives

- Develop an automated data ingestion and preprocessing pipeline.
- Predict diseases using machine learning algorithms.
- Compare and optimise classification models.
- Expand disease coverage to 25+ diseases.
- Provide explainable predictions using SHAP.
- Develop an NLP-based symptom checker.
- Build a FastAPI backend and interactive Streamlit interface.

## 2. Week 1 — Research & Literature Insights

During Week 1, research was conducted on Clinical Decision Support Systems (CDSS), Explainable Artificial Intelligence (XAI) and healthcare machine learning applications.

### Key Research Areas

- Tree-based ensemble models for structured healthcare data.
- Machine learning classification using symptoms and clinical measurements.
- SHAP-based feature attribution for model interpretability.
- NLP-based patient symptom and intent recognition.
- Data augmentation and disease coverage expansion strategies.
- Healthcare API development and interactive user interfaces.

The proposed system architecture and GitHub repository were established during this phase.

## 3. Week 3 — Data Pipeline & Baseline Model

### Dataset Overview

The structured healthcare dataset `aiml_healthcare_symptoms.csv` contains:

- Total records: 800
- Total columns: 17
- Input features: 15
- Diagnosis classes: 8

### Supported Diagnosis Classes

- Influenza
- Hypertension
- Type 2 Diabetes
- Pneumonia
- Anaemia
- Gastroenteritis
- Migraine
- Healthy (non-disease class)

### Data Preprocessing

- Data ingestion using Pandas.
- Missing value and duplicate analysis.
- Exploratory Data Analysis (EDA).
- Removal of patient identifiers from model inputs.
- Median imputation for numerical features.
- Most frequent imputation for categorical features.
- One-hot encoding of categorical variables.
- StandardScaler for numerical features.
- Automated preprocessing using Scikit-learn Pipeline and ColumnTransformer.

### Dataset Splitting

A stratified 70:15:15 split was implemented to maintain class distribution across the datasets.

| Dataset | Percentage | Records |
|---|---:|---:|
| Training | 70% | 560 |
| Validation | 15% | 120 |
| Testing | 15% | 120 |
| Total | 100% | 800 |

## 4. Machine Learning Model Comparison

Six machine learning algorithms were trained and evaluated using the validation dataset.

| Model | Accuracy | Precision | Recall | F1-Score |
|---|---:|---:|---:|---:|
| SVM | **84.17%** | **84.88%** | **84.17%** | **83.86%** |
| Random Forest | 83.33% | 83.70% | 83.33% | 83.25% |
| XGBoost | 83.33% | 83.80% | 83.33% | 83.35% |
| Logistic Regression | 80.83% | 81.15% | 80.83% | 80.68% |
| Decision Tree | 75.00% | 74.24% | 75.00% | 74.48% |
| KNN | 72.50% | 73.49% | 72.50% | 72.75% |

Precision, recall and F1-score are calculated using macro averaging.

### Baseline Model

Logistic Regression was selected as the initial baseline model, achieving a validation accuracy of **80.83%**.

### Best Performing Model

Support Vector Machine (SVM) achieved the highest validation accuracy of **84.17%**, improving upon the Logistic Regression baseline by approximately 3.34 percentage points.

## 5. Hyperparameter Tuning

GridSearchCV with five-fold stratified cross-validation was applied to optimise the SVM classifier.

The following hyperparameters were explored:

- Regularisation parameter (C)
- Kernel type
- Gamma

| Evaluation | Validation Accuracy |
|---|---:|
| Original SVM | 84.17% |
| Tuned SVM | 84.17% |
| Improvement | 0.00 percentage points |

The original SVM was retained because hyperparameter tuning did not improve validation accuracy.

## 6. Model Evaluation

The selected SVM model was evaluated using a separate test dataset.

Evaluation metrics include:

- Accuracy
- Macro Precision
- Macro Recall
- Macro F1-Score
- Classification Report
- Confusion Matrix
- Multiclass ROC-AUC

The final test results are recorded in `reports/test_results.csv`, and detailed evaluation information is documented in `reports/baseline_report.md`.

## 7. Proposed System Architecture

**Patient Symptoms & Clinical Measurements**

↓

**Data Ingestion**

↓

**Data Preprocessing & Feature Engineering**

↓

**Machine Learning Disease Classification**

↓

**SHAP Explainability Engine**

↓

**FastAPI Backend**

↓

**Streamlit User Interface**

The data ingestion, preprocessing and machine learning classification components have been implemented. Explainability, NLP integration and deployment components are planned for upcoming milestones.

## 8. Technology Stack

| Category | Technologies |
|---|---|
| Programming | Python |
| Data Processing | Pandas, NumPy |
| Machine Learning | Scikit-learn, XGBoost |
| Data Visualisation | Matplotlib, Seaborn |
| Model Persistence | Joblib |
| Explainable AI (Planned) | SHAP |
| NLP (Planned) | TF-IDF, Logistic Regression |
| Backend (Planned) | FastAPI, Uvicorn |
| Frontend (Planned) | Streamlit |
| Development Environment | Jupyter Notebook |
| Version Control | Git, GitHub |

## 9. Project Structure

- **data/** — Raw and processed datasets (local or authorised storage)
- **notebooks/**
  - 02_data_pipeline_baseline.ipynb
- **models/**
  - baseline_logistic_regression.pkl
  - best_svm_model.pkl
- **reports/**
  - baseline_report.md
  - model_comparison.csv
  - test_results.csv
- **src/** — Source code
- **tests/** — System testing
- **api/** — Planned FastAPI backend
- **app/** — Planned Streamlit application
- **README.md** — Project documentation
- **requirements.txt** — Project dependencies

## 10. Project Evaluation Targets

| Metric | Target |
|---|---:|
| Disease Coverage | 25+ diseases |
| Minimum Accuracy | ≥80% |
| Additional Accuracy Benchmark | ≥85% |
| Macro F1-Score | ≥0.85 |
| Macro ROC-AUC | ≥0.91 |
| Model Explainability | SHAP integration |
| Backend | FastAPI |
| User Interface | Streamlit |

These represent project targets and do not imply that all requirements have already been achieved.

## 11. Project Progress

### Completed

- [x] Research and literature review
- [x] System architecture planning
- [x] GitHub repository setup
- [x] Data ingestion
- [x] Exploratory data analysis
- [x] Data preprocessing pipeline
- [x] Baseline model training
- [x] Multiple model comparison
- [x] Hyperparameter tuning
- [x] Best model selection
- [x] Test dataset evaluation
- [x] Confusion matrix and ROC-AUC evaluation
- [x] Model persistence
- [x] Evaluation benchmark and baseline report

### Upcoming Milestones

- [ ] Expand disease coverage using validated labelled data
- [ ] Implement SHAP-based explainability
- [ ] Develop NLP-based symptom checker
- [ ] Develop FastAPI backend
- [ ] Create REST API documentation
- [ ] Develop Streamlit user interface
- [ ] Perform system integration
- [ ] Execute functional test cases
- [ ] Final deployment and documentation

## 12. Future Scope

- Expand the dataset to support additional diseases.
- Generate patient-specific explanations for predictions.
- Integrate natural language symptom recognition.
- Develop real-time disease prediction APIs.
- Build an interactive healthcare dashboard.
- Conduct external validation using representative healthcare datasets.
- Improve model reliability, generalisation and interpretability.

## 13. Limitations & Disclaimer

The current dataset supports eight diagnosis classes, including Healthy. Additional validated labelled data is required to achieve the target of 25+ diseases.

The model has not undergone external clinical validation. This project is intended for educational and research purposes and should not be used as a substitute for professional medical diagnosis or treatment.

## 14. Author

**Aiswarya V**

MCA — Artificial Intelligence & Data Science

AI/ML Intern — Cynaris Solutions

GitHub: [AiswaryaV20](https://github.com/AiswaryaV20)

---

Developed as part of the HealthBridge Hospitals Explainable Disease Prediction & Symptom Checker internship project.
