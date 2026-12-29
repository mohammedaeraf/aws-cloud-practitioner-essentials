# AWS Cloud Practitioner Essentials
## Module 4: AWS Global Infrastructure and Networking

**Topics:** Amazon VPC, Subnets, Route Tables, Internet Gateway, NAT Gateway, Security Groups, Network ACLs and Amazon Route 53.

---

## 1. Introduction to AWS Networking

Networking allows computers, servers, applications and other devices to communicate with one another.

In a traditional IT environment, organisations use networking equipment such as:

- Routers
- Switches
- Firewalls
- Network cables
- Network interfaces

In AWS, organisations can create and manage virtual networks using AWS networking services.

One of the most important services is **Amazon VPC (Virtual Private Cloud)**.

### What is Amazon VPC?

Amazon VPC allows you to create a logically isolated virtual network within AWS.

You can launch AWS resources, such as EC2 instances, inside your VPC and control how they communicate with:

- Other resources within the VPC.
- The internet.
- Other VPCs.
- On-premises networks.

A VPC gives you control over important networking settings, including:

- IP address ranges.
- Subnets.
- Route tables.
- Network gateways.
- Security Groups.
- Network ACLs.

**Example:**

Suppose a company wants to host an e-commerce application on AWS.

It may create a VPC containing:

- Public subnets for internet-facing resources.
- Private subnets for application servers.
- Private subnets for databases.

This allows the company to organise its infrastructure and control network access.

---

## 2. Understanding IP Addresses and CIDR

Before understanding VPCs and subnets, it is useful to understand IP addresses.

### What is an IP Address?

An IP address is a numerical address used to identify a device or network interface on an IP network.

An IPv4 address consists of four numbers separated by dots.

Example:

`192.168.1.10`

Each number can range from 0 to 255.

### Private and Public IP Addresses

**Private IP Address**

A private IP address is used for communication within private networks.

Private IPv4 address ranges include:

| Range | Address Block |
|---|---|
| 10.0.0.0 – 10.255.255.255 | 10.0.0.0/8 |
| 172.16.0.0 – 172.31.255.255 | 172.16.0.0/12 |
| 192.168.0.0 – 192.168.255.255 | 192.168.0.0/16 |

Private IP addresses are not directly routable over the public internet.

**Public IP Address**

A public IP address is globally routable and can be used for communication over the internet, subject to network routing and security configuration.

An EC2 instance may have a public IPv4 address assigned to enable internet connectivity.

### What is CIDR?

CIDR stands for Classless Inter-Domain Routing.

CIDR notation is used to represent IP address ranges.

Example:

`10.0.0.0/16`

The `/16` indicates that the first 16 bits represent the network portion of the address.

Another example:

`10.0.1.0/24`

A `/24` IPv4 network contains 256 total addresses, including network and broadcast addresses.

In AWS, five IPv4 addresses in each subnet are reserved and unavailable for use by resources.

### Example of a VPC Address Range

Suppose an organisation creates a VPC with the following CIDR block:

`10.0.0.0/16`

It can divide this address range into smaller subnet ranges.

For example:

- Public Subnet: `10.0.1.0/24`
- Private Subnet: `10.0.2.0/24`
- Database Subnet: `10.0.3.0/24`

These subnets are part of the larger VPC address range.

---

## 3. What is a Subnet?

A subnet is a smaller network segment within a VPC.

Subnets help organisations organise resources and control network access.

When creating a subnet, you specify:

- The VPC in which it belongs.
- An IPv4 CIDR block.
- The Availability Zone in which it resides.

### Types of Subnets

AWS commonly uses two types of subnets.

**3.1 Public Subnet**

A public subnet is a subnet whose associated route table has a route to an Internet Gateway.

Resources in a public subnet can communicate with the internet when the required IP addressing, routing and security configuration are in place.

Common uses:

- Public-facing web servers.
- Internet-facing load balancers.
- Bastion hosts, where appropriate.

