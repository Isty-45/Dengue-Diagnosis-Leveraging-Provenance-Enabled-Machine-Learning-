# A Data-Driven Framework for Dengue Diagnosis

### Leveraging Provenance-Enabled Machine Learning for Enhanced Explainability

An explainable machine learning research project that combines clinical and hematological data analysis, supervised learning, unsupervised learning, and data provenance to support transparent dengue prediction.

## Overview

Dengue is a significant public health concern, particularly in tropical and subtropical regions such as Bangladesh. This project investigates whether machine learning can identify patterns in demographic information and routine blood-test measurements that are associated with dengue status.

The proposed framework integrates exploratory data analysis (EDA), statistical hypothesis testing, K-means clustering, multiple classification algorithms, and Explainable Artificial Intelligence (XAI). LIME and SHAP are used to interpret model predictions, while a provenance graph documents relationships between the training process, important features, and the resulting model.

Among the four evaluated classification models, XGBoost achieved the best reported overall performance, with **84% accuracy and an F1-score of 0.84**. An interactive prediction application demonstrates how the framework can present predictions and model explanations through a user-friendly interface.

> **Research and educational use only:** This project is an experimental machine learning prototype, not a clinically validated diagnostic tool or medical device. It must not be used to diagnose or exclude dengue, determine treatment, or replace clinical evaluation and appropriate laboratory testing.

## Project Objectives

- Investigate the relationship between hematological variables and dengue status.
- Compare machine learning models for dengue-positive versus dengue-negative classification.
- Explore underlying patterns in clinical data using unsupervised learning.
- Improve model transparency using LIME and SHAP.
- Document model-training relationships through data provenance to support traceability and reproducibility.
- Demonstrate an interactive interface for prediction and explanation.
- Establish a foundation for future investigation of dengue severity classification.

## Key Features

| Component | Description |
| :--- | :--- |
| Exploratory data analysis | Investigates distributions, relationships, and patterns in clinical data. |
| Statistical analysis | Evaluates associations or differences between selected variables and dengue status. |
| Unsupervised learning | Applies K-means clustering, the elbow method, and PCA visualization. |
| Supervised learning | Compares SVC, Decision Tree, AdaBoost, and XGBoost classifiers. |
| Explainable AI | Uses LIME for individual explanations and SHAP for feature-level interpretation. |
| Data provenance | Represents the training process, model, selected features, and associated agent as a provenance graph. |
| Prediction application | Accepts feature values and displays a predicted class, positive-class probability, and interactive explanations. |

## Dataset

The project uses publicly available clinical data containing demographic and hematological measurements associated with dengue-positive and dengue-negative cases.

The following 18 variables are shown in the feature-importance analysis:

| Category | Features |
| :--- | :--- |
| Demographic information | Age, gender |
| Red blood cell measurements | Hemoglobin, RBC count, hematocrit (HCT), MCV, MCH, MCHC, RDW-CV |
| White blood cell measurements | Total WBC count, neutrophils, lymphocytes, monocytes, eosinophils |
| Platelet measurements | Total platelet count, plateletcrit (PCT), MPV, PDW |
| Target | Dengue status (positive or negative) |

The supplied project presentation does not identify the exact dataset name, download URL, number of records, train/test partition, or class distribution. These details should be documented alongside the original dataset and experimental code for full reproducibility.

## Proposed Framework

```mermaid
flowchart TD
    A["Clinical and hematological data"] --> B["Exploratory data analysis"]
    B --> C["Statistical hypothesis testing"]
    B --> D["Unsupervised learning: K-means and PCA"]
    C --> E["Feature preprocessing"]
    D --> E
    E --> F["Machine learning model training"]
    F --> G["SVC"]
    F --> H["Decision Tree"]
    F --> I["AdaBoost"]
    F --> J["XGBoost"]
    G --> K["Performance comparison"]
    H --> K
    I --> K
    J --> K
    K --> L["XGBoost: best reported model"]
    L --> M["Explainable AI: LIME and SHAP"]
    F --> N["Training and feature provenance"]
    M --> O["Interactive prediction application"]
    N --> P["Traceability and interpretation"]
```

