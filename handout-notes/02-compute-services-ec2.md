# AWS Cloud Practitioner Essentials
## Module 2: AWS Compute Services – Amazon EC2

**Topics:** Virtual Servers, EC2 Components, Instance Types, Instance Families and Scaling

---

## 1. Introduction to AWS Compute Services

Compute refers to the processing power required to run applications, websites, software and other workloads.

For example, when a customer visits an e-commerce website, computing resources are required to:

- Display web pages.
- Process customer requests.
- Execute application logic.
- Retrieve information from databases.
- Process payments and orders.

AWS offers several compute services. One of the most important is **Amazon EC2 (Elastic Compute Cloud)**.

### What is Amazon EC2?

Amazon EC2 is an AWS service that provides resizable computing capacity in the form of virtual servers in the cloud.

These virtual servers are called **EC2 instances**.

Instead of purchasing a physical server, an organisation can launch an EC2 instance and use it to run applications.

With EC2, customers can choose:

- Operating system.
- CPU and memory capacity.
- Storage configuration.
- Networking configuration.
- Security settings.
- Instance pricing options.

**Example:** A company can launch an EC2 instance running Linux or Windows Server and host its business website on it.

### Real-world Applications of EC2

Amazon EC2 can be used for:

1. Hosting websites and web applications.
2. Running application servers.
3. Hosting development and testing environments.
4. Running business applications.
5. Processing large datasets.
6. Running database workloads.
7. Hosting gaming and media applications.

---

## 2. Understanding Virtual Servers

A virtual server is a software-based server that behaves like a physical server.

A physical server is a computer with hardware resources such as:

- CPU (processor)
- RAM (memory)
- Storage
- Network interfaces

Virtualisation allows multiple virtual machines to run on physical hardware, with each virtual machine receiving allocated resources.

Amazon EC2 provides virtual servers using AWS infrastructure.

### Physical Server vs Virtual Server

| Physical Server | Virtual Server |
|---|---|
| Requires physical hardware. | Runs as a virtual machine on physical infrastructure. |
| Hardware must be purchased or rented. | Can be provisioned through the cloud. |
| Expansion may require hardware upgrades. | Resources can be changed or additional instances launched. |
| Organisation may manage physical maintenance. | AWS manages the underlying physical infrastructure. |

### Example

Suppose a company needs a server to host its website.

In a traditional environment, the company might purchase a physical server and install an operating system.

Using AWS EC2, the company can launch a virtual server in a selected AWS Region and configure it according to its requirements.

---

## 3. Important Components of an EC2 Instance

When launching an EC2 instance, several configuration options are available.

The following are important components to understand.

### 3.1 Amazon Machine Image (AMI)

An AMI is a template used to launch an EC2 instance.

It contains the information required to configure the instance, including an operating system and potentially preinstalled software.

Examples:

- Amazon Linux
- Ubuntu Server
- Microsoft Windows Server
- Red Hat Enterprise Linux

**Example:** If you want to launch a Linux server, you can select an Amazon Linux AMI.

Think of an AMI as a ready-made blueprint for creating a virtual server.

### 3.2 Instance Type

The instance type determines the hardware configuration allocated to the virtual server.

It defines resources such as:

- Virtual CPU (vCPU)
- Memory (RAM)
- Storage capabilities
- Network performance

Different instance types are designed for different workloads.

### 3.3 Key Pair

A key pair is used to authenticate and securely connect to an EC2 instance.

It consists of:

- Public key: Stored on the instance.
- Private key: Kept securely by the user.

For example, SSH connections to many Linux EC2 instances use a private key for authentication.

Never share your private key with unauthorised people.

### 3.4 Security Group

A Security Group acts as a virtual firewall for an EC2 instance.

It controls inbound and outbound network traffic.

Examples:

| Port | Common Use |
|---|---|
| 22 | SSH (Linux remote access) |
| 80 | HTTP |
| 443 | HTTPS |
| 3389 | RDP (Windows remote access) |

