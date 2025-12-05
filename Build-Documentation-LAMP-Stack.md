# Build Documentation - SYS-255 Final Project

**Authors:** Jayden Falcone & Logan Savage  
**Project:** Automated LAMP Stack Deployment

---

## What This Project Does

This project automatically sets up a complete web server with:
- Apache web server
- MySQL database
- PHP programming language
- A working guestbook web application

Everything is automated using Ansible - just run one command and it sets up everything.

---

## What You Need

### Before You Start

**Software Required:**
- Rocky Linux 8/9 (or similar RHEL-based Linux)
- Root/sudo access
- Internet connection

---

## Quick Start Guide

### Step 1: Install Ansible

```bash
sudo dnf install ansible git -y
```

### Step 2: Download the Project

```bash
git clone https://github.com/JFalconeGIT/Sys-255-Final-Project.git
cd Sys-255-Final-Project/sysfinal
```

### Step 3: Run the Automation

```bash
ansible-playbook ansible1.yml
```

That's it! Wait 5-10 minutes for everything to install.

---

## What Gets Installed

### Security Setup
- SSH root login disabled
- Firewall configured (ports 80 and 443 open)

### Web Server Stack
- **Apache** - serves web pages
- **MySQL** - stores data
- **PHP** - runs dynamic code

### Web Application
- Landing page at `http://[your-server-ip]/`
- Guestbook app at `http://[your-server-ip]/index.php`

### Database
- Database name: `lamp_stack_delicious_and_stuff`
- Database user: `cluck`
- Database password: `cluckchair`
- MySQL root password: `SavCone255!`

---

## Testing It Works

### Check Services Are Running

```bash
sudo systemctl status httpd
sudo systemctl status mysqld
sudo systemctl status php-fpm
```

All should say "active (running)".

### Test the Website

1. Find your server's IP address:
```bash
hostname -I
```

2. Open a web browser and go to:
```
http://[your-ip-address]
```

3. You should see the welcome page.

4. Click the link to test the guestbook.

### Test the Guestbook

1. Go to `http://[your-ip-address]/index.php`
2. Enter a name and message
3. Click Submit
4. Your message should appear on the page

---

## File Descriptions

### ansible1.yml
The main automation script. Does everything automatically:
1. Secures SSH
2. Opens firewall ports
3. Installs Apache, MySQL, PHP
4. Sets up database
5. Deploys website files

### basicwebpage.html
Simple landing page that welcomes visitors and links to the guestbook.

### index.php
The guestbook application. Shows all messages and lets people add new ones.

### save.php
Handles form submissions. Takes user input and saves it to the database.

---

## Common Problems & Fixes

### Problem: "Permission denied"
**Fix:**
```bash
# Make sure you're using sudo
sudo ansible-playbook ansible1.yml
```

### Problem: "Firewalld not found"
**Fix:**
```bash
sudo dnf install firewalld -y
sudo systemctl start firewalld
```

### Problem: Website doesn't load
**Fix:**
```bash
# Restart Apache
sudo systemctl restart httpd

# Check firewall
sudo firewall-cmd --add-service=http --permanent
sudo firewall-cmd --reload
```

### Problem: Database connection error
**Fix:**
```bash
# Restart MySQL
sudo systemctl restart mysqld

# Check if database exists
sudo mysql -u root -p
# Enter password: SavCone255!
SHOW DATABASES;
```

### Problem: PHP not working
**Fix:**
```bash
# Restart PHP and Apache
sudo systemctl restart php-fpm
sudo systemctl restart httpd
```

---

## Checking Logs

If something breaks, check these logs:

```bash
# Apache errors
sudo tail -f /var/log/httpd/error_log

# MySQL errors
sudo tail -f /var/log/mysqld.log

# System messages
sudo journalctl -xe
```

---

## What Each Part Does

### The Ansible Playbook Does This (In Order):

1. **Disable root SSH** - Makes server more secure
2. **Open firewall ports** - Lets web traffic through
3. **Install Apache** - Web server software
4. **Install MySQL** - Database software
5. **Secure MySQL** - Remove test accounts and set password
6. **Install PHP** - Programming language for dynamic pages
7. **Create database** - Makes the guestbook database
8. **Deploy files** - Copies your web pages to the server
9. **Restart services** - Makes sure everything is running

### The Database Structure:

```
Table: guestbook
- id (auto-generated number)
- name (person's name)
- message (their message)
- created_at (timestamp)
```

---

## Quick Command Reference

```bash
# Start/Stop/Restart Services
sudo systemctl start httpd
sudo systemctl stop httpd
sudo systemctl restart httpd

# Same for mysqld and php-fpm

# Check if service is running
sudo systemctl status httpd

# View website files
ls -la /var/www/html/

# Connect to database
sudo mysql -u root -p

# Check open ports
sudo firewall-cmd --list-all

# Find your IP address
hostname -I
```

---

## Project Files Location

After deployment, files are here:

```
/var/www/html/
├── index.html          (basicwebpage.html)
├── index.php           (guestbook app)
└── save.php            (form handler)
```

---

## Getting Help

**If something doesn't work:**

1. Check the logs (see "Checking Logs" section)
2. Make sure all services are running (see "Testing It Works")
3. Try running the playbook again: `ansible-playbook ansible1.yml`
4. Check the "Common Problems" section above

**Repository:** https://github.com/JFalconeGIT/Sys-255-Final-Project

---

## Summary

**To deploy everything:**
```bash
git clone https://github.com/JFalconeGIT/Sys-255-Final-Project.git
cd Sys-255-Final-Project/sysfinal
ansible-playbook ansible1.yml
```

**To test it worked:**
```bash
# Check services
sudo systemctl status httpd mysqld php-fpm

# Visit in browser
http://[your-ip-address]
```

**Default credentials:**
- MySQL root: `SavCone255!`
- DB user: `cluck`
- DB pass: `cluckchair`

**⚠️ Change passwords for production use!**

---

*This project automates the complete setup of a LAMP stack web server for SYS-255 coursework.*