# **Module 11: AWS Cloud Practitioner – Final Revision and Assessment**

Final course module

This is the concluding module of the AWS Cloud Practitioner Essentials training. It brings together the concepts covered in Modules 1–10, reinforces important AWS services, and prepares the student for the **AWS Certified Cloud Practitioner (CLF-C02)** examination.

The objective is not to introduce many new services, but to ensure the student can recognise AWS services, understand their purpose, compare similar services and answer scenario-based questions.

## **1. Understanding the CLF-C02 examination**

The current AWS Certified Cloud Practitioner examination is **CLF-C02**.

| Exam detail         | Information                           |
| ------------------- | ------------------------------------- |
| Certification level | Foundational                          |
| Duration            | 90 minutes                            |
| Total questions     | 65                                    |
| Scored questions    | 50                                    |
| Unscored questions  | 15                                    |
| Question types      | Multiple choice and multiple response |
| Passing score       | 700 out of 1,000 (scaled score)       |

The 15 unscored questions are not identified during the examination. There is no penalty for guessing, so unanswered questions should be avoided.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.aws.amazon.com&sz=32)

AWS Certified Cloud Practitioner+2

### **Examination domains and weightage**

**Cloud Concepts**

**24%**

**Security and Compliance**

**30%**

**Cloud Technology and Services**

**34%**

**Billing, Pricing and Support**

**12%**

