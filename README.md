# Heart Disease Data Mining

An academic data mining and machine learning project built with **Weka** to analyze patient records, preprocess clinical attributes, classify heart disease cases, cluster similar patient profiles, and extract association rules.

---

## Project Overview

This project explores a **Heart Disease Dataset** using data mining workflows in **Weka**. It covers end-to-end data preparation, supervised classification, unsupervised clustering, and association rule discovery to uncover patterns and relationships across patient attributes.

---

## Dataset

The dataset (`Dataset/heart_disease.csv`) contains **14 columns** describing patient clinical attributes and heart disease status:

- **13 Input Attributes:** Patient demographic and clinical measurements.
- **1 Target Attribute (`condition`):** Heart disease status.

### Attributes Reference

| Attribute | Description |
| :--- | :--- |
| `age` | Age |
| `sex` | Gender |
| `cp` | Chest pain type |
| `trestbps` | Resting blood pressure |
| `chol` | Serum cholesterol |
| `fbs` | Fasting blood sugar |
| `restecg` | Resting electrocardiographic results |
| `thalach` | Maximum heart rate achieved |
| `exang` | Exercise-induced angina |
| `oldpeak` | ST depression |
| `slope` | Slope of the peak exercise ST segment |
| `ca` | Number of major vessels |
| `thal` | Thalassemia |
| `condition` | Heart disease status (target attribute) |

---

## Data Preprocessing

The following **Weka** filters were applied to clean, transform, and prepare the dataset for modeling:

- **ReplaceMissingValues:** Handles and imputes missing values.
- **NumericToNominal:** Converts numeric attributes into nominal representations where required.
- **Discretize:** Transforms continuous numeric values into discrete intervals.
- **RemoveUseless:** Filters out non-informative or constant attributes.

---

## Experiments & Results

### 1. Classification
Four classification algorithms were evaluated to predict `condition`:

| Algorithm | Accuracy |
| :--- | ---: |
| **Naive Bayes** | **84%** |
| Logistic Regression | 83% |
| J48 Decision Tree | 82% |
| Random Forest | 81% |

**Naive Bayes** achieved the highest accuracy (**84%**) among the evaluated classifiers.

### 2. Clustering (`SimpleKMeans`)
Unsupervised clustering with **SimpleKMeans** grouped records with similar characteristics without class labels:

| Cluster | Records | Share |
| :--- | ---: | ---: |
| **Cluster 0** | 190 | 64% |
| **Cluster 1** | 107 | 36% |

### 3. Association Rules (`Apriori`)
The **Apriori** algorithm was configured with:

- **Minimum Support:** `0.10`
- **Minimum Confidence:** `0.90`

This analysis examined associations involving attributes such as `thal`, `exang`, `slope`, `ca`, and the target attribute (`condition`).

---

## Tools & Technologies

| Category | Tools / Concepts |
| :--- | :--- |
| **Workbench** | Weka |
| **Techniques** | Data Preprocessing, Classification, Clustering, Association Rule Mining |
| **Algorithms** | Naive Bayes, Logistic Regression, J48, Random Forest, SimpleKMeans, Apriori |
| **Data Format** | CSV (`Dataset/heart_disease.csv`) |

---

## Project Report

The full academic report and analysis details are available in the `Report/` directory.

---

## Conclusion

The project demonstrates a practical data mining workflow in **Weka** across preprocessing, classification, clustering, and association rules on clinical heart disease data, with **Naive Bayes** reaching the top classification accuracy at **84%**.

---

## Disclaimer

This project is intended strictly for educational and academic purposes and must not be used for medical diagnosis or clinical decision-making.
