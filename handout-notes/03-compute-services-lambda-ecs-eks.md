# AWS Cloud Practitioner Essentials
## Module 3: Exploring AWS Compute Services

**Topics:** Serverless Computing, AWS Lambda, Containers, Docker, Amazon ECS, Amazon EKS, AWS Fargate and Other Compute Services.

---

## 1. Introduction to AWS Compute Services

In the previous module, we learned about Amazon EC2, which provides virtual servers in the AWS Cloud.

However, not every application requires an organisation to manage virtual servers.

AWS provides several compute services that allow organisations to run applications in different ways.

For example:

- Run applications using virtual servers.
- Execute code without managing servers.
- Deploy applications using containers.
- Run and manage containerised applications at scale.
- Deploy applications using managed application platforms.

### Major AWS Compute Services

| Service | Purpose |
|---|---|
| Amazon EC2 | Provides virtual servers. |
| AWS Lambda | Runs code without requiring customers to manage servers. |
| Amazon ECS | Manages and orchestrates containers. |
| Amazon EKS | Managed Kubernetes service. |
| AWS Fargate | Serverless compute engine for containers. |
| AWS Elastic Beanstalk | Simplifies application deployment and management. |
| AWS App Runner | Simplifies building and running containerised web applications and APIs. |
| AWS Batch | Runs batch computing workloads. |

In this module, we will explore the most important concepts behind these services.

---

## 2. What is Serverless Computing?

Serverless computing is a cloud computing model in which the cloud provider manages the underlying server infrastructure.

Developers can focus on writing and deploying code without having to provision and manage servers directly.

**Important:** Serverless does not mean that servers do not exist. Servers are still required to execute applications, but their management is handled by the cloud provider.

### Traditional Server-Based Computing

Suppose you develop an application that processes uploaded images.

Using a traditional server-based approach, you may need to:

- Provision a virtual server.
- Install an operating system.
- Configure the runtime environment.
- Deploy your application.
- Maintain the server.
- Monitor its availability.
- Manage scaling.

### Serverless Computing

With a serverless approach:

- You write the application code.
- You configure the required service and permissions.
- AWS manages the underlying infrastructure.
- The application executes when triggered.
- You generally pay according to usage.

### Benefits of Serverless Computing

1. **No server management:** AWS manages the underlying infrastructure.
2. **Automatic scaling:** Resources adjust according to workload demand.
3. **Pay for usage:** Charges are generally based on execution and resource consumption.
4. **Faster development:** Developers can focus more on application functionality.
5. **High availability:** AWS manages the underlying infrastructure to support service availability.

---

## 3. AWS Lambda

### What is AWS Lambda?

AWS Lambda is a serverless compute service that allows you to run code without provisioning or managing servers.

You upload your code to Lambda and configure an event or trigger that causes the code to execute.

Lambda automatically manages the compute infrastructure required to run your function.

### Understanding Lambda Through an Example

Imagine you operate an e-commerce website.

Whenever a customer uploads a product image, the application needs to generate a thumbnail.

Traditionally, you might run an application server continuously to monitor and process uploaded images.

Using AWS Lambda:

1. A customer uploads an image to Amazon S3.
2. The S3 event triggers a Lambda function.
3. Lambda executes the image-processing code.
4. The processed thumbnail is saved to another S3 location.

The function runs when required rather than requiring you to maintain a dedicated server for this task.

### How AWS Lambda Works

```text
Customer uploads an image
          |
          v
    Amazon S3
          |
          | Event Trigger
          v
     AWS Lambda
          |
          v
 Image Processing Code
          |
          v
  Save Thumbnail to S3
```

### Common Lambda Use Cases

- Processing files uploaded to Amazon S3.
- Processing data in real time.
- Running scheduled tasks.
- Creating backend APIs.
- Automating infrastructure operations.
- Sending notifications.
- Processing application events.

### Important Lambda Terminology

**Lambda Function:** The code that AWS Lambda executes.

**Event:** An occurrence that triggers a Lambda function.

**Trigger:** The mechanism or service that invokes a Lambda function.

**Execution Role:** An IAM role that defines the AWS permissions available to the Lambda function.

### AWS Lambda Pricing

AWS Lambda pricing is generally based on:

