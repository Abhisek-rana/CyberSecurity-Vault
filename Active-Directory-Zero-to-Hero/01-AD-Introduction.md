## 1. What is Active Directory?

Before understanding Active Directory, let's understand a common problem faced by organizations.

Imagine an organization with 500 employees and 500 computers.

Every employee needs access to different resources, such as:

- Their workstation or laptop.
    
- Shared folders and network drives.
    
- Printers.
    
- Internal applications.
    
- Company servers.
    
- Email and other enterprise services.
    

Now imagine managing all these users and computers individually.

An IT administrator would need to create accounts on different computers, manage passwords separately, assign permissions manually, and configure security settings on each machine.

This approach becomes difficult to manage as an organization grows.

To solve this problem, Microsoft introduced **Active Directory Domain Services (AD DS)**.

### Definition

Active Directory Domain Services (AD DS) is Microsoft's directory service that provides centralized management of users, computers, groups, and other resources within a Windows domain environment.

It allows organizations to centrally manage identities, authenticate users, authorize access to resources, and apply security policies across their network.

In simple words:

**Active Directory is a centralized system that helps organizations manage who can access what within their network.**

For example:

An employee can use their domain account to log in to an organization-managed computer and access resources according to the permissions assigned to their account.

Instead of maintaining separate accounts on every computer, the organization can manage identities centrally through Active Directory.

---

## 2. Why Do Organizations Need Active Directory?

Let's understand this through a practical example.

Consider an organization named `TechCorp` with the following departments:

- IT Department
    
- HR Department
    
- Finance Department
    
- Development Department
    

Each department has multiple employees and computers.

The organization also maintains:

- File servers.
    
- Application servers.
    
- Printers.
    
- Internal business applications.
    
- Network resources.
    

Without centralized identity management, administrators would have to manage access and security settings across individual systems.

This creates several problems.

### 2.1 Account Management

Administrators need a centralized way to create, modify, disable, and delete employee accounts.

For example:

When a new employee joins the organization, the administrator creates their domain account and assigns the appropriate groups and permissions.

When an employee leaves, their account can be disabled centrally.

### 2.2 Centralized Authentication

Employees should be able to authenticate using their organizational credentials rather than maintaining separate local accounts on every workstation.

Active Directory provides centralized authentication through domain controllers.

### 2.3 Access Control

Not every employee should have access to every resource.

For example:

- HR employees should access HR-related files.
    
- Finance employees should access financial records.
    
- IT administrators may require administrative access to specific systems.
    
- Regular employees should not automatically have administrative privileges.
    

Active Directory supports this through users, groups, security principals, and permissions.

### 2.4 Centralized Security Policies

Organizations need consistent security configurations across their computers.

For example:

- Password policies.
    
- Account lockout policies.
    
- Windows security settings.
    
- Restrictions on certain system features.
    
- Firewall configurations.
    

Group Policy allows administrators to centrally configure and manage many of these settings.

### 2.5 Scalability

As an organization grows, managing hundreds or thousands of users and computers individually becomes inefficient.

Active Directory provides a structured environment that supports centralized management at enterprise scale.

---

## 3. What Is a Directory Service?

Before going deeper into Active Directory, we need to understand the term **Directory Service**.

A directory service is a centralized system used to store, organize, search, and manage information about objects within a network.

These objects can include:

- Users.
    
- Computers.
    
- Groups.
    
- Printers.
    
- Servers.
    
- Organizational Units.
    
- Other network resources.
    

Think of a directory service as a company's digital address book combined with an identity and resource management system.

However, unlike an ordinary contact list, a directory service also supports authentication, access management, and structured relationships between objects.

### What Information Does a Directory Store?

For example, a user object might contain:

|Attribute|Example|
|---|---|
|Username|john.doe|
|First Name|John|
|Last Name|Doe|
|Display Name|John Doe|
|Email|[john.doe@techcorp.local](mailto:john.doe@techcorp.local)|
|Department|IT|
|Account Status|Enabled|
|Group Membership|IT-Department|

These attributes help administrators and applications identify and manage directory objects.

**Important:** Active Directory is not simply a database of usernames and passwords. It is a directory service with an object model, authentication mechanisms, authorization capabilities, and administrative functionality.

---

## 4. What Is a Workgroup?

Before understanding a domain, let's first understand a Workgroup.

