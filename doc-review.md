Common account attribute sync integration design details:
===========================================================
8.4 Integration Logic / Solution
The RSI OTC Common Account Attribute Sync Integration is a scheduled OIC integration designed to synchronize Oracle Fusion reference values into ATP for use in validation logic across multiple OTC integrations.
1.	The scheduled OIC integration invokes the BI Publisher report "RSI OTC AR Account Attribute Sync Report" directly using the BI Publisher SOAP service. No ESS job is involved in this process.
2.	The BI report extracts active reference values from Oracle Fusion, including:
o	Value Set values
o	Lookup values
o	Receivable Activity Names
3.	The report retrieves data for the following Value Sets:
o	RSI_ACCOUNT_SECTOR
o	RSI_SECONDARY_ACCOUNT_SECTOR
o	RSI_INVOICE_TEMPLATE_NAME
o	RSI_RETURN_TO_DIVISION_REASON_CODE
o	RSI_CUSTOM_LATE_FEE_RULES
o	RSI_ACQUIRED_FROM
4.	The report retrieves data for the following Lookup Types:
o	AR_INV_DELIVERY_METHOD
o	ADJUST_REASON
5.	The report retrieves active Receivable Activity Names from Receivables and categorizes them as:
o	RSI_RECEIVABLE_ACTIVITY_NAME
6.	OIC receives the report output and parses all extracted records.
7.	For each record, OIC performs a MERGE operation into “RSI_OTC_CMN_FND_VS_VALUES_SYNC_TBL“ ATP table.
8.	If the record already exists in ATP based on VALUE_ID and ATTRIBUTE_CATEGORY, the existing record is updated.
9.	If the record does not exist in ATP, a new record is inserted.
10.	Upon successful completion of all merge operations, the integration is marked as successful and the ATP table becomes the centralized repository for account attribute validations.
11.	The synchronized values are subsequently used by various integrations for validations such as:
•	Preferred Delivery Method
•	Account Sector
•	Secondary Account Sector
•	Invoice Template Name
•	Return To Division Reason
•	Late Fee Rules
•	Acquired From
•	Adjustment Reasons
•	Receivable Activities
12.	Since the volume is expected to be only a few hundred records, the integration processes the entire dataset in a single execution cycle.


9.1.2 Pseudo-Code
1.	A scheduled integration "RSI OTC Common Account Attribute Sync Integration" is configured in OIC and executes on a predefined schedule.
2.	OIC invokes BI Publisher SOAP Service and executes report "RSI OTC AR Account Attribute Sync Report".
3.	The BI report extracts active Value Set values from Oracle Fusion for:
o	RSI_ACCOUNT_SECTOR
o	RSI_SECONDARY_ACCOUNT_SECTOR
o	RSI_INVOICE_TEMPLATE_NAME
o	RSI_RETURN_TO_DIVISION_REASON_CODE
o	RSI_CUSTOM_LATE_FEE_RULES
o	RSI_ACQUIRED_FROM
4.	The BI report extracts active Lookup values for:
o	AR_INV_DELIVERY_METHOD
o	ADJUST_REASON
5.	The BI report extracts active Receivable Activity Names and assigns category:
o	RSI_RECEIVABLE_ACTIVITY_NAME
6.	OIC receives the BI report output file and parses all extracted records.
7.	For each record received from the BI report:
o	Check whether the record already exists in ATP table RSI_OTC_CMN_FND_VS_VALUES_SYNC_TBL.
o	If record exists, update the existing record.
o	If record does not exist, insert a new record.
8.	After all records are processed successfully, complete the integration execution.



8.1.7 ATP Objects
Object Name	Object Type
RSI_OTC_CMN_FND_VS_VALUES_SYNC_TBL	TABLE


8.1.8 OIC Objects
Object Name	Object Type
RSI OTC Common Account Attribute Sync Integration	Scheduled Orchestration


8.1.9 BI Publisher Objects
Object Name	Object Type
RSI OTC AR Account Attribute Sync Data Model	DATA MODEL
RSI OTC AR Account Attribute Sync Report	REPORT

