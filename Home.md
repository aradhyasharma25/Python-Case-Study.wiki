Welcome to the Python-Case-Study wiki!

## **Problem Statement**

A bank operates two branches: North and Southeast. Each branch has a call center to manage customer interactions. Customer data is stored in an Excel file with multiple tabs containing various details, such as demographics, call records, account information, and transactions. The goal is to create a comprehensive dataset at the customer level by integrating and cleaning these different data sources. Additionally, analyze and present the data through various metrics and frequency distributions.

## **Approach to Solve the Problem in Python**

1. **Import Libraries**:
   - Used `pandas` for data manipulation, `numpy` for numerical operations, and `datetime` for date and time operations.

2. **Loading Data and Data Cleaning**:
   - Read the Excel file and load each tab into separate data frames.
   - Addressed data quality issues such as missing values, duplicates, and inconsistent formats.
   - Standardized formats for dates, categorical variables, and numerical values.

3. **Data Integration and Feature Engineering**:
   - Merged data from different tabs into a single data frame at the customer level using customer IDs.
   - Calculated metrics for each customer, including - Number of open accounts, Number of inbound calls made, Total balance as of 1st June 2013, Average 
     time spent on calls, Number of days since the last call, Month on books (tenure with the bank) etc.
   - Compiled the calculated metrics into a single data frame and exported to a new Excel file.

4. **Insights**
   Bivariate Analysis:
     - Calculated the bivariate frequency distribution of customers by gender and age-group.
   Branch-Region Call Analysis:
     - Calculated the bivariate frequency distribution of calls by branch-region of the account and region of the call center.
     - Identified regions based on the account number.

By following these steps, I integrated and analyzed the customer data efficiently, leading to valuable insights for the Bank.