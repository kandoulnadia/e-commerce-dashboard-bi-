# End-to-End E-Commerce & Supply Chain Predictive Analytics (Olist)

![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![DuckDB](https://img.shields.io/badge/DuckDB-FFF000?style=for-the-badge&logo=duckdb&logoColor=black)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)

## Business Problem & Objectives
High e-commerce sales volume often masks logistical bottlenecks that erode customer satisfaction and repeat purchases. Using the Brazilian E-Commerce dataset (**Olist**, 100k+ orders), this project bridges **Business Intelligence** and **Machine Learning** to answer three executive questions:
1. **Commercial Performance:** Which product categories and regions drive revenue and profit margins?
2. **Supply Chain Reliability:** Where do delivery delays occur, and how do they impact customer review scores (OTIF)?
3. **Proactive Risk Mitigation:** Can we predict high-risk orders *before* shipping and simulate operational interventions via a live **What-If Simulator**?

---

## Architecture & Tech Stack
* **Data Engineering & Modeling (Python, Pandas, DuckDB SQL):** Cleaned raw relational tables and structured an analytical **Star Schema** (`fct_order_items`, `dim_customers`, `dim_products`, `dim_sellers`, `dim_date`) using explicit `LEFT JOIN` logic.
* **Predictive Modeling (Scikit-Learn):** Trained a **Random Forest Classifier** to predict delivery delay probability based on freight value, product weight, estimated lead time, and seasonality.
* **BI Visualization & Simulation (Power BI & DAX):** Built a 4-page executive dashboard featuring custom DAX KPIs (OTIF %, Gross Margin, Retention Rate, Revenue at Risk) and interactive **What-If parameter sliders**.

---

## Dashboard Overview (4 Pages)

### 1. Executive Commercial Overview
*Tracks total GMV, net revenue, average order value (AOV), and top-performing product categories.*
![Executive Overview](assets/page1_executive_overview.png)

### 2. Supply Chain & OTIF Performance
*Analyzes On-Time In-Full (OTIF %) rates across states and carriers, highlighting the direct correlation between late deliveries and 1-star customer reviews.*
![Logistics OTIF](assets/page2_logistics_otif.png)

### 3. Customer Retention & Cohort Behavior
*Evaluates repeat purchase intervals, customer lifetime value (CLV), and churn risk segments.*
![Customer Retention](assets/page3_customer_retention.png)

### 4. AI Risk Scoring & What-If Delay Simulator
*Integrates Random Forest risk scores (`ml_predictions_retard`) with live What-If parameters (Estimated Lead Time, Freight Cost, Package Weight) to flag critical orders and quantify Revenue at Risk.*
![ML What-If Simulator](assets/page4_ml_whatif_simulator.png)

---

## Key DAX Measures
* **OTIF % (On-Time In-Full):** `DIVIDE(CALCULATE(DISTINCTCOUNT(fct_orders[order_id]), fct_orders[is_on_time] = 1), DISTINCTCOUNT(fct_orders[order_id]), 0)`
* **Revenue at Risk:** `CALCULATE([Total Revenue], ml_predictions_retard[risk_level] = "Critical")`
* **Simulated Delay Score:** Dynamically recalculates order delay risk in real time based on user-adjusted What-If parameters.

---

## Actionable Business Recommendations
1. **Carrier Reallocation:** Shift high-weight shipments (> 10 kg) on underperforming regional routes to higher-OTIF carriers.
2. **Pre-Shipment Intervention:** Trigger automated customer support alerts for orders flagged as **Critical Risk** (> 70% delay probability) to protect high-value revenue.
3. **Lead-Time Calibration:** Adjust promised delivery windows on long-distance routes to prevent expectation gaps and 1-star reviews.

---

## How to Reproduce
1. Download the [Olist Brazilian E-Commerce Dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce).
2. Run `notebooks/01_etl_duckdb_star_schema.ipynb` to generate the cleaned Star Schema tables.
3. Run `notebooks/02_ml_delivery_delay_rf.ipynb` to export `ml_predictions_retard.csv` and `ml_feature_importance.csv`.
4. Open `powerbi/olist_supply_chain_bi.pbix` in Power BI Desktop and refresh the data source path.