Common Customer and Site sync Integration:
==========================================
8.4 Integration Logic / Solution
High-Level Processing Logic
The RSI OTC Common Customer and Sites Sync Integration will synchronize Customer Account and Customer Site master data from Oracle Fusion Cloud ERP to Oracle ATP.
1.	Scheduled Integration executes based on configured frequency.
2.	Integration reads runtime parameters: 
o	SYNC_CUSTOMER (Y/N)
o	SYNC_SITES (Y/N)
3.	Integration reads the last successful synchronization date from ATP: 
o	RSI_OTC_COMMON_CUST_ACCOUNT_TBL
o	RSI_OTC_COMMON_CUST_SITES_TBL
4.	If no synchronization history exists, OIC retrieves Initial Load Date from Lookup configuration.
5.	Integration submits the corresponding ESS jobs: 
o	RSI_OTC_COMMON_CUSTOMER_SYNC_ESS
o	RSI_OTC_COMMON_CUSTOMER_SITES_SYNC_ESS
6.	ESS Jobs invoke BI Publisher reports.
7.	BI Reports extract incremental customer and customer site records.
8.	BI Bursting splits data into files of 1 Million records each.
9.	BI Publisher delivers files to OIC SFTP location.
10.	Integration monitors ESS completion status.
11.	Upon successful completion: 
o	List files from SFTP
o	Download each file
o	Process files one-by-one
o	Execute ATP MERGE operations
12.	Files successfully processed are archived.
13.	Success notification is sent.
14.	If any failure occurs during ESS, BI, SFTP, ATP, or OIC processing: 
o	Error notification is generated.
o	Integration is marked Failed.
For initial loads exceeding 10 million records:
Run	P_OFFSET	P_LIMIT
1	0	10000000
2	10000000	10000000
3	20000000	10000000

After Initial Load completion:
UPDATE RSI_OTC_COMMON_CUST_ACCOUNT_TBL
SET SYNC_DATE = TRUNC(SYSDATE);

UPDATE RSI_OTC_COMMON_CUST_SITES_TBL
SET SYNC_DATE = TRUNC(SYSDATE);

Thereafter all executions operate in incremental mode using SYNC_DATE.
9.1.1 OIC Object List
Integration Name	Type	Description
RSI OTC Common Customer and Sites Sync Integration	Scheduled Orchestration	Main orchestration
RSI Common Error Utility Integration	App Driven Orchestration	Error handling

Pseudo-Code

1.	Scheduled integration "RSI OTC Common Customer and Sites Sync Integration" is configured in OIC and runs based on the configured schedule. Runtime parameters SYNC_CUSTOMER (Y/N) and SYNC_SITES (Y/N) are evaluated to determine whether Customer Account synchronization, Customer Site synchronization, or both should be executed. 
2.	If SYNC_CUSTOMER = 'Y', the integration queries ATP table RSI_OTC_COMMON_CUST_ACCOUNT_TBL to retrieve the latest successful SYNC_DATE.
o	If a sync history exists, the maximum SYNC_DATE is used as P_LAST_RUN_DATE.
o	If no sync history exists (Initial Load), the integration retrieves the initial load date from the OIC lookup configuration.
o	For large volume initial loads (>10 million records), the integration calculates and passes P_OFFSET and P_LIMIT values to support paginated extraction and loading. 
3.	If SYNC_SITES = 'Y', the integration queries ATP table RSI_OTC_COMMON_CUST_SITES_TBL to retrieve the latest successful SYNC_DATE.
o	If a sync history exists, the maximum SYNC_DATE is used as P_LAST_RUN_DATE.
o	If no sync history exists (Initial Load), the integration retrieves the initial load date from the OIC lookup configuration.
o	For large volume initial loads (>10 million records), the integration calculates and passes P_OFFSET and P_LIMIT values to support paginated extraction and loading.
4.	Based on the selected parameters, the integration invokes the following Oracle Fusion ESS jobs:
o	RSI_OTC_COMMON_CUSTOMER_SYNC_ESS
o	RSI_OTC_COMMON_CUSTOMER_SITES_SYNC_ESS
The ESS jobs pass the following report parameters:
o	P_LAST_RUN_DATE
o	P_ACCOUNT_NUMBER
o	P_OFFSET
o	P_LIMIT
The ESS jobs invoke the BI Publisher reports:
o	RSI OTC Customers ATP Sync Report
o	RSI OTC Customer Sites ATP Sync Report
1.	The BI reports extract Customer Account and Customer Site master data based on the supplied parameters.
o	Initial Load extracts are generated using P_OFFSET and P_LIMIT.
o	Incremental extracts are generated using records updated after P_LAST_RUN_DATE.
o	BI Publisher Bursting is configured at the data model level to split data into files containing a maximum of 1 million records per file.
o	Files are delivered to the designated OIC SFTP location with batch numbers appended to file names. 
2.	OIC continuously monitors the ESS job execution status.
o	If ESS status = ERROR, invoke Common Error Utility Integration, send error notification, and terminate processing.
o	If ESS status = SUCCEEDED, proceed with file processing.
3.	For Customer Account synchronization, OIC performs the following activities:
o	Execute List Files operation on Customer Account SFTP directory.
o	Iterate through each Customer Account file using For-Each processing.
o	Download the file from SFTP.
o	Stage file data for processing.
o	Execute ATP MERGE operation on table RSI_OTC_COMMON_CUST_ACCOUNT_TBL.
o	Update existing records when matched.
o	Insert new records when no match exists.
o	Archive successfully processed files to the SFTP Archive directory. 
4.	For Customer Site synchronization, OIC performs the following activities:
o	Execute List Files operation on Customer Site SFTP directory.
o	Iterate through each Customer Site file using For-Each processing.
o	Download the file from SFTP.
o	Stage file data for processing.
o	Execute ATP MERGE operation on table RSI_OTC_COMMON_CUST_SITES_TBL.
o	Update existing records when matched.
o	Insert new records when no match exists.
o	Archive successfully processed files to the SFTP Archive directory. 
5.	During the Initial Load process, if the extract volume exceeds 10 million records, the integration executes multiple runs using pagination logic:
o	Run 1: P_OFFSET = 0, P_LIMIT = 10000000
o	Run 2: P_OFFSET = 10000000, P_LIMIT = 10000000
o	Run 3: P_OFFSET = 20000000, P_LIMIT = 10000000
o	Continue processing until all eligible records are synchronized into ATP. 
6.	Upon completion of the Initial Load, ATP synchronization date columns are updated using the following logic:
SQL
UPDATE RSI_OTC_COMMON_CUST_ACCOUNT_TBL
SET SYNC_DATE = TRUNC(SYSDATE);
/
UPDATE RSI_OTC_COMMON_CUST_SITES_TBL
SET SYNC_DATE = TRUNC(SYSDATE);

