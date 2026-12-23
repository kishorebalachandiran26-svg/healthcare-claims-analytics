# Healthcare Claims & Operational Intelligence

An analytics project using MySQL and Power BI to analyse hospital admissions, insurance claims and billing.

## Objective

Bring patient, admission, claim and billing data into one interactive dashboard to monitor performance and support decisions.

## Tools

- **MySQL** for data storage
- **Power BI** for data modelling and visualisation
- **DAX** for measures

## Dataset

| Table | Records | Description |
|---|---|---|
| Patients | 500 | Age, gender and city |
| Doctors | 30 | Department and experience |
| Insurance | 8 | Provider and plan type |
| Admissions | 800 | Dates, type and length of stay |
| Billing | 800 | Billed, paid and balance amounts |
| Claims | 680 | Claim status, rejection reason and settlement |

## Dashboard Pages

1. **Hospital Overview:** patients, admissions, revenue and average treatment cost
2. **Insurance Claims Analysis:** approvals, rejections and insurer comparison
3. **Hospital Operations:** admission trends, doctor and department workload, length of stay
4. **Financial Analysis:** department revenue, payments and pending balances

## Screenshots

### Hospital Overview
![Hospital Overview](screenshots/hospital-overview.png)

### Insurance Claims Analysis
![Insurance Claims Analysis](screenshots/insurance-claims.png)

### Hospital Operations
![Hospital Operations](screenshots/hospital-operations.png)

### Financial Analysis
![Financial Analysis](screenshots/financial-analysis.png)

## Key Findings

- Total billed is ₹6.14 crore, of which 61.4% has been paid and ₹2.37 crore is pending.
- 74.1% of claims are approved, 14.6% rejected and 11.3% under review.
- Policy Exclusion is the most common rejection reason (27 claims).
- Oncology and General Medicine account for 48% of admissions.
- The average length of stay is 5 days.

## How to Run

1. Run the SQL script in MySQL 8 to create the `healthcare_db` database.
2. Open the `.pbix` file in Power BI Desktop.
3. Under **Transform data > Data source settings**, update the MySQL server and credentials if needed.
4. Click **Refresh**.

## Author

**B.Kishore**
