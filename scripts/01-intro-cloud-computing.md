# **Trainer Script: 09:00–10:00 – Introduction to Cloud Computing**

**Course:** AWS Cloud Practitioner Essentials\
**Duration:** 60 minutes\
**Audience:** Beginner / entry-level AWS learner\
**Format:** Instructor-led, interactive, with simple real-world examples.

The objective of this first hour is to help the student understand what cloud computing is, why organisations use it, the different cloud deployment models, and how AWS's global infrastructure works.

Since you have only one student, make this more of a conversation than a lecture. Ask questions, encourage the student to think, and relate concepts to familiar applications such as Gmail, Netflix, online shopping and banking.

## **1. Session breakdown**

| Time        | Topic                             | Duration |
| ----------- | --------------------------------- | -------- |
| 09:00–09:05 | Welcome and introduction          | 5 min    |
| 09:05–09:15 | What is cloud computing?          | 10 min   |
| 09:15–09:25 | Traditional IT vs cloud computing | 10 min   |
| 09:25–09:35 | Cloud computing models            | 10 min   |
| 09:35–09:45 | Benefits of cloud computing       | 10 min   |
| 09:45–09:55 | AWS Global Infrastructure         | 10 min   |
| 09:55–10:00 | Recap and knowledge check         | 5 min    |

## **2. Detailed trainer script**

### **09:00–09:05 | Welcome and introduction**

**What you can say:**

"Good morning! Welcome to today's session on AWS Cloud Practitioner Essentials.

Before we start, let me briefly introduce the objective of this training. By the end of today, you should have a good understanding of cloud computing, the major AWS services, security, pricing, and how AWS can be used by organisations.

We will focus on understanding the concepts rather than memorising service names. I will explain concepts using real-world examples and show you some AWS demonstrations wherever useful.

You don't need to be a programmer or an IT infrastructure expert to understand this course. We will start with the fundamentals."

**Ask the student:**

1. What is your current understanding of cloud computing?
2. Have you used AWS, Azure or Google Cloud before?
3. Have you worked with servers, databases or networking?
4. Are you preparing for the AWS Certified Cloud Practitioner examination?

Trainer tip: Spend a couple of minutes understanding the student's background. Adjust the depth of your explanations accordingly.

### **09:05–09:15 | What is cloud computing?**

**Start with a familiar example.**

"Let's say you want to store 100 GB of photographs and documents. You could buy an external hard drive, connect it to your computer and store everything locally.

But what happens if the hard drive fails? What if you want to access those files from another computer or while travelling?

Instead, you could use Google Drive or another online storage service. You upload your files over the internet and access them whenever you need them.

This is a simple example of using computing resources through the internet."

**Definition to explain:**

Cloud computing is the on-demand delivery of IT resources over the internet, typically with pay-as-you-go pricing.

Break this definition into three parts:

- **On-demand:** You can request resources whenever you need them.
- **Over the internet:** You access resources without having to own the underlying physical infrastructure.
- **Pay-as-you-go:** You generally pay for the resources you consume.

**Explain with another example:**

"Imagine you want to launch an e-commerce website.

You need:

- A server to host your website.
- A database to store customer and product information.
- Storage for product images.
- Networking to allow customers to access your website.

Traditionally, you might purchase physical servers, install them in a data centre, configure networking and maintain the infrastructure.

With cloud computing, you can provision these resources from a cloud provider such as AWS."

