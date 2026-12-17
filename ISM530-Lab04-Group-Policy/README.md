# Manage Group Policy Objects in Active Directory

**Lab 4 — Assessment Worksheet**

| Academic information | Details |
|---|---|
| Course | 25WB-ISM530-1 |
| Student | Adam Cubbage |
| Institution | Colorado State University Global |
| Instructor | Dr. Turano |
| Lab due date | January 2, 2026 |

> Portfolio edition: All five student-authored responses are preserved below. The headings paraphrase the publisher's assessment prompts. Lab context, figure captions, the observed settings table, and retrospective notes were added for the portfolio. The three screenshots are unchanged original lab captures.

## Lab context

This virtual academic exercise involved using Group Policy Management to configure domain password settings, define a security option, and link a Group Policy Object (GPO) to the Students organizational unit (OU).

## Assessment responses

### 1. Centralized policy management

Policy settings are applied through Group Policy Objects (GPOs) and managed using the Group Policy Management Console (GPMC). In this exercise, the GPO folder was accessed within GPMC to edit the Default Domain Policy, where the “Minimum password length” was set to 10 characters, and “Password must meet complexity requirements” was enabled to enforce stronger authentication controls.

![Default Domain Policy password settings](images/figure-01-default-domain-password-policy.webp)

*Figure 1. Group Policy Management Editor showing Default Domain Policy password settings, including a 10-character minimum length and enabled complexity.*

### 2. Editing policy settings

The Group Policy Management Editor, accessed through the GPMC, is used to update security settings for specific groups via GPOs. In this exercise, a new GPO named “Enforce Login Hours AC” was created and configured to apply to the only Students.

![Logon hours security option](images/figure-02-logon-hours-security-option.webp)

*Figure 2. Group Policy Management Editor showing the Microsoft network server option to disconnect clients when logon hours expire set to Enabled.*

### 3. Organizational units and policy scope

They are called Organizational Units (OUs). After the GPO named “Enforce Login Hours AC” was created, it was linked to the Students OU to enforce the policy settings. This demonstrates how Group Policy can be used to target and tailor configurations for specific sets of users or computers within Active Directory.

### 4. Linking an existing policy to an OU

The GPMC was used to assign policy settings to the Students OU. By right-clicking the Students OU and selecting “Link an Existing GPO,” a list of available Group Policy Objects was displayed, including “Default Domain Controllers Policy,” “Default Domain Policy,” and “Enforce Login Hours AC.” The newly created GPO was then selected and successfully linked to the Students OU for enforcement.

![Students OU with linked GPO](images/figure-03-students-ou-gpo-link.webp)

*Figure 3. Students OU Linked Group Policy Objects tab showing Enforce Login Hours ASC at link order 1.*

### 5. Examples of Group Policy applications

Group Policy can be used in various ways to enforce security and administrative standards across an organization. Examples include:

- Enforcing password requirements such as minimum length and complexity
- Setting minimum and maximum password age to standardize how often passwords must be changed
- Restricting access to specific systems or folders to support the principle of least privilege (PoLP) and enable role-based access control (RBAC)

---

## Retrospective evidence and technical notes

These notes supplement rather than replace the original responses.

### Observed configuration

The following settings are transcribed from the screenshots and describe the historical lab configuration, not recommended security baselines or verified effective settings.

| Setting | Displayed value | Figure |
|---|---|---|
| Enforce password history | Not Defined | 1 |
| Maximum password age | Not Defined | 1 |
| Minimum password age | Not Defined | 1 |
| Minimum password length | 10 characters | 1 |
| Password complexity | Enabled | 1 |
| Reversible password encryption | Disabled | 1 |
| Disconnect clients when logon hours expire | Enabled | 2 |
| GPO linked to Students OU | Enforce Login Hours ASC (link order 1) | 3 |

- **Naming discrepancy:** The original written responses call the custom GPO “Enforce Login Hours AC”; Figure 3 shows “Enforce Login Hours ASC.” Both source observations are preserved rather than silently reconciled.
- The screenshots support the displayed policy settings and the Students OU link. They do not establish the effective domain password policy, the assigned account logon-hour schedules, successful policy propagation, or a live disconnection test. The exact GPO being edited is not independently identified by the visible title of Figure 2.
- The logon-hours setting is a computer-side security setting for ending SMB sessions after permitted account sign-in hours expire; it does not by itself establish a sign-in schedule or guarantee an interactive desktop logoff. See [Microsoft network server: Disconnect clients when sign-in hours expire](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/security-policy-settings/microsoft-network-server-disconnect-clients-when-logon-hours-expire).
- Computer-side policy generally applies to in-scope computer objects, whereas user-side policy applies to user objects. Linking a computer-side policy to an OU containing only user accounts would not, on its own, apply it to their computers. The screenshot does not establish what computer objects are in scope. A separate effective-policy check and controlled session test would be needed to verify enforcement. See [Group Policy processing for Windows](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/group-policy/group-policy-processing) and [Group Policy scope in Windows](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/group-policy/group-policy-scope).
- The password settings are recorded academic exercise values, not a proposed production password policy.
- Screenshot review: the captures contain the student's name, historical lab timestamps, a private lab IP address, and lab domain identifiers. No passwords or access tokens were visible. Confirm that the course/provider permits public sharing before publication; retain originals privately if redaction is required.

## Source

Student-completed ISM530 Lab 4 assessment worksheet (due January 2, 2026) and three separately supplied screenshots from December 31, 2025. The publisher's worksheet and instructions are not reproduced in this portfolio edition.
