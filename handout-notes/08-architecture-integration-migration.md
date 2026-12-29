
# Module 8: AWS Architecture, Application Integration and Migration

## 1. Introduction to AWS Architecture

AWS architecture refers to how different AWS services are designed and connected to build an application or IT solution.

A typical cloud application may include:

- Compute services to run applications.
- Storage services to store files.
- Database services to manage information.
- Networking services to connect resources.
- Security services to protect data.
- Monitoring services to track performance.

### Example: E-commerce Application

Imagine an online shopping website hosted on AWS.

| Requirement | AWS Service |
|---|---|
| Run application servers | Amazon EC2 |
| Store product images | Amazon S3 |
| Store customer and order data | Amazon RDS |
| Distribute incoming traffic | Elastic Load Balancing |
| Scale application servers | EC2 Auto Scaling |
| Deliver website content globally | Amazon CloudFront |
| Monitor application performance | Amazon CloudWatch |
| Manage user permissions | AWS IAM |

The services work together to create a complete application architecture.

---

## 2. AWS Well-Architected Framework

The AWS Well-Architected Framework provides guidance for designing and operating workloads on AWS.

It helps organisations evaluate their architectures and improve them over time.

The framework consists of six pillars.

### 2.1 Operational Excellence

Focuses on running and monitoring systems effectively and continuously improving processes.

Examples:
- Monitoring applications.
- Automating deployments.
- Managing operational incidents.
- Improving operational procedures.

### 2.2 Security

Focuses on protecting systems, data and infrastructure.

Examples:
- IAM permissions.
- Encryption.
- Network security.
- Threat detection.
- Security monitoring.

### 2.3 Reliability

Focuses on ensuring that workloads perform their intended functions and recover from failures.

Examples:
- Backups.
- Multi-AZ deployments.
- Disaster recovery.
- Auto Scaling.
- Fault-tolerant architectures.

### 2.4 Performance Efficiency

Focuses on using computing resources efficiently and selecting appropriate technologies.

Examples:
- Choosing the right EC2 instance type.
- Using caching.
- Selecting suitable databases.
- Using CloudFront for content delivery.

### 2.5 Cost Optimization

Focuses on avoiding unnecessary expenditure and using resources efficiently.

Examples:
- Right-sizing EC2 instances.
- Using Savings Plans where appropriate.
- Removing unused resources.
- Monitoring AWS spending.
- Selecting appropriate storage classes.

### 2.6 Sustainability

Focuses on reducing the environmental impact of cloud workloads.

Examples:
- Improving resource utilisation.
- Avoiding overprovisioning.
- Selecting efficient architectures.
- Reducing unnecessary data storage and processing.

### Summary of the Six Pillars

| Pillar | Main focus |
|---|---|
| Operational Excellence | Operate and improve systems |
| Security | Protect systems and data |
| Reliability | Recover from failures |
| Performance Efficiency | Use resources efficiently |
| Cost Optimization | Control cloud spending |
| Sustainability | Reduce environmental impact |

**Remember:** A well-architected application should not focus only on performance. It should balance security, reliability, operational excellence, cost and sustainability.

---

## 3. Elastic Load Balancing (ELB)

Elastic Load Balancing automatically distributes incoming application traffic across multiple targets.

Targets may include:
- EC2 instances.
- Containers.
- IP addresses.
- Other supported resources.

### 3.1 Why is Load Balancing Required?

Imagine an e-commerce website running on a single EC2 instance.

During a promotional sale, thousands of customers visit the website simultaneously.

A single server may struggle to handle the increased traffic.

A load balancer can distribute requests across multiple application servers.

### 3.2 How Load Balancing Works

```text
                Users
                  |
                  v
          Load Balancer
                  |
          -----------------
          |       |       |
          v       v       v
        EC2-1   EC2-2   EC2-3
          |       |       |
          -----------------
                  |
              Database
```

Benefits:
- Distributes incoming traffic.
- Improves application availability.
- Supports horizontal scaling.
- Helps prevent individual servers from becoming overloaded.
- Performs health checks on targets.

### 3.3 Types of Elastic Load Balancers

**1. Application Load Balancer (ALB)**

Works at the application layer (Layer 7).

