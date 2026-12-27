# UFW Firewall, IP Forwarding & NAT Masquerading (`head.param.com`)

Configures **`head.param.com`** as the cluster NAT gateway using **UFW** so internal nodes on `ens37` (`192.168.100.0/24`) can route outbound traffic through `ens33` (`192.168.110.128/24`)[cite: 98].

## 1. Check Available Apps & Allow Core Services

```bash
sudo ufw app list
sudo ufw allow Bind9
sudo ufw allow ntp
sudo ufw allow OpenSSH
sudo ufw enable
sudo ufw status
```

## 2. Enable NAT Masquerading (`/etc/ufw/before.rules`)

Open `/etc/ufw/before.rules`:

```bash
sudo nano /etc/ufw/before.rules
```

Scroll to the bottom (just **after** the final `COMMIT` line) and append the `*nat` block:

```text
*nat
:POSTROUTING ACCEPT [0:0]
-F POSTROUTING
-A POSTROUTING -s 192.168.100.0/24 -o ens33 -j MASQUERADE
COMMIT
```

> Note: Keep the existing `COMMIT` line above `*nat` intact, and include `COMMIT` at the end of the `*nat` block.

## 3. Enable IPv4 Forwarding (`/etc/sysctl.conf`)

Open `/etc/sysctl.conf`:

```bash
sudo nano /etc/sysctl.conf
```

Uncomment or add:

```ini
net.ipv4.ip_forward=1
```

Apply immediately:

```bash
sudo sysctl -p
```

## 4. Allow Forwarded Traffic (`/etc/default/ufw`)

Open `/etc/default/ufw`:

```bash
sudo nano /etc/default/ufw
```

Change `DEFAULT_FORWARD_POLICY` from `"DROP"` to `"ACCEPT"`:

```text
DEFAULT_FORWARD_POLICY="ACCEPT"
```

Reload UFW to apply both the forwarding policy and `/etc/ufw/before.rules`:

```bash
sudo ufw reload
```

## 5. Verify NAT Rule, Logging & Live Traffic

```bash
sudo iptables -t nat -L POSTROUTING -v
sudo ufw logging medium
sudo tail -f /var/log/ufw.log
```

Expected `POSTROUTING` rule:

```text
Chain POSTROUTING (policy ACCEPT ...)
 pkts bytes target     prot opt in     out     source               destination
    0     0 MASQUERADE all  --  any    ens33   192.168.100.0/24     anywhere
```

When a client on `192.168.100.0/24` (such as `192.168.100.30`) sends outbound traffic through `head.param.com`, `/var/log/ufw.log` shows packets entering `IN=ens37` and exiting `OUT=ens33`.
