# Data Dictionary

## customers.csv
- customer_id: unique customer
- customer_segment: Retail, SME, Premium
- region: customer region
- age_group: customer age band
- signup_date: signup date

## payment_providers.csv
- provider_id: unique provider
- provider_name: provider name
- provider_type: provider category

## transactions.csv
- transaction_id: unique transaction
- customer_id: customer
- transaction_datetime: transaction timestamp
- channel: Mobile Money, Bank Transfer, Card, USSD
- provider_id: payment provider
- transaction_type: Payment, Transfer, Bill Payment, Merchant Payment
- amount: transaction amount
- customer_segment: customer segment
- region: customer region
- status: Successful or Failed
- failure_reason: failure reason; None for successful transactions
- customer_complaint: Yes/No
- processing_time_seconds: processing duration

## KPI definitions
Failure Rate = Failed Transactions / Total Transactions
Success Rate = Successful Transactions / Total Transactions
Failed Transaction Value = Sum of amount for failed transactions
