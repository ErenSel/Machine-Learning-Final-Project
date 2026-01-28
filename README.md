# Machine-Learning-Final-Project
Eren Sel  &amp; Zübeyir Ali Demir Final Project Machine Learning Course

## Project Overview
This project was developed as the final term project for the *Introduction to Machine Learning* course.  
The objective is to solve a supervised **classification** problem using a tabular dataset from the **UCI Machine Learning Repository**, following a complete and reproducible machine learning workflow.

The project includes data preprocessing, baseline comparison, model training, hyperparameter optimization, performance evaluation using multiple metrics, and result visualization.

---

## Dataset
- **Source:** UCI Machine Learning Repository  
- **Dataset name:** CDC Diabetes Health Indicators (BRFSS 2015)
- **Task:** Binary classification
- **Target variable:** Diabetes status
- **Number of instances:** > 1,000  
- **Number of features:** > 20  

The dataset is publicly available from UCI and is **not included** in this repository.  
The notebook loads the dataset directly from the original source.

---

## Methods and Workflow

### Data Understanding & Preprocessing
- Missing value analysis
- Class distribution analysis
- Feature selection and data preparation
- Scaling and preprocessing where necessary

### Baseline
- **DummyClassifier** used as a baseline model for performance comparison

### Models
- Logistic Regression  
- Random Forest Classifier  

### Hyperparameter Optimization
- **GridSearchCV** applied to at least one model

### Evaluation
- Accuracy, Precision, Recall, F1-score
- Confusion Matrix
- ROC Curve and AUC score

### Visualization
- Class distribution plots
- Confusion matrices
- ROC curves
- Feature importance analysis (where applicable)

---

## Requirements
All required dependencies are listed in `requirements.txt`.

Main libraries used:
- numpy
- pandas
- scikit-learn
- matplotlib
- scipy
- joblib

---

## How to Run the Project

### 1. Clone the repository
```bash
git clone https://github.com/ErenSel/Machine-Learning-Final-Project.git
cd Machine-Learning-Final-Project
```
### 2. (Optional) Create and activate a virtual environment
```bash
python -m venv venv
```
Windows
```bash
venv\Scripts\activate
```
macOS / Linux
```bash
source venv/bin/activate
```
### 3. Install dependencies
```bash
pip install -r requirements.txt
```
### 4. Run the notebook
```bash
jupyter notebook
```
Notes

The virtual environment itself is intentionally not included in the repository.

All experiments, evaluations, and results are contained in the notebook file.

The project strictly follows the course rules: no deep learning, no AutoML, and only allowed libraries are used.
