# Mall Customer Segmentation

**Unsupervised Machine Learning • Clustering • Exploratory Data Analysis • Customer Insights**

---

## 📌 Project Overview

This project performs **customer segmentation** using mall customer demographic and spending data. The objective is to identify meaningful customer groups that can support:

- Targeted marketing strategies
- Personalized customer experiences
- Customer behavior analysis
- Revenue optimization

This project demonstrates an end-to-end unsupervised machine learning workflow, including:

- Data exploration and visualization
- Feature preprocessing
- Clustering model development
- Model evaluation
- Business-oriented insight generation

---

## Project Screenshot

![Project Screenshot](screenshot.png)

## 📂 Repository Structure

```
mall-customer-segmentation/
│
├── data/
│   └── Mall_Customers.csv
│
├── notebooks/
│   └── mall_customer_segmentation.ipynb
│
├── requirements.txt
│
├── .gitignore
│
└── README.md
```

---

# 🧪 Dataset Description

The dataset contains customer demographic information and spending behavior collected from mall customers.

| Feature | Description |
|---------|-------------|
| `customer_id` | Unique customer identifier |
| `gender` | Customer gender (Male/Female) |
| `age` | Customer age |
| `annual_income` | Annual income in thousands |
| `spending_score` | Spending score assigned based on customer purchasing behavior |

### Dataset Characteristics

- Total records: **200 customers**
- Missing values: **None**
- Suitable for unsupervised clustering analysis

---

# 🔍 Exploratory Data Analysis (EDA)

The notebook performs detailed exploratory analysis to understand customer behavior and identify hidden patterns.

### Analysis Includes:

- Distribution analysis:
  - Age distribution
  - Annual income distribution
  - Spending score distribution

- Customer demographic analysis:
  - Gender-wise spending patterns
  - Age vs spending behavior
  - Income vs spending behavior

- Statistical visualization:
  - Correlation heatmap
  - Pair plots
  - Feature relationship analysis
  - Subplots comparing demographics with spending behavior

EDA helps identify natural customer groups before applying clustering algorithms.

---

# 🤖 Machine Learning Approach

## 1. Data Preprocessing

Steps performed before clustering:

- Data quality checking
- Missing value validation
- Encoding categorical variables
- Feature selection
- Scaling numerical features

Since clustering algorithms are distance-based, feature scaling is applied to ensure all variables contribute equally.

---

## 2. Clustering Algorithms

### 🔹 K-Means Clustering

Implemented using:

- Elbow Method
- Silhouette Score Analysis

The optimal number of clusters is selected based on clustering performance evaluation.

---

### 🔹 Hierarchical Clustering

Implemented using:

- Agglomerative clustering approach
- Dendrogram visualization
- Cluster relationship analysis

---

# 📊 Cluster Analysis & Business Insights

The generated clusters are interpreted based on:

- Customer age
- Annual income
- Spending behavior

Example customer segments identified:

| Customer Segment | Description |
|-----------------|-------------|
| High Value Customers | High income customers with high spending behavior |
| Potential Customers | Young customers with moderate spending patterns |
| Budget Customers | Lower income customers with limited spending |
| Premium Targets | Customers with strong purchasing potential |

These insights can help businesses design targeted campaigns and personalized offers.

---

# 📈 Key Results

The project successfully:

✅ Identified meaningful customer segments using clustering algorithms  
✅ Compared K-Means and Hierarchical clustering approaches  
✅ Visualized customer groups using 2D cluster plots  
✅ Generated business-focused customer profiles  
✅ Demonstrated a complete unsupervised ML workflow  

---

# 🚀 How to Run the Project

## 1. Clone Repository

```bash
git clone https://github.com/yourusername/mall-customer-segmentation.git

cd mall-customer-segmentation
```

---

## 2. Install Dependencies

```bash
pip install -r requirements.txt
```

---

## 3. Launch Jupyter Notebook

```bash
jupyter notebook notebooks/mall_customer_segmentation.ipynb
```

---

# 🛠️ Technologies & Skills Demonstrated

### Programming

- Python

### Data Processing

- Pandas
- NumPy

### Data Visualization

- Matplotlib
- Seaborn

### Machine Learning

- Scikit-Learn
- K-Means Clustering
- Hierarchical Clustering
- Feature Scaling
- Model Evaluation

### Data Science Concepts

- Exploratory Data Analysis
- Unsupervised Learning
- Customer Analytics
- Business Intelligence
- Machine Learning Workflow

---

# 🔮 Future Improvements

Potential enhancements:

- Implement DBSCAN clustering
- Apply PCA for dimensionality reduction and visualization
- Add cluster performance comparison dashboard
- Deploy an interactive Streamlit application
- Convert notebook workflow into modular Python scripts
- Add automated ML pipeline

---

# 🙌 Acknowledgements

Dataset is widely used for machine learning clustering demonstrations and customer segmentation analysis.

---

## ⭐ If you find this project useful, consider giving it a star!