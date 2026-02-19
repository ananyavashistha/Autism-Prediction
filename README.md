# Autism Prediction

This repository contains a machine learning project for predicting autism spectrum disorders using phenotypic data. The analysis is implemented in a Jupyter notebook (`asd_classifi.ipynb`) and uses Python libraries such as NumPy, pandas, scikit-learn, and Keras.

## Project Overview

- **Dataset**: `Phenotypic_V1_0b_preprocessed1.csv` (preprocessed phenotypic features)
- **Features**: Includes demographic and clinical variables like sex, age at scan, IQ scores, ADOS, ADI-R totals, handedness category, medication status, etc.
- **Preprocessing**: Missing values imputed, categorical features one-hot encoded, and data scaled.
- **Modeling**: Train/test split with 80/20 ratio; additional modeling and evaluation steps are included in the notebook.

## Usage

1. Clone the repository.
2. Install required Python packages (e.g., `numpy`, `pandas`, `scikit-learn`, `keras`).
3. Open `asd_classifi.ipynb` in Jupyter Notebook or JupyterLab and run the cells sequentially.

## Acknowledgements

This project was completed under the guidance of Prof. Veeky Baths as part of an academic assignment.
