# Master QA and Test Case Template

This document provides a professional, standardized template for tracking Quality Assurance (QA) testing throughout the migration project. It ensures that the client and QA teams have clear visibility into what is being tested, how it is tested, and the outcome.

Below the template, you will find concrete sample test cases covering Data (ETL), APIs, and the React Frontend.

---

## 📋 Standard Test Case Template

This format will be used in our Test Management tool (or Excel/Jira) to document all testing efforts.

| Test ID | Module | Scenario / Description | Pre-conditions | Test Steps | Expected Result | Actual Result | Status | Notes / Defect ID |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `[ID]` | `[Area]` | `What are we testing?` | `What must be true first?` | `1. Step one...` | `What should happen?` | `What actually happened?` | 🟢 Pass / 🔴 Fail | `Links/Comments` |

---

## 🧪 Sample Test Cases

Here are representative test cases for the different layers of our architecture to demonstrate our comprehensive testing approach.

### 1. Data Engineering & ETL Validation
*Ensuring data is accurately extracted from source systems and correctly transformed into PostgreSQL.*

| Test ID | Module | Scenario / Description | Pre-conditions | Test Steps | Expected Result | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **TC-DATA-001** | ETL Pipeline | Verify total row count matches between source (Databricks) and target (PostgreSQL) for Sales table. | Nightly ETL job has completed successfully. | 1. Query source for total count.<br>2. Query target for total count.<br>3. Compare results. | Source count exactly matches target count; 0 records lost. | 🟢 Pass |
| **TC-DATA-002** | Data Transformation | Validate `Total Revenue` calculation logic in PostgreSQL view. | Raw transaction data is loaded into staging tables. | 1. Identify 5 sample raw orders.<br>2. Run manual math on raw data.<br>3. Compare with PostgreSQL aggregated view. | The calculated total matches the automated PostgreSQL view output. | 🟢 Pass |
| **TC-DATA-003** | Data Quality | Check for Null values in mandatory fields (e.g., `Customer_ID`). | Data is loaded into PostgreSQL. | 1. Run query to find NULLs in `Customer_ID`. | Query returns 0 rows. No critical missing data. | 🟢 Pass |

### 2. Backend Services & API Testing
*Ensuring the REST APIs deliver correct, secure, and performant data to the React frontend.*

| Test ID | Module | Scenario / Description | Pre-conditions | Test Steps | Expected Result | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **TC-API-001** | Authentication | Verify API blocks unauthorized access. | User does not have a valid JWT token. | 1. Send GET request to `/api/v1/sales-dashboard` without a token header. | API returns `401 Unauthorized` status code. Data is protected. | 🟢 Pass |
| **TC-API-002** | Data Fetch | Verify the API returns correct JSON payload for regional filters. | Database has data for "North America". | 1. Send GET request to `/api/v1/sales?region=NA`. | API returns `200 OK` and a JSON array containing only NA sales records. | 🟢 Pass |
| **TC-API-003** | Performance | Validate API response time under normal load. | API server is running on Dev/QA environment. | 1. Send GET request to dashboard summary endpoint. | API responds in under 500 milliseconds. | 🟢 Pass |

### 3. React Frontend & User Interface
*Ensuring the dashboards are interactive, match the designs, and behave exactly like (or better than) the old Power BI reports.*

| Test ID | Module | Scenario / Description | Pre-conditions | Test Steps | Expected Result | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **TC-UI-001** | Dashboard View | Verify the main KPI cards load and display correct formatted numbers. | User is logged in and API is running. | 1. Navigate to main dashboard.<br>2. Observe KPI cards at top. | Cards display correctly (e.g., "$1.2M", "4,500 Users") matching API data. | 🟢 Pass |
| **TC-UI-002** | Interactive Filters | Verify Date Range picker correctly filters the bar chart. | Dashboard is fully loaded. | 1. Click Date Filter.<br>2. Select "Last 30 Days".<br>3. Click Apply. | Chart dynamically re-renders to show only the last 30 days of data. | 🟢 Pass |
| **TC-UI-003** | Export Feature | Validate the "Export to PDF" functionality. | User is viewing a generated report. | 1. Click "Export" button.<br>2. Select "PDF". | Browser downloads a perfectly formatted PDF matching the on-screen report. | 🟢 Pass |
| **TC-UI-004** | Responsive Design | Verify the layout on a mobile device screen size. | Application is running on staging. | 1. Open app.<br>2. Resize browser window to mobile width (or use device emulator). | Charts stack vertically, side menu collapses into a hamburger icon, text remains legible. | 🟢 Pass |
