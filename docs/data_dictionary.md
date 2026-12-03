# Data Dictionary - Servicing Ledger Exports

Each regional export is a UTF-8 CSV file with a header row and the following columns:

| Column | Type | Description |
| --- | --- | --- |
| loan_id | string | Unique loan identifier. |
| product | string | Lending product family. |
| region | string | Booking region of the account. |
| status | string | One of `CURRENT`, `DELINQUENT`, `CLOSED`, `CHARGE_OFF`. |
| outstanding_principal | decimal | Remaining principal in USD. Zero for closed accounts. |
| apr_percent | decimal | Nominal annual percentage rate, expressed as a percent. |
| days_past_due | integer | Days past the contractual due date at snapshot time. |
| opened_date | date | ISO date on which the account was booked. |

The snapshot date for the 2025 Q3 exports is 2025-09-30.
