# AWS Cloud Practitioner Essentials
## Module 1: Introduction to Cloud Computing

**Duration:** 1 Hour  
**Level:** Beginner  
**Topics:** Cloud Computing Fundamentals, Deployment Models, Service Models, Benefits of Cloud Computing and AWS Global Infrastructure

---

## 1. What is Cloud Computing?

Cloud computing is the **on-demand delivery of IT resources over the internet**, typically with pay-as-you-go pricing.

Instead of purchasing and maintaining physical servers, storage devices and networking equipment, organisations can access computing resources from cloud service providers such as:

- Amazon Web Services (AWS)
- Microsoft Azure
- Google Cloud Platform (GCP)

### Understanding Cloud Computing Through an Example

Imagine you want to store photographs, documents and videos.

Traditionally, you would purchase an external hard drive and store your files locally.

Alternatively, you can use an online storage service such as Google Drive. You upload your files over the internet and access them from different devices whenever required.

This is a simple example of cloud-based storage.

Similarly, organisations can use cloud computing to host websites, run applications, store databases and manage their IT infrastructure.

### Three Important Characteristics

| Characteristic | Explanation |
|---|---|
| On-demand | Resources can be requested whenever required. |
| Internet-based access | Resources can be accessed through the internet or supported network connections. |
| Pay-as-you-go | Customers generally pay for the resources they consume. |

### Example: Hosting an E-commerce Website

An e-commerce website typically requires:

- Computing resources to run the website.
- A database to store customer and product information.
- Storage for product images and documents.
- Networking to make the website accessible to customers.

Using AWS, an organisation can provision these resources without purchasing and maintaining its own physical servers.

---

## 2. Traditional IT Infrastructure vs Cloud Computing

Before cloud computing became popular, organisations generally purchased and maintained their own IT infrastructure.

This is commonly referred to as **on-premises infrastructure**.

### Traditional IT Infrastructure

An organisation typically needs to:

- Purchase physical servers and storage devices.
- Install and configure operating systems.
- Set up networking infrastructure.
- Maintain hardware and software.
- Manage power, cooling and physical security.
- Plan infrastructure capacity in advance.

### Cloud Computing

With cloud computing:

- Infrastructure can be provisioned on demand.
- Resources can be increased or decreased.
- Physical infrastructure is maintained by the cloud provider.
- Organisations can avoid large upfront hardware investments.
- Applications can be deployed across geographical locations.

### Comparison

| Traditional IT | Cloud Computing |
|---|---|
| Purchase physical hardware | Provision resources on demand |
| High initial investment | Lower upfront infrastructure investment |
| Capacity planned in advance | Capacity can be adjusted |
| Organisation maintains hardware | Provider maintains underlying physical infrastructure |
| Expansion may take time | Resources can often be provisioned quickly |

### Example: Seasonal Website Traffic

Consider an online shopping website.

During normal days, the website receives approximately 1,000 visitors per day. During a festival sale, traffic increases to 50,000 visitors per day.

In a traditional environment, the organisation may need to purchase enough servers to handle peak traffic. These servers could remain underutilised during normal days.

In a cloud environment, additional resources can be provisioned when demand increases and reduced when demand falls.

### Important Financial Concepts

**CapEx – Capital Expenditure**

Money spent upfront to purchase physical assets such as servers, storage and networking equipment.

**OpEx – Operational Expenditure**

Ongoing operating expenses, such as paying for cloud resources based on consumption.

Cloud computing can help organisations shift some infrastructure spending from upfront capital expenditure towards operational expenditure.

*Note: Cloud computing does not automatically make every workload cheaper. Actual costs depend on resource usage, architecture, pricing and management.*

---

## 3. Cloud Computing Deployment Models

Deployment models describe how cloud infrastructure is made available to organisations.

There are three commonly discussed models.

### 3.1 Public Cloud

A public cloud is operated by a cloud service provider that makes computing resources available to customers.

Examples:

- Amazon Web Services (AWS)
- Microsoft Azure
- Google Cloud Platform (GCP)

**Example:** A company hosts its website using AWS services.

### 3.2 Private Cloud

A private cloud environment is dedicated to a single organisation.

It may be operated by the organisation itself or by a third-party provider.

**Example:** A financial institution operates a dedicated private cloud environment for its internal applications.

### 3.3 Hybrid Cloud

Hybrid cloud combines private infrastructure or a private cloud environment with public cloud services.

**Example:** A bank maintains certain sensitive workloads in its private environment while using AWS for other applications.

### Comparison

| Model | Description |
|---|---|
| Public Cloud | Cloud resources are offered by a provider to multiple customers. |
| Private Cloud | Cloud environment dedicated to one organisation. |
| Hybrid Cloud | Combination of private infrastructure/cloud and public cloud. |

---

## 4. Cloud Computing Service Models

Service models describe the level of IT infrastructure or services managed by the cloud provider.

