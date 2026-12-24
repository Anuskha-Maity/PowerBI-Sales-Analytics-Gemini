# Sales performance and forecasting with Power BI and Gemini

**Anuskha Maity** · Retail analytics · January 2023 – November 2026 · Indian rupees (INR)

Which region sold the most, and which earned the most profit? Across 6,000 simulated Indian retail orders, the West led sales while the South led gross profit. This four-page Power BI report explores that gap, examines discounts and customer demand, and projects sales for the next three months. An optional Gemini assistant explains results for the current selection.

[Power BI report](report/Sales_Performance_Dashboard_Anuskha_Maity.pbix) · [Excel workbook](data/Sales_Performance.xlsx) · [CSV files](data/csv) · [DAX measures](docs/dax.md) · [Assistant setup](assistant/README.md)

![Overview of monthly sales, sales by category, regional margins and five headline KPIs](screenshots/01-overview.png)

## Results at a glance

| Sales after discounts | Gross profit | Gross margin | Orders | Units sold |
| ---: | ---: | ---: | ---: | ---: |
| ₹39,253,477.65 | ₹7,880,419.65 | 20.08% | 6,000 | 26,420 |

The workbook contains **9,600 order lines**, **480 fictional customers** and **60 products**. These figures cover all recorded transactions with filters cleared. The forecast is separate.

### What the analysis suggests

| Business question | Evidence | Suggested action |
| --- | --- | --- |
| Which region should we study for profitability? | West led sales at ₹10.79M. South earned the most gross profit at ₹2.14M, with a 20.25% margin versus 18.45% in West. | Compare product mix and discount levels in these regions before changing sales targets. |
| Where is discounting most concerning? | Lines discounted by at least 20% accounted for 358 of 373 loss-making lines. Their gross margin was 4.48%, compared with 29.65% at full price. | Review promotions on individual products, starting with tables. The comparison alone cannot establish that discounts caused the losses. |
| Where is demand concentrated? | Technology generated ₹22.88M, or 58.29% of sales. October 2026 was the strongest month overall at ₹1.47M. | Check whether the same product mix drives the seasonal peaks before planning inventory. |

## Explore the report

1. **Download** the repository using **Code → Download ZIP** and extract it. The screenshots on this page are also available [as full-size PNG files](screenshots).
2. **Open** the [PBIX file](report/Sales_Performance_Dashboard_Anuskha_Maity.pbix) in Power BI Desktop on Windows. Start with the saved data. A refresh and an API key are both optional.
3. **Try a filter.** On **Overview**, select year **2026** and region **East**. The expected result is **₹2,546,328.60 in sales** across **351 orders**. Clear the selections to return to all periods.
4. **Check a result.** Compare the regional table with the answer to *Which region earned the most profit?* in **AI Sales Assistant** with all its filters cleared.

To refresh from Excel, open **Home → Transform data**, then **Home → Data source settings** in Power Query Editor. Select the existing workbook, choose **Change Source**, browse to [data/Sales_Performance.xlsx](data/Sales_Performance.xlsx), confirm, then **Close & Apply** and refresh. The saved report uses an author-local workbook path.

### Customers and products

The customer segment filter lets you compare Consumer, Corporate and Home Office buyers. The page ranks the top ten customers and breaks down sales, profit, margins and loss-making lines by product and discount band.

![Customer ranking, active customers, average order value, product performance and discount analysis](screenshots/02-customers-products.png)

**A detail worth checking.** Tables produced ₹3.12M in sales but lost ₹40,708.60 overall. The rows for this subcategory with discounts of 20% or more lost ₹145,867.60, outweighing the ₹105,159.00 earned on the other rows.

The original screenshot shows a dollar symbol on the average order value card. The final model uses INR. The unfiltered value is **₹6,542.25** per order.

### Sales forecast

The last recorded month is November 2026. To compare years fairly, the annual table uses January through November for **every** year. Sales grew from ₹9,534,349.85 in 2025 to ₹11,223,125.00 in 2026, a **17.71%** increase over those same eleven months.

![Monthly sales with three projected months, January–November year comparisons and 95% forecast ranges](screenshots/03-forecast.png)

The three projected months total **₹2,921,153.68** from December 2026 through February 2027. The line chart uses Power BI forecasting. The adjacent table holds a [fixed snapshot](data/csv/ForecastData.csv) of the estimates and monthly 95% ranges. Refreshing the workbook does not update those stored values. Forecast accuracy against future actuals has yet to be evaluated.

### AI Sales Assistant

Select a question card or type a question about sales, gross profit, margin or units sold. The visual uses the current month, region, category, subcategory, channel and customer segment selections.

![AI Sales Assistant with report filters, suggested questions and the optional Gemini connection active](screenshots/04-ai-assistant.png)

- **Local mode** answers supported questions with calculations inside the visual. Try *Which subcategories made a loss?* No Gemini account or Python helper is required.
- **Gemini mode** uses a local Python helper and the evaluator’s own API key. Google receives the question, filtered summaries and up to three recent exchanges. Check the answer against the report.
- **Without Power BI**, the [browser demo](assistant/README.md#browser-demo) runs locally from an independent snapshot. Its filters are separate from the PBIX.

## Implementation and verification

| Resource | What it contains |
| --- | --- |
| [Data model and dictionary](docs/model.md) | Table relationships, field definitions, calculation rules and forecast assumptions |
| [Power Query](docs/power-query.md) | Three Excel imports and the discount band transformation |
| [DAX reference](docs/dax.md) | Twelve measures and two calculated tables from the final report |
| [Verification script](data/verify.py) | Independent checks of the CSV data, filtered totals, year comparisons and stored forecasts |
| [Assistant](assistant/README.md) | Power BI visual, TypeScript source, Python helper, browser demo and setup instructions |

To reproduce the headline results from the CSV files, run `python data/verify.py` from the repository root with Python 3.10 or later. The script uses the standard library and runs offline.

**Data and scope.** This portfolio project uses synthetic data for educational evaluation. All customer identities and transactions are fictional. Gross profit excludes operating expenses and tax. The report demonstrates descriptive analytics, forecasting and optional AI-assisted interpretation.

**Author** · [Anuskha Maity](https://github.com/Anuskha-Maity)
