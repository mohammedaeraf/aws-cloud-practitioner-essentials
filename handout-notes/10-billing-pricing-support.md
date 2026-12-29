
# Module 10: AWS Billing, Pricing and Support

## 1. Introduction to AWS Pricing

One of the major advantages of cloud computing is the ability to pay for the resources you use instead of purchasing expensive physical infrastructure upfront.

AWS follows a flexible, consumption-based pricing approach for many services.

Organisations can:
- Launch resources when required.
- Increase or decrease capacity.
- Pay for actual usage or committed capacity, depending on the pricing model.
- Avoid large upfront infrastructure investments.
- Monitor and optimise cloud expenditure.

### 1.1 Traditional IT vs Cloud Pricing

| Traditional IT | AWS Cloud |
|---|---|
| Purchase physical servers | Launch virtual servers |
| Large upfront investment | Pay for usage or commitments |
| Plan capacity in advance | Scale according to demand |
| Maintain physical infrastructure | AWS manages underlying infrastructure |
| Hardware upgrades can be expensive | Select different resource configurations |

### Example

A company needs a server for a temporary project lasting three months.

In traditional IT, it may need to purchase physical hardware.

On AWS, it can launch an EC2 instance, use it for three months and terminate it when the project is completed.

The actual AWS bill depends on instance type, Region, operating system, usage duration, storage, data transfer and other applicable charges.

---

## 2. AWS Pricing Principles

AWS pricing is generally based on three broad principles.

### 2.1 Pay as You Go

Customers pay for resources and services based on their usage and pricing model.

Example:

An organisation launches an EC2 instance for a short-term workload and pays according to the applicable instance pricing.

### 2.2 Save When You Commit

AWS offers pricing options that can provide discounts in exchange for commitments to a consistent amount of usage over a specified term.

Examples:
- Savings Plans.
- Reserved Instances for eligible services.

### 2.3 Pay Less When You Use More

AWS offers volume-based pricing for certain services.

As usage increases, the effective unit price may decrease according to the service's pricing structure.

Example:

Certain S3 storage tiers offer different pricing based on the amount of data stored.

---

## 3. Amazon EC2 Pricing Models

Amazon EC2 provides different purchasing options to suit different workloads.

The major options include:

1. On-Demand Instances.
2. Reserved Instances.
3. Savings Plans.
4. Spot Instances.
5. Dedicated Hosts and Dedicated Instances.

### 3.1 On-Demand Instances

On-Demand Instances allow customers to pay for compute capacity without making long-term commitments.

**Characteristics:**
- No long-term commitment.
- Flexible usage.
- Suitable for unpredictable workloads.
- Useful for temporary environments.

**Example:**

A developer needs an EC2 instance for testing an application for a few days.

On-Demand pricing is a suitable option because there is no need for a long-term commitment.

### 3.2 Reserved Instances

Reserved Instances provide discounted pricing in exchange for a commitment over a one-year or three-year term for eligible services.

**Characteristics:**
- Long-term commitment.
- Can offer savings compared with On-Demand pricing.
- Suitable for predictable workloads.
- Different payment options may be available.

**Example:**

A company operates a production application that requires a consistent EC2 workload throughout the year.

A suitable Reserved Instance commitment may reduce costs.

**Important:** Reserved Instances are a billing commitment, not necessarily a physical server reservation. Some Reserved Instance types offer capacity reservation features, while others primarily provide pricing benefits.

### 3.3 Savings Plans

Savings Plans provide discounted pricing in exchange for committing to a consistent amount of eligible compute usage, measured in dollars per hour, over a one-year or three-year term.

Common types include:

**Compute Savings Plans**

Offer flexibility across eligible compute usage, including EC2, AWS Lambda and AWS Fargate, subject to plan conditions.

**EC2 Instance Savings Plans**

Provide discounts for eligible EC2 usage within a selected instance family in a Region.

**Example:**

An organisation expects to maintain a consistent level of compute expenditure over the next three years.

It may choose a Savings Plan to reduce costs.

### 3.4 Spot Instances

