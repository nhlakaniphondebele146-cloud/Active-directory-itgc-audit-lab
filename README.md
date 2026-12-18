# Active Directory Deployment & ITGC Access Control Audit

## Project Overview
This home lab simulates an enterprise Windows Server 2025 Active Directory environment (`corp.local`) built to demonstrate identity administration, Group Policy security hardening, and an **IT General Controls (ITGC)** access review using PowerShell.

**Tech Stack:** Windows Server 2025, Active Directory Domain Services (AD DS), DNS, Group Policy Management (GPMC), PowerShell, Oracle VirtualBox

---

## 1. Environment Architecture
* **Domain Controller:** `DC01` (`192.168.10.10/24`)
* **Domain / Forest:** `corp.local` (NetBIOS: `CORP`)
* **Network Isolation:** Segmented VirtualBox Internal Network (`intnet`)
* **Organizational Units (OUs):** Structured by business function (`IT_Admins`, `Finance`, `HR`) to enforce Role-Based Access Control (RBAC) and Group Policy inheritance.

![Active Directory Organizational Units and Users](images/IMG_1685.jpeg)

---

## 2. Security Baseline Hardening (Group Policy)
To mitigate brute-force and credential-stuffing attacks, a custom **Group Policy Object (GPO)** (`Baseline-Account-Lockout-Policy`) was created and linked to `corp.local`:
* **Account Lockout Threshold:** 5 invalid logon attempts
* **Account Lockout Duration:** 10 minutes
* **Reset Account Lockout Counter After:** 10 minutes
* **Allow Administrator Account Lockout:** Enabled

![Group Policy Account Lockout Configuration](images/IMG_1684.jpeg)

---

## 3. Audit Scenario: Segregation of Duties (SoD) & Privilege Escalation Review
### Audit Objective
Verify that privileged Active Directory groups (`Domain Admins`) adhere to the **Principle of Least Privilege** and **Segregation of Duties (SoD)** between Finance and IT administration.

### Detection (PowerShell Audit)
Using the Active Directory PowerShell module, privileged group memberships were enumerated:

```powershell
Get-ADGroupMember -Identity "Domain Admins" | Select-Object Name, SamAccountName, ObjectClass
```

**Audit Finding:**
* User **Anele AN. Ndebele (`andebele`)**, assigned to the **Finance** department (`OU=Finance,DC=corp,DC=local`), was identified as an active member of `Domain Admins`.
* **Risk:** Violates Segregation of Duties (SoD) and introduces critical privilege escalation exposure if the Finance user's credentials or workstation are compromised.

![PowerShell Audit Detection Output](images/IMG_1686.jpeg)

---

## 4. Remediation & Verification
The unauthorized privilege assignment was revoked immediately via PowerShell, and group membership was re-verified:

```powershell
Remove-ADGroupMember -Identity "Domain Admins" -Members "andebele" -Confirm:$false
Get-ADGroupMember -Identity "Domain Admins" | Select-Object Name, SamAccountName, ObjectClass
```

**Verification Result:** `Domain Admins` now contains only the authorized `Administrator` account, restoring least-privilege compliance.

![PowerShell Remediation Verification Output](images/IMG_1687.jpeg)

---

## Key Takeaways
* **Identity & ITGC Alignment:** Translates core audit controls (Least Privilege, Segregation of Duties, Periodic Access Reviews) into hands-on Active Directory administration.
* **Repeatable Auditing:** Demonstrates how PowerShell scripting streamlines privileged access reviews compared to manual GUI checks.
