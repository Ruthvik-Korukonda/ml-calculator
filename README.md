
# ML-Based Mathematical Calculator

An intelligent calculator application that uses multiple Machine Learning models to approximate and evaluate mathematical operations and functions.

## Project Overview

Traditional calculators rely on predefined mathematical algorithms and fixed computational rules. This project explores an alternative approach by developing a calculator powered by specialized Machine Learning models.

Each mathematical operation is handled by an independently trained model. A unified expression-processing system parses mathematical expressions and dynamically invokes the appropriate model to compute results.

The project demonstrates how machine learning and deep learning techniques can be applied to mathematical computation.

## Objectives

- Develop a calculator using machine learning models for mathematical operations.
- Train specialized models for arithmetic and advanced mathematical functions.
- Generate custom datasets for model training.
- Implement mathematical expression tokenization and parsing.
- Evaluate model performance using regression metrics.
- Integrate independently trained models into a unified calculator.

## Mathematical Operations Supported

The calculator incorporates models for the following operations:

| Category | Operations |
|---|---|
| Arithmetic | Addition, Subtraction, Multiplication, Division |
| Exponential | Exponential, Power |
| Logarithmic | Natural Logarithm (ln) |
| Trigonometric | Sine, Arcsine |
| Hyperbolic | Sinh, Arsinh |
| Other | Factorial |

## Machine Learning Models

Different models are used depending on the mathematical operation.

| Operation | Model / Technique |
|---|---|
| Addition | Linear Regression |
| Subtraction | Linear Regression |
| Multiplication | Polynomial Regression (Degree 2) |
| Division | Reciprocal-based multiplication approach |
| Exponential | Polynomial Regression with chunked composition |
| Natural Logarithm | Polynomial Regression with chunking |
| Power | Log-space Polynomial Regression |
| Factorial | Log-factorial approximation using Polynomial Regression |
| Sine | Gradient Boosting Regressor |
| Arcsine | Polynomial Regression (Degree 15) |
| Sinh | Exponential-based computation |
| Arsinh | PyTorch Neural Network |

Each model is trained independently and integrated into the calculator's evaluation pipeline.

## Dataset Collection

The datasets used for training were custom-generated using Microsoft Excel.

**Tools and functions used:**
- Microsoft Excel
- `RAND()`
- `RANDBETWEEN()`
- `ROUND()`

The generated datasets contain input features and corresponding output values for individual mathematical operations.

Most regression datasets contain 1,000 or more samples.

## Data Preprocessing

The datasets were imported into Python for preprocessing.

The preprocessing workflow included:

1. Removing missing and invalid values.
2. Separating input features and target labels.
3. Normalizing or scaling inputs where required.
4. Applying polynomial feature transformations to capture nonlinear relationships.
5. Splitting datasets into training and testing subsets.

An 80:20 training-testing split was used.

## Model Training

The models were developed using Scikit-learn and PyTorch.

**Libraries and techniques:**
- Scikit-learn for regression models.
- PyTorch for the Arsinh neural network.
- Polynomial feature transformations for nonlinear functions.
- Gradient Boosting for sine approximation.
- Adam optimizer for neural network training.

**Evaluation methods:**
- Mean Squared Error (MSE)
- R² Score

## System Implementation

The calculator implementation was developed in Python.

Key implementation components include:

- **Model Loading:** Loads independently trained models from serialized pickle files.
- **Expression Tokenization:** Converts mathematical expressions into identifiable tokens.
- **Expression Parsing:** Processes operators, functions, and mathematical expressions.
- **Postfix Evaluation:** Evaluates parsed expressions by dynamically invoking the corresponding ML models.
- **Error Handling:** Handles invalid inputs and domain-specific constraints.

The implementation uses libraries such as:

- NumPy
- Pandas
- Joblib
- Scikit-learn
- PyTorch

## Project Structure

```text
ML_Calculator/
├── CALCULATOR/
│   ├── [Project implementation files]
│   └── [Trained model files]
├── README.md
└── Report.pdf
```

Refer to the `CALCULATOR` directory for the implementation and the project report for additional technical details.

## Results

Testing covered mathematical expressions involving:

- Basic arithmetic operations.
- Advanced mathematical functions.
- Nested expressions.
- Negative values.
- Floating-point numbers.

The system demonstrated the feasibility of using specialized machine learning models for mathematical function approximation and expression evaluation.

Quantitative performance metrics are not included here because individual numerical results were not specified in the project report.

## Limitations

- **Model Specificity:** Each model is designed for a particular mathematical operation.
- **No OCR Integration:** Handwritten mathematical expression recognition is not implemented in this version.
- **Precision Constraints:** Very large factorials and extreme exponential values may cause numerical overflow or underflow.
- **Computational Requirements:** The Arsinh PyTorch model may require additional training time or GPU resources.
- **No GUI:** A graphical user interface is not integrated into this version.

## Future Scope

- Integrating OCR for handwritten mathematical expression recognition.
- Developing a graphical user interface.
- Improving model accuracy and numerical stability.
- Expanding the collection of supported mathematical functions.
- Exploring more advanced neural network architectures.

## Technologies Used

- Python
- Machine Learning
- Scikit-learn
- PyTorch
- NumPy
- Pandas
- Joblib
- Microsoft Excel

## Project Report

For detailed information about the methodology, dataset generation, model design, training process, and implementation, refer to [`Report.pdf`](Report.pdf).

## Contributors

This project was developed collaboratively by:

- Ruthvik Korukonda
- Sai Ram Boddu
- Bheemavarapu Bhavya
- Hemanth Yedla

---

*Academic project exploring the application of Machine Learning and Deep Learning techniques in mathematical computation.*