Spot Instances allow customers to use spare EC2 capacity at discounted prices.

However, AWS can interrupt Spot Instances when it needs the capacity back.

**Characteristics:**
- Can provide significant savings compared with On-Demand pricing.
- Suitable for flexible and fault-tolerant workloads.
- Instances may be interrupted.
- Not ideal for workloads that cannot tolerate interruptions without additional design.

**Example:**

A company runs large data-processing jobs that can pause and resume.

Spot Instances may be a suitable cost-saving option.

### 3.5 Dedicated Hosts

A Dedicated Host is a physical EC2 server dedicated to a single customer.

It can help organisations meet certain licensing, compliance and isolation requirements.

### 3.6 Dedicated Instances

Dedicated Instances run on hardware dedicated to a single customer, subject to AWS placement and tenancy arrangements.

Dedicated Hosts provide more visibility and control over the underlying physical server allocation.

### EC2 Pricing Models – Comparison

| Pricing option | Commitment | Typical use |
|---|---|---|
| On-Demand | No long-term commitment | Unpredictable workloads |
| Reserved Instances | 1 or 3 years | Predictable workloads |
| Savings Plans | 1 or 3 years | Consistent compute usage |
| Spot Instances | No long-term commitment | Interruptible workloads |
| Dedicated Hosts | Host allocation commitment | Licensing and compliance needs |

---

## 4. AWS Free Tier

AWS Free Tier helps customers explore AWS services with limited-cost or no-cost usage benefits, subject to the applicable offer conditions.

It is useful for:
- Learning AWS.
- Practising cloud concepts.
- Testing applications.
- Exploring AWS services.

### 4.1 Types of Free Tier Offers

AWS Free Tier offers have evolved. Depending on account eligibility and the current offer, benefits may include:

- Free usage allowances for selected services.
- Short-term free usage offers.
- Credits for eligible new customers.
- Always-free allowances for selected services.

### 4.2 Important Considerations

- Not every AWS service is free.
- Free usage limits vary by service.
- Some offers have eligibility and time restrictions.
- Usage beyond free allowances may incur charges.
- Resources left running can generate costs.
- Data transfer, storage and related services may have separate charges.

**Best practice:** Check the current AWS Free Tier offer and service pricing before creating resources.

### 4.3 Avoiding Unexpected Charges

For beginners:
- Check billing dashboards regularly.
- Create a budget notification.
- Terminate unused EC2 instances.
- Delete unused storage resources where appropriate.
- Remove unnecessary Elastic IP addresses.
- Check database and NAT Gateway charges.
- Review data transfer and other usage charges.

Remember that stopping an EC2 instance does not necessarily stop all charges associated with it. For example, attached EBS volumes may continue to incur storage charges.

---

## 5. AWS Pricing Calculator

AWS Pricing Calculator helps estimate the cost of AWS services before deployment.

It allows users to select services and configure assumptions to calculate estimated expenditure.

### 5.1 Example

A company wants to host a web application using:

- Two EC2 instances.
- One RDS database.
- 100 GB of S3 storage.
- A load balancer.

The company can use AWS Pricing Calculator to estimate the monthly cost based on selected configurations and assumptions.

### 5.2 Benefits

- Estimate future AWS costs.
- Compare configurations.
- Prepare project budgets.
- Support business proposals.
- Understand pricing components.

**Remember:** Pricing Calculator is used for estimating costs before deployment.

---

## 6. AWS Cost Explorer

AWS Cost Explorer helps analyse AWS expenditure and usage over time.

It provides visual reports and filtering options.

### 6.1 What can Cost Explorer show?

- Monthly AWS expenditure.
- Spending by service.
- Spending by Region.
- Usage trends.
- Cost changes.
- Cost allocation by supported dimensions and tags.

### 6.2 Example

A company notices that its AWS bill has increased significantly.

It uses Cost Explorer to identify that EC2 expenditure increased during the previous month.

The finance team can then investigate the relevant instances and usage.

### 6.3 Benefits

