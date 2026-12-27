# HPC Cluster Storage: LVM + NFSv4 Server & Client Setup

This repository documents the step-by-step configuration of an **LVM-backed NFSv4 Storage Server** (`storage.param.com` / `192.168.100.100`) and an **NFSv4 Client** (`192.168.100.110`) on Ubuntu Linux.

## Network Topology

| Role | Hostname | Interface | IP Address | DNS Server |
| :--- | :--- | :--- | :--- | :--- |
| **Head / DNS** | `head.param.com` | `ens37` | `192.168.100.128/24` | Self |
| **NFS Server** | `storage.param.com` | `ens33` / Internal | `192.168.100.100/24` | `192.168.100.128` |
| **NFS Client** | `client-01.param.com` | `ens33` | `192.168.100.110/24` | `192.168.100.128` |

---

## 1. NFS Server Configuration (`storage.param.com`)

### 1.1 Hostname & Packages
*(Keep the VM on NAT while installing packages, then switch to Host-Only/Internal network.)*

```bash
sudo hostnamectl set-hostname storage.param.com
sudo apt update && sudo apt install -y lvm2 nfs-kernel-server
```

### 1.2 Partition Disk (`/dev/sdb`) with `fdisk`
```bash
sudo fdisk /dev/sdb
```
Create the following partition layout inside `fdisk`:
- `n` → `p` → `1` → Enter → `+5G` (Primary: `/dev/sdb1`)
- `n` → `e` → `2` → Enter → `+15G` (Extended: `/dev/sdb2` — **do not format**)
- `n` → Enter → `+2G` (Logical: `/dev/sdb5`)
- `n` → Enter → `+10G` (Logical: `/dev/sdb6`)
- Set type to **Linux LVM (`8e`)**:
  - `t` → `1` → `8e`
  - `t` → `5` → `8e`
  - `t` → `6` → `8e`
- `w` (Write changes and exit)

Refresh the partition table:
```bash
sudo partprobe /dev/sdb
lsblk
```

### 1.3 Create LVM (PV → VG → LV)
```bash
sudo pvcreate /dev/sdb1 /dev/sdb5 /dev/sdb6
sudo vgcreate -s 8M nfs-vg /dev/sdb1 /dev/sdb5 /dev/sdb6

sudo lvcreate -l 640 -n home-nfs nfs-vg       # 640 × 8M = 5 GB
sudo lvcreate -l 256 -n opt-env nfs-vg        # 256 × 8M = 2 GB
sudo lvcreate -l 1024 -n project-data nfs-vg  # 1024 × 8M = 8 GB

sudo pvs && sudo vgs && sudo lvs
```

### 1.4 Format & Mount Volumes Locally
```bash
sudo mkfs.ext4 /dev/nfs-vg/home-nfs
sudo mkfs.ext4 /dev/nfs-vg/opt-env
sudo mkfs.ext4 /dev/nfs-vg/project-data

sudo mkdir -p /export/home /export/project /export/opt
sudo chown nobody:nogroup /export
sudo chmod 755 /export

sudo mount /dev/nfs-vg/home-nfs /export/home
sudo mount /dev/nfs-vg/project-data /export/project
sudo mount /dev/nfs-vg/opt-env /export/opt
```

Persist mounts in **`/etc/fstab`**:
```fstab
/dev/nfs-vg/home-nfs     /export/home     ext4  defaults  0 2
/dev/nfs-vg/project-data /export/project  ext4  defaults  0 2
/dev/nfs-vg/opt-env      /export/opt      ext4  defaults  0 2
```

Verify:
```bash
sudo mount -a
df -h | grep /export
```

### 1.5 Configure NFSv4 Exports & ID Mapping

**`/etc/exports`**:
```exports
# NFSv4 Pseudo-Root
/export          192.168.100.0/24(ro,fsid=0,no_subtree_check)

# User home directories (safe sync writes)
/export/home     192.168.100.0/24(rw,sync,no_subtree_check,no_root_squash,fsid=1)

# Scratch / project data (fast async writes)
/export/project  192.168.100.0/24(rw,async,no_subtree_check,no_root_squash,fsid=2)

# Shared software stack (read-only)
/export/opt      192.168.100.0/24(ro,sync,no_subtree_check,root_squash,fsid=3)
```

**`/etc/idmapd.conf`** (under `[General]`):
```ini
Domain = param.com
```

**`/etc/default/nfs-kernel-server`**:
```bash
RPCNFSDCOUNT=8
```

### 1.6 Apply & Start NFS Server
```bash
sudo exportfs -rav
sudo systemctl enable --now nfs-kernel-server
sudo systemctl restart nfs-kernel-server
sudo exportfs -v
```

---

## 2. NFS Client Configuration (`client-01.param.com`)

### 2.1 Configure Static IP & Primary DNS (`ens33`)

Create/edit **`/etc/netplan/01-ens33-static.yaml`**:
```yaml
network:
  version: 2
  renderer: NetworkManager
  ethernets:
    ens33:
      dhcp4: false
      addresses:
        - 192.168.100.110/24
      nameservers:
        search: [param.com]
        addresses:
          - 192.168.100.128
          - 192.168.110.128
```

Apply Netplan:
```bash
sudo chmod 600 /etc/netplan/01-ens33-static.yaml
sudo netplan try
sudo netplan apply
ip -br a
ping -c 2 192.168.100.100
```

### 2.2 Install NFS Client Package
```bash
sudo apt update && sudo apt install -y nfs-common
```

### 2.3 Configure ID Mapping
Edit **`/etc/idmapd.conf`**:
```ini
[General]
Domain = param.com

[Mapping]
Nobody-User = nobody
Nobody-Group = nogroup
```

### 2.4 Create Mount Points Under `/exports/`
```bash
sudo mkdir -p /exports/home /exports/project /exports/opt
```

### 2.5 Test Mounts Manually
```bash
sudo mount -t nfs4 -o rsize=1048576,wsize=1048576,sec=sys 192.168.100.100:/home /exports/home
sudo mount -t nfs4 -o rsize=1048576,wsize=1048576,sec=sys 192.168.100.100:/project /exports/project
sudo mount -t nfs4 -o rsize=1048576,wsize=1048576,sec=sys 192.168.100.100:/opt /exports/opt
```

### 2.6 Persist Mounts in `/etc/fstab`
```fstab
192.168.100.100:/home     /exports/home     nfs4  _netdev,auto,sec=sys,rsize=1048576,wsize=1048576  0 0
192.168.100.100:/project  /exports/project  nfs4  _netdev,auto,sec=sys,rsize=1048576,wsize=1048576  0 0
192.168.100.100:/opt      /exports/opt      nfs4  _netdev,auto,sec=sys,rsize=1048576,wsize=1048576  0 0
```

Reload and mount:
```bash
sudo systemctl daemon-reload
sudo mount -a
```

---

## 3. Verification Checklist

```bash
# Check mounted NFSv4 filesystems
df -hT /exports/home /exports/project /exports/opt
findmnt -t nfs4

# Test read/write on /exports/project (should succeed)
touch /exports/project/testfile && rm /exports/project/testfile

# Test read-only on /exports/opt (should fail with "Read-only file system")
touch /exports/opt/testfile
```
