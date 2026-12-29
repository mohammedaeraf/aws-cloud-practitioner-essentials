
# Module 9: AWS Monitoring, Management and Governance

## 1. Introduction

After deploying applications and infrastructure on AWS, organisations need to continuously monitor and manage their environments.

They need to know:

- Are applications running properly?
- Is CPU utilisation too high?
- Are servers running out of storage?
- Who changed an AWS resource?
- Are resources configured securely?
- Are applications experiencing failures?
- Are AWS costs increasing unexpectedly?
- Are resources following organisational policies?

AWS provides several monitoring and management services to address these requirements.

### Key AWS Management Services

| Requirement | AWS Service |
|---|---|
| Monitor resource performance | Amazon CloudWatch |
| Record account activity | AWS CloudTrail |
| Track resource configurations | AWS Config |
| Manage EC2 instances and systems | AWS Systems Manager |
| Review AWS best practices | AWS Trusted Advisor |
| View AWS service issues | AWS Health Dashboard |
| Govern multi-account environments | AWS Control Tower |
| Monitor cloud expenditure | AWS Cost Explorer |

---

## 2. Amazon CloudWatch

Amazon CloudWatch is a monitoring and observability service for AWS resources and applications.

It collects monitoring data and helps organisations understand the performance and operational health of their workloads.

### 2.1 What can CloudWatch monitor?

CloudWatch can monitor:
- EC2 instances.
- RDS databases.
- Lambda functions.
- Application performance.
- Network traffic.
- Storage metrics.
- Custom application metrics.

### 2.2 Important CloudWatch Concepts

**1. Metrics**

Metrics are numerical measurements collected over time.

Examples:

| Metric | What it measures |
|---|---|
| CPUUtilization | CPU usage |
| NetworkIn | Incoming network traffic |
| NetworkOut | Outgoing network traffic |
| DiskReadOps | Disk read operations |
| DatabaseConnections | Database connections |

Example:

An EC2 instance is experiencing high CPU utilisation. CloudWatch can display its CPU usage over time.

**2. Alarms**

CloudWatch Alarms monitor metrics and perform configured actions when specified conditions are met.

Example:

An organisation configures an alarm when EC2 CPU utilisation exceeds 80% for a defined evaluation period.

The alarm can notify administrators through Amazon SNS or trigger other supported actions.

**3. Dashboards**

CloudWatch Dashboards display monitoring information in a central location.

An administrator can create a dashboard showing:
- EC2 CPU utilisation.
- Network traffic.
- RDS database connections.
- Lambda invocation counts.
- Application error rates.

**4. Logs**

CloudWatch Logs collects and stores log data from supported sources.

Examples:
- Application logs.
- System logs.
- Lambda execution logs.
- Custom application logs.

Logs help developers investigate errors and troubleshoot problems.

**5. Events and Event-Driven Actions**

CloudWatch also supports event-driven capabilities, including CloudWatch alarm actions and integration with other AWS services. Amazon EventBridge is now the primary AWS event bus service for many event-routing use cases.

### 2.3 CloudWatch Use Case

An e-commerce website runs on EC2 instances.

During a sale, the website becomes slow.

The administrator uses CloudWatch to:
1. Check CPU utilisation.
2. Examine network traffic.
3. Review application logs.
4. Identify performance issues.
5. Configure alarms for future monitoring.

**Remember:** CloudWatch helps answer the question: "How are my AWS resources and applications performing?"

---

## 3. AWS CloudTrail

AWS CloudTrail records activity within an AWS account.

It helps organisations understand who performed an action, what action was performed and when it occurred.

### 3.1 What does CloudTrail record?

Examples:
- An administrator creates an EC2 instance.
- A user deletes an S3 bucket.
- Someone changes an IAM policy.
- An application performs an AWS API operation.

CloudTrail records supported API activity and related event information.

### 3.2 Example

An administrator notices that an S3 bucket was accidentally deleted.

The administrator can examine CloudTrail events to investigate:
- Which identity performed the action?
- What API operation was called?
- When did it happen?
- What was the source of the request?

