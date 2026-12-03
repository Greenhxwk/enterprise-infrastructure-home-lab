\# Enterprise Infrastructure — Architecture Overview



\## 1. Project Overview



This project implements a virtualized enterprise-style IT environment using VMware Workstation. It combines Windows Server infrastructure, Linux administration, centralized identity management, network services, and perimeter firewall security.



The environment was designed to simulate common responsibilities found in enterprise systems administration.



\## 2. Infrastructure Components



| System | Role | Primary Responsibilities |

|---|---|---|

| LAB-DC01 | Domain Controller | Active Directory, DNS, DHCP, Group Policy |

| LAB-FS01 | File Server | SMB shares, NTFS permissions, file access control, backups |

| LAB-PC01 | Domain Workstation | Domain authentication, Group Policy application, client testing |

| LAB-UBU01 | Linux Server | SSH administration, Linux permissions, shared directories |

| LAB-FW01 | Firewall | Routing, NAT, traffic filtering, network security |



\## 3. Network Architecture



The environment uses a dedicated virtual lab network.



\- VMware Workstation provides the virtualization layer.

\- A dedicated internal network connects the lab systems.

\- OPNsense provides the gateway between the internal lab network and the external NAT network.

\- Windows Server provides DHCP and DNS services to domain clients.

\- Clients use the domain controller for DNS resolution.

\- The firewall controls traffic entering and leaving the lab network.



Exact host and home-network addressing information is intentionally omitted from this public document.



\## 4. Network Traffic Flow



```mermaid

flowchart TD

&#x20;   Internet((External Network))

&#x20;   NAT\[VMware NAT Network]

&#x20;   FW\[LAB-FW01<br/>OPNsense Firewall]

&#x20;   LAN\[Internal Lab Network]



&#x20;   DC\[LAB-DC01<br/>AD DS / DNS / DHCP]

&#x20;   FS\[LAB-FS01<br/>SMB / File Services]

&#x20;   PC\[LAB-PC01<br/>Windows Client]

&#x20;   UB\[LAB-UBU01<br/>Ubuntu Server]



&#x20;   Internet --- NAT

&#x20;   NAT --- FW

&#x20;   FW --- LAN



&#x20;   LAN --- DC

&#x20;   LAN --- FS

&#x20;   LAN --- PC

&#x20;   LAN --- UB



&#x20;   PC -->|Authentication and DNS| DC

&#x20;   PC -->|Authorized File Access| FS

```



\## 5. Identity and Access Management



Active Directory provides centralized authentication and identity management.



Security groups organize users according to their departmental responsibilities. Group Policy applies domain-wide and organizational-unit-specific configuration.



The file server uses the AGDLP model:



\- Accounts are assigned to Global Groups.

\- Global Groups are nested into Domain Local Groups.

\- Domain Local Groups receive resource permissions.

\- NTFS permissions enforce access at the file-system level.



\## 6. Network Security



OPNsense provides perimeter security through:



\- Stateful firewall inspection.

\- Network Address Translation.

\- Interface-based traffic filtering.

\- Explicit traffic-blocking rules.

\- Logging and firewall event inspection.



Practical testing included blocking selected client traffic while preserving required services such as SMB access and centralized DNS resolution.



\## 7. Linux Administration



The Ubuntu server provides experience with:



\- SSH administration.

\- Public-key authentication.

\- SSH service hardening.

\- Linux users and groups.

\- File ownership and permissions.

\- Shared directory administration.

\- Setgid and special permission behavior.



\## 8. Backup and Recovery



Windows Server Backup was used to perform system-state and file-server backup exercises.



A file recovery exercise verified that a deleted test file could be restored from backup.



The lab also introduced recovery planning through Recovery Point Objective (RPO) and Recovery Time Objective (RTO) concepts.



\## 9. Key Engineering Decisions



| Decision | Reason |

|---|---|

| Centralized Active Directory | Consistent identity and access management |

| Dedicated file server | Separation of file services from domain services |

| Centralized DNS and DHCP | Consistent client network configuration |

| OPNsense perimeter firewall | Controlled network access and traffic visibility |

| SSH key authentication | Stronger Linux remote-access security |

| Dedicated backup storage | Recovery capability independent of primary data storage |



\## 10. Skills Demonstrated



\- Windows Server administration

\- Active Directory and Group Policy

\- DNS and DHCP administration

\- File services and NTFS permissions

\- Linux server administration

\- SSH security

\- Firewall configuration and troubleshooting

\- Network routing and NAT

\- Backup and recovery

\- Technical documentation



\---



\*This is a simulated educational environment built with virtual machines. System names and network details describe the lab, not a production enterprise deployment.\*