- Number of requests.
- Duration of execution.
- Amount of memory allocated and other applicable usage factors.

AWS also provides an eligible Free Tier allowance, subject to its current terms and conditions.

### Important Characteristics of Lambda

- No need to manage servers.
- Event-driven execution.
- Automatic scaling.
- Supports multiple programming languages and runtimes.
- Integrates with several AWS services.
- Suitable for short-running, event-driven workloads.

**Remember:** AWS Lambda is particularly useful when code needs to execute in response to an event.

---

## 4. What are Containers?

A container is a standardised package that includes an application and the dependencies required to run it.

These dependencies may include:

- Application code.
- Runtime.
- Libraries.
- Configuration files.
- Required application components.

Containers help applications run consistently across different environments.

### Understanding Containers Through an Example

Suppose a developer creates a web application using Node.js.

The application works perfectly on the developer's laptop.

However, when deployed to another server, it may fail because:

- A different Node.js version is installed.
- Required libraries are missing.
- Environment variables are different.
- System dependencies are unavailable.

Containers help address these issues by packaging the application and its dependencies together.

### Containers vs Virtual Machines

Both containers and virtual machines allow applications to run in isolated environments, but they work differently.

| Virtual Machines | Containers |
|---|---|
| Virtualise hardware. | Package applications and dependencies in isolated environments. |
| Each VM generally runs its own operating system. | Containers generally share the host operating system kernel. |
| Typically require more resources. | Generally lightweight. |
| Often take longer to start. | Usually start quickly. |
| Suitable for a wide range of server workloads. | Particularly suitable for portable, independently deployable applications. |

### Visual Comparison

**Virtual Machines**

```text
Physical Infrastructure
          |
     Hypervisor
          |
   +------+------+
   |             |
   v             v
  VM 1          VM 2
   |             |
 Guest OS       Guest OS
   |             |
 Application    Application
```

**Containers**

```text
Physical Infrastructure
          |
     Host OS
          |
   Container Runtime
          |
   +------+------+
   |             |
   v             v
Container 1    Container 2
   |             |
Application    Application
Dependencies   Dependencies
```

**Key takeaway:** Containers are generally more lightweight than virtual machines because they share the host operating system kernel.

---

## 5. Introduction to Docker

Docker is a platform and ecosystem used to build, package and run containerised applications.

It helps developers package applications with their dependencies into portable containers.

### Important Docker Concepts

**1. Docker Image**

A Docker image is a read-only template used to create containers.

It contains the application and its required dependencies.

Example: An image containing a Node.js application and its runtime.

**2. Docker Container**

A container is a running instance of a Docker image.

**3. Dockerfile**

A Dockerfile contains instructions used to build a Docker image.

**4. Container Registry**

A container registry stores and distributes container images.

Examples include:

- Docker Hub.
- Amazon Elastic Container Registry (Amazon ECR).

### Simple Docker Workflow

```text
Application Source Code
          |
          v
      Dockerfile
          |
          v
      Docker Image
          |
          v
     Docker Container
          |
          v
    Running Application
```

### Example: Node.js Application

Suppose you have developed a Node.js application.

You can:

1. Write your application code.
2. Create a Dockerfile.
3. Build a Docker image.
4. Run the image as a container.
5. Push the image to a container registry.
6. Deploy the container using a suitable platform.

**Remember:**

- Dockerfile: Instructions.
- Docker Image: Application package.
- Docker Container: Running instance of the image.

---

## 6. Amazon Elastic Container Service (Amazon ECS)

### What is Amazon ECS?

Amazon ECS is a fully managed container orchestration service provided by AWS.

It helps organisations deploy, manage and scale containerised applications.

When an application consists of multiple containers, manually managing each container can become difficult.

Amazon ECS helps manage these containers.

### Why Do We Need Container Orchestration?

Imagine an e-commerce application containing:

- Frontend container.
- Backend API container.
- Payment processing container.
- Notification container.

The organisation needs to:

- Start and stop containers.
- Manage application deployments.
- Monitor container health.
- Scale container workloads.
- Manage networking and resource allocation.

Container orchestration helps automate and manage these activities.

### Important ECS Components

**1. Cluster**

A logical grouping of tasks or services running on ECS infrastructure.

**2. Task Definition**

