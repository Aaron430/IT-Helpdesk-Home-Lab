# IT-Helpdesk-Home-Lab
Windows Server 2022, Active Directory, PowerShell, File Permissions, and IT Help Desk home lab
Project 1: Active Directory Domain Administration & Help Desk Lab

Environment: Windows Server 2022 (Desktop Experience) | Oracle VirtualBox | Domain: mydomain.com
Skills Demonstrated: Active Directory (AD DS), Organizational Units (OUs), Role-Based Access Control (RBAC), PowerShell Automation, Group Policy (GPO), Account Lockout Recovery, Security Event Auditing

Overview

Deployed and administered an on-premises Windows Server 2022 Active Directory Domain Controller (mydomain.com) inside Oracle VirtualBox to simulate daily Tier 1 / Tier 2 IT Help Desk and Junior Systems Administrator operations.

1. Domain Deployment & Role-Based Access Control (RBAC)
<img width="1023" height="763" alt="Screenshot 2026-12-22 141802" src="https://github.com/user-attachments/assets/871e3d93-e052-4f83-bc19-26f0bd87e363" />
<img width="1391" height="699" alt="Screenshot 2026-12-22 140221" src="https://github.com/user-attachments/assets/005a316b-3d31-4b03-8ed9-576114d71eec" />

Promoted Windows Server 2022 to a primary Domain Controller (mydomain.com) and structured the directory using custom Organizational Units (_ADMINS and _EMPLOYEES) to enforce the principle of least privilege. Created a dedicated administrative account (mydomain\jane_admin) and delegated Domain Admins permissions for daily administration.


2. PowerShell Bulk User Provisioning
<img width="1439" height="930" alt="Screenshot 2026-12-22 145211" src="https://github.com/user-attachments/assets/d94c65ae-64c4-44a0-9ac6-0a9e9d9e27fc" />

Automated employee onboarding by executing a custom PowerShell script (Create users.ps1) in PowerShell ISE utilizing New-ADUser to generate randomized employee accounts directly inside the _EMPLOYEES Organizational Unit.

3. Help Desk Troubleshooting: Account Lockout & Offboarding
<img width="1723" height="950" alt="Screenshot 2026-12-22 152700" src="https://github.com/user-attachments/assets/13ab84c7-3f80-4001-9062-11f866d76407" />
<img width="1719" height="913" alt="Screenshot 2026-12-22 152326" src="https://github.com/user-attachments/assets/bf6bce07-fae0-4275-b7ec-046cb9b221d1" />

• Account Lockout Recovery: Enforced a domain-wide Account Lockout Policy via Group Policy (Default Domain Policy) to lock accounts after 3 invalid logon attempts, simulated a lockout on mydomain\babi.jodar, and restored access in Active Directory Users and Computers (ADUC).
• Employee Offboarding Verification: Disabled mydomain\babi.jodar in ADUC and verified immediate access revocation at the Windows logon screen.


4. Security Auditing via Windows Event Viewer
<img width="1722" height="917" alt="Screenshot 2026-12-22 153315" src="https://github.com/user-attachments/assets/001d7693-a7f8-4946-948b-420f783afe37" />
<img width="1718" height="915" alt="Screenshot 2026-12-22 153242" src="https://github.com/user-attachments/assets/eff74649-613d-466e-a4d8-0d2ae7240f41" />
Verified administrative accountability by inspecting the Windows Security Event Log, confirming audit trail records showing MYDOMAIN\jane_admin disabling (Event ID 4725) and re-enabling (Event ID 4722) the target user account.

