
# Module 7: AWS Security and Compliance

## 1. Introduction to AWS Security

Security is one of the most important aspects of cloud computing.

Organisations moving their applications and data to AWS must ensure that:
- Only authorised users can access resources.
- Sensitive information is protected.
- Applications are protected against attacks.
- Network access is properly controlled.
- Data is encrypted.
- Security incidents can be detected and investigated.
- Regulatory and compliance requirements are followed.

AWS provides multiple security services and features to help customers protect their cloud environments.

## 2. AWS Shared Responsibility Model

The Shared Responsibility Model explains how security responsibilities are divided between AWS and its customers.

AWS is responsible for security **of** the cloud, while customers are responsible for security **in** the cloud.

### 2.1 AWS responsibilities – Security of the Cloud

AWS manages and protects the underlying cloud infrastructure.

Examples:
- Physical data centre security.
- Physical servers and storage infrastructure.
- Networking infrastructure.
- Hardware maintenance.
- Virtualisation infrastructure.
- Environmental controls in AWS facilities.

### 2.2 Customer responsibilities – Security in the Cloud

Customers are responsible for securing what they deploy and configure in AWS.

Examples:
- Managing IAM users and permissions.
- Protecting application data.
- Configuring security groups.
- Applying operating system patches where they manage the OS.
- Configuring encryption.
- Securing application code.
- Managing access to databases.

### 2.3 Shared Responsibility Examples

| Area | AWS responsibility | Customer responsibility |
|---|---|---|
| Physical data centres | Security and maintenance | No direct responsibility |
| Physical servers | Infrastructure management | No direct responsibility |
| IAM | Provides IAM service | Manages users and permissions |
| Data encryption | Provides encryption capabilities | Selects and configures appropriate protection |
| Operating system | Underlying infrastructure | OS patching for customer-managed EC2 |
| Network security | Protects AWS infrastructure | Configures VPCs, security groups and NACLs |

**Important:** Responsibilities vary depending on the AWS service.

For example, with Amazon EC2, the customer manages the guest operating system. With a managed database service such as Amazon RDS, AWS manages more of the underlying database infrastructure and routine administration.

### 2.4 Shared Responsibility Model – Example

Imagine a company hosts a website on an EC2 instance.

AWS is responsible for:
- Physical server security.
- Data centre security.
- Underlying infrastructure.

The customer is responsible for:
- Securing the EC2 operating system.
- Installing security updates.
- Configuring security groups.
- Securing the website.
- Managing user permissions.
- Protecting customer data.

**Remember:** AWS provides secure cloud infrastructure, but customers must configure and use it securely.

---

## 3. AWS Identity and Access Management (IAM)

AWS Identity and Access Management (IAM) is a service that helps securely control access to AWS resources.

It determines:
- Who can access AWS?
- What resources can they access?
- What actions can they perform?

### 3.1 Important IAM Components

**1. IAM Users**

An IAM user represents an identity with long-term credentials, if configured.

Example:

An organisation creates an IAM user for an employee who needs access to the AWS Management Console.

**2. IAM Groups**

An IAM group is a collection of IAM users.

Permissions can be assigned to a group so that its users receive the required access.

Example:

A company creates a Developers group and grants it permissions to access selected development resources.

**3. IAM Roles**

An IAM role is an identity with permissions that can be assumed by trusted users, applications or AWS services.

Example:

An EC2 instance needs permission to read files from an S3 bucket.

Instead of storing AWS access keys on the server, the administrator can attach an IAM role to the EC2 instance.

**4. IAM Policies**

IAM policies define permissions.

Policies are commonly written in JSON.

