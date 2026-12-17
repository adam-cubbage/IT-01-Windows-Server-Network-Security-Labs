# Configure an Active Directory Domain Controller

**Lab 1 — Assessment Worksheet**

| Academic information | Details |
|---|---|
| Course | 25WB-ISM530-1 |
| Student | Adam Cubbage |
| Institution | Colorado State University Global |
| Instructor | Dr. Turano |
| Lab due date | December 14, 2025 |

> Portfolio edition: The seven original student-authored responses are reproduced below. Topic headings are paraphrases of the worksheet prompts, not original publisher text. Figure captions and the retrospective evidence notes were added for the portfolio. The four screenshots are unchanged original lab captures.

## Lab context

This academic exercise used the Microsoft Assessment and Planning (MAP) Toolkit to assess a Windows server and involved configuring Active Directory Domain Services (AD DS) in a virtual lab environment.

## Assessment responses

### 1. Administrative uses of MAP Toolkit

Using the Microsoft Assessment and Planning (MAP) Toolkit allows administrators to gain a comprehensive overview of systems across the network, including upgrade readiness for both workstations and servers. This functionality significantly reduces the time and effort required for documentation, planning, and budgeting. The toolkit helps administrators inventory hardware and software, assess system capabilities, and identify potential compatibility issues prior to migration or upgrades.

![MAP Toolkit database selection](images/figure-01-map-database.webp)

*Figure 1. MAP Toolkit database selection, showing an existing inventory database.*

### 2. Scanned operating system and readiness

The MAP Toolkit inventory results indicated that the scanned machine was running Windows Server 2012 R2. The assessment showed that this server was 100% ready.

![MAP Toolkit Windows Server readiness results](images/figure-02-server-readiness.webp)

*Figure 2. MAP Toolkit readiness dashboard, showing one machine and 100% readiness for Windows Server 2012 R2.*

### 3. Installed software and roles

Using the vWorkstation, Active Directory (AD) was installed on the TargetWindows02b virtual machine (VM) via Remote Desktop and PowerShell, following the Lab 1 instructions. While the MAP Toolkit ran on TargetWindows02b confirmed that the server was running Windows Server 2012 R2, it did not explicitly list installed software within the GUI. However, based on the lab configuration, the server included Active Directory Domain Services, DNS, and standard Windows Server components such as Server Manager, PowerShell, and Remote Server Administration Tools.

![MAP Toolkit data collection details](images/figure-03-inventory-collection.webp)

*Figure 3. MAP Toolkit collection details: one machine discovered and previously completed; zero machines inventoried during this collection and zero collections remaining.*

### 4. Windows Server 2008 R2 readiness and compatibility

Based on the MAP Toolkit scan, the virtual machine is not listed as ready to run Windows Server 2008 R2, Windows Server 2012, or Windows Server 2016. However, it is reported as 100% ready to run Windows Server 2012 R2, which is the operating system it is currently running.

While Windows Server 2008 R2 may technically run on this hardware, it would be a downgrade from the existing system and is generally not recommended unless required for application compatibility.

### 5. Additional MAP Toolkit capabilities

The MAP Toolkit can be used for a variety of administrative tasks beyond inventory scanning. It supports usage tracking, environment and server analysis, and database discovery. Administrators can use MAP to assist with auditing for compliance, generating reports for budgeting and asset management, and planning for upgrades or new server deployments. Additionally, MAP provides tools to assess cloud migration readiness, making it useful for hybrid or cloud transition planning.

### 6. Domain controller installation and promotion

According to the lab instructions, the use of the Server Manager Roles and Features wizard for installing Active Directory Domain Services (AD DS) was phased out in Windows Server 2016. In this lab, AD DS was installed using PowerShell commands, which provided a streamlined and scriptable method for promoting the server to a domain controller.

![Active Directory Users and Computers](images/figure-04-active-directory.webp)

*Figure 4. Active Directory Users and Computers, showing the lab domain and its directory containers.*

### 7. Domain naming considerations

The lab instructions recommended using a fully qualified domain name (FQDN) when configuring Active Directory. It was also suggested that the domain name be descriptive of the organization and its brand. To ensure the domain is memorable and easy to find, it should be short, clear, and easy to recall, which can positively impact how people search for the organization online. Additionally, it is important to avoid using names that are already trademarked by other companies to prevent legal and branding conflicts.

---

## Retrospective evidence and technical notes

These notes were added after the academic submission and do not modify the original responses.

- The readiness dashboard documents compatibility results, not a complete software inventory or independent proof of the scanned machine's installed operating system. The Active Directory screenshot separately shows a Windows Server 2012 R2 desktop and a populated directory console.
- The data collection screenshot records one previously completed machine and zero newly inventoried machines during the displayed collection; it should not be interpreted as a fresh successful scan.
- The AD DS screenshot supports the presence of a lab directory environment, but does not show the PowerShell installation or promotion commands, DNS validation, or the complete configuration. No commands or execution logs were reconstructed.
- **Technical correction to response 6:** Microsoft's documentation identifies the AD DS promotion wizard in Server Manager as available in Windows Server 2016. It is the older dcpromo.exe installation wizard that was deprecated beginning with Windows Server 2012. PowerShell is an alternative installation method. See [Install Active Directory Domain Services on Windows Server](https://learn.microsoft.com/windows-server/identity/ad-ds/deploy/install-active-directory-domain-services--level-100-) and [AD DS configuration wizard page descriptions](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/deploy/ad-ds-installation-and-removal-wizard-page-descriptions).
- The lab used a historical training environment. This document is a record of academic work, not a recommendation to deploy the depicted server versions today.
- Screenshot review: the captures retain the student's name, historical lab timestamps, private lab IP address, and lab host/domain identifiers. No passwords or access tokens were visible. Before public publication, confirm that the course and lab-provider terms permit sharing these captures and identifiers; retain originals privately if redaction is needed.

## Source

Student-completed ISM530 Lab 1 assessment worksheet (due December 14, 2025) and four separately supplied screenshots. The original publisher worksheet and instructions are kept in the private academic archive, not reproduced here.
