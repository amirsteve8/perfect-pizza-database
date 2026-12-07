# Perfect Pizza: Order and Delivery Database

A relational database that replaces a pizza shop's manual phone-order process. A regular customer's phone number pulls up their profile, orders are priced automatically with tax and delivery, deliveries are tracked by driver, and management gets weekly sales compared with the same week last year.

Built for Systems Analysis and Design (INFO 370) at Howard University, Fall 2026. I mapped the current process with data flow diagrams, designed the data model, and built a working prototype in SQLite.

## What's in here
| File | What it does |
|---|---|
| `perfect_pizza.sql` | Creates the 11 tables, loads 112 rows of sample data, calculates order totals, and runs the 8 report queries |

## Run it
```bash
sqlite3 -header -column pizza.db < perfect_pizza.sql
```
No setup beyond `sqlite3`, which comes with macOS. All sample people, phone numbers (202-555-xxxx) and orders are made up.

## Data model (11 tables)
```mermaid
erDiagram
    CUSTOMER ||--o{ PIZZA_ORDER : places
    KITCHEN_STAFF ||--o{ PIZZA_ORDER : prepares
    PIZZA_ORDER ||--|{ ORDER_ITEM : contains
    MENU_ITEM ||--o{ ORDER_ITEM : "is ordered as"
    PIZZA_ORDER ||--|| RECEIPT : "prints"
    PROMO |o--o{ RECEIPT : "printed on"
    PIZZA_ORDER ||--|| DELIVERY : "is delivered by"
    DRIVER ||--o{ DELIVERY : makes
    MANAGER ||--o{ WEEKLY_SALES : reviews
```
`WEEKLY_SALES` keeps this year's and last year's sales for each week so management can compare them.

## How totals work
Order subtotals are rolled up from `ORDER_ITEM`, then tax (10% D.C. meals tax) and a $3.99 delivery fee are added in SQL, so every order is priced the same way. Each customer's last order date is updated from their most recent order.

## Reports (queries a to h)
| Query | Question it answers |
|---|---|
| a | Look up a caller by phone number: name, address, last order date |
| b | Every order with customer, items, tax, delivery fee, total and driver |
| c | Deliveries per driver for the week |
| d | Weekly sales with the responsible manager |
| e | **Weekly sales vs. the same week last year**, in dollars and percent |
| f | Best-selling menu items by quantity and revenue |
| g | Which receipts carried a promo coupon |
| h | Orders and sales so far this week |

Sample output from query e:
```
WK_NUM  WK_START    WK_SALES  WK_LY_SALES  CHANGE_AMT  CHANGE_PCT
41      2026-10-05  11284.5   10697.25     587.25      5.5
44      2026-10-26  12890.1   11542.85     1347.25     11.7
45      2026-11-02  10712.4   11180.3      -467.9      -4.2
```
