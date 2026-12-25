# Vehicle CO2 Prediction

My first practical project while learning **Deep Learning**. This notebook explores a vehicle dataset and builds neural networks for a tabular regression task using Keras.

## Project Overview

The goal is to use three vehicle-related input features to predict the target value in the `out1` column.

The notebook currently follows this workflow:

1. Load the dataset with Pandas.
2. Inspect the first rows, dataset dimensions, data types, and missing values.
3. Separate the input features (`X`) from the target (`y`).
4. Split the data into training and testing sets (80/20) using `random_state=88`.
5. Build and compile a basic Sequential neural network.
6. Train the first model for 200 epochs.
7. Build a deeper neural network named `MLP`, with four hidden Dense layers of 256 units each and ReLU activation.
8. Compile and train the deeper model for 200 epochs.

## Dataset

The notebook expects a file named `co2.csv` in the same directory as the notebook.

The dataset contains **500 rows and 4 columns**:

| Column | Role |
|---|---|
| `engine` | Input feature |
| `cylandr` | Input feature (original column spelling) |
| `fuelcomb` | Input feature |
| `out1` | Regression target |

The notebook's missing-value check reports no missing values in the inspected dataset. The exact meaning and unit of `out1` should be confirmed from the dataset's original source before interpreting predictions.

**Dataset file:** Not currently included in this repository. Add the original `co2.csv` file to this folder to make the notebook runnable from a fresh clone.

## Models

### 1. Initial neural network

- Input: 3 features
- Hidden layer: 1,026 units, ReLU activation
- Output layer: 1 unit
- Optimizer: Adam
- Loss: Mean Squared Error (MSE)
- Training: 200 epochs

### 2. Deeper MLP

- Input: 3 features
- Four hidden Dense layers, each with 256 units and ReLU activation
- Output layer: 1 unit
- Optimizer: Adam
- Loss: Mean Squared Error (MSE)
- Training: 200 epochs

## Technologies

- Python
- Pandas
- Scikit-learn
- Keras / TensorFlow
- Jupyter Notebook

## Run the Project

Install the required packages:

```bash
pip install pandas scikit-learn tensorflow jupyter
```

Place `co2.csv` beside the notebook, then launch Jupyter:

```bash
jupyter notebook
```

Open `vehicle-co2-prediction.ipynb` and run the cells in order.

## Current Scope and Next Steps

The notebook demonstrates model construction and training. It does **not yet include a proper evaluation of the models on the held-out test set**, nor a comparison of their predictive performance.

Planned next steps:

- Evaluate both models on `X_test` and `y_test`.
- Compare their performance using regression metrics such as MAE, MSE, RMSE, and R².
- Visualize actual versus predicted values.
- Confirm the meaning and unit of the target column.
- Consider feature scaling and model architecture improvements.

## Learning Purpose

This project documents my first hands-on steps with neural networks and multilayer perceptrons for regression. It is an evolving learning project, and I will update it as I develop my understanding of model training and evaluation.
