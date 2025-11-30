Ansible playbook to install Nextcloud Desktop Client (AppImage)
===============================================================

Setup
------

Install Ansible

```
python3 -m pip install --user ansible
```

### Run he playbook

```bash
ansible-playbook -i hosts.yml main.yml \
  -e install_dir=$HOME/Software \
  -e autostart_dir=$HOME/.config/autostart \
  -e nextcloud_client_version=4.0.2
```

### Todo
Improve variables
Pass variables in docker compose
