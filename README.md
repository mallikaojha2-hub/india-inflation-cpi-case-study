# India CPI Inflation Case Study (2013–2023)

## Overview
In India, the Consumer Price Index (CPI) measures retail inflation using a fixed basket of goods and services consumed by an average household—spanning food and beverages, clothing, housing, fuel and light, transportation, medical care, education, and recreation. CPI is calculated by comparing the general price level during a specific period against a base year.

## Dataset Description
* **Source:** Government of India (GoI) CPI inflation index dataset (`January 2013 – May 2023`, plus a 12-month window ending `November 2023` for Question 3).
* **Index Structure:** Each value represents the relative price index for a given month and category rather than a direct currency price level (CPI values measure relative price changes over time and should not be summed across different months to derive cumulative price levels).
* **Missing Values:** Handled using appropriate imputation techniques (such as moving averages) where required.
* **Coverage:**
  * **CPI-U (Urban):** Reflects spending patterns for urban consumers.
  * **CPI-R (Rural):** Reflects spending patterns for rural consumers.
  * **General Index:** Represents overall combined inflation across all categories for a given month.

## Techniques & Tools Used
* **Microsoft Excel (Microsoft 365):** Data cleaning, modeling, and analysis
* **Power Query:** Unpivoting wide-format monthly index data for structured analysis
* **PivotTables & PivotCharts:** Multi-dimensional aggregation, YoY/MoM calculations, and trend visualization
* **Interactive Slicers:** Dynamic filtering by category and sector (`Rural`, `Urban`, `Rural + Urban`)
* **Statistical Correlation:** Month-over-Month (MoM) correlation analysis against global Brent Crude oil prices

---

## Business Questions & Key Findings

### 1. Category Contribution to CPI
**Business Question:** Select the category with the highest contribution toward CPI calculation.

**Conclusion:**
* From January 2013 to May 2023 (Rural + Urban combined), **Food & Beverages** holds the largest share of the total (**52.48%**), followed by **Clothing & Footwear** and **Housing & Energy**.
* *Methodology Note:* In this unweighted dataset, Food & Beverages carries a higher share due to category granularity—it comprises **12 subcategories** compared to 1–3 subcategories in other major groups (for benchmark reference, MoSPI's official CPI-Combined basket assigns Food & Beverages a **45.86%** weight).
* Post-COVID reopening demand combined with unseasonal heatwaves and erratic monsoons in India triggered sharp price spikes across **Spices (+12.87%)**, **Footwear (+11.44%)**, and **Clothing (+9.27%)**.
* An interactive YoY line chart with slicers is included to explore each category individually or compare categories side by side.

---

### 2. Year-over-Year (YoY) CPI Trend (Rural + Urban Combined)
**Business Question:** How has Year-over-Year (YoY) CPI inflation trended across the combined Rural + Urban General Index from January 2013 to May 2023, and which period experienced the sharpest inflation surge?

**Conclusion:**
* Unlike the category-level breakdown above, the combined General Index tracks aggregate YoY inflation across all categories together.
* Overall inflation peaked in **2022**, driven by the **Russia–Ukraine conflict** (beginning February 2022), which severely disrupted global supply chains for crude oil, fertilizers, wheat, and edible oils.

---

### 3. Food & Beverages Deep Dive (12-Month Window Ending November 2023)
**Business Question:** India's retail inflation reached a 3-month high of **5.55%** in November 2023, largely driven by a sharp rise in food prices. This analysis examines the 12-month period ending November 2023 to identify which food subcategories drove the surge and which helped offset it.

**Conclusion:**
* Within Food & Beverages over the 12-month window, Month-over-Month (MoM) inflation peaked in **June 2022 (+1.04%)** and reached its lowest point in **February 2023 (-0.66%)**.
* **Primary Drivers:** **Spices** was the largest contributor to net food inflation, rising **+33.10 index points** (**53.22%** share of net food inflation), followed by **Cereals & Products** (**+19.60 points**, **31.51%**) and **Milk & Products** (**+14.60 points**, **23.47%**). Severe domestic supply shortages and erratic weather across major spice-producing belts (jeera/cumin, turmeric, dry red chillies, and coriander) drove double-digit spice inflation during 2022–2023.
* **Offsetting Factors:** Price surges were partially offset by deflation in **Oils & Fats** (**-32.40 points**, **-52.09%**) and **Vegetables** (**-13.90 points**, **-22.35%**). Global edible oil prices (palm, soybean, sunflower) had surged to record highs in 2021–early 2022 following Indonesian palm oil export restrictions, before plunging in late 2022 and 2023 as export restrictions eased and the Indian government slashed import duties on crude edible oils to zero/near-zero.

---

### 4. COVID-19 Impact Across Pandemic Milestones
**Business Question:** How did COVID-19 affect monthly CPI inflation across key pandemic milestones (Pre-COVID, COVID Lockdown, and Post-COVID)?

**Conclusion:**
* **Pre-COVID (`Mar 2019 – Feb 2020`):** General Index averaged **+0.58%/mo**, led by **Food & Beverages (+0.77%/mo)**. Unseasonal late-monsoon rains in late 2019 damaged *kharif* crops and triggered sharp spikes in vegetable (especially onion), pulse, and dairy prices, pulling the overall index higher due to food's dominant weight in the CPI basket.
* **COVID Year 1 Lockdown (`Mar 2020 – Feb 2021`):** General Index moderated to **+0.41%/mo**, led by **Health & Personal Care (+0.60%/mo)** amid heightened medical and hygiene demand during lockdowns.
* **Post-COVID (`Mar 2021 – Feb 2022`):** General Index accelerated to **+0.49%/mo**, driven by reopening demand and supply chain bottlenecks—led by **Clothing & Footwear (+0.75%/mo)** and **Essentials (+0.56%/mo)**.

---

### 5. Global Crude Oil Shocks & Domestic CPI Correlation
**Business Question:** How have major global economic events (such as imported crude oil price fluctuations) influenced India's inflation, and how do Brent Crude prices compare against domestic Oils & Fats?

**Conclusion:**
* Comparing Month-over-Month (MoM) percentage changes (`Jan 2021 – May 2023`), **Oils & Fats** exhibits the strongest positive correlation with **Brent Crude** ($r = 0.402$), followed by **Meat & Fish** ($r = 0.376$) and **Non-Alcoholic Beverages** ($r = 0.239$).
* In contrast, the overall **General Index** shows near-zero contemporaneous correlation ($r = -0.005$) due to lagged pass-through effects of global fuel prices into domestic retail prices and offsetting movements across domestic food categories.
