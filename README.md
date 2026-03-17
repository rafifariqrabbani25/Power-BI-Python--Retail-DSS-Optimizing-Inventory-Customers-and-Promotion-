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

## 2) DEMAND PATTERN VISUALIZATION 
Section 2 focuses on visualizing demand patterns through time series analysis and monthly product popularity to illustrate the behavioral differences between smooth, erratic, intermittent, and lumpy demand.
This section enhances interpretability by combining graphical demand trends with monthly top-product analysis, supporting demand characterization and inventory policy validation.

![Dashboard Page 2.1](/Screenshot%202026-03-17%20173235.png)

![Dashboard Page 2.2](/Screenshot%202026-03-17%20173235.png)

![Dashboard Page 2.3](/Screenshot%202026-03-17%20173235.png)

![Dashboard Page 2.4(/Screenshot%202026-03-17%20173235.png)