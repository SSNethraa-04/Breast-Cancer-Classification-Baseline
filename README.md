
# Breast Cancer Classification Baseline

## Project Overview
This project demonstrates a basic machine learning classification workflow using the Wisconsin Breast Cancer Diagnostic Dataset.

The objective is to prepare a public dataset, establish a baseline model, train a machine learning model, and evaluate its performance.

## Dataset
- Dataset: Wisconsin Breast Cancer Diagnostic Dataset
- Source: Scikit-learn
- Records: 569
- Features: 30
- Classes: Benign and Malignant

## Methodology
1. Loaded the public dataset.
2. Split the data into 80% training and 20% testing.
3. Used stratified sampling.
4. Created a Dummy Classifier baseline.
5. Trained a Logistic Regression model.
6. Applied StandardScaler using a pipeline.
7. Evaluated performance using accuracy.

## Models Used
- Dummy Classifier (Baseline)
- Logistic Regression

## Evaluation

The models were evaluated using accuracy on the
held-out test dataset.

| Model | Accuracy |
|---|---:|
| Dummy Classifier (Baseline) | 63.16% |
| Logistic Regression | 98.25% |

The Logistic Regression model achieved 98.25%
test accuracy, outperforming the baseline model.


## Technologies Used
- Python
- Google Colab
- Pandas
- NumPy
- Scikit-learn
- GitHub

## How to Run
1. Open Google Colab.
2. Upload the Jupyter Notebook.
3. Select Runtime → Run all.
4. View the model accuracy results.

## Conclusion
This project demonstrates the fundamentals of dataset preparation, train-test splitting, baseline modelling, machine learning, and model evaluation.
