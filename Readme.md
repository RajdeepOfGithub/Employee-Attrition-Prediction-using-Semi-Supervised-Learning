# Employee Attrition Prediction (Semi-Supervised Learning)

This project explores predicting **employee attrition** in organizations when **very few labeled examples** are available.  
Instead of relying on a large labeled dataset, the approach uses **unsupervised clustering + limited SME input** to generate pseudo-labels, followed by training traditional ML classifiers.  

---

## Aim
- Address the challenge of predicting attrition with **minimal labeled data**.  
- Demonstrate that **semi-supervised learning** can achieve high accuracy in real-world HR analytics settings.  

---

##️ Methodology
### 1. Unsupervised Labeling
- Applied **KMeans clustering (k=500)** on **500K+ employee records**.  
- Queried a **Subject Matter Expert (SME)** for 500 representative labels (Stay/Leave).  
- Propagated these labels to create a pseudo-labeled dataset.  

### 2. Preprocessing & Feature Engineering
- Implemented a custom preprocessing pipeline (`CustomPreprocessor`):
  - Salary Growth (`Salary - PreviousSalary`)
  - Review Gap (`SupervisorReview - SelfReview`)
  - YearsWorked capping (3–11 years)
  - Distance mapping, one-hot encoding, scaling  

### 3. Model Training & Evaluation
- Benchmarked multiple classifiers:
  - **Logistic Regression**
  - **XGBoost**
  - **Random Forest**
- Final production model: **Random Forest**  
  - **F1 = 0.77**, **Precision = 0.87**, **Recall = 0.69**  

---

## Results
- Demonstrated strong performance with **minimal SME supervision**.  
- **Random Forest** outperformed other models, achieving:
  - **F1 = 0.77**
  - **Precision = 0.87**
  - **Recall = 0.69**

---
