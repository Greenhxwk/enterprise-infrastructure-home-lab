# Enterprise Infrastructure Home Lab

**A hands-on enterprise-style infrastructure project built with VMware Workstation, Windows Server, Ubuntu Server, and OPNsense.**

## Project Overview

This project documents the design, deployment, configuration, security, and troubleshooting of a virtualized enterprise-style IT environment.

The lab was developed to gain practical experience with systems administration, identity management, network services, Linux administration, infrastructure security, and network engineering.

Rather than focusing solely on installation, the project emphasizes how infrastructure components work together and how to investigate and resolve operational problems.

## Infrastructure Architecture

The environment consists of:

| System | Role |
|---|---|
| LAB-DC01 | Windows Server domain controller, Active Directory, DNS, DHCP |
| LAB-FS01 | Windows file server and departmental file shares |
| LAB-PC01 | Windows domain-joined workstation and administration client |
| LAB-UBU01 | Ubuntu Server for Linux and SSH administration |
| LAB-FW01 | OPNsense firewall, routing, and network address translation |

### Network Design

The environment uses VMware virtual networking to separate the internal lab network from the external network.

- **LAN:** Isolated internal lab network.
- **WAN:** VMware NAT network providing controlled external connectivity.
- **Firewall:** OPNsense routes traffic between the internal and external networks.
- **DNS and DHCP:** Centrally managed by the Windows Server domain controller.
- **Default Gateway:** Internal systems use the OPNsense firewall.

### Network Flow

```mermaid
flowchart TD
    Internet((Internet))
    WAN[VMware NAT Network]
    FW[LAB-FW01<br/>OPNsense Firewall]
    LAN[Isolated Lab Network]
    DC[LAB-DC01<br/>Active Directory / DNS / DHCP]
    FS[LAB-FS01<br/>File Services]
    PC[LAB-PC01<br/>Windows Workstation]
    UB[LAB-UBU01<br/>Ubuntu Server]

    Internet --- WAN
    WAN --- FW
    FW --- LAN
    LAN --- DC
    LAN --- FS
    LAN --- PC
    LAN --- UB
```

## Technologies Used

- VMware Workstation
- Windows Server 2025
- Windows 11 Enterprise
- Active Directory Domain Services
- Group Policy Management
- DNS and DHCP
- Windows Server Backup
- Ubuntu Server
- OpenSSH
- OPNsense Community Edition
- PowerShell
- Linux shell administration
- SMB file sharing
- NTFS permissions

## Implementation

### Phase 1 — Windows Server & Domain Foundation

- Deployed Windows Server in VMware.
- Configured virtual networking and static addressing.
- Installed and configured Active Directory Domain Services.
- Created the `corp.example.com` domain.
- Joined a Windows workstation to the domain.
- Configured foundational DNS services.

### Phase 2 — Group Policy & Identity Management

- Created organizational units and user accounts.
- Implemented Group Policy Objects.
- Configured password and account lockout policies.
- Created security groups and implemented AGDLP access management.
- Configured delegated helpdesk administration.
- Tested onboarding, account changes, and offboarding scenarios.

### Phase 3 — DHCP & Network Administration

- Installed and authorized DHCP.
- Created and configured an IPv4 scope.
- Configured reservations and DHCP options.
- Integrated DHCP with DNS.
- Configured authenticated dynamic DNS updates.
- Simulated DHCP failure and investigated APIPA addressing.

### Phase 4 — File Services & Access Control

- Deployed a dedicated Windows file server.
- Created departmental file structures and SMB shares.
- Implemented NTFS permissions.
- Applied AGDLP group nesting.
- Enabled Access-Based Enumeration.
- Tested departmental access and authorization boundaries.

### Phase 5 — Security & Maintenance

- Applied Windows updates.
- Configured advanced security auditing.
- Investigated Windows Security event logs.
- Performed backup and recovery exercises.
- Reviewed administrative accounts and installed roles.
- Reviewed Windows Defender and firewall configurations.

### Phase 6 — Linux Administration

- Deployed Ubuntu Server.
- Practiced Linux filesystem navigation and administration.
- Configured users, groups, ownership, and permissions.
- Implemented setgid and sticky-bit permissions.
- Enabled SSH remote administration.
- Configured SSH public-key authentication.
- Hardened SSH by disabling password authentication and root login.

### Phase 7 — Networking & Infrastructure Expansion

- Designed a routed virtual network architecture.
- Deployed OPNsense as a virtual firewall.
- Configured WAN and LAN interfaces.
- Implemented routing and outbound NAT.
- Integrated the firewall with existing Windows and Linux systems.
- Created firewall rules to restrict specific network traffic.
- Enabled firewall logging and investigated blocked connections.
- Practiced troubleshooting routing, DNS, NAT, and connectivity failures.

## Security & Administration Concepts Demonstrated

This project includes practical implementation and testing of:

- Least-privilege access.
- Role-based access management through security groups.
- Delegated administration.
- Password and account lockout policies.
- Centralized identity management.
- SSH key-based authentication.
- Firewall traffic restrictions.
- Stateful firewall inspection.
- DNS security and controlled resolution.
- Windows security auditing.
- Backup and recovery planning.
- Network isolation and controlled internet access.

## Troubleshooting Experience

The lab was also used to simulate and investigate common infrastructure failures, including:

- DHCP service outages and APIPA addressing.
- DNS resolution and forwarding failures.
- Incorrect default gateway configurations.
- Firewall rule ordering and unexpected traffic blocks.
- SSH authentication and configuration conflicts.
- File share authorization failures.
- Network connectivity and routing problems.

Troubleshooting followed an evidence-based process: identify expected behavior, collect diagnostic information, isolate the failure, apply a targeted correction, and verify the result.

## Repository Structure

```text
docs/
  architecture/
  windows-server/
  linux/
  networking/
  security/
  troubleshooting/

scripts/
  powershell/
  linux/

screenshots/
  architecture/
  windows-server/
  linux/
  networking/
```

## Project Goals

The purpose of this project is to demonstrate practical infrastructure administration skills and establish a foundation for continued development in systems administration, infrastructure engineering, and systems architecture.

Future improvements may include infrastructure automation, additional network segmentation, centralized monitoring, and configuration management.

## Disclaimer

This is an educational virtual lab. Domain names, network addressing, hostnames, and other environment details shown in public documentation should be treated as sanitized examples.

No passwords, private keys, recovery credentials, personal information, or production configuration data should be published in this repository.


## Technical Documentation

Explore the technical documentation and implementation evidence:

- [Infrastructure Architecture](documentation/architecture/architecture-overview.md)
- [Configuration Documentation & Screenshot Gallery](documentation/README.md)

### Areas Covered

- Active Directory and Group Policy
- DNS and DHCP
- Windows file services and access control
- Ubuntu Linux administration
- OPNsense firewall and network security
- Backup and recovery

## Project Status

<badge>Completed</badge>

The seven-phase infrastructure lab is complete. This repository is being maintained as a technical portfolio documenting the architecture, configuration, troubleshooting, and administration experience gained throughout the project.
