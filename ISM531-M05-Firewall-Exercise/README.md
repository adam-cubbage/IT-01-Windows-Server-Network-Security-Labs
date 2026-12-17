# Cyber Security Defense and Countermeasures

**Module 5: Critical Thinking Option #1**

Adam S. Cubbage  
Colorado State University-Global  
25WB-ISM531-1: Enterprise Cyber Security  
Dr. Drake  
March 15, 2026

> Portfolio edition: Original academic submission converted to Markdown. The source filename identifies the term as 25WD; the original cover reads 25WB-ISM531-1 and is preserved above. The student-authored text, table, references, and four embedded screenshots are retained; page furniture and instructor annotations are omitted. No additional tests were performed for this conversion.

## Contents

- 1.0 Introduction
- 2.0 Firewall Configuration and Testing
- 3.0 Firewall Rules Analysis
  - 3.1 Block ICMP Traffic
  - 3.2 Block Port 80 Traffic
  - 3.3 Port 443 and Secure Web Traffic
  - 3.4 Malware and Firewall Evasion
- 4.0 Conclusion
- References

## 1.0 Introduction

This paper presents findings from a host-based firewall lab completed for the Module 5 Critical Thinking assignment (Drake, 2026). The exercise used Windows Defender Firewall with Advanced Security to create two outbound blocking rules: one for ICMPv4 traffic and one for Port 80 (HTTP) traffic. Its purpose was to observe, test, and document how firewall rule changes affected network behavior. The paper reviews the firewall configuration, testing results, and rule analysis before concluding with key findings.

## 2.0 Firewall Configuration and Testing

NIST Special Publication 800-41 Rev. 1 presents a five-phase firewall planning and implementation approach—Plan, Configure, Test, Deploy, and Manage—to reduce unforeseen issues and identify potential pitfalls (Scarfone & Hoffman, 2009). Table 1 summarizes these phases and shows how they applied to this exercise and to real-world practice.

| Lifecycle Phase | Phase Description | Actions in This Exercise | Real-World Application |
|---|---|---|---|
| Plan | Determine firewall requirements from risk and policy (Scarfone & Hoffman, 2009). | Goal: block outbound ICMPv4 and TCP 80; verify with “ping -4 www.google.com” and “http://neverssl.com” | Define required protocols/ports and apply risk- and policy-based restrictions. |
| Configure | Install and configure the firewall to enforce policy (Scarfone & Hoffman, 2009). | Create outbound rules: AdamCubbage_Block_ICMP and AdamCubbage_Block_Port_80 | Discourage unencrypted HTTP to reduce attack traffic. |
| Test | Test for function, security, and compatibility (Scarfone & Hoffman, 2009). | Capture pre-rule ping results, then confirm the ICMPv4 rule blocks “ping -4”; verify Port 80 rule blocks HTTP. | Confirm rules are enforced before rollout. |
| Deploy | Deploy the approved firewall configuration (Scarfone & Hoffman, 2009). | Enable rules, verify, and document results. | Apply scoped changes, document, and resolve issues. |
| Manage | Maintain and update firewall throughout lifecycle (Scarfone & Hoffman, 2009). | Disable both rules after testing. | Log alerts, monitor performance, audit rules, and update as needed. |

*Table 1. Firewall Lifecycle. NIST firewall lifecycle applied to this exercise and practice.*

By default, Windows Firewall blocks unsolicited incoming traffic unless a rule allows it and permits outgoing traffic unless a rule blocks it (Microsoft, 2025). This default setting was active on the PC used in this exercise. Following the lab instructions, the first step was a ping test to establish a reference test, as shown in Figure 1. The test targeted Google, and the hostname resolved to an IPv6 address.

![Figure 1 — successful baseline ping](images/figure-01-baseline-ping.png)

*Figure 1. Step 8. Command Prompt showing successful ping results.*

## 3.0 Firewall Rules Analysis

This section reviews the firewall rules created and their impact. The first rule, AdamCubbage_Block_ICMP, blocked outbound ICMPv4 traffic. The second rule blocked outbound TCP traffic to Port 80.

### 3.1 Block ICMP Traffic

After enabling AdamCubbage_Block_ICMP, the rule was tested in Command Prompt (Figure 2). The initial ping succeeded because the host preferred IPv6, so an IPv4-only ping was used to match the ICMPv4 block. The resulting “General failure” confirmed the rule blocked outbound IPv4 ping traffic. ICMP filtering can reduce reconnaissance and traffic manipulation but may also degrade diagnostics and performance (Scarfone & Hoffman, 2009).

![Figure 2 — IPv4 ping test with blocking rule enabled](images/figure-02-icmpv4-block.png)

*Figure 2. Step 23. Command Prompt IPv4 ping test with ICMPv4 blocking rule enabled.*

### 3.2 Block Port 80 Traffic

After enabling AdamCubbage_Block_Port_80, the rule was tested by visiting an HTTP site in Edge. As shown in Figure 3, the connection was blocked, confirming outbound TCP traffic to Port 80 was denied. HTTPS sites were still accessible because the rule targeted HTTP (Port 80) only, which helps discourage use of unencrypted web traffic. Both new rules were then disabled to restore normal operation (Figure 4).

![Figure 3 — HTTP browser test](images/figure-03-http-block.png)

*Figure 3. Step 36. HTTP browser test with the Port 80 blocking rule enabled.*

![Figure 4 — outbound rules disabled](images/figure-04-rules-disabled.png)

*Figure 4. Step 41. New outbound firewall rules disabled after testing.*

### 3.3 Port 443 and Secure Web Traffic

Boyle and Panko (2021) note that for hosted web services, allowing inbound Port 443 while blocking inbound Port 80 enables secure HTTPS access to internal web servers and restricts unencrypted HTTP. Because HTTPS encrypts traffic and HTTP does not, organizations should expose only the ports they need to reduce risk.

### 3.4 Malware and Firewall Evasion

Scarfone and Hoffman (2009) note that attackers may evade firewall controls through spoofing, such as using false addresses in packet information, and through packet fragmentation, which can hide malicious content. They also explain that higher-layer, stateful controls can reduce these risks by verifying session state, authenticating users, and reassembling fragments before permitting traffic.

## 4.0 Conclusion

This lab demonstrated how outbound firewall rules can enhance security by restricting selected traffic types, including unencrypted web access. The ICMPv4 rule blocked IPv4 ping traffic, and the Port 80 rule blocked HTTP browsing. The firewall lifecycle approach also highlights the need to monitor, audit, and update firewall rules as systems and threats evolve.

## References

Boyle, R. J., & Panko, R. R. (2021). *Corporate computer security* (5th ed.). Pearson

Microsoft. (2025, April 7). *Windows Firewall overview.* Microsoft Learn. https://learn.microsoft.com/en-us/windows/security/operating-system-security/network-security/windows-firewall/

Scarfone, K., & Hoffman, P. (2009, September). *Guidelines on firewalls and firewall policy* (NIST Special Publication 800-41 Rev. 1). National Institute of Standards and Technology. https://doi.org/10.6028/NIST.SP.800-41r1

Sheryl, D. (2026, March). *Module 5: critical thinking.* 25WD-ISM531. Canvas Student.

---

### Portfolio evidence note (added after submission)

The screenshots document successful IPv6 ping responses, a failed IPv4-only ping, an HTTP browser error, and two disabled outbound blocking rules. The submission reports HTTPS access remained available; no separate HTTPS screenshot is included in the source. The images do not independently establish every configured rule parameter or exclude all alternative explanations for connection failures. The original results and references have not been altered or independently rerun.
