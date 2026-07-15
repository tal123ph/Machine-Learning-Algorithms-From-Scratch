# 🧠 Machine Learning Algorithms From Scratch

Core machine learning algorithms implemented **from scratch using only NumPy** — no `scikit-learn` model classes. Built to understand the actual math and mechanics behind these algorithms (gradient descent, distance-based prediction, sigmoid decision boundaries) rather than just calling `.fit()` on a library.

## 📁 Project Structure

```
ml-algorithms-from-scratch/
│
├── linear_reg.ipynb        # Linear Regression from scratch (gradient descent)
├── logistic_reg.ipynb      # Logistic Regression from scratch (gradient descent + sigmoid)
├── KNN.ipynb                # K-Nearest Neighbors — visualization & intuition
├── KNN_regress.ipynb        # K-Nearest Neighbors Regressor from scratch
└── README.md
```

## 🚀 What's Inside

### 📉 `linear_reg.ipynb` — Linear Regression
A custom `LinearRegression` class implementing:
- Parameter initialization (weights & bias)
- Gradient descent optimization loop with configurable learning rate and iterations
- `fit()` and `predict()` methods built manually with NumPy matrix operations

### 🧩 `logistic_reg.ipynb` — Logistic Regression
A custom `LogisticRegression` class implementing:
- The sigmoid activation function `σ(z) = 1 / (1 + e⁻ᶻ)`
- Gradient descent optimization for binary classification
- `fit()` and `predict()` methods built manually with NumPy

### 📍 `KNN.ipynb` — K-Nearest Neighbors (Intuition & Visualization)
- Manual construction of training/test points
- Visualizing class separation and test point placement with Seaborn scatterplots to build geometric intuition for how KNN classifies points based on proximity

### 📍 `KNN_regress.ipynb` — K-Nearest Neighbors Regressor
A custom `KNNRegressor` class implementing:
- Euclidean distance calculation between points
- Neighbor selection based on `k`
- Prediction as the average of the `k` nearest neighbors' target values

## 🛠️ Tech Stack

- **Python 3**
- **NumPy** — all core math: vector/matrix operations, gradient computations, distance metrics
- **Pandas** — data handling for visualization examples
- **Seaborn / Matplotlib** — visualizing decision boundaries and neighbor relationships
- **Jupyter Notebook**

*Note: no `scikit-learn` model classes are used — the goal here is understanding the algorithms, not calling a pre-built implementation.*

## ▶️ How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/tal123ph/ml-algorithms-from-scratch.git
   cd ml-algorithms-from-scratch
   ```

2. Install the required libraries:
   ```bash
   pip install numpy pandas seaborn matplotlib jupyter
   ```

3. Launch Jupyter Notebook:
   ```bash
   jupyter notebook
   ```

4. Open any notebook and run the cells — each notebook is self-contained with its own toy dataset.

## 🎯 Purpose

This repository is a deliberate step beyond using `scikit-learn` out of the box — implementing Linear Regression, Logistic Regression, and KNN by hand to build a solid grasp of the underlying math (gradient descent, cost functions, distance metrics) that powers these models. It complements my other repository of scikit-learn-based ML projects and reflects my learning philosophy of understanding concepts by building them, not just using them.

## 👤 Author

**Muhammad Talha**
Data Analytics Student | Aspiring AI Engineer & Data Scientist
- GitHub: [@tal123ph](https://github.com/tal123ph)
- LinkedIn: [muhammad-talha12b](https://www.linkedin.com/in/muhammad-talha12b)

## 📄 License

This project is open source and available for learning purposes.