For example, if you want users to access a website hosted on an EC2 instance, you may need to allow HTTP or HTTPS traffic.

Security Groups are stateful: response traffic for allowed connections is automatically permitted.

**Important:** Avoid opening administrative access such as SSH or RDP to the entire internet unless there is a justified need and suitable safeguards.

### 3.5 Storage

An EC2 instance requires storage for its operating system, applications and data.

AWS provides storage options such as:

- Amazon EBS (Elastic Block Store)
- EC2 Instance Store

**Amazon EBS:** Provides persistent block storage volumes that can be attached to EC2 instances.

**Instance Store:** Provides temporary block-level storage physically attached to the host computer. Its data does not persist through certain instance lifecycle events, such as stopping or terminating the instance.

### 3.6 Networking – VPC

An EC2 instance runs inside an Amazon VPC (Virtual Private Cloud).

A VPC is a logically isolated virtual network in AWS.

When launching an EC2 instance, you select networking settings such as:

- VPC
- Subnet
- Security Group
- IP address configuration

These settings determine how the instance communicates with other resources and users.

---

## 4. How to Launch an EC2 Instance – Conceptual Overview

Launching an EC2 instance involves the following general steps:

1. Sign in to the AWS Management Console.
2. Open the Amazon EC2 service.
3. Select the option to launch an instance.
4. Enter an instance name.
5. Select an AMI (operating system).
6. Select an instance type.
7. Configure or select a key pair.
8. Configure networking and Security Groups.
9. Configure storage.
10. Review the configuration and launch the instance.

Once the instance is launched, it transitions through different states before becoming available for use.

### EC2 Instance Lifecycle

Common EC2 instance states include:

| State | Meaning |
|---|---|
| Pending | Instance is being launched. |
| Running | Instance is active and running. |
| Stopping | Instance is being stopped. |
| Stopped | Instance is shut down but retained. |
| Shutting-down | Instance is being terminated. |
| Terminated | Instance has been permanently deleted. |

### Stop vs Terminate

**Stop an instance:**

- Shuts down the virtual server.
- The instance can generally be started again.
- EBS volumes usually remain available.
- Compute instance charges stop while the instance is stopped, but storage and certain other charges may continue.

**Terminate an instance:**

- Permanently deletes the instance.
- It cannot be restarted.
- EBS volumes configured for deletion on termination are deleted.
- Other resources may remain and continue to incur charges.

**Important:** Always check the storage and resource configuration before terminating an instance.

---

## 5. Amazon EC2 Instance Types

One of the key advantages of EC2 is that customers can choose instance configurations according to their application requirements.

Some applications require more CPU power, while others need more memory or storage performance.

AWS groups instance types into different families.

### 5.1 General Purpose Instances

General Purpose instances provide a balance of:

- CPU
- Memory
- Networking

They are suitable for workloads that require a balanced combination of resources.

Common use cases:

- Web servers.
- Application servers.
- Development environments.
- Small and medium databases.
- Code repositories.

Examples of instance families: M and T.

### 5.2 Compute Optimized Instances

Compute Optimized instances are designed for applications that require high CPU performance.

Common use cases:

- Batch processing.
- Media transcoding.
- Scientific modelling.
- High-performance web servers.
- Dedicated gaming servers.

Example instance family: C.

### 5.3 Memory Optimized Instances

Memory Optimized instances are designed for workloads that process large datasets in memory.

Common use cases:

- In-memory databases.
- Data analytics.
- Enterprise applications.
- Real-time data processing.

Example instance families: R and X.

### 5.4 Storage Optimized Instances

Storage Optimized instances are designed for workloads that require high storage performance and fast access to large datasets.

Common use cases:

- High-throughput databases.
- Data processing.
- Distributed file systems.
- Data warehousing workloads.

Example instance families: I and D.

### 5.5 Accelerated Computing Instances

Accelerated Computing instances use hardware accelerators such as GPUs or specialised processors.

