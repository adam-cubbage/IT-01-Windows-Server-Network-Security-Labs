# Windows Server Administration & Network Security Labs

**Adam Cubbage | Graduate academic portfolio | Colorado State University Global**

This collection documents hands-on Windows administration and network security exercises completed during graduate coursework in ISM530 and ISM531. It follows a progression from directory services and identity administration to file-system authorization, centralized security policy, and inbound and outbound firewall testing.

## Lab and report index

| Assignment | Course | Technical focus | Evidence |
|---|---|---|---|
| [Lab 1 — Active Directory Domain Controller](ISM530-Lab01-Active-Directory/README.md) | ISM530 | MAP Toolkit, inventory readiness, AD DS | 7 responses, 4 screenshots |
| [Lab 2 — Windows Accounts and Organizational Units](ISM530-Lab02-User-Accounts/README.md) | ISM530 | ADUC, user accounts, OU organization | 6 responses, 5 screenshots |
| [Lab 3 — Windows File System Permissions](ISM530-Lab03-NTFS-Permissions/README.md) | ISM530 | NTFS ACLs, security groups, RBAC, least privilege | 6 responses, 4 screenshots |
| [Lab 4 — Group Policy Objects](ISM530-Lab04-Group-Policy/README.md) | ISM530 | Domain password settings, GPO scope, logon-hours settings | 5 responses, 3 screenshots |
| [Lab 5 — Windows Firewall](ISM530-Lab05-Windows-Firewall/README.md) | ISM530 | Inbound HTTP rule configuration, IIS connectivity | 6 responses, 2 screenshots |
| [Module 5 — Cyber Security Defense and Countermeasures](ISM531-M05-Firewall-Exercise/README.md) | ISM531 | Outbound ICMPv4 and HTTP blocking, IPv4/IPv6 testing, firewall lifecycle | Full academic report, 4 screenshots |

## Technical progression

| Stage | Demonstrated or documented work |
|---|---|
| Directory services | MAP Toolkit inventory/readiness views and ADUC domain console |
| Identity administration | User account and Students/Faculty OU organization |
| File authorization | Visible Faculty and Students access entries for two course folders |
| Centralized policy | Domain password settings and Students OU GPO linkage |
| Inbound network access | Enabled IIS HTTP inbound rule and browser connectivity evidence |
| Outbound traffic filtering | Successful IPv6 ping, failed IPv4-only ping, HTTP browser denial, and later disabled outbound test rules |

The two firewall assignments are complementary: ISM530 addresses inbound web service connectivity, whereas ISM531 examines outbound restrictions and protocol-specific testing.

## Tools and concepts

- Windows Server and virtual lab environments
- Microsoft Assessment and Planning (MAP) Toolkit
- Active Directory Domain Services and Active Directory Users and Computers
- Organizational units, security groups, and NTFS access control lists
- Group Policy Management Console and Management Editor
- Windows Defender Firewall with Advanced Security
- Internet Information Services (IIS), HTTP/HTTPS, ICMPv4, IPv4/IPv6
- Role-based access control, least privilege, and defense in depth

## Source integrity and scope

This collection contains five original student assessment response sets (30 responses), one academic essay, and 22 original screenshots. Publisher-provided worksheet questions are represented by descriptive headings rather than reproduced. The essay retains its original references and table. Each assignment contains its own linked images and separate retrospective notes where necessary.

The work was performed as graduate academic coursework in controlled lab environments, not as a production or commercial engagement. Screenshots establish the visible configuration and observed results; they do not prove every reported implementation step, effective policy, or causal relationship. Historical settings are not presented as current production security recommendations.

Original academic materials are retained privately. Only material appropriate for public sharing should be included; the repository is intended to contain student-authored work and permitted supporting evidence.
