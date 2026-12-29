# Module 6: AWS Database Services

## 1. Introduction to Databases in AWS

A database is an organised collection of data that allows applications to store, retrieve, update and manage information.

Almost every modern application requires a database.

Examples:

- An e-commerce website stores customer and product information.
- A banking application stores account and transaction records.
- A hospital stores patient and appointment information.
- A social media platform stores user profiles, posts and interactions.

AWS provides several managed database services to reduce the effort required to install, maintain, secure and scale database infrastructure.

### Why use managed databases?

Traditionally, organisations had to:

- Purchase and maintain database servers.
- Install database software.
- Configure storage and networking.
- Manage backups.
- Apply software patches.
- Monitor database performance.
- Plan for disaster recovery.

AWS managed database services take care of many of these operational tasks, allowing organisations to focus more on their applications and business requirements.

---

## 2. Understanding SQL and NoSQL Databases

Before exploring AWS database services, it is important to understand two major database categories.

### 2.1 Relational Databases (SQL)

A relational database stores information in tables consisting of rows and columns.

Example: A customer table.

| Customer ID | Name  | City      |
| ----------- | ----- | --------- |
| 101         | Ahmed | Mangalore |
| 102         | Sara  | Bengaluru |
| 103         | John  | Mumbai    |

A relational database generally uses SQL (Structured Query Language) to retrieve and manipulate data.

Example SQL query:

```sql
SELECT *
FROM Customers
WHERE City = 'Mangalore';
```

**Characteristics:**

- Data is organised into tables.
- Tables can be related using keys.
- Supports structured queries using SQL.
- Commonly used in banking, accounting, ERP and business applications.
- Often suitable for transactions requiring strong consistency.

Examples of relational database engines include MySQL, PostgreSQL, Oracle and Microsoft SQL Server.

### 2.2 NoSQL Databases

NoSQL databases are designed for data models that do not necessarily follow traditional relational tables.

They may store data as:

- Key-value pairs.
- Documents.
- Wide-column records.
- Graph structures.

Example of a document-style customer record:

```json
{
  "customer_id": 101,
  "name": "Ahmed",
  "city": "Mangalore",
  "orders": [
    {
      "order_id": "ORD001",
      "amount": 2500
    }
  ]
}
```

**Characteristics:**

- Flexible data models.
- Suitable for many large-scale and high-throughput applications.
- Can support rapidly changing application requirements.
- Often designed for horizontal scaling.

NoSQL does not mean that a database has no query language or cannot support consistency. Different NoSQL databases provide different capabilities.

### SQL vs NoSQL

| Feature        | SQL                       | NoSQL                                 |
| -------------- | ------------------------- | ------------------------------------- |
| Data structure | Tables                    | Key-value, documents and other models |
| Schema         | Usually predefined        | Often flexible                        |
| Querying       | SQL                       | Depends on database                   |
| Relationships  | Supports relational joins | Depends on data model                 |
| Common use     | Accounting, banking, ERP  | Gaming, IoT, shopping carts           |

**Remember:** SQL and NoSQL are different database approaches. Neither is automatically better; the choice depends on the application.

---

## 3. Amazon RDS – Relational Database Service

Amazon RDS is a managed relational database service.

It makes it easier to set up, operate and scale relational databases in AWS.

### 3.1 Supported database engines

Amazon RDS supports several database engines, including:

- MySQL
- PostgreSQL
- MariaDB
- Oracle
- Microsoft SQL Server
- Amazon Aurora

### 3.2 Important RDS features

**1. Managed Database Administration**

AWS manages many routine administrative tasks, such as infrastructure provisioning, software patching options and automated backups, depending on configuration.

**2. Automated Backups**

RDS can automatically create backups and transaction logs to support point-in-time recovery within the configured backup retention period.

**3. Read Replicas**

Read replicas help handle read-heavy workloads by allowing applications to direct eligible read queries to additional database instances.

Example:

An e-commerce application receives thousands of product searches. Read replicas can help distribute read traffic.

**4. Multi-AZ Deployment**

Multi-AZ deployments improve database availability by maintaining standby infrastructure in another Availability Zone.

In a typical Multi-AZ DB instance deployment, the standby is used for failover rather than serving ordinary read traffic.

**5. Monitoring**

Amazon RDS integrates with Amazon CloudWatch for monitoring database metrics.

