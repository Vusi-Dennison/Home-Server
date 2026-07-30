# Personal Infrastructure & Homelab Server Setup

## 📌 Project Overview
My custom, self-hosted Linux server built on legacy/repurposed hardware to practice Linux administration, local networking, containerised deployments, and system security.

## 📐 Network Architecture
- **Host Gateway:** Windows 11 (Wi-Fi Bridge) - `192.168.137.1`
- **Server IP:** Ubuntu Server - `192.168.137.10/24` (Static)
- **Primary DNS:** Google (`8.8.8.8`), Cloudflare (`1.1.1.1`)
- **Access Protocol:** SSH via Public/Private Key Pair

## 🛠️ Tech Stack & Hardware
- **OS:** Ubuntu Server
- **Networking:** Netplan, Subnetting, IPv4 Routing
- **Containerization:** Docker & Docker Compose
- **Services:** [pending services]

## 📝 Setup & Installation Steps
1. Configured Windows ICS interface bridging.
2. Assigned static IP `192.168.137.10/24` on Ubuntu interface `enp0s25`.
3. Hardened SSH configurations and enabled SSH-key access.

## 🔍 Key Learning Points & Troubleshooting
- **Issue:** Unable to resolve external hostnames after static IP setup.
- **Fix:** Manually defined public upstream DNS servers (`8.8.8.8`) in installer/Netplan configuration to bypass missing DNS forwarding on host interface.