Commonly used for HTTP and HTTPS traffic.

Features:
- Path-based routing.
- Host-based routing.
- HTTP header-based routing.
- Integration with containers and microservices.

Example:

```text
example.com/products  → Product Service
example.com/orders    → Order Service
example.com/payments  → Payment Service
```

**2. Network Load Balancer (NLB)**

Works at the transport layer (Layer 4).

Suitable for applications requiring high-performance TCP, UDP or TLS traffic handling.

**3. Gateway Load Balancer (GWLB)**

Used to deploy, scale and manage virtual network appliances such as firewalls.

**4. Classic Load Balancer**

An older generation load balancer. It is useful to recognise the name, but new architectures generally favour Application or Network Load Balancers.

### Load Balancer Comparison

| Type | Layer | Typical use |
|---|---|---|
| Application Load Balancer | Layer 7 | HTTP/HTTPS applications |
| Network Load Balancer | Layer 4 | High-performance TCP/UDP traffic |
| Gateway Load Balancer | Network layer | Virtual network appliances |
| Classic Load Balancer | Layer 4/7 | Older applications |

---

## 4. Amazon EC2 Auto Scaling

EC2 Auto Scaling automatically adjusts the number of EC2 instances according to configured requirements and scaling policies.

It helps applications handle changing traffic levels.

### 4.1 Example

An e-commerce website normally needs two EC2 instances.

During a festival sale, traffic increases significantly.

Auto Scaling may increase the number of instances to six.

After traffic decreases, it may reduce the number back to two.

### 4.2 Important Auto Scaling Concepts

**Minimum Capacity:** Minimum number of instances to maintain.

**Desired Capacity:** Target number of instances.

**Maximum Capacity:** Maximum number of instances allowed.

Example:

| Setting | Value |
|---|---:|
| Minimum | 2 |
| Desired | 3 |
| Maximum | 8 |

The Auto Scaling Group aims to maintain the desired capacity, subject to its policies and conditions.

### 4.3 Scaling Types

- Dynamic scaling – Adjusts capacity based on changing demand or metrics.
- Scheduled scaling – Changes capacity at predefined times.
- Predictive scaling – Uses historical patterns to forecast demand and schedule capacity.

### Load Balancing vs Auto Scaling

| Load Balancing | Auto Scaling |
|---|---|
| Distributes incoming traffic | Adjusts the number of instances |
| Helps improve availability | Helps match capacity to demand |
| Works with registered targets | Manages EC2 instance capacity |
| Example: ALB | Example: EC2 Auto Scaling Group |

They are commonly used together.

---

## 5. Amazon CloudFront

Amazon CloudFront is a Content Delivery Network (CDN).

It delivers content to users through a global network of edge locations.

### 5.1 What is a CDN?

A Content Delivery Network stores or caches copies of content closer to users.

This reduces the distance data needs to travel and can improve website performance.

### 5.2 Example

A company hosts its website in an AWS Region in India.

A user in Europe visits the website.

Without a CDN, content may need to travel from India to Europe for every request.

With CloudFront, eligible content can be served from a nearby edge location.

### 5.3 CloudFront Use Cases

- Delivering images.
- Delivering videos.
- Accelerating websites.
- Distributing static files.
- Reducing latency.
- Supporting secure content delivery.

### 5.4 CloudFront and Amazon S3

CloudFront can distribute content stored in an S3 bucket.

Example:

```text
           Website Visitors
                  |
                  v
             CloudFront
                  |
                  v
             Amazon S3
            Static Files
```

CloudFront can also deliver dynamic content from supported application origins.

### 5.5 Benefits

- Faster content delivery.
- Reduced latency.
- Reduced load on origin servers through caching.
- Global distribution.
- Integration with AWS security services.

**Remember:** CloudFront is a CDN, while an Elastic Load Balancer distributes traffic across application targets.

---

## 6. Amazon API Gateway

Amazon API Gateway is a managed service for creating, publishing, securing, monitoring and managing APIs.

### 6.1 What is an API?

API stands for Application Programming Interface.

An API allows different software applications to communicate with each other.

Example:

A mobile banking application needs to retrieve account details from a backend application.

It can send an API request to retrieve the required information.

### 6.2 API Gateway Architecture