### 3.3 Types of CloudTrail Events

**Management Events**

Record management operations involving AWS resources.

Examples:
- Creating an EC2 instance.
- Deleting a security group.
- Modifying an IAM policy.

**Data Events**

Record data-plane operations on supported resources.

Examples:
- Reading an S3 object.
- Writing an S3 object.
- Invoking a Lambda function.

Data events may require additional configuration and can incur charges.

**CloudTrail Insights**

Helps identify unusual patterns in supported management activity.

### 3.4 CloudTrail Use Cases

- Security investigations.
- Auditing administrator activity.
- Tracking configuration changes.
- Governance and compliance.
- Troubleshooting unexpected resource changes.

**Remember:** CloudTrail answers the question: "Who did what in my AWS account?"

---

## 4. AWS Config

AWS Config helps assess, audit and evaluate the configurations of supported AWS resources.

It provides visibility into how resources are configured and how their configurations change over time.

### 4.1 What can AWS Config do?

- Record resource configurations.
- Track configuration changes.
- Maintain configuration history.
- Evaluate resources against rules.
- Identify non-compliant resources.
- Support compliance auditing.

### 4.2 Example

An organisation requires all production S3 buckets to have public access blocked.

AWS Config can evaluate applicable resources against a suitable rule and identify buckets that do not meet the requirement.

### 4.3 AWS Config Rules

AWS Config uses rules to evaluate resource configurations.

Rules can be:
- AWS managed rules.
- Custom rules.

Example requirements:
- EBS volumes must be encrypted.
- S3 buckets must have public access blocked.
- Certain EC2 instances must have specific configuration settings.

### 4.4 Configuration History

Suppose an EC2 security group initially allows access only from approved IP addresses.

Later, someone modifies it to allow access from a wider range of addresses.

AWS Config can help track the configuration change and evaluate whether the resource still complies with organisational requirements.

**Remember:** AWS Config answers the question: "How are my AWS resources configured, and do they comply with my rules?"

---

## 5. CloudWatch vs CloudTrail vs AWS Config

This is an important comparison for Cloud Practitioner learners.

| Service | Primary purpose | Example question |
|---|---|---|
| CloudWatch | Monitoring and observability | Is my EC2 CPU usage high? |
| CloudTrail | Account activity auditing | Who deleted my S3 bucket? |
| AWS Config | Resource configuration tracking | Is my S3 bucket publicly accessible? |

### Easy way to remember

- CloudWatch = Performance and monitoring.
- CloudTrail = User and API activity.
- AWS Config = Resource configuration and compliance.

---

## 6. AWS Systems Manager

AWS Systems Manager helps organisations centrally manage and operate AWS infrastructure and supported hybrid environments.

It provides tools for operational management, automation and administration.

### 6.1 Important Systems Manager Features

**1. Session Manager**

Allows administrators to securely access supported EC2 instances without requiring traditional inbound SSH or RDP access.

Benefits:
- Reduces the need for open inbound management ports.
- Supports centralised access controls.
- Can provide session logging when configured.

**2. Run Command**

Allows administrators to execute commands on managed instances remotely.

Example:

An administrator needs to run a command on multiple EC2 instances to install an update.

Run Command can help execute the operation across selected managed instances.

**3. Patch Manager**

Helps automate patching of supported managed nodes.

Example:

An organisation wants to apply operating system security updates to multiple EC2 instances.

**4. Automation**

Helps automate common operational tasks using predefined or custom runbooks.

**5. Parameter Store**

Provides secure, hierarchical storage for configuration data and parameters.

Examples:
- Application settings.
- Environment variables.
- Configuration values.
- Secure string parameters.

For advanced secrets management, AWS Secrets Manager is another relevant service.

### 6.2 Systems Manager Use Case

A company manages 100 EC2 instances.

Administrators need to:
- Apply security patches.
- Execute maintenance commands.
- Manage configurations.
- Access servers securely.

AWS Systems Manager helps centralise these operations.

**Remember:** Systems Manager helps answer the question: "How can I centrally manage and operate my AWS infrastructure?"

