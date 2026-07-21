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
| 1 | [Installing Windows Server 2022] | VirtualBox VM setup, Guest Additions |
| 2 | [Server 2022 Basic Configuration] | Naming, static IP, RDP, time zone |
| 3 | [Installing Active Directory] | AD DS role, promoting to domain controller |
| 4 | [Joining a Client to the Domain] | Client VM setup, domain join |
| 5 | [NIC Teaming] | Aggregating adapters, load balancing |
| 6 | [Setting Up a Share Folder] | Server Manager, File Explorer, Computer Management sharing |
| 7 | [Storage Services] | Disk Management, volume types, RAID concepts |
| 8 | [Introduction to Hyper-V] | Hypervisor concepts, VM creation on host |
| 9 | [Organizational Units] | OU design and structure |
| 10 | [Configuring and Managing Users and Groups]) | User/group provisioning, delegation |
| 11 | [Folder Redirection GPO] | Redirecting Documents to a network share |
| 12 | [Deploy Software Using GPO] | Automated Chrome install via GPO |
| 13 | [Network Drive via Login Script GPO]| Batch script drive mapping at logon |
| 14 | [AppLocker GPO] | Blocking Internet Explorer via AppLocker |
| 15 | [Password / Account Lockout GPO] | Lockout threshold and duration policy |
| 16 | [DNS] | Forward/reverse lookup zones, host records |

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