A Workgroup is a decentralized Windows networking model in which computers manage their own local users, groups, and security settings.

There is no central Active Directory domain controlling the identities of all participating computers.

### Example

Imagine an office with five computers:

- PC-01
    
- PC-02
    
- PC-03
    
- PC-04
    
- PC-05
    

Each computer maintains its own local user accounts.

If John needs access to PC-01 and PC-02, separate accounts may need to be created on both systems.

For example:

|Computer|Local Username|Password|
|---|---|---|
|PC-01|john|Password A|
|PC-02|john|Password A|
|PC-03|admin|Password B|

Even if the username and password happen to be identical, these accounts are independently managed.

Changing the local password on PC-01 does not automatically change the password on PC-02.

### Characteristics of a Workgroup

- No centralized domain authentication.
    
- Each computer maintains its own local accounts.
    
- Security policies are primarily managed locally.
    
- Suitable for smaller or simpler environments.
    
- Centralized administration is limited.
    

---

## 5. What Is an Active Directory Domain?

A domain is a logical administrative and security boundary within an Active Directory environment.

It contains directory objects such as users, computers, groups, and organizational units.

A domain provides centralized identity management and authentication through domain controllers.

### Example

Consider an organization named TechCorp.

It creates an Active Directory domain:

`techcorp.local`

The organization has:

- 500 users.
    
- 500 workstations.
    
- 20 servers.
    
- Multiple departments.
    

Instead of independently managing every computer account, the organization joins its computers to the domain.

Users can authenticate using their domain accounts, subject to the organization's security configuration and access policies.

For example:

`TECHCORP\john.doe`

This represents the domain-qualified username for John.

The domain can centrally manage users, computers, groups, and policies.

### Characteristics of a Domain

- Centralized identity management.
    
- Domain-based authentication.
    
- Centralized administration.
    
- Group Policy management.
    
- Structured access control.
    
- Support for enterprise environments.
    

---

## 6. Workgroup vs Domain

Now let's compare both models.

|Feature|Workgroup|Active Directory Domain|
|---|---|---|
|Management|Decentralized|Centralized|
|User Accounts|Local accounts|Domain accounts and local accounts|
|Authentication|Primarily local|Domain-based authentication|
|Administration|Individual computers|Central administration|
|Security Policies|Primarily local|Centrally managed through Group Policy and other controls|
|Scalability|Best suited to smaller environments|Suitable for larger environments|
|Domain Controller|Not required|Required for AD DS domain authentication|
|Centralized Identity|No|Yes|

### Real-World Example

A small home network with three computers may work perfectly well as a Workgroup.

An organization with hundreds of employees, multiple departments, servers, and shared resources benefits from centralized identity and access management through Active Directory.

---

## 7. How Does Active Directory Work?

Now that we understand the basic concepts, let's look at how Active Directory operates.

An Active Directory environment consists of multiple components that work together.

The most important component for domain operations is the **Domain Controller (DC)**.

A Domain Controller is a Windows Server system running Active Directory Domain Services.

It stores and manages directory information and provides domain authentication and directory-related services.

### Basic Architecture

A simplified Active Directory environment looks like this:

```
                  TECHCORP.LOCAL
                        |
                +----------------+
                | Domain         |
                | Controller     |
                |                |
                | Active         |
                | Directory      |
                | DNS            |
                +----------------+
                        |
              ---------------------
              |         |         |
           PC-01      PC-02     PC-03
              |         |         |
           John       Alice     David
```

The workstations are joined to the domain.

The Domain Controller provides centralized directory and authentication services.

In a real enterprise environment, there may be multiple domain controllers, additional servers, separate network segments, and complex trust relationships.

### Important Components

We will explore each component in detail in the next chapters.

For now, understand these terms:

**1. Domain Controller (DC)**

A server running AD DS that provides domain services.

**2. Active Directory Database**

The directory database is primarily stored in the `NTDS.dit` file on a domain controller.

It contains directory objects and their attributes.

**3. DNS (Domain Name System)**

DNS helps domain-joined computers locate domain controllers and other domain services.

**4. LDAP (Lightweight Directory Access Protocol)**

LDAP is used by clients and applications to communicate with directory services and query or modify directory information, subject to permissions.

**5. Kerberos**

Kerberos is a network authentication protocol commonly used for domain authentication in Active Directory environments.

**6. Group Policy**

Group Policy allows administrators to manage configurations and security settings for users and computers.

