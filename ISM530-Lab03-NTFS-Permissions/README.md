# Configure Windows File System Permissions

**Lab 3 — Assessment Worksheet**

| Academic information | Details |
|---|---|
| Course | 25WB-ISM530-1 |
| Student | Adam Cubbage |
| Institution | Colorado State University Global |
| Instructor | Dr. Turano |
| Lab due date | December 21, 2025 |

> Portfolio edition: All six original student-authored responses are preserved below. Topic headings paraphrase the assessment questions. The lab context, figure captions, and retrospective evidence notes were added for the portfolio. The four screenshots are unchanged original lab captures.

## Lab context

This virtual academic exercise involved designing a folder hierarchy for a simulated educational institution, configuring Active Directory security groups, and assigning Windows NTFS folder permissions based on user roles.

## Assessment responses

### 1. File system design rationale

I followed the folder setup instructions in Part 1 to create a structured and intuitive layout for the Acme Technical Institute. Each department—Security, Networking, and Programming—has its own top-level folder. Inside each department folder, I created course-specific subfolders such as NET202, PRO202, and SEC202. Within each course folder, I added three standardized subfolders: Assignments, LectureNotes, and FacultyNotes. This structure makes it easy for users to navigate and locate materials quickly while also supporting proper permission assignment based on role, ensuring users only access the content relevant to them.

![PRO202 course folder structure](images/figure-01-course-folder-structure.webp)

*Figure 1. Programming course PRO202 with the Assignments, FacultyNotes, and LectureNotes subfolders.*

### 2. Proposed improvements for a real college environment

The folder structure could be improved by incorporating a time-based hierarchy, such as organizing classes by semester or term. For example, each department could include folders for “Fall 2025” or “Spring 2026” to separate archived and current classes. Within the course folders, the Assignments section could be enhanced by adding a Submissions folder specifically for student uploads, and a separate Graded Assignments folder for instructor use. If an instructor teaches multiple sections of the same course (e.g., NET202-01 and NET202-02), creating separate folders for each section would improve clarity and prevent file mix-ups. Additionally, including folders for course materials, syllabi, rubrics, and grades could improve overall organization and support both instructional and administrative needs.

### 3. Risk of excessive faculty access

The lab instructions note that granting Full control to the Faculty group introduces risk because faculty members could accidentally or intentionally modify or delete content for classes they do not teach. This approach violates role-based access control (RBAC) and the principle of least privilege (PoLP), as users are given more permissions than are necessary to perform their duties. In addition to increasing the risk of unintended changes or tampering, this level of access also expands the potential attack surface, since a compromised faculty account would provide an attacker with broad access to sensitive course materials.

![Faculty group membership](images/figure-02-faculty-group-members.webp)

*Figure 2. Active Directory Faculty group properties, displaying three user members.*

![PRO202 permissions](images/figure-03-pro202-assignment-permissions.webp)

*Figure 3. PRO202 Assignments folder advanced permissions, showing Faculty with Full control and Students with Read & execute.*

![SEC202 permissions](images/figure-04-sec202-assignment-permissions.webp)

*Figure 4. SEC202 Assignments folder advanced permissions, showing the equivalent Faculty and Students access entries.*

### 4. Proposed least-privilege improvements

Instead of granting the Faculty group Full control, more granular permissions should be applied to align with role-based access control (RBAC) and the principle of least privilege (PoLP). Faculty members should only have access to the specific course folders and subfolders relevant to their teaching responsibilities. Within the Assignments folder, a dedicated Submissions folder could be created with write-only permissions for students, allowing them to upload or revise assignments as needed, without accessing or modifying other students’ work. Additional security groups—such as Teaching Assistants (TAs), Department Chairs, Student Success, and Non-Academic Staff—could be created with tailored permissions. This approach would further enforce RBAC by ensuring each group only has access necessary for their specific job functions.

### 5. Traversing directories

The “Traverse folder / execute file” attribute is found under the Advanced permissions settings and allows a user to move through folders even when they do not have permission to access or view the parent folder. In an academic setting, this attribute can be used to allow a student to access a course folder (for example, PRO202) without granting visibility or access to the parent department folder (such as Programming). Although this lab applied the basic permission set, the Traverse folder / execute file attribute was automatically included as part of the “Read & execute” permission, enabling appropriate access while still enforcing the principle of least privilege.

### 6. Read access to file contents

The “Read” attribute allows a user to access and view the contents of a file without granting permissions to modify, or delete it. In an academic setting, this permission can be applied to the Assignments folder to allow all students to view assignment instructions and materials, while preventing accidental or intentional changes. This ensures that students can access information without compromising the integrity of course content.

---

## Retrospective evidence and technical notes

These notes were added after the academic submission and do not replace the original responses.

### Observed access control configuration

The two advanced security settings screenshots both display the following allowed access entries. This table transcribes the visible settings; it does not represent a new configuration or effective-access test.

| Principal | Access | Scope |
|---|---|---|
| SYSTEM | Full control | Folder, subfolders, and files |
| Administrators | Full control | Folder, subfolders, and files |
| CREATOR OWNER | Full control | Subfolders and files only |
| Faculty | Full control | Folder, subfolders, and files |
| Students | Read & execute | Folder, subfolders, and files |

Both screenshots show no inherited source for these entries and an option to enable inheritance.

- The captures substantiate one course folder hierarchy, Faculty group membership, and the visible ACL entries for two Assignments folders. They do not independently establish the complete department hierarchy, all security-group memberships, actual saved changes, or the effective permissions of individual users. No access tests or commands were reconstructed.
- Responses 2 and 4 propose improvements, not configurations implemented in the recorded exercise. Broad access reflects an overly permissive role design; it can still technically use role-based groups while violating least privilege.
- A submission folder needs carefully scoped create-file and per-owner rights; a blanket write permission is insufficient to guarantee students cannot alter each other's files. Test with distinct standard-user identities before relying on the design. See [Microsoft File Access Rights Constants](https://learn.microsoft.com/en-us/windows/win32/fileio/file-access-rights-constants).
- For response 5, Windows commonly grants bypass-traverse-checking privilege by default. Traversal is distinct from listing directory contents and accessing the target object's data. Effective access depends on the target ACL and the user's access token. For response 6, a Read entry alone does not grant write or delete rights, but other applicable entries and parent directory rights can affect effective access. See [Microsoft File Security and Access Rights](https://learn.microsoft.com/en-us/windows/win32/fileio/file-security-and-access-rights).
- Screenshot review: the images retain the student's name, historical lab timestamps, a private lab address, host/domain identifiers, and visible training account names. No passwords or access tokens were visible. Confirm that the names are synthetic identities and the course/provider permits public sharing; if not, preserve originals privately and use approved redacted copies.

## Source

Student-completed ISM530 Lab 3 assessment worksheet (due December 21, 2025) and four separately supplied screenshots. The publisher's worksheet and instructions are not reproduced in this portfolio edition.
