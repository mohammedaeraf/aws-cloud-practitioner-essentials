AWS itself lists AWS Cloud Practitioner Essentials as a **one-day instructor-led classroom course**.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://d1.awsstatic.com\&sz=32)

d1.awsstatic.com+1

The official course includes presentations, demonstrations and assessments. It is a fundamental-level course and does not require students to have prior AWS experience.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://d1.awsstatic.com\&sz=32)

## **1. Recommended one-day training plan**

I would structure the day into six learning blocks.

**AWS Cloud Practitioner Essentials**

1 day

Suggested schedule · Approximately 7 hours of instruction

1. **09:00–10:00 | Introduction to Cloud Computing**
   - What is cloud computing?
   - Traditional IT vs cloud computing
   - IaaS, PaaS and SaaS
   - Public, private and hybrid cloud
   - Benefits of AWS Cloud
   - AWS global infrastructure: Regions, Availability Zones and Edge Locations
2. **10:00–11:00 | Compute Services**
   - Amazon EC2
   - Instance types and pricing
   - Auto Scaling
   - Elastic Load Balancing
   - AWS Lambda
   - Containers: ECS and EKS overview
3. **11:00–11:15 | Tea Break**
4. **11:15–12:15 | Networking, Storage and Databases**
   - Amazon VPC
   - Security Groups and Network ACLs
   - Amazon S3
   - EBS and EFS
   - Amazon RDS and DynamoDB
   - Selecting the appropriate service for different use cases
5. **12:15–13:00 | Security and Compliance**
   - AWS Shared Responsibility Model
   - IAM Users, Groups, Roles and Policies
   - MFA and Least Privilege
   - AWS Organizations
   - AWS security and compliance services
6. **13:00–14:00 | Lunch Break**
7. **14:00–15:00 | Architecture, Migration and Monitoring**
   - AWS Well-Architected Framework
   - Six pillars of Well-Architected
   - Cloud migration concepts
   - AWS Cloud Adoption Framework
   - CloudWatch and CloudTrail
   - AWS Config overview
8. **15:00–15:45 | Billing, Pricing and Support**
   - Pay-as-you-go pricing
   - On-demand, Reserved and Spot pricing
   - AWS Pricing Calculator
   - AWS Cost Explorer
   - AWS Budgets
   - AWS Support plans
9. **15:45–16:00 | Tea Break**
10. **16:00–17:00 | Revision and Knowledge Assessment**
    - Recap of all major topics
    - Important AWS service comparisons
    - Practice questions
    - Discussion of common exam scenarios
    - Q&A and recommended next steps

This is a proposed trainer-led schedule, not a verbatim reproduction of AWS's official timetable.

## **2. What should you demonstrate?**

I recommend using the AWS Management Console for a few short demonstrations rather than attempting extensive practical labs.