Subsequent executions use the SYNC_DATE column to process only incremental changes. 
1.	If all files are processed successfully and all ATP merge operations complete successfully:
•	Archive processed files.
•	Generate success summary.
•	Send success email notifications to configured recipients.
•	Mark integration execution as SUCCESS.  
1.	For processing failures occurring during ESS execution, BI report generation, file bursting, SFTP operations, ATP merge processing, or OIC orchestration:
•	Capture error message and execution details.
•	Invoke RSI Common Error Utility Integration.
•	Generate error notification.
•	Create ServiceNow (SNOW) incident, if applicable.
•	Mark integration status as ERROR and terminate processing.

8.1.7 ATP Objects
Object Name	Object Type
RSI_OTC_COMMON_CUST_ACCOUNT_TBL	TABLE
RSI_OTC_COMMON_CUST_SITES_TBL	TABLE

8.1.8 BI Publisher Objects
Object Name	Object Type
RSI OTC Customers ATP Sync Data Model	DATA MODEL
RSI OTC Customers ATP Sync Report	REPORT
RSI OTC Customer Sites ATP Sync Data Model	DATA MODEL
RSI OTC Customer Sites ATP Sync Report	REPORT

8.1.9 ESS Objects
Object Name	Object Type
RSI_OTC_COMMON_CUSTOMER_SYNC_ESS	ESS JOB
RSI_OTC_COMMON_CUSTOMER_SITES_SYNC_ESS	ESS JOB

8.1.10 OIC Objects
Object Name	Object Type
RSI OTC Common Customer and Sites Sync Integration	SCHEDULED ORCHESTRATION
RSI Common Error Utility Integration	APP DRIVEN ORCHESTRATION


Error Handling
Scenario	Action
ESS failure	Send Error Notification
BI Report failure	Send Error Notification
Bursting failure	Send Error Notification
SFTP unavailable	Send Error Notification
ATP Merge failure	Send Error Notification
OIC processing failure	Send Error Notification
Successful run	Send Success Notification


