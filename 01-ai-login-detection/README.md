# AI Login Detection and Data Poisoning Experiment

## Project Overview

This project explores how machine learning can help identify potentially suspicious login activity and how corrupted training labels can affect model performance.

A Decision Tree classifier was trained using fictional authentication records generated with Python.

## Objectives

- Generate synthetic authentication records.
- Identify potentially suspicious login patterns.
- Train and evaluate a Decision Tree classifier.
- Examine false positives and false negatives.
- Compare model performance after simulated training-label corruption.

## Tools and Technologies

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Scikit-learn
- Decision Tree Classification

## Dataset

The experiment used 100 fictional authentication records with three input features:

- `hour`: Hour of login.
- `failed_attempts`: Number of failed login attempts.
- `new_device`: Whether the login came from a new device.

The dataset was divided into:
- 70 training records.
- 30 testing records.

## Baseline Model Results

The Decision Tree classifier achieved 83.33% accuracy on the test dataset.

| Metric | Result |
|---|---:|
| True Negatives | 11 |
| False Positives | 2 |
| False Negatives | 3 |
| True Positives | 14 |
| Test Accuracy | 83.33% |

## Data Poisoning Experiment

Training labels were deliberately corrupted to examine the effect on model performance.

| Experiment | Accuracy |
|---|---:|
| Baseline (0% corruption) | 83.33% |
| 10% label corruption | 80.00% |
| 20% label corruption | 63.33% |

The results demonstrate how corrupted training labels can negatively affect a machine-learning model's ability to classify authentication activity.

## Key Learning Outcomes

- Machine learning can assist with identifying suspicious authentication patterns.
- False positives and false negatives both matter in security monitoring.
- Training-data integrity is important for model reliability.
- Data poisoning can reduce model performance.
- Model accuracy alone is not sufficient to evaluate security effectiveness.

## Limitations

This was an educational experiment using synthetic data and simulated labels.

The results do not establish how the model would perform on real-world authentication logs. The test dataset contained only 30 records, and the simulated labels were generated using predefined rules with added randomness.

The model is not intended for production security monitoring.

## Project File

- `AI_Login_Detection.ipynb` — Jupyter Notebook containing the experiment, model training, evaluation, and data-poisoning comparison.

*Educational cybersecurity portfolio project.*
