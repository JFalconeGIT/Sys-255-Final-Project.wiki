Build Documentation for Website Deployment Automation Script

This build documentation outlines the steps for deploying a LAMP stack environment with automated configurations, using Ansible playbooks. The playbooks configure SSH settings, firewall rules, install Apache HTTPD, MySQL/MariaDB, PHP, and deploy a basic website with a guestbook functionality.

1. Overview

This project automates the setup of a LAMP stack (Linux, Apache, MySQL, PHP) for deploying a basic website. The Ansible playbooks perform the following tasks:

Disable root SSH login for security.

Open necessary firewall ports.

Install and configure Apache HTTPD.

Install and configure MySQL and MariaDB.

Perform a secure MySQL installation.

Install and enable PHP.

Create a database and related user for the website.

Deploy basic website files.

Reload HTTPD to apply changes.

2. Prerequisites

Before running the Ansible playbooks, ensure that you meet the following prerequisites:

System Requirements

A Linux-based system (e.g., CentOS, Red Hat, Ubuntu) with root access.

Ansible installed on the system running the automation.

SSH access to the remote machine (if running on a remote server).

Python3 installed on the target machine.

To install Ansible on a local machine:

sudo yum install -y epel-release  # For CentOS/RHEL
sudo yum install -y ansible      # For CentOS/RHEL


For Ubuntu/Debian:

sudo apt update
sudo apt install -y ansible

3. Setup Instructions
Step 1: Clone the Repository

Clone the repository that contains the Ansible playbooks:

git clone https://github.com/JFalconeGIT/Sys-255-Final-Project.git
cd Sys-255-Final-Project

Step 2: Ensure the Target Machine is Ready

Ensure that the target machine has Python3 and SSH enabled. If necessary, configure SSH access:

sudo systemctl enable sshd
sudo systemctl start sshd


You may also want to test SSH login to ensure you can connect to the machine.

Step 3: Configure Ansible Inventory

By default, the playbooks are configured to run on the 127.0.0.1 (localhost). If deploying on a remote machine, adjust the Ansible inventory file (/etc/ansible/hosts or inventory.ini) to include the IP of the remote machine.

Example inventory for remote server:

[webservers]
192.168.1.10 ansible_ssh_user=root ansible_ssh_private_key_file=/path/to/key


Ensure you can run Ansible commands against the target machine:

ansible all -m ping

4. Configuration
Configuration Files

No specific configuration files are required, but you can customize the following variables in the playbooks:

mysql_root_password: The root password for MySQL (default: SavCone255!).

db_name, db_user, db_pass: Variables for the database, user, and password.

web_root: Path to the web root (default: /var/www/html).

Environment Variables

Ensure that Python3 is set as the default Python interpreter:

ansible_python_interpreter: /usr/bin/python3


This setting is already included in the playbooks under the task Please use python so I can sleep.

5. Running the Playbooks

Once the prerequisites are met, and the configurations are set, you can run the individual playbooks or the entire playbook set to deploy the website and configure the LAMP stack.

Step 1: Disable Root SSH Login

Run the playbook to disable root login via SSH:

ansible-playbook disable_root_ssh.yml


This playbook modifies /etc/ssh/sshd_config to disallow root SSH login and restarts the SSH service.

Step 2: Open Firewall Ports

This playbook enables HTTP and HTTPS ports (80, 443) in the firewall:

ansible-playbook firewall_ports.yml


This will open the necessary ports for your web server and reload the firewall.

Step 3: Install and Enable Apache HTTPD

This playbook installs and enables Apache HTTPD on the system:

ansible-playbook install_httpd.yml

Step 4: Install and Enable MySQL/MariaDB

This playbook installs MySQL, starts the service, and enables it:

ansible-playbook install_mysql.yml


It also installs the necessary dependencies like python3-pip and PyMySQL.

Step 5: Perform MySQL Secure Installation

This playbook secures the MySQL installation by setting the root password and removing unnecessary users and databases:

ansible-playbook mysql_secure_installation.yml

Step 6: Install and Enable PHP

This playbook installs PHP and enables php-fpm:

ansible-playbook install_php.yml

Step 7: Create Database and Tables

This playbook creates the database, user, and the required guestbook table:

ansible-playbook create_database.yml


This step also copies the necessary PHP files (index.php and save.php) to the web root directory.

Step 8: Deploy Website Files

This playbook moves the basic web page (basicwebpage.html) to the /var/www/html/ directory:

ansible-playbook move_basicwebpage.yml

Step 9: Reload Apache HTTPD

Once all files and services are configured, reload Apache to apply the changes:

ansible-playbook reload_httpd.yml

6. Troubleshooting
Common Issues

MySQL Service Not Starting

Ensure that MySQL is correctly installed. You can check the status with systemctl status mysqld.

If the service fails to start, check the error logs in /var/log/mysqld.log for details.

Firewall Not Opening Ports

Ensure that firewalld is running and configured correctly.

You can verify with firewall-cmd --list-ports.

Apache HTTPD Not Starting

Check Apache error logs (/var/log/httpd/error_log) for potential configuration issues.

Ensure that the httpd service is running with systemctl status httpd.

PHP Not Working

Ensure that php-fpm is enabled and running.

Verify the configuration in /etc/php-fpm.d/www.conf.

7. Maintenance
Updating Dependencies

To update any dependencies or services:

ansible-playbook update_httpd.yml
ansible-playbook update_php.yml


You can also run the playbooks again if updates or changes to the environment are required.

Adding New Features

To add new features or configurations to the website, you can create new playbooks and add tasks for your specific needs. For instance, to add a new page or service, write a playbook to install it and update Apache configurations accordingly.