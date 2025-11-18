# Active Directory 

Automating Active Directory refers to using software and scripting to automatically perform routine and critical tasks. With an automated AD you can automatically create user accounts, modify group memberships, and even cleaning up stale objects. The automation is ran through tools that execute these processes based on predefined rules, schedules, or triggers. This not only reduces the workload for System Admins, but it also reduced bottlenecks, and enhances consistency. 

I want to try and push all automation through power-shell. However, it is worth noting that many software and tool have been made that are specific for active directory or incorporate active directory service. 

***

## Preparing the Script

Before executing anything in powershell, there's a few variables that should be prepared and input into the script to personalize to a specific environment. 

### Network Variables: 

* $ethipaddress - Static IP address of the server 
* $ethprefixlength: Subnet mask prefix length (in CIDR format, e.g., 24 for 255.255.255.0).
* $ethdefaultgw: Default gateway.
* $ethdns: DNS servers (you can add multiple DNS addresses separated by commas).
* $globalsubnet: Global subnet used for DNS reverse lookup and Active Directory Sites and Services.
* $subnetlocation: Location of the subnet for Active Directory Sites and Services.
* $sitename: New name for Default-First-Site in Active Directory Sites and Services.

## Active Directory Variables: 

* $domainname: Name of the Active Directory Domain

### Remote Desktop Variable:
* $enablerdp: Option to enable or disable Remote Desktop (yes or no).

### Disable IE Enhanced Security Configuration Variable:
* $disableiesecconfig: Option to enable or disable Internet Explorer Enhanced Security Configuration (yes or no).

### Hostname Variables:
* $computername: New server name.

### NTP Variables:
* $ntpserver1: First NTP server for time synchronization.
* $ntpserver2: Second NTP server for time synchronization.

### DNS Variables:
* $reversezone: DNS reverse lookup zone.

***

# [Example of Setup](https://dev.to/ekurtovic/automating-active-directory-deployment-on-windows-server-2022-using-powershell-script-3b2p)

***

# Automating Creation of on-prem AD groups using Powershell

You can automate the creation of groups in AD by using Powershell as well. In the screenshot below the script shows to create a group all you need to specify is the group name, organizational unit, description, and filters that go along with it. 

<img width="671" height="843" alt="Screenshot 2025-11-17 at 11 35 09 PM" src="https://github.com/user-attachments/assets/e4a7e522-2cd6-42f6-9e58-0d40731aff27" />

You can create scripts to automate common tasks. Here’s an example script that creates multiple users from a CSV file:

Import-Csv “C:\path\to\users.csv” | ForEach-Object {

New-ADUser -Name $_.Name -GivenName $_.FirstName -Surname $_.LastName -SamAccountName $_.SamAccountName -UserPrincipalName $_.UserPrincipalName -AccountPassword (ConvertTo-SecureString $_.Password -AsPlainText -Force) -Enabled $true

}

Automating Active Directory management with PowerShell significantly enhances efficiency for system administrators and IT professionals. By mastering the basics of user, group, and computer management, as well as leveraging scripts for automation, you can streamline repetitive tasks and ensure consistency across your AD environment.

