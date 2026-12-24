# Company Performance Dashboard

An Excel-based company performance analysis project built around sales, product, and customer data. The workbook brings together transaction-level records and supporting product/customer tables, with summary metrics and analysis tables intended to support business performance review.

## Project Overview

The project examines company sales and profitability across product categories, payment methods, customer demographics, geography, and time. It combines three data tables—Sales, Products, and Customer—and includes a Dashboard worksheet and a supporting summary worksheet.

The analysis covers **7,000 sales records** dated from **1 January 2024 to 17 November 2024**.

## Project Objectives

- Summarize overall sales, customer reach, category coverage, and profit.
- Examine sales and profit over time.
- Compare sales across days of the week.
- Compare category sales by customer gender.
- Review the distribution of customers across countries.
- Examine profit contribution by product category.
- Review the number of products associated with each company.
- Support continent-level exploration, as indicated in the workbook's analysis notes.

## Workbook Structure

| Worksheet | Contents |
|---|---|
| `Sales` | Transaction-level sales data, including order ID, date and time, product/customer IDs, category, payment method, selling price, quantity, selling price per commodity, profit, and day-of-week value. |
| `Products` | Product reference data, including product ID, product name, company, and cost-price-related columns. |
| `Customer` | Customer reference data, including customer ID, name, gender, age, country, continent, and city. |
| `Dashboard` | Worksheet reserved for the dashboard view. |
| `Sheet2` | Supporting summary values and analysis tables used for the dashboard, including category/gender sales, category profit, country-level customer counts, and company-level product counts. |

## Dataset at a Glance

The uploaded workbook contains:

| Data area | Records / distinct values |
|---|---:|
| Sales transactions | 7,000 |
| Customers | 1,000 |
| Products | 200 |
| Product companies | 20 |
| Countries represented in customer data | 242 |
| Continents represented in customer data | 6 |
| Product categories | 5 |

### Sales fields

The `Sales` worksheet includes:

- `Order ID`
- `Date and Time`
- `Product ID`
- `Customer ID`
- `Category`
- `Payment Method`
- `Selling Price`
- `Quantity`
- `Selling Price Per Commodity`
- `Profit`
- `Days of Week`

### Product fields

The `Products` worksheet includes product identifiers, product names, company names, and cost-price-related fields.

### Customer fields

The `Customer` worksheet includes customer identifiers, names, gender, age, country, continent, and city.

## Key Performance Indicators

The summary values stored in the workbook report:

| KPI | Value |
|---|---:|
| Total Sales | 7,032,282.94 |
| Total Customers | 1,000 |
| Countries Represented | 242 |
| Product Categories | 5 |
| Total Profit | -1,218,726.25 |

**Interpretation:** The recorded total profit is negative. This indicates an aggregate loss in the workbook's current profit figures; it should not be described as positive profitability.

## Analysis Areas

The workbook's summary sheet identifies the following analysis views:

1. **Sales and Profit Over Time** — review sales and profit across the transaction date range.
2. **Sales by Day of Week** — compare sales across the seven day-of-week values.
3. **Category Sales by Gender** — compare female and male customer sales within each product category.
4. **Customer Distribution by Country** — examine customer counts across countries.
5. **Profit by Product Category** — compare each category's contribution to total profit.
6. **Product Count by Company** — compare the number of listed products associated with each company.
7. **Continent-Level Exploration** — the workbook notes that the analyses should respond to continent selection.

The workbook includes supporting summary tables for category/gender sales, category profit, country-level customer counts, and company-level product counts.

## Key Observations from the Workbook

- The five product categories are **Books, Electronics, Fashion, Home Appliances, and Toys**.
- Total sales recorded in the summary are **7,032,282.94**.
- Total profit recorded in the summary is **-1,218,726.25**, so the overall result is a loss rather than a profit.
- The customer table represents **1,000 customers across 242 countries and 6 continents**.
- The product table contains **200 products associated with 20 companies**.
- The sales records span **1 January 2024 through 17 November 2024**.

These observations describe the values present in the supplied workbook; they do not establish causes for the recorded loss.

## Tools

- **Microsoft Excel** — workbook-based data organization, summary analysis, and dashboard project.
- **Git and GitHub** — source control and project hosting.

## How to Use

1. Clone or download this repository.
2. Open `project.xlsx` in Microsoft Excel or a compatible spreadsheet application.
3. Review the `Sales`, `Products`, and `Customer` worksheets to understand the source tables.
4. Review `Sheet2` for the stored KPI values and supporting analysis tables.
5. Use the workbook's dashboard and any available interactive controls to explore the analysis.

```bash
git clone https://github.com/SoumyaJain1407/company-performance-dashboard.git
cd company-performance-dashboard
```

## Repository

[SoumyaJain1407/company-performance-dashboard](https://github.com/SoumyaJain1407/company-performance-dashboard)

## Notes and Limitations

- KPI amounts are shown in the workbook's numeric format. A currency symbol is not specified in the inspected source, so no currency is assumed here.
- The workbook contains cost-price-related columns with similar/duplicate headings in the `Products` worksheet. Their exact intended meanings should be clarified before describing them as separate business measures.
- The `Dashboard` worksheet did not expose readable cell content during workbook inspection. The analysis areas above are based on labels and summary tables stored in `Sheet2`; visual elements and slicer behavior should be verified in Excel before making claims about dashboard interactivity.
- The workbook's `Sales` table contains no blank cells in the 7,000 inspected transaction rows. This is not a full validation of all business rules or data accuracy.

## License

No license is specified in this repository.