**3.2 Private Subnet**

A private subnet does not have a direct route to an Internet Gateway.

Resources in private subnets are commonly used for workloads that should not be directly accessible from the internet.

Common uses:

- Application servers.
- Database servers.
- Internal business applications.

### Public vs Private Subnet

| Public Subnet | Private Subnet |
|---|---|
| Has a route to an Internet Gateway. | Does not have a direct route to an Internet Gateway. |
| Can host internet-facing resources. | Commonly hosts internal resources. |
| May contain resources with public IP addresses. | Resources generally use private IP addresses. |
| Requires suitable security controls. | Also requires suitable security controls. |

**Important:** A subnet is not public simply because it contains an EC2 instance with a public IP address. Its route table must provide a route to an Internet Gateway for it to be considered public.

---

## 4. Understanding AWS Availability Zones and Subnets

A VPC is associated with an AWS Region.

Subnets are created within individual Availability Zones.

For example, an organisation may create a VPC in the Mumbai Region and deploy subnets across two Availability Zones.

Example:

```text
AWS Region: Mumbai
        |
        v
     Amazon VPC
        |
   +----+----------------+
   |                     |
   v                     v
Availability Zone A   Availability Zone B
   |                     |
   v                     v
Public Subnet A       Public Subnet B
Private Subnet A      Private Subnet B
Database Subnet A     Database Subnet B
```

### Why Use Multiple Availability Zones?

Deploying resources across multiple Availability Zones can improve:

- High availability.
- Fault tolerance.
- Application resilience.
- Business continuity.

For example, if an application server in one Availability Zone becomes unavailable, another server in a different Availability Zone may continue serving requests.

**Remember:** A subnet belongs to one Availability Zone, but a VPC can span multiple Availability Zones within a Region.

---

## 5. Internet Gateway (IGW)

### What is an Internet Gateway?

An Internet Gateway is a VPC component that enables communication between resources in a VPC and the internet, when the necessary routing, IP addressing and security configuration are in place.

An Internet Gateway is attached to a VPC.

### How Does It Work?

Suppose an EC2 instance is deployed in a public subnet.

For the instance to communicate with the internet, it generally needs:

1. A route to the Internet Gateway.
2. A public IPv4 address or another suitable internet-routable addressing arrangement.
3. Appropriate Security Group and Network ACL rules.

### Example

```text
          Internet
              |
              |
      Internet Gateway
              |
              |
          Amazon VPC
              |
         Public Subnet
              |
           EC2 Instance
```

### Important Points

- An Internet Gateway is attached to a VPC.
- It supports communication between the VPC and the internet.
- It is highly available and horizontally scaled by AWS.
- It does not automatically make every resource in a VPC accessible from the internet.

---

## 6. NAT Gateway

### What is a NAT Gateway?

NAT stands for Network Address Translation.

A NAT Gateway allows resources in a private subnet to initiate connections to external networks, such as the internet, without allowing unsolicited internet connections to those resources.

### Why Do We Need a NAT Gateway?

Consider an application server running in a private subnet.

The server needs to download software updates from the internet.

However, the organisation does not want the server to be directly accessible from the internet.

A NAT Gateway can provide outbound internet connectivity while the server continues to use a private IP address.

### How It Works

```text
             Internet
                 |
                 |
         Internet Gateway
                 |
                 |
             NAT Gateway
                 |
                 |
           Private Subnet
                 |
             EC2 Instance
```

The private instance sends outbound traffic through the NAT Gateway.

The NAT Gateway translates the source address as required and forwards the traffic.

Return traffic for the established connection can flow back to the private instance.

### Important Characteristics

- NAT Gateway is commonly deployed in a public subnet.
- It requires an Elastic IP address for public internet connectivity.
- Private subnet route tables direct internet-bound traffic to the NAT Gateway.
- It allows outbound connectivity but does not allow unsolicited inbound connections from the internet.
- NAT Gateway is a managed AWS service.