### 3.3 RDS Use Cases

- E-commerce applications.
- Customer management systems.
- Accounting software.
- Enterprise applications.
- Web application backends.

### 3.4 Example

An accounting application needs a relational database to store:

- Customer details.
- Invoices.
- Payments.
- Ledger entries.

Amazon RDS for PostgreSQL or MySQL could be a suitable choice, depending on application requirements.

---

## 4. Amazon Aurora

Amazon Aurora is a relational database service designed for the cloud and compatible with MySQL and PostgreSQL.

It is part of the Amazon RDS family.

### 4.1 Key characteristics

- Compatible with MySQL and PostgreSQL.
- Designed for high performance and availability.
- Uses a distributed storage architecture.
- Automatically grows storage as required within service limits.
- Supports replication and failover capabilities.

### 4.2 Aurora vs Traditional RDS

| Feature          | Amazon RDS                          | Amazon Aurora                                                              |
| ---------------- | ----------------------------------- | -------------------------------------------------------------------------- |
| Database engines | Multiple supported engines          | MySQL-compatible or PostgreSQL-compatible                                  |
| Architecture     | Depends on selected engine          | Cloud-optimised distributed architecture                                   |
| Storage          | Depends on engine and configuration | Automatically managed distributed storage                                  |
| Availability     | Supports Multi-AZ options           | Designed with built-in distributed storage resilience                      |
| Use case         | General relational workloads        | Applications needing Aurora's performance and availability characteristics |

### 4.3 Example

A large online shopping platform experiences heavy database traffic during promotional sales.

Amazon Aurora may be considered when the application needs a cloud-optimised relational database with high availability and performance.

**Important:** Aurora and standard RDS databases have different features and pricing. Evaluate workload requirements before selecting either.

---

## 5. Amazon DynamoDB

Amazon DynamoDB is a fully managed NoSQL database service.

It is designed to provide high performance and scalability for applications requiring fast data access.

### 5.1 Key characteristics

- NoSQL key-value and document database.
- Fully managed.
- Supports automatic scaling options.
- Designed for low-latency access.
- Supports encryption at rest.
- Offers on-demand and provisioned capacity modes.

### 5.2 Understanding DynamoDB Tables

DynamoDB stores data in tables.

A table contains items, and each item contains attributes.

Example: An Orders table.

| Order ID (Partition Key) | Customer | Amount |
| ------------------------ | -------- | ------ |
| ORD001                   | Ahmed    | 2500   |
| ORD002                   | Sara     | 1800   |
| ORD003                   | John     | 3200   |

In this example:

- Table: Orders
- Item: One order record
- Attribute: Customer or Amount
- Partition Key: Order ID

A DynamoDB table requires a primary key. The primary key may be a partition key alone or a combination of partition key and sort key.

### 5.3 DynamoDB Use Cases

- Shopping carts.
- Gaming applications.
- IoT applications.
- User session management.
- Real-time applications.
- High-volume application workloads.

### 5.4 Example

An online shopping application needs to store shopping cart information for millions of users.

DynamoDB can be used to store and retrieve shopping cart records using a suitable key design.

---

## 6. Amazon Redshift

Amazon Redshift is a fully managed cloud data warehouse service.

It is designed for analytical workloads and large-scale data analysis.

### 6.1 What is a Data Warehouse?

A data warehouse stores and organises data from multiple sources for reporting, business intelligence and analytics.

Example:

A retail organisation may collect data from:

- Sales systems.
- Customer management systems.
- Inventory applications.
- Finance systems.

It can bring this data together in a data warehouse to analyse business performance.

### 6.2 Key characteristics of Amazon Redshift

- Designed for analytical queries.
- Supports SQL.
- Uses columnar storage for efficient analytical processing.
- Supports large-scale data warehousing.
- Integrates with business intelligence and analytics tools.
- Supports data sharing and integration with other AWS services.

### 6.3 OLTP vs OLAP

These two terms are important when understanding database workloads.

**OLTP – Online Transaction Processing**

Designed for day-to-day transactions.

Examples:

- Creating an invoice.
- Updating customer details.
- Recording a bank transaction.
- Processing an order.

**OLAP – Online Analytical Processing**

Designed for analysing large amounts of historical or aggregated data.

Examples:

