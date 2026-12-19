Ansible playbook to install Nextcloud Desktop Client (AppImage)
===============================================================

A simple ansible playbook to install or update the Nextcloud Desktop Client, using the AppImage.

Requirements
------------

Install Ansible

```
sudo apt install pipx
pipx install ansible-core
```

Run the playbook
----------------

```bash
ansible-playbook -i hosts.yml main.yml \
  -e install_dir=$HOME/Software \
  -e autostart_dir=$HOME/.config/autostart \
  -e nextcloud_client_version=4.0.2
```
