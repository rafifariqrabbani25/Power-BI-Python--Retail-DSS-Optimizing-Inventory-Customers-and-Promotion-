In large scale retail operations, the increasing variety of products and the complexity of customer demand make inventory and operational control a critical managerial challenge. Simply identifying high selling or high value products is no longer sufficient to support effective decision making. Instead, systematic classification methods are required to prioritize managerial attention, allocate resources efficiently, and mitigate operational risks.

This study utilizes transaction-level data from a global supermarket dataset to perform a comprehensive operational analysis, covering customer behavior, geographic performance, logistics efficiency, and product demand patterns. In particular, classification techniques such as ABC and FSN analysis are employed not merely to recognize product importance, but to differentiate control policies based on economic impact and demand movement characteristics. By integrating these classifications with time series, geographic, and customer segmentation analyses, this study aims to provide actionable insights for inventory planning, distribution strategy, and overall supply chain optimization.


Due to data limitations, many analytical decisions and interpretations are based on qualitative judgment rather than strictly quantitative rules.

This study covers several key analytical dimensions derived from the supermarket transaction dataset:
1. ABC Classification to prioritize products based on their cumulative contribution to total sales value.
2. FSN Classification to distinguish products based on demand movement speed.
3. Syntetos-Boylan framework (using ADI-CV) to identify demand behavior in frequency and quantity
4. Time Series and Seasonality Analysis to identify temporal demand patterns, and seasonal effects.
5. Product Performance Analysis to compare product categories, sub-categories, and individual products based on sales contribution.
6. Customer Segmentation, RFM & CRV Analysis to identify differences in purchasing behavior, customer value, and retention patterns.
7. Geographic Performance Analysis to evaluate regional, state, city, and postal code level sales concentration and market potential.
8. Repeat Purchase Analysis to evaluate customer loyalty, repurchase behavior, and customer lifetime characteristics.


References:
- Khajvand, M., Zolfaghar, K., Ashoori, S., & Alizadeh, S. (2011). Estimating customer lifetime value based on RFM analysis of customer purchase behavior: Case study. Procedia computer science, 3, 57-63.
- Kljajić, M., D. Kofjač, A. Škraba and V. Rejec. (2004). “Warehouse optimization in an uncertain environment,” Proceedings of the 22nd International Conference of the System Dynamics Society, Oxford, England.
- Mohajan, H. (2017). An analysis on BCG growth sharing matrix.
- Parekh, S., Lee, J., and Kozman, T. (2008). A decision support system for inventory management. Southwest Decision Sciences Institute, 513-522
- Syntetos, A. A., Boylan, J. E., & Croston, J. D. (2005). On the categorization of demand patterns. Journal of the operational research society, 56(5), 495-503.


For detailed Power BI visualizations supporting this analysis, please refer to the dashboard link provided below.
https://app.powerbi.com/groups/me/reports/4122bded-8083-4659-beec-14cf136af89e?ctid=af2c0734-cb42-464f-b6bf-2a241b6ada56&pbi_source=linkShare


## 1) INVENTORY CLASSIFICATION ANALYSIS
Section 1 focuses on developing an integrated inventory classification framework by combining ABC, FSN, and ADI–CV analyses to identify product criticality, movement speed, and demand patterns.
This section aims to support differentiated inventory control, service level setting, and replenishment strategies based on the economic importance and demand behavior of each product.

![Dashboard Page 1.1](/Screenshot%202026-03-17%20172556.png)

![Dashboard Page 1.2](/Screenshot%202026-03-17%20172609.png)

![Dashboard Page 1.3](/Screenshot%202026-03-17%20172622.png)

## 2) PRODUCT PERFORMANCE ANALYSIS 
Section 2 focuses on evaluating product performance through category, sub category, and product level sales analysis to assess market share, portfolio structure, and revenue contribution. This section is integrated with sales forecasting using the Simple Exponential Smoothing (SES) method implemented in Python.

![Dashboard Page 2.1](/Screenshot%202026-03-17%20173235.png)

![Dashboard Page 2.2](/Screenshot%202026-03-17%20173248.png)

![Dashboard Page 2.3](/Screenshot%202026-03-17%20173352.png)

![Dashboard Page 2.4](/Screenshot%202026-03-17%20173406.png)


## 3) CUSTOMER SEGMENTATION ANALYSIS
Section 3 focuses on identifying distinct customer segments by analyzing Recency, Frequency, and Monetary (RFM) behavior, applying K-Means clustering, and estimating Customer Lifetime Value (CLV) to inform targeted strategies.

![Dashboard Page 3.1](/Screenshot%202026-03-17%20174321.png)

![Dashboard Page 3.2](/Screenshot%202026-03-17%20174345.png)


## 4) GEOGRAPHIC & MARKET ANALYSIS
Section 4 focuses on regional, state, and city-level performance to guide targeted marketing and advertising strategies. Key metrics include total sales, unique customers, sales per customer, and segment/category performance. The geographic visualization is supported by a dynamic map, allowing users to interactively select and drill down across regions, states, and cities to explore performance in more detail.

![Dashboard Page 4.1](/Screenshot%202026-03-17%20174514.png)

![Dashboard Page 4.2](/Screenshot%202026-03-17%20174524.png)