Example:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::company-documents"
    }
  ]
}
```

This example allows the specified action on the named S3 bucket, subject to other applicable policies and controls.

### 3.2 IAM Policy Elements

| Element | Meaning |
|---|---|
| Version | Policy language version |
| Statement | Defines one or more permission rules |
| Effect | Allow or Deny |
| Action | AWS operation being permitted or denied |
| Resource | AWS resource to which the rule applies |
| Condition | Optional conditions for applying the rule |

### 3.3 Principle of Least Privilege

The Principle of Least Privilege means granting users and applications only the permissions they need to perform their tasks.

Example:

A finance employee who only needs to view billing information should not receive administrator access to the entire AWS environment.

This helps reduce accidental changes and security risks.

### 3.4 Root User vs IAM User

The AWS account root user is the identity created when an AWS account is established.

It has extensive privileges.

Best practices:
- Avoid using the root user for everyday tasks.
- Enable MFA on the root user.
- Use IAM identities or federated access for normal administration.
- Protect root credentials carefully.

### 3.5 IAM Best Practices

- Follow least privilege.
- Enable MFA.
- Avoid sharing credentials.
- Prefer IAM roles and temporary credentials for workloads.
- Review permissions regularly.
- Remove unused credentials and access.
- Use federation or IAM Identity Center where appropriate for workforce access.

---

## 4. Multi-Factor Authentication (MFA)

Multi-Factor Authentication adds another verification step when signing in.

It helps protect accounts even if a password is compromised.

### 4.1 Common authentication factors

- Something you know – Password or PIN.
- Something you have – Security key or authenticator device.
- Something you are – Fingerprint or facial recognition.

### 4.2 Example

A user signs in to AWS using:
1. Username and password.
2. A verification code from an authenticator application.

Both steps are required.

### 4.3 Benefits of MFA

- Reduces the risk of account compromise.
- Protects privileged accounts.
- Adds an additional security layer.
- Helps protect sensitive cloud resources.

**Important:** MFA should be enabled for the AWS account root user and privileged identities.

---

## 5. AWS Organizations

AWS Organizations helps centrally manage multiple AWS accounts.

Instead of managing every account independently, organisations can group accounts and apply central policies.

### 5.1 Key features

- Centralised account management.
- Organisational Units (OUs).
- Service Control Policies (SCPs).
- Consolidated billing.
- Account creation and management.

### 5.2 Organisational Units (OUs)

An OU is a logical grouping of AWS accounts.

Example:

```text
AWS Organization
    |
    |-- Production OU
    |      |-- Production Account
    |
    |-- Development OU
    |      |-- Development Account
    |      |-- Testing Account
    |
    |-- Finance OU
           |-- Finance Account
