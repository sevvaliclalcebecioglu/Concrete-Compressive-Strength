# 📊 Machine Learning & Deep Learning Project

In this project, **Regression** and **Classification** problems were solved using a given dataset.  
Classical **Machine Learning algorithms** were implemented and compared with **Deep Learning (ANN)** approaches.

---

## 🔹 Regression Study

- Linear and tree-based regression models were applied.
- Objective: Predict the target variable with high accuracy.

### 📈 Results
- **R² Score:** `0.85`
- The model successfully explains a large portion of the variance in the target variable.
- The Deep Learning regression model also achieved satisfactory performance.

**Comment:**  
The data structure is suitable for both classical ML and ANN-based regression models.

---

## 🔹 Classification Study (Classical Machine Learning)

The following models were evaluated:
- Logistic Regression  
- Decision Tree  
- Random Forest  
- Gradient Boosting  
- K-Nearest Neighbors (KNN)  
- Naive Bayes  
- AdaBoost  

### 🏆 Best Performing Model
**RandomForestClassifier**

| Metric | Value |
|------|------|
| Accuracy | **0.87** |
| Precision | 0.86 |
| Recall | 0.88 |
| F1-Score | **0.87** |

### 📊 Confusion Matrix
- High True Positive and True Negative values were observed.
- The model effectively distinguishes between classes.

### 📈 ROC–AUC
- A high ROC–AUC score indicates strong class separation ability.
- The model performs well in distinguishing positive and negative classes.

### 🌲 Feature Importance
- Feature importance analysis was conducted using Random Forest.
- Several features were identified as significant contributors to the classification task.

---

## 🔹 Deep Learning (ANN) – Classification

- A multi-layer Artificial Neural Network (ANN) was implemented.
- Sigmoid activation and Binary Crossentropy loss were used.

### ⚠️ Results
- Accuracy is relatively low (~0.36).
- Learning curves indicate that the model failed to learn effectively.

**Possible Reasons:**
- Dataset size and structure are not suitable for deep learning
- Lack of proper feature scaling
- Class imbalance
- Classical ML models are more appropriate for this problem

---

## ✅ Overall Evaluation

- **Regression:** Successful ✅  
- **Classification (Machine Learning):** Highly successful ✅  
- **Classification (Deep Learning):** Underperformed but correctly analyzed ✅  

### 🎯 Final Conclusion
> For this problem, **classical machine learning algorithms** outperformed deep learning approaches.

---

## 📌 Key Takeaways
- Not every problem requires deep learning
- Model selection should be data-driven
- Performance metrics must be evaluated together