## Methodology

### 1. Exploratory Data Analysis and Feature Preprocessing

The workflow begins with examining the clinical data, followed by feature preprocessing to prepare the inputs for machine learning. The original presentation does not specify the exact cleaning, imputation, encoding, scaling, or feature-selection configuration.

### 2. Statistical Hypothesis Testing

The study investigates whether selected clinical variables differ between dengue-positive and dengue-negative cases or are associated with dengue status.

| Variable investigated | Test statistic (reported) | p-value (reported) | Interpretation at α = 0.05 |
| :--- | ---: | ---: | :--- |
| Hemoglobin | -0.76 | 0.44 | Fail to reject the null hypothesis |
| Gender | 0.17 | 0.67 | Fail to reject the null hypothesis |
| Age | 277556.5 | Reported as 0 | Reject the null hypothesis |
| Platelet count | -1.48 | 0.13 | Fail to reject the null hypothesis |
| Total WBC count | -0.14 | 6.90 × 10⁻⁹ | Reject the null hypothesis |

Age and total WBC count showed statistically significant relationships under the reported tests. The displayed age p-value of zero is treated as a rounded or underflowed numerical value, not a literal probability of zero. The presentation does not specify the exact tests, multiple-testing correction, or effect-size estimates.

### 3. Unsupervised Learning

K-means clustering was used to investigate whether meaningful structure could be identified without using the dengue labels. The elbow method was examined across candidate cluster counts, and principal component analysis (PCA) was used to visualize the two reported clusters.

| Evaluation metric | Reported result |
| :--- | ---: |
| Silhouette score | 0.10 |
| Davies–Bouldin index | 3.09 |

These results suggest limited cluster separation. The clustering analysis is therefore exploratory and does not establish that the clusters correspond to clinically meaningful dengue categories.

### 4. Supervised Machine Learning

Four classification algorithms were evaluated to compare their predictive performance:

- **Support Vector Classifier (SVC):** A margin-based classification approach.
- **Decision Tree Classifier:** A rule-based model that recursively partitions the feature space.
- **AdaBoost Classifier:** A boosting ensemble that combines sequential weak learners.
- **XGBClassifier (XGBoost):** A gradient-boosted decision tree ensemble designed for tabular prediction tasks.

## Experimental Results

| Model | Accuracy | Precision | Recall | F1-score |
| :--- | ---: | ---: | ---: | ---: |
| Support Vector Classifier | 0.78 | 0.75 | 0.83 | 0.79 |
| Decision Tree Classifier | 0.74 | 0.74 | 0.74 | 0.74 |
| AdaBoost Classifier | 0.81 | 0.77 | **0.89** | 0.83 |
| **XGBoost Classifier** | **0.84** | **0.84** | 0.84 | **0.84** |

**XGBoost achieved the highest reported accuracy, precision, and F1-score, while AdaBoost achieved the highest reported recall.**

The results are reproduced from the supplied project presentation. The evaluation split, averaging method, confidence intervals, cross-validation protocol, and class-specific sensitivity/specificity are not specified; clinical reliability has not been established. The reported classification results concern dengue status, not separately validated severity categories.

## Explainable Artificial Intelligence (XAI)

### LIME — Local Interpretable Model-Agnostic Explanations

LIME explains individual model predictions by approximating the model's behavior around a specific input. It visualizes which feature values contribute toward or against a predicted class, helping users understand how the model arrived at its output.

### SHAP — SHapley Additive exPlanations

SHAP estimates the contribution of features to model outputs and provides a way to summarize their relative influence across samples. The reported SHAP summary plot highlights eosinophils, RBC count, monocytes, total platelet count, and plateletcrit among the most influential variables in the displayed analysis.

