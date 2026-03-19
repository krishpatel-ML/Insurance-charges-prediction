🏥 Insurance Charges Prediction using Linear Regression

📌 Project Overview

This project aims to predict medical insurance charges based on various factors such as age, BMI, smoking status, and more using a Linear Regression model.

---

📊 Dataset Information

The dataset contains the following features:

- age → Age of the individual
- sex → Gender
- bmi → Body Mass Index
- children → Number of dependents
- smoker → Smoking status (yes/no)
- region → Residential area
- charges → Medical insurance cost (Target Variable)

---

🎯 Objective

To build a machine learning model that can accurately predict insurance charges and understand which factors influence costs the most.

---

⚙️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib / Seaborn
- Scikit-learn

---

🔄 Project Workflow

1. Data Loading
2. Data Preprocessing
   - Handling categorical variables using encoding
3. Exploratory Data Analysis (EDA)
4. Model Building (Linear Regression)
5. Model Evaluation

---

📈 Model Performance

- R² Score: ~0.79
- Adjusted R² Score: ~0.79

👉 The model explains approximately 79% of the variance in insurance charges, indicating good performance.

---

📊 Sample Visualization

- Relationship between actual and predicted values
- Feature impact on insurance charges

---

💡 Key Insights

- Smokers tend to have significantly higher insurance charges
- BMI and age positively influence medical costs
- Number of children has a smaller impact

---

🚀 Future Improvements

- Apply Ridge / Lasso Regression
- Perform advanced feature engineering
- Try non-linear models for better accuracy
- Hyperparameter tuning

---

📂 Project Structure

insurance-charges-prediction/
│
├── insurance.csv
├── insurance_linear_regression.ipynb
├── README.md

---

🤝 Conclusion

This project demonstrates how Linear Regression can be effectively used to predict real-world problems like medical insurance costs. The model performs well and provides meaningful insights into cost-driving factors.

---

⭐ If you like this project

Give it a star ⭐ on GitHub and feel free to contribute!
