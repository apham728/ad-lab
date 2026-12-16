## 1. Prerequisites

| Item | Version | Source |
|---|---|---|
| VirtualBox | 7.2.22 | [https://virtualbox.org/wiki/Downloads](https://www.virtualbox.org/wiki/Downloads) |
| Windows 11 Enterprise ISO | 26H2 | [Microsoft Evaluation Center](https://info.microsoft.com/ww-landing-windows-11-enterprise.html) |
| Windows Server 2022 ISO | 64 bit | [Microsoft Evaluation Center](https://www.microsoft.com/en-us/evalcenter/download-windows-server-2022) |

## 2. Network Setup
1. Install VirtualBox with the default options and open the program
2. VirtualBox > File > Tools > Network > NAT Network
![Navigating to NAT Network](../screenshots/01-nat-network.png)
4. Click Create and set the following values:
    - Name: `labnet`
    - IPv4 Prefix: `192.168.10.0/24`
    - Enable DHCP  
![NAT Network Setting](../screenshots/02-nat-network.png)
5. Click Apply
