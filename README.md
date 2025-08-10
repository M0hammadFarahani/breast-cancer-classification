# 🩺 Breast Cancer Classification

This project uses machine learning to classify breast tumors as **Malignant (M)** or **Benign (B)**.  
The dataset is from Kaggle: [Breast Cancer Wisconsin Data](https://www.kaggle.com/datasets/uciml/breast-cancer-wisconsin-data).

---

## 📂 Steps
1. **Import & Load Data**  
   - Loaded the dataset from Kaggle  
   - Checked the shape and basic statistics

2. **EDA (Exploratory Data Analysis)**  
   - Viewed sample rows  
   - Checked for missing values and data types

3. **Preprocessing**  
   - Encoded the `diagnosis` column (`M` → 1, `B` → 0)  
   - Scaled the features using **StandardScaler**

4. **Model Training & Evaluation**  
   - **Logistic Regression** with **GridSearchCV** → **96% accuracy**  
   - **Random Forest Classifier** → **98% accuracy**
