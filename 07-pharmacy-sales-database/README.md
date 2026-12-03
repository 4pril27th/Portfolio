# Pharmacy Sales Management Database (SQL Server)

**Report:** [report.pdf](report.pdf) (in Vietnamese) · Course: Database Applications, NEU · Group project (4 members)

## Goal
Replace manual record-keeping at a retail pharmacy with a database that tracks drugs **by batch and expiry date**, in line with Good Pharmacy Practice (GPP).

## What I did
- Wrote user stories for pharmacists and managers, and modelled the purchasing, sales and return processes.
- Grew the data model step by step into 8 tables: staff, suppliers, customers, drug groups, drugs, batches, invoices and invoice lines. Each table has primary/foreign keys, unique keys and CHECK constraints, and line totals are computed columns.
- Wrote T-SQL **triggers** that recalculate invoice totals and update batch stock after every sale, edit or delete. A sale is rolled back if stock is insufficient (FEFO dispatch).
- Built reporting objects:
  - a table-valued function for opening and closing stock over any date range, split into usable and expired stock, with inventory value
  - a real-time stock view
  - a tiered **expiry-warning view** (dispose / red / strong / push-to-sell)
  - revenue views by day, month and quarter