- Monthly sales reports.
- Annual revenue analysis.
- Customer purchasing trends.
- Business performance dashboards.

| Feature    | OLTP                         | OLAP                           |
| ---------- | ---------------------------- | ------------------------------ |
| Purpose    | Daily transactions           | Data analysis                  |
| Operations | Frequent inserts and updates | Complex analytical queries     |
| Data       | Current operational data     | Historical and aggregated data |
| Example    | Amazon RDS                   | Amazon Redshift                |

### 6.4 Redshift Use Cases

- Business intelligence.
- Sales analytics.
- Financial reporting.
- Large-scale data analysis.
- Enterprise data warehousing.

### 6.5 Example

A retail company wants to analyse five years of sales data to identify:

- Best-selling products.
- Seasonal trends.
- Customer purchasing patterns.
- Revenue by region.

Amazon Redshift is suitable for this type of analytical workload.

---

## 7. Other AWS Database Services

AWS provides several additional database services for specialised requirements.

| Service            | Purpose                                              |
| ------------------ | ---------------------------------------------------- |
| Amazon ElastiCache | Managed in-memory caching                            |
| Amazon DocumentDB  | Managed document database with MongoDB compatibility |
| Amazon Neptune     | Graph database                                       |
| Amazon Keyspaces   | Managed Apache Cassandra-compatible database         |
| Amazon MemoryDB    | Durable in-memory database                           |
| Amazon Timestream  | Time-series database                                 |

### Amazon ElastiCache

ElastiCache provides managed in-memory caching.

Caching stores frequently accessed information in fast memory to reduce database load and improve application response times.

Example:

An e-commerce website can cache frequently viewed product information instead of querying the main database for every request.

---

## 8. Choosing the Right AWS Database

The choice of database depends on the type of data, access pattern, performance, scalability and business requirements.

| Requirement                            | Recommended service |
| -------------------------------------- | ------------------- |
| Relational database for an application | Amazon RDS          |
| Cloud-optimised relational database    | Amazon Aurora       |
| High-scale NoSQL application           | Amazon DynamoDB     |
| Enterprise data warehouse              | Amazon Redshift     |
| In-memory caching                      | Amazon ElastiCache  |
| Graph-based relationships              | Amazon Neptune      |
| Time-series data                       | Amazon Timestream   |

### Real-world scenarios

**Scenario 1: Accounting Application**

An accounting application stores customers, invoices, payments and ledger entries.

Recommended: Amazon RDS or Amazon Aurora.

Reason: The application requires relational data structures and transactional operations.

**Scenario 2: Online Shopping Cart**

An online store needs to store millions of shopping cart records with fast access.

Recommended: Amazon DynamoDB.

Reason: It supports high-scale key-value and document access patterns.

**Scenario 3: Retail Business Analytics**

A retailer wants to analyse sales data from multiple years.

Recommended: Amazon Redshift.

Reason: It is designed for analytical and data warehousing workloads.

**Scenario 4: Frequently Accessed Product Data**

An e-commerce application repeatedly retrieves the same product information.

Recommended: Amazon ElastiCache, alongside the primary database.

Reason: Caching can reduce repeated database queries.

---

## 9. Database Security and Backup

Database security is important because databases often contain confidential business and customer information.

AWS provides several security capabilities.

### 9.1 Encryption

Encryption protects data from unauthorised access.

Common approaches include:

- Encryption at rest.
- Encryption in transit.
- AWS Key Management Service (AWS KMS).

### 9.2 Network Security

Database access can be controlled using:

- Amazon VPC.
- Security Groups.
- Network access controls.
- Private subnets.

A production database should generally not be exposed directly to the public internet unless there is a specific, properly secured requirement.

### 9.3 Identity and Access Management

AWS IAM controls access to AWS resources and management operations.

Database authentication and authorisation are also managed through database-specific mechanisms.

### 9.4 Backup and Recovery

Different AWS database services provide different backup and recovery capabilities.

Examples:

- RDS automated backups and manual snapshots.
- Aurora backups and snapshots.
- DynamoDB point-in-time recovery and on-demand backups.
- Redshift snapshots.

Always configure backup retention and recovery procedures according to business requirements.

---

## 10. Important Database Terminology

