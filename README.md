# Corporate Expense Management & Approval System

### A No-Code Business Process Automation Project Using Google AppSheet and Google Sheets

## Project Overview

The Corporate Expense Management & Approval System is a no-code business application designed to digitize and streamline employee expense submission, approval, payment processing, and financial reporting.

The application integrates Google AppSheet with Google Sheets to create a centralized expense management platform, reducing dependence on manual paperwork, fragmented spreadsheets, and traditional approval processes.

The system provides an interactive dashboard that enables users to monitor expense requests, track their approval and payment status, filter transactions across multiple months, and export expense records for further financial analysis.

## Business Problem

Traditional employee expense management processes often involve several operational challenges:

- Manual expense submission and documentation
- Delays in managerial approval
- Limited visibility into pending expense requests
- Difficulty tracking approved but unpaid expenses
- Fragmented financial records
- Time-consuming monthly reporting
- Limited transparency across departments
- Inefficient communication between employees, managers, and accounts personnel

This project addresses these challenges through a centralized digital expense management solution.

## Project Objectives

- Digitize employee expense submission.
- Streamline the expense approval process.
- Improve financial and operational transparency.
- Centralize employee and expense information.
- Monitor outstanding expense payments.
- Enable dynamic monthly expense reporting.
- Reduce manual administrative activities.
- Support data-driven financial decision-making.

## Technology Stack

| Technology | Purpose |
|---|---|
| Google AppSheet | No-code application development |
| Google Sheets | Centralized data storage |
| AppSheet Expressions | Business logic and dynamic filtering |
| AppSheet Actions | Approval, rejection, payment and export operations |
| AppSheet Slices | Status-based data segmentation |
| AppSheet Views | Application interface and navigation |
| CSV Export | External reporting and Excel-based analysis |

## System Users

The application is designed around three primary organizational roles.

### Employee

- Submit expense requests.
- Provide expense descriptions and amounts.
- Attach supporting receipts.
- View individual expense requests.
- Monitor expense approval and payment status.

### Manager

- Review submitted expense requests.
- Approve or reject expenses.
- Monitor pending approvals.
- Record approval-related information.

### Accounts Personnel

- Review approved expenses.
- Monitor outstanding payments.
- Update payment status.
- Review paid expense records.
- Export expense information for financial reporting.

## Business Process Workflow

The expense management process follows a structured workflow:

1. An employee submits an expense request.
2. The expense receives a Submitted status.
3. The manager reviews the expense.
4. The request is either Approved or Rejected.
5. Approved expenses move to the Awaiting Payment stage.
6. Accounts personnel process the payment.
7. The expense status is updated to Paid.
8. Expense information is reflected in the reporting dashboard.

## Core Application Features

### 1. Employee Management

The application maintains employee information, including employee ID, name, email address, department, organizational role, and reporting manager.

### 2. Expense Submission

Employees can submit expense requests containing transaction dates, expense categories, amounts, descriptions, and supporting documentation.

### 3. Expense Categorization

Expense requests are classified into categories such as:

- Travel
- Food
- Office
- Other expenses

This classification supports structured reporting and expense analysis.

### 4. Expense Approval Management

Submitted expenses can be reviewed and assigned an appropriate approval status, supporting a structured authorization workflow.

### 5. Payment Tracking

Approved expenses are displayed separately from paid expenses, providing visibility into outstanding employee reimbursements.

### 6. Rejected Expense Monitoring

Rejected expenses are maintained in a separate view for reference, transparency, and operational review.

### 7. Individual Expense Tracking

The My Requests view enables users to monitor their individual expense requests and associated transaction statuses.

### 8. Interactive Financial Dashboard

The dashboard consolidates four major expense summaries:

- Pending Approval Summary
- Awaiting Payment Summary
- Paid Expense Summary
- Rejected Expense Summary

Each summary provides transaction-level information and aggregated expense amounts.

### 9. Dynamic Multi-Month Filtering

A centralized month filter enables users to select:

- A single month
- Multiple months simultaneously
- All available months

The dashboard summaries dynamically update according to the selected reporting periods.

