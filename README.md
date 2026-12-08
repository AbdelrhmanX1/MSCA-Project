# Enterprise Network and Windows Server Lab

A final lab project that builds a small company network and a Windows Server 2022 Active Directory environment for **3 departments** (Sales, Marketing and HR) with **200 users each**.

The network is built in **Cisco Packet Tracer**. The servers and clients run as virtual machines in **VMware Workstation**.

## Scenario

A company has 3 departments:

| Department | Users |
|---|---|
| Sales | sales1 ... sales200 |
| Marketing | mark1 ... mark200 |
| HR | hr1 ... hr200 |

The first user of each department (`sales1`, `mark1`, `hr1`) is an administrator on his PC. Each department has its own IT user (`salesIT`, `markIT`, `HRIT`) who controls only that department.

## Lab environment

| Item | Value |
|---|---|
| Domain | `cairo.local` |
| Main domain controller | `DC` (`dc.cairo.local`) |
| Additional domain controller | `wins additional` |
| Client | Windows 10 VM |
| Server OS | Windows Server 2022 |
| Platform | VMware Workstation, Cisco Packet Tracer |

## What is implemented

### Network (Cisco Packet Tracer)

- VLANs 10, 20 and 30, one per department
- LACP EtherChannels between the switches
- Rapid PVST spanning tree
- Port security on the access ports
- Inter-VLAN routing (router on a stick)
- OSPF, area 0
- HSRP between two routers, virtual IP `192.168.1.254`
- NAT with PAT to the outside network
- Access lists that restrict each VLAN to the services it may use
- DHCP for the department VLANs

### Active Directory and Group Policy

- Organizational units for each department, with groups and 200 users each
- Local administrator rights for `sales1`, `mark1` and `hr1`
- Delegated control: each IT user manages only his own department OU
- Logon hours: Sales users can log on only from 9 AM to 5 PM
- Group Policy for all users: Control Panel closed, C: drive hidden, USB storage blocked, games removed, fixed wallpaper
- Application restrictions per department (Notepad for Sales, Notepad and Calculator for HR)
- Admin OUs with Block Inheritance, so the admin accounts skip the non-enforced policies
- Three drives for each user: **M:** private, **N:** department, **H:** shared by all

### File server

- Shared department folders with NTFS permissions per group
- **5 GB hard quota** for every user folder, created with an auto-apply FSRM quota (601 quotas)
- Scheduled **Windows Server Backup** every day at 9:00 PM to a separate disk

### Print server

- One printer for each department, plus a manager printer with a higher priority
- Sales printer available only from 10 AM to 4 PM
- Spooling options tuned for performance

### Network services

- **DHCP**: one address range for each department, selected with DHCP policies
- **DNS**: internal zones, and the site `www.network.com` blocked with a dummy record
- **IIS**: two internal websites, `www.site1.com` and `www.site2.org`
- **WDS**: Windows Deployment Services role installed and added to the console
- **WSUS**: Windows Server Update Services installed, with products and classifications configured
- **VPN**: Remote Access (PPTP) with the clients authenticated by Active Directory
- **Additional domain controller**: second server that replicates the whole domain

## Project status

- [x] Network design (VLANs, EtherChannel, OSPF, HSRP, NAT/PAT, ACL)
- [x] Users, OUs, groups and delegated control
- [x] Group Policy restrictions
- [x] Drive mapping (M:, N:, H:)
- [x] Quotas and backup
- [x] Printers
- [x] DHCP, DNS, IIS
- [x] VPN
- [x] Additional domain controller
- [ ] File screening to block audio and video files
- [ ] WDS and WSUS final configuration

## Repository contents

```
.
|-- README.md
|-- docs/
|   `-- Lab_Project_Report.docx   Screenshots and an explanation of each part
|-- screenshots/                  Images used in the report
`-- packet-tracer/
    `-- Final Project.pkt         Network topology
```

## Screenshots

The full report with every screenshot and an explanation of each part of it is in [`docs/Lab_Project_Report.docx`](docs/Lab_Project_Report.docx).

## Technologies

Windows Server 2022, Active Directory Domain Services, Group Policy, DNS, DHCP, File Server Resource Manager, Windows Server Backup, Print Management, IIS, WDS, WSUS, Routing and Remote Access, Cisco Packet Tracer, VMware Workstation.

## How to reproduce

1. Build the topology in Packet Tracer (`Final Project.pkt`).
2. Create the Windows Server 2022 and Windows 10 VMs on the same VMware network.
3. Install AD DS and create the domain `cairo.local`.
4. Create the OUs, groups and users, then apply the Group Policy objects.
5. Install the other roles (File Server, DHCP, DNS, IIS, Print, WDS, WSUS, Remote Access) and configure them as in the report.
6. Add the second server as an additional domain controller.

## Author

Your name here
