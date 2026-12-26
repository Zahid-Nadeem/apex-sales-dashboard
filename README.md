

https://github.com/user-attachments/assets/b2dc89c4-e098-48f6-bcd1-e80f09cb5d4c

# Oracle APEX Sales Dashboard

An interactive sales dashboard built with **Oracle APEX** on top of an Oracle Database table (`SALES_DATA`). A single city filter at the top of the page updates every chart and the total sales figure at once.

## Demo

![Dashboard demo](screenshots/dashboard_demo.gif)

*(A full screen recording, `Sales View - updated.mp4`, is available in the `screenshots` folder.)*

## Features

- **Monthly Sales Trend**: line chart of `net_amount` by `order_date`, grouped by month.
- **Sales by Category**: pie chart of `net_amount` by `category`.
- **Sales by Region**: bar chart of `net_amount` by `region`.
- **Profit Margin by Category**: bar chart of profit margin percentage by `category`.
- **Total Sales**: figure at the top right of the page that changes with the selected city.
- **City filter**: dropdown at the top of the page (`P2_CITY`) that refreshes all charts and the total. Selecting `- All Cities -` shows the full data.

## Tech stack

- Oracle APEX (Page Designer, JET charts, dynamic actions)
- Oracle Database / SQL
- Data loaded from CSV into the `SALES_DATA` table

## Chart queries

**Monthly Sales Trend**
```sql
select trunc(order_date, 'MM') as order_month,
       sum(net_amount)         as total_sales
from   sales_data
where  (:P2_CITY is null or city = :P2_CITY)
group  by trunc(order_date, 'MM')
order  by 1
```

**Sales by Category**
```sql
select category, sum(net_amount) as total_sales
from   sales_data
where  (:P2_CITY is null or city = :P2_CITY)
group  by category
order by 2 desc
```

**Sales by Region**
```sql
select region, sum(net_amount) as total_sales
from   sales_data
where (:P2_CITY is null or city = :P2_CITY) and (:P2_REGION is null or region = :P2_REGION)
group by region
order by 2 desc
```

**Profit Margin by Category**
```sql
select category,
       round(sum(profit) / sum(net_amount) * 100, 1) as margin_pct
from   sales_data
where  (:P2_CITY is null or city = :P2_CITY)
group  by category
order by 2 desc
```

**Total Sales** (Dynamic Content region)
```sql
select nvl(sum(net_amount), 0)
from   sales_data
where  (:P2_CITY is null or city = :P2_CITY)
```

## How the city filter works

1. `P2_CITY` is a Select List page item populated by `select distinct city as d, city as r from sales_data order by 1`, with a null option of `- All Cities -`.
2. Each chart query includes `(:P2_CITY is null or city = :P2_CITY)`.
3. `P2_CITY` is listed under **Page Items to Submit** for each region.
4. A dynamic action on `P2_CITY` (event: Change) refreshes all chart regions and the Total Sales region.

## Repository structure

```
apex-sales-dashboard/
├── README.md
├── app/                    # APEX application export (SQL script)
├── database/
│   ├── sales_data_ddl.sql  # table definition
│   └── sales_data.csv      # sample data
└── screenshots/            # screenshots / demo recording
```

## Setup

1. Create the table by running `database/sales_data_ddl.sql` in SQL Workshop.
2. Load `database/sales_data.csv` into `SALES_DATA` (SQL Workshop > Utilities > Data Workshop > Load Data).
3. In App Builder, choose **Import** and select the SQL file from `app/`.
4. Run the application and open the **Sales View** page.

## Author

**Zahid Nadeem**
ERP and database professional (SQL, Oracle, ERP implementation)
[LinkedIn](https://linkedin.com/in/zahid-nadeem-butt-1ba69421)
