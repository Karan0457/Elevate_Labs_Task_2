# Task 2: Data Visualization and Storytelling

## Objective
Create visualizations that convey a compelling business story using the Superstore dataset.

## Tools Used
- Power BI Desktop
- Dataset: Superstore.csv (cleaned and prepared)

## Steps Taken
1. Imported the Superstore dataset into Power BI.
2. Cleaned data:
   - Converted Order Date and Ship Date to proper date types.
   - Standardized categories and regions.
   - Created derived fields (Year, Month, Profit Margin).
3. Built measures:
   - `Total Sales = SUM(Superstore[Sales])`
   - `Total Profit = SUM(Superstore[Profit])`
   - `Average Profit Margin = DIVIDE([Total Profit], [Total Sales], 0)`
   - `Order Count = COUNTROWS(Superstore)`
4. Designed visuals:
   - Line chart: Sales trend by Year and Month.
   - Bar chart: Sales and Profit by Category.
   - Pie chart: Sales share by Segment.
   - Bar chart: Sales by Region.
   - Scatter chart: Sales vs Profit by Sub-Category.
   - KPI cards: Total Sales, Total Profit, Avg Profit Margin, Order Count.
5. Added interactivity:
   - Dropdown slicers for Category, Segment, and Year.
   - Filters to allow drill-down analysis.
6. Created a summary dashboard combining all visuals.

## Key Insights
- **Technology** category drives the highest profit.
- **Furniture** shows strong sales but weak margins, especially in the South region.
- **Consumer segment** contributes over 50% of total revenue.
- Sales show seasonal peaks in Q4, indicating demand surges during year-end.
- Certain sub-categories (e.g., Printers, Chairs) generate high sales but need margin improvement.

## Deliverables
- Dashboard screenshots (PNG/PDF)
- Dataset (`superstore_clean.csv`)
- README.md (this file)

## Outcome
Learned how to use Power BI to transform raw data into a clear, interactive dashboard that highlights actionable business insights through visual storytelling.