A blueprint that describes how containers should run.

It specifies information such as:

- Container image.
- CPU and memory requirements.
- Ports.
- Environment variables.
- IAM roles.
- Logging configuration.

**3. Task**

An instance of a task definition running one or more containers.

**4. Service**

An ECS service helps maintain the desired number of running tasks and supports application deployment and integration with load balancing.

### Simplified ECS Architecture

```text
        Amazon ECS Cluster
                |
        +-------+-------+
        |               |
        v               v
      Task 1          Task 2
        |               |
    Container       Container
    Container       Container
```

### Common ECS Use Cases

- Hosting microservices.
- Running containerised web applications.
- Deploying backend APIs.
- Running background processing applications.
- Managing distributed applications.

---

## 7. Amazon Elastic Kubernetes Service (Amazon EKS)

### What is Amazon EKS?

Amazon EKS is a managed Kubernetes service provided by AWS.

It allows organisations to run Kubernetes-based applications on AWS.

### What is Kubernetes?

Kubernetes is an open-source container orchestration platform.

It helps organisations deploy, manage and scale containerised applications.

Kubernetes can manage:

- Container deployment.
- Application scaling.
- Container health.
- Service discovery.
- Workload scheduling.
- Application availability.

### Why Use Amazon EKS?

Organisations already using Kubernetes may prefer Amazon EKS because AWS manages the Kubernetes control plane.

EKS integrates with AWS infrastructure and services.

### Common EKS Use Cases

- Large-scale containerised applications.
- Microservices architectures.
- Organisations already using Kubernetes.
- Applications requiring Kubernetes APIs and ecosystem tools.
- Hybrid and multi-cloud container strategies.

### ECS vs EKS

| Amazon ECS | Amazon EKS |
|---|---|
| AWS container orchestration service. | Managed Kubernetes service. |
| AWS-native orchestration approach. | Uses Kubernetes. |
| Generally simpler for AWS-focused container workloads. | Suitable for organisations adopting Kubernetes. |
| Uses ECS concepts such as clusters, tasks and services. | Uses Kubernetes concepts such as clusters, pods and deployments. |

**Remember:**

- ECS = Amazon's container orchestration service.
- EKS = Amazon's managed Kubernetes service.

---

## 8. AWS Fargate

### What is AWS Fargate?

AWS Fargate is a serverless compute engine for containers.

It allows customers to run containers without managing the underlying servers or EC2 instances.

Fargate works with:

- Amazon ECS.
- Amazon EKS.

### Understanding Fargate Through an Example

Suppose an organisation wants to run a containerised Node.js application.

Using EC2-based container infrastructure, the organisation may need to:

- Provision EC2 instances.
- Maintain the underlying servers.
- Manage capacity.
- Configure container runtime infrastructure.

Using Fargate:

- The organisation defines its container workload.
- It configures the required CPU and memory.
- AWS manages the underlying compute infrastructure.
- The container runs without the customer managing the underlying servers.

### ECS on EC2 vs ECS on Fargate

| ECS on EC2 | ECS on Fargate |
|---|---|
| Customer manages the EC2 infrastructure. | AWS manages the underlying compute infrastructure. |
| Customer manages instance capacity. | No EC2 instance management required. |
| More control over the underlying servers. | Less infrastructure management. |
| Suitable when infrastructure-level control is required. | Suitable when customers want to focus on containers. |

### Benefits of Fargate

- No need to manage EC2 instances.
- Simplified infrastructure management.
- Works with ECS and EKS.
- Supports container-based workloads.
- Customers focus more on applications and containers.

**Remember:** Fargate is not a container orchestration service. It is a compute engine used to run containers.

---

## 9. AWS Elastic Beanstalk

### What is AWS Elastic Beanstalk?

AWS Elastic Beanstalk is a service that makes it easier to deploy and manage applications in the AWS Cloud.

Developers provide their application code, and Elastic Beanstalk helps provision and manage the required environment.

It handles activities such as:

- Application deployment.
- Capacity provisioning.
- Load balancing.
- Auto Scaling.
- Application health monitoring.

### Supported Application Platforms

Elastic Beanstalk supports several application platforms, including:

- Java.
- .NET.
- Node.js.
- Python.
- PHP.
- Ruby.
- Go.
- Docker.