Common Purge integration:
=============================
8.4 Integration Logic / Solution
The RSI OTC Common Purge Integration is a scheduled OIC integration designed to purge historical data from ATP tables using configurable retention rules maintained in the OIC lookup RSI_OTC_COMMON_PURGE_LKP. The lookup serves as the central purge configuration repository and allows support teams to manage retention periods, scheduler requirements, archive requirements, and table-level purge configurations without modifying the integration. 
1.	The Scheduled OIC Integration reads all purge configurations from RSI_OTC_COMMON_PURGE_LKP. Each lookup record contains:
o	RICE_ID
o	ATP_TABLE_NAME
o	COLUMN_NAME
o	TYPE
o	DATE_FORMAT
o	RETENTION_PERIOD
o	ENABLE
o	SCHEDULE_REQUIRED
o	ARCHIVE_DATA_TO_BACKUP_TBL 
2.	OIC processes only records where:
o	ENABLE = 'Y' 
1.	OIC executes a For-Each loop and processes each eligible lookup entry individually to ensure failure in one table does not stop purge processing for remaining tables.
2.	The RETENTION_PERIOD value maintained in the lookup controls the number of historical days to retain in ATP. Business users can modify retention days directly in the lookup configuration, and subsequent executions automatically purge data older than the configured retention period. 
3.	OIC evaluates the SCHEDULE_REQUIRED column for each lookup entry.
o	If SCHEDULE_REQUIRED = 'N', OIC invokes package procedure: RSI_OTC_AR_COMMON_PURGE_TABLES_PKG.PURGE_TABLES_PRC(This option is recommended for low-volume tables where purge processing can be executed synchronously from OIC.)
4.	After invoking PURGE_TABLES_PRC, OIC validates the returned package status.
If STATUS = 'S', processing continues to the next lookup record.
If STATUS <> 'S', OIC raises a fault, captures the returned error message, stores the details in the integration error variable, and continues processing the remaining lookup entries.
5.	If SCHEDULE_REQUIRED = 'Y', OIC invokes package procedure: RSI_OTC_AR_COMMON_PURGE_TABLES_PKG.SCHEDULE_PRUGE_PRC(which dynamically creates and submits an Oracle Scheduler Job using DBMS_SCHEDULER. This option should be used for high-volume ATP tables where purge processing may take significant time to complete.)
6.	After scheduler submission:
•	Package returns STATUS, JOB_NAME and ERROR_MESSAGE.
•	OIC validates package response.
•	If scheduler submission fails, OIC captures the error details and continues processing remaining lookup entries.
7.	If scheduler submission succeeds:
•	OIC enters a polling loop.
•	OIC periodically queries ATP to check DB Scheduler Job status.
•	Processing continues until the DB Job reaches a terminal status.
8.	Scheduler Job executes package procedure:
RSI_OTC_AR_COMMON_PURGE_TABLES_PKG.SCHEDULE_PURGE_TABLES_PRC
which:
•	Archives data when ARCHIVE_DATA_TO_BACKUP_TBL = 'Y'
•	Creates backup table if required
•	Deletes records in batches of 1,000,000 rows
•	Commits after each batch
•	Continues looping until no eligible records remain for the configured retention criteria.
9.	Processing continues for all remaining lookup entries regardless of individual table failures.
10.	After all lookup records are processed, OIC evaluates the accumulated error variable.
•	If the error variable is populated, OIC raises a business fault.
•	The fault is routed to Global Fault Handling for consolidated notification processing.
•	If no errors exist, OIC completes successfully.

