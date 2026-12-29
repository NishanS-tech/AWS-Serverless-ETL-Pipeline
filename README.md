# AWS Serverless ETL Pipeline with Automated Email Notifications

## Project Overview

This project demonstrates the implementation of an automated, event-driven ETL (Extract, Transform, Load) pipeline using Amazon Web Services (AWS).

The main objective was to build a workflow that automatically processes CSV files uploaded to an Amazon S3 bucket, performs basic data cleaning using Python, stores the transformed data in another S3 bucket, and sends an email notification once processing is completed.

Instead of manually running a data-processing script every time a file is uploaded, I integrated AWS services to handle the entire workflow automatically.

This project gave me practical experience working with AWS serverless services, event-driven architecture, IAM permissions, Python automation, and cloud monitoring.

## Architecture

**Workflow:**

Amazon S3 (Raw Data) → Amazon EventBridge → AWS Lambda → Amazon S3 (Processed Data) → Amazon SNS (Email Notification)

![AWS ETL Architecture](architecture/etl-architecture.png)

## AWS Services Used

| AWS Service | Purpose |
|---|---|
| Amazon S3 | Stores raw and processed CSV files |
| Amazon EventBridge | Detects S3 object creation events and triggers Lambda |
| AWS Lambda | Executes Python-based ETL operations |
| AWS IAM | Manages permissions for AWS service interactions |
| Amazon SNS | Sends automated email notifications |
| Amazon CloudWatch | Monitors Lambda execution and maintains logs |

## Project Implementation

### 1. Raw Data Storage – Amazon S3

Created an Amazon S3 bucket to store incoming CSV files.

- Configured a `raw/` folder to organize incoming files.
- Uploaded the employee dataset (`employees.csv`).
- Used Amazon S3 as the source for the ETL process.

### 2. Event-Driven Automation – Amazon EventBridge

Configured an EventBridge rule to monitor object creation events from the raw S3 bucket.

Whenever a new CSV file is uploaded into the `raw/` folder, EventBridge automatically triggers the Lambda function.

This eliminates the need for manual execution.

### 3. Data Extraction and Transformation – AWS Lambda

Developed a Python-based Lambda function using Boto3 and Python's built-in CSV module.

The function performs the following operations:

- Extracts the source bucket name and uploaded file path from the EventBridge event.
- Retrieves the CSV file from the raw S3 bucket.
- Reads the CSV data using Python's `csv.DictReader`.
- Validates the presence of CSV headers.
- Removes unnecessary whitespace from column names and values.
- Filters out empty records.
- Generates a cleaned CSV file.
- Uploads the transformed file to the destination S3 bucket.

The processing logic is designed to handle newly uploaded files automatically.

### 4. Processed Data Storage – Amazon S3

Created a separate S3 bucket to store the transformed CSV files.

The processed files are organized inside a `processed/` folder.

**Example:**

- Input: `raw/employees.csv`
- Output: `processed/employees.csv`

The original file remains in the raw bucket, while the transformed version is stored separately.

### 5. Automated Notifications – Amazon SNS

Integrated Amazon Simple Notification Service (SNS) with AWS Lambda.

After successful processing and uploading of a CSV file, Lambda publishes a notification to the configured SNS topic.

The subscribed email address receives details including:

- Source bucket and file name.
- Destination bucket and processed file name.
- Number of records processed.
- Processing status.

This provides immediate visibility into the pipeline execution.

### 6. Monitoring – Amazon CloudWatch

Used Amazon CloudWatch Logs to monitor Lambda executions.

The logs help track:

- Source bucket and uploaded file.
- Processing activity.
- Successful completion messages.
- Errors encountered during execution.

This makes troubleshooting and monitoring easier.

## Project Structure

```text
AWS-Serverless-ETL-Pipeline/
│
├── README.md
│
├── architecture/
│   └── etl-architecture.png
│
├── screenshots/
│   ├── 01-raw-s3-bucket.png
│   ├── 02-eventbridge-rule.png
│   ├── 03-lambda-function.png
│   ├── 04-iam-permissions.png
│   ├── 05-processed-s3-bucket.png
│   ├── 06-cloudwatch-logs.png
│   ├── 07-sns-subscription.png
│   ├── 08-sns-email.png
│   └── 09-csv-output.png
│
├── lambda/
│   └── lambda_function.py
│
├── sample-data/
│   └── employees.csv
│
└── docs/
    └── project-report.pdf
```

## Screenshots and Implementation Evidence

### 1. Raw Data in Amazon S3

Shows the uploaded employee CSV file inside the raw data folder.

![Raw S3 Bucket](screenshots/01-raw-s3-bucket.png)

### 2. EventBridge Configuration

Shows the configured EventBridge rule responsible for detecting S3 object creation events and invoking Lambda.

![EventBridge Rule](screenshots/02-eventbridge-rule.png)

### 3. AWS Lambda Function

Shows the Python Lambda function responsible for extracting, transforming, and loading CSV data.

![Lambda Function](screenshots/03-lambda-function.png)

### 4. IAM Permissions

Shows the permissions configured for the Lambda execution role to interact with the required AWS services.

![IAM Permissions](screenshots/04-iam-permissions.png)

### 5. Processed Data in Amazon S3

Shows the transformed CSV file successfully uploaded to the processed data bucket.

![Processed S3 Bucket](screenshots/05-processed-s3-bucket.png)

### 6. CloudWatch Execution Logs

Shows the Lambda execution logs confirming the processing activity.

![CloudWatch Logs](screenshots/06-cloudwatch-logs.png)

### 7. Amazon SNS Subscription

Shows the SNS topic and confirmed email subscription.

![SNS Subscription](screenshots/07-sns-subscription.png)

### 8. Automated Email Notification

Shows the email notification received after successful ETL processing.

![SNS Email](screenshots/08-sns-email.png)

### 9. Processed CSV Output

Shows the final employee dataset after the transformation process.

![CSV Output](screenshots/09-csv-output.png)

## Sample Input Dataset

The project uses a sample employee dataset containing the following fields:

- ID
- Name
- Department
- Salary
- City

Example:

```csv
id,name,department,salary,city
1,Arun,IT,45000,Coimbatore
2,Priya,HR,38000,Chennai
3,Karthik,Finance,52000,Bangalore
4,Divya,IT,48000,Coimbatore
5,Rahul,Marketing,42000,Tiruppur
```

## Key Features

- Automated CSV processing triggered by S3 uploads.
- Event-driven serverless architecture.
- Python-based data extraction and transformation.
- Separate storage for raw and processed data.
- Automated email notifications through Amazon SNS.
- Execution monitoring using CloudWatch.
- IAM-based access control between AWS services.

## Skills and Technologies Gained

Through this implementation, I gained practical exposure to:

- AWS Cloud Services and Serverless Computing.
- Amazon S3 storage management.
- Event-driven architecture using EventBridge.
- AWS Lambda and Python automation.
- Boto3 integration with AWS services.
- IAM roles and permissions.
- Amazon SNS notifications.
- CloudWatch monitoring and troubleshooting.
- Basic ETL concepts and CSV data transformation.

## Conclusion

Building this project helped me understand how different AWS services can work together to create an automated data-processing workflow.

I particularly enjoyed integrating Amazon S3, EventBridge, Lambda, and SNS because it demonstrated how a simple file upload can trigger an entire cloud-based processing pipeline without requiring a continuously running server.

This project strengthened my hands-on understanding of AWS cloud infrastructure, serverless computing, and Python-based automation.

**Project Status:** Successfully implemented and tested.

---

**Developed as a hands-on AWS Cloud and Serverless Computing project.**
