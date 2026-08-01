# AWS Terraform & Ansible Automation Project

## Project Overview

This project demonstrates how to provision AWS infrastructure using Terraform and automate server configuration with Ansible.

The environment consists of one Control Server and three Web Servers. Terraform was used to create the AWS infrastructure, while Ansible was used to install and configure NGINX across all web servers from the Control Server.

---

## Project Objectives

- Provision AWS infrastructure using Terraform
- Create one Control Server
- Create three Web Servers
- Configure a Security Group
- Connect to EC2 instances using SSH
- Install Ansible
- Create an Ansible Inventory
- Create an Ansible Playbook
- Deploy NGINX to multiple servers simultaneously
- Verify successful deployment

---

## Technologies Used

- AWS EC2
- Terraform
- Ansible
- Amazon Linux 2023
- Linux
- SSH
- Git
- GitHub

---

## Project Architecture

```
                    Terraform
                         │
                         ▼
                    AWS Infrastructure
                         │
        ┌────────────────┼────────────────┐
        │                │                │
        ▼                ▼                ▼
 Control Server      Web Server 1    Web Server 2
                          │
                          ▼
                    Web Server 3
                         │
                         ▼
                     Ansible
                         │
                         ▼
              Install & Configure NGINX
```

---

## Files Included

| File | Description |
|------|-------------|
| main.tf | Creates AWS infrastructure |
| inventory.ini | Lists the web servers Ansible manages |
| playbook.yml | Installs and starts NGINX |
| .gitignore | Prevents sensitive and generated files from being committed |

---

## Skills Demonstrated

- Infrastructure as Code (Terraform)
- Configuration Management (Ansible)
- AWS EC2 Deployment
- Linux Administration
- SSH Connectivity
- Cloud Automation
- Git Version Control
- GitHub
- Troubleshooting

---

## Challenges & Troubleshooting

During deployment, one web server became unreachable over SSH while running the Ansible playbook.

Instead of immediately rebuilding the server, I:

- Reviewed the error message
- Verified the inventory configuration
- Tested SSH connectivity directly
- Rebooted the EC2 instance
- Confirmed SSH connectivity
- Successfully reran the Ansible commands

This experience reinforced the importance of methodical troubleshooting and validating one component at a time.

---

## Lessons Learned

This project helped me understand how Terraform and Ansible complement one another.

Terraform provisions cloud infrastructure, while Ansible automates software installation and server configuration after the infrastructure has been deployed.

I also strengthened my troubleshooting skills by working through Terraform configuration issues, SSH connectivity problems, Git version control, and Ansible automation.

---

## Author

**Destini Jerido-Jones**

Cloud Engineering Student

Building AWS, Terraform, Linux, and Automation projects while expanding my cloud engineering portfolio.