---

## 7. AWS Trusted Advisor

AWS Trusted Advisor provides recommendations based on AWS best practices.

It helps organisations review their AWS environments and identify opportunities for improvement.

### 7.1 Trusted Advisor Check Categories

Traditionally, Trusted Advisor checks are grouped into these areas:

**1. Cost Optimization**

Identifies opportunities to reduce AWS expenditure.

Example:
- Underutilised resources.
- Potentially unnecessary infrastructure costs.

**2. Performance**

Provides recommendations to improve resource performance.

**3. Security**

Identifies potential security risks and configuration issues.

**4. Fault Tolerance**

Helps identify opportunities to improve resilience and availability.

**5. Service Limits**

Provides visibility into usage relative to certain AWS service quotas.

**6. Operational Excellence**

Provides recommendations to improve operational practices.

The availability and depth of checks can depend on the AWS support plan, account configuration and current service capabilities.

### 7.2 Example

A company has several EC2 instances that are consistently underutilised.

Trusted Advisor may identify opportunities to review instance sizing and potentially reduce costs.

**Remember:** Trusted Advisor provides recommendations to help improve your AWS environment.

---

## 8. AWS Health Dashboard

AWS Health provides information about AWS service events that may affect an organisation's resources and operations.

It helps customers understand service availability issues, scheduled changes and other relevant events.

### 8.1 Types of Information

Examples:
- AWS service disruptions.
- Scheduled maintenance.
- Service-related changes.
- Events affecting specific AWS resources.

### 8.2 AWS Health Dashboard Views

**AWS Service Health Dashboard**

Provides general information about the operational status of AWS services.

It helps users see whether an AWS service is experiencing a broader issue.

**AWS Health Dashboard – Your Account Health**

Provides account-specific information about relevant AWS Health events affecting the account or resources.

Example:

An organisation receives an AWS Health notification about an event affecting an EC2 instance in a particular Availability Zone.

The operations team can review the notification and plan an appropriate response.

**Remember:** AWS Health helps answer the question: "Are there AWS service events that may affect my workloads?"

---

## 9. AWS Control Tower

AWS Control Tower helps organisations establish and govern secure multi-account AWS environments.

It provides a structured approach to setting up and managing an AWS landing zone.

### 9.1 What is a Landing Zone?

A landing zone is a preconfigured multi-account AWS environment designed according to organisational requirements and best practices.

It can include:
- Account structures.
- Identity management integration.
- Centralised logging.
- Security controls.
- Governance policies.

### 9.2 Important Control Tower Concepts

**1. Landing Zone**

Provides the foundation for a governed multi-account environment.

**2. Account Factory**

Helps provision new AWS accounts using standard configurations.

**3. Guardrails**

Controls that help enforce organisational policies and governance requirements.

Guardrails may be preventive, detective or proactive, depending on the control type.

### 9.3 Example

A large organisation has separate AWS accounts for:
- Production.
- Development.
- Testing.
- Security.
- Logging.

AWS Control Tower helps establish and govern this multi-account environment.

**Remember:** Control Tower is particularly useful when organisations need a consistent and governed multi-account AWS setup.

---

## 10. AWS Cost Management

Cloud computing uses a pay-as-you-go model, but organisations must monitor usage to avoid unexpected expenditure.

AWS provides several services and tools to manage cloud spending.

### 10.1 AWS Pricing Calculator

AWS Pricing Calculator helps estimate the expected cost of AWS services before deploying them.

Example:

A company plans to launch:
- Two EC2 instances.
- An RDS database.
- An S3 storage bucket.

It can use the Pricing Calculator to estimate the expected monthly expenditure based on selected configurations and assumptions.

### 10.2 AWS Cost Explorer

AWS Cost Explorer helps visualise, analyse and understand AWS spending over time.

It can help answer:
- How much did we spend last month?
- Which service costs the most?
- Which AWS Region has higher expenditure?
- How has our monthly expenditure changed?

### 10.3 AWS Budgets

AWS Budgets allows organisations to create budgets and receive notifications when spending or usage reaches defined thresholds.

