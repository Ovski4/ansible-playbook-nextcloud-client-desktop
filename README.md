Ansible playbook to install Nextcloud Desktop Client (AppImage)
===============================================================

A simple ansible playbook to install or update the Nextcloud Desktop Client, using the AppImage.

Requirements
------------

Install Ansible

```
python3 -m pip install --user ansible
```

Run the playbook
----------------

```bash
ansible-playbook -i hosts.yml main.yml \
  -e install_dir=$HOME/Software \
  -e autostart_dir=$HOME/.config/autostart \
  -e nextcloud_client_version=4.0.2
```
