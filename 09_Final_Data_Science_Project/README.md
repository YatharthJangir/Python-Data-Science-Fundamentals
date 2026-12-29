# End-to-End Wine Quality Analysis & Prediction

**Author:** Yatharth Jangir  
**Tools:** Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn, Google Colab

## Project overview
This portfolio project performs exploratory data analysis and builds machine-learning classifiers using the UCI Wine Quality dataset. The target is defined as higher quality (original quality score >= 7) versus standard quality (score < 7).

## Objectives
- Explore and clean real-world red and white wine data.
- Visualize quality distributions and relationships among physicochemical properties.
- Train and compare Logistic Regression and Random Forest classifiers.
- Evaluate the selected model against a majority-class baseline using cross-validation and a held-out test set.
- Interpret model performance and permutation feature importance.

## Run the notebook
Open the notebook in Google Colab:

[Open in Google Colab](https://colab.research.google.com/github/YatharthJangir/Python-Data-Science-Fundamentals/blob/main/09_Final_Data_Science_Project/final_wine_quality_data_science_project.ipynb)

In Colab, choose **Runtime → Run all**.

## Dataset
UCI Machine Learning Repository – Wine Quality  
https://archive.ics.uci.edu/dataset/186/wine+quality

Research reference: Cortez et al. (2009), https://doi.org/10.24432/C56S3T  
License: CC BY 4.0.

## Machine-learning approach
- Target: binary quality group derived from the original quality score.
- Features: physicochemical measurements and encoded wine type.
- Excluded from model inputs: original quality score and derived target, to prevent target leakage.
- Split: stratified 80% training / 20% test.
- Model selection: stratified 5-fold cross-validation on training data using F1-score.
- Models: majority-class baseline, Logistic Regression, Random Forest.
- Final metrics: accuracy, precision, recall, F1-score, ROC-AUC, classification report, and confusion matrix.

## Important limitations
The quality threshold is an educational project choice. The data reflects a specific wine context and may not generalize to all wines. Correlation and feature importance do not prove causation. This model is not a commercial certification or expert tasting replacement.

## Repository structure
```
09_Final_Data_Science_Project/
├── final_wine_quality_data_science_project.ipynb
└── README.md
```