Example:

An organisation sets a monthly budget of ₹50,000 (or an equivalent amount in its billing currency).

It configures notifications when spending reaches:
- 80% of the budget.
- 100% of the budget.

AWS Budgets can also track usage, reservation utilisation and other supported measures.

A budget notification does not automatically stop all AWS resources unless additional supported actions or automation are configured.

### 10.4 AWS Cost and Usage Reports

AWS Cost and Usage Reports provide detailed billing and usage information.

They are useful for:
- Detailed cost analysis.
- Financial reporting.
- Cost allocation.
- Chargeback and showback processes.

### 10.5 Cost Optimization Best Practices

- Right-size EC2 instances.
- Delete unused resources.
- Select appropriate S3 storage classes.
- Use Savings Plans or Reserved Instances where appropriate.
- Monitor spending using Cost Explorer.
- Configure AWS Budgets.
- Use tags to allocate costs.
- Review resources regularly.

### Cost Management Tools Comparison

| Tool | Purpose |
|---|---|
| AWS Pricing Calculator | Estimate future AWS costs |
| AWS Cost Explorer | Analyse historical and current cost data |
| AWS Budgets | Set spending or usage thresholds and alerts |
| Cost and Usage Reports | Detailed billing and usage data |

---

## 11. AWS Resource Tagging

Tags are labels assigned to AWS resources.

They help organisations organise, identify and manage cloud resources.

A tag consists of:
- Key.
- Value.

Example:

| Key | Value |
|---|---|
| Department | Finance |
| Environment | Production |
| Project | ECommerce |
| Owner | ITTeam |
| CostCenter | CC101 |

### Benefits of Tagging

- Organising resources.
- Identifying resource ownership.
- Allocating costs.
- Filtering resources.
- Supporting automation.
- Managing multiple environments.

Example:

A company may tag all production resources with:

```text
Environment = Production
```

This helps identify production infrastructure.

---

## 12. Real-World Scenario

Consider a company running an e-commerce application on AWS.

The company needs to monitor performance, track changes, manage servers and control costs.

| Requirement | AWS Service |
|---|---|
| Monitor EC2 CPU utilisation | Amazon CloudWatch |
| Investigate who changed an IAM policy | AWS CloudTrail |
| Check whether S3 buckets meet security rules | AWS Config |
| Apply patches to EC2 instances | AWS Systems Manager |
| Review best-practice recommendations | AWS Trusted Advisor |
| Check AWS service incidents | AWS Health |
| Govern multiple AWS accounts | AWS Control Tower |
| Analyse monthly spending | AWS Cost Explorer |
| Receive budget notifications | AWS Budgets |
| Estimate costs before deployment | AWS Pricing Calculator |

---

## 13. Important Terminology

| Term | Meaning |
|---|---|
| Monitoring | Observing resource and application performance |
| Metric | Numerical measurement collected over time |
| Alarm | Configured condition that triggers an action or notification |
| Dashboard | Visual display of monitoring information |
| Log | Record of system or application activity |
| API Event | Recorded activity involving an API operation |
| Configuration History | Record of changes to resource configurations |
| Compliance Rule | Requirement used to evaluate resource configurations |
| Run Command | Remotely execute commands on managed systems |
| Patch Management | Applying software updates and security patches |
| Landing Zone | Governed foundation for a multi-account cloud environment |
| Guardrail | Control that helps enforce organisational policies |
| Cost Allocation | Assigning expenditure to teams, projects or departments |
| Resource Tag | Key-value label assigned to a resource |

---

## 14. Practice Questions

**Q1. Which AWS service is primarily used to monitor resource performance?**

A. AWS CloudTrail  
B. Amazon CloudWatch  
C. AWS Config  
D. AWS Artifact  

**Q2. An administrator wants to identify who deleted an S3 bucket. Which service should be used?**

A. Amazon CloudWatch  
B. AWS CloudTrail  
C. AWS Trusted Advisor  
D. AWS Systems Manager  

**Q3. Which service helps track AWS resource configuration changes?**