9.1.2 Pseudo-Code
1.	A scheduled integration "RSI OTC Common Purge Integration" runs based on the configured schedule.
2.	OIC reads all active purge configurations from RSI_OTC_COMMON_PURGE_LKP where:
o	ENABLE = 'Y'
3.	Initialize an error variable to capture purge failures.
4.	Start a For-Each loop and process each lookup record.
5.	Read the following values from the lookup:
o	RICE_ID
o	ATP_TABLE_NAME
o	COLUMN_NAME
o	TYPE
o	DATE_FORMAT
o	RETENTION_PERIOD
o	SCHEDULE_REQUIRED
o	ARCHIVE_DATA_TO_BACKUP_TBL
6.	If SCHEDULE_REQUIRED = 'N':
o	Invoke PURGE_TABLES_PRC.
o	Validate returned STATUS.
o	If STATUS is not equal to 'S', capture the error details and continue processing the next lookup record.
7.	If SCHEDULE_REQUIRED = 'Y':
o	Invoke SCHEDULE_PRUGE_PRC.
o	Validate returned STATUS.
o	If STATUS is not equal to 'SUBMITTED', capture the error details and continue processing the next lookup record.
o	If submitted successfully, start a While Loop and monitor the Database Scheduler Job status.
8.	Inside the package, construct a dynamic WHERE clause using:
o	ATP_TABLE_NAME
o	COLUMN_NAME
o	TYPE
o	DATE_FORMAT
o	RETENTION_PERIOD
9.	Based on the configured TYPE:
o	DATE columns use date comparison logic.
o	TIMESTAMP columns use timestamp comparison logic.
o	VARCHAR2 columns use TO_TIMESTAMP conversion using the configured DATE_FORMAT.
10.	Identify records older than the configured RETENTION_PERIOD for purge processing.
11.	If ARCHIVE_DATA_TO_BACKUP_TBL = 'Y':
•	Create <TABLE_NAME>_PURGE_BKP if it does not exist.
•	Archive eligible records before purge.
•	For direct purge execution:
•	Execute the dynamic DELETE statement.
•	Return STATUS and STATUS_MESSAGE.
12.	For scheduled purge execution:
•	Create a Database Scheduler Job.
•	Execute purge processing in batches.
•	Commit after each batch.
•	Continue until no eligible records remain.
13.	If the Scheduler Job status becomes:
•	SUCCEEDED → Continue processing.
•	FAILED, BROKEN, or STOPPED → Capture error details and continue processing remaining lookup records.
14.	Any scope fault captures:
•	RICE_ID
•	Table Name
•	Job Name
•	Error Message
15.	Append all errors to the integration error variable and continue processing remaining lookup records.
16.	After all lookup records are processed, check the error variable.
17.	If the error variable contains data:
•	Raise a Business Fault.
•	Invoke Global Fault Handling.
•	Send an error notification with consolidated failure details.
18.	If the error variable is empty:
•	Skip fault processing.
•	Send a success notification.
19.	Retention periods can be maintained directly in RSI_OTC_COMMON_PURGE_LKP without changing OIC or database code.
20.	Use SCHEDULE_REQUIRED = 'Y' for high-volume tables and SCHEDULE_REQUIRED = 'N' for low-volume tables.



Package Purge Logic
•	Generate a dynamic WHERE clause using:
o	P_DATE_COLUMN_NAME
o	P_DATE_COLUMN_DATATYPE
o	P_DATE_COLUMN_FORMAT
o	P_RETENTION_PERIOD
•	Based on P_DATE_COLUMN_DATATYPE:
o	If TIMESTAMP, compare the timestamp column with SYSDATE - RETENTION_PERIOD.
o	If VARCHAR2, convert the column using the configured DATE_FORMAT and compare with SYSTIMESTAMP - RETENTION_PERIOD.
o	If DATE, directly compare the column with SYSDATE - RETENTION_PERIOD.
•	If P_ARCHIVE_DATA = 'Y':
o	Check whether backup table <TABLE_NAME>_PURGE_BKP exists.
o	Create the backup table if it does not exist.
o	Archive all eligible purge records into the backup table before deletion.
•	Build dynamic SQL using:
o	P_TABLE_NAME
o	Generated WHERE clause
•	For direct purge processing:
o	Execute dynamic DELETE statement.
o	Return Status = 'S' if successful.
o	Return Status = 'E' with error details if failed.
•	For scheduled purge processing:
o	Execute dynamic DELETE in batches of 1,000,000 records.
o	Commit after each batch.
o	Continue looping until no eligible records remain.
o	Complete the Database Scheduler Job once all qualifying records are purged.



8.1.7 ATP Objects
Object Name	Object Type
RSI_OTC_AR_COMMON_PURGE_TABLES_PKG	PACKAGE
RSI_OTC_AR_COMMON_PURGE_TABLES_PKG	PACKAGE BODY
________________________________________
8.1.8 OIC Objects
Object Name	Object Type
RSI OTC Common Purge Integration	Scheduled Orchestration
RSI_OTC_COMMON_PURGE_LKP	OIC Lookup
________________________________________
8.1.9 Lookup Objects
Object Name	Object Type
RSI_OTC_COMMON_PURGE_LKP	OIC Lookup
Note:
•	SCHEDULE_REQUIRED = 'N' should be used for low-volume tables where purge completes quickly.
•	SCHEDULE_REQUIRED = 'Y' should be used for high-volume tables requiring asynchronous DB Scheduler execution.
•	RETENTION_PERIOD can be updated directly in the OIC lookup to control ATP data retention without changing the OIC integration or database package.


