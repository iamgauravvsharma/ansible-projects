Ansible Projects (Beginner + Mid Level)

This repository contains Ansible Playbooks & Roles designed to learn and practice Automation, Configuration Management, Server Provisioning, and DevOps workflows.
All playbooks follow reusable, modular, production-style patterns.

---


📁 Repository Structure

ansible-projects/

  • Basic Reusable Templates

        01. ad-hoc-commands.md
        02. inventory-examples/
        03. simple-playbook.yaml
        04. variables-and-facts.yaml
        05. handlers-example.yaml
        06. templates-example/
        07. roles-basics/
        
  • PROJECTS/


        01. nginx-automation/
        02. apache-deployment/
        03. multi-server-setup/
        04. user-management/
        05. docker-installation/
        06. k8s-node-setup/
        07. aws-ec2-provisioning/
        08. monitoring-agent-setup/
        09. ci-pipeline-ansible/
        10. complete-end-to-end-infra/

🧠 Skills Covered

  • YAML & Ansible Playbook Writing

  • Ansible Ad-Hoc Commands

  • Inventory (INI + YAML)

  • Variables, Facts, Templates (Jinja2)

  • Handlers & Conditionals

  • Ansible Roles (Reusable Structure)

  • Idempotent Server Configuration

  • Docker/K8s Automation

  • AWS EC2 Provisioning (with dynamic inventories)

  • End-to-End Infra Automation

---


🚀 Purpose

  • This repo demonstrates:

    ✔ Strong Ansible fundamentals
    
    ✔ Reusable roles & modular playbooks
    
    ✔ Real DevOps automation + provisioning
    
    ✔ Production-level patterns used by companies
    
    ✔ Complete Beginner → Mid Level project showcase

  Ideal for interviews, hiring tests, portfolio & resume projects.

---


📌 Usage

  • Clone repository:
          git clone https://github.com/username/ansible-projects

  • Run a playbook:
          ansible-playbook -i inventory playbook.yaml

  • Run with tags:
          ansible-playbook site.yaml --tags "install"

  • Test ad-hoc:
          ansible all -m ping

---


⚠ Disclaimer

This repository is created for learning, practice, and interview preparation.
These playbooks are tested on Linux environments (Ubuntu/CentOS).
Before using in production, review variables, credentials, and environment configs.

The author is not responsible for any misconfigurations when used on live systems.


---
