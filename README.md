# Snowflake & dbt Learning Lab

A hands-on learning repository documenting my journey from Snowflake fundamentals to cloud data engineering, data transformation with dbt, and production-style data pipeline development.

The purpose of this repository is to build practical skills by working through real-world data engineering workflows, including data ingestion, cloud storage integration, SQL transformations, data modeling, testing, orchestration, and deployment.

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Technology Stack](#2-technology-stack)
3. [Snowflake Environment](#3-snowflake-environment)
4. [Snowflake Fundamentals](#4-snowflake-fundamentals)
5. [Snowflake Internal Stages](#5-snowflake-internal-stages)
6. [SnowSQL Installation and Terminal Commands](#6-snowsql-installation-and-terminal-commands)
7. [File Formats and Data Loading](#7-file-formats-and-data-loading)
8. [COPY INTO and Its Options](#8-copy-into-and-its-options)
9. [AWS S3 Integration](#9-aws-s3-integration)
10. [AWS Lambda and Python](#10-aws-lambda-and-python)
11. [External Tables](#11-external-tables)
12. [Apache Iceberg Tables](#12-apache-iceberg-tables)
13. [Snowflake Event Tables and Observability](#13-snowflake-event-tables-and-observability)
14. [dbt Project Setup](#14-dbt-project-setup)
15. [dbt Models and Transformations](#15-dbt-models-and-transformations)
16. [dbt Testing and Data Quality](#16-dbt-testing-and-data-quality)
17. [dbt Lineage and Dependencies](#17-dbt-lineage-and-dependencies)
18. [Git and GitHub Workflow](#18-git-and-github-workflow)
19. [dbt Cloud Production Environment](#19-dbt-cloud-production-environment)
20. [End-to-End Data Pipeline Architecture](#20-end-to-end-data-pipeline-architecture)
21. [Troubleshooting and Lessons Learned](#21-troubleshooting-and-lessons-learned)
22. [Project Progress](#22-project-progress)
23. [Future Improvements](#23-future-improvements)

---

# 1. Project Overview

This repository contains hands-on labs and projects focused on learning Snowflake, SnowSQL, AWS, and dbt.

The learning process follows a practical approach:

- Understand Snowflake architecture and core concepts.
- Learn how to work with Snowflake using Snowsight and SnowSQL.
- Load data from local files and cloud storage.
- Integrate Snowflake with AWS S3.
- Explore external tables and Apache Iceberg.
- Work with Python and AWS Lambda.
- Build transformation models using dbt.
- Implement data quality tests.
- Manage dependencies and lineage.
- Use GitHub for version control and collaboration.
- Configure dbt Cloud development and production environments.
- Explore production-style pipeline orchestration.

The long-term objective is to develop the skills required to build reliable, scalable, maintainable, and production-grade data pipelines.

# 2. Technology Stack

| Technology | Purpose |
|---|---|
| Snowflake | Cloud data warehouse |
| SnowSQL | Snowflake command-line client |
| Snowsight | Snowflake web interface |
| AWS S3 | Cloud object storage |
| AWS IAM | Identity and access management |
| AWS Lambda | Serverless data processing |
| Python | Data processing and automation |
| Pandas | Data manipulation |
| dbt | SQL-based data transformation |
| dbt Cloud | dbt development and job execution |
| Git | Version control |
| GitHub | Source code management |
| Apache Iceberg | Open table format |
| AWS Glue Data Catalog | Metadata catalog |
| Amazon Athena | Querying data in S3 |

# 3. Snowflake Environment

The following Snowflake environments and objects were created or used during the learning process.

## Main dbt learning environment

| Component | Name |
|---|---|
| Database | `DBT_LEARNING_DB` |
| Schema | `DBT_MKADIR` |
| Warehouse | `DBT_LAB_WH` |
| Role | `DBT_DEVELOPER_ROLE` |
| Snowflake Region | `AWS_US_EAST_2` |
| Authentication | RSA key-pair authentication |

## Additional learning databases

| Database | Purpose |
|---|---|
| `MDKADIR_SNOWFLAKE_LAB` | Earlier Snowflake hands-on exercises |
| `SNOWFLAKE_LEARNING_DB` | Snowflake learning exercises |
| `DBT_LEARNING_DB` | Dedicated dbt learning environment |
| `EVENT_LOGGING_LAB_DB` | Event logging and observability exercises |

## Warehouse configuration

`DBT_LAB_WH` was configured as:

- Warehouse size: X-Small
- Warehouse type: Standard
- Minimum clusters: 1
- Maximum clusters: 1
- Initial state: Suspended

## Role and permissions

Created the custom role:

`DBT_DEVELOPER_ROLE`

Configured database and schema privileges for the dbt learning environment, including the required usage and creation permissions.

# 4. Snowflake Fundamentals

Studied and practiced the following Snowflake concepts:

- Snowflake architecture
- Databases and schemas
- Tables and views
- Virtual warehouses
- Roles and privileges
- Stages
- File formats
- Data loading
- Data unloading
- COPY INTO
- Query history
- Load history
- Metadata
- Object inspection
- Data validation

## Basic database and schema commands

```sql
-- Select a role
USE ROLE ACCOUNTADMIN;

-- Select a warehouse
USE WAREHOUSE COMPUTE_WH;

-- Select a database
USE DATABASE DBT_LEARNING_DB;

-- Select a schema
USE SCHEMA DBT_MKADIR;

-- Create a database
CREATE DATABASE IF NOT EXISTS DBT_LEARNING_DB;

-- Create a schema
CREATE SCHEMA IF NOT EXISTS DBT_MKADIR;

-- Show databases
SHOW DATABASES;

-- Show schemas
SHOW SCHEMAS;

-- Show tables
SHOW TABLES;

-- Show views
SHOW VIEWS;

-- Describe a table
DESC TABLE DBT_MKADIR.MY_TABLE;
```

# 5. Snowflake Internal Stages

Learned how Snowflake stores and accesses files through internal stages.

Three internal stage types were explored.

## 5.1 User stage

Every Snowflake user has a personal stage.

Reference:

```sql
@~
```

Example:

```sql
LIST @~;
```

## 5.2 Table stage

Every table has an associated table stage.

Reference:

```sql
@%TABLE_NAME
```

Example:

```sql
LIST @%CUSTOMERS;
```

## 5.3 Named internal stage

Created named internal stages for reusable file storage and data loading.

Example:

```sql
CREATE STAGE CUSTOMER_INTERNAL_STAGE
ENCRYPTION = (TYPE = 'SNOWFLAKE_SSE');
```

Inspect the stage:

```sql
DESC STAGE CUSTOMER_INTERNAL_STAGE;

SHOW STAGES LIKE 'CUSTOMER_INTERNAL_STAGE';

LIST @CUSTOMER_INTERNAL_STAGE;
```

## Internal stage file operations

Upload a local file with SnowSQL:

```sql
PUT 'file:///PATH/TO/customers.csv'
@CUSTOMER_INTERNAL_STAGE
AUTO_COMPRESS = TRUE;
```

List files:

```sql
LIST @CUSTOMER_INTERNAL_STAGE;
```

Load data from the stage:

```sql
COPY INTO CUSTOMER_LOAD_TARGET
FROM @CUSTOMER_INTERNAL_STAGE
FILE_FORMAT = (
    TYPE = CSV
    SKIP_HEADER = 1
    FIELD_OPTIONALLY_ENCLOSED_BY = '"'
);
```

Download files from a stage:

```sql
GET @CUSTOMER_INTERNAL_STAGE
'file:///PATH/TO/DOWNLOADS/';
```

Remove staged files:

```sql
REMOVE @CUSTOMER_INTERNAL_STAGE;
```

Refresh stage metadata:

```sql
ALTER STAGE CUSTOMER_INTERNAL_STAGE REFRESH;
```

Inspect staged file metadata when a directory table is enabled:

```sql
SELECT *
FROM DIRECTORY(@CUSTOMER_INTERNAL_STAGE);
```

# 6. SnowSQL Installation and Terminal Commands

SnowSQL was installed and used from the macOS terminal to connect to Snowflake, execute SQL statements, upload files, and inspect staged data.

## 6.1 Check Homebrew installation

```bash
brew --version
```

## 6.2 Install SnowSQL

```bash
brew install --cask snowflake-snowsql
```

## 6.3 Verify SnowSQL installation

```bash
snowsql -v
```

Alternative:

```bash
snowsql --version
```

## 6.4 Connect to Snowflake

The following example uses RSA key-pair authentication.

Replace the placeholders with your own values. Never publish private keys, passwords, or credentials in GitHub.

```bash
snowsql \
-a YOUR_ACCOUNT_IDENTIFIER \
-u YOUR_USERNAME \
--private-key-path "/PATH/TO/YOUR_PRIVATE_KEY.p8"
```

The arguments mean:

| Argument | Purpose |
|---|---|
| `-a` | Snowflake account identifier |
| `-u` | Snowflake username |
| `--private-key-path` | Local private key file path |

## 6.5 Execute SQL directly from the terminal

Use `-q` to execute a SQL statement without entering the interactive SnowSQL session.

```bash
snowsql \
-a YOUR_ACCOUNT_IDENTIFIER \
-u YOUR_USERNAME \
--private-key-path "/PATH/TO/YOUR_PRIVATE_KEY.p8" \
-q "SELECT CURRENT_VERSION();"
```

Execute multiple SQL statements:

```bash
snowsql \
-a YOUR_ACCOUNT_IDENTIFIER \
-u YOUR_USERNAME \
--private-key-path "/PATH/TO/YOUR_PRIVATE_KEY.p8" \
-q "USE ROLE ACCOUNTADMIN;
USE WAREHOUSE COMPUTE_WH;
USE DATABASE DBT_LEARNING_DB;
USE SCHEMA DBT_MKADIR;
SHOW TABLES;"
```

## 6.6 Interactive SnowSQL commands

After connecting, SnowSQL provides an interactive command-line environment.

Useful client commands:

```text
!help
!exit
```

- `!help` displays SnowSQL client help.
- `!exit` exits the SnowSQL interactive session.

## 6.7 SnowSQL command reference

The following is the consolidated command reference for the terminal workflows covered during the labs.

### A. Connection and terminal commands

| Command | Purpose |
|---|---|
| `brew --version` | Check Homebrew version |
| `brew install --cask snowflake-snowsql` | Install SnowSQL |
| `snowsql -v` | Check SnowSQL version |
| `snowsql --version` | Alternative version check |
| `snowsql -a ... -u ...` | Connect to Snowflake |
| `snowsql --private-key-path ...` | Specify private key |
| `snowsql -q "SQL"` | Execute SQL from terminal |
| `!help` | Display SnowSQL help |
| `!exit` | Exit interactive SnowSQL |

### B. Stage inspection commands

```sql
LIST @~;

LIST @%CUSTOMERS;

LIST @CUSTOMER_INTERNAL_STAGE;

LIST @CUSTOMER_INTERNAL_STAGE/incoming/;

SHOW STAGES;

SHOW STAGES LIKE 'CUSTOMER_INTERNAL_STAGE';

DESC STAGE CUSTOMER_INTERNAL_STAGE;
```

### C. File upload commands

These are SnowSQL client commands, not ordinary SQL statements.

Upload to a user stage:

```sql
PUT 'file:///PATH/TO/customers.csv'
@~
AUTO_COMPRESS = TRUE;
```

Upload to a table stage:

```sql
PUT 'file:///PATH/TO/customers.csv'
@%CUSTOMERS
AUTO_COMPRESS = TRUE;
```

Upload to a named stage:

```sql
PUT 'file:///PATH/TO/customers.csv'
@CUSTOMER_INTERNAL_STAGE
AUTO_COMPRESS = TRUE;
```

Upload to a stage folder:

```sql
PUT 'file:///PATH/TO/customers.csv'
@CUSTOMER_INTERNAL_STAGE/incoming/
AUTO_COMPRESS = TRUE;
```

### D. File download commands

```sql
GET @CUSTOMER_INTERNAL_STAGE
'file:///PATH/TO/DOWNLOADS/';
```

Download from a specific stage folder:

```sql
GET @CUSTOMER_INTERNAL_STAGE/customer_export/
'file:///PATH/TO/DOWNLOADS/';
```

### E. File removal commands

Remove all files from a stage:

```sql
REMOVE @CUSTOMER_INTERNAL_STAGE;
```

Remove files matching a pattern:

```sql
REMOVE @CUSTOMER_INTERNAL_STAGE
PATTERN = '.*[.]csv[.]gz';
```

### F. Stage metadata commands

```sql
ALTER STAGE CUSTOMER_INTERNAL_STAGE REFRESH;

SELECT *
FROM DIRECTORY(@CUSTOMER_INTERNAL_STAGE);
```

`DIRECTORY()` requires directory-table support to be enabled for the stage.

### G. Database and object inspection commands

```sql
SHOW DATABASES;

SHOW SCHEMAS;

SHOW TABLES;

SHOW VIEWS;

SHOW STAGES;

SHOW FILE FORMATS;

DESC TABLE CUSTOMER_LOAD_TARGET;

DESC STAGE CUSTOMER_INTERNAL_STAGE;

DESC FILE FORMAT CUSTOMER_CSV_FORMAT;
```

### H. Data verification commands

```sql
SELECT *
FROM CUSTOMER_LOAD_TARGET
LIMIT 10;
```

```sql
SELECT COUNT(*)
FROM CUSTOMER_LOAD_TARGET;
```

```sql
SELECT CURRENT_DATABASE();

SELECT CURRENT_SCHEMA();

SELECT CURRENT_ROLE();

SELECT CURRENT_WAREHOUSE();

SELECT CURRENT_VERSION();
```

### I. COPY INTO commands

Load data from a stage into a table:

```sql
COPY INTO CUSTOMER_LOAD_TARGET
FROM @CUSTOMER_INTERNAL_STAGE
FILE_FORMAT = (
    FORMAT_NAME = CUSTOMER_CSV_FORMAT
);
```

Export data from a table into a stage:

```sql
COPY INTO @CUSTOMER_INTERNAL_STAGE/customer_export/
FROM CUSTOMER_LOAD_TARGET
FILE_FORMAT = (
    TYPE = CSV
    FIELD_OPTIONALLY_ENCLOSED_BY = '"'
)
HEADER = TRUE;
```

Export the result of a query:

```sql
COPY INTO @CUSTOMER_INTERNAL_STAGE/customer_export/
FROM (
    SELECT *
    FROM CUSTOMER_LOAD_TARGET
)
FILE_FORMAT = (
    TYPE = CSV
)
HEADER = TRUE;
```

### J. File format and table commands

```sql
CREATE FILE FORMAT CUSTOMER_CSV_FORMAT
TYPE = CSV
SKIP_HEADER = 1
FIELD_OPTIONALLY_ENCLOSED_BY = '"';
```

```sql
ALTER FILE FORMAT CUSTOMER_CSV_FORMAT
SET SKIP_HEADER = 1;
```

```sql
CREATE TABLE CUSTOMER_LOAD_TARGET (
    ID NUMBER,
    NAME VARCHAR,
    EMAIL VARCHAR
);
```

```sql
INSERT INTO CUSTOMER_LOAD_TARGET
VALUES (1, 'John', 'john@example.com');
```

### K. Role and permission commands

```sql
USE ROLE ACCOUNTADMIN;

GRANT USAGE ON DATABASE DBT_LEARNING_DB
TO ROLE DBT_DEVELOPER_ROLE;

GRANT USAGE ON SCHEMA DBT_LEARNING_DB.DBT_MKADIR
TO ROLE DBT_DEVELOPER_ROLE;

GRANT READ ON STAGE CUSTOMER_INTERNAL_STAGE
TO ROLE DBT_DEVELOPER_ROLE;

GRANT WRITE ON STAGE CUSTOMER_INTERNAL_STAGE
TO ROLE DBT_DEVELOPER_ROLE;
```

The appropriate privileges depend on the object type and the operation being performed. For example, creating objects also requires the relevant schema-level creation privilege.

### L. COPY history and load history

```sql
SELECT *
FROM TABLE(
    INFORMATION_SCHEMA.COPY_HISTORY(
        TABLE_NAME => 'CUSTOMER_LOAD_TARGET',
        START_TIME => DATEADD('DAY', -7, CURRENT_TIMESTAMP())
    )
);
```

```sql
SELECT *
FROM SNOWFLAKE.ACCOUNT_USAGE.LOAD_HISTORY
ORDER BY LAST_LOAD_TIME DESC;
```

These queries help investigate previous file loads and their outcomes. Account Usage views can have reporting latency and require suitable privileges.

## 6.8 SnowSQL example used for the bike data load

A consolidated example of the terminal workflow used during the bike data lab:

```bash
snowsql \
-a YOUR_ACCOUNT_IDENTIFIER \
-u YOUR_USERNAME \
--private-key-path "/PATH/TO/YOUR_PRIVATE_KEY.p8" \
-q "USE ROLE YOUR_ROLE;
USE WAREHOUSE YOUR_WAREHOUSE;
COPY INTO YOUR_DATABASE.YOUR_SCHEMA.BIKE
FROM @YOUR_DATABASE.YOUR_SCHEMA.BIKE_INTERNAL_STAGE
FILE_FORMAT = (
    FORMAT_NAME = YOUR_DATABASE.YOUR_SCHEMA.BIKE_CSV_FORMAT
)
PATTERN = '.*[.]csv[.]gz';"
```

The bike CSV loading exercise used an internal stage, a named CSV file format, and a file-matching pattern. A successful run was verified with SQL queries, including a row-count check.

**Important:** `PUT` and `GET` are SnowSQL client-side file transfer commands. `COPY INTO`, `CREATE STAGE`, `LIST`, and `SELECT` are Snowflake SQL commands executed through the SnowSQL client.

# 7. File Formats and Data Loading

Studied how Snowflake reads files and converts them into table records.

Topics:

- CSV file formats
- Header handling
- Field delimiters
- Optional text enclosure
- NULL handling
- Compression
- File matching
- Error handling
- Data loading validation

Example:

```sql
CREATE FILE FORMAT BIKE_CSV_FORMAT
TYPE = CSV
SKIP_HEADER = 1
FIELD_OPTIONALLY_ENCLOSED_BY = '"';
```

Modify an existing file format:

```sql
ALTER FILE FORMAT BIKE_CSV_FORMAT
SET SKIP_HEADER = 1;
```

Inspect file formats:

```sql
SHOW FILE FORMATS;

DESC FILE FORMAT BIKE_CSV_FORMAT;
```

## Loading data from an internal stage

```sql
COPY INTO BIKE
FROM @BIKE_INTERNAL_STAGE
FILE_FORMAT = (
    FORMAT_NAME = BIKE_CSV_FORMAT
)
PATTERN = '.*[.]csv[.]gz';
```

## Bike data verification

```sql
SELECT *
FROM BIKE
LIMIT 10;
```

```sql
SELECT COUNT(*)
FROM BIKE;
```

# 8. COPY INTO and Its Options

Studied the Snowflake `COPY INTO` command for loading and unloading data.

## Loading data

```sql
COPY INTO DEPARTMENTS_COPY
FROM @CSV_DEPT_STAGE
FILE_FORMAT = (
    TYPE = CSV
    SKIP_HEADER = 1
);
```

## COPY INTO options studied

| Option | Purpose |
|---|---|
| `PURGE` | Removes successfully loaded files from the stage |
| `TRUNCATECOLUMNS` | Truncates strings that exceed target column length |
| `ON_ERROR` | Controls how loading errors are handled |
| `ABORT_STATEMENT` | Stops the entire COPY operation on an error |
| `SKIP_FILE` | Skips a file containing an error |
| `SKIP_FILE_NUM` | Skips files after the specified number of errors |
| `SKIP_FILE_%` | Skips files based on an error percentage |
| `CONTINUE` | Continues loading and records errors |
| `RETURN_FAILED_ONLY` | Returns only failed files in the COPY result |
| `SIZE_LIMIT` | Limits the amount of data loaded by a COPY operation |
| `VALIDATION_MODE` | Validates data without performing a normal load |
| `PATTERN` | Matches files using a regular expression |
| `FILES` | Specifies particular files to load |
| `FORCE` | Forces loading of files that may already have been loaded |

Example:

```sql
COPY INTO DEPARTMENTS_COPY
FROM @CSV_DEPT_STAGE
FILE_FORMAT = (
    TYPE = CSV
    SKIP_HEADER = 1
)
ON_ERROR = 'CONTINUE';
```

Example using `TRUNCATECOLUMNS`:

```sql
COPY INTO DEPARTMENTS_COPY
FROM @CSV_DEPT_STAGE
FILE_FORMAT = (
    TYPE = CSV
    SKIP_HEADER = 1
)
TRUNCATECOLUMNS = TRUE;
```

Example using `PURGE`:

```sql
COPY INTO DEPARTMENTS_COPY
FROM @CSV_DEPT_STAGE
FILE_FORMAT = (
    TYPE = CSV
    SKIP_HEADER = 1
)
PURGE = TRUE;
```

Example using a file pattern:

```sql
COPY INTO BIKE
FROM @BIKE_INTERNAL_STAGE
FILE_FORMAT = (
    FORMAT_NAME = BIKE_CSV_FORMAT
)
PATTERN = '.*[.]csv[.]gz';
```

## File metadata

Studied Snowflake's staged-file metadata, including:

```sql
METADATA$FILENAME
```

This metadata can be selected during staged-file queries or included in transformations to identify the source file.

# 9. AWS S3 Integration

Worked on connecting Snowflake to Amazon S3 for cloud-based data ingestion.

## AWS concepts explored

- S3 buckets
- Bucket folders and object paths
- IAM roles
- IAM policies
- Storage integrations
- External stages
- File loading from S3
- Snowflake-to-AWS authentication

## S3 learning data

Files explored included:

- `coffee_shop_50.csv`
- `BankChurners.csv`
- `WA_Fn-UseC_-HR-Employee-Attrition.csv`

Example S3 folder structure:

```text
LoadingData/
└── raw/
    └── csv/
        ├── coffee_shop_50.csv
        ├── BankChurners.csv
        └── WA_Fn-UseC_-HR-Employee-Attrition.csv
```

## Storage integration

Created and configured a Snowflake storage integration to access AWS S3.

IAM role used during the exercise:

`SnowflakeS3AccessRole`

Worked through IAM trust and permission configuration, including troubleshooting an invalid principal issue.

## Storage integration validation

Explored Snowflake's storage integration validation function:

```sql
SELECT SYSTEM$VALIDATE_STORAGE_INTEGRATION(
    'YOUR_STORAGE_INTEGRATION',
    's3://YOUR_BUCKET/YOUR_PATH/',
    'YOUR_FILE_NAME',
    'ALL'
);
```

The validation was successful after correcting the required arguments.

## External stage workflow

The general workflow studied:

1. Create an AWS S3 bucket.
2. Configure an IAM role and permissions.
3. Create a Snowflake storage integration.
4. Validate the integration.
5. Create an external stage.
6. Configure the file format.
7. Load data with `COPY INTO`.
8. Verify the loaded records.

The repository documents the learning and configuration process. Sensitive AWS credentials, account identifiers, and role details must remain outside public source control.

# 10. AWS Lambda and Python

Explored serverless data processing using AWS Lambda and Python.

## Processing workflow

```text
AWS S3
  |
  v
Raw CSV File
  |
  v
AWS Lambda
  |
  v
Python / Pandas
  |
  v
DataFrame Processing
  |
  v
Processed CSV
  |
  v
AWS S3
```

## Python libraries explored

- `boto3`
- `pandas`
- `numpy`
- `io`
- `os`

## Main processing activities

- Read a CSV object from S3.
- Load the data into a Pandas DataFrame.
- Perform data transformations.
- Convert the processed DataFrame back to CSV.
- Upload the output file to S3.

## Troubleshooting

Encountered and investigated:

- Missing Pandas dependency in the Lambda runtime.
- Python runtime and package compatibility.
- Lambda deployment package requirements.
- Execution timeout.
- Memory limitations.

One observed error:

```text
Unable to import module 'lambda_function':
No module named 'pandas'
```

Another observed error:

```text
Sandbox.Timedout
Task timed out after 3.00 seconds
```

These exercises helped explore Lambda dependencies, runtime configuration, memory allocation, and execution limits.

# 11. External Tables

Studied Snowflake external tables and how they allow querying data stored outside Snowflake.

Topics explored:

- External stages
- Cloud storage integration
- External table definitions
- File metadata
- Directory metadata
- Querying external data
- Refreshing external table metadata

The purpose of this lab was to understand the difference between loading data into Snowflake-managed tables and querying files that remain in external storage.

# 12. Apache Iceberg Tables

Explored Apache Iceberg and its integration with Snowflake, AWS S3, AWS Glue Data Catalog, and Amazon Athena.

## Iceberg concepts

- Open table format
- Metadata files
- Manifest files
- Data files
- Snapshot management
- Catalog integration
- External volumes
- Managed and unmanaged Iceberg tables
- Metadata refresh

## 12.1 Unmanaged Iceberg table

Explored an unmanaged Iceberg table using external storage and catalog integration.

Learning activities included:

- Checking the Snowflake region.
- Understanding AWS region compatibility.
- Configuring external volume and catalog integration.
- Connecting to external Iceberg metadata.
- Querying Iceberg data.
- Refreshing metadata.
- Comparing results after changes in the external catalog.

Observed row counts during the exercise included 61 rows and 63 rows after a metadata refresh.

## 12.2 Managed Iceberg table

Explored Snowflake-managed Iceberg tables using an external volume.

Topics included:

- `CATALOG = 'SNOWFLAKE'`
- External volume configuration
- Snowflake-managed catalog
- Data insertion
- Data updates
- Metadata and data storage in S3

A managed Iceberg table exercise included inserting 107 rows and testing an update operation.

The objective was to understand the difference between Snowflake-managed and externally managed Iceberg table workflows.

# 13. Snowflake Event Tables and Observability

Explored Snowflake logging, tracing, and event table concepts.

Dedicated learning environment:

| Component | Name |
|---|---|
| Database | `EVENT_LOGGING_LAB_DB` |
| Schema | `EVENT_LOGGING` |
| Warehouse | `COMPUTE_WH` |

Planned and documented lab objects included:

- `EVENTS`
- `EVENTS_ARCHIVE`
- `EMPLOYEES`
- `SP_DQ_EMPLOYEES`
- `EVENTS_STREAM`

Topics covered in the learning material:

- Event tables
- Logging
- Tracing
- Log levels
- Stored procedures
- Streams
- Retention
- Monitoring
- Cost considerations
- Disabling event collection

This section records the event logging lab and its planned exercises; it should not be interpreted as proof that every object and operation has been deployed and tested.

# 14. dbt Project Setup

Started working with dbt to build SQL-based transformation pipelines on Snowflake.

## dbt project details

| Component | Value |
|---|---|
| dbt project | `my_new_project` |
| dbt Cloud project | `dbt LAB` |
| Snowflake database | `DBT_LEARNING_DB` |
| Snowflake schema | `DBT_MKADIR` |
| Warehouse | `DBT_LAB_WH` |
| Role | `DBT_DEVELOPER_ROLE` |
| Authentication | RSA key-pair authentication |

## Initial dbt setup

Created a dedicated Snowflake database:

```sql
CREATE DATABASE IF NOT EXISTS DBT_LEARNING_DB;
```

Created the required schemas and configured the warehouse and role.

Initial models:

- `my_first_dbt_model`
- `my_second_dbt_model`

## dbt commands used

Check dbt version:

```bash
dbt --version
```

Parse the project:

```bash
dbt parse
```

Run models:

```bash
dbt run
```

Run tests:

```bash
dbt test
```

The initial test exercise included a failed `not_null` test. After correcting the model data and configuration, all four starter tests passed.

# 15. dbt Models and Transformations

Built a multi-model transformation workflow using Snowflake source tables and dbt model dependencies.

## Source data

The project used bike and weather data.

Source tables included:

- `DEMO.BIKE`
- `DEMO.WEATHER`

## dbt models created

| Model | Purpose |
|---|---|
| `stg_bike.sql` | Staging and cleaning bike data |
| `trip_fact.sql` | Trip fact model |
| `station_dimension.sql` | Station dimension |
| `date_dimension.sql` | Date dimension |
| `dailyweather.sql` | Daily weather transformation |
| `weather_bike_correlation.sql` | Combines bike and weather data |

## Model workflow

```text
Raw Bike Data
      |
      v
  stg_bike
      |
      v
   trip_fact
      |
      +------------------+
      |                  |
      v                  v
station_dimension   date_dimension


Raw Weather Data
      |
      v
 dailyweather
      |
      +------------------+
                         |
                         v
              weather_bike_correlation
                         ^
                         |
                      trip_fact
```

## Staging model

`stg_bike.sql` was developed to clean the source bike data.

Activities included:

- Removing unwanted quote characters.
- Handling invalid header rows.
- Preparing data for downstream transformations.

## Fact and dimension models

Created:

- `trip_fact`
- `station_dimension`
- `date_dimension`

These models use dbt model references:

```sql
{{ ref('stg_bike') }}
```

The `ref()` function establishes dependencies between dbt models.

## Weather transformation

`dailyweather.sql` uses the weather source data.

The final correlation model:

`weather_bike_correlation.sql`

Combines the transformed bike trip and weather data.

## dbt execution result

The six-model transformation workflow completed successfully in the development environment:

```text
PASS=6
WARN=0
ERROR=0
SKIP=0
```

The final model was also queried in Snowflake for verification.

Example:

```sql
SELECT *
FROM DBT_LEARNING_DB.DBT_MKADIR.WEATHER_BIKE_CORRELATION
LIMIT 10;
```

A historical row-count verification returned:

```text
17,548,339
```

# 16. dbt Testing and Data Quality

Studied dbt testing to validate model quality and data integrity.

Initial tests included:

- `not_null`
- `unique`

The starter models initially produced a failed `not_null` test.

After correcting the issue, the test suite completed successfully:

```text
4 tests passed
```

The larger dbt project was also executed successfully with all six models passing.

The goal is to expand the testing framework with:

- Uniqueness checks
- Null checks
- Referential integrity
- Accepted values
- Relationship tests
- Business rule validation
- Source freshness checks

# 17. dbt Lineage and Dependencies

Explored dbt lineage to understand how data moves from raw source tables through staging, fact, dimension, and final analytical models.

The project uses `ref()` to establish dependencies between models and `source()` to reference upstream source tables.

The lineage graph helps identify:

- Upstream dependencies
- Downstream dependencies
- Transformation order
- Model relationships
- Potential impact of model changes

The bike and weather transformation workflow was verified through dbt lineage.

# 18. Git and GitHub Workflow

Used Git and GitHub to manage the dbt project and maintain source code history.

## Repository

`dbt-learning-lab`

## Branch workflow

| Branch | Purpose |
|---|---|
| `main` | Main branch |
| `feature/dbt-project-initialization` | Feature development |

## Git commands

Check repository status:

```bash
git status
```

Create a feature branch:

```bash
git checkout -b feature/dbt-project-initialization
```

Switch branches:

```bash
git checkout main
```

Stage changes:

```bash
git add .
```

Commit changes:

```bash
git commit -m "Add initial dbt project and models"
```

Push a branch:

```bash
git push -u origin feature/dbt-project-initialization
```

Pull latest changes:

```bash
git pull origin main
```

View commit history:

```bash
git log --oneline
```

## Pull request workflow

The feature branch was used to develop and maintain the dbt project.

The work was merged into `main` through a GitHub pull request.

This introduced a practical development workflow:

1. Develop changes in a feature branch.
2. Commit the changes.
3. Push the branch to GitHub.
4. Create a pull request.
5. Review the changes.
6. Merge into `main`.
7. Run the production dbt job.

# 19. dbt Cloud Production Environment

Configured a dbt Cloud production environment and job.

## Environment details

| Setting | Configuration |
|---|---|
| Environment | Production |
| Branch | `main` |
| Target | Production |
| Profile | `production_profile` |
| Warehouse | `DBT_LAB_WH` |
| Schema | `DBT_MKADIR` |
| Authentication | RSA key-pair |
| Threads | 4 |
| Job name | `prod job` |
| Command | `dbt run` |

The production job was configured to execute the dbt models from the main branch.

## Deployment workflow

```text
Feature Branch
      |
      v
  Git Commit
      |
      v
  GitHub Push
      |
      v
 Pull Request
      |
      v
 Merge into main
      |
      v
 dbt Cloud Production
      |
      v
    dbt run
      |
      v
 Snowflake Models
```

The production job was successfully executed after merging the feature branch.

The six-model workflow subsequently completed successfully.

**Environment note:** The development and production configurations currently use the same Snowflake schema, `DBT_MKADIR`. They are separate dbt environments, but the Snowflake schemas are not yet isolated. A future improvement is to separate development and production schemas.

# 20. End-to-End Data Pipeline Architecture

The next learning stage focuses on connecting ingestion, transformation, and orchestration into a complete workflow.

Three architecture approaches were explored.

## Option 1: Snowflake Tasks + dbt Cloud

This is the selected learning approach for the initial free-tier workflow.

Proposed sequence:

```text
Weather Data Stage
        |
        v
  Weather Table
        |
        v
  Snowflake Task
        |
        v
    Bike Task
        |
        v
    Bike Table
        |
        v
    dbt Cloud Job
        |
        v
 Transformed Models
        |
        v
 Analytical Data
```

Planned scheduling:

- Weather ingestion task: midnight.
- Bike ingestion task: triggered after weather ingestion.
- dbt Cloud job: 1:00 AM.

This architecture is a planned workflow and should be marked complete only after the tasks and scheduling have been implemented and tested.

## Option 2: Snowflake External Access Integration

Explored the concept of using Snowflake external access integration to trigger a dbt Cloud API.

Proposed workflow:

```text
Snowflake Task
      |
      v
External Access Integration
      |
      v
dbt Cloud API
      |
      v
dbt Cloud Job
      |
      v
Snowflake Transformations
```

This approach depends on the required Snowflake and dbt Cloud plan capabilities.

It has not been implemented as the active pipeline.

## Option 3: Apache Airflow or AWS Event-Driven Architecture

Future architecture options include:

- Apache Airflow
- AWS Lambda
- S3 event notifications
- Event-driven ingestion
- Automated pipeline monitoring

These options will be explored as the project progresses toward production-grade orchestration.

# 21. Troubleshooting and Lessons Learned

Some of the practical issues encountered during the labs:

| Issue | Learning |
|---|---|
| Snowflake session had no current database | Select a database before creating objects |
| Storage integration validation failed | Provide the required validation arguments |
| Invalid IAM principal | Review AWS IAM trust and principal configuration |
| Missing Pandas in Lambda | Package Python dependencies correctly |
| Lambda execution timeout | Review timeout and memory configuration |
| dbt `not_null` test failed | Validate source data and model logic |
| SnowSQL file loading | Understand stages, file formats, and COPY options |
| Development and production share a schema | Plan separate schemas for environment isolation |

These troubleshooting exercises are part of the learning process and help develop practical debugging skills.

# 22. Project Progress

The following table distinguishes completed work from ongoing and planned activities.

| Area | Status |
|---|---|
| Snowflake fundamentals | Completed learning exercises |
| Internal stages | Completed learning exercises |
| SnowSQL installation and connection | Completed |
| SnowSQL file operations | Practiced |
| File formats | Practiced |
| COPY INTO | Practiced |
| COPY options | Studied and practiced |
| AWS S3 integration | Configured and validated |
| AWS Lambda and Python | Explored and troubleshot |
| External tables | Studied |
| Unmanaged Iceberg | Explored |
| Managed Iceberg | Explored |
| Event tables and observability | Learning material and lab work documented |
| dbt initial project | Completed |
| Initial dbt models | Completed |
| dbt tests | Passed |
| Bike and weather models | Completed |
| dbt lineage | Verified |
| GitHub feature branch workflow | Completed |
| dbt Cloud production environment | Configured |
| Production dbt job | Successfully executed |
| Snowflake Tasks orchestration | Planned / in progress |
| External access integration | Explored, not implemented |
| Airflow orchestration | Future learning |

# 23. Future Improvements

The next stages of development will focus on making the project more production-oriented.

## Data ingestion

- Complete automated ingestion using Snowflake Tasks.
- Improve file validation.
- Handle duplicate and late-arriving files.
- Add ingestion metadata.
- Improve error handling and recovery.

## dbt development

- Add more source definitions.
- Expand schema and data quality tests.
- Improve model documentation.
- Implement incremental models where appropriate.
- Add snapshots.
- Improve model materialization strategies.

## Environment management

- Separate development and production schemas.
- Improve role-based access control.
- Secure key-pair authentication.
- Improve deployment practices.

## Orchestration and monitoring

- Complete Snowflake Task orchestration.
- Explore Apache Airflow.
- Implement pipeline monitoring.
- Improve logging and error notifications.
- Explore event-driven processing.

## Production readiness

The long-term goal is to build a complete data engineering workflow that supports:

- Reliable ingestion
- Scalable storage
- Automated transformations
- Data quality validation
- Version-controlled development
- Controlled deployment
- Pipeline monitoring
- Failure recovery
- Maintainable architecture

---

## Learning Philosophy

This repository is not just a collection of SQL scripts.

It documents the practical process of learning how modern data engineering systems work, including the challenges, errors, configurations, and solutions encountered along the way.

The focus is on understanding each component, why it exists, how it connects to other components, and how it can be used in a real-world data engineering environment.

**Goal: Build production-grade data engineering skills through hands-on implementation, experimentation, and continuous improvement.**
