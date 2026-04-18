# Modular Nginx Deployment with Ansible

Ansible playbook to install Nginx and deploy a static website to an Azure VM.

## Project Structure

```
modular_nginx/
├── files/
│   └── index.html          # Static website content
├── inventory.ini            # Target host(s) and SSH config
├── webserver-deploy.yml     # Main playbook
└── README.md
```

## Prerequisites

- Use Ad-Hoc-Automation-on-Azure as guide to deploy VM (only 1 VM for testing)
  https://github.com/minciso/Ad-Hoc-Automation-on-Azure
- Ansible installed on your local machine
- SSH private key at `~/.ssh/id_rsa` with access to the target VM
- Target VM running Ubuntu (uses `apt` package manager)

## Usage

Run the full playbook:

```bash
ansible-playbook -i inventory.ini webserver-deploy.yml
```

## What It Does

1. **Installs Nginx** — ensures Nginx is installed and up to date on all `[web]` hosts
2. **Deploys static content** — copies `files/index.html` to `/var/www/html/index.html`
3. **Restarts Nginx** — applies the changes by restarting the service

## Inventory

The `inventory.ini` file targets a single Azure VM (`20.219.132.207`) using the `azureuser` account and SSH key authentication. Update the IP address as needed.