These explanations describe model behavior; they do not establish clinical causality or make the predictions medically reliable.

## Data Provenance

The provenance component distinguishes this framework from a prediction-only machine learning workflow. The project demonstrates a graph describing:

- The XGBoost model generated by a training activity.
- Selected important features associated with that activity.
- The user or machine learning engineer associated with the process.
- Relationships such as `used`, `wasGeneratedBy`, `wasAssociatedWith`, and `wasAttributedTo`.

The illustrated provenance graph includes neutrophils, monocytes, eosinophils, RDW-CV, and total platelet count as selected feature entities. This representation supports inspection of model-training relationships.

Provenance contributes to transparency and traceability, but a graph alone does not verify dataset authenticity, ethical approval, or complete experimental reproducibility.

## Interactive Dengue Prediction Application

The project demonstrates an educational web-based application that allows users to:

- Enter demographic and hematological feature values.
- View observed feature ranges as input hints.
- Generate a predicted dengue class.
- Visualize the model's estimated positive-class probability.
- Explore model explanations for the input.

**[Watch the application demonstration video](https://drive.google.com/file/d/1lX5rrE-eHDN_cxPX8MCm3ZGONIvooqiv/view?usp=sharing)**

The displayed probability is a model output, not a calibrated estimate of disease risk or a confirmed diagnosis.

## Technologies and Methods

- **Programming ecosystem:** Python-based machine learning
- **Machine learning:** Support Vector Classifier, Decision Tree, AdaBoost, XGBoost
- **Unsupervised learning:** K-means
- **Dimensionality reduction:** Principal Component Analysis (PCA)
- **Explainable AI:** LIME, SHAP
- **Statistical analysis:** Hypothesis testing
- **Data provenance:** Graph-based representation of training activities, feature entities, models, and agents
- **Deployment:** Interactive web-based prediction prototype

## Getting Started

To reproduce or extend the work:

1. Obtain the original dataset and verify its data-use terms.
2. Obtain the project's notebooks or source code, preprocessing artifacts, and trained model.
3. Set up a Python environment with the dependencies specified in the implementation. Relevant libraries may include pandas, NumPy, scikit-learn, XGBoost, LIME, SHAP, and plotting libraries.
4. Run exploratory analysis, statistical testing, and the clustering experiments.
5. Apply the same documented preprocessing and data partition to each classifier.
6. Train and evaluate the four classification algorithms using the original experimental settings.
7. Generate the LIME and SHAP explanations and the provenance graph.
8. Follow the application-specific launch instructions to run the prediction interface.

Exact package versions, file paths, commands, and the application framework should be specified from the source code; they are not established by the presentation alone.

## Limitations and Future Work

- Conduct external validation using clinical data from multiple hospitals and regions.
- Investigate dengue severity prediction using verified severity labels and separately reported multiclass results.
- Include patient history and additional relevant contextual variables where appropriate.
- Evaluate performance through robust validation, confidence intervals, class-specific sensitivity and specificity, and probability calibration.
- Improve cluster analysis and investigate whether any identified patient groups are clinically meaningful.
- Extend provenance records to include dataset versions, preprocessing operations, data splits, hyperparameters, and model versions.
- Assess fairness, generalizability, and practical usability before any consideration of real-world clinical deployment.

## Project Contributors

Developed as an academic project for **CSE505**.

- Raiyan Gani
- Tasnim Israk Synthia
- Maherun Nessa Isty

## Project Reference

Gani, R., Synthia, T. I., & Isty, M. N. *A Data-Driven Framework for Dengue Diagnosis: Leveraging Provenance Enabled Machine Learning for Enhanced Explainability.* CSE505 academic project presentation.

---

**Research Focus:** Machine Learning · Explainable AI · Data Provenance · Healthcare Data Analytics · Dengue Prediction
