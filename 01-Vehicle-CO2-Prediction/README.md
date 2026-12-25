# Vehicle CO2 Prediction

My first practical project while learning **Deep Learning**. In this notebook, I explore a vehicle dataset, prepare a tabular regression task, and define an initial neural network using Keras.

> **Status: In progress.** The notebook currently covers data inspection, feature/target separation, a train-test split, and model definition. Model compilation is unfinished; training and evaluation have not been performed.

## Dataset

The original `co2.csv` dataset is not included in this repository yet. Place the original dataset in this folder before running the notebook.

| Column | Role |
|---|---|
| `engine` | Input feature |
| `cylandr` | Input feature (original dataset spelling) |
| `fuelcomb` | Input feature |
| `out1` | Target variable; its exact meaning and unit have not yet been confirmed |

The notebook checks the dataset shape, data types, and missing values.

## Work completed

1. Loaded the CSV dataset with Pandas.
2. Inspected sample rows, dimensions, data types, and missing values.
3. Separated the input features (`X`) and target (`y`).
4. Split the data into training and testing sets (80/20) with `random_state=88`.
5. Defined a Keras Sequential model with:
   - One hidden Dense layer containing 1,026 units and ReLU activation.
   - One Dense output unit for the regression target.
6. Started configuring the model with the Adam optimizer.

## Libraries

- Python
- Pandas
- Scikit-learn
- TensorFlow / Keras
- Jupyter Notebook

## Run locally

Install the dependencies:

```bash
pip install pandas scikit-learn tensorflow jupyter
```

Launch Jupyter from this project directory:

```bash
jupyter notebook
```

Open `vehicle-co2-prediction.ipynb` and run the cells in order. Keep `co2.csv` in the same directory as the notebook.

## Next steps

- Confirm the meaning and unit of the `out1` target.
- Complete `model.compile()` with an appropriate regression loss.
- Train the network using `model.fit()`.
- Evaluate performance on the test set with suitable regression metrics.
- Compare predictions with actual values and iterate on the model.

## Learning note

This is an early learning exercise, not a finished or validated predictive model. The purpose is to document my first steps in building neural networks for tabular regression and to improve the implementation as I learn.