---

## 8. What Happens When a User Logs Into a Domain-Joined Computer?

This is one of the most important concepts in Active Directory.

Let's understand it with a practical scenario.

Assume:

- Domain: `techcorp.local`
    
- Username: `john.doe`
    
- Workstation: `PC-01`
    
- Domain Controller: `DC-01`
    

John wants to log into PC-01 using his domain credentials.

### Simplified Authentication Flow

**Step 1 – User Enters Credentials**

John enters:

```
Username: TECHCORP\john.doe
Password: ********
```

**Step 2 – Domain Discovery**

The workstation needs to locate a suitable Domain Controller.

DNS helps the workstation discover domain services and domain controllers.

**Step 3 – Authentication Request**

The workstation communicates with the Domain Controller using the configured authentication mechanisms.

In a typical Active Directory domain environment, Kerberos is the preferred authentication protocol when its requirements are satisfied.

**Step 4 – Credential Verification**

The Domain Controller processes the authentication request and verifies whether the account can authenticate.

**Step 5 – Authentication Result**

If authentication succeeds, the user receives the relevant authentication information, such as a Kerberos ticket.

**Step 6 – Access to Resources**

The user can access resources for which they have appropriate permissions.

For example:

- Shared folders.
    
- Internal applications.
    
- Network printers.
    
- Domain-managed resources.
    

### Important Distinction: Authentication vs Authorization

These two concepts are different.

**Authentication:** Determines who you are.

**Authorization:** Determines what you are allowed to access.

For example:

John successfully authenticates to the domain.

However, this does not automatically mean he can access the Finance department's confidential shared folder.

His access depends on the permissions assigned to his account and groups.

---

## 9. What Is a Domain-Joined Computer?

A domain-joined computer is a Windows system that has established membership in an Active Directory domain.

During the domain-joining process, a computer account is created or used within Active Directory.

The computer establishes a trust relationship with the domain using its machine account credentials.

For example:

```
Domain: TECHCORP.LOCAL

Domain Computers:
    PC-01
    PC-02
    PC-03

Domain Users:
    john.doe
    alice
    david
```

Each domain-joined computer has a corresponding computer account in Active Directory.

Computer accounts are security principals and generally use names ending with `$` when represented in certain Windows security contexts.

Example:

`PC-01$`

**Important:** Joining a computer to a domain does not mean that every domain user automatically receives administrative privileges on that computer.

Access and administrative rights depend on group membership, local security configuration, and assigned permissions.

---

## 10. What Is the Difference Between Active Directory and Microsoft Entra ID?

These technologies are related to identity management, but they are not the same thing.

### Active Directory Domain Services (AD DS)

Traditional Active Directory is commonly deployed within Windows Server environments.

It supports:

- Windows domain management.
    
- Domain controllers.
    
- LDAP directory services.
    
- Kerberos authentication.
    
- Group Policy.
    
- Domain and forest structures.
    
- Traditional enterprise resource management.
    

### Microsoft Entra ID

Microsoft Entra ID is Microsoft's cloud-based identity and access management service.

It supports:

- Cloud identity management.
    
- Modern authentication.
    
- Single Sign-On (SSO).
    
- Application access management.
    
- Multi-Factor Authentication (MFA).
    
- Conditional Access.
    

### Comparison

|Feature|AD DS|Microsoft Entra ID|
|---|---|---|
|Primary Environment|On-premises / Windows Server|Cloud|
|Traditional Domain Controllers|Yes|No|
|LDAP|Native directory protocol support|Not a traditional LDAP domain service|
|Kerberos|Native domain authentication|Cloud identity uses different authentication mechanisms, with additional hybrid capabilities|
|Group Policy|Yes|Not traditional AD Group Policy|
|Identity Management|Yes|Yes|
|Hybrid Identity|Supported through integration|Supported through hybrid identity solutions|

Organizations may use both technologies together in a hybrid identity environment.

---

## 11. Where Is Active Directory Used in Real Organizations?

Active Directory is commonly used in enterprise environments for centralized identity and access management.

### Example: Corporate IT Environment

Imagine a company with the following departments:

```
                 TECHCORP
                    |
             Active Directory
                    |
              TECHCORP.LOCAL
                    |
       ---------------------------
       |            |            |
      IT           HR         Finance
       |            |            |
    IT Group     HR Group    Finance Group
       |            |            |
    IT Servers   HR Files    Finance Files
```

