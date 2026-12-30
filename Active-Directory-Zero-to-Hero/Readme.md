# Active Directory Pentesting – Zero to Hero

### A Hands-on Learning Journey from Active Directory Fundamentals to Advanced Penetration Testing

  
  
  

---

## About This Repository

Welcome to **Active Directory Pentesting – Zero to Hero**!

This repository is a comprehensive collection of notes, practical demonstrations, commands, methodologies, and hands-on exercises focused on Microsoft Active Directory security.

The purpose of this project is to understand Active Directory from both an administration and penetration testing perspective.

Starting with the fundamentals of Windows Active Directory, this learning journey will gradually progress towards domain enumeration, authentication mechanisms, initial access, credential security, lateral movement, privilege escalation, persistence, and advanced Active Directory security assessments.

Rather than focusing only on attack techniques, this repository will also explore the underlying concepts, security implications, detection methods, and defensive strategies associated with each topic.

**The objective is not just to learn how to identify vulnerabilities, but also to understand why they exist, how they can be exploited in an authorized lab, and how organizations can protect their environments.**

---

## Project Objectives

The main objectives of this repository are:

- Understand Microsoft Active Directory architecture and its components.
    
- Learn how enterprise Windows domain environments operate.
    
- Build and configure a practical Active Directory lab.
    
- Understand users, groups, computers, domains, forests, and Group Policies.
    
- Learn Active Directory enumeration techniques.
    
- Understand NTLM and Kerberos authentication.
    
- Identify common Active Directory misconfigurations.
    
- Study common Active Directory attack techniques.
    
- Understand credential exposure and credential security.
    
- Learn lateral movement and privilege escalation concepts.
    
- Explore Active Directory persistence mechanisms.
    
- Understand advanced attack paths and domain security weaknesses.
    
- Learn how to detect, investigate, and mitigate Active Directory attacks.
    
- Perform complete penetration testing exercises in authorized environments.
    

---

# Course Roadmap

The repository is divided into 12 major modules, progressing from beginner-level concepts to advanced Active Directory security assessments.

## Module 01 – Active Directory Basics

Introduction to Microsoft Active Directory and its core components.

Topics covered:

- 1.1 Active Directory Introduction
    
- 1.2 Active Directory Components
    
- 1.3 Group Policy Management and GPOs
    

**Learning Goal:** Understand how Active Directory works and how organizations use it to manage identities, resources, and authentication.

## Module 02 – Active Directory Lab Setup

Building a practical Windows Active Directory environment for learning and security testing.

Topics covered:

- 2.1 Lab Requirements
    
- 2.2 Downloading Necessary Files
    
- 2.3 Installing and Setting Up Domain Controller
    
- 2.4 Creating Users, Groups, and Services
    
- 2.5 Setting Up Windows 10 User Machines
    
- 2.6 Joining User Machines to the Domain
    

**Learning Goal:** Build a functional Active Directory domain environment using virtual machines.

## Module 03 – Breaching Active Directory

Understanding potential initial access opportunities and common weaknesses in enterprise domain environments.

Topics covered:

- 3.1 Enumerating Configuration Files
    
- 3.2 Microsoft Deployment Toolkit (MDT)
    
- 3.3 Authentication Relays
    
- 3.4 NetNTLM and LDAP Bind
    
- 3.5 Practice Labs
    

**Learning Goal:** Understand how exposed configurations and authentication weaknesses can introduce security risks.

## Module 04 – Active Directory Enumeration

Learning how to discover domain information, users, groups, services, and relationships.

Topics covered:

- 4.1 Modern Enumeration Approach
    
- 4.2 Service Principal Names (SPNs)
    
- 4.3 User and Service Enumeration
    
- 4.4 Microsoft Management Console (MMC)
    
- 4.5 Enumeration with PowerShell
    
- 4.6 BloodHound and Attack Path Analysis
    
- 4.7 Practice Labs
    

**Learning Goal:** Develop a systematic approach to Active Directory information gathering and security assessment.

## Module 05 – Active Directory Authentication

Understanding how authentication works in Windows domain environments and where credential-related weaknesses can occur.

Topics covered:

- 5.1 NTLM Authentication
    
- 5.2 Kerberos Authentication
    
- 5.3 Cached Credential Storage and Security
    
- 5.4 Service Account Attacks and Kerberoasting
    
- 5.5 AS-REP Roasting
    
- 5.6 Password Guessing and Password Security
    
- 5.7 Practice Labs
    

**Learning Goal:** Understand domain authentication mechanisms and assess their security implications.

## Module 06 – Active Directory Lateral Movement and Pivoting

Understanding how an attacker may move between systems in an authorized security assessment.

