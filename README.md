# Global Air Pollution Analysis and Air Quality Classification Using Machine Learning


This project analyzes air quality data for **23,463 cities in 175 countries**. It profiles and prepares the data, compares air quality across countries, and examines how the different pollutants relate to the overall Air Quality Index (AQI). Two machine learning models then predict a city's AQI category from its pollutant readings.

![Python](https://img.shields.io/badge/Python-3.13-blue) ![scikit-learn](https://img.shields.io/badge/scikit--learn-1.6.1-orange) ![Google Colab](https://img.shields.io/badge/Run%20in-Google%20Colab-yellow)

---

## Project Questions

1. How does recorded air quality differ across countries?
2. Which pollutants are most closely related to the overall AQI?
3. Can a machine learning model predict a city's AQI category from its four pollutant readings, and which model performs best?

---

## Dataset

| Item | Detail |
|---|---|
| Source | [Global Air Pollution Dataset](https://www.kaggle.com/datasets/hasibalmuzdadid/global-air-pollution-dataset) on Kaggle (Al Muzdadid, 2022) |
| Original provider | eLichens (sensor networks combined with Copernicus forecasts) |
| Size | 23,463 rows × 12 columns |
| Fields | Country, City, overall AQI value and category, plus AQI values and categories for CO, ozone, NO₂, and PM2.5 |
| Time coverage | No dates. The file is a single snapshot, not a time series. |

> **Note:** The CSV is not included in this repository. Download it from Kaggle and upload it when the notebook asks.

---

## Repository Contents

| File | Description |
|---|---|
| `Global_Air_pollution_Analysis.ipynb` | Complete Google Colab notebook (Assignments 2–5) |
| `Global_Air_Pollution_Final_Report.docx` | Final capstone report |
| `README.md` | This file |

---

## How to Run

1. Download the dataset CSV from [Kaggle](https://www.kaggle.com/datasets/hasibalmuzdadid/global-air-pollution-dataset).
2. Open the notebook in [Google Colab](https://colab.research.google.com/) (**File → Upload notebook**).
3. Run the first cell, which installs scikit-learn 1.6.1.
4. Choose **Runtime → Restart session**, then **Runtime → Run all**.
5. Upload the CSV when prompted.

Installing scikit-learn 1.6.1 makes the model results match the report exactly.

---

## Methods

**Data profiling and preparation.** I checked missing values, duplicates, outliers (IQR rule), class imbalance, and whether each category label matches the EPA AQI breakpoints.

**Exploratory analysis.** I calculated descriptive statistics, compared country means (countries with at least 30 records), and built a Pearson correlation heatmap.

**Modeling.**
- **Target:** AQI category (6 classes: Good → Hazardous)
- **Inputs:** CO, ozone, NO₂, and PM2.5 AQI values. The overall AQI value is excluded to avoid target leakage.
- **Split:** stratified 80/20 (18,770 training records, 4,693 test records), random seed 42
- **Validation:** 5-fold stratified cross-validation, tuned on macro F1
- **Models:**
  - Multinomial logistic regression, with scaling, balanced class weights, and C tuned over 1, 10, and 100
  - Random forest, with 200 trees, balanced subsample weights, and depth and leaf size tuned

---

## Key Results

### Exploratory findings
- Overall AQI: mean **72.01**, median **55**
- PM2.5 is the dominant pollutant. It sets the overall AQI in **78.3%** of cities and has the strongest correlation with it (**r = 0.984**).
- Among countries with 30+ records, **Pakistan** has the highest mean AQI (178.79), followed by **India** (152.96).

### Model comparison (test set, 4,693 records)

| Model | CV Macro F1 | Test Accuracy | Test Macro F1 | Errors |
|---|---|---|---|---|
| Logistic regression | 0.8712 | 93.86% | 0.8757 | 288 |
| **Random forest (champion)** | **0.9899** | **99.91%** | **0.9853** | **4** |
| Majority-class baseline | — | 42.34% | 0.0992 | 2,706 |
| Maximum subindex rule | — | 99.85% | 0.9736 | 7 |

**The random forest is the champion model.** It had the highest validation and test scores and was much more accurate on the rare, high-risk categories (Very Unhealthy and Hazardous). PM2.5 accounted for **79.92%** of its feature importance.

### Sensitivity checks

| Check | Logistic Regression | Random Forest |
|---|---|---|
| EPA-recalculated labels | 93.69% | 99.91% |
| Grouped split (new input combinations only) | 92.89% | 100.00% |

---

## Limitations

- The data has no dates, so it cannot show trends or support forecasts.
- Countries contribute very different numbers of records, so country means are not national estimates.
- The AQI category is defined from the pollutant values themselves, which is why accuracy is so high. A simple "highest pollutant" rule reaches 99.85% without any training.
- 141 records have an overall AQI higher than all four listed pollutants, and the cause is not documented.

---

## Tools

Python · pandas · NumPy · Matplotlib · Seaborn · scikit-learn · Google Colab

---

## References

- Al Muzdadid, H. (2022). *Global air pollution dataset* [Data set]. Kaggle. https://www.kaggle.com/datasets/hasibalmuzdadid/global-air-pollution-dataset
- Breiman, L. (2001). Random forests. *Machine Learning, 45*(1), 5–32. https://doi.org/10.1023/A:1010933404324
- Pedregosa, F., et al. (2011). Scikit-learn: Machine learning in Python. *Journal of Machine Learning Research, 12*, 2825–2830.
- U.S. Environmental Protection Agency. *Technical assistance document for the reporting of daily air quality: The Air Quality Index (AQI)*. AirNow.



---

## Author

**Ifreador Aziagbe**