Common use cases:

- Machine learning.
- Artificial intelligence.
- Graphics rendering.
- Video processing.
- Scientific computing.

Examples of instance families include G, P, Inf and Trn.

### Instance Family Summary

| Instance Category | Designed For | Example Family |
|---|---|---|
| General Purpose | Balanced workloads | M, T |
| Compute Optimized | High CPU requirements | C |
| Memory Optimized | Large in-memory workloads | R, X |
| Storage Optimized | High storage performance | I, D |
| Accelerated Computing | GPU and specialised acceleration | G, P, Inf, Trn |

**Remember:** Choose an EC2 instance based on the application's resource requirements, not simply by selecting the largest available server.

---

## 6. Understanding EC2 Instance Naming

EC2 instance types have names that indicate their family, generation, processor options and size.

Consider this example:

`m7i.large`

Breakdown:

| Part | Meaning |
|---|---|
| m | General Purpose instance family |
| 7 | Generation |
| i | Intel processor option |
| large | Instance size |

Another example:

`c7g.xlarge`

| Part | Meaning |
|---|---|
| c | Compute Optimized family |
| 7 | Generation |
| g | AWS Graviton processor option |
| xlarge | Instance size |

### Common Instance Family Letters

| Letter | Category |
|---|---|
| T | Burstable performance |
| M | General Purpose |
| C | Compute Optimized |
| R | Memory Optimized |
| I | Storage Optimized |
| G | Graphics intensive |
| P | GPU accelerated |

*Note: AWS introduces new generations and variants over time. Always refer to the current EC2 instance catalogue when selecting a specific instance.*

### Understanding Instance Sizes

An instance family can have different sizes, such as:

- small
- medium
- large
- xlarge
- 2xlarge
- 4xlarge

Larger sizes generally provide more resources, although the exact specifications depend on the instance family and generation.

---

## 7. EC2 Scaling

As an application grows, it may require additional computing resources.

For example, an e-commerce website may receive:

- 1,000 visitors per day normally.
- 10,000 visitors during a promotional campaign.
- 50,000 visitors during a major festival sale.

The infrastructure must be capable of handling these changes in demand.

EC2 supports two important scaling approaches.

### 7.1 Vertical Scaling

Vertical scaling means increasing or decreasing the capacity of an existing EC2 instance.

For example:

A website initially runs on a smaller instance.

As traffic increases, the organisation changes to an instance type with more CPU and memory.

This is also known as scaling up.

**Example:**

```text
Small EC2 Instance
        |
        | Increase capacity
        v
Large EC2 Instance
        |
        | Further increase
        v
Extra Large EC2 Instance
```

Vertical scaling is useful when an application needs more resources on a single server.

### 7.2 Horizontal Scaling

Horizontal scaling means adding or removing EC2 instances to handle workload changes.

Instead of increasing the capacity of one server, multiple servers are used.

**Example:**

```text
          Website Traffic
                 |
                 v
          Load Balancer
                 |
       +---------+---------+
       |         |         |
       v         v         v
     EC2-1     EC2-2     EC2-3
```

Horizontal scaling is useful for distributing traffic across multiple servers and supporting higher availability.

### Vertical vs Horizontal Scaling

| Vertical Scaling | Horizontal Scaling |
|---|---|
| Increases the capacity of an existing server. | Adds more servers. |
| Also called scaling up. | Also called scaling out. |
| Usually involves changing instance size. | Involves increasing the number of instances. |
| Limited by the maximum capacity of an instance. | Can support growth by adding more instances, within service and architecture limits. |
| May require a restart or interruption depending on the change. | Can often add capacity without changing existing instances. |

---

## 8. Amazon EC2 Auto Scaling

Amazon EC2 Auto Scaling helps ensure that the correct number of EC2 instances are available to handle application demand.

It can automatically add or remove instances based on configured scaling policies.

### What is an Auto Scaling Group?