Topics covered:

- 6.1 What Is Lateral Movement?
    
- 6.2 Introduction to Pivoting and Port Forwarding
    
- 6.3 Pass the Hash
    
- 6.4 Overpass the Hash
    
- 6.5 Pass the Ticket
    
- 6.6 Distributed Component Object Model (DCOM)
    
- 6.7 Local, Remote, and Dynamic Port Forwarding
    
- 6.8 Mimikatz and PsExec Security Assessment
    
- 6.9 Pivoting with Chisel and Socat
    
- 6.10 Practice Labs
    

**Learning Goal:** Understand Windows remote administration, authentication abuse, network pivoting, and the security controls that restrict lateral movement.

## Module 07 – Active Directory Exploitation

Exploring common privilege and configuration weaknesses within Active Directory.

Topics covered:

- 7.1 User Exploitation
    
- 7.2 Exploiting Automated Relays
    
- 7.3 Abusing Group Policy Objects
    
- 7.4 Kerberos Permission Delegation
    
- 7.5 ACL and ACE Abuse
    
- 7.6 Practice Labs
    

**Learning Goal:** Understand how insecure permissions and domain configurations can lead to privilege escalation.

## Module 08 – Active Directory Persistence

Understanding persistence mechanisms and the risks associated with compromised domain environments.

Topics covered:

- 8.1 What Is Persistence?
    
- 8.2 Golden Tickets
    
- 8.3 Domain Controller Synchronization (DCSync)
    
- 8.4 Abusing Group Policy Objects
    
- 8.5 Practice Labs
    

**Learning Goal:** Understand domain persistence concepts, their security implications, and how defenders can identify and remove unauthorized persistence.

## Module 09 – Active Directory Credential Harvesting

Understanding credential exposure across Windows systems and domain environments.

Topics covered:

- 9.1 Extracting Credentials from Common Locations
    
- 9.2 Domain Controller Credential Security
    
- 9.3 Local Windows Credential Security
    
- 9.4 LSASS Credential Security
    
- 9.5 Practice Labs
    

**Learning Goal:** Understand where credentials may be exposed, how credential theft risks arise, and how to protect sensitive authentication material.

## Module 10 – Advanced Active Directory Attacks

Exploring advanced Active Directory security weaknesses and complex attack paths.

Topics covered:

- 10.1 Active Directory Certificate Services (ADCS)
    
- 10.2 ADCS Misconfigurations
    
- 10.3 Trust Relationship Security
    
- 10.4 Resource-Based Constrained Delegation (RBCD)
    
- 10.5 Advanced Privilege Escalation
    
- 10.6 Practice Labs
    

**Learning Goal:** Understand advanced domain security issues and how they can affect enterprise identity infrastructure.

## Module 11 – Active Directory Detection and Defense

Learning how to identify suspicious activities and improve Active Directory security.

Topics covered:

- 11.1 Active Directory Attack Detection
    
- 11.2 Windows Security Event Logs
    
- 11.3 Detecting Kerberos-Based Attacks
    
- 11.4 Detecting Lateral Movement
    
- 11.5 Privileged Account Security
    
- 11.6 Active Directory Hardening
    

**Learning Goal:** Develop defensive knowledge to monitor, detect, investigate, and mitigate Active Directory security threats.

## Module 12 – Assembling the Pieces

Combining the knowledge gained throughout the course into a complete Active Directory security assessment.

Topics covered:

- 12.1 Testing an Active Directory Environment
    
- 12.2 Complete Hands-on Pentesting Scenario
    
- 12.3 Identifying and Documenting Security Findings
    
- 12.4 Risk Assessment and Remediation
    
- 12.5 Final Practical Assessment
    

**Learning Goal:** Apply the complete Active Directory penetration testing methodology in an authorized lab environment.

---

# Tools and Technologies

The following tools and technologies will be explored throughout this learning journey.

|Tool / Technology|Purpose|
|---|---|
|Windows Server|Active Directory infrastructure|
|Windows 10/11|Domain client machines|
|PowerShell|Administration and enumeration|
|Active Directory Users and Computers|Managing domain objects|
|Group Policy Management|Managing domain policies|
|BloodHound|AD relationship and attack-path analysis|
|SharpHound|AD data collection|
|Impacket|Network protocol and security assessment|
|Mimikatz|Understanding Windows credential security|
|PsExec|Remote administration and lateral movement concepts|
|Nmap|Network discovery|
|Wireshark|Network traffic analysis|
|Chisel|Network tunneling and pivoting|
|Socat|Network relay and forwarding|
|Sysmon|Endpoint monitoring|
|Event Viewer|Windows security investigation|

