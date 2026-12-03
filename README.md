
Global Air Pollution Analysis and Air Quality Classification Using Machine Learning
Author: Ifreador Aziagbe
Project type: Data Science | Exploratory Data Analysis | Multiclass Classification
Project Overview
This project investigates global air pollution patterns and evaluates machine learning models for classifying overall Air Quality Index (AQI) levels using four pollutant-specific AQI subindices. The analysis combines data quality assessment, statistical exploration, visualization, model optimization, baseline comparisons, and sensitivity analysis.

The objective is to understand the relationship between individual pollutant subindices and overall air quality, and to assess how accurately classification models reproduce the six air quality categories.
Key Results
Metric	Random Forest (Champion Model)
Test accuracy	99.91%
Macro F1-score	0.9853
Balanced accuracy	98.40%
Cross-validation macro F1-score	0.9899
Correct classifications	4,689 / 4,693
Incorrect classifications	4


Dataset
The Global Air Pollution dataset contains 23,463 records and 12 variables, including geographic information, overall AQI values and categories, and pollutant-specific AQI values and categories.
Input feature	Description
CO AQI Value	Carbon monoxide AQI subindex
Ozone AQI Value	Ozone (O3) AQI subindex
NO2 AQI Value	Nitrogen dioxide AQI subindex
PM2.5 AQI Value	Fine particulate matter AQI subindex


Target variable: AQI Category

The six target classes are Good, Moderate, Unhealthy for Sensitive Groups, Unhealthy, Very Unhealthy, and Hazardous.

The overall numerical AQI Value is excluded from the model inputs because it directly determines the target category.
Tools and Technologies
- Python and Google Colab
- Pandas and NumPy for data manipulation and statistical analysis
- Matplotlib and Seaborn for data visualization
- Scikit-learn (notebook pins version 1.6.1) for model development, tuning, and evaluation
Methodology
1. Data Profiling and Quality Assessment
- Examine dataset dimensions, geographic coverage, data types, missing values, and duplicate records.
- Check numeric distributions, zeros, negative values, IQR outliers, and the AQI upper cap.
- Evaluate category imbalance and compare source labels with EPA AQI breakpoints.
- Investigate the relationship between overall AQI and the maximum pollutant subindex.
2. Exploratory Data Analysis (EDA)
- Calculate descriptive statistics and compare pollutant distributions.
- Compare average AQI across countries with at least 30 records.
- Visualize geographic coverage and the distribution of AQI categories.
- Construct a Pearson correlation heatmap to examine pollutant relationships.
3. Model Development
- Apply a stratified 80/20 training and testing split using 18,770 training records and 4,693 test records.
- Train Logistic Regression and Random Forest classifiers.
- Use class weighting to address class imbalance and feature scaling within the Logistic Regression pipeline.
- Optimize hyperparameters using GridSearchCV and stratified five-fold cross-validation, with macro F1 as the scoring metric.
- Compare both models with a majority-class baseline and a maximum-subindex rule baseline.
4. Model Evaluation
Assess accuracy, macro F1-score, balanced accuracy, confusion matrices, and class-level precision, recall, and F1-scores. Select the champion using the highest cross-validation macro F1-score.
Model Performance Comparison
Model	CV Macro F1	Test Accuracy	Test Macro F1	Balanced Accuracy	Errors
Logistic Regression	0.8712	93.86%	0.8757	91.33%	288
Random Forest	0.9899	99.91%	0.9853	98.40%	4
Majority-class baseline	N/A	42.34%	0.0992	16.67%	2,706
Maximum-subindex rule	N/A	99.85%	0.9736	96.93%	7


Random Forest achieved the highest validation macro F1-score and was selected as the Champion Model. All four test errors occurred in the Very Unhealthy and Hazardous categories.
Key Findings
- PM2.5 had the strongest correlation with overall AQI (approximately 0.98) and was the most important feature in the Random Forest model.
- The Good and Moderate categories account for most observations, highlighting class imbalance.
- Pakistan, India, and Senegal had the highest average AQI among countries represented by at least 30 records in this dataset.
- Overall AQI equals the maximum pollutant subindex in approximately 99.4% of records.
- Random Forest substantially outperformed Logistic Regression and slightly outperformed the maximum-subindex rule.
Sensitivity Analysis
Two additional checks were performed to assess the robustness of the results:
1. EPA breakpoint labels: Recalculate target categories using EPA breakpoints to address 148 boundary-label discrepancies. Random Forest retained 99.91% accuracy and a macro F1-score of 0.9853.
2. Grouped train/test split: Keep identical four-feature combinations together so that they cannot appear in both training and testing. The notebook reports 100% Random Forest accuracy and a macro F1-score of 1.0000 under this alternative split.
Limitations and Interpretation
- AQI categories are closely related to the pollutant subindices by construction. High classification accuracy should therefore be interpreted as reconstruction of an existing AQI classification rule, not as evidence of future pollution forecasting ability.
- Geographic coverage is uneven, so country averages describe the available observations rather than representative national exposure estimates.
- Rare air quality categories require careful evaluation beyond overall accuracy.
- The dataset does not include date/time fields, limiting temporal analysis and forecasting.
- External validation on independently collected data would be needed before operational use.
How to Run the Project
1. Open the original Python notebook in Google Colab or Jupyter Notebook (once uploaded to this repository).
2. Install the required libraries:
   pip install pandas numpy matplotlib seaborn scikit-learn==1.6.1
3. Upload the dataset (Global air Polution 1.csv, as referenced in the notebook) and update the file path if necessary.
4. Run the notebook cells in order, starting with data loading and profiling, followed by visualization, model training, evaluation, and sensitivity checks.
The PDF notebook export documents the analysis but is not itself executable. The original notebook and dataset are required to reproduce the results.
Conclusion
This project demonstrates an end-to-end data science workflow, including data validation, exploratory analysis, feature interpretation, multiclass classification, hyperparameter optimization, baseline benchmarking, and sensitivity testing. Random Forest achieved the strongest validation performance, while the rule-based comparison provides important context for understanding the exceptionally high classification accuracy.
Author
Ifreador Aziagbe
Data Science | Machine Learning | Data Analytics | Data Visualization
License
The repository code is intended to be shared under the MIT License, subject to the repository's LICENSE file. The source dataset is subject to its own licensing and redistribution terms.
