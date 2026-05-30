# 🛒 Dominick's Fine Foods — Retail Data Warehouse

> **Data Warehousing · Texas A&M University**
> Team: Zachary Dwyer · Jairaj Saraf · Saher Thekedar

---

## What This Is

A full end-to-end data warehouse built on real retail scanner data from Dominick's Fine Foods — a Chicago-area grocery chain that partnered with the University of Chicago Booth School of Business between 1989 and 1994 to track weekly sales, pricing, promotions, and customer behavior across 100+ stores and 3,500+ UPCs.

The project follows Kimball's dimensional modeling methodology and covers every phase: data exploration, logical design, physical design, and a complete SSIS-based ETL pipeline into SQL Server. The warehouse is built to answer five key business questions about store performance, promotions, seasonality, demographics, and customer behavior.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Data Warehouse | SQL Server 2016 |
| ETL | SSIS (SQL Server Integration Services) |
| Staging & Transformation | T-SQL, SSIS Data Flow Tasks |
| Analysis & Exploration | Excel (Pivot Tables, Charts) |
| Methodology | Kimball Dimensional Modeling |

---

## Source Data

All data originates from the [Kilts Center at University of Chicago Booth School of Business](https://www.chicagobooth.edu/research/kilts/research-data/dominicks).

| File | Granularity | Purpose |
|---|---|---|
| `WSDR.csv` / `WTPA_done` | Store × UPC × Week | Core movement: units sold, price, profit, promotions |
| `ccount.csv` | Store × Day | Customer traffic, department sales, coupon redemptions |
| `demo.csv` | Store level | Census-based demographics: income, poverty, age, ethnicity |
| `UPCTTI.csv` | UPC level | Product master: description, pack size, commodity code |
| `storelist` | Store level | Store ID, city, zone, price tier, zip code |
| Week Decode Table | Week level | Maps sequential week numbers to calendar dates + holiday flags |

---

## Data Model

The warehouse uses a **star schema** with grain at **Store × Week**.

```
             dim_Time
           (week_id PK)
                │
                │ occurs_during
                │
dim_Store ──── fact_Sales ──── dim_Products
(store_key PK) (store_key FK)  (upc PK)
               (time_key FK)
               (upc FK)
               total_sales
               units
               margin_pct
               price
               valid_field

          fact_Store_Traffic
          (store_id FK, week_id FK)
          customer_count, coupons_used
```

### Dimensions

**`dim_Store`** — store identity + demographics
`store_key`, `store_id`, `promotion` (boolean), `age60_pct`, `ethnic_pct`, `educ_pct`, `nocar_pct`, `work_wom_pct`, `hval_mean`, `poverty_pct`, `median_income`, `log_median_income`

**`dim_Time`** — week-level calendar
`time_key`, `week_no`, `week_no_year` (1–52, derived as `MOD(week-1, 52)+1`)

**`dim_Products`** — UPC master
`upc`, `product_name`, `size`, `category`

### Facts

**`fact_Sales`** — core measures (grain: Store × Week)
`total_sales` = `price × units`, `units`, `margin_pct`, `price`, `valid_field`

**`fact_Store_Traffic`** — customer footfall (grain: Store × Week)
`customer_count`, `coupons_used`

---

## ETL Pipeline (SSIS)

### Stage 1 — Source to Staging

| Source | Staging Table | Key Steps |
|---|---|---|
| `WSDR.csv` | `FactSales_Staging` | Raw load → typed: StoreID (INT), Units (INT), Price (DECIMAL), MarginPct (DECIMAL), ValidField (BIT) |
| `WSDR.csv` | `Time_Staging` | `SELECT DISTINCT week AS WeekNumber` |
| `WSDR.csv` + `DEMO.csv` | `Store_Staging` | Sorted merge join (Left Outer on STORE) to preserve all stores even if DEMO is missing |

### Stage 2 — Staging to Dimensions & Fact

**Data Cleansing — `DEMO.csv`**
All demographic columns arrive as `varchar`. Cleaned with:
```sql
TRY_CONVERT(DECIMAL(5,2), NULLIF(LTRIM(RTRIM([column])), ''))
```
Rules: strip whitespace → empty string to `NULL` → non-numeric to `NULL` via `TRY_CONVERT`.

**Promotion flag transformation (Store_Staging → `dim_Store`)**
```
(Promotion == "B" || Promotion == "C" || Promotion == "S") ? 1 : 0
```
`B`, `C`, `S` = promoted week → `1`. `NULL` or other → `0`.

**Income transformation**
```
median_income = EXP(LogMedianIncome)
```
Raw `INCOME` field in DEMO is the natural log of median household income. Exponentiated to a readable dollar value; both `median_income` and `log_median_income` are retained in `dim_Store`.

**Week-of-year derivation**
```
week_no_year = ((WeekNumber - 1) % 52) + 1
```

**`fact_Sales` aggregation** (grain: Store × Week, aggregated from Store × UPC × Week)

| Input | Operation | Output |
|---|---|---|
| StoreID, WeekNumber | Group By | — |
| Units | SUM | `units` |
| Price | AVG | `price` |
| MarginPct | AVG | `margin_pct` |
| ValidField | MAX | `valid_field` (1 if any row valid) |
| Price × Units | SUM | `total_sales` |

---

## Business Questions Answered

Five questions were selected to drive the warehouse design and analytical layer.

**BQ1 — Which stores perform best and worst in total sales and profit margin?**
Aggregated `total_sales` and avg `margin_pct` by store. Store 54 led in total sales across the sample; Store 33 ranked lowest.

**BQ4 — How much do promotions increase unit sales and revenue?**
Promotional weeks showed higher unit sales but non-promotional weeks still drove the majority of overall revenue — consistent with the literature finding that promotions shift timing rather than create new demand (Nijs et al., 2001).

**BQ7 — How do seasonal events affect weekly sales?**
Total weekly sales peaked around week 20, with smaller spikes at weeks 9, 28, and 36 — likely corresponding to spring and back-to-school periods.

**BQ8 — How do income levels around each store relate to total sales?**
Higher-income neighborhoods generally showed stronger sales, but lower-income stores like Store 12 ($21,480 median income) still achieved high total sales, suggesting traffic volume and promotions compensate for income differences.

**BQ10 — Which demographic factors influence coupon redemption the most?**
`INCOME` had the strongest positive correlation with coupon savings (r = 0.39). `NOCAR` (−0.49), `ETHNIC` (−0.41), and `POVERTY` (−0.40) showed the strongest negative correlations — indicating unequal access to promotional savings across store neighborhoods.

---

## Physical Design

**Indexing**
- `fact_Sales`: clustered index on `(time_key, store_key)` for fast week/store range scans
- Covering index including `total_sales`, `margin_pct`, `units`, `price` for trend queries
- All dimension PKs indexed

**Partitioning**
`fact_Sales` partitioned by year for efficient weekly loads and archival. Active window: 3–5 years in hot storage; older data archived to cheaper tier.

**Aggregates**
Pre-built summary tables by month, quarter, and year. Refreshed post-ETL load. Avoids full scans on reporting queries.

**SCD Type 2 on `dim_Store`**
Demographic attributes (income, poverty rate, etc.) change over time. A new record is inserted on change with `valid_from` / `valid_to` timestamps. Historical point-in-time analysis preserved.

**Compression**
Final DW tables use SQL Server page compression. Staging tables remain uncompressed for fast bulk inserts.

---

## Project Structure

```
dominicks-data-warehouse/
├── SourceData/
│   ├── WSDR.csv              # Weekly movement — soft drinks
│   ├── WTPA_done.csv         # Weekly movement — toilet tissue (cleaned)
│   ├── ccount.csv            # Daily customer counts
│   ├── demo.csv              # Store demographics
│   └── UPCTTI.csv            # UPC product master
│
├── DDL/
│   ├── staging_tables.sql    # Staging schema creation
│   ├── dim_store.sql
│   ├── dim_time.sql
│   ├── fact_sales.sql
│   └── fact_store_traffic.sql
│
├── SSIS/
│   ├── Load_FactSales.dtsx
│   ├── Load_DimStore.dtsx
│   └── Load_DimTime.dtsx
│
├── Reports/
│   ├── Report1_DataExploration.pdf
│   ├── Report2_LogicalPhysicalDesign.docx
│   ├── Report3_ETL_Mapping.docx
│   └── Report4_FinalDeliverable.docx
│
└── README.md
```

---

## Key Findings

A few things stood out as genuinely interesting across the full project.

The inverse relationship between customer traffic and basket size was striking — most high-traffic stores had average baskets under $50, while a handful of lower-traffic stores exceeded $250. Dominick's was effectively operating two distinct store models simultaneously without explicitly designing for that split.

Coupon redemption correlating most strongly with income (positively) and poverty (negatively) raises real questions about whether promotions are reaching the customers who benefit most from them — or whether the mechanics of coupon redemption create access barriers in lower-income neighborhoods.

The promotion lift analysis supported Nijs et al. (2001) directly: unit sales spiked during promotional weeks but non-promotional periods still dominated total volume, suggesting promotions were pulling demand forward rather than growing the category.

---

## References

Drèze, X., Hoch, S. J., & Purk, M. E. (1994). Shelf Management and Space Elasticity. *Journal of Retailing.*

Hoch, S. J., Drèze, X., & Purk, M. E. (1994). EDLP, Hi-Lo, and Margin Arithmetic. *EconBiz.*

Nijs, V., Dekimpe, M., Steenkamp, J.-B., & Hanssens, D. (2001). The Category-Demand Effects of Price Promotions. *Marketing Science.*

Sanders, J. (2024). Dynamic Pricing for Perishables. *INFORMS PubsOnline.*

University of Chicago Booth School of Business, Kilts Center. Dominick's Dataset. https://www.chicagobooth.edu/research/kilts/research-data/dominicks

