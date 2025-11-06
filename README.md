#  Internship Assignment – Junior Data Scientist (Trader Behavior Insights)

#  Trader Performance vs Market Sentiment



###  Objective

Analyze the relationship between **trader performance metrics** (from Hyperliquid historical data) and the **Bitcoin Fear/Greed index**, uncovering patterns that reveal how market sentiment influences trading outcomes.


---

###  Datasets Used

1. **Historical Trader Data** – Contains account-level trade information
   Columns include: `Account, Coin, Execution Price, Size USD, Side, Timestamp, Closed PnL, Fee, ...`

2. **Fear/Greed Index Data** – Captures market sentiment over time
   Columns include: `timestamp, value, classification (Fear/Greed), date`

---

###  Steps Performed

1. **Data Cleaning & Preprocessing**

   * Converted timestamps to datetime and normalized to daily.
   * Removed null and duplicate values.
   * Standardized column names for merging.

2. **Feature Engineering**

   * Aggregated trader data by date to compute daily KPIs:

     * `trade_count`, `avg_size_usd`, `sum_pnl`, `avg_pnl`, `avg_fee`
   * Mapped sentiment (`Fear=0`, `Greed=1`) and merged with trader data.

3. **Exploratory Data Analysis (EDA)**

   * Correlation heatmap between sentiment and performance.
   * Time-series plots of `PnL` vs `Fear/Greed value`.
   * Comparison tables: Fear vs Greed days.

4. **Modeling (Optional Bonus)**

   * Logistic Regression model to predict “profitable day” using sentiment and trader stats.
   * Evaluated Accuracy and ROC-AUC scores.

---

###  Key Insights

* **Trader PnL** tends to be higher on **Greed days** (positive market sentiment).
* **Trade count and average size** increase as sentiment becomes more greedy.
* Weak but consistent **positive correlation** between Fear/Greed Index and total PnL.
* Basic classifier using sentiment and daily stats achieves reasonable accuracy in predicting profitable days.

---

### Conclusions

* Market sentiment plays a measurable role in trader behavior and profitability.
* During high “Greed” sentiment, traders increase exposure and risk-taking.
* Future improvement: include Bitcoin price volatility or hourly trade aggregation for finer insights.

---

###  Tech Stack

* **Language:** Python
* **Libraries:** pandas, numpy, matplotlib, seaborn, scikit-learn
* **Environment:** Jupyter Notebook

---

###  Author

**Ankit Kashyap**
 [kashyapankit2003@gmail.com](mailto:kashyapankit2003@gmail.com)
 [LinkedIn](https://www.linkedin.com/in/ankit-kashyap-789772223)
 [GitHub](https://github.com/ankit7469)

---
