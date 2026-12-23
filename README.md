# Global Sales Performance 2015–2017

A Power BI report on sales, customers and products for AdventureWorks, a fictional bicycle retailer, from January 2015 to June 2017. Built as the final project for ReDI School's AI & Data Analytics Course 2025 and revised in 2026.

**[Download the report](https://github.com/fgiorgia/power-bi-adventure-works-global-sales-performance-2015-2017/raw/main/Global-Sales-Performance-2015-2017.pbix)** (`Global-Sales-Performance-2015-2017.pbix`, 3 MB) and open it in Power BI Desktop. The data is already inside.

![Report overview page](images/overview-desktop.png)

## What the report covers

- **Sales:** revenue, gross profit and orders over time
- **Customers:** revenue and spending per buyer by age, income, education and occupation
- **Products:** which products bring in most of the revenue (Pareto, ABC and Lorenz analysis)
- **Geography:** comparison of six countries on three continents
- **Returns:** return rate and returned value by product
- **Built-in documents:** an executive summary with recommendations, and technical documentation for handover

## Key figures

| Metric | Value | Note |
|---|---|---|
| Revenue | $24.91M | Units sold × catalog price |
| Gross profit | $10.46M (42%) | Revenue minus product cost; discounts and operating costs are not in the data |
| Orders | 25,164 | From 17,416 buyers |
| Revenue per customer | $1,431 | Average; the median buyer spent $540 |
| Return rate | 2.17% | 1,828 of 84,174 units |
| Top 20 products | 59.6% of revenue | 130 products had sales; 36 of them make up 80% |

![Product page: how few products bring in most of the revenue](images/product-detail.png)

## Main findings

- **Growth came mostly from new models.** First-half revenue rose from $2.95M in 2016 to $9.19M in 2017. Models first sold in July 2016 account for $4.97M of that $6.23M rise.
- **Bikes drive both sales and returns.** They bring in 95% of revenue and hold 96% of returned value.
- **Ages 40–49 bring in the most revenue** ($8.86M), followed by ages 50–59 ($8.00M).
- **The largest group is not the one that spends most per buyer.** Among purchases made at ages 40–59, Professionals bring in the most revenue, but Management buyers spend more each ($2,010 against $1,731).
- **Accessories did not lead to bike sales.** None of the 8,623 buyers whose first order had no bike bought one later in the period.

![Customer page: revenue by age, education and income](images/customer-detail.png)

- **Australian buyers spend more than US buyers** ($2,131 against $1,097 each), partly because more of them started buying earlier.

![Map page: orders and spend per buyer by country](images/map.png)

These results describe a sample dataset. They show differences between groups, not what caused them. The executive summary in the report explains the limits and suggests what to test next.

## Data model

A star schema with two fact tables (sales and returns) and shared dimensions for customers, products, calendar and territories. Products link on to subcategories and categories. There are nine active relationships and one inactive one, on stock date, which no measure uses.

![Data model](images/data-model.png)

Five small helper tables without relationships drive the concentration charts: `ABC_Class`, `X_Axis`, `Metric`, `Pareto Threshold` and `Lorenz Axis`.

Row-level security roles for Europe, North America and Pacific show how sales and returns can be limited by region. They do not restrict the customer table.

## DAX examples

Previous month:

```dax
Previous Month Revenue =
CALCULATE (
    [Total Revenue],
    DATEADD ( Dim_Calendar[Date], -1, MONTH )
)
```

Cumulative Pareto curve that responds to filters, a choice of metric and the number of products. It adapts the [SQLBI dynamic Pareto technique](https://www.sqlbi.com/articles/dynamic-pareto-analysis-in-power-bi/):

```dax
Pareto Cumulative (Dynamic) =
VAR x_pos = SELECTEDVALUE ( X_Axis[X] )
VAR points =
    FILTER (
        ADDCOLUMNS (
            VALUES ( Dim_Products[ProductName] ),
            "@Value", [Metric Value] + 0
        ),
        [@Value] > 0
    )
VAR n = COUNTROWS ( points )
VAR cumulated =
    WINDOW (
        1, ABS, x_pos, ABS,
        points,
        ORDERBY ( [@Value], DESC, Dim_Products[ProductName], ASC )
    )
RETURN
    IF (
        NOT ISBLANK ( x_pos ) && x_pos <= n,
        SUMX ( cumulated, [@Value] )
    )
```

All measures are in [`Measure Table.tmdl`](<project/Global Sales Performance 2015–2017.SemanticModel/definition/tables/Measure Table.tmdl>).

## Open the report

You need a recent version of Power BI Desktop. `Global-Sales-Performance-2015-2017.pbix` is the only file you need. The map page uses Azure Maps, so you need to be signed in to Power BI to see it.

## Explore the project files

The `project` folder holds the same report as a Power BI project (`.pbip`), so the model and pages can be read as text on GitHub. The `.pbip` file does not open on its own: it needs the folders next to it.

1. Download the whole repository (**Code → Download ZIP**) or clone it, and put it in a short path such as `C:\AdventureWorks`. Some file names are long, and Windows can refuse them in a deep folder.
2. Open `Global Sales Performance 2015–2017.pbip` in the `project` folder.
3. Go to **Transform data → Manage Parameters → DataFolderPath** and enter the full path of the `data` folder.
4. Select **Close & Apply**, then **Refresh**. The pages stay empty until the data has loaded.

After a refresh, total revenue should be $24,914,586.82 across 25,164 orders.

## Tools

Power BI Desktop, Power Query (M), DAX

## License

[MIT](./LICENSE)