[image](https://www.google.com/s2/favicons?domain=https://docs.aws.amazon.com&sz=32)

AWS Certified Cloud Practitioner+1

**Teaching priority:** Spend more revision time on Security and Cloud Technology, as together they represent 64% of the scored examination content.

Official reference: [AWS CLF-C02 Exam Guide](https://docs.aws.amazon.com/aws-certification/latest/cloud-practitioner-02/cloud-practitioner-02.html?utm_source=chatgpt.com).

## **2. Complete subject revision**

The following revision connects the concepts from all ten modules.

### **A. Cloud Concepts**

The student should be able to explain:

- Cloud computing and its advantages.
- CapEx vs OpEx.
- Public, private and hybrid cloud.
- IaaS, PaaS and SaaS.
- Scalability vs elasticity.
- High availability and fault tolerance.
- AWS Regions, Availability Zones and Edge Locations.
- AWS Well-Architected Framework.
- Cloud migration and the 7 Rs.

**Six pillars of the Well-Architected Framework:**

1. Operational Excellence
2. Security
3. Reliability
4. Performance Efficiency
5. Cost Optimization
6. Sustainability

### **B. Security and Compliance**

Important concepts:

- AWS Shared Responsibility Model.
- IAM users, groups, roles and policies.
- Root user and MFA.
- Least privilege.
- Encryption at rest and in transit.
- AWS KMS.
- AWS Organizations and Service Control Policies.
- Compliance and AWS Artifact.

Important security services:

| Service      | Primary purpose                   |
| ------------ | --------------------------------- |
| IAM          | Access management                 |
| KMS          | Encryption key management         |
| Shield       | DDoS protection                   |
| WAF          | Web application firewall          |
| GuardDuty    | Threat detection                  |
| Inspector    | Vulnerability assessment          |
| Security Hub | Central security findings         |
| CloudTrail   | API activity auditing             |
| AWS Artifact | Compliance reports and agreements |

### **C. Cloud Technology and Services**

**Compute**

| Service                | Purpose                         |
| ---------------------- | ------------------------------- |
| EC2                    | Virtual servers                 |
| Lambda                 | Serverless computing            |
| ECS                    | Container orchestration         |
| EKS                    | Managed Kubernetes              |
| Fargate                | Serverless container compute    |
| Elastic Beanstalk      | Application deployment platform |
| Auto Scaling           | Automatically adjusts capacity  |
| Elastic Load Balancing | Distributes incoming traffic    |

**Storage**

| Service    | Purpose                       |
| ---------- | ----------------------------- |
| S3         | Object storage                |
| EBS        | Block storage for EC2         |
| EFS        | Shared file storage           |
| S3 Glacier | Long-term archival storage    |
| AWS Backup | Centralised backup management |

**Databases**

| Service     | Purpose                             |
| ----------- | ----------------------------------- |
| RDS         | Managed relational databases        |
| Aurora      | Cloud-optimised relational database |
| DynamoDB    | Managed NoSQL database              |
| Redshift    | Data warehouse                      |
| ElastiCache | In-memory caching                   |

**Networking and content delivery**

| Service          | Purpose                                               |
| ---------------- | ----------------------------------------------------- |
| VPC              | Isolated virtual network                              |
| Subnet           | Network subdivision within a VPC                      |
| Internet Gateway | Internet connectivity for a VPC                       |
| NAT Gateway      | Outbound internet access for private subnet resources |
| Route 53         | DNS and domain routing                                |
| CloudFront       | Content Delivery Network                              |
| API Gateway      | Create and manage APIs                                |

**Application integration**

| Service     | Purpose                         |
| ----------- | ------------------------------- |
| SQS         | Message queuing                 |
| SNS         | Publish/subscribe notifications |
| EventBridge | Event routing                   |

**Monitoring and management**

| Service              | Purpose                                    |
| -------------------- | ------------------------------------------ |
| CloudWatch           | Metrics, logs, alarms and monitoring       |
| CloudTrail           | API activity and auditing                  |
| AWS Config           | Resource configuration tracking            |
| Systems Manager      | Operational management                     |
| Trusted Advisor      | Recommendations and checks                 |
| AWS Health Dashboard | AWS service and account health information |

**Additional areas to revise:** The CLF-C02 guide also covers AI/ML, analytics, migration, developer tools and other service categories. Do not restrict preparation to only the services in the ten teaching modules.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.aws.amazon.com&sz=32)

AWS Certified Cloud Practitioner+1

### **D. Billing, Pricing and Support**

The student should understand:

- On-Demand Instances.
- Reserved Instances.
- Savings Plans.
- Spot Instances.
- Dedicated Hosts.
- AWS Free Tier.
- AWS Pricing Calculator.
- AWS Cost Explorer.
- AWS Budgets.
- Consolidated Billing.
- Cost allocation tags.
- AWS Support options.

Remember:

| Requirement                   | Service/tool           |
| ----------------------------- | ---------------------- |
| Estimate future costs         | Pricing Calculator     |
| Analyse actual costs          | Cost Explorer          |
| Set spending alerts           | AWS Budgets            |
| Consolidate multiple accounts | AWS Organizations      |
| Detailed billing data         | Cost and Usage Reports |

## **3. Important comparisons – last-minute revision**

These are particularly useful for scenario-based questions.

| Compare                      | Key difference                                                                    |
| ---------------------------- | --------------------------------------------------------------------------------- |
| Scalability vs Elasticity    | Scalability increases capacity; elasticity adjusts capacity with changing demand. |
| Region vs Availability Zone  | Region is a geographical area; AZ is an isolated location within a Region.        |
| S3 vs EBS vs EFS             | Object vs block vs file storage.                                                  |
| RDS vs DynamoDB              | Relational SQL vs NoSQL.                                                          |
| RDS Multi-AZ vs Read Replica | High availability vs read scaling.                                                |
| EC2 vs Lambda                | Virtual servers vs event-driven serverless compute.                               |
| ECS vs EKS                   | AWS container orchestration vs managed Kubernetes.                                |
| Security Group vs NACL       | Stateful vs stateless network filtering.                                          |
| CloudWatch vs CloudTrail     | Resource monitoring vs API activity auditing.                                     |
| CloudTrail vs Config         | Who performed an action vs how a resource is configured.                          |
| SQS vs SNS                   | Message queue vs publish/subscribe notifications.                                 |
| ELB vs Auto Scaling          | Distributes traffic vs adjusts capacity.                                          |
| CloudFront vs Route 53       | Content delivery vs DNS.                                                          |
| Shield vs WAF                | DDoS protection vs web request filtering.                                         |
| Cost Explorer vs Budgets     | Spending analysis vs budget thresholds.                                           |

## **4. Scenario-based revision**

Ask the student to identify the appropriate AWS service or concept for each situation.

1. A company wants to store millions of product images. Which service should it use?
2. An application needs a relational MySQL database without managing the underlying database server. Which service?
3. A company wants to execute code automatically whenever a file is uploaded to S3. Which service?
4. A business needs to distribute incoming application traffic across multiple EC2 instances. Which service?
5. A company wants to automatically increase the number of EC2 instances during peak traffic. Which feature?
6. An administrator wants to identify who changed an EC2 security group. Which service?
7. A company wants to detect suspicious activity in its AWS environment. Which service?
8. A private subnet resource needs outbound internet connectivity without allowing unsolicited inbound internet connections. Which service?
9. An organisation wants to estimate the cost of an AWS architecture before deploying it. Which tool?
10. A company wants to send notifications when its monthly AWS expenditure crosses a threshold. Which tool?

**Suggested answers:**

1. Amazon S3.
2. Amazon RDS.
3. AWS Lambda.
4. Elastic Load Balancing.
5. EC2 Auto Scaling.
6. AWS CloudTrail.
7. Amazon GuardDuty.
8. NAT Gateway.
9. AWS Pricing Calculator.
10. AWS Budgets.

## **5. Practice Mock Examination**

The following is an original practice assessment for classroom use, not an official or leaked AWS examination.

20 questions · Suggested time: 30 minutes · 1 mark each

# AWS Cloud Practitioner – Final Practice Assessment

**Instructions**

- Suggested duration: 30 minutes.
- Total questions: 20.
- Each question carries one mark.
- Questions include single-answer and multiple-answer formats.
- For multiple-answer questions, select all correct options.

### Questions

**Q1. Which of the following is a major benefit of cloud computing?**

A. Elimination of all IT costs\
B. Pay-as-you-go pricing\
C. No need for security\
D. Unlimited free resources

**Q2. Which AWS infrastructure component consists of one or more discrete data centres with redundant power and networking?**

A. Region\
B. Availability Zone\
C. Edge Location\
D. VPC

**Q3. Which AWS service provides object storage?**

A. EBS\
B. EFS\
C. S3\
D. RDS

**Q4. Which service is best suited for running code in response to an event without managing servers?**

A. EC2\
B. Lambda\
C. EBS\
D. Redshift

**Q5. Which service provides managed relational database functionality?**

A. DynamoDB\
B. RDS\
C. S3\
D. CloudFront

**Q6. Which service is used to manage permissions and access to AWS resources?**

A. IAM\
B. CloudWatch\
C. Route 53\
D. SNS

**Q7. Which security feature adds an additional authentication factor beyond a password?**

A. Encryption\
B. MFA\
C. VPC\
D. NAT Gateway

**Q8. Under the AWS Shared Responsibility Model, who is responsible for securing the physical AWS data centres?**

A. Customer\
B. AWS\
C. Internet service provider\
D. Application developer

**Q9. Which service records AWS API activity?**

A. CloudWatch\
B. CloudTrail\
C. Config\
D. Trusted Advisor

**Q10. Which service helps distribute incoming traffic across multiple targets?**

A. Auto Scaling\
B. Elastic Load Balancing\
C. S3\
D. IAM

**Q11. Which AWS service is used for DNS management?**

A. CloudFront\
B. Route 53\
C. VPC\
D. Direct Connect

**Q12. Which AWS service provides a managed NoSQL database?**

A. RDS\
B. Aurora\
C. DynamoDB\
D. Redshift

**Q13. Which service is designed for data warehousing and analytical queries?**

A. Redshift\
B. DynamoDB\
C. EBS\
D. Lambda

**Q14. Which AWS service helps identify vulnerabilities in supported workloads?**

A. Shield\
B. Inspector\
C. SNS\
D. Route 53

**Q15. Which service can help detect suspicious activity and threats in AWS accounts and workloads?**

A. GuardDuty\
B. CloudFront\
C. SQS\
D. EFS

**Q16. Which AWS service helps analyse historical expenditure?**

A. AWS Budgets\
B. AWS Cost Explorer\
C. AWS IAM\
D. AWS Artifact

**Q17. Which purchasing option uses spare EC2 capacity and can be interrupted?**

A. On-Demand\
B. Reserved Instances\
C. Spot Instances\
D. Dedicated Hosts

**Q18. Which AWS service provides a content delivery network?**

A. CloudFront\
B. Route 53\
C. RDS\
D. VPC

**Q19. Which two statements about the AWS Shared Responsibility Model are correct? Select TWO.**

A. AWS is responsible for physical data centre security.\
B. Customers never need to manage IAM permissions.\
C. Customers are responsible for configuring their access permissions.\
D. AWS automatically secures every customer application.\
E. Customers are responsible for choosing appropriate data protection settings.

**Q20. A company wants to receive an alert when its AWS expenditure reaches 80% of its monthly budget. Which service should it use?**

A. AWS Budgets\
B. AWS Pricing Calculator\
C. AWS CloudTrail\
D. AWS Config

## **6. Mock examination answer key**

Keep this section separate from the student until the assessment is completed.

| Question | Answer  | Explanation                                                                               |
| -------- | ------- | ----------------------------------------------------------------------------------------- |
| 1        | B       | Pay-as-you-go is a cloud pricing benefit.                                                 |
| 2        | B       | An Availability Zone contains one or more discrete data centres.                          |
| 3        | C       | S3 provides object storage.                                                               |
| 4        | B       | Lambda executes event-driven code without server management.                              |
| 5        | B       | RDS provides managed relational databases.                                                |
| 6        | A       | IAM manages identities and permissions.                                                   |
| 7        | B       | MFA adds another authentication factor.                                                   |
| 8        | B       | AWS secures its physical infrastructure.                                                  |
| 9        | B       | CloudTrail records API activity.                                                          |
| 10       | B       | ELB distributes incoming traffic.                                                         |
| 11       | B       | Route 53 provides DNS services.                                                           |
| 12       | C       | DynamoDB is a managed NoSQL database.                                                     |
| 13       | A       | Redshift is a data warehouse.                                                             |
| 14       | B       | Inspector identifies vulnerabilities.                                                     |
| 15       | A       | GuardDuty detects potential threats.                                                      |
| 16       | B       | Cost Explorer analyses expenditure.                                                       |
| 17       | C       | Spot uses spare EC2 capacity and can be interrupted.                                      |
| 18       | A       | CloudFront is a CDN.                                                                      |
| 19       | A, C, E | AWS secures physical infrastructure; customers configure permissions and data protection. |
| 20       | A       | Budgets can send alerts at defined thresholds.                                            |

## **7. Assessment and performance evaluation**

Use the following suggested classroom interpretation for the 20-question practice test. These are teaching benchmarks, not AWS certification passing thresholds.

| Score    | Assessment             | Suggested action                     |
| -------- | ---------------------- | ------------------------------------ |
| 18–20    | Excellent              | Ready for more advanced practice     |
| 15–17    | Good                   | Revise incorrect answers             |
| 12–14    | Needs improvement      | Revisit weaker topics                |
| Below 12 | More revision required | Review modules and repeat assessment |

### **How to review incorrect answers**

For every incorrect answer, ask the student:

1. What was the requirement in the question?
2. Which AWS service did you select?
3. Why was that selection incorrect?
4. Which AWS service is appropriate and why?

This helps develop the ability to understand the question rather than simply memorising service names.

## **8. Examination preparation strategy**

### **Before the examination**

- Revise all four exam domains.
- Review the AWS service comparison tables.
- Practise multiple-choice and multiple-response questions.
- Review the Shared Responsibility Model.
- Understand AWS pricing and billing tools.
- Practise reading scenario-based questions carefully.

### **During the examination**

- Read the entire question before looking at the options.
- Identify the main requirement: cost, security, availability, storage, compute or monitoring.
- Eliminate clearly incorrect options.
- Pay attention to words such as _most cost-effective_, _high availability_, _least operational overhead_ and _without managing servers_.
- For multiple-response questions, select all required correct options.
- Do not leave questions unanswered.
- Monitor the remaining time.

## **9. Official learning resources**

The student should use the following resources for further preparation:

1. [AWS Certified Cloud Practitioner – Official Exam Guide](https://docs.aws.amazon.com/aws-certification/latest/cloud-practitioner-02/cloud-practitioner-02.html?utm_source=chatgpt.com)
2. [AWS Certified Cloud Practitioner – Certification Page](https://aws.amazon.com/certification/certified-cloud-practitioner/?utm_source=chatgpt.com)
3. [AWS Skill Builder](https://skillbuilder.aws/?utm_source=chatgpt.com)
4. [AWS Documentation](https://docs.aws.amazon.com/?utm_source=chatgpt.com)

## **10. Final course completion checklist**

By the end of the training, the student should be able to:

- Explain cloud computing and its benefits.
- Understand AWS global infrastructure.
- Identify major AWS compute, storage, database and networking services.
- Explain the AWS Shared Responsibility Model.
- Understand IAM and basic AWS security services.
- Identify appropriate AWS services for common business scenarios.
- Understand monitoring, management and governance tools.
- Explain AWS billing, pricing and support options.
- Navigate the AWS Management Console at a basic level.
- Attempt foundational AWS certification practice questions confidently.

**Congratulations on completing AWS Cloud Practitioner Essentials!**

The next step is continued revision and preparation for the AWS Certified Cloud Practitioner (CLF-C02) examination.

## **11. Trainer's final session plan**

For a 2–3-hour concluding session, I recommend:

| Duration | Activity                           |
| -------- | ---------------------------------- |
| 20 min   | Review of Cloud Concepts           |
| 25 min   | Security and Compliance revision   |
| 30 min   | Core AWS services revision         |
| 15 min   | Billing, Pricing and Support       |
| 30 min   | Practice mock examination          |
| 20 min   | Review answers and clarify doubts  |
| 10 min   | Final guidance and course feedback |

**One important trainer note:** The ten modules provide a solid foundation, but they should not be presented as exhaustive CLF-C02 exam coverage. The official guide also includes areas such as AWS Cloud Adoption Framework, AI/ML, analytics, deployment methods and additional AWS services. Review those areas against the official exam guide before advising the student that they are fully exam-ready.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.aws.amazon.com&sz=32)

AWS Certified Cloud Practitioner+2

**My recommendation:** Treat Module 11 as the formal course conclusion, but allow the student to repeat practice assessments and revisit weak topics before booking the certification examination.