_Tool usage will be documented with appropriate prerequisites, lab context, expected observations, and security considerations._

---

# Lab Environment

Practical exercises will be performed using isolated virtual environments.

### Suggested Lab Infrastructure

|Machine|Role|
|---|---|
|Windows Server|Domain Controller|
|Windows 10/11|Domain-joined workstation|
|Kali Linux|Security testing workstation|
|VirtualBox / VMware|Virtualization platform|

### Lab Objectives

- Create an Active Directory domain.
    
- Configure domain users and groups.
    
- Configure domain services and policies.
    
- Join Windows clients to the domain.
    
- Introduce controlled security misconfigurations.
    
- Perform authorized enumeration and security assessments.
    
- Investigate attack behavior and security events.
    
- Apply defensive controls and validate remediation.
    

---

# Documentation Format

Each topic will follow a consistent documentation structure wherever applicable.

1. **Overview** – Introduction to the topic.
    
2. **Concepts** – Important technical explanations.
    
3. **Prerequisites** – Required knowledge and tools.
    
4. **Working Principle** – How the technology or mechanism works.
    
5. **Practical Demonstration** – Hands-on lab exercise.
    
6. **Commands and Examples** – Relevant commands and outputs.
    
7. **Security Implications** – Associated risks and weaknesses.
    
8. **Detection** – How suspicious behavior can be identified.
    
9. **Mitigation** – Recommended security improvements.
    
10. **References** – Official documentation and useful resources.
    

---

# Prerequisites

This course starts from the basics, but having some familiarity with the following subjects will be helpful:

- Basic Windows operating system knowledge.
    
- Basic networking concepts (TCP/IP, DNS, SMB).
    
- Basic Linux command-line knowledge.
    
- Understanding of authentication and authorization.
    
- Basic cybersecurity terminology.
    
- Familiarity with virtual machines.
    

No advanced Active Directory knowledge is required to begin.

---

# Learning Philosophy

This repository follows a practical learning approach:

**Understand → Build → Explore → Assess → Detect → Secure**

The focus is on understanding the underlying technology rather than blindly executing commands.

Every practical security topic should include an explanation of what happens, why it happens, what evidence it produces, and how the issue can be prevented.

---

# Security and Ethical Disclaimer

This repository is intended strictly for educational purposes, authorized penetration testing, cybersecurity research, and defensive security learning.

All demonstrations and practical exercises must be conducted within personally owned, isolated lab environments or systems for which explicit authorization has been obtained.

Do not use the techniques, tools, or methodologies documented here against unauthorized systems or networks.

The author does not encourage or support illegal access, credential theft, disruption, or unauthorized exploitation of computer systems.

---

# References and Learning Resources

Official and community documentation:

- [Microsoft Learn – Active Directory Domain Services](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/get-started/virtual-dc/active-directory-domain-services-overview)
    
- [Microsoft Learn – Windows Server](https://learn.microsoft.com/en-us/windows-server/)
    
- [Microsoft Learn – PowerShell](https://learn.microsoft.com/en-us/powershell/)
    
- [MITRE ATT&CK](https://attack.mitre.org/)
    
- [BloodHound Documentation](https://bloodhound.specterops.io/)
    
- [Impacket](https://github.com/fortra/impacket)
    
- [Sysmon Documentation](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon)
    

---

# Project Progress

This repository is a work in progress. Modules and practical exercises will be added progressively as the learning journey continues.

| Module | Topic                           | Status      |
| ------ | ------------------------------- | ----------- |
| 01     | Active Directory Basics         | In Progress |
| 02     | Active Directory Lab Setup      | Planned     |
| 03     | Breaching Active Directory      | Planned     |
| 04     | Active Directory Enumeration    | Planned     |
| 05     | Active Directory Authentication | Planned     |
| 06     | Lateral Movement and Pivoting   | Planned     |
| 07     | Active Directory Exploitation   | Planned     |
| 08     | Active Directory Persistence    | Planned     |
| 09     | Credential Harvesting           | Planned     |
| 10     | Advanced AD Attacks             | Planned     |
| 11     | Detection and Defense           | Planned     |
| 12     | Assembling the Pieces           | Planned     |

---

## Final Note

Active Directory is one of the most important identity and access management technologies in enterprise Windows environments.

Understanding how it works, how it can be misconfigured, how attackers may abuse it, and how defenders can secure it is an essential part of learning enterprise cybersecurity.

**Learn the technology. Understand the attack paths. Master the defense.**

⭐ If you find this repository useful, consider giving it a star and sharing it with fellow cybersecurity learners.

**Author:** [Abhisek-Rana]

**Repository:** Active Directory Pentesting – Zero to Hero