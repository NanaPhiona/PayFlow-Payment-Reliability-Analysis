# PayFlow – Payment Reliability Analysis

**A Fintech Data Analytics Case Study | 2025**

## Project Overview

PayFlow is a fictional digital payments company experiencing an increase in payment failures and customer complaints. Management wants to understand the factors contributing to unsuccessful transactions, identify performance gaps across payment channels and providers, and determine where operational improvements are needed.

This project uses data analytics to investigate payment reliability, evaluate transaction performance, identify customer impact, and develop actionable business recommendations.

The analysis follows an end-to-end data analytics workflow using Python, SQL, and Power BI.

> **Dataset Disclaimer:** This project uses synthetic data created for educational and portfolio demonstration purposes. PayFlow is a fictional company. The findings do not represent the performance of a real financial institution or payment service provider.

## Business Problem

Payment failures can affect customer experience, operational efficiency, and confidence in digital payment services.

PayFlow's management needs answers to the following questions:

1. What is the overall payment success and failure rate?
2. Which payment channels experience the highest failure rates?
3. Which payment providers contribute most to payment failures?
4. What are the leading reasons for unsuccessful transactions?
5. During which periods are payment failures more frequent?
6. Which customer segments and regions experience more payment failures?
7. What is the relationship between failed transactions and customer complaints?
8. What transaction value is associated with unsuccessful payments?
9. What operational improvements should management prioritise?

## Project Objectives

- Evaluate overall payment reliability and transaction performance.
- Identify underperforming payment channels and providers.
- Investigate the main reasons behind transaction failures.
- Examine time-based patterns in payment failures.
- Assess the impact of unsuccessful transactions on customers.
- Quantify failed transaction value for further financial investigation.
- Develop evidence-based recommendations for management.

## Tools and Technologies

| Tool                 | Purpose                                                          |
| -------------------- | ---------------------------------------------------------------- |
| Python               | Data loading, cleaning, validation and exploratory data analysis |
| Pandas               | Data manipulation and analysis                                   |
| NumPy                | Numerical operations                                             |
| Matplotlib           | Data visualisation                                               |
| Seaborn              | Statistical visualisation                                        |
| SQL (DuckDB)         | Business queries and analytical investigation                    |
| Power BI             | Interactive dashboards and KPI reporting                         |
| Microsoft Word       | Business insights and recommendations report                     |
| Microsoft PowerPoint | Stakeholder presentation                                         |

## Dataset Description

The project uses three synthetic CSV datasets.

| Dataset               | Records | Description                                                                       |
| --------------------- | ------: | --------------------------------------------------------------------------------- |
| customers.csv         |  10,000 | Customer information, segments, regions and signup dates                          |
| payment_providers.csv |       6 | Payment provider information                                                      |
| transactions.csv      |  50,000 | Payment transactions, channels, amounts, statuses, failure reasons and complaints |

The transaction dataset contains information such as:

- Transaction ID
- Customer ID
- Transaction date and time
- Payment channel
- Transaction type
- Transaction amount
- Payment provider
- Customer segment
- Region
- Transaction status
- Failure reason
- Customer complaint indicator
- Processing time

## Analytical Process

### 1. Data Understanding and Quality Assessment

The datasets were examined to understand their structure, identify relationships, and assess data quality.

The assessment covered:

- Dataset dimensions and column types.
- Duplicate records and identifiers.
- Missing values.
- Invalid transaction amounts.
- Customer and provider references.
- Transaction date ranges.
- Transaction status distribution.
- Business-rule inconsistencies.

One important data-quality issue was identified: some transactions occurred before the corresponding customers' signup dates.

A total of 12,169 transactions (24.34%) were recorded before customer signup dates, affecting 3,937 customers. This issue was retained for investigation rather than silently removing the records.

### 2. Exploratory Data Analysis

Exploratory analysis was performed using Python to investigate:

- Overall transaction performance.
- Payment channel and provider performance.
- Failure reasons.
- Monthly and hourly failure patterns.
- Transaction amounts and failed transaction value.
- High-value failed transactions.
- Processing times.
- Customer complaints.
- Customer segments and regional performance.
- Customers experiencing repeated failures.
- Provider and channel failure patterns.

### 3. SQL Analysis

DuckDB was used to perform structured queries and answer business questions.

The SQL analysis covered transaction performance, provider and channel comparisons, customer complaints, high-value failed transactions, and customer signup-date inconsistencies.

### 4. Power BI Dashboard Development

An interactive Power BI report was developed with four analytical pages.

**Page 1: Executive Overview**

Provides a high-level view of payment reliability through key performance indicators, monthly trends, channel performance, provider performance and leading failure reasons.

**Page 2: Failure Analysis**

Examines failure reasons, payment channels, provider-related failure patterns and hourly payment performance.

**Page 3: Provider & Channel**

Compares providers and payment channels using transaction volumes, failure rates, failed transaction values and a provider-channel performance matrix.

**Page 4: Customer Impact**

Examines failure patterns across customer segments and regions, customer complaints, and customers experiencing repeated transaction failures.

## Key Business Findings

