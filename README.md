## 🏡 Predictive Insight Engine – House Price Prediction


---

## 📖 Overview

This project focuses on building and evaluating supervised learning models to predict house prices based on multiple features such as area, number of rooms, location score, and property age.

The project covers:

* Simple Linear Regression
* Multiple Linear Regression
* Polynomial Regression
* Gradient Descent Optimization
* Bias–Variance Analysis

---

## 📊 Dataset Features

* `area_sqft` – House area
* `bedrooms` – Number of bedrooms
* `bathrooms` – Number of bathrooms
* `location_score` – Location rating
* `age_years` – Age of property
* `distance_city_km` – Distance from city center
* `lot_size_sqft` – Plot size
* `has_garage` – Garage availability (0/1)
* `has_pool` – Pool availability (0/1)
* `renovation_year` – Last renovation year
* `house_price_inr` – Target variable

---

## ⚙️ Project Workflow

### 1. Data Preparation

* Load dataset
* Identify independent and dependent variables
* Train-test split

### 2. Exploratory Data Analysis

* Pair plots
* Feature relationships

### 3. Model Implementation

* Simple Linear Regression
* Multiple Linear Regression
* Polynomial Regression

### 4. Model Evaluation

* Mean Squared Error (MSE)
* Mean Absolute Error (MAE)
* Root Mean Squared Error (RMSE)
* R² Score

### 5. Optimization Techniques

* Batch Gradient Descent
* Stochastic Gradient Descent (SGD)
* Mini-Batch Gradient Descent

### 6. Model Diagnostics

* Bias vs Variance analysis
* Overfitting & Underfitting detection

---

## 📈 Results Summary

* **Simple Linear Regression**: High bias, limited performance
* **Multiple Linear Regression**: Best balance of accuracy and generalization
* **Polynomial Regression**: Higher accuracy but risk of overfitting

---

## 🧠 Key Learnings

* Adding features improves prediction but may introduce noise
* Polynomial models capture non-linearity but can overfit
* Gradient Descent optimizes model parameters efficiently
* Bias–Variance tradeoff is critical for model selection

---

## 📂 Project Structure

```
📁 Predictive-Insight-Engine
│── 📄 house_data.csv
│── 📄 House Price Prediction.ipynb
│── 📄 README.md

```

---

## 🚀 How to Run

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

```python
python notebook.ipynb
```

---

## 📊 Output

* Trained models
* Evaluation metrics
* Graphs and plots
* Final analysis

---

## 📌 Conclusion

Multiple Linear Regression provided the best performance by effectively utilizing all relevant features while maintaining a good bias-variance balance.

---

## 📜 License

This project is licensed under the MIT License.

---