```text
       Mobile Application
                |
                v
          API Gateway
                |
                v
           AWS Lambda
                |
                v
           DynamoDB
```

In this example:
- The mobile application sends an API request.
- API Gateway receives and processes the request.
- Lambda executes application logic.
- DynamoDB stores or retrieves information.

### 6.3 Important Features

- API creation and management.
- Authentication and authorisation integrations.
- Request and response handling.
- Traffic management and throttling.
- Monitoring.
- Integration with Lambda and backend services.

### 6.4 API Gateway Use Cases

- Mobile application backends.
- Serverless applications.
- Microservices.
- Third-party integrations.
- Web application APIs.

---

## 7. AWS Application Integration Services

Modern applications often consist of multiple independent services.

These services need to communicate with each other.

AWS provides messaging and event-driven services to simplify application integration.

### 7.1 Amazon SQS – Simple Queue Service

Amazon SQS is a fully managed message queuing service.

It allows applications to communicate asynchronously.

**What is a message queue?**

A message queue temporarily stores messages until a receiving application processes them.

Example:

An e-commerce customer places an order.

Instead of processing everything immediately in one application, the order service sends a message to an SQS queue.

A separate application processes the order.

```text
        Order Application
                |
                v
             SQS Queue
                |
                v
       Order Processing Service
```

Benefits:
- Decouples application components.
- Supports asynchronous processing.
- Helps handle temporary traffic spikes.
- Improves application resilience.

**Important SQS concepts:**

- Standard Queue – High throughput and at-least-once delivery; messages may be delivered more than once and may arrive out of order.
- FIFO Queue – Supports ordering and exactly-once processing features under its documented conditions.

### 7.2 Amazon SNS – Simple Notification Service

Amazon SNS is a managed publish/subscribe messaging service.

It allows messages to be sent to multiple subscribers.

Example:

An order confirmation event occurs.

SNS can distribute notifications to:
- Email subscribers.
- SMS subscribers.
- SQS queues.
- Other supported endpoints.

```text
            SNS Topic
                |
       -------------------
       |        |        |
       v        v        v
     Email     SMS     SQS Queue
```

**Important concept:**

Publishers send messages to an SNS topic, and subscribers receive the messages according to their subscriptions and filters.

### 7.3 Amazon EventBridge

Amazon EventBridge is a serverless event bus service.

It allows applications and AWS services to communicate using events.

Example:

When an EC2 instance changes state, an event can be sent to EventBridge.

A rule can match that event and trigger a target such as:
- AWS Lambda.
- An SQS queue.
- An SNS topic.
- Other supported targets.

### SQS vs SNS vs EventBridge

| Service | Primary purpose | Example |
|---|---|---|
| Amazon SQS | Message queue | Process orders asynchronously |
| Amazon SNS | Publish/subscribe notifications | Send order alerts to multiple subscribers |
| Amazon EventBridge | Event routing | Trigger actions when AWS resources change |

**Remember:**
- SQS = Queue messages.
- SNS = Distribute notifications.
- EventBridge = Route events based on rules.

---

## 8. AWS Migration Overview

Migration refers to moving applications, data and IT workloads from existing infrastructure to another environment, such as AWS.

Organisations migrate to AWS for reasons such as:
- Reducing infrastructure maintenance.
- Improving scalability.
- Increasing agility.
- Improving availability.
- Modernising applications.
- Supporting business growth.

### 8.1 Types of Migration

**1. Data Migration**

Moving databases, files and other information to AWS.

**2. Application Migration**

Moving existing applications to AWS.

**3. Server Migration**

Moving workloads from physical or virtual servers to AWS.

**4. Database Migration**

Moving databases from existing platforms to AWS database services.

---

## 9. The AWS Migration Strategies – 7 Rs

AWS commonly describes seven migration strategies, often called the 7 Rs.

These strategies help organisations decide how to move applications to the cloud.

### 1. Rehost – Lift and Shift

Move an application to AWS with minimal changes.

Example:

Move an existing virtual machine to Amazon EC2.

### 2. Replatform

Make limited changes to improve the application while migrating.

Example:

Move a self-managed database workload to Amazon RDS with limited application changes.

### 3. Refactor / Re-architect

