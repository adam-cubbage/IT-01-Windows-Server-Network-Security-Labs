# Manage Windows Accounts and Organizational Units

**Lab 2 — Assessment Worksheet**

| Academic information | Details |
|---|---|
| Course | 25WB-ISM530-1 |
| Student | Adam Cubbage |
| Institution | Colorado State University Global |
| Instructor | Dr. Turano |
| Lab due date | December 14, 2025 |

> Portfolio edition: All six student-authored responses are preserved below. Topic headings paraphrase the publisher's assessment questions. Figure captions, lab context, and retrospective notes were added for the portfolio. The five screenshots are unchanged original lab captures.

## Lab context

This virtual academic exercise involved managing Windows domain accounts and organizing directory objects using Active Directory Users and Computers (ADUC). The screenshots document the lab's Users container, Students and Faculty organizational units (OUs), and changes in their visible membership.

## Assessment responses

### 1. Windows account administration tool

The Active Directory Users and Computers (ADUC) console in Server Manager to create and manage user accounts.

![Active Directory Users and Computers — Users container](images/figure-01-users-container.webp)

*Figure 1. ADUC Users container showing user accounts and built-in security groups.*

### 2. Built-in accounts

The two default accounts on a Windows Server system are:

- Administrator – This account has full administrative privileges by default.
- Guest – This account has limited privileges and is intended for occasional use by guest users.

While account names and privileges can be modified, it is a best practice to rename the Administrator account to something less obvious in order to reduce the risk of targeted attacks.

### 3. Account and password options

When creating a new user account in Active Directory, the following password options are available:

- User must change password at next logon
- User cannot change password
- Password never expires
- Account is disabled

### 4. Initial password change for standard users

Each password option has its own administrative purpose, but the most important and commonly selected for standard user accounts is:

- User must change password at next logon

This option is enabled by default to ensure that the user creates a private password during their first login. It enhances security by preventing administrators from retaining access to user credentials.

### 5. Organizational unit changes and policy impacts

The instructions note that Organizational Units (OUs) can be accidentally moved, which may disrupt system functionality. Moving an OU can change how Group Policy Objects (GPOs) are applied, potentially affecting user privileges, and security settings.

![Students and Faculty organizational units](images/figure-02-organizational-units.webp)

*Figure 2. Students and Faculty OUs are visible in the directory tree; the selected Faculty OU is empty.*

![Faculty OU showing three user accounts](images/figure-03-faculty-ou-three-users.webp)

*Figure 3. Faculty OU showing three user objects.*

![Students OU showing five user accounts](images/figure-04-students-ou-five-users.webp)

*Figure 4. Students OU showing five user objects.*

![Faculty OU showing two user accounts](images/figure-05-faculty-ou-two-users.webp)

*Figure 5. Later Faculty OU view showing two user objects.*

### 6. Example organizational unit hierarchy for a family

An Organizational Unit (OU) structure for a family network could be organized as follows:

- Surname (Top-level OU)
  - Great Grandparents
  - Grandparents
  - Parents
  - Children
  - Grandchildren
  - Great Grandchildren

This hierarchy reflects general family relationships and can be used to apply age-appropriate restrictions, manage screen time, and assign role-based access controls across the household network.

---

## Retrospective evidence and technical notes

These notes were added after submission; they do not replace the original academic answers.

- The screenshots show directory objects and changes in visible OU contents, not the underlying creation, move, or deletion commands. The final Faculty view has two users instead of three; that does not independently prove the absent account was deleted rather than moved. No administrative commands or logs were reconstructed.
- The screenshots do not document actual password-option settings, authentication tests, delegated permissions, or effective Group Policy results.
- **Response 2:** Renaming the built-in Administrator account alone is not a sufficient protective control. The underlying well-known security identifier remains identifiable. See Microsoft's [Administrator account status documentation](https://learn.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/accounts-administrator-account-status).
- **Responses 3–4:** Account-disabled status is an account setting, not a password setting. Requiring an initial password change limits continued use of an initial password, but authorized administrators can still reset passwords; it is not a guarantee against administrative access. See Microsoft's [Delegation of Control in AD DS](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/delegation-control-wizard).
- **Response 6:** The family hierarchy is a conceptual example and was not implemented in this lab. OUs provide administrative scope and policy organization; resource access requires appropriate permissions and, where relevant, security groups.
- The screenshots retain historical lab timestamps, a private network address, lab host/domain identifiers, and visible user-account names. No passwords or access tokens were visible. Confirm that the account names are synthetic training identities and that the course/provider allows public sharing before uploading. If not, retain the originals privately and use approved redacted copies.

## Source

Student-completed ISM530 Lab 2 assessment worksheet (due December 14, 2025) and five separately supplied screenshots. The original publisher worksheet and instructions are not reproduced in this portfolio edition.
