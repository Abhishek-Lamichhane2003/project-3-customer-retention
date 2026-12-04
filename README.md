Project 3: Customer Segmentation, Retention Modeling, and Marketing Allocation

Author: Abhishek Lamichhane

Project Summary

I utilized the dunnhumby Complete Journey dataset to explore consumer shopping behaviors. I aimed to segment the customers, predict customers who would likely churn, and recommend the marketing allocation of a $1 million budget across different types of customers.

Approach and Analysis

- Creating customer-level features
- Application of principal component analysis (PCA)
- Implementation of K-means clustering
- Logistic regression
- Segmentation of customers
- Marketing budget allocation strategy

Conclusion from the Study

The study resulted in three customer segments being identified:

1. Occasional Customer
2. High-Value Loyal Customer
3. Regular Growth Customer

Logistic Regression resulted in an ROC-AUC of approximately 0.846.

Based on the results from the study and the identified customer segments, the following recommendations were given with regard to the allocation of the marketing budget:

- $500,000 to Regular Growth Customers
- $300,000 to Occasional Customers
- $200,000 to High-Value Loyal Customers

To execute the project, open the RStudio project file and launch the Quarto (.qmd) file. Install the R packages, if needed, and press the Render button from within the RStudio interface.

The needed R packages to use the study are the following:

- completejourney
- tidyverse
- tidymodels
- factoextra

## Full Report

The full analysis can be viewed here:

https://abhishek-lamichhane2003.github.io/project-3-customer-retention/project_3_customer_segmentation_retention.html