- Understand where money is being spent.
- Identify cost trends.
- Compare monthly spending.
- Investigate unexpected cost increases.
- Support financial planning.

**Remember:** Cost Explorer helps analyse actual AWS spending.

---

## 7. AWS Budgets

AWS Budgets allows organisations to create budgets and monitor spending or usage against defined thresholds.

It can send notifications when spending reaches specified levels.

### 7.1 Example

An organisation sets a monthly AWS budget of $1,000.

It configures notifications at:

- 50% of the budget.
- 80% of the budget.
- 100% of the budget.

When expenditure reaches these levels, notifications can be sent to the configured recipients.

### 7.2 Types of Budgets

AWS Budgets supports different budget types, including:

- Cost Budgets.
- Usage Budgets.
- Reservation-related Budgets.
- Savings Plans-related Budgets.

### 7.3 Benefits

- Monitor expenditure.
- Receive cost notifications.
- Avoid budget overruns.
- Track usage.
- Improve financial control.

**Important:** A budget alert does not automatically stop all resources. Additional supported actions or automation must be configured if resource actions are required.

---

## 8. AWS Billing Dashboard

The AWS Billing and Cost Management console provides access to billing and financial information.

It helps customers review:
- Current charges.
- Previous invoices.
- Payment information.
- Free Tier usage information, where applicable.
- Cost reports.
- Billing preferences.

### Important billing concepts

**AWS Bill**

The amount charged for AWS usage during a billing period.

**Invoice**

A billing document showing charges and other financial details.

**Consolidated Billing**

Allows an organisation to combine billing for multiple AWS accounts through AWS Organizations.

**Cost Allocation Tags**

Tags help identify which projects, departments or business units are responsible for AWS expenditure.

---

## 9. AWS Organizations – Consolidated Billing

AWS Organizations supports centralised billing for multiple AWS accounts.

Instead of receiving separate bills that must be manually combined, an organisation can use consolidated billing through its management account.

### Example

A company maintains four AWS accounts:

- Production.
- Development.
- Testing.
- Finance.

The organisation can consolidate billing so that the management account receives a combined bill.

### Benefits

- Centralised billing.
- Simplified financial management.
- Better visibility into account expenditure.
- Potential eligibility for volume pricing benefits.
- Easier cost allocation across accounts.

**Important:** Consolidated billing does not mean that all account resources become shared. Each AWS account can maintain its own resources and access controls.

---

## 10. AWS Data Transfer Pricing

Data transfer is another important factor in AWS costs.

Charges can depend on:
- Data transfer into AWS.
- Data transfer out of AWS.
- Data transfer between AWS services.
- Data transfer between AWS Regions.
- Data transfer through certain networking services.

### Example

An application stores files in Amazon S3 and serves them to customers globally.

Depending on the architecture and usage, charges may include:
- S3 storage.
- Requests.
- Data transfer.
- CloudFront usage.

**Important:** Data transfer pricing differs by service, Region and traffic path. Do not assume all data transfers are free or charged in the same way.

---

## 11. AWS Support Plans

AWS offers different support options to help customers resolve technical issues and manage their cloud environments.

Support plan names, eligibility and features can change. Always check the current AWS Support Plans page before making a commercial commitment.

### 11.1 Basic Support

Basic Support is included for AWS customers.

It provides access to:
- Customer Service support.
- AWS documentation.
- AWS re:Post.
- AWS Health Dashboard.
- Billing and account support.

It does not provide the same technical case support and response commitments as paid plans.

### 11.2 Developer Support

Developer Support is intended for customers developing and testing workloads on AWS.

It provides technical guidance through AWS support channels, subject to plan conditions.

### 11.3 Business Support+

Business Support+ provides enhanced technical support for customers running production workloads.

It offers additional support capabilities and faster response targets for eligible cases compared with Basic Support.

### 11.4 Enterprise Support

Enterprise Support is designed for organisations with business-critical AWS workloads.

It includes enhanced support capabilities, proactive guidance and access to specialised support resources.

### Support Plans – General Comparison