Redesign an application to take advantage of cloud-native services.

Example:

Convert a monolithic application into microservices using containers and serverless services.

### 4. Repurchase

Replace an existing application with a different product, often a SaaS solution.

Example:

Replace a self-hosted CRM application with a cloud-based CRM subscription.

### 5. Retire

Remove applications that are no longer required.

Example:

Decommission an unused legacy application.

### 6. Retain

Keep certain applications in their existing environment.

Example:

A legacy application may remain on-premises because of technical, regulatory or business constraints.

### 7. Relocate

Move infrastructure to AWS without redesigning the underlying application architecture, commonly using supported VMware migration approaches.

### Summary of the 7 Rs

| Strategy | Meaning |
|---|---|
| Rehost | Move with minimal changes |
| Replatform | Make limited improvements |
| Refactor | Redesign for cloud-native benefits |
| Repurchase | Replace with another product |
| Retire | Remove the application |
| Retain | Keep it where it is |
| Relocate | Move infrastructure with minimal architectural changes |

---

## 10. AWS Migration Services

AWS provides services to support different migration activities.

### 10.1 AWS Application Migration Service (MGN)

AWS Application Migration Service helps migrate compatible source servers to AWS with minimal changes.

It is commonly associated with rehosting or lift-and-shift migrations.

### 10.2 AWS Database Migration Service (DMS)

AWS Database Migration Service helps migrate databases to AWS and between supported database platforms.

It can support:
- Homogeneous migrations.
- Heterogeneous migrations.
- Ongoing data replication during migration.

Example:

Migrate an on-premises PostgreSQL database to Amazon RDS.

### 10.3 AWS Migration Hub

AWS Migration Hub provides a central place to track migration progress across supported migration tools and resources.

It helps organisations gain visibility into migration activities.

### 10.4 AWS DataSync

AWS DataSync helps move data between on-premises storage and AWS storage services, as well as between supported AWS storage locations.

Example:

Transfer large amounts of file data from an on-premises file server to Amazon S3 or Amazon EFS.

### Migration Service Summary

| Service | Purpose |
|---|---|
| AWS Application Migration Service | Server migration |
| AWS Database Migration Service | Database migration |
| AWS Migration Hub | Track migration progress |
| AWS DataSync | Transfer files and data |

---

## 11. Real-World Architecture Example

Consider an online shopping application designed for high availability and scalability.

| Requirement | AWS Service |
|---|---|
| Receive incoming web traffic | Application Load Balancer |
| Run application servers | Amazon EC2 |
| Adjust server capacity | EC2 Auto Scaling |
| Deliver static content globally | Amazon CloudFront |
| Expose application APIs | Amazon API Gateway |
| Process orders asynchronously | Amazon SQS |
| Send notifications | Amazon SNS |
| Respond to application events | Amazon EventBridge |
| Store customer data | Amazon RDS |
| Monitor application metrics | Amazon CloudWatch |

This architecture uses multiple services to create an application that can scale and communicate efficiently.

---

## 12. Important Terminology

| Term | Meaning |
|---|---|
| Well-Architected Framework | AWS guidance for designing and operating workloads |
| Load Balancer | Distributes incoming traffic across targets |
| Auto Scaling | Automatically adjusts resource capacity |
| CDN | Content Delivery Network |
| Edge Location | AWS location used to deliver content closer to users |
| API | Interface that allows applications to communicate |
| API Gateway | Managed API creation and management service |
| Message Queue | Stores messages for asynchronous processing |
| Publish/Subscribe | Messaging model where publishers send messages to subscribers |
| Event-Driven Architecture | Architecture where events trigger actions |
| Rehost | Migrate with minimal application changes |
| Replatform | Migrate with limited optimisation |
| Refactor | Redesign an application for cloud-native capabilities |
| Data Migration | Moving data between systems or environments |

---

## 13. Practice Questions

**Q1. How many pillars are in the AWS Well-Architected Framework?**

A. 3  
B. 4  
C. 5  
D. 6  

**Q2. Which pillar focuses on protecting applications and data?**

A. Security  
B. Sustainability  
C. Cost Optimization  
D. Performance Efficiency  

**Q3. Which service distributes incoming application traffic across multiple targets?**

