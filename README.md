# Credit Card Fraud Detection & Risk Analytics

An end-to-end business analytics and machine learning portfolio project focused on identifying potentially fraudulent card transactions and translating model outputs into practical risk-monitoring insights.

## 1. Business Problem

Financial institutions process large volumes of card transactions, while only a small proportion may be fraudulent. The challenge is to identify suspicious activity without unnecessarily disrupting legitimate purchases.

This project analyzes historical transaction behavior and builds a supervised machine-learning classification workflow to flag potentially fraudulent transactions for further review.

## 2. Proposed Business Solution

The project uses historical transaction data to:

1. Explore fraud distribution and transaction behavior.
2. Examine patterns by transaction amount, merchant category, transaction time, and geography.
3. Engineer time-based and behavioral features.
4. Train and compare Logistic Regression and Random Forest classifiers.
5. Evaluate model performance using precision, recall, F1-score, ROC-AUC, PR-AUC, and a confusion matrix.
6. Present key monitoring indicators and model results in a Power BI dashboard.

**Intended use:** A portfolio decision-support prototype to help risk analysts prioritize potentially suspicious transactions. It does not authorize, decline, or block live transactions.

## 3. Dataset

- **Source:** Kaggle – Credit Card Fraud Detection dataset by Kartik2112.
- **Files:** `fraudTrain.csv` and `fraudTest.csv`.
- **Target:** `is_fraud` (`0` = legitimate, `1` = fraudulent).
- **Training source file:** 1,296,675 rows.
- **Testing source file:** 555,719 rows.
- **Selected training sample:** 100,000 rows.
- **Selected testing sample:** 30,000 rows.

The original training file contains 7,506 fraudulent transactions and 1,289,169 legitimate transactions (approximately 0.58% fraud). Fraud is therefore a rare class, making accuracy alone an insufficient evaluation metric.

The notebook uses stratified sampling separately within the supplied training and testing files, retaining each file's class proportion. The test file remains separate from model fitting.

> The dataset is public and synthetic. Results from this project should not be assumed to represent the behavior or performance of a live card network.

## 4. Tools & Technologies

- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- Jupyter Notebook
- Power BI Desktop
- DAX

## 5. Project Workflow

### Data understanding and preparation
- Loaded only the columns needed for analysis and modeling.
- Inspected data types, missing values, duplicates, and target distribution.
- Created manageable stratified samples from the provided train and test files.

### Exploratory Data Analysis
The executed training-sample analysis found:

- **Transaction amount:** Average amount was approximately 67.21 for legitimate transactions and 527.78 for fraudulent transactions.
- **Merchant category:** Shopping Net had the highest observed category fraud rate (about 1.81%), followed by Misc Net (about 1.52%) and Grocery POS (about 1.39%).
- **Transaction hour:** The highest observed hourly fraud rates were at 11 PM (about 2.94%) and 10 PM (about 2.81%).
- **Geography:** Alaska had the highest observed state fraud rate in the filtered state analysis (about 2.44%), based on 164 sampled transactions.

These are descriptive findings from the selected sample, not evidence that a category, hour, or location causes fraud. Rates should be interpreted alongside transaction volume and validated on additional data.

### Feature engineering
The notebook derives:
- Transaction hour
- Day of week
- Month
- Cardholder age at transaction time
- Approximate distance between cardholder and merchant coordinates (km)

The model uses 17 features, including transaction amount, merchant/category and geographic attributes. The target and selected direct identifier/date fields are excluded from the feature matrix.

### Preprocessing
A Scikit-learn pipeline applies:
- Median imputation and standard scaling for numerical features.
- Most-frequent imputation and one-hot encoding for categorical features.
- `handle_unknown="ignore"` and `min_frequency=20` for categorical encoding.
- Class weighting to give greater importance to the minority fraud class.

### Model development
Two supervised classification models are compared:

1. **Logistic Regression** – baseline classification model.
2. **Random Forest** – tree-based ensemble model.

The model comparison uses the same sampled test set. The selected model is the one with the higher Average Precision (PR-AUC) in this experiment. The classification threshold is the default 0.50.

## 6. Model Results

| Metric | Logistic Regression | Random Forest |
|---|---:|---:|
| Precision | 3.72% | 22.74% |
| Recall | 39.66% | 67.24% |
| F1-score | 6.80% | 33.99% |
| ROC-AUC | 78.53% | 92.06% |
| PR-AUC (Average Precision) | 3.49% | 48.94% |

