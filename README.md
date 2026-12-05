# Polynomial Regression – Salary Prediction 📊

## 📌 Project Overview
This project demonstrates how Polynomial Regression can be used to predict an employee's salary based on their position level.

The project uses a salary dataset containing different job positions, their corresponding levels, and salaries. It compares Linear Regression and Polynomial Regression to understand which model better fits the dataset.

## 🎯 Objectives
- Understand Polynomial Regression.
- Build a salary prediction model using Python.
- Compare Linear Regression and Polynomial Regression.
- Visualize actual salary data and predicted results.
- Predict salary for a given position level.

## 🛠️ Technologies & Libraries Used
- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## 📂 Dataset Information

Dataset: `Position_Salaries.csv`

The dataset contains three columns:

| Column | Description |
|---|---|
| Position | Job position name |
| Level | Position level |
| Salary | Corresponding salary |

## ⚙️ Project Workflow

1. Import required Python libraries.
2. Load the salary dataset using Pandas.
3. Extract position levels and salaries.
4. Train a Linear Regression model.
5. Visualize Linear Regression results.
6. Apply Polynomial Features (Degree = 8).
7. Train the Polynomial Regression model.
8. Visualize Polynomial Regression results.
9. Predict salary for a user-entered position level.

## 📈 Model Visualization

The project includes:
- Linear Regression visualization.
- Polynomial Regression visualization.
- Comparison of actual and predicted salary values.

## 🔮 Salary Prediction

The model accepts a position level as input and predicts the corresponding salary.

Example:
```python
level = float(input("Enter the level of the position: "))
print("Your predicted salary is:",
      lin_reg2.predict(poly_reg.fit_transform([[level]])))
```

## 🚀 How to Run This Project

1. Clone this repository:
```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

2. Navigate to the project folder:
```bash
cd Polynomial-Regression
```

3. Install the required libraries:
```bash
pip install numpy pandas matplotlib scikit-learn jupyter
```

4. Make sure `Position_Salaries.csv` is in the project folder.

5. Open Jupyter Notebook:
```bash
jupyter notebook
```

6. Open `polynomialregression.ipynb` and run all cells.

## 📚 What I Learned
- Basics of Regression Analysis.
- Difference between Linear and Polynomial Regression.
- Feature transformation using PolynomialFeatures.
- Model training using Scikit-learn.
- Data visualization using Matplotlib.
- Making predictions using a trained ML model.

## 👩‍💻 Author
**Kaveri Thalkar**

GitHub: [Kaveri-Thalkar](https://github.com/Kaveri-Thalkar)

---

⭐ If you find this project useful, don't forget to star the repository!
