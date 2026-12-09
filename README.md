# Lab 5: Network Traffic Classification ML

A Python workflow for classifying network traffic protocols (`TCP`, `SNMP`, `ICMP`, `DNS`, `DHCP`, `UDP`, `ARP`) from `LAB5_network_traffic.csv` using Decision Tree, Random Forest, and Logistic Regression models, along with duplicate, leakage, and stratified cross-validation checks.

## Dataset

* **Source file:** `LAB5_network_traffic.csv`
* **Size:** 1,400 rows across 7 balanced protocol classes (`TCP`, `SNMP`, `ICMP`, `DNS`, `DHCP`, `UDP`, `ARP` — 200 rows each)
* **Selected features:** `Length`, `Src Port`, `Dst Port`, `TTL`, `ARP Operation`, `DNS Query Type` (missing values filled with `0`)
* **Target:** `Label`

## Setup & Requirements

Install the required Python packages:

```bash
pip install numpy pandas scikit-learn
```

Place `LAB5_network_traffic.csv` in the same directory as your script or notebook.

## Usage

### 1. Model Training & Evaluation

Split the data with an 80/20 stratified train/test split (`random_state=42`), scale numeric features with `StandardScaler` inside a pipeline for Logistic Regression, and compare:

* **Decision Tree** (`DecisionTreeClassifier`)
* **Random Forest** (`RandomForestClassifier`)
* **Logistic Regression** (`LogisticRegression` with `StandardScaler`)

You can also inspect Random Forest feature importances (`Length`, `Dst Port`, `Src Port`, `DNS Query Type`, `TTL`, `ARP Operation`) and confusion matrices to see where misclassifications occur.

### 2. Leakage, Duplicate & Cross-Validation Checks

Run the validation script to check:

* **Duplicate rows:** Exact full-row duplicates, duplicate feature vectors ignoring `Label`, duplicate `(features + Label)` rows, and feature combinations that map to conflicting `Label` values.
* **Feature leakage & signal:** Exact column matches against `Label`, mutual information scores, and single-feature Decision Tree training accuracy.
* **Stratified K-Fold CV:** 5-fold stratified cross-validation (`StratifiedKFold(n_splits=5, shuffle=True, random_state=42)`) reporting mean and standard deviation for accuracy and weighted F1 score.

```bash
python check_dataset_and_cv.py
```

## Project Structure

```text
.
├── LAB5_network_traffic.csv
├── lab5_network_traffic.ipynb   # Model exploration, training, and evaluation
└── check_dataset_and_cv.py      # Duplicate, leakage, and stratified CV checks
```