The following findings were obtained from the analysis of 50,000 synthetic transactions.

### Overall Payment Performance

| Metric                   |             Result |
| ------------------------ | -----------------: |
| Total Transactions       |             50,000 |
| Successful Transactions  |             45,624 |
| Failed Transactions      |              4,376 |
| Success Rate             |             91.25% |
| Failure Rate             |              8.75% |
| Failed Transaction Value | UGX 432.19 million |

The overall payment failure rate was 8.75%, indicating an opportunity to improve payment reliability.

The UGX 432.19 million represents the value associated with failed transactions. It should not be interpreted as confirmed financial loss without settlement and reconciliation evidence.

### Payment Channel Performance

| Payment Channel | Transactions | Failed Transactions | Failure Rate |
| --------------- | -----------: | ------------------: | -----------: |
| USSD            |        7,602 |                 974 |       12.81% |
| Card            |       10,036 |               1,147 |       11.43% |
| Mobile Money    |       20,899 |               1,636 |        7.83% |
| Bank Transfer   |       11,463 |                 619 |        5.40% |

USSD and Card recorded the highest failure rates, while Bank Transfer recorded the lowest.

### Payment Provider Performance

| Provider    | Failure Rate |
| ----------- | -----------: |
| MobiConnect |       12.81% |
| CardNet     |       11.43% |
| ApexMoney   |        9.56% |
| SwiftPay    |        6.11% |
| BankBridge  |        5.73% |
| FlowLink    |        5.07% |

MobiConnect recorded the highest failure rate, while FlowLink recorded the lowest.

CardNet was associated with the highest failed transaction value at approximately UGX 112 million, representing about 25.92% of the total failed transaction value.

### Leading Failure Reasons

The most frequently recorded failure reasons included:

| Failure Reason         | Failed Transactions |
| ---------------------- | ------------------: |
| Network Error          |                 907 |
| Insufficient Funds     |                 798 |
| Timeout                |                 681 |
| System Error           |                 540 |
| Provider Timeout       |                 443 |
| Authentication Failure |                 424 |
| Provider Unavailable   |                 219 |
| Bank Timeout           |                 215 |
| Invalid Account        |                 149 |

Network Error was the most frequently recorded failure reason.

### Time-Based Performance

Transactions processed between 18:00 and 21:00 recorded a failure rate of 11.66%, compared with 8.17% during other hours.

This represents a difference of 3.49 percentage points and suggests that evening payment performance deserves further investigation.

### Customer Impact

- Retail customers recorded the highest segment failure rate at 8.91%.
- The Northern region recorded the highest regional failure rate at 9.20%.
- A total of 808 failed transactions were associated with customer complaints.
- No successful transactions were recorded with customer complaints in this dataset.

These findings indicate areas where customer experience monitoring and operational investigation may be valuable.

## Business Recommendations

Based on the findings, the following actions are recommended:

1. **Investigate high-failure payment channels:** Prioritise USSD and Card to understand the operational and technical factors contributing to their elevated failure rates.

2. **Review provider performance:** Investigate MobiConnect's high failure rate and work with the relevant provider teams to identify possible causes.

3. **Reconcile failed transaction values:** Prioritise CardNet's failed transaction value for settlement and reconciliation review before estimating any actual financial loss.

4. **Improve network monitoring:** Investigate Network Error as the leading recorded failure reason and strengthen monitoring of network-related payment interruptions.

5. **Review evening payment performance:** Examine transaction volumes, provider availability and processing performance between 18:00 and 21:00.

6. **Strengthen customer support monitoring:** Investigate failed transactions associated with complaints and improve the process for tracking recurring customer issues.

7. **Investigate customer and regional patterns:** Review the higher failure rates observed among Retail customers and in the Northern region.

8. **Address data-quality issues:** Investigate transactions recorded before customer signup dates and introduce appropriate validation rules and monitoring.

## Deliverables

The project includes the following analytical outputs:

- Synthetic datasets in CSV format.
- Business brief and data dictionary.
- Data understanding and quality assessment.
- Python exploratory data analysis notebook.
- SQL analysis queries.
- Four-page Power BI dashboard.
- Business insights and recommendations report.
- Stakeholder presentation.

## Important Analytical Considerations

- The dataset is synthetic and does not represent real customer or payment-provider activity.
- Observed relationships should not automatically be interpreted as causal relationships.
- Failed transaction value is not equivalent to confirmed financial loss.
- Provider and channel performance should be interpreted alongside transaction volumes and other operational information.
- Transactions recorded before customer signup dates require further investigation before being treated as valid customer activity.

## Project Outcome

PayFlow demonstrates how Python, SQL and Power BI can be combined to investigate a fintech business problem, identify payment reliability patterns, communicate analytical findings and develop practical recommendations.

The project showcases an end-to-end approach to fintech data analytics, from data validation and exploratory analysis to dashboard development and stakeholder reporting.

---

**Project:** PayFlow – Payment Reliability Analysis  
**Industry:** Fintech / Digital Payments  
**Data Period:** January – December 2025  
**Dataset:** Synthetic  
**Tools:** Python, SQL (DuckDB), Power BI