The three important models are:

1. Infrastructure as a Service (IaaS)
2. Platform as a Service (PaaS)
3. Software as a Service (SaaS)

### 4.1 Infrastructure as a Service (IaaS)

IaaS provides fundamental computing resources such as:

- Virtual machines
- Storage
- Networking
- Computing infrastructure

Customers have greater control over the operating systems, applications and configurations they deploy.

**AWS Example:** Amazon EC2 (Elastic Compute Cloud).

### 4.2 Platform as a Service (PaaS)

PaaS provides a managed platform for developing, deploying and running applications.

The cloud provider manages more of the underlying infrastructure and platform, allowing developers to focus on application development.

**AWS Example:** AWS Elastic Beanstalk.

### 4.3 Software as a Service (SaaS)

SaaS provides complete software applications over the internet.

Users generally access the application through a web browser or client application without managing the underlying infrastructure.

**Examples:**

- Gmail
- Microsoft 365
- Salesforce

### Comparison

| Model | What the customer primarily uses | Example |
|---|---|---|
| IaaS | Computing infrastructure | Amazon EC2 |
| PaaS | Managed application platform | AWS Elastic Beanstalk |
| SaaS | Complete software application | Gmail |

### Easy Way to Remember

- **IaaS:** Rent infrastructure.
- **PaaS:** Use a platform to build and deploy applications.
- **SaaS:** Use ready-made software.

---

## 5. Benefits of Cloud Computing

Cloud computing offers several benefits to organisations.

### 5.1 Trade Upfront Expense for Variable Expense

Organisations do not necessarily need to invest heavily in physical infrastructure before starting a project.

They can provision resources and pay according to usage.

**Example:** A startup can begin with a small cloud environment and expand as its business grows.

### 5.2 Benefit from Massive Economies of Scale

Cloud providers operate infrastructure at a very large scale.

This can help them achieve operational efficiencies and offer competitive pricing.

### 5.3 Stop Guessing Capacity

Organisations do not have to predict their infrastructure requirements months in advance.

They can adjust resources based on actual demand.

### 5.4 Increase Speed and Agility

Instead of waiting for hardware procurement and installation, organisations can provision computing resources quickly.

### 5.5 Stop Spending Money on Running and Maintaining Data Centres

The cloud provider manages the physical data centres, power, cooling and underlying hardware.

Customers still need to manage their cloud configurations, applications and responsibilities.

### 5.6 Go Global in Minutes

Organisations can deploy applications across multiple geographical regions without building their own data centres around the world.

---

## 6. Scalability vs Elasticity

These are two important cloud computing concepts.

### Scalability

Scalability is the ability to increase or decrease computing capacity to handle changing workloads.

**Example:** Increasing the number of servers to support a growing website.

### Elasticity

Elasticity is the ability to automatically or dynamically adjust computing resources according to changing demand.

**Example:** Automatically adding servers when website traffic increases and releasing resources when traffic decreases.

### Difference

| Scalability | Elasticity |
|---|---|
| Focuses on increasing or decreasing capacity. | Focuses on dynamically adjusting capacity as demand changes. |
| May involve planned changes. | Often involves automatic adjustments. |
| Supports growth and changing workloads. | Helps respond to fluctuating workloads. |

**Remember:** Scalability helps an application grow; elasticity helps it adapt to changing demand.

---

## 7. Introduction to AWS Global Infrastructure

Amazon Web Services (AWS) operates a global cloud infrastructure that enables customers to deploy applications and services across different geographical locations.

Three important components of AWS Global Infrastructure are:

1. AWS Regions
2. Availability Zones
3. Edge Locations

### 7.1 AWS Regions

An AWS Region is a separate geographical area where AWS has infrastructure.

Examples include:

- US East (N. Virginia)
- Europe (Ireland)
- Asia Pacific (Mumbai)
- Asia Pacific (Singapore)

Organisations choose Regions based on factors such as:

- Location of customers.
- Application latency requirements.
- Data residency and compliance requirements.
- Availability of required AWS services.
- Cost.

**Example:** An organisation with customers primarily in India might consider deploying its application in the Mumbai Region.

Not every AWS service is available in every Region.

### 7.2 Availability Zones (AZs)

An Availability Zone is an isolated infrastructure location within an AWS Region.

An Availability Zone consists of one or more discrete data centres with redundant power, networking and connectivity.

Availability Zones are designed to be isolated from failures in other Availability Zones.

**Why are Availability Zones important?**

Consider an application running in only one Availability Zone.

If that Availability Zone experiences a disruption, the application could become unavailable.

If the application is designed to operate across multiple Availability Zones, it can continue functioning even if one Availability Zone experiences a problem.

This supports:

- High availability
- Fault tolerance
- Business continuity

### 7.3 Edge Locations

Edge Locations are infrastructure locations used by AWS services such as Amazon CloudFront to deliver content closer to end users.

