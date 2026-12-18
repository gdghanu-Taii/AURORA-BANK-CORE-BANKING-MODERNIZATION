# Aurora Bank — Core Banking Modernization

**Business Analyst · Personal case study · Banking**

Aurora Bank is a fictional bank. Its legacy system stores one balance per account and cannot reliably distinguish a retried payment from a new transfer. This case study translates those gaps into business requirements, a proposed PostgreSQL data model and acceptance scenarios.

## Project scope

I reviewed nine legacy tables, documented 15 requirement areas and mapped 25 business rules to a proposed 70-table model. The design covers VND accounts, deposits, transfers, approvals, ledger postings and reconciliation. The project ends at design review. It includes no production deployment or live customer data.

## Start here

| Artifact | What to look for |
| --- | --- |
| [Business requirements](docs/business-requirements.pdf) | Current state, business objectives, decisions awaiting confirmation and acceptance criteria |
| [ERD gallery](erd/README.md) | One domain overview and 13 detailed views with editable Graphviz files |
| [Table catalog](docs/table-catalog.md) | The 70 tables grouped by module |
| [Database design](docs/database-design.pdf) | Data dictionary, keys, integrity constraints, migration and accounting examples |
| [Traceability matrix](validation/traceability.md) | Requirements mapped to tables and business rules |
| [Data validation](validation/data-queries.md) | 25 business questions and proposed retrieval paths |

The project documents are in Vietnamese. The model and scenarios were reviewed on paper. The balances below are expected results.

## What happens when a payment confirmation arrives twice?

An account starts with VND 20,000,000 and a minimum balance of VND 1,000,000. The bank reserves VND 4,010,000 for an interbank transfer including fees. While waiting for confirmation, the customer makes a separate internal transfer costing VND 2,005,000.

| Event | Ledger balance (VND) | Active hold (VND) | Available (VND) |
| --- | ---: | ---: | ---: |
| Initial balance | 20,000,000 | 0 | 19,000,000 |
| 09:00 · Interbank request | 20,000,000 | 4,010,000 | 14,990,000 |
| 09:01 · Timeout | 20,000,000 | 4,010,000 | 14,990,000 |
| 09:10 · Internal transfer completes | 17,995,000 | 4,010,000 | 12,985,000 |
| 09:30 · Interbank success | 13,985,000 | 0 | 12,985,000 |
| 09:31 · Duplicate confirmation | 13,985,000 | 0 | 12,985,000 |

The first confirmation converts the hold into a posted debit. The duplicate is retained for audit and leaves the balance unchanged. Follow [the payment and hold relationships](erd/06-payments-holds.png) and [the ledger entries](erd/07-ledger.png) to see how the proposed model separates message history from financial postings.

## Business domains

![Aurora Bank business domains](erd/00-overview.png)