### Example

A developer builds a Node.js application.

Instead of manually configuring EC2 instances, load balancing and Auto Scaling, the developer can deploy the application through Elastic Beanstalk.

Elastic Beanstalk helps manage the underlying environment.

**Important:** Elastic Beanstalk does not eliminate the underlying infrastructure. It simplifies its provisioning and management.

---

## 10. AWS App Runner

AWS App Runner is a fully managed service that makes it easier to build and run containerised web applications and APIs.

Developers can deploy an application from source code or a container image.

AWS App Runner manages much of the infrastructure required to build, deploy, scale and run the application.

### Example

Suppose you have a backend API developed using Node.js.

You can provide the source code or container image to App Runner and deploy the service without manually managing EC2 instances or container orchestration infrastructure.

### Common Use Cases

- Web applications.
- Backend APIs.
- Containerised application services.
- Applications requiring a simplified deployment process.

---

## 11. AWS Batch

AWS Batch is a managed service for running batch computing workloads.

Batch processing involves executing jobs that process data in groups rather than responding to individual user requests.

### Example

A company needs to process one million sales records every night.

Instead of processing each record manually, it can submit a batch job to AWS Batch.

AWS Batch helps manage job scheduling and compute resources required to execute the workload.

### Common Use Cases

- Large-scale data processing.
- Financial calculations.
- Scientific simulations.
- Image and video processing.
- Scheduled data transformation.

---

## 12. Comparing AWS Compute Services

The following table summarises the major compute services discussed in this module.

| Service | Main Purpose | Infrastructure Management |
|---|---|---|
| Amazon EC2 | Virtual servers | Customer manages instances and operating systems. |
| AWS Lambda | Serverless code execution | AWS manages underlying servers. |
| Amazon ECS | Container orchestration | Depends on EC2 or Fargate launch type. |
| Amazon EKS | Kubernetes orchestration | AWS manages the control plane; worker compute can use EC2 or Fargate. |
| AWS Fargate | Serverless container compute | AWS manages underlying compute infrastructure. |
| Elastic Beanstalk | Application deployment and management | AWS helps manage the application environment. |
| AWS App Runner | Managed web applications and APIs | AWS manages much of the deployment infrastructure. |
| AWS Batch | Batch job processing | AWS manages job scheduling and compute provisioning. |

### Which Service Should You Choose?

| Requirement | Suitable Service |
|---|---|
| Run a virtual server with full operating system control | Amazon EC2 |
| Execute code when an event occurs | AWS Lambda |
| Manage Docker containers using AWS-native orchestration | Amazon ECS |
| Run Kubernetes workloads | Amazon EKS |
| Run containers without managing servers | AWS Fargate |
| Deploy an application without manually configuring much of the infrastructure | AWS Elastic Beanstalk |
| Deploy a managed containerised web application or API | AWS App Runner |
| Run large-scale batch processing jobs | AWS Batch |

---

## 13. Practical Real-world Scenarios

### Scenario 1: Image Processing

An e-commerce website allows customers to upload product images.

The company wants to automatically resize images after upload.

**Suitable service:** AWS Lambda.

Reason: Lambda can execute image-processing code when an Amazon S3 upload event occurs.

### Scenario 2: Node.js Application in Containers

A company has developed a Node.js application packaged as a Docker image.

It wants AWS to manage the container orchestration.

**Suitable service:** Amazon ECS.

Reason: ECS manages container deployment, scheduling and scaling.

### Scenario 3: Kubernetes Application

A company already uses Kubernetes and wants to run its workloads on AWS.

**Suitable service:** Amazon EKS.

Reason: EKS provides managed Kubernetes infrastructure.

### Scenario 4: Containers Without Server Management

A company wants to run containers without provisioning or maintaining EC2 instances.

**Suitable service:** AWS Fargate.

Reason: Fargate provides serverless compute for containers.

### Scenario 5: Application Deployment

A developer wants to deploy a web application without manually configuring EC2 instances, load balancing and Auto Scaling.

**Suitable service:** AWS Elastic Beanstalk.

Reason: Elastic Beanstalk simplifies application deployment and environment management.

### Scenario 6: Large-scale Data Processing

A company needs to execute thousands of independent data-processing jobs.

