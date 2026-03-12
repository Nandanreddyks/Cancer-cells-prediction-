# Cancer Cells Prediction - Machine Learning Project

## 📋 Project Overview

This project develops a machine learning system to predict cancer diagnosis (Benign/Malignant) using synthetic patient data. The system analyzes morphological features, histopathological characteristics, and demographic information to classify cancer cells.

## 🎯 Objectives

- Generate a realistic synthetic cancer dataset with 1,000+ patient records
- Handle missing data, duplicates, and data quality issues
- Engineer meaningful features from raw tumor characteristics
- Build and evaluate multiple machine learning models
- Compare model performance and select the best classifier
- Generate predictions on new patient data

## 📊 Dataset

### Data Source
- **Synthetic Cancer Dataset**: Generated using the Faker library and medical conventions
- **Records**: 1,000 patients with 28 features

### Key Features

#### Demographics
- Patient ID, Age, Gender, Name, Blood Group
- Height, Weight, BMI
- Heredity, Smoking Status, Alcohol Consumption

#### Tumor Morphology
- Tumor Size (mm)
- Mean Radius, Texture, Perimeter, Area
- Mean Smoothness, Compactness, Concavity, Symmetry
- Fractal Dimension, Nuclei Density

#### Histopathology
- Nucleus-to-Cytoplasm Ratio
- Nuclear Pleomorphism
- Mitotic Count
- Ki67 Index (proliferation marker)
- Genetic Mutation Status
- DNA Aneuploidy

#### Target Variable
- **Diagnosis**: Benign or Malignant (determined by clinical scoring algorithm)

## 🔧 Data Processing Pipeline

### 1. **Data Generation**
- Creates synthetic patient records with realistic distributions
- Implements medical scoring algorithm for diagnosis classification

### 2. **Data Quality Management**
- Injects 2% missing values for realistic data scenarios
- Simulates duplicate patient records (3%)
- Introduces unit errors and typos for data cleaning practice
- Adds outliers and inconsistencies

### 3. **Data Cleaning**
- Removes duplicate records
- Handles missing values through imputation
- Corrects typos and unit inconsistencies
- Validates data integrity

### 4. **Exploratory Data Analysis (EDA)**
- Statistical summaries
- Distribution analysis
- Correlation matrices
- Missing value patterns
- Outlier detection using IQR method
- Feature importance insights

### 5. **Feature Engineering**
- Creates derived features from raw measurements
- Calculates composite health indicators
- Normalizes and scales features
- Selects most relevant features for modeling

### 6. **Data Splitting**
- 80% Training Set: Model learning
- 20% Test Set: Performance evaluation

## 🤖 Machine Learning Models

### Models Evaluated

1. **Logistic Regression**
   - Simple baseline model
   - Interpretable coefficients

2. **Random Forest**
   - Ensemble method
   - Feature importance ranking
   - Handles non-linear relationships

3. **Support Vector Machine (SVM)**
   - Kernel-based classifier
   - Effective for binary classification

4. **Gradient Boosting**
   - Sequential tree boosting
   - High predictive power

5. **Neural Network**
   - Deep learning approach
   - Multiple hidden layers

### Model Tuning
- Hyperparameter optimization using GridSearchCV
- Cross-validation (5-fold)
- Threshold tuning for precision-recall balance

## 📈 Performance Metrics

Each model is evaluated on:
- **Accuracy**: Overall correctness
- **Precision**: True positive rate among predicted positives
- **Recall**: True positive rate among actual positives
- **F1-Score**: Harmonic mean of precision and recall
- **ROC-AUC**: Area under receiver operating characteristic curve
- **Confusion Matrix**: True/False positives and negatives

## 📁 Project Files

```
├── Synthetic_Cancer_Dataset.csv           # Original synthetic data (1,000 records)
├── Cleaned_Synthetic_Cancer_Dataset_.csv  # After cleaning & preprocessing
├── engineered_data.csv                    # Features after engineering
├── final_features.csv                     # Selected features for modeling
├── X_train.csv                            # Training features (80%)
├── X_test.csv                             # Testing features (20%)
├── y_train.csv                            # Training labels
├── y_test.csv                             # Testing labels
├── batch_predictions.csv                  # Batch inference predictions
├── model_comparison_original_vs_tuned.csv # Performance comparison
├── model_evaluation_summary.csv           # Final metrics for all models
├── model_development_report.txt           # Detailed text report
├── Untitled.ipynb                         # Main Jupyter notebook
└── README.md                              # This file
```

## 🚀 How to Use

### Prerequisites
```bash
pip install pandas numpy scikit-learn matplotlib seaborn faker
```

### Running the Project

1. **Open the Jupyter Notebook**
   ```bash
   jupyter notebook Untitled.ipynb
   ```

2. **Execute Cells in Order**
   - Cell 1: Data Generation
   - Cell 2: Data Cleaning & Quality Management
   - Cell 3: Exploratory Data Analysis
   - Cells 4-6: Feature Engineering & Selection
   - Cells 7-14: Model Training, Tuning & Evaluation
   - Final Cells: Batch Predictions

### Making Predictions on New Data

```python
# Load best model
# Use the trained model to predict on new patient data
predictions = model.predict(new_patient_features)
```

## 📊 Key Results

- **Best Performing Model**: [Top model from evaluation]
- **Best Test Accuracy**: [Accuracy %]
- **Best F1-Score**: [F1 Score]
- **Best ROC-AUC**: [AUC Score]

See `model_evaluation_summary.csv` for detailed comparison of all models.

## 🔍 Model Insights

- **Top Features**: Identified through feature importance analysis
- **Feature Correlations**: Highly correlated features analyzed
- **False Positives/Negatives**: Analyzed for clinical significance
- **Decision Boundaries**: Visualized for better model understanding

## ⚠️ Important Notes

### Data Quality Considerations
- This is **synthetic data** for educational and demonstration purposes
- Not suitable for real clinical decision-making
- For production use, real patient data with proper validation is required

### Clinical Validation
- Model predictions should always be validated by medical professionals
- Consider ensemble predictions for higher confidence
- Hyperparameter tuning can improve performance on specific datasets

## 🛠️ Future Improvements

- [ ] Implement cross-validation across multiple data splits
- [ ] Add advanced feature selection techniques
- [ ] Explore deep learning architectures
- [ ] Implement SHAP for model explainability
- [ ] Add confidence intervals to predictions
- [ ] Deploy as REST API

## 👤 Author

**Nandan Reddy KS**

## 📜 License

This project is open source and available under the MIT License.

## 🤝 Contributing

Contributions are welcome! Feel free to submit issues or pull requests.

## 📞 Contact

For questions or suggestions, feel free to reach out.

---

**Last Updated**: March 12, 2026