### Internet Gateway vs NAT Gateway

| Internet Gateway | NAT Gateway |
|---|---|
| Enables VPC resources to communicate with the internet. | Provides outbound internet access for private subnet resources. |
| Attached to a VPC. | Deployed in a subnet. |
| Commonly used by public subnets. | Commonly used by private subnets. |
| Does not perform NAT for private subnet resources. | Performs network address translation. |

---

## 7. Route Tables

### What is a Route Table?

A route table contains rules called routes that determine where network traffic is directed.

Each subnet is associated with a route table.

When a resource sends network traffic, the route table helps determine the next destination.

### Example

A public subnet may have the following routes:

| Destination | Target |
|---|---|
| 10.0.0.0/16 | local |
| 0.0.0.0/0 | Internet Gateway |

Explanation:

- `10.0.0.0/16` represents the VPC's local network range.
- `local` allows communication within the VPC.
- `0.0.0.0/0` represents all IPv4 destinations not covered by a more specific route.
- Internet Gateway is the target for internet-bound traffic.

A private subnet may have:

| Destination | Target |
|---|---|
| 10.0.0.0/16 | local |
| 0.0.0.0/0 | NAT Gateway |

This allows private resources to communicate with other VPC resources and initiate outbound internet connections through the NAT Gateway.

**Remember:** Route tables control where traffic goes. Security Groups and Network ACLs control whether traffic is allowed.

---

## 8. Security Groups

### What is a Security Group?

A Security Group acts as a virtual firewall for resources such as EC2 instances.

It controls inbound and outbound network traffic.

Security Groups contain rules based on:

- Protocol.
- Port number.
- Source or destination IP address or security group.

### Example

Suppose an organisation hosts a website on an EC2 instance.

It may configure the Security Group as follows:

| Type | Protocol | Port | Source |
|---|---|---:|---|
| SSH | TCP | 22 | Approved administrator IP |
| HTTP | TCP | 80 | 0.0.0.0/0 |
| HTTPS | TCP | 443 | 0.0.0.0/0 |

This allows web traffic from the internet while restricting SSH access to an approved administrator address.

### Important Characteristics

1. Security Groups are associated with network interfaces and apply to resources such as EC2 instances.
2. They are stateful.
3. They support allow rules.
4. They do not have explicit deny rules.
5. By default, inbound traffic is denied.
6. Outbound traffic is allowed by default in a newly created Security Group.

### What Does Stateful Mean?

If inbound traffic is allowed and a connection is established, the response traffic is automatically allowed, regardless of the outbound rules.

For example, if a customer accesses a website over HTTPS, the response traffic can return without requiring a separate inbound rule for the response packets.

---

## 9. Network Access Control Lists (Network ACLs)

### What is a Network ACL?

A Network Access Control List (NACL) is a network-level security control associated with a subnet.

It controls inbound and outbound traffic entering or leaving that subnet.

### Important Characteristics

1. Network ACLs are associated with subnets.
2. They are stateless.
3. They support both allow and deny rules.
4. Rules are evaluated in numerical order.
5. The first matching rule determines the action.
6. The default Network ACL in a VPC allows all inbound and outbound traffic unless modified.

### What Does Stateless Mean?

If inbound traffic is allowed, the return traffic is not automatically allowed by the Network ACL.

You must configure appropriate outbound rules for return traffic.

For example, if an inbound request is allowed, the corresponding outbound response traffic must also be permitted by the NACL rules.

### Security Group vs Network ACL

| Security Group | Network ACL |
|---|---|
| Operates at the resource/network interface level. | Operates at the subnet level. |
| Stateful. | Stateless. |
| Supports allow rules only. | Supports allow and deny rules. |
| Rules are evaluated together. | Rules are evaluated in numerical order. |
| Commonly used as the primary resource-level firewall. | Provides an additional subnet-level security layer. |

### Easy Way to Remember