Administrators can organize users and computers based on departments, assign permissions through groups, and apply policies based on organizational requirements.

For example:

- HR users can access HR resources.
    
- Finance users can access Finance resources.
    
- IT administrators can manage authorized systems.
    
- Regular employees receive only the access required for their jobs.
    

This approach supports centralized management and the principle of least privilege.

---

## 12. Why Is Active Directory Important in Cybersecurity?

Active Directory is an important security target because it often plays a central role in enterprise identity and access management.

If an attacker compromises an identity with excessive privileges, the impact can extend beyond a single workstation.

For example, weaknesses in an Active Directory environment may involve:

- Weak passwords.
    
- Excessive permissions.
    
- Misconfigured Group Policies.
    
- Exposed credentials.
    
- Insecure service accounts.
    
- Weak authentication configurations.
    
- Improper delegation.
    
- Misconfigured domain trusts.
    

Understanding Active Directory is therefore important for both penetration testers and defensive security professionals.

Throughout this course, we will examine how these weaknesses arise, how they can be assessed in authorized environments, and how organizations can detect and remediate them.

### What Will We Explore Later?

|Topic|What We Will Learn|
|---|---|
|LLMNR Poisoning|Name resolution and authentication exposure|
|Kerberoasting|Service account authentication security|
|AS-REP Roasting|Kerberos pre-authentication weaknesses|
|Pass the Hash|NTLM credential material and authentication abuse|
|BloodHound|Active Directory relationships and attack paths|
|GPO Abuse|Risks of excessive Group Policy permissions|
|DCSync|Domain replication permissions and security|
|ADCS|Certificate services and misconfiguration risks|

Each of these topics will have its own detailed documentation.

---

## 13. Important Terminology

Before moving forward, understand these terms.

|Term|Meaning|
|---|---|
|Active Directory|Microsoft's directory service technology|
|AD DS|Active Directory Domain Services|
|Domain|Logical administrative and security boundary|
|Domain Controller|Server running AD DS|
|Directory Object|An entity stored in Active Directory|
|User Object|Represents a domain user|
|Computer Object|Represents a domain-joined computer|
|Security Group|Collection of accounts used for access management|
|Organizational Unit|Container used to organize directory objects and delegate administration|
|GPO|Group Policy Object|
|LDAP|Protocol for accessing directory services|
|Kerberos|Network authentication protocol|
|NTLM|Windows authentication protocol family|
|DNS|Domain Name System|
|SID|Security Identifier|
|SPN|Service Principal Name|
|Forest|Top-level logical structure containing one or more AD domains|

---

## 14. What Have We Learned?

After completing this chapter, you should understand:

- What Active Directory is.
    
- Why organizations use Active Directory.
    
- What a directory service does.
    
- The difference between a Workgroup and a Domain.
    
- What a Domain Controller is.
    
- How domain authentication works at a high level.
    
- What happens when a user logs into a domain-joined computer.
    
- The difference between authentication and authorization.
    
- The difference between AD DS and Microsoft Entra ID.
    
- Why Active Directory is important in enterprise cybersecurity.
    

---

## 15. What Comes Next?

In the next chapter, we will explore Active Directory components in greater technical detail.

We will answer questions such as:

- What exactly is a Domain Controller?
    
- What are domains, trees, and forests?
    
- What is an Organizational Unit?
    
- What are users, groups, and computer objects?
    
- What is the Active Directory database?
    
- What are FSMO roles?
    
- What are Global Catalog servers?
    
- How do LDAP and DNS fit into the architecture?
    
- How do these components communicate with each other?
    

We will also create a detailed Active Directory architecture diagram.

---

## References

1. [Microsoft Learn – Active Directory Domain Services Overview](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/get-started/virtual-dc/active-directory-domain-services-overview)
    
2. [Microsoft Learn – Active Directory Domain Services](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/)
    
3. [Microsoft Learn – Windows Server Documentation](https://learn.microsoft.com/en-us/windows-server/)
    
4. [Microsoft Learn – Kerberos Authentication Overview](https://learn.microsoft.com/en-us/windows-server/security/kerberos/kerberos-authentication-overview)
    
5. [Microsoft Learn – Group Policy Overview](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/group-policy/group-policy-overview)
    

---

**End of Chapter 01 – Introduction to Active Directory**