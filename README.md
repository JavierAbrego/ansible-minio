# Ansible Playbook para Instalar Cluster de MinIO

Este playbook instala un cluster distribuido de MinIO (versión open source) en 3 nodos.

## Requisitos Previos

- Ansible instalado en el equipo de control
- Acceso SSH a los nodos destino (10.40.0.2, 10.40.0.3, 10.40.0.4)
- Los nodos deben tener Ubuntu/Debian con acceso root o sudo
- Conectividad de red entre los nodos del cluster

## Configuración por Defecto

- **Usuario por defecto**: `minioadmin`
- **Contraseña por defecto**: `minioadmin`
- **Puerto MinIO**: 9000
- **Puerto Consola Web**: 9001
- **Directorio de datos**: `/data`
- **Hosts**: 10.40.0.2, 10.40.0.3, 10.40.0.4

## Uso

### 1. Configurar acceso SSH

Asegúrate de tener acceso SSH a los nodos:

```bash
ssh-copy-id root@10.40.0.2
ssh-copy-id root@10.40.0.3
ssh-copy-id root@10.40.0.4
```

### 2. Ejecutar el playbook

```bash
ansible-playbook -i inventory.ini playbook.yml
```

### 3. Verificar la instalación

Después de la instalación, puedes acceder a:

- **API S3**: `http://10.40.0.2:9000` (o cualquier nodo del cluster)
- **Consola Web**: `http://10.40.0.2:9001`

## Personalización

### Cambiar credenciales por defecto

Edita el archivo `vars/defaults.yml`:

```yaml
minio_access_key: "tu_usuario"
minio_secret_key: "tu_contraseña_segura"
```

### Cambiar hosts del cluster

Edita el archivo `inventory.ini` con tus direcciones IP.

### Cambiar versión de MinIO

Edita `vars/defaults.yml` y cambia la variable `minio_version`.

## Verificación del Cluster

Para verificar que el cluster está funcionando correctamente:

```bash
# Conectar con MinIO Client desde uno de los nodos
/usr/local/bin/mc alias set myminio http://localhost:9000 minioadmin minioadmin

# Listar nodos del cluster
/usr/local/bin/mc admin info myminio
```

## Notas Importantes

- Este playbook instala la versión open source de MinIO
- Los datos se almacenan en `/data`
- El cluster se configura automáticamente con los 3 nodos
- Se recomienda cambiar las credenciales por defecto después de la instalación
- Asegúrate de que el directorio `/data` tenga suficiente espacio en disco