- Security Group = Resource-level firewall.
- Network ACL = Subnet-level firewall.
- Security Group = Stateful.
- Network ACL = Stateless.

---

## 10. Amazon Route 53

### What is Amazon Route 53?

Amazon Route 53 is a highly available and scalable Domain Name System (DNS) web service.

It helps translate domain names into IP addresses and supports routing users to applications and other resources.

### What is DNS?

DNS stands for Domain Name System.

Computers communicate using IP addresses, but people generally prefer to use domain names.

For example:

`www.example.com`

Instead of remembering an IP address, a user enters a domain name into a browser.

DNS helps resolve that domain name to the appropriate IP address or other DNS record.

### How DNS Resolution Works

1. A user enters `www.example.com` in a browser.
2. The browser or operating system checks available DNS information.
3. A DNS resolver queries the DNS hierarchy as required.
4. The authoritative DNS service provides the relevant DNS record.
5. The browser uses the returned address to connect to the destination.

### Important Route 53 Features

**1. Domain Registration**

Route 53 can be used to register domain names.

**2. DNS Management**

It allows organisations to create and manage DNS records.

**3. Health Checks**

Route 53 can monitor the health of configured endpoints.

**4. Routing Policies**

Route 53 supports different routing policies to direct DNS queries.

### Common Route 53 Routing Policies

| Routing Policy | Purpose |
|---|---|
| Simple Routing | Routes traffic using basic DNS records. |
| Weighted Routing | Distributes traffic according to configured weights. |
| Latency-Based Routing | Routes users to a suitable Region based on network latency. |
| Failover Routing | Routes traffic to a secondary resource when the primary resource is unhealthy. |
| Geolocation Routing | Routes traffic based on the geographic location of users. |
| Geoproximity Routing | Routes traffic based on the geographic location of resources and users, with optional bias. |
| Multivalue Answer Routing | Returns multiple healthy records in response to DNS queries. |

### Example: Weighted Routing

Suppose an organisation wants to distribute DNS responses between two application environments.

It configures:

- Environment A: Weight 80.
- Environment B: Weight 20.

Route 53 can distribute DNS responses according to these configured weights.

This can be useful for gradual application rollouts and testing.

**Remember:** Route 53 is a DNS service, not a traditional network router.

---

## 11. Complete Example: Designing an AWS Network for an E-commerce Website

Consider an organisation hosting an e-commerce application on AWS.

It wants to:

- Allow customers to access the website.
- Keep application servers protected.
- Keep databases private.
- Support high availability across Availability Zones.

A simplified architecture could look like this:

```text
                  Internet Users
                        |
                        v
                  Amazon Route 53
                        |
                        v
                Internet-facing Load
                    Balancer
                        |
              +---------+---------+
              |                   |
              v                   v
          Public Subnet       Public Subnet
          AZ - A               AZ - B
              |                   |
              +---------+---------+
                        |
                        v
                Application Servers
                  Private Subnets
                  AZ - A / AZ - B
                        |
                        v
                  Database Tier
                  Private Subnets
                  AZ - A / AZ - B
```

Additional networking components include:

- A VPC containing the subnets.
- An Internet Gateway for internet-facing connectivity.
- Route tables to direct network traffic.
- Security Groups to control access.
- Network ACLs for subnet-level traffic filtering.
- NAT Gateways where private resources require outbound internet connectivity.

### How It Works

1. A customer enters the website's domain name.
2. Route 53 resolves the domain name.
3. The request reaches the internet-facing load balancer.
4. The load balancer forwards traffic to application servers.
5. Application servers communicate with the database using private network connectivity.
6. Security Groups restrict access between the different application tiers.

This architecture separates public-facing components from internal application and database resources.

**Important:** This is a simplified conceptual architecture. A production environment requires additional decisions about availability, routing, security, monitoring and cost.

---

## 12. Important Networking Terminology

