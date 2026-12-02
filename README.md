# Sleep Health and Lifestyle Dataset

An exploratory data analysis (EDA), data preprocessing, visualization, and K-Nearest Neighbors (KNN) classification project built in Python using the **Sleep Health and Lifestyle Dataset** (`Sleep_health_and_lifestyle_dataset.csv`).

## Overview

This repository contains `sleep_health_lifestyle_analysis.ipynb`, which walks through an end-to-end machine learning workflow to analyze sleep health indicators and predict the target class **`Sleep Disorder`**.

## Notebook Workflow

1. **Q1 — Dataset Information & Characteristics**
   - Loads `Sleep_health_and_lifestyle_dataset.csv` with `pandas`.
   - Inspects dataset structure (`head()`, `info()`, `shape`), missing value counts, unique value counts per column, and unique target classes in `Sleep Disorder`.

2. **Q2 — Missing Value Handling**
   - Separates numerical (`int64`, `float64`) and categorical (`object`) columns.
   - Imputes missing numerical values using the per-class (`Sleep Disorder`) mean with an overall column mean fallback.
   - Imputes missing categorical values using the per-class mode with `"Unknown"` as a fallback.

3. **Q3 — Statistical Analysis**
   - Generates summary statistics (`describe()`) and inspects unique values across cleaned columns.

4. **Q4 — Data Visualization**
   - Plots exploratory charts using `matplotlib`:
     - Scatter plot of `Age` vs. `Sleep Duration`
     - Histogram of `Stress Level`
     - Line plot of `Physical Activity Level`

5. **Q5 — KNN Classification**
   - Encodes categorical features using `LabelEncoder`.
   - Splits the dataset into 80% training and 20% test sets (`train_test_split`).
   - Trains a `KNeighborsClassifier(n_neighbors=5)` model to predict `Sleep Disorder`.
   - Evaluates predictions using weighted **Accuracy**, **Precision**, **Recall**, and **F1 Score**.

6. **Q6 — Conclusion**
   - Summarizes completion of the KNN classification pipeline and preprocessing impact.

## Project Structure

```text
Sleep-Health-and-Lifestyle-Dataset/
├── sleep_health_lifestyle_analysis.ipynb   # Main Jupyter notebook (Q1–Q6)
├── requirements.txt                        # Python dependencies
├── .gitignore                              # Git ignore rules
└── README.md                               # Project documentation
```

## Getting Started

### Prerequisites

- Python 3.8+
- Jupyter Notebook or JupyterLab (or VS Code with the Jupyter extension)
- The dataset file `Sleep_health_and_lifestyle_dataset.csv` placed in the project root directory (not included in this repository)

### Installation

1. Clone this repository:
   ```bash
   git clone https://github.com/rashichauhan06/Sleep-Health-and-Lifestyle-Dataset.git
   cd Sleep-Health-and-Lifestyle-Dataset
   ```

2. Install the required Python packages:
   ```bash
   pip install -r requirements.txt
   ```

3. Place `Sleep_health_and_lifestyle_dataset.csv` in the repository root and run `sleep_health_lifestyle_analysis.ipynb`.

## Tech Stack

- **Python**
- **pandas** & **NumPy** — Data loading, cleaning, and statistical summaries
- **Matplotlib** — Data visualization
- **scikit-learn** — Label encoding, train-test splitting, KNN classification, and evaluation metrics
