# Module 5: AWS Storage Services

## 1. Introduction to Cloud Storage

Cloud storage allows organisations to store data on remote infrastructure managed by a cloud provider rather than maintaining their own physical storage systems.

AWS provides different storage services depending on how data needs to be stored, accessed and shared.

For example:

- A company may store customer photographs and documents in Amazon S3.
- An EC2 virtual machine may require a disk volume using Amazon EBS.
- Multiple EC2 instances may need access to shared files using Amazon EFS.
- An organisation may use AWS Backup to centrally manage backups.

### Three fundamental types of storage

| Storage type   | Description                                                              | Common example                       |
| -------------- | ------------------------------------------------------------------------ | ------------------------------------ |
| Object storage | Stores data as objects, with associated metadata and unique identifiers. | Images, videos, documents            |
| Block storage  | Stores data in fixed-sized blocks, presented as a disk volume.           | Operating system disks and databases |
| File storage   | Stores data in a hierarchical folder and file structure.                 | Shared folders and application files |

**Remember:**

- Object storage → Amazon S3
- Block storage → Amazon EBS
- File storage → Amazon EFS

---

## 2. Amazon S3 – Simple Storage Service

Amazon S3 is an object storage service designed to store and retrieve virtually any amount of data.

It is commonly used for:

- Images and videos
- Documents and PDFs
- Application backups
- Log files
- Data lakes
- Static website assets
- Data analytics

### 2.1 Understanding S3 buckets and objects

Amazon S3 organises data using buckets and objects.

**Bucket:** A container used to store objects.

**Object:** An individual file stored inside a bucket, along with metadata.

**Object key:** The unique name used to identify an object within a bucket.

Example:

```text
Bucket: company-documents

Objects:
    invoices/invoice001.pdf
    invoices/invoice002.pdf
    reports/annual-report.pdf
    images/logo.png
```

In this example:

- `company-documents` is the bucket.
- `invoice001.pdf` is an object.
- `invoices/invoice001.pdf` is its object key.

S3 uses a flat object structure. Folder-like organisation is created through prefixes in object keys.

### 2.2 Important features of Amazon S3

**1. Scalability**

S3 can store large amounts of data without requiring users to manage storage hardware.

**2. High durability**

S3 Standard is designed for 99.999999999% (11 nines) durability over a given year.

Durability means the likelihood that data will remain intact and not be lost.

**3. Availability**

Availability refers to how accessible a service or data is when users need it.

Durability and availability are different concepts. A service can retain data reliably while still experiencing temporary access interruptions.

**4. Security**

S3 provides several security mechanisms:

- IAM policies
- Bucket policies
- Access Control Lists (ACLs), where applicable
- Block Public Access settings
- Encryption

**5. Versioning**

S3 Versioning maintains multiple versions of an object.

Example:

A user uploads `report.pdf`, then uploads an updated version with the same key.

With versioning enabled, S3 can retain earlier versions, allowing users to recover from accidental overwrites or deletions.

**6. Lifecycle policies**

Lifecycle rules automatically transition objects between storage classes or delete objects after a specified period.

Example:

- Keep frequently accessed reports in S3 Standard.
- Move older reports to S3 Standard-IA after 30 days.
- Move archived reports to S3 Glacier Flexible Retrieval after 90 days.

The exact transition rules depend on storage-class restrictions and minimum storage-duration requirements.

**7. Replication**

S3 Replication automatically copies objects between buckets.

Common options:

- Same-Region Replication (SRR)
- Cross-Region Replication (CRR)

Use cases include disaster recovery, compliance and maintaining copies in different AWS Regions.

**8. Encryption**

S3 supports encryption at rest and encryption in transit.

Common encryption options include:

- SSE-S3 – Encryption using keys managed by Amazon S3.
- SSE-KMS – Encryption using AWS Key Management Service keys.
- SSE-C – Encryption using customer-provided keys.

HTTPS can be used to protect data in transit.

### 2.3 Amazon S3 Storage Classes

S3 provides different storage classes to optimise cost based on how frequently data is accessed and how quickly it needs to be retrieved.