**Suitable service:** AWS Batch.

Reason: AWS Batch manages the scheduling and compute resources required for batch jobs.

---

## 14. Important Terminology

| Term | Meaning |
|---|---|
| Serverless Computing | Running applications without managing the underlying servers. |
| AWS Lambda | Serverless compute service for executing code. |
| Event | An occurrence that can trigger a function or application action. |
| Container | A package containing an application and its dependencies. |
| Docker | Platform and ecosystem for building and running containers. |
| Docker Image | Template used to create containers. |
| Docker Container | Running instance of a container image. |
| Dockerfile | Instructions used to build a Docker image. |
| Container Registry | Repository used to store and distribute container images. |
| Amazon ECR | AWS container image registry. |
| Amazon ECS | AWS container orchestration service. |
| Amazon EKS | AWS managed Kubernetes service. |
| Kubernetes | Open-source container orchestration platform. |
| Amazon Fargate | Serverless compute engine for containers. |
| Elastic Beanstalk | Managed application deployment service. |
| AWS App Runner | Managed service for deploying containerised web applications and APIs. |
| AWS Batch | Managed batch computing service. |

---

## 15. Knowledge Check – Practice Questions

Try answering the following questions without referring to the notes.

**Q1. Which AWS service allows you to run code without managing servers?**

A. Amazon EC2

B. AWS Lambda

C. Amazon EBS

D. Amazon VPC

**Q2. What triggers an AWS Lambda function?**

A. An event or invocation.

B. A physical server upgrade.

C. A manual operating system installation.

D. A database backup only.

**Q3. What is a container?**

A. A physical storage device.

B. A package containing an application and its dependencies.

C. A networking protocol.

D. A database table.

**Q4. What is Docker primarily used for?**

A. Managing AWS billing.

B. Building, packaging and running containerised applications.

C. Creating virtual networks.

D. Managing IAM users.

**Q5. Which AWS service is used for container orchestration using an AWS-native approach?**

A. AWS Lambda

B. Amazon ECS

C. Amazon S3

D. Amazon RDS

**Q6. Which AWS service provides managed Kubernetes?**

A. Amazon ECS

B. Amazon EKS

C. AWS Batch

D. AWS Lambda

**Q7. What is AWS Fargate?**

A. A database service.

B. A container image registry.

C. A serverless compute engine for containers.

D. A virtual private network.

**Q8. Which service simplifies deploying applications without manually managing much of the underlying infrastructure?**

A. AWS Elastic Beanstalk

B. Amazon EBS

C. Amazon VPC

D. AWS IAM

**Q9. Which service is suitable for executing large-scale batch processing jobs?**

A. Amazon CloudFront

B. AWS Batch

C. Amazon Route 53

D. Amazon S3

**Q10. A company wants to run Docker containers without managing EC2 instances. Which option is suitable?**

A. ECS on EC2

B. ECS on Fargate

C. EC2 On-Demand

D. Amazon EBS

**Q11. What is the difference between a Docker image and a container?**

A. They are exactly the same.

B. An image is a template; a container is a running instance of that image.

C. An image is a virtual network.

D. A container is a physical server.

**Q12. A company already uses Kubernetes and wants to run its Kubernetes workloads on AWS. Which service should it consider?**

A. Amazon ECS

B. Amazon EKS

C. AWS Lambda

D. AWS Batch

---

## 16. Quick Revision – Key Takeaways

Before moving to the next module, make sure you can explain:

1. What serverless computing means.
2. Why AWS Lambda is used.
3. How an event can trigger a Lambda function.
4. What containers are and why they are useful.
5. The difference between virtual machines and containers.
6. What Docker, Dockerfile, Docker Image and Docker Container mean.
7. What Amazon ECS does.
8. What Amazon EKS does.
9. The difference between ECS and EKS.
10. What AWS Fargate does.
11. The difference between ECS on EC2 and ECS on Fargate.
12. What AWS Elastic Beanstalk and App Runner are used for.
13. What AWS Batch does.
14. Which compute service is appropriate for different real-world scenarios.

---

**End of Module 3**

**Next Module:** AWS Global Infrastructure and Networking – Amazon VPC, Subnets, Internet Gateways, Security Groups, Network ACLs and Amazon Route 53.