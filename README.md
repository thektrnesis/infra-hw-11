# ДЗ 11. Ansible

Автоматизация развёртывания **node_exporter**, **Prometheus** и **Grafana** на трёх ВМ (1× deploy, 2× worker)

## Архитектура

| Узел | Группа inventory | Компоненты |
|------|------------------|------------|
| deploy-1 | `deploy` | node_exporter, Prometheus, Grafana; Floating IP для доступа к UI |
| worker-1, worker-2 | `worker` | node_exporter |

Prometheus на deploy собирает метрики со всех трёх узлов по приватным адресам (`monitoring_host`). Grafana использует Prometheus как datasource; дашборд node_exporter подключается через file provisioning.

## Структура проекта

```
ansible/
├── ansible.cfg              # inventory, roles_path
├── inventory/
│   └── hosts.yml            # фактические IP
├── group_vars/
│   ├── all.yml              # версии, порты, пути
│   ├── deploy.yml
│   ├── worker.yml
│   └── deploy/vault.yml     # grafana_admin_password (ansible-vault)
├── playbooks/
│   ├── site.yml             # основное развёртывание
│   └── check.yml            # проверка exporters и Prometheus targets
└── roles/
    ├── node_exporter/       # бинарник + systemd, все хосты
    ├── prometheus/          # бинарник + prometheus.yml.j2, только deploy
    └── grafana/             # .deb + provisioning, только deploy
```

### Роли

| Роль | Шаблоны | Назначение |
|------|---------|------------|
| `node_exporter` | `node_exporter.service.j2` | Установка Prometheus Node Exporter, порт из переменной `node_exporter_port` |
| `prometheus` | `prometheus.yml.j2`, `prometheus.service.j2` | Список targets формируется циклом по `groups['all']` и `monitoring_host` |
| `grafana` | `grafana.ini.j2`, datasource/dashboard provisioning | Datasource Prometheus; дашборд `Node Exporter (HW11)` из `files/node_exporter_dashboard.json` |

Параметры (версии, порты, URL datasource) задаются в `group_vars/all.yml` и inventory

## Запуск

Требования: Ansible 2.14+, SSH-доступ к ВМ, заполненный `inventory/hosts.yml`, зашифрованный `group_vars/deploy/vault.yml`.

```bash
cd ansible
ansible all -m ping --ask-vault-pass
ansible-playbook playbooks/site.yml --ask-vault-pass
ansible-playbook playbooks/check.yml --ask-vault-pass
```

Порядок в `site.yml`: `node_exporter` → `prometheus` → `grafana` (на группе `deploy`).

## Результат

Grafana
<img width="1512" height="847" alt="image" src="https://github.com/user-attachments/assets/eeba03c6-d6d6-4f80-a937-377f223d7392" />

Prometheus
<img width="1512" height="490" alt="image" src="https://github.com/user-attachments/assets/3a398b90-3816-4acf-a2db-4be10996adfb" />


