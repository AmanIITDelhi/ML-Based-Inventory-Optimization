# ML-Based-Inventory-Optimization
Machine Learning-based demand forecasting and inventory optimization using Safety Stock, Reorder Point, and EOQ.

A machine learning-based inventory decision-support project that combines demand prediction with classical inventory management techniques to calculate Safety Stock, Reorder Point (ROP), and Economic Order Quantity (EOQ).

## Project Objectives

- Predict product demand using Machine Learning.
- Analyze demand patterns across 100 products.
- Calculate Safety Stock to protect against demand uncertainty.
- Determine Reorder Points for timely replenishment.
- Calculate EOQ to balance ordering and holding costs.
- Estimate annual inventory costs.

## Technologies Used

- Python
- Pandas and NumPy
- Scikit-learn
- Matplotlib and Seaborn
- Jupyter Notebook

## Machine Learning Models

| Model | MAE | RMSE | R² |
|---|---:|---:|---:|
| Linear Regression | 7.83 | 9.78 | 0.8542 |
| Random Forest | 9.09 | 11.38 | 0.8026 |

Linear Regression performed better on this synthetic dataset.

## Inventory Optimization Results

| Metric | Result |
|---|---:|
| Products Analyzed | 100 |
| Average Safety Stock | 119.95 units |
| Average Reorder Point | 852.68 units |
| Average EOQ | 816.44 units |
| Estimated Annual Inventory Cost | ₹16,32,847.06 |

## Visualizations

### Top 10 Products by Average Demand
![Top 10 Products by Average Demand](top_10_products_demand.png)

### Reorder Point Analysis
![Reorder Point Analysis](reorder_point_analysis.png)

### EOQ Analysis
![EOQ Analysis](eoq_analysis.png)

## Methodology

1. Synthetic retail inventory dataset generation.
2. Exploratory Data Analysis (EDA).
3. Demand prediction using Linear Regression and Random Forest.
4. Model evaluation using MAE, RMSE, and R².
5. Safety Stock calculation.
6. Reorder Point calculation.
7. EOQ and annual inventory cost estimation.

## Important Assumptions and Limitations

- The dataset is synthetically generated for demonstration.
- Ordering cost is assumed to be ₹200 per order.
- Annual holding cost is assumed to be ₹20 per unit.
- Inventory calculations use simplified assumptions about demand and lead time.
- Model performance has not been validated on real business data.
- The annual inventory cost is an estimate based on assumed parameters, not measured company savings.

## Future Improvements

- Time-series demand forecasting.
- Incorporating variable lead times.
- Stockout-risk and service-level analysis.
- ABC-XYZ inventory classification.
- Interactive inventory dashboard.
- Real-world retail dataset validation.

## Author

Aman Kumar

**Focus Areas:** Machine Learning | Supply Chain Analytics | Inventory Optimization | Operations Research

**GitHub:** https://github.com/AmanIITDelhi

## Advanced Inventory Analytics

### ABC Analysis
Classified 100 products based on annual consumption value:
- A: 69 products
- B: 20 products
- C: 11 products

### XYZ Analysis
Analyzed demand variability using the Coefficient of Variation (CV). All 100 products were classified as X due to relatively stable demand in the synthetic dataset.

### ABC-XYZ Classification
Combined financial importance and demand stability to develop inventory management strategies.

| Category | Products | Strategy |
|---|---:|---|
| AX | 69 | High monitoring and automated replenishment |
| BX | 20 | Periodic review and standard replenishment |
| CX | 11 | Simple replenishment and bulk ordering |

### Advanced Dashboard Visualizations

**ABC-XYZ Product Distribution**

![ABC-XYZ Distribution](abc_xyz_distribution.png)

**Top 10 Products by Reorder Point**

![Reorder Point Dashboard](top_10_reorder_point_dashboard.png)

**Top 10 Products by EOQ**

![EOQ Dashboard](top_10_eoq_dashboard.png)
