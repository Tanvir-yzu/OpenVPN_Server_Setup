Open vpn setup for new server

Phase 1: Server Prep & Folders (Run on NEW Server):

dnf update -y
dnf install -y epel-release
dnf install -y openvpn socat nc bc iptables-services nmap-ncat

mkdir -p /etc/openvpn/server /var/log/openvpn /var/lib/openvpn /etc/openvpn/pki

for p in 1194 1195 1196 1197 1198 1199; do
    mkdir -p /etc/openvpn/instances/$p/ccd
    touch /etc/openvpn/instances/$p/disabled_clients.txt
done

Phase 2: File Transfer (Run on NEW Server):

# Pull configs and certificates from the old server 
scp root@195.26.245.220:/etc/openvpn/server/server-*.conf /etc/openvpn/server/ 
scp root@195.26.245.220:/etc/openvpn/pki/* /etc/openvpn/pki/ 


Phase 3: Networking & Start (Run on NEW Server):

echo "net.ipv4.ip_forward = 1" > /etc/sysctl.d/99-openvpn.conf
sysctl -p /etc/sysctl.d/99-openvpn.conf

dnf install -y iptables iptables-services

IFACE=$(ip route get 8.8.8.8 | awk '{print $5; exit}')
echo "Detected interface: $IFACE"

echo "net.ipv4.ip_forward = 1" > /etc/sysctl.d/99-openvpn.conf
sysctl -p /etc/sysctl.d/99-openvpn.conf

for n in 10 11 12 13 14 15; do
    iptables -t nat -A POSTROUTING -s 10.$n.0.0/16 -o $IFACE -j MASQUERADE
done

for p in 1194 1195 1196 1197 1198 1199; do
    iptables -A INPUT -p udp --dport $p -j ACCEPT
done

iptables -A INPUT -p tcp --dport 22 -j ACCEPT

iptables-save > /etc/sysconfig/iptables

systemctl enable --now iptables
systemctl restart iptables

for f in server-1194 server-1195 server-1196 server-1197 server-1198 server-1199; do
    systemctl enable --now openvpn-server@$f.service
done

for f in server-1194 server-1195 server-1196 server-1197 server-1198 server-1199; do
    systemctl enable openvpn-server@$f.service
    systemctl start openvpn-server@$f.service
done
for f in server-1194 server-1195 server-1196 server-1197 server-1198 server-1199; do
    systemctl status openvpn-server@$f.service | grep Active
done


Phase 4: The Django Handshake (Run on DJANGO Server):

# Add the new server to known_hosts so it doesn't prompt for strict key checking
ssh-keyscan -H 45.88.182.70 >> /root/.ssh/known_hosts

# Copy your Django server's SSH key to the new VPN server
ssh-copy-id -i /root/.ssh/User_guard.pub root@45.88.182.70

# Test the connection (This should output "KEY_OK" without asking for a password)
ssh -o PreferredAuthentications=publickey -o PasswordAuthentication=no -i /root/.ssh/User_guard root@45.88.182.70 "echo KEY_OK"


If vpn connect but not working:

# 1. Delete the old broken rules
iptables -t nat -F

# 2. Add the correct rule using enX0
iptables -t nat -A POSTROUTING -s 10.8.0.0/16 -o enX0 -j MASQUERADE

# 3. Save the rule so it survives a reboot
iptables-save > /etc/sysconfig/iptables

# 4. Ensure IP forwarding is forced on
echo 1 > /proc/sys/net/ipv4/ip_forward

systemctl disable --now firewalld 












Open vpn Speed Boost

# 1. Disable firewalld safely
systemctl disable --now firewalld

# 2. Sync the timezone
timedatectl set-timezone UTC

# 3. Enable BBR (Correctly separated onto multiple lines!)
echo "net.core.default_qdisc=fq" >> /etc/sysctl.conf
echo "net.ipv4.tcp_congestion_control=bbr" >> /etc/sysctl.conf
sysctl -p


verify BBR actually worked 👍

sysctl net.ipv4.tcp_congestion_control 



Open server:
nano /etc/openvpn/server/server-1194.conf

Set this:
# --- SPEED OPTIMIZATIONS ---

# 1. Increase socket buffers to 512KB to handle high latency
sndbuf 524288
rcvbuf 524288
push "sndbuf 524288"
push "rcvbuf 524288"

# 2. Optimize UDP packet writing
fast-io

# 3. Prevent packet fragmentation (fixes MTU bottlenecking)
mssfix 1360

# 4. Use the fastest hardware-accelerated cipher
cipher AES-128-GCM
ncp-ciphers AES-128-GCM:AES-256-GCM

Restart:
systemctl restart openvpn-server@server-1194.service


New:


echo "net.core.rmem_max=4194304" >> /etc/sysctl.conf echo "net.core.wmem_max=4194304" >> /etc/sysctl.conf sysctl -p 




sndbuf 4194304
rcvbuf 4194304
push "sndbuf 4194304"
push "rcvbuf 4194304"


systemctl restart openvpn-server@server-1194.service 



















Restart

sudo systemctl restart openvpn-server@server-1194
sudo systemctl restart openvpn-server@server-1195
sudo systemctl restart openvpn-server@server-1196
sudo systemctl restart openvpn-server@server-1197
sudo systemctl restart openvpn-server@server-1198
sudo systemctl restart openvpn-server@server-1199












suggestion:
https://chatgpt.com/c/6a1052b8-50dc-83a3-beff-c046b5b8b7b1