[Launching Your First EC2 Web Server on AWS | by Bentsiwa | Jan, 2026 | Medium](https://images.openai.com/static-rsc-4/YRW75yq3GflhJ6j4LinKor2kCtFKCH6L14U3iHUwyRzN9zpgjUCCrp0I7Awo_Q_476xXOmnDPzmOwfic1U1QROJAPafDx5vbGUQcsGi8iITXgBQ3AUF_kptyyHiV3M6EYLyrapYanBGrwwkTZ7Tc23_YQq1Z_jLN70vRMPID4kE?purpose=inline)

**EC2 Console**

Show how to locate EC2, explore instance types and understand the lifecycle of a virtual machine. Avoid launching paid resources unnecessarily.

[How to Create an S3 Bucket in AWS Using Terraform · Mike Vu](https://images.openai.com/static-rsc-4/jZqDUzzQUb10BhmSmtsIq4JkYLqCJFNxVTICjssDZoJFY4UTiPDOR9kbdllzsXxTG9DfBsjEngZcm9zdtQS33Fp8F25T6nuDKr_LqN-p5UG54-qjVyCmOEEZXPRy91IGtmB0XIYNQdbMe0xpjXRAqfw6KklmYkIlFYMYf7ZEo_8?purpose=inline)

**S3 Console**

Demonstrate bucket creation concepts, objects, storage classes and permissions. Avoid uploading sensitive data or enabling public access.

[How to Create an AWS S3 Bucket and an IAM User | Vectorize Docs](https://images.openai.com/static-rsc-4/SJPPyy74ucrEe-uVOgVLWw8mvpD3A722jqX_1rak2sdYZs0seY0H1S7oXm46ll6o94dKLGIoZQgVKPoOatwgV4_U4BFeFWq4wzae6utxW2o17ZLrrmCI3zO_O04LHPYAOjLlxX0-ZxDN_qdZUOBQVZMnlgsD8zR4_Xap5q0M6HI?purpose=inline)

**IAM Console**

Explain users, roles, policies and permissions. Demonstrate the principle of least privilege.

[AWS Builder Center](https://images.openai.com/static-rsc-4/IvCnfwqIuWnjAoliMva-F2UfJ4wgNhX-xdDF7B6ugkKUxjdTgLgOBgtt5yaN03JisYCycidVN3Lg_PiVEAEgTjUAiViwrd_RHEF6zefosltdiX0US4Imk2mBx8Wnpgu6ehH22yvABg65ZpWLSBZ_ChYgnuRzZppomcsr9_ni3jA?purpose=inline)

**AWS Pricing Calculator**

Demonstrate how an organisation estimates the monthly cost of running cloud infrastructure.

For a one-participant batch, you can make these demonstrations interactive by asking the participant to predict what happens when a particular setting or service is selected.

## **3. Align the course with the CLF-C02 exam**

One important consideration: the participant may expect certification preparation, not just an introduction to AWS.

The current CLF-C02 exam has four domains:

| Exam domain                   | Weightage |
| ----------------------------- | --------- |
| Cloud Concepts                | 24%       |
| Security and Compliance       | 30%       |
| Cloud Technology and Services | 34%       |
| Billing, Pricing and Support  | 12%       |

Source: [Official AWS CLF-C02 Exam Guide](https://docs.aws.amazon.com/aws-certification/latest/cloud-practitioner-02/cloud-practitioner-02.html?utm_source=chatgpt.com).

Give particular attention to Security and Core AWS Services, which together account for 64% of scored exam content.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.aws.amazon.com\&sz=32)

AWS Certified Cloud Practitioner



I would prepare around 15–20 practice questions for the final assessment, covering all four domains.

## **4. What should you prepare before the session?**

Use this checklist:

**Preparation checklist**

0/8 completed

Download and review the latest official AWS course outline.

Review the CLF-C02 exam guide and domain weightages.

Prepare a presentation covering the six training blocks.

Prepare simple AWS architecture diagrams.

Prepare EC2, S3 and IAM console demonstrations.

Prepare AWS service comparison tables.

Prepare 15–20 practice questions with explanations.

Prepare a short post-training learning resource list.

Useful official resources:

- [AWS Cloud Practitioner Essentials – Classroom Course Outline](https://d1.awsstatic.com/onedam/marketing-channels/website/aws/en_US/training/approved/pdfs/classroom-training/aws-cloud-practitioner-essentials.pdf?utm_source=chatgpt.com#page=1)
- [AWS Certified Cloud Practitioner – CLF-C02 Exam Guide](https://docs.aws.amazon.com/aws-certification/latest/cloud-practitioner-02/cloud-practitioner-02.html?utm_source=chatgpt.com)
- [AWS Training Blog – Updated Cloud Practitioner Essentials](https://aws.amazon.com/blogs/training-and-certification/new-aws-cloud-practitioner-essentials/?utm_source=chatgpt.com)

## **5. My advice on delivering this course**

There are a few things I would keep in mind:

- Don't go too deep into technical implementation. This is a foundational course, not an AWS Solutions Architect course.
- Use real-world examples to explain services. For example, explain EC2 as a virtual server, S3 as object storage and RDS as a managed relational database.
- Explain the difference between similar services. For example, S3 vs EBS, RDS vs DynamoDB, Security Groups vs NACLs.
- Don't spend too much time writing code or configuring infrastructure.
- Keep checking the participant's understanding through questions and short knowledge checks.
- Make sure the latest CLF-C02 syllabus is covered, even if the client uses an older course outline.

**One important distinction:** AWS's newer 2026 classroom course outline is titled *Cloud Practitioner Essentials: Job-Ready*. It is also a one-day course, but has a different narrative and learning emphasis. Confirm with Koenig which courseware version they expect you to deliver.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://d1.awsstatic.com\&sz=32)

d1.awsstatic.com+1



## **6. My overall recommendation**



Feasible

**Go ahead with the assignment.**



Your AWS architecture and cloud engineering experience gives you the technical depth needed. The key is to adapt that knowledge to a beginner-level audience.

For this one-day engagement, I would aim for:

- 60% concept explanation and real-world examples.
- 20% AWS console demonstrations.
- 20% revision, interaction and assessment.

For a single participant, you also have the advantage of making the session conversational and adapting the pace to their understanding.

I would be happy to help you prepare the actual **trainer presentation, detailed speaking notes, AWS service comparison sheets and final assessment quiz** for this one-day course.