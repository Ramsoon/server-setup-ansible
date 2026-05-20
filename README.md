# Ansible Nginx Installer

This repository contains an Ansible playbook that installs and starts Nginx on Ubuntu target servers from a local Ubuntu control machine.

## Files

- `nginx-playbook.yaml` - Ansible playbook that installs Nginx and starts the Nginx service.
- `inventory` - Ansible inventory file defining the target hosts.

## Prerequisites

- Ubuntu installed on the control machine (your local host).
- Remote Ubuntu target servers accessible via SSH.
- SSH access configured from the control machine to the target servers.

## Setup on Ubuntu (control machine)

1. Update package lists:

   ```bash
   sudo apt update
   ```

2. Install Ansible:

   ```bash
   sudo apt install -y ansible
   ```

3. Verify Ansible is installed:

   ```bash
   ansible --version
   ```

## Configure SSH access

Ansible uses SSH to connect to remote hosts. You should create an SSH key pair on your Ubuntu control machine and copy the public key to each target server.

1. Generate an SSH key pair if you do not already have one:

   ```bash
   ssh-keygen -t rsa -b 4096 -C "ansible@localhost"
   ```

   Accept the default file location (`~/.ssh/id_rsa`) and provide a passphrase if desired.

2. Copy the public key to each target server:

   ```bash
   ssh-copy-id ubuntu@TARGET_SERVER_IP
   ```

   Replace `TARGET_SERVER_IP` with the IP address of each remote server. If your remote username is not `ubuntu`, replace it with the correct user.

3. Test SSH connectivity:

   ```bash
   ssh ubuntu@TARGET_SERVER_IP
   ```

   If the connection succeeds without asking for a password, SSH key authentication is working.

## Configure the inventory file

The `inventory` file lists the target servers in groups. Your current inventory uses a group named `dbservers` for the remote hosts.

Example `inventory` contents:

```ini
[appservers]
195.7.5.147

[dbservers]
13.222.180.115
```

Update these IP addresses with your actual target servers.

## Run the playbook

From the `ansible` directory, execute:

```bash
ansible-playbook -i inventory nginx-playbook.yaml
```

This command runs the playbook against the hosts defined in your inventory.

## What the playbook does

The playbook performs these tasks on target hosts in the `dbservers` group:

- Installs `nginx` using the `apt` module.
- Starts the `nginx` service using the `service` module.

## Optional: Check connectivity with Ansible

Before running the playbook, you can confirm Ansible can reach the hosts:

```bash
ansible -i inventory dbservers -m ping
```

If successful, you will get a `pong` response from each host.

## Notes

- Ensure your target servers are reachable from the control machine.
- If you use a different SSH user, update your inventory or use `ansible_user` in the inventory.
- For a production-ready setup, consider adding `ansible.cfg` and host-specific variables.
