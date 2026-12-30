# HPC Cluster DHCPv4: ISC Kea (`kea-dhcp4-server`) Setup

Configures **ISC Kea DHCPv4** on `head.param.com` listening on `ens37` (`192.168.100.128/24`) to lease addresses and DNS/domain options to the `param.com` internal cluster network.

## 1. Install & Backup

```bash
sudo apt update && sudo apt install -y kea-dhcp4-server
sudo cp -a /etc/kea/kea-dhcp4.conf /etc/kea/kea-dhcp4.conf.bak.$(date +%F-%H%M%S)
```

## 2. Configuration (`/etc/kea/kea-dhcp4.conf`)

> **Notes:**
> - Remove any trailing comma before closing `]` or `}` (fixes the `DHCP_CONFIG_SYNTAX_WARNING` reported by `kea-dhcp4 -t`).
> - Ensure `routers` (`192.168.100.2`) is actually routed on `ens37`, and adjust the pool range if you reserve static IPs for `compute-01..03` (`.101`–`.103`) or `head` (`.128`).

```json
{
  "Dhcp4": {
    "interfaces-config": {
      "interfaces": [
        "ens37"
      ]
    },
    "control-socket": {
      "socket-type": "unix",
      "socket-name": "/run/kea/kea4-ctrl-socket"
    },
    "lease-database": {
      "type": "memfile",
      "persist": true,
      "name": "/var/lib/kea/kea-leases4.csv",
      "lfc-interval": 3600
    },
    "valid-lifetime": 4000,
    "subnet4": [
      {
        "id": 1,
        "subnet": "192.168.100.0/24",
        "pools": [
          {
            "pool": "192.168.100.150 - 192.168.100.200"
          }
        ],
        "option-data": [
          {
            "name": "routers",
            "data": "192.168.100.2"
          },
          {
            "name": "domain-name-servers",
            "data": "192.168.100.128"
          },
          {
            "name": "domain-search",
            "data": "param.com"
          }
        ]
      }
    ]
  }
}
```

## 3. Optional Automation Script (`setup-kea-dhcp.sh`)

```bash
#!/usr/bin/env bash
set -euo pipefail

CONF="/etc/kea/kea-dhcp4.conf"
BACKUP="/var/backups/kea-dhcp4.conf.$(date +%F-%H%M%S).bak"

export DEBIAN_FRONTEND=noninteractive
apt-get update -y
apt-get install -y kea-dhcp4-server lsof

mkdir -p /var/backups /run/kea
if [ -f "$CONF" ]; then
  cp -a "$CONF" "$BACKUP"
fi

cat <<'EOF' >"$CONF"
{
  "Dhcp4": {
    "interfaces-config": {
      "interfaces": [
        "ens37"
      ]
    },
    "control-socket": {
      "socket-type": "unix",
      "socket-name": "/run/kea/kea4-ctrl-socket"
    },
    "lease-database": {
      "type": "memfile",
      "persist": true,
      "name": "/var/lib/kea/kea-leases4.csv",
      "lfc-interval": 3600
    },
    "valid-lifetime": 4000,
    "subnet4": [
      {
        "id": 1,
        "subnet": "192.168.100.0/24",
        "pools": [
          {
            "pool": "192.168.100.150 - 192.168.100.200"
          }
        ],
        "option-data": [
          {
            "name": "routers",
            "data": "192.168.100.2"
          },
          {
            "name": "domain-name-servers",
            "data": "192.168.100.128"
          },
          {
            "name": "domain-search",
            "data": "param.com"
          }
        ]
      }
    ]
  }
}
EOF

chown root:_kea "$CONF"
chmod 640 "$CONF"
chown _kea:_kea /run/kea /var/lib/kea

kea-dhcp4 -t "$CONF"
systemctl enable --now kea-dhcp4-server.service
systemctl restart kea-dhcp4-server.service
systemctl is-active kea-dhcp4-server.service
```

## 4. Validate, Enable & Verify

```bash
sudo kea-dhcp4 -t /etc/kea/kea-dhcp4.conf
sudo systemctl restart kea-dhcp4-server.service
sudo systemctl enable kea-dhcp4-server.service
sudo systemctl status kea-dhcp4-server.service --no-pager
sudo lsof -i :67
cat /var/lib/kea/kea-leases4.csv
```
