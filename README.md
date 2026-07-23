# 🏠 House Price Prediction using Linear Regression | Machine Learning Project

> **Artificial Intelligence & Machine Learning Internship – Task 1**

![Python](https://img.shields.io/badge/Python-3.11-blue?logo=python)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-Machine%20Learning-orange?logo=scikitlearn)
![Jupyter Notebook](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter)
![License](https://img.shields.io/badge/License-Educational-green)

---

## 📖 Project Overview

This project implements a **Linear Regression** model to predict **California house prices** using the **California Housing Dataset** provided by Scikit-learn. It demonstrates the complete Machine Learning workflow, including data loading, exploratory data analysis (EDA), data preprocessing, model training, prediction, performance evaluation, visualization, and model saving.

The project was completed as part of an **Artificial Intelligence & Machine Learning Internship (Task 1)** to gain practical experience in building and evaluating regression models using Python and Scikit-learn.

---

## ✨ Features

- 📊 Exploratory Data Analysis (EDA)
- 🧹 Data Preprocessing
- 📈 Feature Analysis and Visualization
- 🤖 Linear Regression Model Training
- 📉 Model Evaluation using MAE, RMSE & R² Score
- 📷 Correlation Heatmap and Feature Histograms
- 💾 Trained Model Saved using Pickle
- 🏡 House Price Prediction Script
- 📑 Detailed Project Report

---

## 🛠️ Technologies Used

| Technology | Purpose |
|------------|---------|
| Python | Programming Language |
| Jupyter Notebook | Development Environment |
| Pandas | Data Loading & Analysis |
| NumPy | Numerical Computation |
| Matplotlib | Data Visualization |
| Seaborn | Statistical Visualization |
| Scikit-learn | Machine Learning Algorithms |
| Pickle | Model Serialization |

---

# 📂 Dataset

**Dataset Name:** California Housing Dataset

**Source:** `fetch_california_housing()` from Scikit-learn

The California Housing Dataset contains housing information collected from different districts in California. It is widely used for learning and implementing regression algorithms.

### Dataset Information

| Property | Value |
|----------|------:|
| Total Records | 20,640 |
| Input Features | 8 |
| Target Variable | Median House Value |

### Input Features

- Median Income
- House Age
- Average Rooms
- Average Bedrooms
- Population
- Average Occupancy
- Latitude
- Longitude

### Target Variable

**Median House Value**

---

# ⚙️ Machine Learning Workflow

```text
Load California Housing Dataset
            │
            ▼
Exploratory Data Analysis (EDA)
            │
            ▼
Data Preprocessing
            │
            ▼
Feature Selection
            │
            ▼
Train-Test Split
            │
            ▼
Linear Regression Model
            │
            ▼
House Price Prediction
            │
            ▼
Model Evaluation
            │
            ▼
Visualization of Results
            │
            ▼
Save Trained Model
```

---

# 📊 Exploratory Data Analysis (EDA)

Exploratory Data Analysis was performed to understand the dataset before training the model. Various statistical summaries and visualizations were used to identify feature relationships, distributions, and potential patterns within the data.

The following analyses were performed:

- Dataset Overview (`head()`)
- Dataset Information (`info()`)
- Statistical Summary (`describe()`)
- Correlation Analysis
- Feature Distribution Analysis

### Correlation Heatmap

The correlation heatmap illustrates the relationship between all numerical features in the dataset. Strong positive and negative correlations help understand how different variables influence house prices.

![Correlation Heatmap](Photos/correlation_heatmap.png)

---

### Feature Histograms

Feature histograms display the distribution of every numerical feature in the dataset. These visualizations help identify skewness, spread, and overall data distribution.

![Feature Histograms](Photos/feature_histograms.png)

---
# 🤖 Model Training

The dataset was divided into **training** and **testing** sets using an **80:20 ratio**. This approach allows the model to learn from the majority of the data while evaluating its performance on unseen samples.

The **Linear Regression** algorithm from the **Scikit-learn** library was used to train the predictive model. Linear Regression establishes a linear relationship between the input features and the target variable, making it an ideal baseline algorithm for regression problems.

The trained model was then used to predict house prices on the testing dataset and evaluate its performance using standard regression metrics.

---

# 📈 Model Evaluation

The performance of the Linear Regression model was evaluated using three widely used regression metrics.

| Metric | Description |
|---------|-------------|
| **Mean Absolute Error (MAE)** | Measures the average absolute difference between actual and predicted values. Lower values indicate better performance. |
| **Root Mean Squared Error (RMSE)** | Measures the square root of the average squared prediction errors. Lower values indicate a more accurate model. |
| **R² Score** | Represents how well the model explains the variance in the target variable. Higher values indicate better model performance. |

## 📊 Model Performance

| Evaluation Metric | Value |
|-------------------|------:|
| Mean Absolute Error (MAE) | **0.5332** |
| Root Mean Squared Error (RMSE) | **0.7456** |
| R² Score | **0.5758** |

The evaluation results indicate that the Linear Regression model successfully captures the relationship between housing features and house prices, providing a reliable baseline for prediction.

---

# 📉 Results

## Actual vs Predicted Values

The following graph compares the actual house prices with the values predicted by the Linear Regression model. A close alignment between the two indicates better prediction performance.

![Actual vs Predicted](Photos/actual_vs_predicted.png)

---

## Residual Plot

The residual plot illustrates the prediction errors made by the model. A random distribution of residuals around zero suggests that the Linear Regression model fits the data reasonably well without significant systematic errors.

![Residual Plot](Photos/residual_plot.png)

---

# 📁 Project Structure

```text
house-price-prediction-linear-regression/
│
├── Photos/
│   ├── correlation_heatmap.png
│   ├── feature_histograms.png
│   ├── actual_vs_predicted.png
│   └── residual_plot.png
│
├── task1_ml_linear_regression.ipynb
├── predict_house_price.py
├── house_price_model.pkl
├── AI_Internship_Task1_Report.pdf
├── requirements.txt
├── README.md
└── LICENSE
```

---

# 🚀 Installation

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/<your-github-username>/house-price-prediction-linear-regression.git
```

Replace `<your-github-username>` with your GitHub username.

### 2️⃣ Navigate to the Project Directory

```bash
cd house-price-prediction-linear-regression
```

### 3️⃣ Install Required Dependencies

```bash
pip install -r requirements.txt
```

### 4️⃣ Launch Jupyter Notebook

```bash
jupyter notebook
```

Open the notebook:

```text
task1_ml_linear_regression.ipynb
```

Run all cells sequentially to reproduce the results.

---

# 💻 Usage

After training the model, you can use the provided prediction script to estimate house prices based on user input.

Run:

```bash
python predict_house_price.py
```

Enter the requested housing feature values, and the model will predict the estimated median house price.

---
# 📦 Requirements

Install all the required Python libraries using:

```bash
pip install -r requirements.txt
```

The `requirements.txt` file contains all the dependencies needed to run this project successfully.

---

# 📚 Learning Outcomes

Through this project, I gained practical experience in the following Machine Learning concepts:

- Understanding the complete Machine Learning workflow
- Performing Exploratory Data Analysis (EDA)
- Data preprocessing and feature selection
- Implementing Linear Regression using Scikit-learn
- Training and testing Machine Learning models
- Evaluating regression models using MAE, RMSE, and R² Score
- Visualizing data with Matplotlib and Seaborn
- Saving and loading trained models using Pickle
- Organizing and documenting projects using Git and GitHub

---

# 🚀 Future Improvements

The current implementation serves as a strong baseline model. Future enhancements may include:

- Implementing advanced regression algorithms such as Random Forest Regression and XGBoost
- Performing hyperparameter tuning for improved performance
- Applying feature engineering techniques
- Building an interactive web application using Streamlit or Flask
- Deploying the model on cloud platforms for real-time predictions
- Comparing multiple Machine Learning algorithms for better accuracy

---

# 🌟 Repository Highlights

✔️ End-to-End Machine Learning Project

✔️ California Housing Dataset

✔️ Data Preprocessing & Exploratory Data Analysis

✔️ Linear Regression Implementation

✔️ Performance Evaluation using MAE, RMSE & R² Score

✔️ Correlation Heatmap & Feature Distribution Visualization

✔️ Trained Model Saved using Pickle

✔️ House Price Prediction Script

✔️ Detailed Internship Report Included

✔️ Beginner-Friendly Project Structure

---

# 🤝 Contributing

Contributions, suggestions, and improvements are welcome.

If you would like to improve this project:

1. Fork the repository.
2. Create a new feature branch.
3. Commit your changes.
4. Push your branch.
5. Open a Pull Request.

---

# 👨‍💻 Author

**Ujjwal Bhardwaj**

**B.Tech – Computer Science & Engineering**

Institute of Technical Education and Research (ITER)

Siksha 'O' Anusandhan (SOA) University

📧 Email: *ujjbhardwaj1ub@gmail.com*

🔗 GitHub: https://github.com/ujjbhardwaj1ub-stack/linear-regression-house-price-prediction.git<ujjbhardwaj1ub-stack>

---

# 🙏 Acknowledgements

This project was developed as part of the **Artificial Intelligence & Machine Learning Internship – Task 1**.

Special thanks to:

- Scikit-learn Developers
- Python Community
- Pandas Development Team
- NumPy Development Team
- Matplotlib & Seaborn Contributors

for providing excellent open-source tools that made this project possible.

---

# 📄 License

This project is developed for **educational and internship purposes**.

You are welcome to use, study, and modify the project for learning purposes with appropriate attribution.

---

## ⭐ If you found this project useful, consider giving it a Star on GitHub!

Your support is greatly appreciated and motivates further learning and development.

---

> **Made with ❤️ using Python, Scikit-learn, and Jupyter Notebook**