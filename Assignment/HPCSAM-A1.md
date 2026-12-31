# HPCSAM Assignment 1

**Lab Environment:** Ubuntu 24.04.4 LTS (`ahpc-client`: `192.168.110.133`, `ahpc-server`: `192.168.110.134`)
**With new machine
---

## 1. SSH Passwordless Authentication Using ED25519 (PEM)

### 1.1 Install & Enable OpenSSH (Run on both `ahpc-client` and `ahpc-server`)

```bash
sudo apt update
sudo apt install -y openssh-server
sudo systemctl enable --now ssh
sudo systemctl status ssh --no-pager
ip -br a
```

### 1.2 Update `/etc/hosts` (Run on both machines)

```text
127.0.0.1       localhost
127.0.1.1       hpcsam
192.168.110.133 ahpc-client
192.168.110.134 ahpc-server
```

### 1.3 Generate ED25519 PEM Key & Copy to Server (Run on `ahpc-client`)

```bash
ssh-keygen -t ed25519 -m PEM -f ~/.ssh/id_ed25519_pem
chmod 600 ~/.ssh/id_ed25519_pem
ssh-copy-id -i ~/.ssh/id_ed25519_pem.pub auser@ahpc-server
```

### 1.4 Verify Passwordless Login

```bash
ssh auser@ahpc-server
```

---

## 2. HPC Requirement Analysis & System Inventory

### 2.1 Inventory Script (`a1-q2-report.sh`)

```bash
#!/bin/bash

REPORT="ahpc-server_report.txt"

{
  echo "HPC SYSTEM REPORT: $(hostname)"
  echo "Date     : $(date)"
  echo "OS/Kernel: $(uname -srm)"
  echo ""

  echo "--- 1 & 2. CPU ARCHITECTURE, MODEL & CORES ---"
  lscpu | grep -E "Architecture|Model name|Socket|Core|Thread|CPU\(s\)|MHz"
  echo ""

  echo "--- 3. MEMORY (RAM) INVENTORY ---"
  free -h
  echo ""

  echo "--- 4. STORAGE DEVICES & CAPACITY ---"
  lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINT
  echo ""
  df -h --total | grep -E "Filesystem|total|^/dev/"
} > "$REPORT"
```

### 2.2 Run & View Report

```bash
chmod +x a1-q2-report.sh
bash a1-q2-report.sh
cat ahpc-server_report.txt
```

### 2.3 Key Observed Specs (`ahpc-server`)

| Component | Observed Value |
| :--- | :--- |
| Architecture | `x86_64` |
| CPU Model | `Intel(R) Core(TM) i7-8700 CPU @ 3.20GHz` |
| vCPUs / Topology | `2` CPUs (`2` sockets, `1` core/socket, `1` thread/core) |
| RAM (Total / Used / Available) | `3.8 GiB` / `1.4 GiB` / `2.4 GiB` |
| Swap (Total / Used / Free) | `3.8 GiB` / `568 KiB` / `3.8 GiB` |
| Root Disk (`/dev/sda2`) | `40G` (`11G` used, `27G` avail, `29%`) |

---

## 3. Workload Characterization (CPU vs. Memory)

### 3.1 Workload A — CPU-Intensive

**Terminal 1 (load generator):**
```bash
stress-ng --cpu "$(nproc)" --timeout 60s --metrics-brief
```

**Terminal 2 (monitor every 2s):**
```bash
vmstat 2 10
```

### 3.2 Workload B — Memory-Intensive

**Terminal 1 (allocate 70% of RAM):**
```bash
stress-ng --vm 2 --vm-bytes 70% --timeout 60s --metrics-brief
```

**Terminal 2 (monitor RAM every 2s):**
```bash
free -h -s 2
```

### 3.3 Comparison Summary

| Metric | Workload A (CPU) | Workload B (Memory) |
| :--- | :--- | :--- |
| Stressor | `2 cpu` | `2 vm` (`70%` RAM) |
| Real Time (observed run) | `38.79 s` | `21.98 s` |
| Bogo Ops | `127,850` | `3,572,415` |
| Bogo Ops/s (real time) | `3,295.71` | `163,113.80` |
| Resource Impact | Saturates CPU; RAM stays ~`848 MiB` free | Spikes RAM usage (`2.1–2.8 GiB` used) and starts swap activity (`~146 MiB`) |

---

## 4. HPC Hardware Requirement Estimation

### 4.1 Input Parameters

| Parameter | Value |
| :--- | :--- |
| Simultaneous Jobs | `20` |
| CPU Cores per Job | `4` |
| RAM per Job | `8 GB` |
| Storage per Job | `50 GB` |
| Operational Headroom | `20%` |

### 4.2 Formulas

- **Base Total** = `Simultaneous Jobs × Per-Job Requirement`
- **Headroom (20%)** = `(Base Total × 20) / 100`
- **Final Recommended Capacity** = `Base Total + Headroom`

### 4.3 Capacity Planning Table

| Resource | Per Job | Base Total (20 Jobs) | Headroom (20%) | Final Recommended Capacity |
| :--- | :---: | :---: | :---: | :---: |
| CPU Cores | `4` | `80` | `16` | **`96`** |
| RAM / Memory (GB) | `8` | `160` | `32` | **`192`** |
| Storage (GB) | `50` | `1,000` | `200` | **`1,200`** |
| Storage (TB, approx.) | `0.05` | `0.98` | `0.20` | **`1.17`** |
````[cite: 99, 100, 101, 102, 103, 104, 105, 106, 107]
