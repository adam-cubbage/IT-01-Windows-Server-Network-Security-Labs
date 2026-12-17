# Configure Windows Firewall

**Lab 5 — Assessment Worksheet**

| Academic information | Details |
|---|---|
| Course | 25WB-ISM530-1 |
| Student | Adam Cubbage |
| Institution | Colorado State University Global |
| Instructor | Dr. Turano |
| Lab due date | January 11, 2026 |

> Portfolio edition: All six original student-authored responses are preserved below. Headings paraphrase the publisher's assessment questions. Lab context, figure captions, and retrospective evidence notes were added for the portfolio. Both screenshots are unchanged original lab captures.

## Lab context

This virtual academic exercise involved configuring inbound Windows Firewall access for an Internet Information Services (IIS) web server and checking HTTP connectivity in a browser.

## Assessment responses

### 1. Firewall purpose

According to the Lab 5 guide, a firewall is a layer of security that controls both inbound and outbound network traffic based on a defined set of rules. It blocks unauthorized access by default while allowing specific authorized access as permitted by the same ruleset.

### 2. Default firewall policy

By default, a firewall blocks access requests from sources that are not explicitly permitted by the established ruleset. This default-deny stance ensures that only authorized traffic is allowed. However, system administrators can modify the rules to pre-authorize specific types of access as needed.

### 3. Layered host and network firewalls

Using both a network firewall and a host firewall establishes a layered security approach. Network firewalls provide centralized control and logging for perimeter access, while host firewalls offer granular control at the device level. This combination enhances segmentation, limits lateral movement within the network, and protects remote devices operating outside the corporate perimeter.

### 4. Windows Firewall administration tools

In this exercise, the Windows Defender Firewall with Advanced Security graphical interface was used to manage firewall rules. However, firewall settings can also be configured using command-line tools such as PowerShell for more advanced rule management.

### 5. Inbound HTTP access

In this exercise, TCP port 80 was used by default to allow inbound HTTP traffic for Internet Information Services (IIS), specifically through the predefined rule “World Wide Web Services (HTTP Traffic-In)” in Windows Firewall.

![IIS HTTP inbound firewall rule](images/figure-01-iis-http-inbound-rule.webp)

*Figure 1. Windows Firewall with Advanced Security showing the predefined IIS HTTP inbound rule enabled and configured to allow the connection; the rule description identifies TCP port 80.*

![IIS HTTP connectivity test](images/figure-02-iis-http-connectivity.webp)

*Figure 2. Browser displaying the IIS default welcome page via HTTP at the private lab server address.*

### 6. Inbound HTTPS access

While TCP port 80 is the default for HTTP traffic, TCP port 443 is the default port used for HTTPS connections, allowing external users to securely connect to a web server.

---

## Retrospective evidence and technical notes

These notes were added after the submission and do not replace the original answers.

| Evidence | Observed result |
|---|---|
| Predefined IIS HTTP inbound rule | Enabled; allow connection; description identifies TCP 80 |
| Rule profile in visible inbound rules list | All |
| HTTP browser connectivity | IIS default welcome page displayed |
| HTTPS connectivity | Not demonstrated in the supplied screenshots |

- **Responses 1–2:** Default deny is a firewall policy choice, not a universal behavior in both directions. Windows Firewall normally blocks unsolicited inbound traffic absent an applicable allow rule, while outbound traffic is generally permitted unless a matching rule blocks it. See [Microsoft Windows Firewall overview](https://learn.microsoft.com/en-us/windows/security/operating-system-security/network-security/windows-firewall/).
- The supplied captures show the enabled predefined rule and a subsequent successful HTTP browser view. They do not include the pre-change failure test, both rule configurations described in the publisher's overview, or a complete protocol/scope inspection. They therefore do not independently isolate the causal effect of specific rule changes.
- TCP 443 is discussed in the original answer but an HTTPS rule, certificate configuration, or HTTPS connection was not demonstrated. No additional rules, commands, or results were reconstructed.
- This is an isolated training scenario, not a recommendation to expose an unencrypted HTTP service to the public internet.
- Screenshot review: the captures retain the student's name, historical lab timestamps, and a private lab IP address. No passwords or access tokens were visible. Confirm that the course/provider allows sharing the screenshots and identifiers publicly; preserve originals privately if redaction is required.

## Source

Student-completed ISM530 Lab 5 assessment worksheet (due January 11, 2026) and two separately supplied screenshots from January 8, 2026. The publisher's worksheet and instructions are not reproduced in this portfolio edition.
