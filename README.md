# 🌾 Crop Yield Predictor

A Machine Learning project that predicts **crop yield (kg)** based on farm conditions using **Linear Regression**. Built with scikit-learn as part of my Data Science learning journey.

---

## 📝 About This Project

This project builds a **crop yield prediction model** using Linear Regression in Python. It starts by generating a realistic synthetic dataset of 200 farms with features like rainfall, temperature, farm area, fertilizer usage, and soil quality. After exploratory data analysis — scatter plots and correlation checks — the data is split 80/20 into training and testing sets using `train_test_split`. A `LinearRegression` model is then trained on the training set using `model.fit()`, where it learns the mathematical relationship between farm conditions and yield. The trained model is evaluated on the unseen test set using R² score, MAE, and RMSE, and a residual plot is used to verify that prediction errors are random and unbiased. Feature importance is visualized through the model's coefficients to understand which farm conditions impact yield the most. Finally, the model is used to predict yield for a completely new farm it has never seen before — demonstrating the end-to-end ML pipeline from raw data to real prediction.

---

## 📸 Output

![Feature Relationships](feature_relationships.png)
![Model Performance](model_performance.png)
![Feature Importance](feature_importance.png)

---

## 🎯 What It Does

Given information about a farm:
- Rainfall (mm)
- Average Temperature (°C)
- Farm Area (hectares)
- Fertilizer used (kg)
- Soil Quality (1–10 score)

The model **predicts how much crop yield (kg)** that farm will produce.

---

## 📊 Results

| Metric | Value |
|---|---|
| R² Score | ~0.95+ |
| MAE | ~200 kg |
| RMSE | ~250 kg |
| Overfitting | None (train ≈ test score) |

---

## 🛠️ Tech Stack

| Tool | Purpose |
|---|---|
| Python | Core language |
| pandas | Data manipulation |
| numpy | Numerical operations |
| matplotlib | Data visualization |
| seaborn | Statistical plots |
| scikit-learn | Machine learning model |

---

## 🔬 ML Concepts Used

| Concept | What it is |
|---|---|
| Linear Regression | Finds best-fit line through data to predict continuous values |
| Train/Test Split | 80% training, 20% testing — prevents cheating |
| R² Score | How much variance the model explains (1.0 = perfect) |
| MAE | Average absolute error between actual and predicted yield |
| RMSE | Root mean squared error — penalizes large errors more |
| Residual Plot | Checks if model errors are random (good) or have a pattern (bad) |
| Feature Importance | Which features affect yield the most |
| Overfitting Check | Compare train vs test score — big gap = overfitting |

---

## 📁 Project Structure
```bash
ml-crop-predictor/
│
├── crop_yield_predictor.ipynb    # Main ML notebook
├── feature_relationships.png     # EDA scatter plots (auto-generated)
├── model_performance.png         # Actual vs Predicted + Residuals (auto-generated)
├── feature_importance.png        # Feature importance bar chart (auto-generated)
├── requirements.txt              # Dependencies
├── .gitignore                    # Files to ignore
└── README.md                     # This file
```

---

## 🚀 How to Run

**1. Clone the repo**
```bash
git clone https://github.com/anayduggal22/ml-crop-predictor
cd ml-crop-predictor
```

**2. Create virtual environment**
```bash
python -m venv venv
venv\Scripts\activate        # Windows
source venv/bin/activate     # Mac/Linux
```

**3. Install dependencies**
```bash
pip install -r requirements.txt
```

**4. Run the notebook**
```bash
jupyter notebook crop_yield_predictor.ipynb
```

Run all cells in order. Charts will be saved automatically.

---

## 🔍 How It Works
```bash
Raw farm data (rainfall, temp, area, fertilizer, soil)
↓
Exploratory Data Analysis — scatter plots + correlation
↓
Train/Test Split — 80% train, 20% test
↓
LinearRegression().fit(X_train, y_train)
↓
model.predict(X_test) → predicted yields
↓
Evaluate — R², MAE, RMSE, residual plot
↓
Feature importance — which factors matter most?
↓
Predict yield for a brand new unseen farm
```

---

## 📈 What the Charts Show

### Feature Relationships
Scatter plots showing how each feature (rainfall, temperature etc.) relates to crop yield. The correlation value (r) is shown on each chart — closer to 1.0 or -1.0 means stronger relationship.

### Model Performance
- **Left chart** — Actual vs Predicted scatter. Points close to the red dashed line = better predictions.
- **Right chart** — Residual plot. Points randomly scattered around 0 = good model. Pattern visible = model is missing something.

### Feature Importance
Bar chart showing which features the model weighted most heavily using absolute coefficient values.

---

## 🌱 Sample Prediction

```python
new_farm = {
    'rainfall_mm':   1000,
    'temp_avg':      25,
    'area_hectares': 3000,
    'fertilizer_kg': 180,
    'soil_quality':  8
}
# Predicted yield: ~4550 kg
```

---

## 🧠 What I Learned

- How to define features (X) and target (y) for ML
- Train/test split — why you can't test on training data
- How Linear Regression finds the best-fit formula
- Model coefficients — what each feature is worth to the prediction
- R², MAE, RMSE — how to evaluate regression models
- Residual analysis — checking model assumptions
- Overfitting vs underfitting — comparing train and test scores
- Making predictions on completely new unseen data

---

## 👤 Author

**Anay Duggal**
GitHub: [@anayduggal22](https://github.com/anayduggal22)

---

## 📄 License

MIT License — free to use and modify.