[Что такое облачные вычисления. Обзор | Yandex Cloud](https://images.openai.com/static-rsc-4/LCZwASLZCW_bHjkuu9oETwcBsQaH6Wspa1mL1WtjjLeYWvH4AaKEjBwWt1jn94q3SxgmcqMPixw8wDbRLERQGsEYS_7zUcJN5Qe5158xeqAf7zLLQlpCEpoO2PTl2445Lk-0z_R1f4ISYl19pVTgUwa9Ek8QPbeaEB19Z1XBsnU?purpose=inline)

[yandex.cloud](https://yandex.cloud/ru/blog/posts/2022/04/cloud-computing?utm_source=chatgpt.com)

**Ask the student:**

"If you were launching a small website, would you prefer buying and maintaining a physical server or renting computing resources when required? Why?"

Let the student answer before explaining the advantages.

### **09:15–09:25 | Traditional IT vs cloud computing**

Explain that before cloud computing became popular, organisations generally maintained their own IT infrastructure, either in their offices or in dedicated data centres.

**Example: A retail company**

Suppose a retail company expects 1,000 website visitors per day normally, but expects 50,000 visitors during a major sale.

In a traditional environment:

- The company purchases servers based on expected peak demand.
- Those servers may remain underutilised during normal days.
- The company has to maintain hardware, power, cooling and networking.
- Expanding capacity can take days or weeks.

With cloud computing:

- The company can provision additional resources when traffic increases.
- It can scale down when demand decreases.
- It pays for the resources it uses, subject to the pricing model.

[What is Cloud Computing? A Beginner-Friendly Guide! | by Sohamsharma | Mar, 2026 | Medium](https://images.openai.com/static-rsc-4/pleK4N3sDgZRft-se698ur9lNm_yn5P3NiXq95ztAOEkQKTA9BHBRJTMFgdKvQokU_E7jOEmed2HLWlcvLLq2FDpx9FFIszg7W29sxeUPq6O34jI7lFdNk756NIkx6L60L1rzhUab5ysFoIQ7HMnqcG-JHqCKyzDBv89SrbHC6A?purpose=inline)

[medium.com](https://medium.com/%40soham17sharma/what-is-cloud-computing-a-beginner-friendly-guide-5d3de9a1f244?utm_source=chatgpt.com)

**Comparison table to explain:**

| Traditional IT                  | Cloud computing                                    |
| ------------------------------- | -------------------------------------------------- |
| Purchase physical hardware      | Provision resources on demand                      |
| High initial investment         | Lower upfront infrastructure investment            |
| Capacity planned in advance     | Capacity can be adjusted                           |
| Organisation maintains hardware | Cloud provider maintains underlying infrastructure |
| Expansion may take time         | Resources can often be provisioned quickly         |

**Introduce two important terms:**

**CapEx – Capital Expenditure**

Money spent upfront to purchase physical assets such as servers, storage and networking equipment.

**OpEx – Operational Expenditure**

Ongoing operating expenses, such as paying for cloud resources based on consumption.

"Cloud computing can help organisations shift some infrastructure spending from upfront capital expenditure towards operational expenditure."

Be careful to explain that cloud does not automatically make every workload cheaper. Costs depend on resource usage, architecture, pricing and management.

**Ask the student:**

"Suppose a company experiences a sudden increase in website traffic. Which environment would generally allow it to respond more quickly: traditional infrastructure or cloud infrastructure?"

Expected answer: Cloud infrastructure, because resources can generally be provisioned and adjusted more quickly.

### **09:25–09:35 | Cloud computing models**

Explain that cloud computing can be understood through two different classifications:

1. Deployment models – where and how the infrastructure is made available.
2. Cloud service models – what level of IT service the provider manages.

#### **A. Deployment models**

**1. Public Cloud**

"Public cloud services are offered by providers such as AWS, Microsoft Azure and Google Cloud. Customers access resources over the internet or private network connections, and the provider operates the underlying infrastructure."

Example: Hosting a website on AWS.

**2. Private Cloud**

"A private cloud environment is dedicated to a single organisation. It can be operated by the organisation itself or by a third party."

Example: A financial institution operating a dedicated private cloud environment.

**3. Hybrid Cloud**

"Hybrid cloud combines private infrastructure or a private cloud environment with public cloud services."

Example: A bank keeps certain sensitive workloads in its private environment while using AWS for other applications.

[Cloud Computing Fundamentals & Architecture - Wasil Zafar](https://images.openai.com/static-rsc-4/N-zSlTshbNoVfBrXwU2MAxHPNar2mIK3HZPa0CWTmxK9g_N2WPC2fnJWTw-_55upIFNKfCti-HO-aI7QPeesbEE9NsyEBTl4xe1WMwxOwfJ3ONEpaE5rV2d1JP1jR5kUNBc8k2wBzFMDuqf5ScKHW9M5fKJJVHGcEIpYBZmz95s?purpose=inline)

[wasilzafar.com](https://www.wasilzafar.com/pages/series/cloud-computing/cloud-computing-fundamentals-architecture.html?utm_source=chatgpt.com)

#### **B. Cloud service models**

Explain these three models using the analogy of managing a restaurant:

| Model | What it means                                          | Example               |
| ----- | ------------------------------------------------------ | --------------------- |
| IaaS  | Rent basic computing infrastructure                    | Amazon EC2            |
| PaaS  | Use a managed platform to develop and run applications | AWS Elastic Beanstalk |
| SaaS  | Use a complete software application                    | Gmail, Microsoft 365  |

**IaaS – Infrastructure as a Service**

"You rent infrastructure such as virtual machines, storage and networking. You have more control, but also more responsibility for managing the operating system and applications."

**PaaS – Platform as a Service**

"The provider manages more of the underlying infrastructure and platform, allowing developers to focus more on application development and deployment."

**SaaS – Software as a Service**

"You use a complete software application without having to manage the underlying servers, operating system or application platform."

**Ask the student:**

"If you use Gmail to send emails, are you using IaaS, PaaS or SaaS?"

Expected answer: SaaS.

"If you launch a virtual server using Amazon EC2, which model is it closest to?"

Expected answer: IaaS.

### **09:35–09:45 | Benefits of cloud computing**

Introduce the major benefits. These are important concepts for the Cloud Practitioner examination.

**1. Trade upfront expense for variable expense**

"You don't necessarily need to invest heavily in physical infrastructure before starting a project. You can consume resources and pay according to usage."

Example: A startup can begin with a small cloud environment and expand as its business grows.

**2. Benefit from massive economies of scale**

"Cloud providers operate infrastructure at a very large scale. This can help them achieve operational efficiencies and offer competitive pricing."

**3. Stop guessing capacity**

"You don't have to predict exactly how many servers you will need months in advance. You can adjust resources based on actual demand."

**4. Increase speed and agility**

"Instead of waiting for hardware procurement and installation, you can provision resources in minutes."

**5. Stop spending money on running and maintaining data centres**

"The cloud provider manages the physical data centres, power, cooling and underlying hardware. Your organisation still manages its own cloud configuration and responsibilities."

**6. Go global in minutes**

"You can deploy applications in multiple geographical regions without building your own data centres around the world."

[Introduction to Cloud Computing. Introduction | by Dr. Backend | Medium](https://images.openai.com/static-rsc-4/LVMxdOpN97cJ1BiLKcjCOJx2Dc5leOdPt_DOzqE_KGFezDwDQeMzdYkjMx5bNp1ce1xsIZx1u4YXNpbWQ6F8Dog2DZtHuqQ2yYSo_9nFyITZE3IVKtdzmB8kBaVH5CTNbOVNRsoOwke77vrAWMSBTqhUkvWEeeeplXSo4-woqEg?purpose=inline)

[medium.com](https://medium.com/%40drbackend/introduction-to-cloud-computing-626dd72eced5?utm_source=chatgpt.com)

#### **Important concepts: Scalability and Elasticity**

These two terms are often confused.

- **Scalability:** The ability to increase or decrease capacity to handle changing workloads.
- **Elasticity:** The ability to automatically or dynamically adjust resources as demand changes.

Example:

A shopping website experiences increased traffic during a festival sale.

- Increasing server capacity to handle the traffic is scalability.
- Automatically adding resources when traffic increases and releasing them when traffic falls is elasticity.

**Ask the student:**

"What would happen if an organisation purchased enough servers to handle its maximum expected traffic but normally used only 20% of that capacity?"

Expected answer: A significant amount of infrastructure would remain underutilised, resulting in unnecessary costs.

### **09:45–09:55 | AWS Global Infrastructure**

Now introduce Amazon Web Services.

"AWS is one of the world's major cloud service providers. It operates a global infrastructure that allows customers to deploy applications and services across different geographical locations."

Explain the three important terms.

#### **1. AWS Regions**

An AWS Region is a separate geographical area where AWS has infrastructure.

Examples include:

- US East (N. Virginia)
- Europe (Ireland)
- Asia Pacific (Mumbai)
- Asia Pacific (Singapore)

"Suppose your customers are primarily in India. You might choose the Mumbai Region to host your application, depending on latency, service availability, compliance and other requirements."

Important: Not every AWS service is available in every Region.

#### **2. Availability Zones (AZs)**

"Each AWS Region consists of multiple Availability Zones.

An Availability Zone consists of one or more discrete data centres with redundant power, networking and connectivity. Availability Zones are designed to be isolated from failures in other zones while being connected through low-latency networking."

Explain why this matters:

Suppose an application is hosted in only one Availability Zone. If that zone experiences a disruption, the application could become unavailable.

If the application is designed to run across multiple Availability Zones, it can continue operating even if one zone experiences a problem.

This is an important foundation for understanding high availability and fault tolerance.

#### **3. Edge Locations**

"Edge Locations are infrastructure locations used by AWS services such as Amazon CloudFront to deliver content closer to end users."

Example:

Imagine your website is hosted in Mumbai, but a customer accesses it from London.

Without content caching, the customer may need to retrieve content from the origin server in Mumbai.

With CloudFront, eligible content can be cached at an edge location closer to the customer, helping reduce latency.

[Define the AWS Global Architecture | AWS](https://images.openai.com/static-rsc-4/bQmLsYjSkfTRZqXxO-IeHVYSOeq9u1KEIj9g3oM3mQR7D4FMkaXkfhccd1gAHwj2-wAQXEBq_tSuG7rl7uNoO_Rhd7ECnPa7Yk3D4PnspJ0e-tIP9MS3j5fTNOi8I6hF4pun7vJUJ-5bYvzViw2zgHXHCRNGo15zJexdD7kelJk?purpose=inline)

[campus.datacamp.com](https://campus.datacamp.com/courses/aws-concepts/cloud-economics-and-global-infrastructure?ex=7\&utm_source=chatgpt.com)

**Draw this simple diagram on the whiteboard:**

```plaintext

AWS Global Infrastructure
│
├── Region: Mumbai
│   ├── Availability Zone A
│   │   └── Data Centre(s)
│   │
│   ├── Availability Zone B
│   │   └── Data Centre(s)
│   │
│   └── Availability Zone C
│       └── Data Centre(s)
│
├── Region: Singapore
│   ├── Availability Zone A
│   └── Availability Zone B
│
└── Edge Locations
    └── Content delivered closer to users

```

**Ask the student:**

1. What is the difference between a Region and an Availability Zone?
2. Why would an organisation deploy its application across multiple Availability Zones?
3. What is the purpose of an Edge Location?

Expected answers:

- A Region is a geographical area; an Availability Zone is an isolated infrastructure location within a Region.
- To improve availability and resilience.
- To deliver content closer to users and reduce latency.

### **09:55–10:00 | Recap and knowledge check**

Conclude the first hour by saying:

"We have covered the foundations of cloud computing. Before moving to the next topic, let's quickly check your understanding."

## **3. Quick knowledge check**

Ask these questions verbally. Give the student time to answer before revealing the correct answer.

**Student knowledge check**

5 questions

**1. What best describes cloud computing?**

A. Buying physical servers for an office

B. On-demand delivery of IT resources over the internet

C. Installing software on a personal computer

D. Using only private networks

**2. Which of the following is an example of SaaS?**

A. Amazon EC2

B. Amazon S3

C. Gmail

D. Amazon VPC

**3. What does elasticity mean in cloud computing?**

A. Buying additional physical servers

B. Automatically adjusting resources based on demand

C. Keeping resources permanently fixed

D. Moving data between hard drives

**4. What is an AWS Availability Zone?**

A. An entire country

B. A geographical AWS Region

C. An isolated infrastructure location within an AWS Region

D. A content delivery service

**5. Which AWS infrastructure location helps deliver cached content closer to users?**

A. Availability Zone

B. Edge Location

C. IAM User

D. VPC

Submit answers

0 of 5 answered

## **4. Closing statement and transition**

**What you can say:**

"Excellent! We have now understood the fundamentals of cloud computing, the different deployment and service models, the benefits of cloud adoption, and AWS's global infrastructure.

The key takeaway is that cloud computing allows organisations to access IT resources when they need them, scale according to demand and avoid managing all the underlying physical infrastructure themselves.

In our next session, we will explore AWS compute services, starting with Amazon EC2, which allows us to launch virtual servers in the AWS Cloud."

## **5. Trainer preparation checklist**

Before delivering this hour, prepare:

- A simple cloud computing architecture diagram.
- Traditional IT vs cloud comparison.
- IaaS, PaaS and SaaS examples.
- Scalability vs elasticity explanation.
- AWS Regions, Availability Zones and Edge Locations diagram.
- The five-question knowledge check.

**My teaching recommendation:** Don't rush through the AWS Global Infrastructure section. Make sure the student understands Region vs Availability Zone vs Edge Location. These concepts will be useful again when you introduce EC2, S3, VPC, CloudFront and high availability later in the course.

This first hour should establish a strong conceptual foundation rather than attempt to cover too many AWS service names.