### 10. Data Export

Expense records can be exported in CSV format for further analysis using Microsoft Excel or other analytical tools.

### 11. Responsive Application Interface

The application supports desktop and mobile interfaces, allowing users to access expense information through compatible devices.

## Database Structure

The application uses three primary data tables.

### Employees

Stores employee master data, departmental information, organizational roles, and reporting relationships.

### Expenses

Stores expense transaction records, including expense identifiers, submission dates, employee information, categories, amounts, descriptions, receipts, approval information, status, and remarks.

### DashboardFilter

Stores the selected reporting months used to dynamically filter dashboard information.

## Business Logic and Data Filtering

AppSheet expressions are used to implement dynamic business logic and status-based expense segmentation.

The application utilizes functions such as:

- AND()
- OR()
- IN()
- LOOKUP()
- LIST()
- SORT()
- UNIQUE()
- TEXT()
- USEREMAIL()

These functions support conditional filtering, user identification, reporting period selection, and dynamic dashboard updates.

## Financial and Operational Reporting

The dashboard supports monitoring of the following operational metrics:

| Metric | Description |
|---|---|
| Pending Approval Amount | Total submitted expenses awaiting approval |
| Awaiting Payment Amount | Approved expenses not yet paid |
| Paid Expense Amount | Expenses marked as paid |
| Rejected Expense Amount | Total value of rejected expense requests |
| Monthly Expense Requests | Expense requests within selected reporting periods |

These metrics represent expense request and reimbursement statuses rather than independently recognized accounting expenses.

## Business Value

The proposed system provides several potential organizational benefits:

- Improved expense visibility
- Reduced administrative workload
- Faster expense approval processes
- Better reimbursement tracking
- Centralized financial information
- Improved operational transparency
- Simplified monthly reporting
- Enhanced management decision-making

## Project Screenshots

### Main Dashboard

![Main Dashboard](screenshots/dashboard.png)

### Expense Submission Form

![Expense Submission](screenshots/expense-submission.png)

### Pending Approval

![Pending Approval](screenshots/pending-approval.png)

### Awaiting Payment

![Awaiting Payment](screenshots/awaiting-payment.png)

### Paid Expenses

![Paid Expenses](screenshots/paid-expenses.png)

### Rejected Expenses

![Rejected Expenses](screenshots/rejected-expenses.png)

### Multi-Month Filtering

![Multi-Month Filtering](screenshots/month-filter.png)

### Mobile Application Interface

![Mobile Interface](screenshots/mobile-interface.png)

## Application Setup

1. Create a Google Sheets workbook containing the required data tables.
2. Connect the workbook to Google AppSheet.
3. Configure column types and primary keys.
4. Create status-based data slices.
5. Configure expense submission and management views.
6. Create approval, rejection, and payment actions.
7. Configure the centralized dashboard.
8. Implement dynamic month-filtering expressions.
9. Configure CSV export functionality.
10. Test the workflow using sample expense transactions.

## Future Enhancements

- Native Excel (.xlsx) report generation
- Customized downloadable file names
- Consolidated Excel reports with multiple worksheets
- Automated email notifications
- Multi-level approval hierarchy
- Department-wise expense budgeting
- Expense limit validation
- Budget versus actual expense analysis
- Advanced expense analytics
- Audit trail and activity logging
- Integration with accounting and ERP systems
- Enhanced user-level security controls

## Skills Demonstrated

- Business Process Analysis
- Financial Process Automation
- No-Code Application Development
- Database Design and Data Modeling
- Business Logic Implementation
- Workflow Management
- Dashboard Development
- Financial Reporting
- Data Filtering and Transformation
- User Interface Design
- Expense and Reimbursement Management

## Project Disclaimer

This application is a demonstration project developed using sample data for educational and professional portfolio purposes. Production deployment would require appropriate security controls, user access validation, audit mechanisms, and organizational approval policies.

## Author

**Md. Nur Hossain Joy**

Interests: Business Analytics, Financial Technology, Financial Process Automation, Data Analytics, and Business Intelligence.