**Selected model: Random Forest**

Random Forest achieved higher precision, recall, F1-score, ROC-AUC, and PR-AUC than Logistic Regression on this sampled test set.

### Random Forest confusion-matrix summary

| Outcome | Count |
|---|---:|
| True positives (fraud correctly flagged) | 78 |
| False positives (legitimate transactions flagged) | 265 |
| False negatives (fraud not flagged) | 38 |
| True negatives (legitimate transactions correctly identified) | 29,619 |

The model identified 78 of the 116 actual fraudulent transactions in the test sample, giving 67.24% recall. Its 22.74% precision means that some flagged transactions were legitimate. This highlights the trade-off between fraud detection and unnecessary customer disruption.

## 7. Model Interpretation

The Random Forest feature-importance output ranked transaction amount (`amt`) and transaction hour among the leading features. Merchant category indicators and other transaction/geographic attributes also appeared among the top features.

Feature importance describes the model's predictive use of variables; it does not establish causation or prove that a feature is a fraud driver.

## 8. Power BI Dashboard

The Power BI report provides an executive-style view of:

- Total transactions
- Actual fraud cases
- Predicted fraud cases
- Fraud recall
- False positives
- Fraudulent transactions by merchant category
- Fraudulent transactions by hour of day
- Transaction distribution by model-assigned risk band
- Logistic Regression vs Random Forest performance

The risk bands are illustrative groupings of predicted probabilities (Low, Medium, High). They are not calibrated business risk grades or confirmed fraud labels.

## 9. Business Recommendations

- Use model scores to help prioritize suspicious transactions for analyst review rather than automatically decline transactions.
- Monitor fraud rates by merchant category and transaction time while considering the number of transactions in each group.
- Review false positives to understand where legitimate customer activity may be unnecessarily flagged.
- Select decision thresholds based on the relative cost of false positives and false negatives, operational review capacity, and customer impact.
- Monitor precision, recall, PR-AUC, and changes in transaction behavior over time.
- Validate the workflow on larger, representative, time-aware data before considering any operational use.

## 10. Limitations

- The dataset is public and synthetic and may not represent a real card network's transaction patterns.
- Manageable samples were used to keep model training practical.
- The test sample contains 116 fraudulent transactions, so performance estimates have uncertainty.
- The default 0.50 classification threshold was used; threshold optimization was not implemented.
- No real-time transaction processing, authorization integration, production deployment, or live fraud controls are included.
- The model and dashboard are prototypes and require further validation, governance, and monitoring before real-world use.

## 11. Future Improvements

- Tune the classification threshold using business costs and precision-recall trade-offs.
- Validate with larger and time-based holdout samples.
- Add transaction velocity and customer-level behavioral features where suitable data is available.
- Evaluate additional models such as gradient boosting.
- Monitor model drift and performance over time.
- Incorporate analyst feedback and investigation outcomes.

## 12. Repository Structure

```text
Credit_Card_Fraud/
│
├── dataset/
│   ├── fraudTrain.csv
│   └── fraudTest.csv
│
├── notebooks/
│   └── Credit_Card_Fraud_Risk_Analytics.ipynb
│
├── powerbi/
│   └── credit_card_fraud.pbix
│
├── fraud_dashboard_data.csv
├── model_metrics.csv
└── README.md
```

Dataset files are not included in this README. Check the dataset's Kaggle terms and conditions before redistributing the CSV files. If you publish the repository, consider linking to the Kaggle dataset rather than committing large raw data files.

## 13. How to Run

1. Clone or download this repository.
2. Download the Kaggle dataset and place `fraudTrain.csv` and `fraudTest.csv` in the `dataset/` folder.
3. Open `notebooks/Credit_Card_Fraud_Risk_Analytics.ipynb` in Jupyter Notebook or VS Code.
4. Ensure the required Python packages are installed.
5. Run the notebook cells in order.
6. The notebook exports `fraud_dashboard_data.csv` and `model_metrics.csv` for Power BI.
7. Open `powerbi/credit_card_fraud.pbix` in Power BI Desktop. If the CSV paths have changed, update the data source paths.

### Python dependencies

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

## Disclaimer

This is an educational portfolio project using a public dataset. It is not affiliated with, endorsed by, or developed for American Express or any other financial institution. It does not constitute a production fraud detection system or financial advice.
