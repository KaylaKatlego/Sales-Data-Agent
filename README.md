# Retail Sales Data Agent

**Katlego Leroala | BrightLearn Data Agents Project**

A Databricks Genie agent that helps a retail manager explore sales, product categories and customer demographics using plain-language questions.

## Data and workflow

The supplied retail dataset contains 1,000 transactions across Beauty, Clothing and Electronics. It covers 1 January 2023 to 1 January 2024. The January 2024 records cover one day, so that month is flagged as partial in monthly comparisons.

Python and PySpark were used to review the source data, standardise field names and types, verify transaction totals, and publish the documented Delta table `retail_sales.data_agent.retail_sales_data`. The table was connected to Genie and checked using a transaction-count question.

## Testing and findings

The agent was tested with ten business questions covering sales, category performance, customer demographics and monthly trends. Three responses were compared with independent Python results. Genie returned 456,000 in total sales across 1,000 transactions, with an average transaction value of 456. Electronics led by sales value, while Clothing sold the most units. May 2023 was the highest-sales month.

When asked which category performed best, Genie used sales value. The response illustrates why the ranking metric matters when categories sell different quantities at different prices.


## Project files

- [Word report](Leroala_K_Retail_Sales_Data_Agent_Report.docx) — setup evidence, agent responses, validation and findings.
- [Python notebook](Leroala_K_Retail_Sales_Data_Agent.ipynb) — data preparation and independent checks.

**Tools:** Databricks, Genie, Python, PySpark, Delta Lake and Unity Catalog.