| Storage class                 | Best suited for                                                         |
| ----------------------------- | ----------------------------------------------------------------------- |
| S3 Standard                   | Frequently accessed data                                                |
| S3 Intelligent-Tiering        | Data with changing or unpredictable access patterns                     |
| S3 Standard-IA                | Infrequently accessed data that needs rapid retrieval                   |
| S3 One Zone-IA                | Infrequently accessed, recreatable data stored in one Availability Zone |
| S3 Glacier Instant Retrieval  | Archive data that still requires immediate access                       |
| S3 Glacier Flexible Retrieval | Archive data where retrieval can take minutes to hours                  |
| S3 Glacier Deep Archive       | Long-term archival data with retrieval typically taking hours           |

**Important points:**

- S3 Standard is designed for frequently accessed data.
- Intelligent-Tiering can automatically move eligible objects between access tiers based on usage.
- Standard-IA and One Zone-IA are intended for infrequently accessed data.
- One Zone-IA stores data in a single Availability Zone and has different resilience characteristics from multi-AZ classes.
- Glacier Deep Archive is suitable for long-term retention, not frequent access.

Storage classes have different costs, minimum storage durations and retrieval charges. Always evaluate these factors before selecting a class.

### 2.4 Amazon S3 Static Website Hosting

S3 can host static website content such as:

- HTML pages
- CSS files
- JavaScript files
- Images

Example:

A company can host a simple HTML portfolio website using an S3 bucket.

For production websites, consider using Amazon CloudFront in front of S3 for content delivery and HTTPS support.

---

## 3. Amazon EBS – Elastic Block Store

Amazon EBS provides persistent block storage volumes for Amazon EC2 instances.

Think of EBS as a virtual hard disk attached to an EC2 instance.

### 3.1 Key characteristics

- Provides block-level storage.
- Commonly used for operating systems, applications and databases.
- Data persists independently of the running life of an EC2 instance, subject to volume deletion settings.
- Supports snapshots for backup and recovery.
- An EBS volume is associated with a particular Availability Zone.

### 3.2 Example

Suppose a company launches an EC2 instance to run an application.

The instance needs:

- An operating system disk.
- Application files.
- Database storage.

EBS volumes can provide the required block storage.

### 3.3 EBS volume types

Common EBS volume types include:

| Volume type                    | Typical use                                             |
| ------------------------------ | ------------------------------------------------------- |
| General Purpose SSD (gp3)      | General workloads, boot volumes and application servers |
| Provisioned IOPS SSD (io2)     | High-performance, I/O-intensive workloads               |
| Throughput Optimized HDD (st1) | Frequently accessed, throughput-intensive workloads     |
| Cold HDD (sc1)                 | Infrequently accessed, throughput-oriented workloads    |

The appropriate volume depends on performance, capacity, workload and cost requirements.

### 3.4 EBS Snapshots

An EBS snapshot is a point-in-time backup of an EBS volume.

Snapshots are stored using AWS-managed storage infrastructure and can be used to:

- Restore data.
- Create new EBS volumes.
- Support backup and recovery.
- Copy backups across Regions.

Example:

A company takes a snapshot of its application server volume before installing a major software update.

If the update causes problems, the snapshot can help restore the previous state.

---

## 4. Amazon EFS – Elastic File System

Amazon EFS is a managed, scalable file storage service designed primarily for Linux-based workloads.

It allows multiple EC2 instances to access a shared file system simultaneously.

### 4.1 Key characteristics

- Provides shared file storage.
- Uses the Network File System (NFS) protocol.
- Supports multiple EC2 instances accessing the same file system.
- Automatically scales as files are added or removed.
- Suitable for shared application data and content repositories.

### 4.2 Example

Imagine a web application running on three EC2 instances.

All three instances need access to the same uploaded documents.

Instead of storing separate copies on each server, the company can use Amazon EFS as shared storage.

<text />

### 4.3 EFS storage classes

EFS provides storage options designed for different access patterns, including:

- EFS Standard – For frequently accessed files.
- EFS Infrequent Access (IA) – For files accessed less frequently.
- EFS Archive – For rarely accessed files.