| Support option | Typical requirement |
|---|---|
| Basic | General AWS usage and account assistance |
| Developer | Development and testing workloads |
| Business Support+ | Production workloads |
| Enterprise Support | Business-critical and large-scale environments |

The precise service features, availability, response targets and pricing differ by plan.

---

## 12. AWS Support and Technical Assistance

AWS support helps customers with:
- Technical troubleshooting.
- Service configuration issues.
- Architecture guidance.
- Production incidents.
- Billing and account-related concerns.

The level of assistance depends on the support plan and issue severity.

### AWS re:Post

AWS re:Post is a community-driven question-and-answer platform where AWS users and experts share knowledge.

It can help learners:
- Ask technical questions.
- Explore solutions.
- Learn from community discussions.
- Find answers to common AWS issues.

---

## 13. Cost Optimization Best Practices

Organisations should regularly review their cloud expenditure.

### 13.1 Right-Sizing

Select resources according to actual workload requirements.

Example:

If an EC2 instance consistently uses very little CPU and memory, the organisation may be able to move to a smaller instance.

### 13.2 Stop or Terminate Unused Resources

Remove resources that are no longer required.

Examples:
- Unused EC2 instances.
- Unnecessary databases.
- Unused load balancers.
- Old test environments.

Remember to check dependent resources such as EBS volumes, snapshots and Elastic IP addresses.

### 13.3 Choose Appropriate Storage Classes

Use appropriate S3 storage classes based on access frequency and retrieval requirements.

Example:

Frequently accessed data can use S3 Standard, while suitable long-term archive data can use S3 Glacier Deep Archive.

### 13.4 Use Savings Plans

For predictable and eligible compute workloads, consider Savings Plans after analysing usage patterns.

### 13.5 Monitor Spending

Use:
- AWS Cost Explorer.
- AWS Budgets.
- Cost and Usage Reports.
- Cost allocation tags.

### 13.6 Automate Resource Management

Non-production environments can be scheduled to stop outside working hours when appropriate.

Example:

Development EC2 instances may be stopped overnight and restarted during office hours.

---

## 14. Real-World Business Scenario

Consider a software company hosting its application on AWS.

It wants to reduce expenditure and improve financial control.

| Requirement | AWS Tool or Service |
|---|---|
| Estimate project costs before deployment | AWS Pricing Calculator |
| Analyse monthly AWS spending | AWS Cost Explorer |
| Receive alerts when spending increases | AWS Budgets |
| Combine bills from multiple accounts | AWS Organizations |
| Identify project-wise expenditure | Cost Allocation Tags |
| Review detailed billing data | Cost and Usage Reports |
| Reduce compute costs for predictable usage | Savings Plans |
| Use spare EC2 capacity at lower prices | Spot Instances |
| Receive technical assistance | AWS Support Plans |

---

## 15. Important Terminology

| Term | Meaning |
|---|---|
| Pay-as-you-go | Pay according to usage or applicable pricing terms |
| On-Demand | Compute pricing without long-term commitment |
| Reserved Instance | Discounted pricing commitment for eligible usage |
| Savings Plan | Discounted eligible compute usage in exchange for commitment |
| Spot Instance | EC2 capacity using spare AWS capacity, subject to interruption |
| Free Tier | Eligible free usage benefits subject to offer conditions |
| Pricing Calculator | Tool to estimate AWS costs |
| Cost Explorer | Tool to analyse AWS expenditure |
| AWS Budgets | Tool to monitor spending and usage against thresholds |
| Consolidated Billing | Combined billing across AWS accounts |
| Cost Allocation Tag | Tag used to identify expenditure ownership |
| Right-Sizing | Matching resource capacity to workload requirements |
| Data Transfer | Movement of data between services, networks or locations |

---

## 16. Practice Questions

**Q1. Which EC2 pricing option is suitable for short-term workloads without a long-term commitment?**

A. Reserved Instances  
B. On-Demand Instances  
C. Dedicated Hosts  
D. Savings Plans  

**Q2. Which pricing option uses spare EC2 capacity at discounted prices but may be interrupted?**

