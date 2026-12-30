# OpenLDAP + LAM + SSSD Setup (`login.param.com`)
# Take a New Machine
GitHub reference guide for deploying **OpenLDAP (`slapd`)**, **LDAP Account Manager (LAM)**, **TLS (STARTTLS + LDAPS)**, **SSSD client login**, and **LDIF backup/restore** on **`login.param.com`** as the cluster login/directory node (`dc=param,dc=com`).

## Architecture & Naming Notes

- **Hostname:** `login.param.com` (replaces `ldap.param.com` from the source lab manual).
- **Cluster IP alignment:** Your Netplan screenshot configures `ens37` as `192.168.100.30/24` with a route to `192.168.110.0/24` via `192.168.100.128`, while your earlier DNS notes also referenced `login` on `192.168.110.70`. Keep the `A` and `PTR` records on `head.param.com` in sync with whichever interface clients reach `login.param.com` on.
- **TLS SAN rule:** Every TLS certificate, `ldapsearch`, LAM profile, and `sssd.conf` URI in this guide uses `login.param.com` to avoid hostname mismatch errors.

## 1. DNS Records on `head.param.com`

Update `/etc/bind/zones/internal/db.param.com.internal` and `/etc/bind/zones/internal/db.192.168.100.internal` (bump the SOA serial), then validate and reload:

```dns
; In /etc/bind/zones/internal/db.param.com.internal
login       IN A    192.168.100.30
```

```dns
; In /etc/bind/zones/internal/db.192.168.100.internal
30          IN PTR  login.param.com.
```

```bash
sudo named-checkconf -z /etc/bind/named.conf
sudo systemctl reload named
dig @192.168.100.128 login.param.com +short
dig @192.168.100.128 -x 192.168.100.30 +short
```

## 2. Hostname, `/etc/hosts`, Updates & Firewall (`login.param.com`)

```bash
sudo hostnamectl set-hostname login.param.com
exec bash

# Safely update or append the 127.0.1.1 loopback mapping for login.param.com
if grep -qE '^127\.0\.1\.1\b' /etc/hosts; then
  sudo sed -i 's/^127\.0\.1\.1.*/127.0.1.1 login.param.com login/' /etc/hosts
else
  echo '127.0.1.1 login.param.com login' | sudo tee -a /etc/hosts >/dev/null
fi

sudo apt update && sudo apt upgrade -y

sudo ufw allow 22/tcp
sudo ufw allow 80/tcp
sudo ufw allow 389/tcp
sudo ufw allow 636/tcp
sudo ufw --force enable
sudo ufw status verbose
```

## 3. Install & Configure OpenLDAP (`slapd`)

```bash
sudo apt install -y slapd ldap-utils
sudo dpkg-reconfigure slapd
```

Wizard answers for `param.com`:

| Prompt | Value |
| :--- | :--- |
| Omit OpenLDAP server configuration? | `No` |
| DNS domain name | `param.com` |
| Organization name | `Param` |
| Administrator password | `Param2026!` (use your lab secret) |
| Database backend | `MDB` |
| Remove database when purged? | `No` |
| Move old database? | `Yes` |
| Allow LDAPv2? | `No` |

Verify `slapd`:

```bash
systemctl is-active slapd
ldapsearch -x -LLL -b dc=param,dc=com dn
```

## 4. Install LDAP Account Manager (LAM)

```bash
sudo apt install -y ldap-account-manager curl
curl -I [http://127.0.0.1/lam/](http://127.0.0.1/lam/)
curl -I [http://login.param.com/lam/](http://login.param.com/lam/)
```

1. Open `http://login.param.com/lam/`[cite: 97].
2. Open **LAM configuration** (default master password: `lam`), change it under **General settings**, and verify `cn=admin,dc=param,dc=com` in the `lam` profile.
3. Log in as `admin`, let LAM create `ou=People,dc=param,dc=com` and `ou=Groups,dc=param,dc=com`, create `students` and `teachers` groups, and add users (for example `rkumar`, `sahmed`, `dchen`).

## 5. Enable TLS (STARTTLS + LDAPS) for `login.param.com`

