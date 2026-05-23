# OpenVPN Multi-Instance Server Setup Guide

A modern deployment guide for migrating and optimizing a multi-instance OpenVPN server on Rocky Linux / AlmaLinux / CentOS Stream.

---

# 📦 Overview

This setup creates:

* 6 OpenVPN UDP instances
* Persistent iptables NAT
* Multi-subnet routing
* SSH trust between Django ↔ VPN server
* BBR TCP optimization
* OpenVPN throughput tuning
* Automated service startup

Ports used:

| Instance    | Port |
| ----------- | ---- |
| server-1194 | 1194 |
| server-1195 | 1195 |
| server-1196 | 1196 |
| server-1197 | 1197 |
| server-1198 | 1198 |
| server-1199 | 1199 |

---

# 🛠 Phase 1 — Server Preparation

Run on the **NEW VPN SERVER**

## Update System

```bash
dnf update -y
```

## Install Dependencies

```bash
dnf install -y epel-release

dnf install -y \
openvpn \
socat \
nc \
bc \
iptables \
iptables-services \
nmap-ncat
```

---

# 📁 Create Required Directories

```bash
mkdir -p \
/etc/openvpn/server \
/var/log/openvpn \
/var/lib/openvpn \
/etc/openvpn/pki
```

## Create Per-Port Instance Structure

```bash
for p in 1194 1195 1196 1197 1198 1199; do
    mkdir -p /etc/openvpn/instances/$p/ccd
    touch /etc/openvpn/instances/$p/disabled_clients.txt
done
```

---

# 🔄 Phase 2 — Transfer Existing Configs

Run on the **NEW VPN SERVER**

## Copy OpenVPN Configs

```bash
scp root@195.26.245.220:/etc/openvpn/server/server-*.conf \
/etc/openvpn/server/
```

## Copy PKI / Certificates

```bash
scp root@195.26.245.220:/etc/openvpn/pki/* \
/etc/openvpn/pki/
```

---

# 🌐 Phase 3 — Networking & Firewall

## Enable IPv4 Forwarding

```bash
echo "net.ipv4.ip_forward = 1" > /etc/sysctl.d/99-openvpn.conf

sysctl -p /etc/sysctl.d/99-openvpn.conf
```

---

# 🔥 Configure iptables NAT

## Install iptables Services

```bash
dnf install -y iptables iptables-services
```

## Detect Primary Network Interface

```bash
IFACE=$(ip route get 8.8.8.8 | awk '{print $5; exit}')

echo "Detected interface: $IFACE"
```

---

# 🧱 Add NAT Rules

```bash
for n in 10 11 12 13 14 15; do
    iptables -t nat -A POSTROUTING \
    -s 10.$n.0.0/16 \
    -o $IFACE \
    -j MASQUERADE
done
```

---

# 🔓 Open VPN UDP Ports

```bash
for p in 1194 1195 1196 1197 1198 1199; do
    iptables -A INPUT -p udp --dport $p -j ACCEPT
done
```

## Allow SSH

```bash
iptables -A INPUT -p tcp --dport 22 -j ACCEPT
```

---

# 💾 Save Firewall Rules

```bash
iptables-save > /etc/sysconfig/iptables
```

## Enable iptables Service

```bash
systemctl enable --now iptables
systemctl restart iptables
```

---

# 🚀 Start OpenVPN Instances

```bash
for f in \
server-1194 \
server-1195 \
server-1196 \
server-1197 \
server-1198 \
server-1199; do
    systemctl enable --now openvpn-server@$f.service
done
```

---

# ✅ Verify Services

```bash
for f in \
server-1194 \
server-1195 \
server-1196 \
server-1197 \
server-1198 \
server-1199; do
    systemctl status openvpn-server@$f.service | grep Active
done
```

---

# 🤝 Phase 4 — Django ↔ VPN Handshake

Run on the **DJANGO SERVER**

## Add VPN Server to known_hosts

```bash
ssh-keyscan -H 45.88.182.70 >> /root/.ssh/known_hosts
```

---

# 🔑 Copy SSH Public Key

```bash
ssh-copy-id \
-i /root/.ssh/User_guard.pub \
root@45.88.182.70
```

---

# 🧪 Test Passwordless SSH

```bash
ssh \
-o PreferredAuthentications=publickey \
-o PasswordAuthentication=no \
-i /root/.ssh/User_guard \
root@45.88.182.70 \
"echo KEY_OK"
```

