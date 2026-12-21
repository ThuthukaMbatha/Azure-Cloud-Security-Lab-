# AegisCloud: Azure Cloud Security Engineering Lab

**Secure by Design. Protected by Intelligence.**

## 1. Project Overview

AegisCloud is a practical cloud security engineering project built using Microsoft Azure. This project focuses on designing, deploying and securing cloud infrastructure while applying industry-relevant cybersecurity and networking principles.

The objective is to simulate a business cloud environment and implement security controls that protect infrastructure, manage access and monitor network activity.

This project is being developed as a hands-on learning and professional portfolio initiative.

## 2.  Objectives

- Design and deploy secure cloud infrastructure using Microsoft Azure.
- Implement network segmentation using Virtual Networks and subnets.
- Configure Network Security Groups (NSGs) to control network traffic.
- Deploy and secure Linux virtual machines.
- Implement identity and access management.
- Configure security monitoring and threat detection.
- Conduct security assessments and connectivity testing.
- Document security configurations, challenges and findings.

## 3. Technologies and Tools

| Technology              | Purpose                                   |
| ----------------------- | ----------------------------------------- |
| Microsoft Azure         | Cloud infrastructure                      |
| Azure Virtual Network   | Private cloud networking                  |
| Azure Subnets           | Network segmentation                      |
| Network Security Groups | Network traffic filtering                 |
| Linux                   | Server administration                     |
| Microsoft Entra ID      | Identity and access management            |
| Azure Monitor           | Infrastructure monitoring                 |
| Log Analytics           | Log collection and analysis               |
| GitHub                  | Project documentation and version control |

## 4. Network Architecture

The project uses a segmented network architecture to separate public-facing resources, private workloads and administrative infrastructure.

**Virtual Network:** VNET-AegisCloud-01

**Address Space:** 10.10.0.0/16

| Subnet     | Address Range | Purpose                       |
| ---------- | ------------- | ----------------------------- |
| Public     | 10.10.1.0/24  | Public-facing workloads       |
| Private    | 10.10.2.0/24  | Internal workloads            |
| Management | 10.10.3.0/24  | Administrative infra. |

Each subnet has 256 total IP addresses, of which Azure reserves five.

## 5. Security Measures 

The project uses Network Security Groups to implement network-level traffic filtering.

Three NSGs have been created:

- NSG-AegisCloud-Public
- NSG-AegisCloud-Private
- NSG-AegisCloud-Management

Each NSG is associated with its corresponding subnet.

The intended security policy includes:

- Allowing HTTPS traffic on TCP port 443 for public-facing services.
- Restricting unsolicited inbound traffic to private workloads.
- Restricting administrative access to authorised sources.
- Applying the principle of least privilege.

Security rules and their effectiveness will be documented and tested as implementation progresses.

## 6. Project Progress

### Phase 1: Azure Foundation

- [x] Azure subscription established.
- [x] Resource group created.

### Phase 2: Network Infrastructure

- [x] Azure Virtual Network deployed.
- [x] IPv4 address space configured.
- [x] Three subnets created.
- [x] Network segmentation implemented.

### Phase 3: Network Security

- [x] Three Network Security Groups created.
- [x] NSGs associated with respective subnets.
- [x] Verify public HTTPS inbound rule.
- [x] Complete and test security rules.

### Phase 4: Virtual Machine Deployment

- [x] Deploy private Linux virtual machine.
- [x] Configure secure administration.
- [x] Test network connectivity.

### Phase 5: Identity and Access Management

- [x] Configure Microsoft Entra ID access controls.
- [x] Implement role-based access control (RBAC).
- [x] Review permissions.

### Phase 6: Monitoring and Security

- [x] Configure Azure Monitor.
- [x] Implement Log Analytics.
- [x] Configure security alerts.
- [x] Analyse security events.

### Phase 7: Security Testing

- [x] Conduct network connectivity tests.
- [x] Evaluate firewall configurations.
- [x] Identify and remediate security weaknesses.
- [x] Document test results.

## 7. Learning Outcomes

i built this project to developand showcase competencies in:

- Cloud infrastructure deployment.
- IP addressing and subnetting.
- Network security architecture.
- Firewall configuration.
- Linux system administration.
- Identity and access management.
- Cloud security monitoring.
- Security assessment and documentation.

## 8. Project Information

**Project Name:** AegisCloud
**Project Type:** Cloud Security Engineering Lab
**Cloud Provider:** Microsoft Azure
**Documentation:** GitHub
**Status:** In Progress

---

*This repository documents the ongoing development of AegisCloud, including architecture decisions, configurations, implementation evidence and security testing results.*

