# The Immutable Web Gate

An Ansible-driven project to automate the deployment of a hardened Nginx web server.

## Features
- **Security:** Encrypted credentials via Ansible Vault.
- **Dynamic:** Jinja2 templates for real-time system reporting.
- **Resilient:** Self-healing tasks for firewall and dependency management.

## Usage
1. Clone the repo.
2. Create your own `vars/secrets.yml`.
3. Run: `ansible-playbook deploy_webstack.yml -i hosts.ini --ask-vault-pass --ask-become-pass`