An Auto Scaling Group (ASG) is a collection of EC2 instances managed as a logical group.

You can configure three important values:

**1. Minimum Capacity**

The minimum number of instances that should be maintained.

**2. Desired Capacity**

The number of instances that the Auto Scaling Group should maintain under normal conditions.

**3. Maximum Capacity**

The maximum number of instances the group is allowed to launch.

### Example

Suppose an organisation configures an Auto Scaling Group as follows:

| Configuration | Value |
|---|---:|
| Minimum Capacity | 2 |
| Desired Capacity | 3 |
| Maximum Capacity | 8 |

This means:

- The group should maintain at least 2 instances.
- It initially aims to maintain 3 instances.
- It can scale up to a maximum of 8 instances.

If application traffic increases, scaling policies can launch additional EC2 instances.

When traffic decreases, the group can remove instances while respecting the configured minimum capacity.

### Auto Scaling Process

```text
Normal Traffic
      |
      v
  3 EC2 Instances
      |
      | Traffic increases
      v
  6 EC2 Instances
      |
      | Traffic decreases
      v
  3 EC2 Instances
```

### Benefits of EC2 Auto Scaling

- Automatically adjusts computing capacity.
- Helps maintain application availability.
- Adds instances when demand increases.
- Removes instances when demand decreases.
- Can replace unhealthy instances.
- Helps manage infrastructure capacity and cost.

### Important: Load Balancing vs Auto Scaling

These two concepts are related but perform different functions.

**Elastic Load Balancing (ELB)** distributes incoming application traffic across multiple targets, such as EC2 instances.

**EC2 Auto Scaling** adjusts the number of EC2 instances based on configured policies and requirements.

For example:

- Load Balancer distributes incoming website traffic.
- Auto Scaling adds more EC2 instances when demand increases.

Together, they can help build scalable and highly available applications.

---

## 9. EC2 Pricing and Purchasing Options

Amazon EC2 provides different purchasing options depending on workload requirements and cost considerations.

### 9.1 On-Demand Instances

You pay for computing capacity without making a long-term commitment.

Suitable for:

- Short-term workloads.
- Development and testing.
- Unpredictable workloads.
- Applications requiring flexibility.

### 9.2 Reserved Instances

Reserved Instances provide discounted pricing in exchange for a commitment to a specific instance configuration over a term, generally one or three years.

Suitable for:

- Predictable workloads.
- Applications requiring consistent long-term capacity.

**Important:** Reserved Instances are primarily a pricing commitment and are not the same thing as reserving physical capacity.

### 9.3 Savings Plans

Savings Plans offer discounted compute pricing in exchange for committing to a consistent amount of eligible compute usage, measured in USD per hour, over a one- or three-year term.

Suitable for:

- Organisations with predictable ongoing compute usage.
- Workloads that need pricing flexibility across eligible compute services.

### 9.4 Spot Instances

Spot Instances allow customers to use unused EC2 capacity at potentially significant discounts.

However, AWS can interrupt Spot Instances when it needs the capacity back.

Suitable for:

- Batch processing.
- Data analysis.
- Fault-tolerant workloads.
- Flexible background processing.

Not suitable for workloads that cannot tolerate interruption unless designed to handle it.

### Pricing Options Summary

| Option | Main Characteristic |
|---|---|
| On-Demand | Pay for usage without a long-term commitment. |
| Reserved Instances | Discount based on a specific configuration commitment. |
| Savings Plans | Discount based on a committed amount of compute usage. |
| Spot Instances | Use spare AWS capacity at discounted rates, with interruption risk. |

---

## 10. Practical Example: Hosting an E-commerce Website on EC2

Consider a company launching an e-commerce website.

Its architecture could include:

1. EC2 instances to host the web application.
2. An Elastic Load Balancer to distribute incoming traffic.
3. An Auto Scaling Group to add or remove EC2 instances.
4. Amazon EBS for block storage attached to EC2 instances.
5. Amazon RDS for managing the relational database.

