# CSE422 Lab Project: Cricket Player Position Prediction

## Overview

This project applies machine learning algorithms to predict cricket player positions based on their characteristics. It's a comprehensive analysis following the CSE422 Lab Project template.

## Project Structure

```
422 Project Test 2/
├── notebooks/
│   └── CSE422_Lab_Project_Report.ipynb    # Main Jupyter notebook with complete analysis
├── data/
│   └── (Raw data files - to be added)
├── output/
│   └── (Generated results and visualizations)
└── README.md                              # This file
```

## Dataset

- **Source**: Cricket Players Dataset
- **File**: `players_data_with_all_info.csv`
- **Size**: ~2,600 player records
- **Features Used**: battingstyle, bowlingstyle, gender
- **Target**: Player position (Batsman, Bowler, Wicketkeeper, Allrounder, etc.)

## Notebook Sections

The main Jupyter notebook (`CSE422_Lab_Project_Report.ipynb`) contains the following sections:

### 1. **Introduction**
   - Problem statement and objectives
   - Dataset overview and motivation

### 2. **Dataset Description**
   - Dataset statistics and features
   - Feature characterization (quantitative vs categorical)
   - Correlation analysis with heatmaps
   - Imbalanced dataset assessment
   - Exploratory Data Analysis (EDA)

### 3. **Dataset Preprocessing**
   - Missing value handling
   - Categorical variable encoding
   - Feature selection and scaling
   - Preprocessing solutions and justifications

### 4. **Dataset Splitting**
   - Stratified train-test split (80-20)
   - Class distribution analysis
   - Preparation for model training

### 5. **Model Training & Testing**
   - **Model 1**: K-Nearest Neighbors (KNN)
   - **Model 2**: Decision Tree Classifier
   - **Model 3**: Logistic Regression
   - **Model 4**: Neural Network (MLPClassifier)
   - **Model 5**: K-Means Clustering
   
   For each model:
   - Algorithm description
   - Advantages and disadvantages
   - Training and testing
   - Performance metrics (Accuracy, Precision, Recall)
   - Confusion matrices

### 6. **Model Comparison & Analysis**
   - Performance metrics comparison table
   - Accuracy ranking of all models
   - Visualization of performance metrics
   - Confusion matrix heatmaps
   - ROC curves (One-vs-Rest)
   - Detailed classification reports
   - Key insights and recommendations

### 7. **Conclusion**
   - Summary of findings
   - Key results and observations
   - Practical applications
   - Future improvements
   - Reproducibility information

## Installation & Requirements

### Prerequisites
- Python 3.7+
- Jupyter Notebook or JupyterLab

### Required Libraries
```bash
pip install pandas numpy scikit-learn matplotlib seaborn
```

Or install from the requirements file:
```bash
pip install -r requirements.txt
```

## How to Run

1. **Clone/Navigate to the project directory**:
   ```bash
   cd "422 Project Test 2"
   ```

2. **Install dependencies**:
   ```bash
   pip install pandas numpy scikit-learn matplotlib seaborn
   ```

3. **Open the Jupyter notebook**:
   ```bash
   jupyter notebook notebooks/CSE422_Lab_Project_Report.ipynb
   ```

4. **Run all cells** or run them individually to see step-by-step results

5. **Generate outputs**: Visualizations and metrics will be displayed inline

## Key Models & Performance

The notebook trains and compares 5 different algorithms:

| Model | Type | Best Use Case |
|-------|------|---------------|
| **KNN** | Distance-based | Real-time predictions |
| **Decision Tree** | Tree-based | Interpretability |
| **Logistic Regression** | Linear | Efficiency |
| **Neural Network** | Deep Learning | Complex patterns |
| **K-Means** | Clustering | Pattern discovery |

## Results Highlights

- **Data Points**: ~2,600 cricket players
- **Features**: 3 core features (battingstyle, bowlingstyle, gender)
- **Classes**: Multiple cricket positions
- **Train-Test Split**: 80% training, 20% testing (stratified)
- **Best Model**: Determined through comprehensive comparison

## Visualizations Generated

1. Correlation heatmaps
2. Class distribution charts (bar & pie charts)
3. Feature vs position relationships
4. Model performance comparison graphs
5. Confusion matrices for each model
6. ROC curves for multi-class classification

## Key Preprocessing Steps

1. **Missing Values**: Filled bowling style with 'No_Bowling_Style'
2. **Encoding**: LabelEncoder for categorical variables
3. **Scaling**: StandardScaler for feature normalization
4. **Splitting**: Stratified train-test split to maintain class balance

## Metrics Used

- **Accuracy**: Overall correctness
- **Precision**: True positive rate among predictions
- **Recall**: True positive rate among actual positives
- **Confusion Matrix**: Detailed classification breakdown
- **ROC Curves**: Trade-off between true and false positive rates
- **Classification Reports**: Per-class metrics

## Future Enhancements

1. Include additional features (matches, runs, wickets, etc.)
2. Hyperparameter tuning using GridSearchCV
3. Ensemble methods (Random Forest, XGBoost)
4. Cross-validation for robust evaluation
5. Handle class imbalance with SMOTE
6. Time-series analysis for player development

## Author

CSE422 Machine Learning Lab Project

## Course

**Course**: CSE 422 - Machine Learning  
**Institution**: [Your Institution]  
**Date**: May 2026

## License

This project is for educational purposes.

## Questions & Support

For questions about the project, refer to the detailed explanations within each notebook cell.

---

**Status**: ✓ Complete and Ready for Review
