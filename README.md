# Breast Cancer Recurrence Prediction using SVM

## 📊 Dataset
The dataset contains medical records of breast cancer patients, with features such as:
- **Age**
- **Menopause status**
- **Tumor size**
- **Involved nodes**
- **Node caps**
- **Malignancy degree**
- **Breast side**
- **Breast quadrant**
- **Irradiation**
- **Recurrence (target variable)**

The target variable indicates whether a patient had a **recurrence event** or **no recurrence event**.

## ⚙️ Steps in the Project
1. **Data Preprocessing**
   - Handled categorical features using **One-Hot Encoding** and **Ordinal Encoding**
   - Applied **MinMaxScaler** to normalize features
   - Mapped target variable into binary classes (0 = no recurrence, 1 = recurrence)

2. **Modeling**
   - Used **Support Vector Machine (SVM)** classifier
   - Tried different kernels (`linear`, `poly`, `rbf`)
   - Tuned hyperparameters (`C`, `gamma`, `degree`) with **GridSearchCV**

3. **Evaluation**
   - Evaluated performance with **accuracy score** and **classification report**
   - Final accuracy achieved: **~70%**

## 🛠️ Tools & Libraries
- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib

## 📈 Results
The model achieved a balanced accuracy of ~70% between recurrence and non-recurrence classes, showing the effectiveness of SVM in medical prediction tasks.

---
