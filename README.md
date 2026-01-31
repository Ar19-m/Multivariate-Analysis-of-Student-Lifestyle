# Multivariate-Analysis-of-Student-Lifestyle

**1. Project Overview**

This project presents a comprehensive multivariate analysis of student lifestyle data with the objective of understanding relationships between behavioural patterns, academic engagement, and mental well-being. Using statistical analysis, clustering techniques, and linear regression, the study explores how multiple lifestyle factors jointly influence student outcomes rather than relying on isolated variables.

The analysis emphasizes exploratory insights, pattern discovery, and cautious interpretation, acknowledging the complexity of human behaviour and the limitations of linear modelling approaches.

**2. Objectives**

To explore relationships between student lifestyle variables such as study habits, sleep duration, social media usage, stress, and academic performance.

To identify latent lifestyle patterns using unsupervised learning techniques.

To evaluate linear associations between selected variables using regression analysis.

To demonstrate the limitations of univariate and bivariate analysis when applied to complex behavioural data.

**3. Dataset Description**

Source: Kaggle (Student Lifestyle Dataset, Link: https://www.kaggle.com/datasets/adilshamim8/student-depression-dataset)

Size: ~100,000 student records

Nature: Observational and self-reported data

**4. Key Features:**

Study Hours

Social Media Usage

Sleep Duration

Stress Levels

Academic Performance (CGPA)

Mental Health Indicators

Demographic Variables (e.g., Gender)

Note: Since the data is self-reported, results are interpreted as associations rather than causal relationships.

**5. Methodology**

**a. Exploratory Data Analysis (EDA)**

Summary statistics and distribution analysis

Pairwise correlation analysis

Visualization using scatter plots, regression plots, and heatmaps

**Correlation Analysis**

Pearson correlation coefficients used to assess linear relationships

Emphasis on interpretation of effect size rather than statistical significance alone

**Cluster Analysis**

Unsupervised clustering used to identify distinct student lifestyle profiles

Clusters represent behavioural similarity, not performance ranking

Enables holistic understanding of student behaviour beyond pairwise relationships

**Linear Regression**

Regression models applied to examine linear associations between predictors and outcomes

Model assumptions and limitations explicitly acknowledged

Focus on interpretability rather than prediction accuracy

**6. Key Findings**

Social media usage shows no meaningful linear relationship with study hours.

Sleep duration demonstrates a more noticeable association with stress levels.

Academic performance (CGPA) exhibits weak association with stress, indicating influence of non-academic factors.

Cluster analysis reveals heterogeneous lifestyle profiles among students, emphasizing that no single behavioural factor dominates student outcomes.

Linear regression models show limited explanatory power, reinforcing the multifactorial nature of student behaviour. 

**R^^2 = 0.53**

**7. Limitations**

Observational and cross-sectional dataset limits causal inference.

Self-reported data may introduce reporting bias.

Linear models may fail to capture non-linear and interaction effects.

External factors such as socioeconomic status, personal motivation, and institutional differences are not included.

**8. Future Work**

Incorporation of non-linear models (e.g., tree-based models, generalized additive models)

Feature interaction analysis

Longitudinal data analysis to capture temporal dynamics

Expansion of mental health indicators and contextual variables

**9. Technologies Used**

**Programming Language: Python**

**Libraries:**

Pandas, NumPy

Matplotlib, Seaborn

Scikit-learn

tabulate