| Term | Meaning |
|---|---|
| Amazon VPC | Logically isolated virtual network in AWS. |
| IP Address | Numerical address identifying a network interface. |
| CIDR | Method of representing IP address ranges. |
| Subnet | Smaller network segment within a VPC. |
| Public Subnet | Subnet with a route to an Internet Gateway. |
| Private Subnet | Subnet without a direct route to an Internet Gateway. |
| Internet Gateway | Enables communication between a VPC and the internet. |
| NAT Gateway | Provides outbound connectivity for private subnet resources. |
| Route Table | Contains routes that direct network traffic. |
| Security Group | Stateful resource-level firewall. |
| Network ACL | Stateless subnet-level network access control. |
| DNS | Domain Name System; translates domain names into network records. |
| Amazon Route 53 | AWS DNS and domain registration service. |
| Latency | Time taken for data to travel between two points. |
| Elastic IP | Static public IPv4 address designed for dynamic cloud computing. |

---

## 13. Knowledge Check – Practice Questions

Try answering these questions without referring to the notes.

**Q1. What is Amazon VPC?**

A. A database service.

B. A logically isolated virtual network in AWS.

C. A serverless compute service.

D. A content delivery service.

**Q2. What is a subnet?**

A. A physical server.

B. A smaller network segment within a VPC.

C. A database.

D. A DNS record.

**Q3. What makes a subnet public?**

A. It contains an EC2 instance.

B. It has a route to an Internet Gateway.

C. It has a private IP address.

D. It contains a database.

**Q4. What is the primary purpose of an Internet Gateway?**

A. To provide internet connectivity to a VPC.

B. To store application data.

C. To manage EC2 instance passwords.

D. To create database backups.

**Q5. Why is a NAT Gateway used?**

A. To allow direct inbound internet access to private instances.

B. To provide outbound internet connectivity to private subnet resources.

C. To replace Security Groups.

D. To register domain names.

**Q6. What is the purpose of a route table?**

A. To store passwords.

B. To determine where network traffic is directed.

C. To create EC2 instances.

D. To manage application code.

**Q7. Which security control is stateful?**

A. Network ACL.

B. Security Group.

C. Route Table.

D. Internet Gateway.

**Q8. Which security control supports both allow and deny rules?**

A. Security Group.

B. Network ACL.

C. Internet Gateway.

D. NAT Gateway.

**Q9. Which AWS service provides DNS management?**

A. Amazon EC2.

B. Amazon Route 53.

C. Amazon EBS.

D. AWS Lambda.

**Q10. Which Route 53 routing policy can distribute DNS responses based on configured proportions?**

A. Simple Routing.

B. Weighted Routing.

C. Failover Routing.

D. Geolocation Routing.

**Q11. A company wants to keep its database servers inaccessible directly from the public internet. Where should it generally place them?**

A. Public Subnet.

B. Private Subnet.

C. Internet Gateway.

D. Edge Location.

**Q12. What is the difference between a Security Group and a Network ACL?**

A. Both are stateful.

B. Security Groups operate at the resource level and are stateful; Network ACLs operate at the subnet level and are stateless.

C. Network ACLs only support allow rules.

D. Security Groups operate at the VPC level only.

---

## 14. Quick Revision – Key Takeaways

Before moving to the next module, make sure you can explain:

1. What Amazon VPC is and why it is used.
2. What an IP address and CIDR block represent.
3. The difference between public and private IP addresses.
4. What a subnet is.
5. The difference between public and private subnets.
6. How VPCs and subnets relate to AWS Regions and Availability Zones.
7. The purpose of an Internet Gateway.
8. The purpose of a NAT Gateway.
9. The role of route tables.
10. The difference between Security Groups and Network ACLs.
11. Why Security Groups are stateful and Network ACLs are stateless.
12. What Amazon Route 53 does.
13. The common Route 53 routing policies.
14. How networking components work together in a typical AWS application architecture.

---

**End of Module 4**

**Next Module:** AWS Storage Services – Amazon S3, S3 Storage Classes, EBS, EFS and AWS Backup.