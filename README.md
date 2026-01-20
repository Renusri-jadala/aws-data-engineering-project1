# AWS Data Engineering Pipeline using S3 and Lambda

## Project Overview
This project demonstrates a serverless AWS data engineering pipeline where data is ingested into Amazon S3, processed using AWS Lambda, and stored back into S3 after aggregation.

## Architecture
![Architecture](architecture/pipeline-architecture.png)

## Services Used
- Amazon S3
- AWS Lambda
- AWS IAM
- Python

## Workflow
1. CSV file uploaded to S3
2. S3 event triggers Lambda
3. Lambda performs aggregation
4. Aggregated data stored in S3 output bucket

## Security
- IAM role with least-privilege access
- Secure S3 read/write permissions
- CloudWatch logging enabled

## Sample Data
Input file: data/input_sample.csv  
Output file: data/output_sample.csv

## Enhancements
- AWS Glue for ETL
- Redshift for analytics
- Terraform for automation
