# Sahulat Risk Prediction Model

This project is a machine learning-based risk prediction system for Sahulat cooperative lending. The model predicts whether a member/application may be safe or risky for lending and provides recommendation support.

## Project Files

* `model_training.ipynb` - Notebook used for data preprocessing, model training, evaluation, and saving the final model.
* `model_testing.ipynb` - Notebook used for loading the saved model and testing predictions.
* `model_pipeline.pkl` - Saved machine learning pipeline.
* `threshold.pkl` - Saved custom threshold used for final recommendation.
* `dataset.csv` - Dataset used for training/testing.
* `requirements.txt` - Python libraries required to run this project.

## Model Used

The final model used in this project is a Random Forest model with preprocessing pipeline.

## Recommendation Logic

The model predicts risk probability and gives a recommendation based on a custom threshold:

* Low risk: Recommend Lending
* Medium risk: Manual Review
* High risk: Do Not Recommend

## How to Run

1. Install required libraries:

```bash
pip install -r requirements.txt
```

2. Open Jupyter Notebook:

```bash
jupyter notebook
```

3. Run `model_testing.ipynb` to test the saved model.

## Author

Mohd Arham
