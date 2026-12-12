# Week 2: Exploratory Data Analysis and Visualization of Logistics Data

This repository contains my Week 2 Data Science Internship task focused on Exploratory Data Analysis (EDA) and data visualization of a multi-modal logistics dataset using Python (`Pandas`, `Matplotlib`, and `Seaborn`).

## Files Included
- `Week2_Logistics_EDA_Report-v3.docx` – Complete analytical report containing Pandas data audit, summary statistics, annotated Python code, 6 visualizations with chart selection rationale, key observations, and practical recommendations.
- `logistics_shipments_dataset.csv` – Dataset of 1,500 shipment records spanning 5 origin warehouses, 5 logistics carriers, and 4 transport modes (Air, Road, Rail, Sea).

## Key Findings
- **Overall Delivery Performance:** Across 1,500 shipments ($930,549.04 total freight spend), **69.73%** arrived on time and **30.27%** (454 orders) were delayed, with late shipments averaging **2.90 days** past their expected date.
- **Carrier Reliability Gap:** **Vanguard Express** led at **83.5% OTD**, whereas **Apex Cargo** trailed at **54.6% OTD** despite charging higher average freight costs ($633.81) than SwiftHaul Logistics ($600.99) and BlueLine Freight ($608.13).
- **Warehouse Bottleneck:** **Bengaluru Hub** achieved **77.0% OTD**, while **Chennai Port Hub** dropped to **61.6% OTD** due to port and customs clearance delays.
- **Cost & Mode Trade-offs:** Air freight averaged **$1.041/km**, while Rail averaged **$0.356/km** with almost identical reliability to Road (70.1% vs. 71.0% OTD), showing a clear mode-shift cost-saving opportunity.
- **Controllable Delay Drivers:** Weather Disruption accounted for 23.6% of late orders, while **55.7%** of delays stemmed from controllable operational factors (warehouse processing delays, carrier capacity shortages, and customs/port congestion).

## Visualizations Included
1. **Histogram + KDE:** Distribution of delivery delays (`delay_days`)
2. **Box Plot:** Actual transit time comparison across Air, Road, Rail, and Sea
3. **Bar Chart with SLA Line:** Carrier On-Time Delivery (%) benchmarked against an 85% SLA target
4. **Scatter Plot:** Freight cost vs. distance segmented by transport mode
5. **Correlation Heatmap:** Linear relationships across distance, weight, freight cost, transit days, and delays
6. **Horizontal Bar Charts:** Root causes of delayed shipments paired with origin warehouse OTD%

## Practical Recommendations
1. Shift 50–60% of Apex Cargo's shipment volume to Vanguard Express and SwiftHaul Logistics and enforce SLA penalty clauses.
2. Introduce digital customs pre-clearance at Chennai Port Hub and add evening packing shifts at high-volume hubs.
3. Shift non-urgent medium- and long-haul Air/Road shipments (>800–1,000 km) onto scheduled Rail corridors.
4. Add realistic 2–3 day lead-time buffers for Sea freight and peak weather routes.
5. Implement 48-hour automated exception alerts for missed dispatch or mid-route scans.

## Tools & Libraries
- Python 3
- Pandas & NumPy
- Matplotlib & Seaborn
