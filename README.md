# Active-Directory-Group-Policy-Lab

This repository contains steps on how I set up a home lab running Active Directory and applied Group Policy Objects to various simulated workstations.

## Diagram

![Diagram](active_directory_diagram.jpg)

## Summary

Using Oracle VirtualBox, Windows Server 2019, and Windows 10, I created a virtualized corporate network with multiple systems in order to gain valuable and applicable hands-on skills in Active Directory and Group Policy. This virtualized corporate network also serves as a HomeLab and uses the following:
- Oracle VirtualBox to virtualize the main server, corporate systems, and network adapters
- Windows Server 2019 as the operating system for the main server which also acts as the Domain Controller
- DNS / DHCP for Domain name resolution and leasing out IP Addresses within an established scope
- RAS and NAT for establishing the internal and external network
- Powershell script to create over 1000 corporate user accounts
- Active Directory to create Admin accounts, organize user accounts into respective Organizational Units, resetting/unlocking accounts, resolving password related issues, and managing other account information
- Group Policy to create Group Policy Objects that will launch startup applications and modify login splash screens ubiquitously across all users
- Windows 10 to serve as the operating system for users within the corporate internal network
- Command line to verify network connections across systems with ipconfig and ping commands

## Tools and Technologies Used

1. Microsoft Active Directory
2. Oracle VirtualBox
3. Microsoft Windows Server 2019
4. Microsoft Windows 10
5. DNS
6. DHCP
7. NAT
8. TCP/IP
9. ICMP
10. Group Policy
11. PowerShell ISE

## PowerShell Script to Create 1000 users in Active Directory

[PowerShell script for creating users](https://github.com/joshmadakor1/AD_PS)

##  Screenshots

<img width="800" height="403" alt="image" src="https://github.com/user-attachments/assets/fa11604d-3db0-413a-b108-bc99eff672ac" />
<img width="800" height="167" alt="image" src="https://github.com/user-attachments/assets/b66581ad-ece1-4118-a1bc-57cef9c93415" />
<img width="396" height="454" alt="image" src="https://github.com/user-attachments/assets/49b27b61-03ec-4cd9-8378-e6758c196069" />
<img width="784" height="562" alt="image" src="https://github.com/user-attachments/assets/9d76448a-fb63-458f-89b6-c64ad3bbd949" />
<img width="800" height="517" alt="image" src="https://github.com/user-attachments/assets/f04b42f9-3b55-4758-8bdc-6b7bb73ba0b9" />
<img width="332" height="184" alt="image" src="https://github.com/user-attachments/assets/d5ec2c37-4012-4887-8a41-e24031249c11" />
<img width="800" height="167" alt="image" src="https://github.com/user-attachments/assets/4a0e5381-46d0-4b5e-826d-5551de495353" />




