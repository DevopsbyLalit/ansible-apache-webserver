# Apache Web Server Automation using Ansible

## 📌 Project Overview
This project demonstrates how to automate the setup of an Apache Web Server on Linux using **Ansible Playbook**.

## 🚀 Steps Automated
- Install Apache
- Start and enable Apache service
- Deploy a sample index.html

## 🛠️ Tech Stack
- Ansible
- Linux (RHEL / CentOS / Amazon Linux)
- Apache HTTP Server

- 
<img width="1920" height="1080" alt="Screenshot (80)" src="https://github.com/user-attachments/assets/de8e2681-00ee-4a0e-8095-f61dfd6f0930" />

## ▶️ Run Instructions
```bash
ansible-playbook -i inventory.ini apache_web.yml


✨ Output

Apache installed

Service enabled & running

Website accessible at http://<server-ip>