A. On-Demand  
B. Spot Instances  
C. Reserved Instances  
D. Dedicated Hosts  

**Q3. Which option provides discounted pricing in exchange for a consistent compute usage commitment?**

A. Savings Plans  
B. On-Demand  
C. Spot Instances  
D. AWS Budgets  

**Q4. Which AWS tool helps estimate costs before deploying resources?**

A. AWS Cost Explorer  
B. AWS Pricing Calculator  
C. AWS CloudTrail  
D. AWS Config  

**Q5. Which service helps analyse historical AWS expenditure?**

A. AWS Cost Explorer  
B. AWS Shield  
C. AWS WAF  
D. AWS IAM  

**Q6. Which service allows customers to set spending thresholds and receive notifications?**

A. AWS Budgets  
B. Amazon S3  
C. Amazon EBS  
D. AWS Lambda  

**Q7. What is the main benefit of consolidated billing?**

A. Combining billing across multiple AWS accounts  
B. Combining all databases into one  
C. Increasing EC2 CPU performance  
D. Automatically encrypting all resources  

**Q8. Which pricing option is suitable for predictable workloads with eligible long-term compute usage?**

A. Savings Plans  
B. Spot Instances only  
C. On-Demand only  
D. AWS Free Tier only  

**Q9. What is right-sizing?**

A. Increasing all EC2 instance sizes  
B. Matching resource capacity to actual workload requirements  
C. Moving all workloads to S3  
D. Creating additional AWS accounts  

**Q10. Which EC2 purchasing option is suitable when an organisation needs a dedicated physical server?**

A. Dedicated Host  
B. Spot Instance  
C. On-Demand only  
D. S3 Standard  

**Q11. Which support option is included for AWS customers?**

A. Basic Support  
B. Enterprise Support  
C. Developer Support  
D. Business Support+  

**Q12. What happens when an EC2 instance is stopped but its EBS volume is retained?**

A. All associated charges stop automatically.  
B. EBS storage charges may continue.  
C. The EBS volume is automatically deleted.  
D. The AWS account is suspended.

### Answer Key

1. B – On-Demand Instances  
2. B – Spot Instances  
3. A – Savings Plans  
4. B – AWS Pricing Calculator  
5. A – AWS Cost Explorer  
6. A – AWS Budgets  
7. A – Combining billing across multiple AWS accounts  
8. A – Savings Plans  
9. B – Matching resource capacity to actual workload requirements  
10. A – Dedicated Host  
11. A – Basic Support  
12. B – EBS storage charges may continue.

---

## 17. Quick Revision Checklist

By the end of this module, you should be able to:

- Explain AWS pay-as-you-go pricing.
- Differentiate On-Demand, Reserved Instances, Savings Plans and Spot Instances.
- Understand Dedicated Hosts and Dedicated Instances.
- Explain AWS Free Tier and its limitations.
- Describe AWS Pricing Calculator.
- Explain AWS Cost Explorer.
- Describe AWS Budgets.
- Understand consolidated billing.
- Explain data transfer pricing considerations.
- Identify the purpose of AWS Support Plans.
- Explain right-sizing and cost optimization.
- Understand AWS resource tagging for cost allocation.

---

## 18. Suggested Practical Demonstrations

The trainer may demonstrate the following using AWS tools and the Management Console:

1. **AWS Pricing Calculator:** Estimate the cost of a basic web application.
2. **Cost Explorer:** Examine spending by AWS service and month.
3. **AWS Budgets:** Explore budget creation and alert thresholds.
4. **Billing Dashboard:** Review billing information and cost breakdowns.
5. **AWS Free Tier:** Examine current eligible offers and usage conditions.
6. **EC2 Pricing:** Compare On-Demand and other purchasing options.
7. **AWS Support:** Explore available support plans.

Practical note: Use estimated configurations and existing billing information for demonstrations. Do not create paid resources merely to demonstrate pricing options.

---

**End of Module 10**

**Next Module:** AWS Cloud Practitioner Exam Preparation – CLF-C02 exam domains, important service comparisons, scenario-based questions, practice assessment and final revision.
