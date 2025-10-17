# 📘 Linear Regression with Regularization (NumPy + Matplotlib)

This project demonstrates how **Linear Regression** can be improved and stabilized using **L1 (Lasso)**, **L2 (Ridge)**, and **Elastic Net Regularization**. It visualizes how regularization affects model weights, loss, and predictions over time.

---

## 🎯 Learning Objectives
1. Implement **Linear Regression** using **Gradient Descent**.  
2. Understand how **L1 (Lasso)** and **L2 (Ridge)** control overfitting.  
3. Compare **unregularized** vs **regularized** models visually.  
4. Interpret how regularization influences model weights and loss over epochs.  

---

## ⚙️ Implementation Details
The code includes four main tasks:

| Task | Description |
|------|--------------|
| **Task 1** | Basic Linear Regression (no regularization) |
| **Task 2** | Linear Regression with L1 + L2 Regularization |
| **Task 3** | Visualization: Loss, Weights, and Predictions |
| **Task 4** | Elastic Net Regularization and Experiments |

---

## 🧠 Concepts Covered
- **L1 Regularization (Lasso):** Adds penalty `λ * |w|`, forcing some weights to zero (feature selection).  
- **L2 Regularization (Ridge):** Adds penalty `λ * w²`, shrinking all weights smoothly.  
- **Elastic Net:** Combines both penalties for balanced regularization.

---

## 📊 Visualizations
- **Loss vs Epochs** — shows how quickly models converge.  
- **Slope (m) Comparison** — compares learned weight values.  
- **Predicted vs True Line** — visual check of model performance.

---

## 🧪 Experiment Section
The script includes multiple experiments with:
- Different **learning rates (α)**  
- Various **regularization strengths (λ₁, λ₂)**  

These help observe how training behavior changes with hyperparameters.

---

## 🧰 Libraries Used
- `NumPy` — for numerical operations  
- `Matplotlib` — for visualizations  

---

## 🚀 How to Run
```bash
python linear_reg_regularization.py
