# Ensemble Techniques in Machine Learning

A comprehensive collection of Jupyter Notebooks, theoretical study notes, and datasets covering ensemble learning methods—including Bagging (Random Forest), Boosting (Gradient Boosting, XGBoost), cross-validation, feature importance, and handling imbalanced datasets.

## 📂 Repository Contents

### 📓 Jupyter Notebooks

- **randomforest.ipynb** – Implementation and evaluation of Random Forest classifiers and ensemble bagging concepts.
- **OOB.ipynb** – Out-of-Bag (OOB) error estimation and model validation without a separate validation split.
- **CrossValidation.ipynb** – K-Fold and Stratified Cross-Validation techniques for robust model evaluation.
- **featureimportance.ipynb** – Extracting, interpreting, and visualizing feature importance scores from tree-based models.
- **imbalanced_data_handling.ipynb** – Strategies for handling class imbalance (resampling techniques, class weights, and evaluation metrics).
- **demo_model.ipynb** – Gradient Boosting and XGBoost classification workflows with hyperparameter tuning (`GridSearchCV`).

### 📄 Notes & Reference

- **EnsembleTheory.pdf** – Core theoretical notes covering Bagging, Random Forests, and ensemble fundamentals.
- **EnsempleTheaoryII.pdf** – Advanced study notes covering Boosting algorithms (AdaBoost, Gradient Boosting, XGBoost).

### 📊 Datasets

- **credit_risk.csv** – Credit risk dataset used for Gradient Boosting and XGBoost classification models.
- **heart.csv** – Heart disease dataset used for classification and tree-based model evaluation.
- **telco customer.csv** – Telecom customer churn dataset used for imbalanced data handling and ensemble modeling.
- **titanic.csv** – Titanic survival dataset used for cross-validation and baseline ensemble experiments.
- **train.csv** – General training dataset used for feature importance and model benchmarking tasks.

## 🛠 Technologies Used

- **Language:** Python 3
- **Environment:** Jupyter Notebook
- **Libraries:** `pandas`, `numpy`, `scikit-learn`, `xgboost`, `matplotlib`, `seaborn`

## 🚀 Getting Started

1. **Clone the repository:**
   ```bash
   [git clone https://github.com](https://github.com/adhil-pc/Ensemble-Techniques)
   ```
2. **Navigate to the project directory:**
   ```bash
   cd Ensemble-Techniques
   ```
3. **Install the required dependencies:**
   ```bash
   pip install numpy pandas scikit-learn xgboost matplotlib seaborn jupyter
   ```
4. **Launch Jupyter Notebook:**
   ```bash
   jupyter notebook
   ```
