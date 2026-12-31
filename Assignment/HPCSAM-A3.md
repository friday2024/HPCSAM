# HPCSAM Assignment 3 — LVM Storage & NFS Server Setup

**Storage Server:** `storage.param.com` (`192.168.100.20`)(`Ubuntu 24.04.4 LTS`)  
**Domain:** `param.com` (`192.168.100.0/24`)

---

## 1. Add a New Virtual Disk & Verify Detection

In VMware Workstation, add a **25 GB SCSI Hard Disk** (`Hard Disk 2`) to the `storage` VM, then verify detection inside Ubuntu:

```bash
lsblk
```

Expected new block device: `/dev/sdb` (`25G`, type `disk`).

---

## 2. Partition `/dev/sdb` with `fdisk` (MBR + Linux LVM)

Create one primary partition (`5G`), one extended partition (`15G`), and two logical partitions (`2G` and `10G`), all set to type **`8e` (Linux LVM)**:

```bash
sudo fdisk /dev/sdb
```

Sequence inside `fdisk`:
1. `n` → `p` → `1` → default first sector → `+5G` (creates `/dev/sdb1`, `5G`)
2. `n` → `e` → `2` → default first sector → `+15G` (creates `/dev/sdb2`, `15G` extended container)
3. `t` → `1` → `8e` (set `/dev/sdb1` to **Linux LVM**)
4. `n` → `l` → default first sector → `+2G` (creates `/dev/sdb5`, `2G`)
5. `n` → `l` → default first sector → `+10G` (creates `/dev/sdb6`, `10G`)
6. `t` → `5` → `8e` (set `/dev/sdb5` to **Linux LVM**)
7. `t` → `6` → `8e` (set `/dev/sdb6` to **Linux LVM**)
8. `p` (verify layout) → `w` (write and exit)

Verify updated partition table:

```bash
lsblk
```

| Partition | Size | Type | ID |
| :--- | :---: | :--- | :---: |
| `/dev/sdb1` | `5G` | Primary (`Linux LVM`) | `8e` |
| `/dev/sdb2` | `15G` | Extended | `5` |
| `/dev/sdb5` | `2G` | Logical (`Linux LVM`) | `8e` |
| `/dev/sdb6` | `10G` | Logical (`Linux LVM`) | `8e` |

---

## 3. Create LVM Physical Volumes, Volume Group & Logical Volumes

### 3.1 Install `lvm2`

```bash
sudo apt update && sudo apt install -y lvm2
```

### 3.2 Create Physical Volumes (PVs)

```bash
sudo pvcreate /dev/sdb1 /dev/sdb5 /dev/sdb6
sudo pvs
```

### 3.3 Create Volume Group (`nfs-vg`) with `8M` Physical Extent Size

```bash
sudo vgcreate -s 8M nfs-vg /dev/sdb1 /dev/sdb5 /dev/sdb6
sudo vgs
```

### 3.4 Create the 3 Logical Volumes (LVs)

```bash
sudo lvcreate -l 256  