```

This structure helps organisations manage accounts according to business functions or environments.

### 5.3 Service Control Policies (SCPs)

SCPs define permission guardrails for accounts and organisational units.

They help control the maximum permissions available to identities within member accounts.

**Important:** An SCP does not grant permissions by itself. IAM policies and other applicable permission controls are still required.

Example:

An organisation may use an SCP to prevent member accounts from using certain AWS services or performing selected actions.

---

## 6. AWS Key Management Service (AWS KMS)

AWS Key Management Service helps create and manage cryptographic keys used to protect data.

It integrates with many AWS services, including:
- Amazon S3.
- Amazon EBS.
- Amazon RDS.
- AWS services that support KMS encryption.

### 6.1 Encryption at Rest

Encryption at rest protects stored data.

Example:

A company stores customer documents in S3 and enables server-side encryption.

### 6.2 Encryption in Transit

Encryption in transit protects data while it moves between systems.

Example:

A website uses HTTPS to protect communication between the browser and the web server.

### 6.3 KMS Key Concepts

- Customer managed keys.
- AWS managed keys.
- Key policies.
- Key rotation options.
- Access control for cryptographic operations.

KMS helps manage keys, but customers must configure permissions and encryption options appropriately.

---

## 7. AWS Shield

AWS Shield is a managed Distributed Denial of Service (DDoS) protection service.

A DDoS attack attempts to overwhelm an application or service with excessive traffic from multiple sources.

### 7.1 What is a DDoS Attack?

Imagine an online shopping website normally receives 1,000 requests per minute.

During a DDoS attack, the website receives an enormous volume of malicious requests.

The result may be:
- Slow website performance.
- Service interruptions.
- Legitimate users being unable to access the website.

### 7.2 AWS Shield Tiers

**AWS Shield Standard**

- Included automatically for AWS customers.
- Provides baseline protection against common network and transport layer DDoS attacks.

**AWS Shield Advanced**

- Paid protection with additional detection and mitigation capabilities.
- Provides enhanced visibility and response support for eligible protected resources.
- Includes additional features for organisations with higher protection requirements.

### 7.3 Example

A large e-commerce website experiences a DDoS attack during a major promotional sale.

AWS Shield helps protect supported resources against DDoS attacks.

---

## 8. AWS WAF – Web Application Firewall

AWS WAF helps protect web applications from common web-based attacks.

It allows administrators to define rules that inspect incoming web requests.

### 8.1 Common threats

- SQL Injection.
- Cross-Site Scripting (XSS).
- Malicious request patterns.
- Unwanted bot traffic.
- Suspicious IP addresses.

### 8.2 How AWS WAF Works

AWS WAF evaluates incoming web requests against configured rules.

Depending on the rules, it can:
- Allow requests.
- Block requests.
- Count matching requests.
- Apply CAPTCHA or challenge actions where supported.

### 8.3 Example

An online banking website wants to protect its login page from suspicious requests.

AWS WAF can use managed rule groups and custom rules to help detect and block malicious web traffic.

### 8.4 AWS Shield vs AWS WAF

| Feature | AWS Shield | AWS WAF |
|---|---|---|
| Primary purpose | DDoS protection | Web application request filtering |
| Focus | Availability against DDoS attacks | Protection against web exploits and unwanted traffic |
| Common use | Protecting public-facing resources | Filtering HTTP and HTTPS requests |
| Example | Mitigating a DDoS attack | Blocking SQL injection patterns |

---

## 9. Amazon GuardDuty

Amazon GuardDuty is a threat detection service that continuously analyses supported data sources to identify potentially malicious or suspicious activity.

It uses threat intelligence and machine learning techniques to help identify threats.

### 9.1 What can GuardDuty detect?

Examples include:
- Suspicious API activity.
- Potential credential compromise.
- Unusual network communication.
- Communication with known malicious IP addresses.
- Potentially compromised EC2 instances.
- Suspicious activity involving supported AWS resources.

### 9.2 Example

An IAM access key is used from an unusual location and performs suspicious API operations.

GuardDuty may generate a security finding for investigation.

### 9.3 Important features

- Continuous threat detection.
- Security findings.
- Integration with other AWS security services.
- Support for multiple AWS accounts and Regions through central management options.

**Remember:** GuardDuty detects potential threats. It does not automatically replace all incident response and remediation activities.

---

## 10. AWS Security Hub

AWS Security Hub helps centrally manage and prioritise security findings from supported AWS security services and integrations.

It provides a consolidated view of security posture.

### 10.1 Key capabilities

- Aggregates security findings.
- Helps identify security issues.
- Supports security standards and controls.
- Provides security posture visibility.
- Integrates with services such as GuardDuty and Inspector.

### 10.2 Example

A company uses:
- GuardDuty for threat detection.
- Inspector for vulnerability management.
- Security Hub for consolidated security findings and security posture management.

This gives security teams a more centralised view of potential issues.

---

## 11. Amazon Inspector

Amazon Inspector is a vulnerability management service.

It helps identify software vulnerabilities and unintended network exposure in supported AWS workloads.

Examples:
- Vulnerabilities in EC2 operating system packages.
- Vulnerabilities in supported container images.
- Unintended network exposure of supported resources.

### GuardDuty vs Inspector vs Security Hub

| Service | Main purpose |
|---|---|
| Amazon GuardDuty | Detects potential security threats |
| Amazon Inspector | Identifies vulnerabilities and exposure |
| AWS Security Hub | Consolidates and prioritises security findings |

---

## 12. AWS CloudTrail

AWS CloudTrail records account activity and API events.

It helps organisations understand who performed an action, what action was performed and when it occurred.

### 12.1 Example

An administrator wants to investigate who deleted an S3 bucket.

CloudTrail event history or a configured trail may help identify the API activity associated with the deletion.

### 12.2 Key benefits

- Auditing AWS API activity.
- Investigating security incidents.
- Tracking administrative actions.
- Supporting governance and compliance.
- Recording activity across AWS accounts when configured appropriately.

**Remember:** CloudTrail is primarily for recording and auditing activity, not for directly blocking malicious requests.

---

## 13. AWS Artifact and Compliance

Organisations often need to demonstrate that their cloud environment meets regulatory and industry requirements.

AWS provides compliance-related resources and documentation.

### AWS Artifact

AWS Artifact is a self-service portal for accessing AWS compliance reports and certain agreements.

Examples of available documentation may include:
- SOC reports.
- ISO certifications.
- PCI-related compliance documentation.
- Other AWS compliance materials.

### Understanding Compliance

AWS maintains certifications and undergoes independent assessments for its infrastructure and services.

However, using AWS does not automatically make a customer's application compliant.

Customers must also configure their own workloads, processes and controls according to applicable requirements.

---

## 14. Important AWS Security Services – Summary

| Service | Primary purpose |
|---|---|
| AWS IAM | Identity and access management |
| AWS KMS | Cryptographic key management |
| AWS Organizations | Centralised multi-account management |
| AWS Shield | DDoS protection |
| AWS WAF | Web application firewall |
| Amazon GuardDuty | Threat detection |
| AWS Security Hub | Centralised security findings and posture |
| Amazon Inspector | Vulnerability management |
| AWS CloudTrail | API activity auditing |
| AWS Artifact | Compliance reports and agreements |

---

## 15. Real-World Security Architecture Example

Consider an online banking application hosted on AWS.

| Security requirement | AWS service or feature |
|---|---|
| Manage administrator permissions | AWS IAM |
| Add additional login verification | MFA |
| Protect encryption keys | AWS KMS |
| Protect against DDoS attacks | AWS Shield |
| Filter malicious web requests | AWS WAF |
| Detect suspicious activity | Amazon GuardDuty |
| Identify software vulnerabilities | Amazon Inspector |
| Consolidate security findings | AWS Security Hub |
| Audit AWS API activity | AWS CloudTrail |
| Manage multiple AWS accounts | AWS Organizations |

A secure architecture generally combines multiple controls rather than relying on a single security service.

---

## 16. Practice Questions

**Q1. What does the AWS Shared Responsibility Model explain?**

A. AWS manages every aspect of customer security.  
B. Security responsibilities are divided between AWS and the customer.  
C. Customers manage AWS data centres.  
D. AWS does not provide security services.

**Q2. Which AWS service manages identities and permissions?**

A. AWS IAM  
B. Amazon S3  
C. Amazon Redshift  
D. Amazon CloudFront  

**Q3. What is the Principle of Least Privilege?**

A. Give every user administrator access.  
B. Give users only the permissions they require.  
C. Disable all user accounts.  
D. Share credentials among employees.

**Q4. What is the primary purpose of MFA?**

A. Increase storage capacity.  
B. Add an additional authentication factor.  
C. Improve database performance.  
D. Create backups.

**Q5. Which AWS service helps manage multiple AWS accounts centrally?**

A. AWS Organizations  
B. Amazon EC2  
C. Amazon EFS  
D. Amazon RDS  

**Q6. Which service is designed to help protect against DDoS attacks?**

A. AWS Shield  
B. Amazon Inspector  
C. AWS CloudTrail  
D. AWS Artifact  

**Q7. Which service helps protect web applications against common web exploits?**

A. AWS WAF  
B. Amazon EBS  
C. Amazon Redshift  
D. AWS Backup  

**Q8. Which AWS service detects potential malicious activity and threats?**

A. Amazon GuardDuty  
B. Amazon EFS  
C. Amazon Route 53  
D. Amazon Aurora  

**Q9. Which service records AWS API activity for auditing?**

A. AWS CloudTrail  
B. AWS Shield  
C. Amazon S3 Glacier  
D. Amazon DynamoDB  

**Q10. Which AWS service helps identify vulnerabilities in supported workloads?**

A. Amazon Inspector  
B. AWS Artifact  
C. AWS Organizations  
D. Amazon CloudFront  

**Q11. Which service provides access to AWS compliance reports?**

A. AWS Artifact  
B. AWS IAM  
C. Amazon GuardDuty  
D. AWS WAF  

**Q12. What is the main role of AWS Security Hub?**

A. Host websites.  
B. Consolidate security findings and provide security posture visibility.  
C. Manage database transactions.  
D. Create virtual machines.

### Answer Key

1. B – Security responsibilities are divided between AWS and the customer.
2. A – AWS IAM.
3. B – Give users only the permissions they require.
4. B – Add an additional authentication factor.
5. A – AWS Organizations.
6. A – AWS Shield.
7. A – AWS WAF.
8. A – Amazon GuardDuty.
9. A – AWS CloudTrail.
10. A – Amazon Inspector.
11. A – AWS Artifact.
12. B – Consolidate security findings and provide security posture visibility.

---

## 17. Quick Revision Checklist

By the end of this module, you should be able to:

- Explain the AWS Shared Responsibility Model.
- Differentiate AWS and customer security responsibilities.
- Explain IAM users, groups, roles and policies.
- Understand the Principle of Least Privilege.
- Explain MFA and its importance.
- Describe AWS Organizations and SCPs.
- Understand encryption at rest and in transit.
- Differentiate AWS Shield and AWS WAF.
- Explain the purpose of GuardDuty.
- Differentiate GuardDuty, Inspector and Security Hub.
- Describe CloudTrail and its auditing capabilities.
- Understand AWS Artifact and compliance documentation.

---

## 18. Suggested Practical Demonstrations

The trainer may demonstrate the following using the AWS Management Console:

1. **IAM:** Explore users, groups, roles and permission policies.
2. **MFA:** Show where MFA settings are configured.
3. **AWS Organizations:** Explore the organisation structure and account management.
4. **AWS CloudTrail:** Examine recent management events.
5. **GuardDuty:** Explore the findings dashboard.
6. **Security Hub:** Examine the security posture dashboard.
7. **AWS Artifact:** Explore available compliance documentation.

Practical note: Avoid changing IAM permissions or enabling paid security features in a production account during a classroom demonstration. Use screenshots or a prepared demonstration environment where appropriate.

---

**End of Module 7**

**Next Module:** AWS Architecture, Application Integration and Migration – AWS Well-Architected Framework, Elastic Load Balancing, CloudFront, API Gateway, SQS, SNS, AWS Migration Hub and related services.
