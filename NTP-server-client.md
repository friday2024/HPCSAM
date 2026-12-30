# HPC Cluster Time Sync: `chrony` NTP Server & Client Setup

This guide configures **`head.param.com`** (`192.168.100.128`) as the cluster NTP server and **`storage.param.com`** (`192.168.100.20`) plus other cluster nodes (`master1/2`, `compute-01..03`, `login`) as `chrony` clients on Ubuntu 24.04.4 LTS[cite: 94, 95].

## Topology

```text
Internet / Upstream NTP (UDP 123 via ens33 / NAT)
        │
        ▼
┌──────────────────────────────────────────────────────────┐
│  NTP Server & DNS: head.param.com (Ubuntu 24.04.4 LTS)   │
│  • ens33: 192.168.110.128/24 (NAT / GW 192.168.110.2)    │
│  • ens37: 192.168.100.128/24 (Host-Only / Cluster LAN)   │
│  • chrony: allow 192.168.100.0/24                        │
└───────────────────────────┬──────────────────────────────┘
                            │ UDP 123 (Host-Only / 192.168.100.0/24)
            ┌───────────────┴───────────────┐
            ▼                               ▼
┌──────────────────────────────┐  ┌──────────────────────────────┐
│  storage.param.com           │  │  Other Nodes (master1/2,     │
│  • ens33: 192.168.100.20/24  │  │  compute-01..03, login)      │
│  • server 192.168.100.128    │  │  • Same 192.168.100.0/24 LAN │
│    iburst                    │  │  • server 192.168.100.128    │
└──────────────────────────────┘  └──────────────────────────────┘
```

## Network Requirements

- **Subnet:** Clients must have an interface on `192.168.100.0/24` (Host-Only / Internal cluster network) matching `head.param.com` (`192.168.100.128`)[cite: 94, 95].
- **Port:** Allow `UDP 123` from `192.168.100.0/24` to `head.param.com`[cite: 84, 95].
- **Client source IP:** Prefer `server 192.168.100.128 iburst` over `head.param.com` so split-horizon DNS returning `192.168.110.128` cannot cause routing issues[cite: 94, 95].

---

## 1. NTP Server Setup (`head.param.com`)

### 1.1 Install `chrony`
```bash
sudo apt update && sudo apt install -y chrony
```

### 1.2 Configure `/etc/chrony/chrony.conf`
```chrony
confdir /etc/chrony/conf.d

server 0.in.pool.ntp.org iburst maxsources 4
server 1.in.pool.ntp.org iburst maxsources 1
server 2.in.pool.ntp.org iburst maxsources 1
server 3.in.pool.ntp.org iburst maxsources 2

allow 192.168.100.0/24
# Uncomment only if head has no internet UDP 123 access:
# local stratum 10

sourcedir /run/chrony-dhcp
sourcedir /etc/chrony/sources.d
keyfile /etc/chrony/chrony.keys
driftfile /var/lib/chrony/chrony.drift
ntsdumpdir /var/lib/chrony
logdir /var/log/chrony
maxupdateskew 100.0
rtcsync
makestep 1 3
leapsectz right/UTC
```

### 1.3 Enable, Restart & Firewall (if `ufw` is active)
```bash
sudo ufw allow from 192.168.100.0/24 to any port 123 proto udp
sudo systemctl restart chrony
sudo systemctl enable chrony
systemctl is-active chrony
```

### 1.4 Server Verification
```bash
sudo chronyc sources
sudo chronyc tracking
sudo chronyc clients
```

---

## 2. NTP Client Setup (`storage.param.com` & Cluster Nodes)

### 2.1 Install `chrony`
*(Note: Installing `chrony` removes `systemd-timesyncd`.)*
```bash
sudo apt update && sudo apt install -y chrony
```

### 2.2 Configure `/etc/chrony/chrony.conf`
```chrony 
sudo nano /etc/chrony/chrony.conf

server 192.168.100.128 iburst

sourcedir /run/chrony-dhcp
sourcedir /etc/chrony/sources.d
keyfile /etc/chrony/chrony.keys
driftfile /var/lib/chrony/chrony.drift
ntsdumpdir /var/lib/chrony
logdir /var/log/chrony
maxupdateskew 100.0
rtcsync
makestep 1 3
leapsectz right/UTC
```

### 2.3 Enable, Restart & Verify
```bash
sudo systemctl restart chrony
sudo systemctl enable chrony
systemctl is-active chrony
sudo chronyc sources -v
sudo chronyc tracking
```

Then re-check on `head.param.com` after 1–2 poll cycles:
```bash
sudo chronyc clients
```
