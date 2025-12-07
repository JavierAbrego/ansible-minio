# Ansible Playbook for Installing MinIO Cluster

This playbook installs a distributed MinIO cluster (open source version) on 3 nodes.

## Prerequisites

- Ansible installed on the control machine
- SSH access to target nodes (10.40.0.2, 10.40.0.3, 10.40.0.4)
- Nodes must have Ubuntu/Debian with root or sudo access
- Network connectivity between cluster nodes

## Default Configuration

- **Default user**: `minioadmin`
- **Default password**: `minioadmin`
- **MinIO port**: 9000
- **Web Console port**: 9001
- **Data directory**: `/data`
- **Hosts**: 10.40.0.2, 10.40.0.3, 10.40.0.4

## Usage

### 1. Configure SSH access

Make sure you have SSH access to the nodes:

```bash
ssh-copy-id root@10.40.0.2
ssh-copy-id root@10.40.0.3
ssh-copy-id root@10.40.0.4
```

### 2. Run the playbook

```bash
ansible-playbook -i inventory.ini playbook.yml
```

### 3. Verify the installation

After installation, you can access:

- **S3 API**: `http://10.40.0.2:9000` (or any cluster node)
- **Web Console**: `http://10.40.0.2:9001`

## Customization

### Change default credentials

Edit the `vars/defaults.yml` file:

```yaml
minio_access_key: "your_username"
minio_secret_key: "your_secure_password"
```

### Change cluster hosts

Edit the `inventory.ini` file with your IP addresses.

### Change MinIO version

Edit `vars/defaults.yml` and change the `minio_version` variable.

## Cluster Verification

To verify that the cluster is working correctly:

```bash
# Connect with MinIO Client from one of the nodes
/usr/local/bin/mc alias set myminio http://localhost:9000 minioadmin minioadmin

# List cluster nodes
/usr/local/bin/mc admin info myminio
```

## Important Notes

- This playbook installs the open source version of MinIO
- Data is stored in `/data`
- The cluster is automatically configured with the 3 nodes
- It is recommended to change the default credentials after installation
- Make sure the `/data` directory has sufficient disk space