EFS also offers Regional and One Zone storage options, with different availability and resilience characteristics.

---

## 5. Amazon S3 vs EBS vs EFS

This is an important comparison for AWS Cloud Practitioner learners.

| Feature      | Amazon S3                                       | Amazon EBS                                       | Amazon EFS                                 |
| ------------ | ----------------------------------------------- | ------------------------------------------------ | ------------------------------------------ |
| Storage type | Object                                          | Block                                            | File                                       |
| Primary use  | Files and objects                               | Virtual disk storage                             | Shared file storage                        |
| Access       | API/HTTP-based access                           | Attached to EC2                                  | NFS                                        |
| Sharing      | Access through policies and APIs                | Generally attached to one EC2 instance at a time | Multiple instances can access shared files |
| Scaling      | Designed for virtually unlimited object storage | Volume capacity is managed                       | Automatically scales                       |
| Typical use  | Images, backups, documents                      | OS disks and databases                           | Shared application files                   |

### Which service should you choose?

**Scenario 1:** A company needs to store millions of customer photographs.

Recommended: Amazon S3.

**Scenario 2:** An EC2 instance needs a persistent disk for its operating system.

Recommended: Amazon EBS.

**Scenario 3:** Multiple EC2 instances need access to the same shared files.

Recommended: Amazon EFS.

---

## 6. AWS Backup

AWS Backup is a managed service that helps centrally automate and manage backups across supported AWS services.

Instead of configuring backup schedules separately for every resource, organisations can use AWS Backup policies.

### 6.1 Important concepts

**Backup Plan**

Defines how and when backups should be created.

A backup plan can specify:

- Backup frequency.
- Backup windows.
- Retention periods.
- Lifecycle rules.

**Backup Vault**

A logical container used to store and organise recovery points.

**Recovery Point**

A point-in-time backup that can be used to restore data.

**Backup Lifecycle**

Defines how long backups are retained and whether they should transition to lower-cost storage.

### 6.2 Supported services

AWS Backup supports multiple AWS services, including:

- Amazon EC2
- Amazon EBS
- Amazon RDS
- Amazon EFS
- Amazon DynamoDB
- Amazon FSx

The exact supported services and features can vary, so check current AWS documentation when designing a backup strategy.

### 6.3 Example

A company runs:

- EC2 instances for applications.
- RDS for its database.
- EFS for shared files.

It can use AWS Backup to centrally manage backup schedules and retention policies for supported resources.

### 6.4 Backup vs Replication

These concepts are related but different.

| Backup                                    | Replication                                    |
| ----------------------------------------- | ---------------------------------------------- |
| Creates a recoverable copy of data        | Maintains copies of data in another location   |
| Helps recover from deletion or corruption | Helps improve data availability and resilience |
| Often retained for a defined period       | May continuously or automatically copy changes |
| Example: EBS snapshot                     | Example: S3 Cross-Region Replication           |

Replication alone is not a complete backup strategy. Accidental deletions or corrupted data may also be replicated.

---

## 7. Real-World Architecture Example

Consider an e-commerce company operating an online shopping platform.

| Requirement                                   | AWS service                |
| --------------------------------------------- | -------------------------- |
| Store product images                          | Amazon S3                  |
| Store application files on EC2                | Amazon EBS                 |
| Share uploaded documents across EC2 instances | Amazon EFS                 |
| Back up EC2 and EBS resources                 | AWS Backup                 |
| Archive older business records                | S3 Glacier storage classes |
| Recover earlier versions of documents         | S3 Versioning              |

This example demonstrates how different storage services can work together in a single architecture.

---

## 8. Key Terminology

| Term             | Meaning                                           |
| ---------------- | ------------------------------------------------- |
| Bucket           | Container for storing S3 objects                  |
| Object           | Individual data item stored in S3                 |
| Object Key       | Unique name identifying an object within a bucket |
| Versioning       | Maintains multiple versions of an S3 object       |
| Lifecycle Policy | Automatically transitions or expires objects      |
| Replication      | Copies objects between S3 buckets                 |
| Durability       | Likelihood that stored data will not be lost      |
| Availability     | How accessible a service or resource is           |
| Block Storage    | Storage presented as blocks or virtual disks      |
| File Storage     | Storage organised into files and directories      |
| Snapshot         | Point-in-time copy used for backup and recovery   |
| Backup Vault     | Logical container for AWS Backup recovery points  |
| Recovery Point   | A backup that can be used to restore data         |

