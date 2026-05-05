# V2Ray VPN/Proxy Lab on Virtual Machines

This project demonstrates the step‑by‑step setup and configuration of a **V2Ray** VPN/proxy server on an Ubuntu Server VM and a client on an Ubuntu Desktop VM, running inside an isolated virtual environment (VMware/VirtualBox).  
An optional bonus section extends the lab with **OpenVPN** or **WireGuard** to support multiple clients.

---

## Table of Contents

- [Project Objective](#project-objective)
- [Prerequisites](#prerequisites)
- [Topology](#topology)
- [Base Preparation (both VMs)](#base-preparation-both-vms)
- [V2Ray Server Setup (Ubuntu Server)](#v2ray-server-setup-ubuntu-server)
- [V2Ray Client Setup (Ubuntu Desktop)](#v2ray-client-setup-ubuntu-desktop)
- [Testing the Connection](#testing-the-connection)
- [Bonus: Multi‑Client VPN (OpenVPN / WireGuard)](#bonus-multi-client-vpn-openvpn--wireguard)
- [Deliverables](#deliverables)
- [Security Notes](#security-notes)

---

## Project Objective

Learn and practice how to:
- Deploy a **V2Ray** server on an Ubuntu Server VM.
- Connect a client (Ubuntu Desktop) to the proxy server.
- Optionally implement a multi‑client VPN using OpenVPN or WireGuard.
- Understand basic VPN/proxy topologies, configuration, and security.

---

## Prerequisites

- **Hypervisor**: VMware Workstation or VirtualBox  
- **Virtual Machines**:
  - **Server**: Ubuntu Server 22.04
  - **Client**: Ubuntu Desktop 22.04
- **Minimum resources per VM**:
  - 1 CPU core
  - 2 GB RAM
  - 10 GB disk
- Internet access (or a local repository) for package installation

---

## Topology

All communication happens inside an isolated **NAT** or **Host‑only** network.

| Role          | OS               | Example IP      |
|---------------|------------------|-----------------|
| V2Ray Server  | Ubuntu Server    | `172.16.56.101` |
| V2Ray Client  | Ubuntu Desktop   | `172.16.56.102` |


---

## Base Preparation (both VMs)

Run these commands on **both** VMs to update the system and install basic tools:


sudo apt update && sudo apt upgrade -y
sudo apt install -y curl vim net-tools iproute2 uuid-runtime openssh-server

V2Ray Server Setup (Ubuntu Server)
1. Generate a UUID
bash
UUID=$(uuidgen)
echo $UUID   # Copy this UUID – you’ll need it for both server and client configs
2. Install V2Ray
bash
bash <(curl -sL https://install.direct/go.sh)
3. Server configuration (/etc/v2ray/config.json)
Replace PUT-UUID-HERE with the UUID you generated.

json
{
  "inbounds": [{
    "port": 10086,
    "protocol": "vmess",
    "settings": {
      "clients": [{ "id": "PUT-UUID-HERE", "alterId": 0 }]
    },
    "streamSettings": { "network": "tcp" }
  }],
  "outbounds": [{
    "protocol": "freedom",
    "settings": {}
  }]
}
4. Start the service and configure firewall
bash
sudo systemctl enable v2ray
sudo systemctl restart v2ray
sudo systemctl status v2ray

# Firewall (UFW)
sudo apt install -y ufw
sudo ufw allow 10086/tcp
sudo ufw enable
sudo ufw status

# Check logs
sudo journalctl -u v2ray -n 100
V2Ray Client Setup (Ubuntu Desktop)
1. Install V2Ray (same command as server)
bash
bash <(curl -sL https://install.direct/go.sh)
2. Client configuration (/etc/v2ray/config.json)
Replace:

"address" with the server IP (e.g., 172.16.56.101)

"port" with 10086

"id" with the same UUID used on the server

json
{
  "inbounds": [{
    "port": 1080,
    "listen": "127.0.0.1",
    "protocol": "socks",
    "settings": { "auth": "noauth", "udp": true }
  }],
  "outbounds": [{
    "protocol": "vmess",
    "settings": {
      "vnext": [{
        "address": "172.16.56.101",
        "port": 10086,
        "users": [{ "id": "PUT-UUID-HERE", "alterId": 0 }]
      }]
    },
    "streamSettings": { "network": "tcp" }
  }]
}
3. Start the client service
bash
sudo systemctl enable v2ray
sudo systemctl restart v2ray
sudo systemctl status v2ray

# Alternative manual start:
# v2ray -config /etc/v2ray/config.json &
Testing the Connection
Run these commands on the client VM to verify that traffic is routed through the V2Ray server:

bash
curl --socks5-hostname 127.0.0.1:1080 https://ifconfig.me

# or
curl -x socks5h://127.0.0.1:1080 http://example.com
The returned IP address should be the server’s public IP (or the server VM’s IP if the test is run inside the isolated network), confirming that the proxy works.

Bonus: Multi‑Client VPN (OpenVPN / WireGuard)
This section is optional and earns extra credit.

Requirements for the bonus part
Deploy either OpenVPN or WireGuard on a separate Ubuntu VM (or the same V2Ray server VM).

Generate configuration files for at least 3 distinct clients, each with unique identifiers/certificates/keys.

Demonstrate that after connecting, each client can:

Access the internet through the VPN.

Access controlled internal resources (e.g., a web server in a DMZ).

Provide automation scripts (shell scripts) to generate client config files.

Test connectivity with ping, curl, ifconfig.me, and include logs.

Security considerations
OpenVPN: use proper certificates + keys.

WireGuard: use a unique public/private key pair for each client.

Bonus deliverables
Server and three distinct client config files.

Screenshots / terminal outputs showing successful connections and curl tests.

Automation script for generating client configs.

Short report describing the topology, authentication method, and security settings.

Deliverables
The following must be submitted (as per the project requirements):

Configuration files (config.json) for V2Ray server and client (or OpenVPN/WireGuard if bonus is completed).

Screenshots showing:

Successful connection of the client(s).

Output of curl --socks5-hostname ... or equivalent.

Logs / status of the VPN service.

Report including:

Network topology.

Any problems encountered and how they were solved.

Security measures applied.

(Optional but bonus) Script for automatic generation of client config files.

Security Notes
Firewall: Only open necessary ports (e.g., 10086/tcp for V2Ray).

Isolated environment: The lab runs inside a virtual NAT/Host‑only network to avoid conflicts with production networks.

Authentication: V2Ray uses a UUID as a shared secret; treat it like a password.

For the bonus VPNs:

OpenVPN → certificate‑based authentication.

WireGuard → pre‑shared public/private keys.

Acknowledgments
This lab was prepared based on the guidelines from:

operavps.com – Setup V2Ray Server on Linux

neuronvm.com – Install V2Ray on Ubuntu 22.04
