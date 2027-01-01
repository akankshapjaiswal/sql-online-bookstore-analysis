# Online Bookstore Analysis (SQL)

## Overview
A PostgreSQL practice project that answers 20 questions about an online
bookstore's books, customers and orders.

## Key findings
- **Total revenue:** $75,628.66
- **Best-selling genre:** Mystery, with 504 copies sold
- **Top customer:** Kim Turner, who spent about $1,399
- **Repeat customers:** 139 customers ordered more than once

## Database
| Table | Holds | Key columns |
|---|---|---|
| `Books` | Catalogue and stock | `Book_ID`, `Genre`, `Author`, `Price`, `Stock` |
| `Customers` | Customer details | `Customer_ID`, `City`, `Country` |
| `Orders` | One book per order row | `Order_ID`, `Customer_ID`, `Book_ID`, `Quantity`, `Total_Amount` |

`Orders` links to both `Books` and `Customers`.

## Questions answered
- **Catalogue and stock:** books by genre and publication year, price and
  stock extremes, stock left after orders
- **Sales:** total revenue, orders in November 2023, copies sold by genre and
  author, most frequently ordered book
- **Customers:** repeat buyers, highest spender, cities of customers who
  spent over $30

## SQL skills used
Filtering, sorting, aggregation (`SUM`, `AVG`, `COUNT`), `GROUP BY` and
`HAVING`, joins (inner and left), subqueries, `COALESCE`

## How to run
1. Create a database named `OnlineBookstore` and connect to it.
2. Run the `DROP TABLE` and `CREATE TABLE` statements in
   `online_bookstore_analysis.sql`.
3. Import the data into `Books` and `Customers` first, then `Orders`.
4. Run the queries.

## Credit
Based on a project shared by SatishDhawale on GitHub.