A. AWS Config  
B. Amazon CloudFront  
C. Amazon Redshift  
D. Amazon Route 53  

**Q4. Which service helps execute commands remotely on managed EC2 instances?**

A. AWS Systems Manager  
B. AWS Artifact  
C. AWS Shield  
D. Amazon SNS  

**Q5. Which service provides recommendations based on AWS best practices?**

A. AWS Trusted Advisor  
B. AWS CloudTrail  
C. Amazon S3  
D. AWS Lambda  

**Q6. Which AWS service provides information about service events affecting AWS customers?**

A. AWS Health  
B. AWS Config  
C. Amazon EFS  
D. AWS Backup  

**Q7. Which service helps establish and govern multi-account AWS environments?**

A. AWS Control Tower  
B. Amazon CloudWatch  
C. Amazon SQS  
D. Amazon RDS  

**Q8. Which AWS tool helps estimate the cost of AWS services before deployment?**

A. AWS Cost Explorer  
B. AWS Pricing Calculator  
C. AWS CloudTrail  
D. AWS Systems Manager  

**Q9. Which service helps analyse historical AWS expenditure?**

A. AWS Cost Explorer  
B. Amazon GuardDuty  
C. AWS Config  
D. Amazon Inspector  

**Q10. Which service allows organisations to define spending thresholds and receive notifications?**

A. AWS Budgets  
B. Amazon CloudFront  
C. AWS Shield  
D. Amazon EBS  

**Q11. What is the purpose of resource tagging?**

A. To increase CPU performance.  
B. To organise, identify and allocate resources.  
C. To encrypt all databases automatically.  
D. To create new Availability Zones.  

**Q12. An organisation wants to know whether an EBS volume is encrypted according to its compliance rules. Which service can help evaluate this configuration?**

A. AWS Config  
B. Amazon CloudFront  
C. AWS Cost Explorer  
D. Amazon SNS  

### Answer Key

1. B – Amazon CloudWatch  
2. B – AWS CloudTrail  
3. A – AWS Config  
4. A – AWS Systems Manager  
5. A – AWS Trusted Advisor  
6. A – AWS Health  
7. A – AWS Control Tower  
8. B – AWS Pricing Calculator  
9. A – AWS Cost Explorer  
10. A – AWS Budgets  
11. B – To organise, identify and allocate resources  
12. A – AWS Config  

---

## 15. Quick Revision Checklist

By the end of this module, you should be able to:

- Explain Amazon CloudWatch and its metrics, alarms, dashboards and logs.
- Explain AWS CloudTrail and account activity auditing.
- Describe AWS Config and configuration compliance.
- Differentiate CloudWatch, CloudTrail and AWS Config.
- Explain AWS Systems Manager.
- Describe AWS Trusted Advisor.
- Understand AWS Health Dashboard.
- Explain AWS Control Tower and landing zones.
- Identify the purpose of AWS Pricing Calculator.
- Differentiate Cost Explorer and AWS Budgets.
- Explain resource tagging and cost allocation.

---

## 16. Suggested Practical Demonstrations

The trainer may demonstrate the following using the AWS Management Console:

1. **CloudWatch:** Explore EC2 metrics, dashboards and alarms.
2. **CloudTrail:** Examine recent management events.
3. **AWS Config:** Explore configuration history and compliance dashboards.
4. **Systems Manager:** Explore Session Manager and Run Command.
5. **Trusted Advisor:** Review available recommendation categories.
6. **AWS Health:** Explore service health information.
7. **Cost Explorer:** Examine sample cost and usage charts.
8. **AWS Budgets:** Explore budget creation and notification settings.
9. **Pricing Calculator:** Estimate the cost of a small EC2-based application.

Practical note: Some services and advanced features require configuration, permissions or additional charges. Use a prepared demonstration account and review pricing before enabling them.

---

**End of Module 9**

**Next Module:** AWS Billing, Pricing and Support – AWS Free Tier, On-Demand Pricing, Savings Plans, Reserved Instances, Spot Instances, consolidated billing, AWS Support Plans and billing best practices.
