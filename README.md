# Active Directory Home Lab

> Virtualized Windows domain environment built to practice the work of help desk and IT support roles: user and group management, group policy, file permissions, DNS/DHCP, and troubleshooting

## Objectives
- Build a working Active Directory domain from scratch in a virtual environment
- Practice common help desk tasks such as account creation, password resets, account unlocks, group membership changes, and permission troubleshooting
- Learn how DNS, DHCP, and Group Policy work together in a Windows network

## Architecture Diagram
add once project is finished

## Tools Used
- VirtualBox 7.2.22
- Windows 11 Enterprise 26H2 ISO
- Windows Server 2022 ISO

## Environment Details
| Component | Details |
| --- | --- |
| Host machine | Windows 11, 32 GB RAM |
| Hypervisor | VirtualBox |
| Domain | `local.lab` |
| Domain Controller | DC1, Windows Server 2022 Standard Evaluation (Desktop Experience), 2 CPUs, 4GB RAM, 60GB Disk |
| Client(s) | |
| Network | NAT Network `labnet` |
| DC1 IP | 192.168.10.10 (static) |
| DNS forwarder | 8.8.8.8 |

## Setup Summary
1. Install Windows Server 2022 and promote it to a domain controller
2. Join Windows client to the domain and log in with a domain account
3. Create users and groups based on roles such as HR, IT, Sales, etc.
4. Set a password policy and Group Policy settings (such as mapped drive)
5. Break things on purpose/replicate IT tickets to gain practice and experience in managing Active Directory

Full steps: [docs/setup.md](docs/setup.md)

## Help Desk Scenarios Practiced
| # | Scenario | Steps taken | Result |
| --- | --- | --- | --- |
| 1 | [Scenario] | [Steps taken to fix said issue/scenario] | [Resolved?] |

## Troubleshooting Log
| Problem | Cause | Fix |
| --- | --- | --- |
| [Describe issue] | [Root cause] | [What fixed it] |

## Lessons Learned
- 
