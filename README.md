# Ansible

## Inventory
- `web1` (staging), `web2` (production)
- `webservers` объединяет staging и production
- `localhost` - локальная проверка

## Playbooks
- `playbook.yml` - установка Nginx и настраиваемый сайт
- `install-git.yml` - установка Git
- `remove-git.yml` - удаление Git

## Usage
```bash
ansible-playbook -i inventory.ini playbook.yml -K
ansible-playbook -i inventory.ini install-git.yml -K
ansible-playbook -i inventory.ini remove-git.yml -K
