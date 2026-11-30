# Windows Active Directory Security Configuration and Vulnerability Assessment Lab

A small Windows domain that I built, scanned with Nessus, hardened and scanned again, to practise the work of a SOC analyst: how a domain is set up, how its weaknesses are found, and how they are fixed and verified.

**Full write-up:** [full-writeup.md](full-writeup.md) (every step with screenshots) | **Download:** [full-writeup.pdf](AD-Security-Lab-Report.pdf)

## The Lab

| Machine | Role | OS | IP address |
|---|---|---|---|
| Host laptop | VirtualBox and Nessus Essentials | Windows | 192.168.56.1 |
| DC01 | Domain controller for corp.lab | Windows Server 2022 | 192.168.56.10 |
| WS01 | Domain client | Windows 11 Pro | 192.168.56.102 |

Tools: VirtualBox, Active Directory, Group Policy, PowerShell, Nessus Essentials, Event Viewer.

## What I Did

### 1. Built the domain controller

I built DC01 on the Windows Server 2022 evaluation ISO in VirtualBox with two adapters: NAT for updates and Host-Only for the private lab network. I gave it a static IP (192.168.56.10) with DNS pointing to itself, then installed AD DS and promoted it to a new forest, **corp.lab**, with Install-ADDSForest. [Full details](full-writeup.md#1-building-the-domain-controller-dc01)

<img src="images/s1-fig04-dc01-is-now-a-domain-controller-and-glob.png" width="620" alt="DC01 confirmed as a domain controller and Global Catalog for corp.lab.">

*DC01 confirmed as a domain controller and Global Catalog for corp.lab.*

### 2. Created the Active Directory structure

I made a top-level **Corp** OU with Users, Workstations, Admins and Groups, four security groups (IT, HR, Finance, SOC) and eight users. Admin rights sit on a separate account, **adm.it**, so everyday users have none. Workstations has its own OU because the default Computers container cannot take Group Policies. [Full details](full-writeup.md#2-active-directory-structure)

<img src="images/s2-fig11-the-eight-users-in-the-corp-users-ou.png" width="620" alt="The eight users in the Corp > Users OU.">

*The eight users in the Corp > Users OU.*

### 3. Joined WS01 to the domain

I added a Host-Only adapter to the Windows 11 Pro client and pointed its DNS at DC01 so it could find the domain. Add-Computer with -OUPath placed it straight into the Workstations OU, and I logged in as CORP\ada.okafor. [Full details](full-writeup.md#3-joining-the-windows-11-client-to-the-domain)

<img src="images/s3-fig16-ws01-in-the-workstations-ou-in-active-di.png" width="620" alt="WS01 in the Workstations OU on DC01.">

*WS01 in the Workstations OU on DC01.*

### 4. Built and tested two Group Policies

**WS - Lock and Banner** locks idle workstations after 300 seconds and shows a legal notice at login. **User - Restrict Control Panel** blocks Control Panel for standard users. I proved both on WS01 with the banner itself, the blocked Control Panel, gpresult and a registry query (InactivityTimeoutSecs = 0x12c). [Full details](full-writeup.md#4-group-policies)

<img src="images/s4-fig23-the-logon-banner-on-ws01.png" width="620" alt="The logon banner from WS - Lock and Banner on WS01.">

*The logon banner from WS - Lock and Banner on WS01.*

### 5. Ran credentialed Nessus scans

I scanned DC01 and WS01 as adm.it. The first scan failed to authenticate because I typed CORP\adm.it in the username with the Domain field blank. Event 4625 on DC01 showed the whole string was treated as a user name that does not exist. Username adm.it with Domain corp.lab fixed it. The baseline had 57 findings on DC01 and 34 on WS01, which I grouped by root cause. [Full details](full-writeup.md#5-baseline-vulnerability-scans)

<img src="images/s5-fig37-event-4625-on-dc01-targetusername-is-cor.png" width="620" alt="Event 4625 on DC01 from the failed first scan.">

*Event 4625 on DC01 from the failed first scan.*

### 6. Fixed the findings

I patched DC01 with Windows Update (build 10.0.20348.587 to 10.0.20348.5870), pushed the WinVerifyTrust registry setting with the **Security - Cert Padding Check** GPO, restarted WS01 for its pending reboot, and fixed Intel BHI with the **Security - BHI Mitigation** GPO. [Full details](full-writeup.md#6-remediation)

<img src="images/s6-fig56-the-gpo-sits-directly-under-corp-lab-dom.png" width="620" alt="The cert padding GPO linked at the domain level, with its two registry items.">

*The cert padding GPO linked at the domain level, with its two registry items.*

### 7. Hardened passwords and account lockout

In the Default Domain Policy I raised the minimum password length from 7 to 14 and set lockout after 5 failed attempts for 10 minutes. I tested it: a short password was refused, and wrong passwords locked ada.okafor out of WS01, which logged Event 4740 on DC01. [Full details](full-writeup.md#7-password-and-account-lockout-hardening)

<img src="images/s7-fig70-event-4740-on-dc01-ada-okafor-locked-out.png" width="620" alt="Event 4740 on DC01 for the locked out account.">

*Event 4740 on DC01 for the locked out account.*

### 8. Rescanned and compared

I ran both scans again with the same credentials and settings. Both authenticated, and everything left is Info severity. Plugin 17651 confirms the new password policy. [Full details](full-writeup.md#8-results-and-conclusion)

<img src="images/s8-dc01-rescan-vulnerabilities-all-info.png" width="620" alt="DC01 rescan: 51 findings, all Info.">

*DC01 rescan: 51 findings, all Info.*

## Results

| Measure | Before | After |
|---|---|---|
| DC01 Critical / High / Medium findings | 25 / 48 / 7 | 0 / 0 / 0 |
| WS01 High / Medium findings | 2 / 1 | 0 / 0 |
| Minimum password length | 7 | 14 |
| Account lockout threshold | 0 (no lockout) | 5 |

Everything left on both machines is Info severity.

| DC01 baseline | DC01 after fixes |
|---|---|
| <img src="images/s5-fig40-auth-pass-and-the-severity-bar-after-the.png" width="100%"> | <img src="images/s6-fig64-rescan-of-dc01-on-24-november-auth-pass.png" width="100%"> |

| WS01 baseline | WS01 after fixes |
|---|---|
| <img src="images/s5-fig48-ws01-baseline-auth-pass-with-a-few-high.png" width="100%"> | <img src="images/s6-fig65-rescan-of-ws01-on-24-november-auth-pass.png" width="100%"> |

## Conclusion

I started with a plain Windows domain, scanned it, fixed what the scan found, and scanned it again. The rescans show no Critical, High or Medium findings on either machine, and the password policy now needs 14 characters and locks an account after 5 failed attempts. The lab covers each objective I set: a domain controller, an AD structure, a joined client, tested Group Policies, a credentialed vulnerability assessment, remediation and hardening, and a before and after comparison.

## What I Learned

- **Group findings by root cause.** The 57 findings on DC01 came down to four fixes, so reading them one by one would have been noise.
- **A scan that finishes is not a scan that worked.** I now check the Auth column and the credentialed checks line before I read any results. The Event 4625 log on the target is what showed me my mistake.
- **Group Policy fixes the same setting on many machines at once.** One GPO covered both DC01 and WS01.
- **Active Directory depends on DNS.** A client cannot find or join the domain until its DNS points to the domain controller.
- **A new password policy does not change existing passwords.** It only applies to new accounts and password resets, which is why I had to reset kemi.johnson's password before the length rule showed up.
- **A lockout is also a detection.** Event 4740 shows which account was locked and from which machine, which is where a SOC analyst would start.

## Limits

The after results are good, but they should be read with these limits in mind:

- **Stale plugin feed.** The plugin feed stayed at 202610172250 (17 October 2026) because the update never took effect. The baselines and the rescans used the same feed, so the comparison is fair, but checks published after that date were not run.
- **Detection by version.** Nessus mostly compares version numbers and does not test whether a flaw can be exploited, so a clean scan means the checks passed, not that the machine is untouchable.
- **No exported reports.** Nessus Essentials cannot export reports, so the evidence is screenshots and my own tables.
- **Domain Admin as the scan account.** I used adm.it, a Domain Admin, to keep the credentialed scans simple. In a real environment I would use a dedicated account with only the rights the scan needs.
- **Existing passwords.** The new policy only applies when a password is created or changed, so existing passwords stay until they are reset.
- **Informational items left alone.** I did not change items such as LLMNR, which Nessus reports as Info.
