# California House Price Prediction 

This is a Machine Learning regression project that predicts the **median house value in California**
using housing-related features.  
The project is designed in a **production-style workflow** with proper data preprocessing,
model training, model persistence, and inference on unseen data.

---

##  Problem Statement
The objective of this project is to predict the `median_house_value` based on features such as:
- Median income
- Housing age
- Total rooms
- Population
- Ocean proximity (categorical feature)

This is a **supervised learning regression problem**.

---

##  Technologies & Tools Used
- Python
- Pandas
- NumPy
- Scikit-learn
- RandomForestRegressor
- Pipeline & ColumnTransformer
- Joblib

---

##  Project Workflow

1. **Dataset Loading**
   - Loaded the California housing dataset (`housing.csv`).

2. **Stratified Train-Test Split**
   - Created income categories using `median_income`.
   - Performed stratified sampling using `StratifiedShuffleSplit`
     to ensure unbiased data distribution.

3. **Data Preprocessing**
   - Numerical features:
     - Missing values handled using median imputation.
     - Feature scaling using `StandardScaler`.
   - Categorical feature:
     - `ocean_proximity` encoded using `OneHotEncoder`.
   - Preprocessing implemented using `Pipeline` and `ColumnTransformer`.

4. **Model Training**
   - Trained a `RandomForestRegressor` on the prepared training data.

5. **Model Persistence**
   - Saved the trained model as `model.pkl`.
   - Saved the preprocessing pipeline as `pipeline.pkl` using Joblib.

6. **Inference on Unseen Data**
   - Test data saved as `input.csv`.
   - Target variable (`median_house_value`) removed before prediction.
   - Predictions generated using the saved model and pipeline.
   - Results stored in `output.csv`.

---

## Project Files

| File Name | Description |
|----------|-------------|
| `main.py` | Training and inference logic |
| `main_old.py` | Model experimentation and evaluation |
| `housing.csv` | Original dataset |
| `input.csv` | Unseen test data (without target) |
| `output.csv` | Predicted house prices |

---

##  How to Run the Project

```bash
python main.py

## Author
**Asmit Singh**
Machine Learning & Data Science Enthusiast
