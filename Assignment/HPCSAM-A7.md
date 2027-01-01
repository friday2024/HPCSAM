# HPCSAM Assignment 7 — Nagios XI & Ganglia Multi-Cluster Monitoring

**Nagios XI OVA:** `nagiosxi-2026R2.1.1-64`  
**Agent Node:** `storage.param.com` (`192.168.100.20`, Ubuntu 24.04.4 LTS)  
**Monitor / Ganglia Node:** `monitor.param.com` (`192.168.100.40`, Ubuntu 24.04.4 LTS)

---

## 1. Nagios XI OVA Import & Initial Setup

1. In VMware Workstation, open `nagiosxi-2026R2.1.1-64.ova` and import it to `D:\VM\nagiosxi-2026R2.1.1-64`.
2. Adjust VM settings (e.g., **4 GB Memory**, **2 vCPUs**, and **Custom (VMnet)** / cluster network adapter) before powering on.
3. Open the Nagios XI web installer (`http://<nagios-ip>/nagiosxi/install.php`):
   - **Start for Free** → **Home Lab** (or evaluation) and claim a license.
   - Choose a theme (**Modern Dark** or **Neptune**).
   - Set **Program URL**, **Timezone** (`Asia/Kolkata`, `UTC+05:30`), and **Language**.
   - Configure the `nagiosadmin` account and notification preference (**Setup Later** if configuring SMTP afterward).
4. Sign in at `/nagiosxi/login.php`, accept the license agreement, and review **Home** / **Operations Center**.

---

## 2. Install & Configure NCPA Agent (`storage.param.com`)

### 2.1 Add Nagios APT Repository & Install `ncpa`

```bash
sudo apt-get update
sudo apt-get install -y apt-transport-https curl lsb-release
sudo mkdir -m 0755 -p /etc/apt/keyrings/
curl -fsSL [https://repo.nagios.com/GPG-KEY-NAGIOS-V3](https://repo.nagios.com/GPG-KEY-NAGIOS-V3) | sudo gpg --dearmor -o /etc/apt/keyrings/GPG-KEY-NAGIOS-V3.gpg

CODENAME=$(lsb_release -cs)
curl -fsSI "[https://repo.nagios.com/deb/$](https://repo.nagios.com/deb/$){CODENAME}/" | head -n 1
cat <<EOF /etc/apt/sources.list.d/nagios.sources sudo tee |>/dev/null
Types: deb
URIs: [https://repo.nagios.com/deb/$](https://repo.nagios.com/deb/$){CODENAME}
Suites: /
Signed-By: /etc/apt/keyrings/GPG-KEY-NAGIOS-V3.gpg
EOF

sudo apt-get update
sudo apt-get install -y ncpa
```

### 2.2 Set Token & Enable `ncpa.service`

Edit `/usr/local/ncpa/etc/ncpa.cfg` and set `[api] -> community_string` to your token:

```ini
[api]
community_string = <your-ncpa-token>
```

Enable and start the daemon:

```bash
sudo systemctl enable --now ncpa.service
sudo systemctl restart ncpa.service
sudo systemctl status ncpa.service --no-pager
```

### 2.3 Add Host in Nagios XI

1. Navigate to **Configure → Configuration Wizards → Linux Server** (NCPA).
2. Enter Address `192.168.100.20`, Port `5693`, your NCPA **Token**, and System `Ubuntu`.
3. Select services/mountpoints to monitor (e.g., `/exports/home`, `/exports/project`, `/exports/opt`) and apply the configuration.

---

## 3. Ganglia Setup (`monitor.param.com`)

### 3.1 Install Ganglia & Apache/PHP Frontend

```bash
sudo apt-get update
sudo apt-get install -y rrdtool apache2 ganglia-webfrontend libconfuse2 ca-certificates curl lsb-release
```

If PHP 7.4 is required for legacy `ganglia-webfrontend` compatibility on Noble:

```bash
sudo curl -fsSLo /tmp/debsuryorg-archive-keyring.deb [https://packages.sury.org/debsuryorg-archive-keyring.deb](https://packages.sury.org/debsuryorg-archive-keyring.deb)
sudo dpkg -i /tmp/debsuryorg-archive-keyring.deb
echo "deb [signed-by=/usr/share/keyrings/debsuryorg-archive-keyring.gpg] [https://packages.sury.org/php/](https://packages.sury.org/php/) $(lsb_release -sc) main" | sudo tee /etc/apt/sources.list.d/php.list
sudo apt-get update
sudo apt-get install -y php7.4 libapache2-mod-php7.4 php7.4-cli php7.4-common php7.4-curl php7.4-gd php7.4-mbstring php7.4-mysql php7.4-xml php7.4-zip
sudo update-alternatives --config php
```

### 3.2 Configure Dwoo Cache, Apache Site & Services

```bash
sudo mkdir -p /var/lib/ganglia-web/dwoo/compiled /var/lib/ganglia-web/dwoo/cache
sudo chown -R www-data:www-data /var/lib/ganglia-web/dwoo
sudo chmod -R 755 /var/lib/ganglia-web/dwoo

if [ -e /etc/ganglia-webfrontend/apache.conf ] && [ ! -e /etc/apache2/sites-available/ganglia.conf ]; then
  sudo ln -s /etc/ganglia-webfrontend/apache.conf /etc/apache2/sites-available/ganglia.conf
fi
sudo a2ensite ganglia.conf
sudo a2dismod php7.4 && sudo a2enmod php7.4
sudo systemctl enable --now gmetad ganglia-monitor apache2
sudo systemctl restart apache2
```

Open `http://192.168.100.40/ganglia/` to view grid, CPU, load, memory, network, and process graphs.
