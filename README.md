# Marketing Campaign Performance & Probability Analysis

End-to-end marketing campaign data cleaning, exploratory data analysis (EDA), binomial probability simulation, and interactive Power BI dashboard built on 200,000 campaign records.

---

## Project Structure
* **`Data_Overview_and_Features.ipynb`** — Data quality inspection, currency/date type cleaning, and feature engineering (`CTR`, `CPA`, `Revenue`, `Profit`).
* **`EDA.ipynb` & `Business_Analysis.ipynb`** — Univariate/bivariate distributions, correlation matrix analysis, cross-tabulations, and channel/campaign performance breakdowns.
* **`Probability_and_Binomial.ipynb`** — Bernoulli ($n=1$) and Binomial ($n=100, 500$) Monte Carlo simulations evaluating conversion expectations, variability, and observed vs. simulated performance.
* **`Data Quality Audit Log(Marketing Campaign Project).xlsx`** — Structured audit log documenting duplicates, missingness, formatting fixes, and outlier detection.
* **`marketing campaign.pbix`** — Interactive single-page Power BI dashboard with KPI cards, dynamic slicers, and channel/time trend visuals.
* **`raw.zip`** — Compressed dataset archive.

---

## Key Findings & Recommendations
1. **Balanced Performance Across Channels & Segments:** Average ROI (~`5.00`), conversion rate (~`8.01%`), and total profit (~`$2.5B` per campaign type) remain consistent across channels, campaign types, locations, and quarters—indicating no single category should be cut based on group averages alone.
2. **Control High-CPA Outliers:** While average CPA sits around `$634–$648`, extreme right-skewed outliers reach up to `$20,000` due to high ad spend paired with very low conversion counts. Auditing and pausing high-cost, low-converting campaigns will immediately protect margins.
3. **Focus on Conversion Efficiency Over Engagement Score:** Correlation analysis shows `Engagement_Score` has zero linear correlation (`0.00`) with `ROI`, `Revenue`, or `Profit`, whereas improving `Conversion_Rate` directly lowers `CPA` (`-0.46`) and scaling budget on high-ROI campaigns drives `Profit` (`0.69`).
4. **Probability Simulation Insights:** Simulating 1,000 campaigns at $n=100, p=0.10$ closely matched the theoretical expectation ($9.92$ vs. $10.0$, $\text{SD} = 3.01$), showing a `53.7%` probability of reaching at least 10 conversions. Compared against the dataset's observed `8.01%` conversion rate, real campaigns exhibit greater spread ($\text{SD} = 0.0406$ vs. $0.0270$) because individual campaign conversion rates vary between `1%` and `15%`.

---

## Tools Used
* **Python:** `pandas`, `numpy`, `matplotlib`
* **BI & Reporting:** Power BI Desktop, Microsoft Excel
