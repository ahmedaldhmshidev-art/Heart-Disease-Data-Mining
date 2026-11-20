# Heart Disease Data Mining

## Project Overview

This project focuses on analyzing heart disease data using data mining techniques and machine learning algorithms.

The project was developed as an academic project using **Weka** to explore medical data, identify patterns, classify heart disease cases, and discover relationships between medical attributes.

## Dataset

The project uses a Heart Disease Dataset containing medical attributes related to patients.

The dataset includes 14 columns:

- 13 input attributes describing patient information.
- 1 target attribute (`condition`) representing the heart disease status.

### Attributes

| Attribute | Description |
|---|---|
| age | Age |
| sex | Gender |
| cp | Chest pain type |
| trestbps | Resting blood pressure |
| chol | Serum cholesterol |
| fbs | Fasting blood sugar |
| restecg | Resting electrocardiographic results |
| thalach | Maximum heart rate achieved |
| exang | Exercise-induced angina |
| oldpeak | ST depression |
| slope | Slope of the peak exercise ST segment |
| ca | Number of major vessels |
| thal | Thalassemia |
| condition | Heart disease status |

**Dataset file:** `Dataset/heart_disease.csv`

## Tools Used

- Weka
- Machine Learning
- Data Mining
- CSV Dataset

## Data Preprocessing

The following Weka filters were used for data preprocessing:

- **ReplaceMissingValues:** Replacing missing values.
- **NumericToNominal:** Converting numeric attributes into nominal attributes.
- **Discretize:** Converting continuous values into discrete intervals.
- **RemoveUseless:** Removing irrelevant attributes.

## Classification

Four classification algorithms were applied to predict heart disease status:

| Algorithm | Accuracy |
|---|---:|
| Naive Bayes | 84% |
| Logistic Regression | 83% |
| J48 Decision Tree | 82% |
| Random Forest | 81% |

Naive Bayes achieved the highest reported accuracy of 84% among the tested algorithms.

## Clustering

The SimpleKMeans algorithm was used to group similar records without predefined class labels.

The reported results were:

| Cluster | Records | Percentage |
|---|---:|---:|
| Cluster 0 | 190 | 64% |
| Cluster 1 | 107 | 36% |

These clusters represent groups of records with similar characteristics.

## Association Rules

The Apriori algorithm was used to discover relationships between medical attributes.

The experiment used the following settings:

- Minimum Support: 0.10
- Minimum Confidence: 0.90

The analysis explored relationships between attributes such as `thal`, `exang`, `slope`, and `ca`, and the target attribute.

## Conclusion

This project demonstrates the use of data mining techniques in analyzing heart disease data.

It covers data preprocessing, classification, clustering, and association rule mining using Weka.

Among the tested classification algorithms, Naive Bayes achieved the highest reported accuracy of 84%.

## Project Report

The detailed academic report is available in the `Report` directory.

## Disclaimer

This project is for educational and academic purposes only. It is not intended for medical diagnosis or clinical decision-making.