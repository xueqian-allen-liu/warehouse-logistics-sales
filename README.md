# Warehouse Logistics & Sales Database (MySQL)

A **27-table normalized MySQL schema** for a B2B wholesale food warehouse. It models the rules that QuickBooks can't: several units per item, catch-weight products, customer-specific pricing, batch costing and interchangeable brands. It's designed as the backend for a planned web app that will replace the business's current desktop tools.

> Status: schema and tests are complete; not yet in production. All sample data is placeholder data (`Vendor A`, `Brand A`, ...).

![Schema diagram](./wlsdb.png)

## Real-world rules it handles
| Business rule | How the schema models it |
|---|---|
| One product, many brands/pack sizes ("sushi tuna" = Brand A 20 lb case, Brand B 30 lb case) | `functional_items` → `items` (SKU-level), with a self-referencing `functional_categories` hierarchy |
| Customers order in cases, packs or pounds | `units_of_measure` + per-item `item_unit_conversions` (e.g. 1 CS = 20 LB) |
| Catch-weight items billed on actual weight | `items.is_variable_weight`, `moq_weight`; invoice lines store actual weight |
| Break-case sales and minimum order quantities | `break_case_allowed`, `default_moq` |
| Negotiated prices per customer | `customer_item_prices` |
| Same item from several vendors at changing costs | `item_vendors`, `item_vendor_cost_history`, `item_batches` (one batch, one vendor, one cost) |
| Substitutes when an item is out | `item_substitutions` |
| Delivery windows per customer | `delivery_day_hours` |
| Bilingual staff search (English/Chinese) | `functional_item_aliases` with `language_code` |
| Inventory movement | `inventory_transactions` |
| Accounts receivable | `invoices`, `invoice_items`, `statements`, `payments` with many-to-many allocation tables |
| Payables | `vendor_bills`, `vendor_bill_items`, `expenses`, `financial_accounts` |

## Files
| File | Purpose |
|---|---|
| [`schema.sql`](schema.sql) | Creates `wls_db` and all 27 tables with keys and constraints |
| [`db_tests.sql`](db_tests.sql) | Placeholder data plus test queries (e.g. case → pound conversion) |
| `wlsdb.png` | ER diagram |

## Run it
```sql
SOURCE schema.sql;
SOURCE db_tests.sql;
```
Written for MySQL 8.

## Example: convert 3 cases to pounds
```sql
SELECT 3 * conversion_factor AS pounds
FROM item_unit_conversions
WHERE item_id = 1 AND from_unit_id = 2 AND to_unit_id = 3;   -- 1 CS = 20 LB -> 60
```

## Roadmap
- Seed a larger placeholder dataset and add analytics views (margin by customer, inventory valuation)
- Serve as the backend for the Next.js / React migration of the [Wholesale Ops Toolkit](https://github.com/xueqian-allen-liu/wholesale-ops-toolkit)
