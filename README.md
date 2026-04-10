# ML Assignment 1 — Linear Regression with Keras

**Course:** Machine Learning — MUT Undergraduate  
**Assessment:** CAT 1  

---

## What This Is

This repository contains the solution notebook for Assignment 1. The goal of the assignment is to implement a linear regression model using Keras/TensorFlow, train it on synthetic data, and verify that the model learns the correct parameters.

By the end of working through this notebook you should be comfortable with:
- Generating synthetic datasets with NumPy
- Building and compiling a minimal neural network in Keras
- Interpreting loss curves
- Extracting and comparing learned weights against ground truth
- Interacting with a trained model to make predictions

---

## Repository Structure

```
ml-assignment-1/
│
├── assignment1_solution.ipynb   # The main solution notebook
├── requirements.txt             # Python dependencies
└── README.md                    # This file
```

---

## Getting Started

### Option 1 — Google Colab (Recommended)

1. Open [Google Colab](https://colab.research.google.com/)
2. Click **File → Open notebook → GitHub**
3. Paste this repository URL and open `assignment1_solution.ipynb`
4. All dependencies are pre-installed on Colab — just run the cells

### Option 2 — Run Locally

Make sure you have Python 3.8+ installed, then:

```bash
# Clone the repo
git clone https://github.com/YOUR_USERNAME/ml-assignment-1.git
cd ml-assignment-1

# Install dependencies
pip install -r requirements.txt

# Launch Jupyter
jupyter notebook assignment1_solution.ipynb
```

---

## Dependencies

See `requirements.txt` for the full list. The main ones are:

| Package | Purpose |
|---|---|
| `tensorflow` | Keras lives inside TensorFlow |
| `numpy` | Data generation and array ops |
| `matplotlib` | Plotting |
| `ipywidgets` | Interactive prediction slider |
| `jupyter` | Running the notebook locally |

---

## Key Concepts Covered

**Linear Regression as a Neural Network** — A single Dense layer with one neuron and no activation function is mathematically identical to ordinary linear regression. The weight = slope, the bias = intercept.

**MSE Loss** — Mean Squared Error penalises large errors more heavily than small ones, making it the standard choice for regression problems.

**Gradient Descent** — The optimiser adjusts the weight and bias iteratively to minimise the loss. Watch the loss curve to see this happening.

**Noise and Ground Truth** — Don't expect the learned weights to be exactly `m=3, b=10`. The noise we added means the best fit for your specific dataset will differ slightly. That's correct behaviour.

---

## Notes for Students

- The notebook is lightly guided — read the comments but figure out the *why* on your own
- Re-run with different random seeds and observe how the learned weights shift
- Try changing the noise level (`scale` parameter) and see how it affects convergence
- Try Adam vs SGD and compare the loss curves

---

*MUT — Machine Learning, Semester 1 2026*
