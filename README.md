# Portuguese Bank Marketing – Term Deposit Prediction

## Project Overview
This project analyzes a Portuguese bank's direct-marketing campaign data and builds machine-learning classifiers to predict whether a contacted client will subscribe to a term deposit (`y` = yes/no).

The notebook covers:
- Data loading and initial inspection
- Exploratory data analysis (EDA) and visualizations
- Target-class imbalance analysis
- Categorical-feature encoding
- Removal of `duration` to avoid target leakage (it is only known after a call)
- Stratified train/test split and SMOTE applied to the training data
- Model training and comparison
- Evaluation using accuracy, precision, recall, F1-score, ROC-AUC and confusion matrix
- Random Forest feature-importance visualization
- Written analysis of findings and project challenges

## Dataset

**Dataset file expected by the notebook:** `bank-additional-full.csv`

The dataset is not included in this repository. Download the Bank Marketing dataset from the UCI Machine Learning Repository:

- Dataset page: https://archive.ics.uci.edu/dataset/222/bank+marketing

Use the `bank-additional-full.csv` file from the `bank-additional.zip` archive. Keep the CSV in the same folder as the notebook, or update the path in the notebook's data-loading cell.

The notebook reads the file using a semicolon delimiter:

```python
df = pd.read_csv("bank-additional-full.csv", sep=";")
```

## Repository Structure

```text
Portuguese-Bank-Marketing-GitHub/
├── PRCP-1000-PortugueseBank.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

Place `bank-additional-full.csv` beside the notebook when running locally. It is intentionally excluded from Git because it is a separate dataset file.

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/YOUR-USERNAME/Portuguese-Bank-Marketing.git
cd Portuguese-Bank-Marketing
```

Replace `YOUR-USERNAME` with your GitHub username and use your actual repository URL.

### 2. Create and activate a virtual environment (recommended)

**Windows:**
```bash
python -m venv .venv
.venv\Scripts\activate
```

**macOS/Linux:**
```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Add the dataset

Download and extract `bank-additional-full.csv` from the UCI dataset page. Put it in the repository folder next to the notebook.

### 5. Run the notebook

```bash
jupyter notebook
```

Open `PRCP-1000-PortugueseBank.ipynb` and run the cells from top to bottom.

## Models Used

The notebook compares these classifiers:
1. Logistic Regression
2. Decision Tree
3. Random Forest
4. Gradient Boosting

SMOTE is used only after the train/test split and only on the training data to address class imbalance. The test set remains untouched for evaluation.

## Evaluation

The notebook calculates:
- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC

It also plots ROC curves and a confusion matrix and displays feature importance for the Random Forest model.

**Important:** Results shown in the notebook's written report are approximate values recorded in that report. Re-run the notebook to generate metrics from your current environment and dataset before quoting exact results in a portfolio or interview.

## Key Project Considerations

- **Target:** `y` – whether the client subscribed to a term deposit.
- **Data leakage:** `duration` is excluded because call duration is not known before a marketing call takes place.
- **Class imbalance:** SMOTE is applied to the training split only.
- **Categorical data:** One-hot encoding is used, with `drop_first=True`.
- **Business use:** Predicted probabilities can help prioritize customers for future marketing contact. This notebook is an educational analysis, not a production banking decision system.

## Tools and Technologies

- Python
- Jupyter Notebook
- pandas, NumPy
- Matplotlib, Seaborn
- scikit-learn
- imbalanced-learn (SMOTE)

## Author

**Sharanya Pasula**  
B.Tech – Data Science, Anurag University (2026)

---

If you found this project useful, feel free to ⭐ the repository.
