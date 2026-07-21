# Windows Server 2022 / Active Directory Lab Series

A set of hands-on labs covering standing up a Windows Server 2022 domain controller and client, then progressively layering on Active Directory administration, storage, virtualization, and Group Policy features. Built on a lab domain `xyz.local` running in VirtualBox.

## Environment
- Windows Server 2022 (domain controller)
- Windows Server 2022 (client workstation)
- VirtualBox
- Domain: `xyz.local`

## Activities (chronological order)

| # | Activity | Focus |
|---|---|---|
| 1 | [Installing Windows Server 2022](README-Activity01-Installing-Windows-Server-2022.md) | VirtualBox VM setup, Guest Additions |
| 2 | [Server 2022 Basic Configuration](README-Activity02-Server-2022-Basic-Configuration.md) | Naming, static IP, RDP, time zone |
| 3 | [Installing Active Directory](README-Activity03-Installing-Active-Directory.md) | AD DS role, promoting to domain controller |
| 4 | [Joining a Client to the Domain](README-Activity04-Joining-Client-to-Domain.md) | Client VM setup, domain join |
| 5 | [NIC Teaming](README-Activity05-NIC-Teaming.md) | Aggregating adapters, load balancing |
| 6 | [Setting Up a Share Folder](README-Activity06-Setting-up-a-Share-Folder.md) | Server Manager, File Explorer, Computer Management sharing |
| 7 | [Storage Services](README-Activity07-Storage-Services.md) | Disk Management, volume types, RAID concepts |
| 8 | [Introduction to Hyper-V](README-Activity08-Introduction-to-Hyper-V.md) | Hypervisor concepts, VM creation on host |
| 9 | [Organizational Units](README-Activity09-Organizational-Units.md) | OU design and structure |
| 10 | [Configuring and Managing Users and Groups](README-Activity10-Users-and-Groups.md) | User/group provisioning, delegation |
| 11 | [Folder Redirection GPO](README-Activity11-Folder-Redirection-GPO.md) | Redirecting Documents to a network share |
| 12 | [Deploy Software Using GPO](README-Activity12-Deploy-Software-GPO.md) | Automated Chrome install via GPO |
| 13 | [Network Drive via Login Script GPO](README-Activity13-Network-Drive-Login-Script-GPO.md) | Batch script drive mapping at logon |
| 14 | [AppLocker GPO](README-Activity14-AppLocker-GPO.md) | Blocking Internet Explorer via AppLocker |
| 15 | [Password / Account Lockout GPO](README-Activity15-Password-Account-Lockout-GPO.md) | Lockout threshold and duration policy |
| 16 | [DNS](README-Activity16-DNS.md) | Forward/reverse lookup zones, host records |

## How to use these
Each activity README is self-contained with:
- A short objective/background section
- A checklist of steps (rendered as tappable checkboxes on GitHub)
- A list of screenshots to capture as evidence
- Notes on key concepts covered along the way

## Skills covered across the series
- Windows Server 2022 deployment and baseline configuration
- Active Directory Domain Services: OUs, users, groups, delegation
- Storage: Disk Management, RAID concepts, basic vs. dynamic disks
- Networking: NIC teaming, DNS zones and records
- Group Policy: folder redirection, software deployment, login scripts, AppLocker, account lockout policy
- Hyper-V virtualization fundamentals