A. Amazon S3  
B. Elastic Load Balancing  
C. AWS CloudTrail  
D. Amazon Redshift  

**Q4. Which load balancer is suitable for HTTP and HTTPS applications requiring path-based routing?**

A. Application Load Balancer  
B. Network Load Balancer  
C. Gateway Load Balancer  
D. Classic Load Balancer  

**Q5. Which AWS service automatically adjusts EC2 instance capacity?**

A. Amazon CloudFront  
B. EC2 Auto Scaling  
C. Amazon Route 53  
D. Amazon EFS  

**Q6. Which AWS service is a Content Delivery Network?**

A. Amazon CloudFront  
B. Amazon RDS  
C. Amazon SQS  
D. AWS IAM  

**Q7. Which service helps create and manage APIs?**

A. Amazon API Gateway  
B. Amazon EBS  
C. AWS Backup  
D. Amazon Redshift  

**Q8. Which service is used for message queuing?**

A. Amazon SNS  
B. Amazon SQS  
C. Amazon CloudFront  
D. Amazon Inspector  

**Q9. Which service uses a publish/subscribe messaging model?**

A. Amazon SNS  
B. Amazon EBS  
C. Amazon RDS  
D. AWS Artifact  

**Q10. Which service routes events using rules?**

A. Amazon EventBridge  
B. Amazon EFS  
C. Amazon Aurora  
D. AWS KMS  

**Q11. What does Rehost mean in cloud migration?**

A. Remove an application.  
B. Move an application with minimal changes.  
C. Redesign an application completely.  
D. Replace an application with SaaS.

**Q12. Which AWS service helps migrate databases?**

A. AWS Database Migration Service  
B. Amazon CloudFront  
C. AWS Shield  
D. Amazon ElastiCache  

**Q13. Which service helps track migration progress centrally?**

A. AWS Migration Hub  
B. Amazon Route 53  
C. AWS WAF  
D. Amazon DynamoDB  

**Q14. Which AWS service helps transfer large amounts of file data?**

A. AWS DataSync  
B. Amazon Inspector  
C. AWS IAM  
D. Amazon Redshift  

### Answer Key

1. D – 6  
2. A – Security  
3. B – Elastic Load Balancing  
4. A – Application Load Balancer  
5. B – EC2 Auto Scaling  
6. A – Amazon CloudFront  
7. A – Amazon API Gateway  
8. B – Amazon SQS  
9. A – Amazon SNS  
10. A – Amazon EventBridge  
11. B – Move an application with minimal changes  
12. A – AWS Database Migration Service  
13. A – AWS Migration Hub  
14. A – AWS DataSync  

---

## 14. Quick Revision Checklist

By the end of this module, you should be able to:

- Explain the AWS Well-Architected Framework and its six pillars.
- Describe Elastic Load Balancing.
- Differentiate Application, Network and Gateway Load Balancers.
- Explain EC2 Auto Scaling.
- Differentiate Load Balancing and Auto Scaling.
- Explain Amazon CloudFront and CDN.
- Describe Amazon API Gateway.
- Differentiate SQS, SNS and EventBridge.
- Explain cloud migration.
- Understand the seven migration strategies.
- Identify the purpose of AWS MGN, DMS, Migration Hub and DataSync.

---

## 15. Suggested Practical Demonstrations

The trainer may demonstrate the following using the AWS Management Console:

1. **Elastic Load Balancing:** Explore load balancer types and target groups.
2. **EC2 Auto Scaling:** Examine Auto Scaling Groups and capacity settings.
3. **CloudFront:** Explore distributions and origins.
4. **API Gateway:** Explore API creation options.
5. **SQS:** Create or inspect a sample queue without sending production messages.
6. **SNS:** Explore topics and subscriptions.
7. **EventBridge:** Examine event buses and rules.
8. **Migration Hub:** Explore migration tracking capabilities.

Practical note: Avoid launching paid resources or configuring public endpoints unless required. Review service pricing and clean up any resources created for demonstrations.

---

**End of Module 8**

**Next Module:** AWS Monitoring, Management and Governance – Amazon CloudWatch, AWS CloudTrail, AWS Config, AWS Systems Manager, AWS Trusted Advisor and AWS Health Dashboard.