### How It Works

**Normal traffic:**

The website runs on a small number of EC2 instances.

**Increased traffic:**

The load balancer distributes incoming requests across available instances. Auto Scaling launches additional instances when scaling conditions are met.

**Reduced traffic:**

Auto Scaling can remove unnecessary instances, subject to configured limits.

This architecture helps the organisation respond to changes in website traffic.

---

## 11. Important Terminology

| Term | Meaning |
|---|---|
| Amazon EC2 | AWS service providing virtual computing servers. |
| EC2 Instance | A virtual server running in AWS. |
| AMI | Template used to launch an EC2 instance. |
| Instance Type | Configuration of CPU, memory, storage and networking resources. |
| vCPU | Virtual Central Processing Unit. |
| RAM | Random Access Memory. |
| Key Pair | Public/private key combination used for secure authentication. |
| Security Group | Virtual firewall controlling instance traffic. |
| Amazon EBS | Persistent block storage service for EC2. |
| Amazon VPC | Logically isolated virtual network in AWS. |
| Vertical Scaling | Increasing or decreasing the capacity of an existing server. |
| Horizontal Scaling | Adding or removing servers. |
| Auto Scaling Group | Logical group of EC2 instances managed for scaling and availability. |
| Load Balancer | Distributes incoming traffic across multiple targets. |
| On-Demand | EC2 purchasing option without long-term commitment. |
| Spot Instance | EC2 instance using spare AWS capacity at discounted pricing, with interruption risk. |

---

## 12. Knowledge Check – Practice Questions

Try answering these questions without referring to the notes.

**Q1. What is Amazon EC2?**

A. A database service.

B. A virtual server service.

C. A networking firewall.

D. A content delivery service.

**Q2. What is an AMI?**

A. A template used to launch an EC2 instance.

B. A database backup.

C. A network firewall.

D. A pricing calculator.

**Q3. Which EC2 component controls inbound and outbound network traffic?**

A. AMI

B. Key Pair

C. Security Group

D. Instance Type

**Q4. Which instance family is designed for compute-intensive workloads?**

A. M

B. C

C. R

D. I

**Q5. Which instance family is suitable for memory-intensive workloads?**

A. C

B. T

C. R

D. G

**Q6. What is vertical scaling?**

A. Adding more EC2 instances.

B. Increasing the capacity of an existing EC2 instance.

C. Moving an instance to another Region.

D. Creating a new VPC.

**Q7. What is horizontal scaling?**

A. Increasing the CPU of one server.

B. Increasing the RAM of one server.

C. Adding more EC2 instances.

D. Changing the operating system.

**Q8. What does an EC2 Auto Scaling Group do?**

A. Creates database tables.

B. Automatically adjusts the number of EC2 instances according to configured policies.

C. Manages user passwords.

D. Stores application files.

**Q9. Which EC2 purchasing option uses spare AWS capacity and can be interrupted?**

A. On-Demand

B. Reserved Instances

C. Spot Instances

D. Savings Plans

**Q10. What is the primary function of an Elastic Load Balancer?**

A. Store application data.

B. Distribute incoming traffic across multiple targets.

C. Create EC2 instance images.

D. Manage billing.

---

## 13. Quick Revision – Key Takeaways

Before moving to the next module, make sure you can explain:

1. What Amazon EC2 is and why organisations use it.
2. What an EC2 instance represents.
3. The purpose of an AMI.
4. The purpose of instance types.
5. The difference between general purpose, compute optimized, memory optimized and storage optimized instances.
6. What a key pair and Security Group are used for.
7. The difference between stopping and terminating an instance.
8. The difference between vertical and horizontal scaling.
9. How an EC2 Auto Scaling Group works.
10. The difference between Load Balancing and Auto Scaling.
11. The different EC2 purchasing options.

---

**End of Module 2**

**Next Module:** Exploring AWS Compute Services – AWS Lambda, Containers, Amazon ECS, Amazon EKS and other compute options.