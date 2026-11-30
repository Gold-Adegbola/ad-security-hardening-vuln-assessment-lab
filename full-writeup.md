# Windows Active Directory Security Configuration and Vulnerability Assessment Lab

Full write-up | By Gold Adegbola

[project summary](README.md)

## Contents

- [Introduction](#introduction)
- [Lab Overview](#lab-overview)
- [1. Building the Domain Controller (DC01)](#1-building-the-domain-controller-dc01)
- [2. Active Directory Structure](#2-active-directory-structure)
- [3. Joining the Windows 11 Client to the Domain](#3-joining-the-windows-11-client-to-the-domain)
- [4. Group Policies](#4-group-policies)
- [5. Baseline Vulnerability Scans](#5-baseline-vulnerability-scans)
- [6. Remediation](#6-remediation)
- [7. Password and Account Lockout Hardening](#7-password-and-account-lockout-hardening)
- [8. Results and Conclusion](#8-results-and-conclusion)

## Introduction

This project is a small Active Directory environment that I built, scanned with Nessus, hardened and scanned again. I built it to practise the work a SOC analyst sees every day: how a Windows domain is set up, how its weaknesses are found, and how they are fixed and checked.

My objectives were to:

- build a Windows Server domain controller
- create an Active Directory structure with OUs, groups and users
- join a Windows 11 Pro client to the domain
- configure and test Group Policies
- run a credentialed Nessus vulnerability assessment
- remediate the findings, harden passwords and account lockout, rescan and compare

The sections follow that order. Every claim is backed by a screenshot from the lab.

## Lab Overview

| Machine | Role | OS | IP address |
|---|---|---|---|
| Host laptop | Runs VirtualBox and Nessus Essentials | Windows | 192.168.56.1 |
| DC01 | Domain controller for corp.lab | Windows Server 2022 | 192.168.56.10 (static) |
| WS01 | Domain client | Windows 11 Pro | 192.168.56.102 (DHCP) |

All three sit on a VirtualBox Host-Only network, 192.168.56.0/24, so the lab traffic stays private. The domain is **corp.lab**. The admin account used for management and scanning is **adm.it**, and the test user used in most examples is **ada.okafor**.

## 1. Building the Domain Controller (DC01)

The domain controller (DC) is the most important machine in the project. It:

- holds the master list of every user, group, computer and policy
- decides who is allowed to log in and what they can do
- holds the Group Policies and sends them to every computer in the domain

Active Directory Domain Services only runs on Windows Server, so a Windows 11 machine cannot do this job. I used the free 180-day Windows Server 2022 evaluation ISO from the Microsoft Evaluation Center, which is enough for a lab.

### 1.1 Creating the VM

I created a new VM in VirtualBox with the settings below and installed **Standard Evaluation (Desktop Experience)**, because I wanted the graphical tools (Server Manager, Group Policy Management) for later sections.

| Setting | Value |
|---|---|
| Name | DC01 |
| ISO | Windows Server 2022 evaluation |
| Memory / CPU | 2048 MB / 2 CPUs |
| Disk | 40 GB, dynamically allocated |
| Adapter 1 | NAT (internet and updates) |
| Adapter 2 | Host-Only (private lab network) |

![DC01 up and running: Server Manager on the fresh Windows Server 2022 install.](images/s1-fig01-dc01-up-and-running-server-manager-on-th.png)

*Figure 1. DC01 up and running: Server Manager on the fresh Windows Server 2022 install.*

### 1.2 Two Network Adapters

DC01 has two adapters for two different jobs. **NAT** gives it internet access for Windows updates. **Host-Only** is the private network where DC01, WS01 and the Nessus laptop can talk to each other without being exposed to my home network.

### 1.3 Fixed IP Address and DNS

VirtualBox's DHCP had given the Host-Only adapter (Ethernet 2) the address 192.168.56.101. I replaced it with a static address, and pointed the server's DNS at itself. The reasons:

- **A DC needs an address that never changes.** Clients, policies and Nessus all find it by IP, and a DHCP lease can change.
- **Active Directory depends on DNS.** Computers find the domain controller through DNS records, and the DC creates those records itself, so it must use its own DNS server.
- **No default gateway** on this adapter because the network is private. Internet traffic uses the NAT adapter.
- **NAT adapter set not to register in DNS,** so the DC does not publish its NAT address (10.0.2.15), which the client cannot reach.

```powershell
Set-NetIPInterface -InterfaceAlias "Ethernet 2" -Dhcp Disabled
Remove-NetIPAddress -InterfaceAlias "Ethernet 2" -AddressFamily IPv4 -Confirm:$false
New-NetIPAddress -InterfaceAlias "Ethernet 2" -IPAddress 192.168.56.10 -PrefixLength 24
Set-DnsClientServerAddress -InterfaceAlias "Ethernet 2" -ServerAddresses 192.168.56.10
Set-DnsClient -InterfaceAlias "Ethernet" -RegisterThisConnectionsAddress $false
```

![Ethernet 2 now has the static address 192.168.56.10 with no default gateway.](images/s1-fig02-ethernet-2-now-has-the-static-address-19.png)

*Figure 2. Ethernet 2 now has the static address 192.168.56.10 with no default gateway.*

### 1.4 Renaming the Server

I renamed the server to DC01 before promoting it. Windows gives a random name by default, and a domain controller's name becomes part of its identity and DNS records. Renaming a DC after promotion is harder, so it is cleaner to do it first. DC01 also follows a simple, readable naming pattern for the rest of the lab (WS01 is the client).

```powershell
Rename-Computer -NewName DC01 -Restart
```

### 1.5 Installing Active Directory Domain Services

Installing the role only adds the AD DS files and management tools. It does not make the server a domain controller yet.

```powershell
Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
```

![AD DS role installed (Success: True).](images/s1-fig03-ad-ds-role-installed-success-true.png)

*Figure 3. AD DS role installed (Success: True).*

### 1.6 Promoting the Server to a Domain Controller

Promotion turns the server into a domain controller. I used **Install-ADDSForest** because this is the first domain of a brand new forest. The other two commands are for adding to an existing environment: Install-ADDSDomain creates a child domain, and Install-ADDSDomainController adds another DC to an existing domain.

```powershell
Install-ADDSForest -DomainName "corp.lab" -DomainNetbiosName "CORP" -InstallDns
```

- **-DomainName corp.lab:** the domain name. .lab is not a real internet domain, so it cannot clash with a public website.
- **-DomainNetbiosName CORP:** the short legacy name used when logging in, as in CORP\Administrator.
- **-InstallDns:** installs DNS on the DC so it can serve the records AD needs.

The command asks for a **DSRM password** (Directory Services Restore Mode), a separate recovery password for repairing the AD database. When the promotion finished the server restarted by itself, and I logged back in as **CORP\Administrator**. Afterwards I confirmed the promotion with two commands.

```powershell
Get-ADDomainController | Select-Object Name, Domain, Forest, IPv4Address,
    IsGlobalCatalog, OperatingSystem
Get-ADForest | Select-Object Name, ForestMode, RootDomain, Domains
```

![DC01 is now a domain controller and Global Catalog for the corp.lab forest.](images/s1-fig04-dc01-is-now-a-domain-controller-and-glob.png)

*Figure 4. DC01 is now a domain controller and Global Catalog for the corp.lab forest.*

### 1.7 Verifying the Domain Controller

I checked the domain from PowerShell, then looked at Server Manager. AD DS, DNS and File and Storage Services all showed green.

```powershell
Get-ADDomain | Select-Object Name, DNSRoot, NetBIOSName, DomainMode
```

![Domain details returned by Get-ADDomain.](images/s1-fig05-domain-details-returned-by-get-addomain.png)

*Figure 5. Domain details returned by Get-ADDomain.*

![Server Manager after promotion: AD DS, DNS and File and Storage Services are green.](images/s1-fig06-server-manager-after-promotion-ad-ds-dns.png)

*Figure 6. Server Manager after promotion: AD DS, DNS and File and Storage Services are green.*

## 2. Active Directory Structure

With DC01 running, the next job was to give the domain a structure: where objects live, who belongs to which team, and who has admin rights. Doing this properly matters because Group Policy, permissions and later the scan results all depend on it. I built it with both PowerShell and the Active Directory Users and Computers (ADUC) console.

### 2.1 Organizational Units

An OU (Organizational Unit) is a folder inside the domain that holds users, groups and computers. Its real value is that a Group Policy can be linked to it. I created one top-level OU called **Corp** with four child OUs:

| OU | What it holds |
|---|---|
| Users | The standard staff accounts |
| Workstations | Domain-joined client computers |
| Admins | The separate administrator account |
| Groups | The security groups |

**Why a top-level OU:** Corp keeps everything I create in one place, separate from the built-in containers that Windows creates (Users, Computers and so on). It works like a company root, so I can manage, link policies to and delegate control of the whole structure from a single point.

![Creating the Corp OU and its four child OUs.](images/s2-fig07-creating-the-corp-ou-and-its-four-child.png)

*Figure 7. Creating the Corp OU and its four child OUs.*

### 2.2 Security Groups

Groups are for permissions: instead of giving access to people one by one, I give it to a group and add people to it. I created four Global security groups in the Groups OU, one for each team: **IT, HR, Finance** and **SOC**.

![Creating the four security groups.](images/s2-fig08-creating-the-four-security-groups.png)

*Figure 8. Creating the four security groups.*

![The groups in the Groups OU.](images/s2-fig09-the-groups-in-the-groups-ou.png)

*Figure 9. The groups in the Groups OU.*

### 2.3 User Accounts

I created eight standard users in the Users OU, two per team, and added each to their team's group. Logins follow a simple *first.last* pattern, for example ada.okafor. Each account was created enabled, with a lab password set at creation. The HR, Finance and SOC users came from a PowerShell script. I left the IT users (ada.okafor and tunde.bello) out of it and created them in the ADUC console instead, so I practised both methods.

| Team (group) | Users |
|---|---|
| IT | ada.okafor, tunde.bello |
| HR | chidi.eze, amaka.obi |
| Finance | femi.adeyemi, zainab.musa |
| SOC | ife.balogun, kemi.johnson |

![Creating users and adding them to their team groups.](images/s2-fig10-creating-users-and-adding-them-to-their.png)

*Figure 10. Creating users and adding them to their team groups.*

![The eight users in the Corp > Users OU.](images/s2-fig11-the-eight-users-in-the-corp-users-ou.png)

*Figure 11. The eight users in the Corp > Users OU.*

### 2.4 A Separate Admin Account

I made a separate account, **adm.it** (display name IT Admin), in the Admins OU and added it to **Domain Admins**. Admin rights stay on this one account, so the everyday users have none and a stolen everyday login cannot change the domain. This is the least-privilege idea, and it is also the account I used later to run the credentialed Nessus scans.

![Creating adm.it and adding it to Domain Admins.](images/s2-fig12-creating-adm-it-and-adding-it-to-domain.png)

*Figure 12. Creating adm.it and adding it to Domain Admins.*

![IT Admin (adm.it) in the Admins OU.](images/s2-fig13-it-admin-adm-it-in-the-admins-ou.png)

*Figure 13. IT Admin (adm.it) in the Admins OU.*

### 2.5 Why Computers Get Their Own OU

Windows already has a default **Computers** container, but I created a separate **Workstations** OU for the client machines. The reason is that the default Computers container is a plain container, not an OU, so I cannot link a Group Policy to it. A computer that lands there only receives the domain-wide policies. With my own OU I can link policies that apply to workstations only, such as the lock screen and login banner policy in Section 4. When WS01 joins the domain I place its computer account straight into this OU.

### 2.6 Verifying the Structure

I checked the result from PowerShell: the OUs, the nine enabled accounts (eight users plus adm.it) and the members of the IT group.

![OUs, enabled users and IT group members returned from PowerShell.](images/s2-fig14-ous-enabled-users-and-it-group-members-r.png)

*Figure 14. OUs, enabled users and IT group members returned from PowerShell.*

## 3. Joining the Windows 11 Client to the Domain

A domain is only useful when computers belong to it. WS01 is my Windows 11 Pro client. Joining it to corp.lab means DC01 controls who can log in and which policies the machine receives. Windows 11 Home cannot join a domain, which is why I used Pro.

### 3.1 Two Network Adapters on WS01

WS01 started with one adapter (NAT). I added a second one set to **Host-Only**, the same private network as DC01 (see Section 1.2), so the two machines can reach each other. Each VM gets its own isolated NAT, so NAT alone cannot do this. I kept NAT so WS01 can still download Windows updates.

### 3.2 Pointing WS01 DNS at the Domain Controller

To join a domain, a computer has to find the domain controller, and it does that through DNS records that only DC01 holds. So I set the DNS server on both WS01 adapters to DC01's address (192.168.56.10). If it kept using the default DNS, it would not even be able to resolve corp.lab. I confirmed it with **nslookup corp.lab**, which answered from DC01.

![Both adapters pointed at DC01, and nslookup resolves corp.lab to 192.168.56.10.](images/s3-fig15-both-adapters-pointed-at-dc01-and-nslook.png)

*Figure 15. Both adapters pointed at DC01, and nslookup resolves corp.lab to 192.168.56.10.*

### 3.3 Joining the Domain into the Workstations OU

I joined WS01 to corp.lab with **Add-Computer**. The **-OUPath** option places the computer account straight into the Workstations OU, instead of the default Computers container (the reason is in Section 2). It asks for the credentials of a domain account allowed to join computers, then restarts WS01.

```powershell
Add-Computer -DomainName corp.lab `
    -OUPath "OU=Workstations,OU=Corp,DC=corp,DC=lab" `
    -Credential (Get-Credential) -Restart
```

As proof, WS01 appears under Corp > Workstations on DC01, and PowerShell shows its full path and that the account is enabled.

![WS01 in the Workstations OU in Active Directory Users and Computers.](images/s3-fig16-ws01-in-the-workstations-ou-in-active-di.png)

*Figure 16. WS01 in the Workstations OU in Active Directory Users and Computers.*

![Get-ADComputer shows WS01 at CN=WS01,OU=Workstations,OU=Corp,DC=corp,DC=lab.](images/s3-fig17-get-adcomputer-shows-ws01-at-cn-ws01-ou.png)

*Figure 17. Get-ADComputer shows WS01 at CN=WS01,OU=Workstations,OU=Corp,DC=corp,DC=lab.*

### 3.4 Logging In with a Domain Account

After the restart I signed in to WS01 as **CORP\ada.okafor**, one of the users from the Users OU. The sign-in screen shows **Sign in to: CORP**, and Settings shows the account as CORP\ada.okafor. A successful login means WS01 trusts the domain and DC01 is checking the password.

![The WS01 sign-in screen with CORP\ada.okafor and Sign in to: CORP.](images/s3-fig18-the-ws01-sign-in-screen-with-corp-ada-ok.png)

*Figure 18. The WS01 sign-in screen with CORP\ada.okafor and Sign in to: CORP.*

![Settings on WS01 showing the signed-in account CORP\ada.okafor.](images/s3-fig19-settings-on-ws01-showing-the-signed-in-a.png)

*Figure 19. Settings on WS01 showing the signed-in account CORP\ada.okafor.*

## 4. Group Policies

A Group Policy Object (GPO) is a set of settings that DC01 pushes to computers and users automatically. It is how a domain is secured at scale: I set a rule once and every machine or account in that OU gets it. I created two GPOs with the Group Policy Management console (Server Manager > Tools > Group Policy Management), under Forest: corp.lab > Domains > corp.lab > Corp.

### 4.1 Computer Settings vs User Settings

The two policies are linked to different OUs on purpose, because Group Policy has two halves:

- **Computer Configuration** applies to the machine no matter who logs in, so it is linked to the **Workstations** OU.
- **User Configuration** follows the user to any computer they sign in to, so it is linked to the **Users** OU.

![Group Policy Management: both GPOs under their OUs, with WS - Lock and Banner linked to Workstations.](images/s4-fig20-group-policy-management-both-gpos-under.png)

*Figure 20. Group Policy Management: both GPOs under their OUs, with WS - Lock and Banner linked to Workstations.*

### 4.2 Policy 1: WS - Lock and Banner (Workstations OU)

This policy locks an idle workstation and shows a legal notice before login. Both settings are under Computer Configuration > Policies > Windows Settings > Security Settings > Local Policies > Security Options.

| Setting | Value |
|---|---|
| Interactive logon: Machine inactivity limit | 300 seconds (5 minutes) |
| Interactive logon: Message title for users attempting to log on | Authorized Use Only |
| Interactive logon: Message text for users attempting to log on | This system is for authorized users only. Activity may be monitored. |

![Settings of WS - Lock and Banner: banner title and text, and the 300-second inactivity limit.](images/s4-fig21-settings-of-ws-lock-and-banner-banner-ti.png)

*Figure 21. Settings of WS - Lock and Banner: banner title and text, and the 300-second inactivity limit.*

### 4.3 Policy 2: User - Restrict Control Panel (Users OU)

This policy stops standard users from changing system settings. The setting is under User Configuration > Policies > Administrative Templates > Control Panel: **Prohibit access to Control Panel and PC settings = Enabled**.

![Settings of User - Restrict Control Panel, linked to Users: Prohibit access to Control Panel and PC settings = Enabled.](images/s4-fig22-settings-of-user-restrict-control-panel.png)

*Figure 22. Settings of User - Restrict Control Panel, linked to Users: Prohibit access to Control Panel and PC settings = Enabled.*

### 4.4 Testing the Policies on WS01

I tested both policies on WS01 by signing in as **ada.okafor**, who is in the IT group and the Users OU. Three things proved they worked:

1. **The banner** appeared at the sign-in screen, before I entered a password.
2. **Control Panel was blocked.** Windows showed a message that the operation was cancelled due to restrictions in effect on the computer.
3. **gpresult /r** listed User - Restrict Control Panel under the applied policies for the user.

![The logon banner on WS01.](images/s4-fig23-the-logon-banner-on-ws01.png)

*Figure 23. The logon banner on WS01.*

![Control Panel blocked for ada.okafor.](images/s4-fig24-control-panel-blocked-for-ada-okafor.png)

*Figure 24. Control Panel blocked for ada.okafor.*

![gpresult /r on WS01 for CORP\ada.okafor: User - Restrict Control Panel applied from DC01.corp.lab.](images/s4-fig25-gpresult-r-on-ws01-for-corp-ada-okafor-u.png)

*Figure 25. gpresult /r on WS01 for CORP\ada.okafor: User - Restrict Control Panel applied from DC01.corp.lab.*

### 4.5 Proving the Lock Timeout

The 5-minute lock did fire when I waited, but a lock screen does not prove where it came from. So I used evidence instead. In an elevated prompt on WS01, **gpresult /r /scope computer** showed WS01 in OU=Workstations,OU=Corp with WS - Lock and Banner applied from DC01.corp.lab. A registry query then showed the value Windows actually received: **InactivityTimeoutSecs = 0x12c**, which is 300 seconds.

![Computer-side policies applied from DC01: WS - Lock and Banner and the Default Domain Policy.](images/s4-fig26-computer-side-policies-applied-from-dc01.png)

*Figure 26. Computer-side policies applied from DC01: WS - Lock and Banner and the Default Domain Policy.*

![The inactivity limit as set on WS01: 0x12c, which is 300 seconds.](images/s4-fig27-the-inactivity-limit-as-set-on-ws01-0x12.png)

*Figure 27. The inactivity limit as set on WS01: 0x12c, which is 300 seconds.*

## 5. Baseline Vulnerability Scans

With the domain built and the two Group Policies tested, I ran Nessus Essentials against both machines to get a baseline: a record of the weaknesses before any hardening, so the later fixes can be measured against it. Nessus runs on my laptop (192.168.56.1) and reaches the VMs over the Host-Only network. I ran **credentialed** scans with the adm.it account, because a scan that can log in sees patch levels, registry values and policies from the inside, which an unauthenticated scan cannot.

### 5.1 Preparing the Targets

Nessus reads a Windows machine over SMB (TCP 445) and queries its registry remotely, so both had to be possible. I enabled the **File and Printer Sharing** rule group in the Windows firewall, which opens SMB (TCP 445) so Nessus can connect.

```powershell
Enable-NetFirewallRule -DisplayGroup "File and Printer Sharing"
```

![File and Printer Sharing rules enabled in Windows Defender Firewall.](images/s5-fig28-file-and-printer-sharing-rules-enabled-i.png)

*Figure 28. File and Printer Sharing rules enabled in Windows Defender Firewall.*

Both machines report their network as DomainAuthenticated, so the Domain profile rules apply. The Remote Registry service was stopped on both. I did not start it myself: the scan setting *Start the Remote Registry service during the scan* lets Nessus start it when needed.

![WS01: both adapters are DomainAuthenticated, and Remote Registry is stopped (Manual).](images/s5-fig29-ws01-both-adapters-are-domainauthenticat.png)

*Figure 29. WS01: both adapters are DomainAuthenticated, and Remote Registry is stopped (Manual).*

![DC01: Remote Registry is stopped (Automatic).](images/s5-fig30-dc01-remote-registry-is-stopped-automati.png)

*Figure 30. DC01: Remote Registry is stopped (Automatic).*

From my laptop I confirmed that port 445 was reachable on both machines.

![Port 445 reachable on WS01 and DC01 (TcpTestSucceeded : True).](images/s5-fig31-port-445-reachable-on-ws01-and-dc01-tcpt.png)

*Figure 31. Port 445 reachable on WS01 and DC01 (TcpTestSucceeded : True).*

**Note:** Nessus detects most of what it reports by version number, such as a file or build that is older than the patched one. It does not test whether the flaw can actually be exploited, so every finding here means "this version is known to be vulnerable".

### 5.2 The First Scan Failed

I created a Basic Network Scan named **Baseline - DC01** for 192.168.56.10.

![New Basic Network Scan with the target 192.168.56.10.](images/s5-fig32-new-basic-network-scan-with-the-target-1.png)

*Figure 32. New Basic Network Scan with the target 192.168.56.10.*

In the Windows credentials I entered the username as **CORP\adm.it** and left the Domain field blank, assuming Nessus would split the domain and user the way Windows does.

![Credentials used for the first scan: username CORP\adm.it, Domain empty.](images/s5-fig33-credentials-used-for-the-first-scan-user.png)

*Figure 33. Credentials used for the first scan: username CORP\adm.it, Domain empty.*

The scan ran for 16 minutes and looked normal, but the Hosts view showed **Auth: Fail**. It returned only 25 findings, all Info, with no Critical, High or Medium results.

![Auth: Fail on the first run.](images/s5-fig34-auth-fail-on-the-first-run.png)

*Figure 34. Auth: Fail on the first run.*

Failure findings gave it away: **Target Credential Status by Authentication Protocol - Failure for Provided Credentials** (plugin 104410) listed SMB, port 445 and the user CORP\adm.it. Its details held two SMB errors. *smb_negotiate_protocol() failed* is Nessus trying SMBv1 first, which a current Windows Server does not offer, so I treated it as noise. *smb2_session_setup() failed* was the real one: the server refused the login.

![Plugin 104410 details: unable to log in over SMB as CORP\adm.it, smb2_session_setup() failed.](images/s5-fig35-plugin-104410-details-unable-to-log-in-o.png)

*Figure 35. Plugin 104410 details: unable to log in over SMB as CORP\adm.it, smb2_session_setup() failed.*

**Was it the account?** I tested the same login outside Nessus, from my laptop, and it worked, so adm.it and its password were valid. (The first "invalid" line is Windows trying my laptop login before it asks for the adm.it password.)

```powershell
net use \\192.168.56.10\ADMIN$ /user:CORP\adm.it
```

![The same account logging in successfully outside Nessus.](images/s5-fig36-the-same-account-logging-in-successfully.png)

*Figure 36. The same account logging in successfully outside Nessus.*

**What did DC01 say?** A failed login is also logged on the target. In Event Viewer, under Windows Logs > Security, I filtered for Event ID 4625 (an account failed to log on):

- **Account Name:** CORP\adm.it
- **Status / Sub Status:** 0xC000006D / 0xC0000064, which means the user name does not exist
- **Logon Type 3 (network), NTLM**, from 192.168.56.1, my laptop running Nessus

![Event 4625 on DC01: TargetUserName is CORP\adm.it.](images/s5-fig37-event-4625-on-dc01-targetusername-is-cor.png)

*Figure 37. Event 4625 on DC01: TargetUserName is CORP\adm.it.*

![Event 4625: status 0xc000006d and sub status 0xc0000064 (workstation name hidden).](images/s5-fig38-event-4625-status-0xc000006d-and-sub-sta.png)

*Figure 38. Event 4625: status 0xc000006d and sub status 0xc0000064 (workstation name hidden).*

DC01 received the whole string CORP\adm.it as the user name and found no account with that name. The password was never the problem. The net use test worked because Windows splits the domain and user before sending them, while Nessus sent the text exactly as typed because the Domain field was empty.

**The fix:** Username **adm.it** and Domain **corp.lab**. The next scan authenticated.

![Corrected credentials: Username adm.it, Domain corp.lab.](images/s5-fig39-corrected-credentials-username-adm-it-do.png)

*Figure 39. Corrected credentials: Username adm.it, Domain corp.lab.*

![Auth: Pass and the severity bar after the fix.](images/s5-fig40-auth-pass-and-the-severity-bar-after-the.png)

*Figure 40. Auth: Pass and the severity bar after the fix.*

![Scan Information: Credentialed checks : yes, as 'corp.lab\adm.it' via SMB.](images/s5-fig41-scan-information-credentialed-checks-yes.png)

*Figure 41. Scan Information: Credentialed checks : yes, as 'corp.lab\adm.it' via SMB.*

|  | First run | After the fix |
|---|---|---|
| Username / Domain | CORP\adm.it / blank | adm.it / corp.lab |
| Auth | Fail | Pass |
| Credentialed checks | No, login failed | Yes, as corp.lab\adm.it via SMB |
| Findings | 25, all Info | 57, including Critical, High and Medium |

**Lesson:** a scan that finishes is not a scan that worked. I now check the Auth column and Scan Information before reading any results.

### 5.3 Baseline Results: DC01

The credentialed scan ran for 20 minutes. The Hosts view showed **25 Critical, 48 High, 7 Medium and 229 Info** results, grouped into 57 findings. Reading them one by one would be noise, so I grouped them by root cause. Almost all of the serious ones came from the same place: the Windows Server 2022 evaluation ISO is an older build, so it was missing months of updates.

| Root cause | What Nessus reported | Fix |
|---|---|---|
| Missing Windows cumulative updates | 29 findings (10 Critical, 18 High, 1 Medium); ntoskrnl.exe 10.0.20348.587 | Windows Update |
| Missing .NET Framework updates | 21 findings (3 Critical, the rest High and below) | Windows Update |
| WinVerifyTrust signature check (CVE-2013-3900) | High, plugin 166555: EnableCertPaddingCheck not set | Registry setting via GPO |
| Weak default password policy | Info, plugin 17651: minimum length 7, no lockout (threshold 0) | Password and lockout policy |
| Outdated curl | 1 finding, CVE-2022-43552, plugin 171859 | Patched with the updates |

**Windows updates.** The largest group is named Microsoft Azure Stack HCI (Multiple Issues), because those cumulative updates also cover Windows Server 2022. It holds 29 findings, from October 2024 up to October 2026. Opening one shows the proof: ntoskrnl.exe is at 10.0.20348.587 and should be 10.0.20348.5756 or later.

![The Windows cumulative update group: 29 findings.](images/s5-fig42-the-windows-cumulative-update-group-29-f.png)

*Figure 42. The Windows cumulative update group: 29 findings.*

![Plugin 365470 (KB5126655): ntoskrnl.exe is at 10.0.20348.587, should be 10.0.20348.5756.](images/s5-fig43-plugin-365470-kb5126655-ntoskrnl-exe-is.png)

*Figure 43. Plugin 365470 (KB5126655): ntoskrnl.exe is at 10.0.20348.587, should be 10.0.20348.5756.*

**.NET Framework.** A second group of 21 findings covers missing .NET updates, from April 2022 to October 2026.

![The .NET Framework group: 21 findings.](images/s5-fig44-the-net-framework-group-21-findings.png)

*Figure 44. The .NET Framework group: 21 findings.*

**WinVerifyTrust.** This High finding (plugin 166555, CVE-2013-3900) is not a missing update but a missing registry value, EnableCertPaddingCheck, under both the 64-bit and 32-bit Cryptography paths.

![WinVerifyTrust: EnableCertPaddingCheck is not present in the registry.](images/s5-fig45-winverifytrust-enablecertpaddingcheck-is.png)

*Figure 45. WinVerifyTrust: EnableCertPaddingCheck is not present in the registry.*

**Password policy.** Plugin 17651 reads the policy as Windows has it. I left it at the default on purpose so the baseline had something to flag: a minimum length of only 7 and no lockout (threshold 0).

![Baseline password policy: minimum length 7, lockout threshold 0.](images/s5-fig46-baseline-password-policy-minimum-length.png)

*Figure 46. Baseline password policy: minimum length 7, lockout threshold 0.*

**Remediations.** Nessus's Remediations tab sums it all up in five actions: the .NET Framework October 2026 updates (59 vulnerabilities), KB5048800 (47), KB5126655 (29), KB5013630 (1) and the curl upgrade (1).

![Remediations tab for DC01: five actions.](images/s5-fig47-remediations-tab-for-dc01-five-actions.png)

*Figure 47. Remediations tab for DC01: five actions.*

### 5.4 Baseline Results: WS01

I scanned WS01 (192.168.56.102) the same way, with Auth: Pass. The scan ran for 27 minutes and returned 34 findings, mostly Info. There was far less to report, and no missing Windows updates.

![WS01 baseline: Auth Pass, with a few High and Medium findings among the Info results.](images/s5-fig48-ws01-baseline-auth-pass-with-a-few-high.png)

*Figure 48. WS01 baseline: Auth Pass, with a few High and Medium findings among the Info results.*

- **WinVerifyTrust, CVE-2013-3900 (High):** the same registry finding as on DC01.
- **Reboot Required (High, plugin 35453):** a pending restart, fixed by restarting WS01.
- **Intel BHI, CVE-2022-0001 (Medium, plugin 302873):** a speculative execution setting that is not set in the registry.

![Reboot Required: Component Based Servicing says a reboot is pending.](images/s5-fig49-reboot-required-component-based-servicin.png)

*Figure 49. Reboot Required: Component Based Servicing says a reboot is pending.*

![Intel BHI: FeatureSettingsOverrideMask and FeatureSettingsOverride are Not Set.](images/s5-fig50-intel-bhi-featuresettingsoverridemask-an.png)

*Figure 50. Intel BHI: FeatureSettingsOverrideMask and FeatureSettingsOverride are Not Set.*

## 6. Remediation

The baseline scans gave me a clear list of root causes, so the fixes are short. Each one is matched to a finding from Section 5.

| Finding | Fix | Applied to |
|---|---|---|
| Missing Windows and .NET updates | Windows Update | DC01 |
| WinVerifyTrust, CVE-2013-3900 (High) | Registry setting through a GPO | DC01 and WS01 |
| Reboot Required (High) | Restart | WS01 |
| Intel BHI, CVE-2022-0001 (Medium) | Registry setting through a GPO | DC01 and WS01 |
| Weak password policy, no lockout | Password and lockout policy (Section 7) | Domain |

### 6.1 Patching DC01

Most of the serious findings came from DC01 running the older evaluation build. Before patching I recorded the build number, so I had proof of the starting point: ntoskrnl.exe at **10.0.20348.587**. Nessus said it needed 10.0.20348.5756 or later to clear the October 2026 update (KB5126655).

![DC01 build before patching: 10.0.20348.587.](images/s6-fig51-dc01-build-before-patching-10-0-20348-58.png)

*Figure 51. DC01 build before patching: 10.0.20348.587.*

I then ran Windows Update on DC01. The first round offered the Defender definitions, the Malicious Software Removal Tool, the October 2026 .NET Framework cumulative update (KB5128928) and the September 2026 cumulative update (KB5122882).

![Windows Update on DC01 before installing: four updates pending.](images/s6-fig52-windows-update-on-dc01-before-installing.png)

*Figure 52. Windows Update on DC01 before installing: four updates pending.*

After the first round the build was 10.0.20348.5622, the September level, which was still below the 5756 that Nessus needs. So I ran Windows Update again until nothing more was offered. The final build was **10.0.20348.5870**, which includes the November 2026 cumulative update (KB5131090).

![DC01 build after the first round of updates: 10.0.20348.5622.](images/s6-fig53-dc01-build-after-the-first-round-of-upda.png)

*Figure 53. DC01 build after the first round of updates: 10.0.20348.5622.*

![DC01 final build: 10.0.20348.5870.](images/s6-fig54-dc01-final-build-10-0-20348-5870.png)

*Figure 54. DC01 final build: 10.0.20348.5870.*

![DC01 update history listing KB5131090, KB5122882 and KB5128928.](images/s6-fig55-dc01-update-history-listing-kb5131090-kb.png)

*Figure 55. DC01 update history listing KB5131090, KB5122882 and KB5128928.*

The updates also took care of the outdated curl finding, since it ships with Windows.

### 6.2 Fixing WinVerifyTrust with a Group Policy

WinVerifyTrust (CVE-2013-3900) is not a missing update. It is a registry value, **EnableCertPaddingCheck**, that has to be switched on. Both DC01 and WS01 had the finding, so instead of editing two registries by hand I used one GPO linked at the domain level. Both machines inherit from the domain: DC01 through the Domain Controllers OU and WS01 through the Workstations OU.

In Group Policy Management I created a GPO named **Security - Cert Padding Check** and added two registry items under Computer Configuration > Preferences > Windows Settings > Registry. Nessus names two paths, the 64-bit one and the 32-bit (Wow6432Node) one, so there is one item for each:

| Field | Item 1 | Item 2 |
|---|---|---|
| Action | Update | Update |
| Hive | HKEY_LOCAL_MACHINE | HKEY_LOCAL_MACHINE |
| Key path | Software\Microsoft\Cryptography\Wintrust\Config | Software\Wow6432Node\Microsoft\Cryptography\Wintrust\Config |
| Value name | EnableCertPaddingCheck | EnableCertPaddingCheck |
| Value type | REG_SZ | REG_SZ |
| Value data | 1 | 1 |

![The GPO sits directly under corp.lab (domain-level link) and holds two registry items, both with the Update action.](images/s6-fig56-the-gpo-sits-directly-under-corp-lab-dom.png)

*Figure 56. The GPO sits directly under corp.lab (domain-level link) and holds two registry items, both with the Update action.*

![Item 1: the 64-bit key path.](images/s6-fig57-item-1-the-64-bit-key-path.png)

*Figure 57. Item 1: the 64-bit key path.*

![Item 2: the Wow6432Node key path (end of the path shown).](images/s6-fig58-item-2-the-wow6432node-key-path-end-of-t.png)

*Figure 58. Item 2: the Wow6432Node key path (end of the path shown).*

I did not wait for the normal refresh. I ran **gpupdate /force** on each machine, then checked the value with **reg query**. On both DC01 and WS01 it returned **EnableCertPaddingCheck REG_SZ 1**.

![DC01: gpupdate /force, then reg query returns REG_SZ 1.](images/s6-fig59-dc01-gpupdate-force-then-reg-query-retur.png)

*Figure 59. DC01: gpupdate /force, then reg query returns REG_SZ 1.*

![WS01: the same check returns REG_SZ 1.](images/s6-fig60-ws01-the-same-check-returns-reg-sz-1.png)

*Figure 60. WS01: the same check returns REG_SZ 1.*

### 6.3 Restarting WS01

WS01's High finding, **Windows Update Reboot Required**, only needed a restart so the pending changes could take effect. It also helped apply the new policy settings.

### 6.4 Intel BHI

After the first rescan, one Medium finding was still left on both machines: **Intel BHI (CVE-2022-0001)**, a speculative execution mitigation that was not set in the registry. I chose to fix it instead of accepting the risk. The method is the same as for WinVerifyTrust: one GPO, **Security - BHI Mitigation**, with two registry items (Action: Update), linked at the domain. The values come from the recommended settings in the Nessus plugin output.

| Field | Item 1 | Item 2 |
|---|---|---|
| Key path | SYSTEM\CurrentControlSet\Control\Session Manager\Memory Management | Same key |
| Value name | FeatureSettingsOverrideMask | FeatureSettingsOverride |
| Value type | REG_DWORD | REG_DWORD |
| Value data | 3 | 0x00800000 (8388608) |

![WS01 plugin 302873 output: the recommended values for FeatureSettingsOverrideMask and FeatureSettingsOverride.](images/s6-fig61-ws01-plugin-302873-output-the-recommende.png)

*Figure 61. WS01 plugin 302873 output: the recommended values for FeatureSettingsOverrideMask and FeatureSettingsOverride.*

![The Security - BHI Mitigation GPO settings: two registry items, both with the Update action.](images/s6-fig62-the-security-bhi-mitigation-gpo-settings.png)

*Figure 62. The Security - BHI Mitigation GPO settings: two registry items, both with the Update action.*

![DC01 after the policy applied: FeatureSettingsOverride 0x800000 and FeatureSettingsOverrideMask 0x3.](images/s6-fig63-dc01-after-the-policy-applied-featureset.png)

*Figure 63. DC01 after the policy applied: FeatureSettingsOverride 0x800000 and FeatureSettingsOverrideMask 0x3.*

### 6.5 Result After the Fixes

With the updates installed, both GPOs applied and WS01 restarted, I rescanned both machines on 24 November with the same credentials and the same scan settings. Both scans finished with **Auth: Pass**, and the severity bar on each host shows only Info findings: **DC01 went from 25 Critical, 48 High and 7 Medium to none**, and **WS01 lost its 2 High and 1 Medium**. The full before and after comparison is in Section 8.

![Rescan of DC01 on 24 November: Auth Pass, 233 findings on the host, all Info.](images/s6-fig64-rescan-of-dc01-on-24-november-auth-pass.png)

*Figure 64. Rescan of DC01 on 24 November: Auth Pass, 233 findings on the host, all Info.*

![Rescan of WS01 on 24 November: Auth Pass, 105 findings on the host, all Info.](images/s6-fig65-rescan-of-ws01-on-24-november-auth-pass.png)

*Figure 65. Rescan of WS01 on 24 November: Auth Pass, 105 findings on the host, all Info.*

## 7. Password and Account Lockout Hardening

The last finding from Section 5 was not a missing patch. Nessus plugin 17651 reads the domain password policy, and the values it reported were weak: a **minimum length of 7** and an **account lockout threshold of 0**, which means unlimited guesses. A policy like this makes password guessing and brute force easy, so I fixed it in the domain policy.

| Setting | Before | After |
|---|---|---|
| Minimum password length | 7 | 14 |
| Account lockout threshold | 0 (never locks) | 5 invalid attempts |
| Account lockout duration | 1800 s (unused, no lockout) | 10 minutes (600 s) |
| Reset lockout counter after | 1800 s (unused, no lockout) | 10 minutes (600 s) |

### 7.1 Changing the Default Domain Policy

Domain password and lockout settings only take effect when they are set in a GPO linked at the domain root, which is why I edited the **Default Domain Policy** instead of creating a new GPO on an OU. In the editor the settings are under Computer Configuration > Policies > Windows Settings > Security Settings > Account Policies.

![Account Lockout Policy in the domain policy: lockout duration 10 minutes, threshold 5 invalid logon attempts, reset counter after 10 minutes.](images/s7-fig66-account-lockout-policy-in-the-domain-pol.png)

*Figure 66. Account Lockout Policy in the domain policy: lockout duration 10 minutes, threshold 5 invalid logon attempts, reset counter after 10 minutes.*

![Get-ADDefaultDomainPasswordPolicy on DC01: MinPasswordLength 14, LockoutThreshold 5, LockoutDuration and LockoutObservationWindow 00:10:00.](images/s7-fig67-get-addefaultdomainpasswordpolicy-on-dc0.png)

*Figure 67. Get-ADDefaultDomainPasswordPolicy on DC01: MinPasswordLength 14, LockoutThreshold 5, LockoutDuration and LockoutObservationWindow 00:10:00.*

I applied the change with **gpupdate /force**, then read the values back from the domain with **Get-ADDefaultDomainPasswordPolicy**. It returned a minimum length of 14, a lockout threshold of 5 and a 10 minute duration and window.

### 7.2 Testing the Policy

A policy is only useful if it behaves the way it is written, so I tested both parts with real accounts. One thing to know first: a new password policy **does not change passwords that already exist**. It only applies when a user is created or when a password is changed or reset. My users already had passwords from the setup in Section 2, so the length rule had nothing to act on until I reset one.

**Test 1: short password rejected.** kemi.johnson already had a password, so I first had to reset it in Active Directory Users and Computers. I entered a short password and the domain refused it because it did not meet the password policy requirements.

![Resetting the password for kemi.johnson with a short password is refused.](images/s7-fig68-resetting-the-password-for-kemi-johnson.png)

*Figure 68. Resetting the password for kemi.johnson with a short password is refused.*

**Test 2: account lockout.** From WS01 I entered a wrong password for **ada.okafor** repeatedly. After the fifth failure the account locked and further logons were refused, even with the right password.

![WS01 sign-in screen: the referenced account is currently locked out and may not be logged on to.](images/s7-fig69-ws01-sign-in-screen-the-referenced-accou.png)

*Figure 69. WS01 sign-in screen: the referenced account is currently locked out and may not be logged on to.*

On DC01 the lockout was recorded as **Event ID 4740** in the Security log, with WS01 as the source of the lockout. That is the event a SOC would look for when someone is guessing passwords.

![Event 4740 on DC01: ada.okafor locked out, with WS01 as the source (11/21/2026).](images/s7-fig70-event-4740-on-dc01-ada-okafor-locked-out.png)

*Figure 70. Event 4740 on DC01: ada.okafor locked out, with WS01 as the source (11/21/2026).*

### 7.3 Unlocking the Account

To restore access I opened the user in Active Directory Users and Computers and ticked **Unlock account** on the Account tab, which shows that the account is currently locked out. The same can be done with the **Unlock-ADAccount** PowerShell cmdlet.

![ada.okafor Account tab: the Unlock account box and the message that the account is currently locked out.](images/s7-fig71-ada-okafor-account-tab-the-unlock-accoun.png)

*Figure 71. ada.okafor Account tab: the Unlock account box and the message that the account is currently locked out.*

### 7.4 Confirming with Nessus

After the rescan, plugin 17651 showed the new values on both machines, a minimum length of 14, a lockout threshold of 5 and a 600 second lockout time and window, so the finding was fixed. Section 8 compares the results before and after.

![DC01 rescan, plugin 17651: minimum password length 14, locked account time 600 s, 5 invalid logons before lockout.](images/s7-fig72-dc01-rescan-plugin-17651-minimum-passwor.png)

*Figure 72. DC01 rescan, plugin 17651: minimum password length 14, locked account time 600 s, 5 invalid logons before lockout.*

![WS01 rescan, plugin 17651: the same values on the workstation.](images/s7-fig73-ws01-rescan-plugin-17651-the-same-values.png)

*Figure 73. WS01 rescan, plugin 17651: the same values on the workstation.*

## 8. Results and Conclusion

This section puts the before and after numbers side by side, states what the scans cannot prove, and ties the lab back to what I set out to do.

### 8.1 Before and After

Both rescans were run on 24 November with the same credentials and the same scan settings as the baselines, and both finished with Auth: Pass. The screenshots are in Sections 5, 6 and 7.

| Measure | Before | After |
|---|---|---|
| DC01: Critical findings | 25 | 0 |
| DC01: High findings | 48 | 0 |
| DC01: Medium findings | 7 | 0 |
| DC01: Windows build | 10.0.20348.587 | 10.0.20348.5870 |
| WS01: High findings | 2 | 0 |
| WS01: Medium findings | 1 | 0 |
| Minimum password length | 7 | 14 |
| Account lockout threshold | 0 (no lockout) | 5 |
| Lockout duration and window | 1800 s | 600 s |

Everything left on both machines is Info severity. Those are not vulnerabilities. They are details Nessus reports about the host, such as open ports, services and the password policy itself.

The findings came from four root causes, and each one was fixed once:

- Missing Windows and .NET updates: Windows Update on DC01.
- WinVerifyTrust (CVE-2013-3900): one domain-level GPO.
- Weak password policy and no lockout: the Default Domain Policy.
- Reboot Required and Intel BHI on WS01: a restart and one domain-level GPO.

### 8.2 Limits

The after results are good, but they should be read with these limits in mind:

- **Stale plugin feed.** The plugin feed stayed at 202610172250 (17 October 2026) because the update never took effect. The baselines and the rescans used the same feed, so the comparison is fair, but checks published after that date were not run.
- **Detection by version.** As noted in Section 5, Nessus mostly compares version numbers and does not test whether a flaw can be exploited, so a clean scan means the checks passed, not that the machine is untouchable.
- **No exported reports.** Nessus Essentials cannot export reports, so the evidence is screenshots and my own tables.
- **Domain Admin as the scan account.** I used adm.it, a Domain Admin, to keep the credentialed scans simple. In a real environment I would use a dedicated account with only the rights the scan needs.
- **Existing passwords.** As noted in Section 7, the policy only applies when a password is created or changed, so existing passwords stay until they are reset.
- **Informational items left alone.** I did not change items such as LLMNR, which Nessus reports as Info.

### 8.3 Conclusion

I started with a plain Windows domain, scanned it, and measured it again after fixing what the scan found. These were my objectives and where each one was done:

| Objective | Where |
|---|---|
| Windows Server as a Domain Controller | Section 1 |
| Active Directory with OUs, groups and users | Section 2 |
| Join a Windows Pro client to the domain | Section 3 |
| Configure and test Group Policies | Section 4 |
| Credentialed Nessus vulnerability assessment | Section 5 |
| Remediate the findings | Section 6 |
| Password and account lockout hardening | Section 7 |
| Rescan and compare | Sections 6, 7 and 8 |

What I took from it:

- Many scary-looking scan results come from a few root causes. Grouping findings by cause turned 57 findings on DC01 into four fixes.
- Group Policy is the way to fix the same setting on many machines. One GPO covered both DC01 and WS01.
- A failed credentialed scan can look like a bad password when the real problem is how the login is entered. Event 4625 on DC01 showed me the real cause, so reading the logs is part of using the scanner.
- A lockout is a detection opportunity as well as a protection. Event 4740 shows which account locked out and which machine it came from, which is what a SOC analyst would look at first.

If I extend the lab, the next steps I would take are an audit policy so more events reach the Security log, a dedicated low-privilege scan account, and a GPO to turn off LLMNR and NetBIOS name resolution.
