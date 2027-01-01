# HPCSAM Assignment 4 — HPC Storage, Chrony, BIND9 DNS & Kea DHCP

**OS:** Ubuntu 24.04.4 LTS (`noble`)  
**Nodes:** `head.param.com` (`192.168.110.128` / `192.168.100.128`), `storage.param.com` (`192.168.100.20`), `compute-01` (`192.168.100.101`)

---

## Task 1 — NFS Shared Storage on `/hpcdata` (`storage.param.com`)

### 1.1 Partition, Format (XFS) & Mount `/dev/sdc1`

Attach a **20 GB** virtual disk (`sdc`) in VMware Workstation, then partition and format it:

```bash
sudo fdisk /dev/sdc
# Inside fdisk: n -> p -> 1 -> (default start) -> (default end, 20G) -> w
sudo partprobe /dev/sdc
sudo apt-get update && sudo apt-get install -y xfsprogs
sudo mkfs.xfs -f /dev/sdc1
sudo mkdir -p /hpcdata
```

Add to `/etc/fstab`:

```text
/dev/sdc1  /hpcdata  xfs  defaults,noatime  0  2
```

Mount and verify:

```bash
sudo systemctl daemon-reload
sudo mount -a
df -hT /hpcdata
```

### 1.2 Export `/hpcdata` in `/etc/exports`

```text
# NFSv4 pseudo-root
/exports          *(ro,fsid=0,no_subtree_check)

# User home directories (integrity priority)
/exports/home     192.168.100.0/24(rw,sync,no_subtree_check,no_root_squash,fsid=1)

# Shared software stack (read-only)
/exports/opt      192.168.100.0/24(ro,sync,no_subtree_check,root_squash,fsid=3)

# HPC shared storage
/hpcdata          192.168.100.0/24(rw,sync,no_subtree_check,no_root_squash)
```

Apply exports, enable services, and allow NFS/RPC ports in UFW:

```bash
sudo exportfs -rav
sudo systemctl enable --now rpcbind nfs-kernel-server
sudo ufw allow from 192.168.100.0/24 to any port 111
sudo ufw allow from 192.168.100.0/24 to any port 2049
rpcinfo -p localhost | grep -E 'portmapper|nfs|mountd'
```

### 1.3 Mount on Client (`compute-01`)

Add to `/etc/fstab` on `compute-01`:

```text
192.168.100.128:/hpcdata  /mnt/hpcdata  nfs  rw,hard,intr,_netdev  0  0
```

Verify:

```bash
sudo mkdir -p /mnt/hpcdata
showmount -e 192.168.100.128
sudo systemctl daemon-reload
sudo mount -av
```

---

## Task 2 — LVM Volume Group `myvol` & Logical Volume `my_lvm` (`/common`)

Attach a **20 GB** disk (`sdd`), then create a `16M` extent volume group and a `64`-extent (`1 GiB`) XFS volume:

```bash
sudo apt-get update && sudo apt-get install -y lvm2 xfsprogs
sudo pvcreate /dev/sdd
sudo vgcreate -s 16M myvol /dev/sdd
sudo lvcreate -l 64 -n my_lvm myvol
sudo mkfs.xfs -f /dev/myvol/my_lvm
sudo mkdir -p /common
echo "/dev/myvol/my_lvm  /common  xfs  defaults,noatime  0  2" | sudo tee -a /etc/fstab
sudo systemctl daemon-reload
sudo mount -a
sudo mount -av
```

---

## Tasks 3 & 4 — Chrony NTP Server & Client

### 4.1 NTP Server (`head.param.com`)

```bash
sudo apt update && sudo apt install -y chrony
```

In `/etc/chrony/chrony.conf`:

```text
server 0.in.pool.ntp.org iburst maxsources 4
server 1.in.pool.ntp.org iburst maxsources 1
server 2.in.pool.ntp.org iburst maxsources 1
server 3.in.pool.ntp.org iburst maxsources 2
allow 192.168.100.0/24
```

```bash
sudo systemctl enable --now chrony
sudo systemctl restart chrony
sudo chronyc sources
sudo chronyc clients
```

### 4.2 NTP Client (`storage.param.com`)

```bash
sudo apt update && sudo apt install -y chrony
```

Add to `/etc/chrony/chrony.conf`:

```text
server head.param.com iburst
```

```bash
sudo systemctl enable --now chrony
sudo systemctl restart chrony
sudo chronyc sources
```

---

## Tasks 5 & 6 — Split-Horizon BIND9 DNS (`head.param.com`)

### 6.1 Netplan (`/etc/netplan/01-network-manager-all.yaml`)

```yaml
network:
  version: 2
  renderer: NetworkManager
  ethernets:
    ens33:
      dhcp4: false
      addresses:
        - 192.168.110.128/24
      routes:
        - to: default
          via: 192.168.110.2
      nameservers:
        search: [param.com]
        addresses: [192.168.110.128, 192.168.110.2]
    ens37:
      dhcp4: false
      addresses:
        - 192.168.100.128/24
```

```bash
sudo chmod 600 /etc/netplan/01-network-manager-all.yaml
sudo netplan try
sudo netplan apply
```

### 6.2 Install BIND9 & Create Zone Directories

```bash
sudo apt update && sudo apt install -y bind9 bind9-utils dnsutils
sudo mkdir -p /etc/bind/zones/internal /etc/bind/zones/external
```

### 6.3 `/etc/bind/named.conf.acl`

```text
acl "internal-network" {
    192.168.100.0/24; // internal cluster subnet
    192.168.110.0/24; // login / DMZ subnet
    127.0.0.1;        // IPv4 loopback
};

acl "external-clients" {
    any;              // external / VPN / SSH clients
};

acl "trusted-servers" {
    192.168.100.50;   // master1
    192.168.
