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

Automating Active Directory management with PowerShell significantly enhances efficiency for system administrators and IT professionals. By mastering the basics of user, group, and computer management, as well as leveraging scripts for automation, you can streamline repetitive tasks and ensure consistency across your AD environment.

***

# Step by Step of AD Setup and Deployment 
##Prereqs: 

Active Directory and Active Directory Domain Services is installed and configured. 

> Configured meaning is part of a domain and is the domain controller. 

Install DHCP and DNS server roles but do not configure until automation. 

Make sure everything is set up properly and configure the DNS server but leave everything else for now. 

***

# Actual Automation

Starting with automating the DNS like most of the automation process you can do it from a script. All the script that were used or thought to be used can be accessed through this github. For DNS the script worked fine, all I had to do was save a file with information as a csv then upload the file through a powershell script that can also be accessed through this github. Finally with the script in a admin powershell and everything uploaded you can proceed with the actual upload and configuration. 

***

# DNS

Using powershell you can build out a DNS record by using a premade csv file and a powershell script. 

<img width="1892" height="866" alt="Screenshot 2025-12-06 at 3 42 38 PM" src="https://github.com/user-attachments/assets/5c0dbef4-d88c-456b-b4c2-e1c283fd173d" />

In the screenshot above you can see the csv file I made in a table format and the script I used in powershell to upload and configure. When running this script it will automatically create all the listed DNS records from the csv file, I also included a separate csv for PTR records.

<img width="665" height="303" alt="Screenshot 2025-12-06 at 3 49 16 PM" src="https://github.com/user-attachments/assets/1901d26d-2924-43e0-ad29-596af570d63f" />

<img width="929" height="304" alt="Screenshot 2025-12-06 at 3 54 35 PM" src="https://github.com/user-attachments/assets/93c7f53a-7307-4f7d-afab-6951edf3ecd3" />

The screenshot above shows the DNS and PTR records that were created from the power-shell script. 

***

# Further Automation Issues

Also provided in the github you can see other csv files and scripts that were meant to further automate the entire configuration. After attempting to implement I came across many issues that took a lot of research to pinpoint the actual issue. 

## User Creation

For user creation, when running the powershell script I received many different errors associated with the csv file information. Errors came from either group policy, usernames, and separating roles and titles for users. This made it extremely difficult to pinpoint the issue for each user and delayed me a lot more than necessary. I bypassed this for a while since I was already behind more than I wanted to be, but all that lead to was more issues. 

***

## DHCP Creation

For DHCP creation I noticed more errors than what was found with User creation. DHCP would either give errors saying it couldn't connect to DHCP at all like shown in the screenshot below:

<img width="600" height="400" alt="image" src="https://github.com/user-attachments/assets/a2830c2f-6d01-4941-8693-0e7a66ff0a17" />

Another error I consistently saw is as shown in the screenshot below:

<img width="579" height="276" alt="Screenshot 2025-12-06 at 4 36 16 PM" src="https://github.com/user-attachments/assets/ec075792-0bdc-47a0-892c-70917c141a53" />

Now these errors only stemmed when trying to configure DHCP through powershell. Now this could be cause of a few different reasons. Since we were configuring a windows file server as our DHCP server the updates or versions could've been out of sync which can cause issues when setting up. Now another issue could be with misconfiguration with DHCP specifics. Again, since we were configuring it through the windows file server there could be issues with the upload configuration. I wasn't able to find out exactly why since the way we set up our network is out of norm, so documentation on exactly what I was doing was extremely scarce. 

This constant struggle with the setup set my part back a lot longer than what I originally intended. Keeping this in mind, a real industry-based job would need a setup like this as soon as possible with the best set up properly. Knowing the time-constraint of the project lead me to manually set up what I had researched to automate. 

This isn't to say that these scripts are useless, as formats like this seem to work a lot better with more up-to-date servers and machines. With our set-up that is both somewhat outdated and set up outside of industry standard. Getting one automation script is still a big step as being able to automate one thing means it is possible automate all other processes with the right setup, scripts, specifications, and server versions. 

***

# Conclusion: 

Overall, being able to automate processes through powershell scrips was a extremely interesting thing to learn. Not only was I able to about automation and scripting through powershell, but I also got firsthand experience on the issues that can come with it. Even though the most of what I was working on ended up not working I still feel like I was able to learn a lot. Outside of actual technical experience I was also made very apparent of the constraints of these projects. Having limited time and reoccurring issues of this project really gave me the perspective of working in the technical industry. Having issues and troubleshooting through them as best you can, while still trying to be respectful of time is one of the hardest issues you can face as any type of technical expert. As explained earlier a lot of what I had been researching and working on didn't work, but still being able to get an automation script working and working around other errors is the reality of a technical job. I am very thankful to get this opportunity whether it turned out as expected or not. 