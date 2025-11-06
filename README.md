# Model Summary – Titanic_Model_JakubZiubinski

## 1. Model overview
- **Algorithm:** Random Forest Classification  
- **Type:** Binary classification  
- **Target:** Survived  
- **Train set size:** 713 rows  
- **Test set size:** 178 rows  
- **Date trained:** 2025-11-06  
- **Backend:** Python (in-memory)  
- **ROC AUC:** 0.860  

---

## 2. Performance metrics
| Metric | Value |
|--------|-------|
| Accuracy | 0.787 |
| Precision | 0.660 |
| Recall | 0.912 |
| F1-score | 0.765 |
| ROC AUC | 0.860 |

---

## 3. Confusion matrix
|              | Predicted: 0 | Predicted: 1 |
|---------------|---------------|---------------|
| **Actual: 0** | TN = 93 | FP = 17 |
| **Actual: 1** | FN = 8 | TP = 60 |

---

## 4. Feature importance
1. Sex  
2. Cabin  
3. Fare  
4. Pclass  
5. Parch  
6. Embarked  

---

## 5. Comments
Model **Random Forest** osiągnął najlepsze wyniki spośród przetestowanych modeli (lepszy od Logistic Regression).  
Uzyskano wysokie **Recall (0.91)**, co oznacza, że model dobrze identyfikuje osoby, które przeżyły katastrofę.  
Najważniejszym czynnikiem wpływającym na przeżycie jest płeć pasażera, a następnie klasa biletu i koszt biletu.

---

**Model name:** `Titanic_Model_JakubZiubinski`  
**Tool:** Dataiku DSS  
**Author:** Jakub Ziubiński
