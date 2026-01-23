# B2B Sales Funnel Optimization & Data Validation

**Analyst:** Joao Pedro Sobral  
**Tools:** SQL (PostgreSQL), pgAdmin 4

---

## 📌 Executive Summary
I analyzed a CRM dataset of 8,000+ sales opportunities to identify revenue bottlenecks and validate sales performance metrics. By designing a relational database schema and enforcing referential integrity, I uncovered a **15% regional revenue variance** and identified that **high-value deals close 1 day faster** than low-value deals, challenging conventional sales assumptions.

---

## 1. Data Modeling & Cleaning
**The Challenge:** The raw data contained inconsistent product naming conventions (e.g., "GTXPro" vs. "GTX Pro") which prevented relational table joins.

**The Solution:** I performed a root-cause analysis on the `products` and `sales_pipeline` tables. I utilized SQL `UPDATE` statements to standardize the data and executed `ALTER TABLE` commands to enforce Foreign Key constraints, ensuring 100% data integrity for future reporting.

```sql
-- 1. Standardize inconsistent product naming
UPDATE sales_pipeline
SET product = 'GTX Pro'
WHERE product = 'GTXPro';
```
![Data Cleaning Screenshot](cleaning.png)
---

---

## 2. Product Win Rate Analysis
**Objective:** Determine which products yield the highest ROI for the sales team.

**Insight:** "GTX Plus Pro" is the highest-converting product (**49.48%**), significantly outperforming the entry-level "GTK 500" (37.50%). I recommend re-allocating sales resources to focus on the GTX Plus series.

```sql
SELECT 
    product,
    COUNT(*) AS total_deals,
    SUM(CASE WHEN deal_stage = 'Won' THEN 1 ELSE 0 END) AS won_deals,
    ROUND(
        100.0 * SUM(CASE WHEN deal_stage = 'Won' THEN 1 ELSE 0 END) / COUNT(*), 
        2
    ) AS win_rate_percentage
FROM sales_pipeline
GROUP BY product
ORDER BY win_rate_percentage DESC;
```
![Win Rate Analysis Screenshot](win_rate.png)

---

## 3. Regional Revenue Performance
**Objective:** Identify the top-performing sales territories.

**Insight:** The West Region is the top performer, generating **$3.5M** in revenue. This reveals a **15% performance gap** compared to the East Region ($3.0M), suggesting a need for sales training standardization in the East.

```sql
SELECT 
    st.regional_office,
    SUM(sp.close_value) AS total_revenue
FROM sales_pipeline sp
JOIN sales_teams st 
    ON sp.sales_agent = st.sales_agent
WHERE sp.deal_stage = 'Won'
GROUP BY st.regional_office
ORDER BY total_revenue DESC;
```
![Revenue Leaderboard Screenshot](revenue.png)
---

## 4. Sales Velocity 
**Objective:** Analyze if larger deal sizes create bottlenecks in the sales cycle.

**Insight:** Counter-intuitively, **Big Deals (>$5k) close faster (50.9 days)** than Small Deals (51.9 days).

**Business Impact:** This indicates potential inefficiencies in how the sales team manages smaller, lower-priority accounts. Prioritizing larger deals does not negatively impact cycle time.

```sql
SELECT 
    CASE 
        WHEN close_value > 5000 THEN 'Big Deal'
        ELSE 'Small Deal'
    END AS deal_size,
    ROUND(AVG(close_date - engage_date), 1) AS avg_days_to_close
FROM sales_pipeline
WHERE deal_stage = 'Won'
GROUP BY 1
ORDER BY 2;
```
![Sales Velocity Screenshot](velocity.png)

---

## 🚀 Strategic Recommendations
Based on the data and behavioral analysis, I propose the following:

1. **Target High-Velocity Products:** Focus marketing spend on **GTX Pro**, **GTX Basic**, and **MG Special**. These products exhibit the optimal balance of high deal volume and strong win rates, offering the most reliable path to revenue growth compared to niche high-performers.
2. **Standardize Regional Success:** The West Region outperforms the East by 15%. I recommend conducting a "Sales Script Audit" to identify the West's closing techniques and train the East team on these best practices.
3. **Automate Low-Value Opportunities:** The data shows small deals (<$5k) take as long to close as large deals (51 days). A potential reason is that sales reps deprioritize them to focus on quota-impacting accounts. Implementing automated email nurture campaigns for small leads could reduce manual workload and accelerate their cycle time.

---

## 📂 Data Source
* **Dataset:** Sales Pipeline Data
* **Source:** [Maven Analytics Data Playground](https://mavenanalytics.io/data-playground/crm-sales-opportunities)
* **Note:** This is a synthetic dataset provided by Maven Analytics for educational and portfolio building purposes.