---

## 9. Practice Questions

**Q1. Which AWS service is primarily used for object storage?**

A. Amazon EBS  
B. Amazon S3  
C. Amazon EFS  
D. Amazon EC2

**Q2. Which AWS service provides block storage for EC2 instances?**

A. Amazon S3  
B. Amazon EFS  
C. Amazon EBS  
D. Amazon Route 53

**Q3. Which storage service is suitable when multiple EC2 instances need access to a shared file system?**

A. Amazon EFS  
B. Amazon EBS  
C. Amazon S3 Glacier Deep Archive  
D. Amazon EC2 Auto Scaling

**Q4. What is the purpose of S3 Versioning?**

A. To increase CPU performance  
B. To maintain multiple versions of objects  
C. To create EC2 instances  
D. To configure network routes

**Q5. Which S3 storage class is designed for long-term archival with infrequent retrieval?**

A. S3 Standard  
B. S3 Intelligent-Tiering  
C. S3 Glacier Deep Archive  
D. S3 Standard-IA

**Q6. What is an EBS snapshot?**

A. A virtual network  
B. A point-in-time backup of an EBS volume  
C. An EC2 instance type  
D. A database query

**Q7. Which AWS service helps centrally manage backups across supported AWS resources?**

A. AWS Backup  
B. Amazon CloudFront  
C. Amazon Route 53  
D. AWS Lambda

**Q8. What does S3 Lifecycle Management help automate?**

A. EC2 scaling  
B. Storage class transitions and object expiration  
C. Network security  
D. Database replication

**Q9. Which storage service is best suited for storing static website files such as HTML, CSS and JavaScript?**

A. Amazon S3  
B. Amazon EBS  
C. Amazon EFS  
D. Amazon RDS

**Q10. What is the main difference between durability and availability?**

A. They mean exactly the same thing.  
B. Durability concerns data preservation; availability concerns accessibility.  
C. Durability concerns network speed only.  
D. Availability concerns backup retention only.

### Answer Key

1. B – Amazon S3
2. C – Amazon EBS
3. A – Amazon EFS
4. B – To maintain multiple versions of objects
5. C – S3 Glacier Deep Archive
6. B – A point-in-time backup of an EBS volume
7. A – AWS Backup
8. B – Storage class transitions and object expiration
9. A – Amazon S3
10. B – Durability concerns data preservation; availability concerns accessibility.

---

## 10. Quick Revision Checklist

By the end of this module, you should be able to:

- Explain object, block and file storage.
- Describe Amazon S3 buckets and objects.
- Explain S3 Versioning, Lifecycle Management and Replication.
- Identify appropriate S3 storage classes.
- Explain the purpose of Amazon EBS and its snapshots.
- Describe Amazon EFS and shared file storage.
- Differentiate S3, EBS and EFS.
- Explain the purpose of AWS Backup.
- Identify suitable storage services for common business scenarios.

## 11. Suggested Practical Demonstrations

The trainer may demonstrate the following using the AWS Management Console:

1. **Amazon S3:** Create a bucket, upload an object and explore versioning.
2. **S3 Storage Classes:** Examine the available storage classes and lifecycle configuration.
3. **Amazon EBS:** Explore the EC2 storage and EBS volume sections.
4. **Amazon EFS:** Explore the EFS console and understand shared file systems.
5. **AWS Backup:** Explore backup plans and backup vaults.

Practical note: These demonstrations can be performed without launching paid resources. If creating resources, review AWS pricing and clean up resources after the session.

---

**End of Module 5**

**Next Module:** AWS Database Services – Amazon RDS, Amazon Aurora, Amazon DynamoDB, Amazon Redshift and database service selection.