Expected output:

```bash
KEY_OK
```

---

# 🧯 Troubleshooting VPN Connectivity

If VPN connects but clients have no internet:

## Flush Broken NAT Rules

```bash
iptables -t nat -F
```

---

# ✅ Add Correct MASQUERADE Rule

Replace `enX0` with your actual interface.

```bash
iptables -t nat -A POSTROUTING \
-s 10.8.0.0/16 \
-o enX0 \
-j MASQUERADE
```

---

# 💾 Save Rules

```bash
iptables-save > /etc/sysconfig/iptables
```

---

# 🔁 Force IP Forwarding

```bash
echo 1 > /proc/sys/net/ipv4/ip_forward
```

---

# 🚫 Disable firewalld

```bash
systemctl disable --now firewalld
```

---

# ⚡ OpenVPN Speed Optimization

---

# ⏰ Set UTC Timezone

```bash
timedatectl set-timezone UTC
```

---

# 🚀 Enable BBR Congestion Control

```bash
echo "net.core.default_qdisc=fq" >> /etc/sysctl.conf

echo "net.ipv4.tcp_congestion_control=bbr" >> /etc/sysctl.conf

sysctl -p
```

## Verify BBR

```bash
sysctl net.ipv4.tcp_congestion_control
```

Expected:

```bash
net.ipv4.tcp_congestion_control = bbr
```

---

# 📡 Increase Kernel Socket Buffers

```bash
echo "net.core.rmem_max=4194304" >> /etc/sysctl.conf

echo "net.core.wmem_max=4194304" >> /etc/sysctl.conf

sysctl -p
```

---

# ⚙ OpenVPN Performance Tuning

Edit:

```bash
nano /etc/openvpn/server/server-1194.conf
```

Add:

```conf
# --- SPEED OPTIMIZATIONS ---

# Large socket buffers
sndbuf 4194304
rcvbuf 4194304

push "sndbuf 4194304"
push "rcvbuf 4194304"

# Faster UDP writes
fast-io

# Prevent fragmentation
mssfix 1360

# Hardware accelerated cipher
cipher AES-128-GCM
ncp-ciphers AES-128-GCM:AES-256-GCM
```

---

# 🔄 Restart OpenVPN

```bash
systemctl restart openvpn-server@server-1194.service
```

---

# 🔁 Restart All Instances

```bash
sudo systemctl restart openvpn-server@server-1194

sudo systemctl restart openvpn-server@server-1195

sudo systemctl restart openvpn-server@server-1196

sudo systemctl restart openvpn-server@server-1197

sudo systemctl restart openvpn-server@server-1198

sudo systemctl restart openvpn-server@server-1199
```

---

# ✅ Recommended Validation Checks

## Check Listening Ports

```bash
ss -ulnp | grep openvpn
```

---

# Check Routing

```bash
ip route
```

---

# Verify NAT Rules

```bash
iptables -t nat -L -n -v
```

---

# View OpenVPN Logs

```bash
journalctl -u openvpn-server@server-1194 -f
```

---

# 🔐 Security Recommendations

## Recommended Improvements

### 1. Disable Root SSH Login

Edit:

```bash
nano /etc/ssh/sshd_config
```

Set:

```conf
PermitRootLogin prohibit-password
```

Restart SSH:

```bash
systemctl restart sshd
```

---

### 2. Use Fail2Ban

```bash
dnf install -y fail2ban

systemctl enable --now fail2ban
```

---

### 3. Restrict SSH by IP

Optional but highly recommended.

---

# 📚 Notes

* OpenVPN instances are independent
* Each instance can use separate CCD rules
* iptables rules persist after reboot
* BBR improves TCP throughput over high latency links
* AES-128-GCM usually performs faster than AES-256-GCM

---

# 🧠 Quick Recovery Commands

## Restart All VPN Services

```bash
systemctl restart openvpn-server@server-*
```

## Reload iptables

```bash
systemctl restart iptables
```

## Check OpenVPN Status

```bash
systemctl --type=service | grep openvpn
```

---

# ✅ Deployment Complete

Your multi-instance OpenVPN infrastructure should now be:

* Running
* NAT routed
* Performance tuned
* Auto-starting
* SSH integrated with Django
* Optimized for throughput and stability

suggestion:
https://chatgpt.com/c/6a1052b8-50dc-83a3-beff-c046b5b8b7b1