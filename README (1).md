# 🚀 Turbofan Engine Performance Degradation Predictor  
### Early-Warning Fault Detection + Remaining Useful Life (RUL) Forecasting using NASA C-MAPSS (FD001–FD004)

This project develops a **production-grade predictive maintenance system** that detects turbofan engine degradation *before* failure and estimates **Remaining Useful Life (RUL)** using NASA’s C-MAPSS dataset.

It replicates industrial reliability workflows with:

- **Early warning classification**
- **RUL regression forecasting**
- **Threshold tuning for operational optimization**
- **Multi-condition & multi-fault generalization**
- **Robust feature engineering**
- **Leakage-free evaluation**

---

# 🌟 Why This Project Matters

Modern engines degrade silently before failing. Predicting this early enables:

- ✈️ Preventive maintenance  
- 💸 Reduced downtime & cost  
- 🔧 Higher reliability  
- ⚠️ Fewer unexpected failures  

This project demonstrates **ML engineering + domain intuition**, exactly what recruiters look for.

---

# 📁 Project Structure

```
performance-degradation-predictor/
  ├── data/
  │   ├── raw/
  │   └── processed/
  ├── notebooks/
  │   ├── 04_fd001_models.ipynb
  │   ├── 05_fd002_models.ipynb
  │   ├── 06_fd004_models.ipynb
  │   ├── 08_rul_regression.ipynb
  │   └── 09_threshold_tuning.ipynb
  ├── src/
  │   ├── features/
  │   ├── labeling/
  │   └── models/
  └── README.md
```

---

# 🧠 Problem Definition

Turbofan engines degrade over time due to operational stress and wear.  
The goal is to:

### **1. Detect early degradation**
Predict whether the engine is entering a:

- Healthy state (0)  
- Warning window (1 → RUL ≤ 30 cycles)  
- Critical window (2 → RUL ≤ 15 cycles)  

Also provides a simplified **binary alarm system**.

---

### **2. Predict Remaining Useful Life (RUL)**
Forecast the number of cycles before engine failure.

This supports **maintenance scheduling**, a real industrial requirement.

---

# 🔧 Feature Engineering

The system extracts rich time-series features:

- Rolling mean (5 cycles)  
- Rolling standard deviation  
- First-order deltas  
- Normalized cycle counts  
- Leakage-proof train/test splits by engine  

These features generalize across FD001–FD004.

---

# 🧪 Models Trained

### **Classification**
- Random Forest  
- LightGBM  
- XGBoost  
- CatBoost  
- Logistic Regression  

### **Regression**
- LightGBM Regressor (RUL prediction)

All evaluated with ROC-AUC, PR-AUC, recall, precision, and confusion matrices.

---

# 📊 Early Warning Results

| Dataset | ROC-AUC | PR-AUC | Recall | Precision |
|--------|--------:|-------:|-------:|----------:|
| **FD001** | **0.9916** | **0.9631** | 0.85 | 0.91 |
| **FD002** | 0.9877 | 0.9410 | 0.77 | 0.92 |
| **FD004** | 0.9812 | 0.8657 | 0.79 | 0.83 |

### Interpretation

- **FD001:** clean, smooth degradation → near-perfect detection  
- **FD002:** multi-condition → still very strong  
- **FD004:** multi-fault → hardest, still robust  

This demonstrates **true engine-level generalization**.

---

# 🔥 Remaining Useful Life (RUL) Regression

LightGBM Regressor accurately models degradation trends.

### **Error by RUL band:**

- **0–15 cycles:** 3.6  
- **16–30 cycles:** 7.3  
- **31–60 cycles:** 17.1  
- **61–120 cycles:** 29.2  
- **120+ cycles:** 30.8  

### Interpretation

- Most accurate near failure → crucial for maintenance  
- Expected uncertainty far from failure  
- Matches patterns seen in NASA papers  

---

# 🎯 Threshold Tuning (Optimal Alert Trigger)

Thresholds from 0.1 → 0.9 were evaluated.

### **Optimal Threshold:**  
```
0.35
Precision = 0.83
Recall    = 0.91
```

### Confusion Matrix at 0.35
```
[[3334  116]
 [  56  564]]
```

### Interpretation

- False negatives drop drastically  
- Slight increase in false alarms  
- Best trade-off for safety-critical monitoring  

---

# 🧱 System Architecture

```
Raw C-MAPSS Data
        ↓
Preprocessing & Cleaning
        ↓
Feature Engineering
(rolling stats, deltas)
        ↓
Labeling
(warning, critical, RUL)
        ↓
Classification Models
Regression Models
        ↓
Threshold Optimization
        ↓
Evaluation Across FD001–FD004
```

---

# 🏁 Key Takeaways

This project demonstrates:

- ✔ Real-world predictive maintenance  
- ✔ End-to-end ML engineering  
- ✔ Strong cross-condition generalization  
- ✔ RUL forecasting aligned with industry needs  
- ✔ Proper leakage-free evaluation  
- ✔ Threshold tuning for operational reliability  
- ✔ Clean and complete project structure  

Exactly the type of project that stands out to recruiters for roles in:

- Data Science  
- Machine Learning  
- Reliability Engineering  
- Predictive Maintenance  
- MLOps  

---

# 📬 Contact

Feel free to reach out or open an issue if you'd like to discuss improvements or extensions.
