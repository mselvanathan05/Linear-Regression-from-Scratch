# Linear Regression from Scratch

## About the Project
This project implements a Linear Regression model from scratch using Python and NumPy without using the built-in Linear Regression algorithm from Scikit-learn.

The model uses Gradient Descent to optimize weights and bias and make predictions based on the Salary Dataset.

## Technologies Used
- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-learn

## Algorithm
- Linear Regression
- Gradient Descent
- Mean Squared Error (MSE)

## Project Workflow
1. Load the Salary Dataset.
2. Perform basic data analysis.
3. Split the dataset into training and testing sets.
4. Initialize weights and bias.
5. Calculate predictions.
6. Calculate gradients.
7. Update weights and bias using Gradient Descent.
8. Train the model and make predictions.

## Implementation
The Linear Regression algorithm is implemented using a custom Python class with:
- `fit()` – Trains the model.
- `predict()` – Predicts output values.
- `update_weight()` – Updates weights and bias using Gradient Descent.

## How to Run
1. Clone this repository.
2. Install the required libraries:
   `pip install numpy pandas matplotlib scikit-learn`
3. Open the Jupyter Notebook.
4. Make sure `salary_data.csv` is available in the correct location.
5. Run all cells.

## Learning Outcome
This project helped me understand how Linear Regression works internally, including Gradient Descent, weight updates, bias optimization, and prediction.

