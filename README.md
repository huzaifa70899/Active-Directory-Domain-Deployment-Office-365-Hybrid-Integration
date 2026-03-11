# Active Directory Domain Deployment & Office 365 Hybrid Integration

## Overview
This project demonstrates the deployment of an **on-premises Active Directory Domain Services (AD DS) environment** and its **hybrid integration with Microsoft Office 365 (Microsoft 365)**. The goal is to simulate a real-world enterprise environment where on-premises identity infrastructure is synchronized with cloud services.

The project includes configuring domain services, DNS, user and group management, and establishing hybrid identity using **Azure AD Connect** to synchronize identities with Microsoft 365.

---

## Objectives
- Deploy a functional **Active Directory Domain Controller**
- Configure **DNS and domain services**
- Create and manage **organizational units, users, and groups**
- Implement **Azure AD Connect** for hybrid identity
- Synchronize on-premises AD with **Microsoft 365 / Azure AD**
- Validate authentication and directory synchronization

---

## Architecture

```
+---------------------+        +------------------------+
| On-Premises Server  |        | Microsoft 365 / Azure  |
|                     |        |                        |
|  Active Directory   | <----> | Azure Active Directory |
|  Domain Services    | Sync   |                        |
|  DNS Server         |        | Exchange Online        |
|  Users & Groups     |        | Cloud Identity         |
+---------------------+        +------------------------+
```

---

## Technologies Used
- Windows Server 2019 / 2022
- Active Directory Domain Services (AD DS)
- DNS Server
- Azure AD Connect
- Microsoft 365 / Office 365
- PowerShell
- Hyper-V / VirtualBox / VMware (for lab environment)

---

## Lab Environment

| Component | Description |
|-----------|-------------|
| Domain Controller | Windows Server running AD DS and DNS |
| Client Machine | Windows 10/11 joined to the domain |
| Cloud Identity | Microsoft 365 tenant |
| Sync Tool | Azure AD Connect |

Example domain configuration:

```
Domain Name: corp.local
Tenant Domain: company.onmicrosoft.com
```

---

## Implementation Steps

### 1. Install Windows Server
- Deploy a Windows Server VM
- Assign a static IP address
- Rename the server

---

### 2. Install Active Directory Domain Services

Install the AD DS role using Server Manager or PowerShell:

```powershell
Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
```

Promote the server to a Domain Controller.

---

### 3. Configure DNS
- Verify DNS is installed with AD DS
- Configure forward lookup zones
- Ensure domain name resolution works

---

### 4. Create Organizational Units and Users

Example structure:

```
corp.local
│
├── IT
├── HR
├── Finance
└── Users
```

Users can be created through:
- Active Directory Users and Computers
- PowerShell

Example:

```powershell
New-ADUser -Name "John Doe" -GivenName John -Surname Doe -SamAccountName jdoe
```

---

### 5. Setup Microsoft 365 Tenant
- Create a Microsoft 365 tenant
- Verify custom domain
- Create test cloud accounts

---

### 6. Install Azure AD Connect
Download and install **Azure AD Connect** on the domain server.

Configuration steps:
1. Choose **Express Settings** or **Custom Setup**
2. Connect to Azure AD tenant
3. Connect to On-premises AD
4. Enable **Password Hash Synchronization**
5. Configure **OU filtering (optional)**

---

### 7. Run Directory Synchronization

Force a sync with PowerShell:

```powershell
Start-ADSyncSyncCycle -PolicyType Delta
```

Verify users appear in the **Microsoft 365 Admin Center**.

---

## Verification
Check that:

- On-premises users appear in **Azure AD**
- Password synchronization works
- Users can sign into **Microsoft 365 services**
- User attributes are synchronized

---

## Example Test Scenario

1. Create user in **Active Directory**
2. Run Azure AD Connect sync
3. Confirm user appears in **Microsoft 365**
4. Assign a license
5. Login to **Outlook / Office portal**

---

## Security Considerations
- Use **least privilege access**
- Enable **Multi-Factor Authentication (MFA)** in Microsoft 365
- Restrict synchronization to required OUs
- Monitor sign-ins with **Azure AD logs**

---

## Project Skills Demonstrated
- Windows Server administration
- Active Directory design and management
- DNS configuration
- Hybrid identity architecture
- Microsoft 365 administration
- Azure AD Connect deployment

---

## Future Improvements
- Implement **Hybrid Exchange Deployment**
- Configure **Single Sign-On (SSO) with AD FS**
- Implement **Group Policy Objects (GPOs)**
- Deploy **Conditional Access policies**

---

## Author
Your Name  
Cybersecurity / IT Infrastructure Enthusiast