```bash
sudo mkdir -p /etc/ldap/tls && cd /etc/ldap/tls

# Root CA
sudo openssl genrsa -out ca.key 4096
sudo openssl req -x509 -new -nodes -key ca.key -sha256 -days 3650 -out ca.crt \
  -subj "/C=IN/O=Param Lab/CN=Param Lab Root CA"

# Server certificate & SAN for login.param.com
sudo openssl genrsa -out login.key 2048
sudo openssl req -new -key login.key -out login.csr \
  -subj "/C=IN/O=Param Lab/CN=login.param.com"

sudo tee login.ext >/dev/null <<'EOF'
authorityKeyIdentifier=keyid,issuer
basicConstraints=CA:FALSE
keyUsage = digitalSignature, keyEncipherment
extendedKeyUsage = serverAuth
subjectAltName = @alt_names
[alt_names]
DNS.1 = login.param.com
EOF

sudo openssl x509 -req -in login.csr -CA ca.crt -CAkey ca.key -CAcreateserial \
  -out login.crt -days 825 -sha256 -extfile login.ext

openssl verify -CAfile ca.crt login.crt
```

Apply TLS to `cn=config`:

```bash
cat <<'EOF' > /tmp/tls.ldif
dn: cn=config
changetype: modify
add: olcTLSCACertificateFile
olcTLSCACertificateFile: /etc/ldap/tls/ca.crt
-
add: olcTLSCertificateFile
olcTLSCertificateFile: /etc/ldap/tls/login.crt
-
add: olcTLSCertificateKeyFile
olcTLSCertificateKeyFile: /etc/ldap/tls/login.key
EOF

sudo ldapmodify -Y EXTERNAL -H ldapi:/// -f /tmp/tls.ldif
sudo systemctl restart slapd
```

*(If `olcTLSCACertificateFile` already exists, change `add:` to `replace:` in `/tmp/tls.ldif` and re-run.)*[cite: 97]

Test STARTTLS and LDAPS:

```bash
LDAPTLS_CACERT=/etc/ldap/tls/ca.crt ldapsearch -x -ZZ -H ldap://login.param.com -LLL -b dc=param,dc=com dn
LDAPTLS_CACERT=/etc/ldap/tls/ca.crt ldapsearch -x -H ldaps://login.param.com:636 -LLL -b dc=param,dc=com dn
```

In LAM **Server profile (`lam`) -> General settings**, set **Server address** to `ldaps://login.param.com` (or `ldap://login.param.com` with **Activate TLS** = `yes`).

## 6. Client Login via SSSD (Compute / Cluster Nodes)

```bash
LDAPTLS_CACERT=/etc/ldap/tls/ca.crt ldapwhoami -x -H ldaps://login.param.com:636 \
  -D "uid=rkumar,ou=People,dc=param,dc=com" -W

sudo apt install -y sssd libpam-sss libnss-sss
# Copy ca.crt from login.param.com:/etc/ldap/tls/ca.crt to /etc/sssd/ca.crt first
sudo tee /etc/sssd/sssd.conf >/dev/null <<'EOF'
[sssd]
services = nss, pam
domains = param.com

[domain/param.com]
id_provider = ldap
auth_provider = ldap
ldap_uri = ldaps://login.param.com:636
ldap_search_base = dc=param,dc=com
ldap_tls_cacert = /etc/sssd/ca.crt
ldap_user_home_directory = /home/%u
enumerate = false
cache_credentials = true
EOF

sudo chmod 600 /etc/sssd/sssd.conf
sudo pam-auth-update --enable mkhomedir
sudo systemctl enable --now sssd
id rkumar
```

*(On RHEL/Rocky/Alma clients use `authselect enable-feature with-mkhomedir`; on Ubuntu `pam-auth-update --enable mkhomedir` configures PAM `mkhomedir`.)*

## 7. Backup, Restore & Daily Cron

```bash
sudo mkdir -p /var/backups
sudo slapcat -b dc=param,dc=com > "/var/backups/ldap-$(date +%F).ldif"

sudo tee /etc/cron.daily/ldap-backup >/dev/null <<'EOF'
#!/bin/sh
/usr/sbin/slapcat -b dc=param,dc=com > /var/backups/ldap-$(date +%F).ldif
find /var/backups -name 'ldap-*.ldif' -mtime +30 -delete
EOF
sudo chmod +x /etc/cron.daily/ldap-backup
```

Restore procedure (only into a wiped database while stopped):

```bash
sudo systemctl stop slapd
sudo rm -f /var/lib/ldap/*.mdb
sudo slapadd -b dc=param,dc=com -l /var/backups/ldap-YYYY-MM-DD.ldif
sudo chown -R openldap:openldap /var/lib/ldap
sudo systemctl start slapd
ldapsearch -x -LLL -b dc=param,dc=com '(objectClass=posixAccount)' dn
```
