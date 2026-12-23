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

## Dashboard pages

### Hospital Overview
<img width="980" height="564" alt="Hospital Overview" src="https://github.com/user-attachments/assets/873ae950-ad1d-4678-8f66-439dfbf5c84b" />


### Insurance Claims Analysis
<img width="976" height="561" alt="Insurance claim Analysis" src="https://github.com/user-attachments/assets/f443e241-2b13-43f5-b7e2-0dc398367b5b" />


### Hospital Operations
<img width="971" height="555" alt="Hospital Operations" src="https://github.com/user-attachments/assets/4caa90af-a5d4-46d2-b6fa-1ddb89cd6dfe" />


### Financial Analysis
<img width="955" height="561" alt="Financial Analysis" src="https://github.com/user-attachments/assets/c4d14156-ca2d-486d-89b9-b5386b506132" />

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