**Example:**

Suppose a website is hosted in the AWS Mumbai Region, but a customer accesses it from London.

Amazon CloudFront can cache eligible content at an edge location closer to the customer.

When the customer requests that content, it can be delivered from the nearby cache rather than repeatedly retrieving it from the origin server.

This helps reduce latency and improve content delivery performance.

### AWS Global Infrastructure: Summary

| Component | Meaning | Purpose |
|---|---|---|
| Region | Geographical area containing AWS infrastructure | Deploy applications in different geographical locations |
| Availability Zone | Isolated infrastructure location within a Region | Improve availability and resilience |
| Edge Location | Location used by services such as CloudFront | Deliver content closer to users |

### Example Structure

An AWS Region may contain multiple Availability Zones.

A simplified representation:

```text
AWS Global Infrastructure
│
├── Region: Mumbai
│   ├── Availability Zone A
│   ├── Availability Zone B
│   └── Availability Zone C
│
├── Region: Singapore
│   ├── Availability Zone A
│   └── Availability Zone B
│
└── Edge Locations
    └── Help deliver content closer to users
```

*Note: This is a conceptual illustration, not a complete representation of AWS infrastructure.*

---

## 8. Important Terminology

| Term | Meaning |
|---|---|
| Cloud Computing | On-demand delivery of IT resources over the internet. |
| On-Premises | IT infrastructure maintained at an organisation's own premises or data centre. |
| CapEx | Capital Expenditure; upfront investment in physical assets. |
| OpEx | Operational Expenditure; ongoing operating expenses. |
| IaaS | Infrastructure as a Service. |
| PaaS | Platform as a Service. |
| SaaS | Software as a Service. |
| Scalability | Ability to increase or decrease computing capacity. |
| Elasticity | Ability to dynamically adjust resources based on demand. |
| AWS Region | Separate geographical area containing AWS infrastructure. |
| Availability Zone | Isolated infrastructure location within an AWS Region. |
| Edge Location | Infrastructure location used to deliver content closer to users. |
| Latency | Time taken for data to travel between two points. |
| High Availability | Designing systems to remain operational with minimal downtime. |
| Fault Tolerance | Ability of a system to continue operating despite certain component failures. |

---

## 9. Knowledge Check – Practice Questions

Try answering these questions without referring to the notes.

**Q1. What is cloud computing?**

A. Purchasing physical servers for an office.

B. On-demand delivery of IT resources over the internet.

C. Installing applications on a personal computer.

D. Using only private networks.

**Q2. Which of the following is an example of SaaS?**

A. Amazon EC2

B. Amazon S3

C. Gmail

D. Amazon VPC

**Q3. What does CapEx represent?**

A. Monthly cloud consumption.

B. Upfront investment in physical assets.

C. Internet bandwidth usage.

D. Software subscription charges only.

**Q4. Which deployment model combines private infrastructure with public cloud services?**

A. Public Cloud

B. Private Cloud

C. Hybrid Cloud

D. SaaS

**Q5. Which service model provides virtual computing infrastructure?**

A. IaaS

B. PaaS

C. SaaS

D. None of the above

**Q6. What is elasticity in cloud computing?**

A. Keeping computing resources fixed.

B. Dynamically adjusting resources based on demand.

C. Purchasing additional physical hardware.

D. Storing data on external hard drives.

**Q7. What is an AWS Region?**

A. A single virtual machine.

B. A geographical area containing AWS infrastructure.

C. A content delivery service.

D. A database service.

**Q8. What is the primary purpose of Availability Zones?**

A. To provide email services.

B. To improve application availability and resilience.

C. To reduce software licensing costs.

D. To replace AWS Regions.

**Q9. Which AWS service uses Edge Locations to deliver content closer to users?**

A. Amazon EC2

B. Amazon RDS

C. Amazon CloudFront

D. AWS IAM

**Q10. An online shopping website automatically adds computing resources during a festival sale and reduces them afterwards. Which cloud concept does this demonstrate?**

A. CapEx

B. Elasticity

C. Private Cloud

D. On-Premises Computing

---

## 10. Quick Revision – Key Takeaways

Before moving to the next module, make sure you can explain the following:

1. What cloud computing is and how it works.
2. Differences between traditional IT infrastructure and cloud computing.
3. The meaning of CapEx and OpEx.
4. Public Cloud, Private Cloud and Hybrid Cloud.
5. IaaS, PaaS and SaaS, with examples.
6. Six major benefits of cloud computing.
7. The difference between scalability and elasticity.
8. The difference between AWS Regions, Availability Zones and Edge Locations.
9. Why organisations deploy applications across multiple Availability Zones.
10. How Amazon CloudFront helps deliver content closer to users.

---

**End of Module 1**

**Next Module:** AWS Compute Services – Introduction to Amazon EC2, virtual servers, instance types and scaling.