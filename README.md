# Ansible Docker Lab

Automatización de la instalación de nginx en servidores simulados con Docker y Ansible.

## Requisitos
- Docker
- Ansible
- sshpass

## Estructura del proyecto
```
ansible-docker-lab/
├── Dockerfile
├── docker-compose.yml
├── inventory.ini
├── playbook.yml
├── README.md
└── site/
    └── index.html
```

## Uso

### 1. Levantar los contenedores
```bash
docker compose up --build -d
```

### 2. Verificar conexión con Ansible
```bash
ansible -i inventory.ini all -m ping
```

### 3. Ejecutar el playbook
```bash
ansible-playbook -i inventory.ini playbook.yml
```

### 4. Verificar el resultado
```bash
curl http://localhost:8081
curl http://localhost:8082
```
