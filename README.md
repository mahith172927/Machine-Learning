# Heavy Equipment Price Prediction

## Problem Statement

The objective of this project is to predict the **price/value of heavy equipment** using historical transaction data and equipment-related information.

The dataset contains transaction details, manufacturing information, equipment specifications, vendor information, utilization, region, and inventory details. The goal is to identify the important factors affecting equipment prices and build a machine learning model that can accurately predict the target value.

## Workflow

```text
Dataset
   ↓
Data Preprocessing
   ↓
Feature Engineering
   ↓
Feature Selection
   ↓
Train-Validation Split
   ↓
Model Training
   ↓
Hyperparameter Tuning (HPT)
   ↓
Model Evaluation
   ↓
Best Model
   ↓
Price Prediction
```

## Result

The final model predicts the **TargetValue** of heavy equipment based on its transaction, specification, utilization, vendor, region, and inventory-related features.

## How to Run

### 1. Clone the Repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd <REPOSITORY_NAME>
```

### 2. Open the Notebook

Open the `.ipynb` file in **Jupyter Notebook, JupyterLab, Google Colab, or VS Code**.

### 3. Run the Cells

Run the notebook cells **from top to bottom** in order.

The notebook performs the complete workflow, including **preprocessing, feature engineering, model training, HPT, evaluation, and final price prediction**.
