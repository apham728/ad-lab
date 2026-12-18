## Prerequisites

| Item | Version | Source |
|---|---|---|
| VirtualBox | 7.2.22 | [https://virtualbox.org/wiki/Downloads](https://www.virtualbox.org/wiki/Downloads) |
| Windows 11 Enterprise ISO | 26H2 | [Microsoft Evaluation Center](https://info.microsoft.com/ww-landing-windows-11-enterprise.html) |
| Windows Server 2022 ISO | 64 bit | [Microsoft Evaluation Center](https://www.microsoft.com/en-us/evalcenter/download-windows-server-2022) |

## 1. Network Setup
1. Install VirtualBox with the default options and open the program
2. VirtualBox > File > Tools > Network > NAT Network
![Navigating to NAT Network](../screenshots/01-nat-network.png)
4. Click **Create** and set the following values:
    - Name: `labnet`
    - IPv4 Prefix: `192.168.10.0/24`
    - Enable DHCP  
![NAT Network Setting](../screenshots/02-nat-network.png)
5. Click **Apply**

## 2. Making the DC virtual machine
1. VirtualBox > Machine > New
2. For ISO Image, choose your downloaded Windows Server 2022 ISO  
![Navigating to making DC VM](../screenshots/03-dc-machine.png)
3. Set the following settings:
    - Name: `DC1`
    - Uncheck `Proceed with Unattended Installation`
    - OS: `Microsoft Windows`
    - OS Version: `Windows Server 2022 (64-bit)`  
![DC VM Settings](../screenshots/04-dc-settings.png)
4. Open the **Specify virtual hardware** section and set the following settings:
    - Base Memory: `4096 MB`
    - Number of CPUs: `2`  
![DC VM Settings](../screenshots/05-dc-settings.png)
5. Open the **Specify virtual hard disk** section and set the following settings:
    - Disk Size: `60.00 GB`  
![DC VM Settings](../screenshots/06-dc-settings.png)
6. Click **Finish**
7. Go to the **Machines** menu on the left sidebar, click on DC1 machine, and open the settings for the DC1 VM  
![Machine Menu](../screenshots/07-machine-menu.png)
8. Go to the **Network** tab and set the following settings:
     - Attached to: `NAT Network`
     - Name: `labnet`  
![DC1 Settings](../screenshots/08-dc1-settings.png)
9. Click **Ok**

## 3. Installing the Windows Server
1. Start up the DC1 VM
2. Select your language and other preferences, click **Next**, and then click **Install now**
3. Select **Windows Server 2022 (Desktop Experience)**  
![Installing Windows Server](../screenshots/09-installing-server.png)
4. Accept license terms, click **Next**, and choose **Custom: Install Windows Server Operating System only**
5. Select the unallocated disk and click **Next**, the server will begin installing
6. After installation, set a password and have a way to remember it, then click **Finish**
7. Go to Input > Keyboard > Insert Ctrl-Alt-Del  
![Unlocking log in screen](../screenshots/10-unlock.png)
8. Log in and go Devices > Insert Guest Additions CD image  
![Installing Guest Additions](../screenshots/11-guest-additions.png)
9. Open File Explorer in the VM, open the CD drive on the left sidebar, run **VBoxWindowsAdditions** and install, and then select **Reboot now**
10. Log in, go to Settings > Update & Security and continue checking for updates and installing after each reboot until there are none left
11. Take a snapshot to come back to in case of any future issues (Machine > Take Snapshot -> Name: `fresh-install`)

## 4. Renaming the server and setting a static IP
1. Run `ipconfig /all` in Powershell and note down the **Default Gateway**  
![Default Gateway](../screenshots/12-default-gateway.png)
3. Rename the server and restart:
> Devices > Shared Clipboard > Host to Guest to enable copy paste from host machine to VM
```Powershell
Rename-Computer -NewName "DC1" -Restart
```
3. List the adapter name and set the static IP and DNS. Use Default Gateway IP found from step 1.
```Powershell
Get-NetAdapter

New-NetIPAddress -InterfaceAlias "Ethernet" -IPAddress 192.168.10.10 -PrefixLength 24 -DefaultGateway 192.168.10.1

Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses 192.168.10.10
```
4. Confirm the settings:
     - `ipconfig /all` to confirm hostname and that DNS points to itself (allows DC1 to host DNS for domain)  
![ipconfig /all](../screenshots/13-ip-config-all.png)
5. Take snapshot (Machine > Take Snapshot -> Name: `static-ip`)

## 5. Install AD DS and promote to domain controller
> Promotion makes DC1 turn from a plain server -> first domain controller of a new forest
1. Server Manager > Manage > Add Roles and Features
2. Click Next until you get to **Server Roles**
3. Check **Active Directory Domain Services** and click **Add Features**  
![Install AD DS](../screenshots/14-install-ad-ds.png)
4. Complete the installation process and then click on the flag with yellow warning icon and click **Promote this server to a domain controller**  
![Promoting server to domain controller](../screenshots/15-promote-dc.png)
5. Choose **Add a new forest** and enter a name such as `local.lab` for root domain name
![Add new forest](../screenshots/16-promote-dc.png)
6. Set a password for Directory Services Restore Mode (DSRM) that you will remember
7. Ignore the warning on the DNS delegation screen and continue next and set the NETBIOS domain name as **LAB**
8. Complete the installation process
9. Log in after reboot as `LAB\Administrator`

## 6. Verify AD users and computers
1. Server Manager > Tools > Active Directory Users and Computers
![AD Users and Computers](../screenshots/17-ad-users.png)
2. You should see `local.lab`. Open it up and folders for Users, Domain Controllers, Computers, etc. should appear
3. Go into the **Domain Controller** folder and verify DC1 is listed inside
![AD Users and Computers](../screenshots/18-ad-users.png)
4. Once DC1 is verified, take a snapshot (Machine > Take Snapshot -> Name: `AD-promoted`)

