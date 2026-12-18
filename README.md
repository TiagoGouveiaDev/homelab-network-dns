# Self-Hosted Network & DNS Homelab

A containerized local DNS, ad-blocking, and reverse proxy stack deployed on Ubuntu Server using Docker Compose. This project provides custom local domain resolution (`*.home.arpa`), centralized service routing, and network-level filtering without relying on raw IP addresses and port numbers.

## Architecture & Tech Stack

- **Hypervisor / OS:** Ubuntu Server 26.04 LTS (VirtualBox VM with Bridged Networking)
- **Containerization:** Docker & Docker Compose
- **DNS & Ad-Blocking:** [AdGuard Home](https://adguard.com/en/adguard-home/overview.html)
- **Reverse Proxy:** [Nginx Proxy Manager (NPM)](https://nginxproxymanager.com/)

### Traffic Flow
`Client Request (adguard.home.arpa)` → `AdGuard Home (Port 53 - DNS Rewrite to VM IP)` → `Nginx Proxy Manager (Port 80)` → `Target Container Service`

## Key Configurations & Challenges Solved

1. **Port 53 Conflict (`systemd-resolved`):**
   Disabled the default Ubuntu stub listener (`DNSStubListener=no` in `/etc/systemd/resolved.conf`) to allow AdGuard Home to bind directly to port 53 (TCP/UDP).
2. **Container Port Mapping:**
   Exposed AdGuard Home's web interface on host port `8080` (`8080:80`) to avoid colliding with Nginx Proxy Manager on port `80`.
3. **Local DNS Rewrites (`.home.arpa`):**
   Configured AdGuard Home DNS rewrites to resolve internal domains directly to the server's LAN IP (`192.168.1.179`):
   - `adguard.home.arpa` → `192.168.1.179`
   - `npm.home.arpa` → `192.168.1.179`
4. **Reverse Proxy Routing:**
   Created Proxy Hosts in Nginx Proxy Manager with *Block Common Exploits* enabled:
   - `adguard.home.arpa` → `http://192.168.1.179:8080`
   - `npm.home.arpa` → `http://192.168.1.179:81`

## Screenshots

| Nginx Proxy Manager — Proxy Hosts | AdGuard Home — DNS Rewrites |
| :---: | :---: |
| ![NPM Proxy Hosts](screenshots/1.png) | ![AdGuard Rewrites](screenshots/3.png) |

| Running Containers (`docker ps`) | DNS Resolution Validation (`nslookup`) |
| :---: | :---: |
| ![Docker PS](screenshots/2.png) | ![NSLookup Validation](screenshots/4.png) |

## Deployment

### 1. Clone the repository
```bash
git clone [https://github.com/TiagoGouveiaDev/homelab-network-dns.git](https://github.com/TiagoGouveiaDev/homelab-network-dns.git)
cd homelab-network-dns
```

### 2. Free port 53 (Ubuntu Server)
```bash
sudo sed -i 's/#DNSStubListener=yes/DNSStubListener=no/' /etc/systemd/resolved.conf
sudo systemctl restart systemd-resolved
```

### 3. Start the stack
```bash
docker compose up -d
```

### 4. Initial Access
- **AdGuard Home Setup:** `http://<VM-IP>:3000` (after setup: `http://<VM-IP>:8080`)
- **Nginx Proxy Manager:** `http://<VM-IP>:81`

## Verification

Querying the AdGuard Home DNS server directly confirms local domain resolution:

```text
$ nslookup adguard.home.arpa 192.168.1.179
Server:         192.168.1.179
Address:        192.168.1.179#53

Non-authoritative answer:
Name:   adguard.home.arpa
Address: 192.168.1.179
```

> **Troubleshooting Note:** When testing from Windows clients on dual-stack networks, the OS may prioritize the ISP router's IPv6 DNS server over a manually configured IPv4 DNS server, and privacy-focused browsers (e.g., LibreWolf/Firefox) may bypass local DNS via DNS over HTTPS (DoH). Disabling IPv6 DNS override or DoH ensures local `.home.arpa` queries reach AdGuard Home.

## Roadmap
- [ ] Static IP / DHCP reservation on the router
- [ ] Automate server hardening and provisioning with Ansible (Project 2)