| Term           | Meaning                                                               |
| -------------- | --------------------------------------------------------------------- |
| SQL            | Structured Query Language                                             |
| NoSQL          | Database category supporting non-relational data models               |
| Table          | Structure that organises records                                      |
| Row            | Individual record in a relational table                               |
| Column         | Attribute or field in a relational table                              |
| Primary Key    | Field or combination of fields uniquely identifying a record          |
| Foreign Key    | Field referencing a key in another relational table                   |
| Read Replica   | Additional database copy used to handle read workloads                |
| Multi-AZ       | Deployment across multiple Availability Zones for availability        |
| OLTP           | Online Transaction Processing                                         |
| OLAP           | Online Analytical Processing                                          |
| Data Warehouse | System designed for analytical reporting                              |
| Caching        | Temporarily storing frequently accessed data for faster retrieval     |
| Failover       | Switching to a standby or alternative resource when the primary fails |

---

## 11. Practice Questions

**Q1. Which AWS service is a managed relational database service?**

A. Amazon S3  
B. Amazon RDS  
C. Amazon CloudFront  
D. Amazon Route 53

**Q2. Which database service is compatible with MySQL and PostgreSQL and designed for cloud workloads?**

A. Amazon Aurora  
B. Amazon Redshift  
C. Amazon DynamoDB  
D. Amazon ElastiCache

**Q3. Which AWS service is a NoSQL database?**

A. Amazon RDS  
B. Amazon Aurora  
C. Amazon DynamoDB  
D. Amazon Redshift

**Q4. Which service is primarily designed for data warehousing and analytical workloads?**

A. Amazon Redshift  
B. Amazon EBS  
C. Amazon EFS  
D. Amazon EC2

**Q5. What is OLTP primarily used for?**

A. Historical data analysis  
B. Day-to-day transactions  
C. Website content delivery  
D. Long-term file storage

**Q6. What is OLAP primarily used for?**

A. Transaction processing  
B. Analytical queries and reporting  
C. Network routing  
D. Operating system management

**Q7. Which AWS service provides managed in-memory caching?**

A. Amazon ElastiCache  
B. Amazon RDS  
C. Amazon S3  
D. Amazon Redshift

**Q8. What is the purpose of a Read Replica?**

A. To increase storage durability  
B. To help handle read traffic  
C. To encrypt database files  
D. To create a VPC

**Q9. Which service is most suitable for a shopping cart application requiring high-scale NoSQL access?**

A. Amazon DynamoDB  
B. Amazon Redshift  
C. Amazon EBS  
D. Amazon Route 53

**Q10. Which AWS service would be a suitable choice for analysing several years of sales data?**

A. Amazon EFS  
B. Amazon Redshift  
C. Amazon EC2  
D. Amazon CloudFront

### Answer Key

1. B – Amazon RDS
2. A – Amazon Aurora
3. C – Amazon DynamoDB
4. A – Amazon Redshift
5. B – Day-to-day transactions
6. B – Analytical queries and reporting
7. A – Amazon ElastiCache
8. B – To help handle read traffic
9. A – Amazon DynamoDB
10. B – Amazon Redshift

---

## 12. Quick Revision Checklist

By the end of this module, you should be able to:

- Explain relational and NoSQL databases.
- Differentiate SQL and NoSQL.
- Describe Amazon RDS and its supported database engines.
- Explain Amazon Aurora.
- Describe Amazon DynamoDB and its key concepts.
- Explain the purpose of Amazon Redshift.
- Differentiate OLTP and OLAP.
- Explain the role of Amazon ElastiCache.
- Identify appropriate AWS database services for business scenarios.
- Understand basic database security and backup concepts.

---

## 13. Suggested Practical Demonstrations

The trainer may demonstrate the following using the AWS Management Console:

1. **Amazon RDS:** Explore the RDS dashboard and supported database engines.
2. **Amazon Aurora:** Examine the Aurora database creation options.
3. **Amazon DynamoDB:** Explore tables, items and primary keys.
4. **Amazon Redshift:** Explore the Redshift console and data warehouse concepts.
5. **Amazon ElastiCache:** Explain caching architecture and its benefits.

Practical note: These demonstrations can be conducted without creating paid database instances. Always check pricing before provisioning resources.

---

**End of Module 6**

**Next Module:** AWS Security and Compliance – Shared Responsibility Model, IAM, MFA, AWS Organizations, AWS Shield, AWS WAF, GuardDuty and Security Hub.
