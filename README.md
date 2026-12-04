# Week 3 – Integrating Database and Cloud Storage Using AWS

## Project Overview

This project was completed as part of the **IT Simplera AWS Cloud Computing Internship – Week 3**.

The objective was to integrate Amazon RDS with Amazon S3 and demonstrate secure application access using AWS IAM.

The project uses Python to demonstrate database connectivity and cloud storage integration.

## Objectives

- Configure an Amazon RDS MySQL database.
- Configure secure database connectivity.
- Create an Amazon S3 bucket for file storage.
- Implement IAM-based access control.
- Integrate AWS services using Python and Boto3.
- Demonstrate database and file storage operations.
- Follow AWS security best practices.

## AWS Services Used

| Service | Description |
|---|---|
| Amazon VPC | Network infrastructure |
| Amazon EC2 | Application environment |
| Amazon RDS | MySQL database |
| Amazon S3 | Object storage |
| AWS IAM | Access management |
| Security Groups | Network security |

## Technologies Used

- AWS Management Console
- Python 3.9.25
- Flask
- PyMySQL
- Boto3
- MySQL
- Git and GitHub

## Architecture

```mermaid
flowchart TD
    A[User] --> B[Python Application]
    B --> C[Amazon RDS - MySQL]
    B --> D[Amazon S3]
    E[AWS IAM Role] --> B
    F[Security Groups] --> C
    G[Amazon VPC] --> B
    G --> C
```

## Implementation

### 1. Amazon RDS

- Created a MySQL database instance.
- Database identifier: `database-1`
- Database name: `week3db`
- Instance class: `db.t3.micro`
- Region: `us-east-1`
- Configured database security group.
- Restricted public access.

### 2. Amazon S3

- Created an S3 bucket named `s3-bkt-week3`.
- Configured private storage access.
- Used Block Public Access settings.
- Prepared the bucket for application file operations.

### 3. AWS IAM

- Used IAM for AWS access management.
- Followed least-privilege principles.
- Used role-based access instead of hard-coded permanent credentials.

### 4. Python Integration

The Python environment was configured with the following packages:

```bash
pip install flask pymysql boto3
```

Python libraries:

- Flask – Application framework.
- PyMySQL – MySQL database connection.
- Boto3 – AWS SDK for Python.

### 5. Database Operations

The project used MySQL to create and manage a `users` table.

Example:

```sql
CREATE DATABASE week3db;
USE week3db;

CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100),
    email VARCHAR(150)
);
```

### 6. Cloud Storage Operations

The application workflow covered file storage operations using Amazon S3:

- File upload
- Object listing
- File retrieval

## Security Practices

- Private database configuration.
- Restricted inbound database traffic.
- S3 Block Public Access.
- IAM-based permissions.
- No hard-coded permanent AWS access keys.
- Least-privilege access principles.

## Project Evidence

The `screenshots` folder contains visual evidence of the AWS configuration, application setup, database operations, storage configuration, and testing.

## Resource Cleanup

After completing the practical work, the Week 3 resources were cleaned up to prevent unnecessary AWS charges.

The Week 2 VPC environment was retained.

## Learning Outcomes

- Understanding Amazon RDS.
- Working with Amazon S3.
- Managing AWS IAM permissions.
- Configuring AWS security groups.
- Connecting Python applications to MySQL.
- Understanding AWS SDK integration using Boto3.
- Managing AWS resources and costs.

## Conclusion

This project provided hands-on experience integrating relational database services and cloud storage using AWS. It improved my understanding of secure cloud architecture, database connectivity, object storage, and AWS resource management.

---

**Intern:** Lekshmi A.  
**Organization:** IT Simplera Solutions  
**Domain:** AWS Cloud Computing  
**Assignment:** Week 3 – Integrate a Database and Cloud Storage
