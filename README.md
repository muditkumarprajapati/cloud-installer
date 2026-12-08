<div align="center">

# ⚡ Mudit Cloud Installer — Pterodactyl & Cloud Infrastructure Suite

**Automated Installer, Theme Engine & VPS Node Management Dashboard**  
*Built for Pterodactyl Panel, Wings, Blueprint, and Cloud VPS Hosting by [Mudit Kumar Prajapati](https://muditkumar.net)*

<br/>

[![Platform](https://img.shields.io/badge/Platform-Ubuntu%20%7C%20Debian%20%7C%20AlmaLinux%20%7C%20Rocky-F25C05?style=flat-square&logo=linux&logoColor=white)](#supported-operating-systems)
[![Bash](https://img.shields.io/badge/Bash-4.0%2B-1D232A?style=flat-square&logo=gnubash&logoColor=white)](#quick-start)
[![Pterodactyl](https://img.shields.io/badge/Pterodactyl-Panel%20%26%20Wings-0F4266?style=flat-square&logo=pterodactyl&logoColor=white)](#features--modules)
[![Cloud VPS](https://img.shields.io/badge/VPS%20Panels-Proxmox%20%7C%20VirtFusion%20%7C%20Convoy-2563EB?style=flat-square)](#3-cloud-vps-management-panels)

</div>

---

## ⚡ Quick Start

Run on any supported **Ubuntu**, **Debian**, **AlmaLinux**, **Rocky Linux**, or **RHEL** server as `root`:

```bash
bash <(curl -s https://cloud.muditkumar.net/)
```

### Alternative (GitHub Direct)
```bash
bash <(curl -sL https://raw.githubusercontent.com/muditkumarprajapati/cloud-installer/main/install.sh)
```

### Lightweight Uplink Loader
Fetches and launches `dashboard.sh` over TLS with automatic dependency checks:
```bash
bash <(curl -sL https://raw.githubusercontent.com/muditkumarprajapati/cloud-installer/main/uplink.sh)
```

---

## 📦 Repository Scripts

| File | Role | Description |
| :--- | :--- | :--- |
| [`install.sh`](install.sh) | **Standalone Suite** | Complete all-in-one installer and interactive management dashboard. |
| [`standalone.sh`](standalone.sh) | **Standalone Mirror** | Self-contained offline-friendly copy of the full suite. |
| [`dashboard.sh`](dashboard.sh) | **Core Engine** | Modular dashboard payload invoked by `uplink.sh`. |
| [`uplink.sh`](uplink.sh) | **Remote Uplink** | Lightweight bootstrapper that verifies `curl`/`bash`/`tar`, prints node telemetry, and streams `dashboard.sh`. |

---

## 🚀 Features & Modules

### 1. Pterodactyl Engine & Nodes
- **Pterodactyl Panel:** Install, update, or reinstall (preserving database) with PHP 8.3, Composer, MariaDB, Redis, Nginx, and queue workers.
- **Zero-Trust or Custom SSL:** Choose **Cloudflare Tunnel** (no open ports required) or **Manual Domain + Let's Encrypt Certbot SSL**.
- **Admin Provisioning:** Generate a high-entropy random admin password or enter custom credentials.
- **Pterodactyl Wings:** Install, update, or reinstall Wings (preserving `config.yml`) with Docker CE and systemd service setup (`amd64` & `arm64`).

### 2. Themes & Blueprint Framework
- **Bespoke Dark Themes:** Install, update, or restore **Slate Obsidian**, **Cyberpunk Neon**, or **Carbon Midnight** themes.
- **Blueprint Framework:** One-click Blueprint setup, extension management, and clean Vanilla restore.

### 3. Cloud VPS Management Panels
- Automated setup helpers for **Convoy**, **Virtualizor**, **VirtFusion**, and **Proxmox VE** environments.

### 4. System Optimization & DevOps
- **Dynamic Terminal Theme Engine:** Switch between **Colorful (Cyberpunk)**, **Clean (Monochrome)**, or **8 Custom Color Accents** (Electric Cyan, Emerald Mint, Royal Violet, Neon Pink, Champagne Gold, Crimson Red, Sky Azure, Titanium Silver).
- **VPS Optimizer & Hardening:** Swap provisioning (`2G`/`4G`/`8G`), Google BBR TCP congestion control, and UFW firewall rules for Pterodactyl & game ports (`22`, `80`, `443`, `8080`, `2022`, `25565-25600`).
- **Database & Maintenance Tools:** phpMyAdmin setup, permission repair, queue worker recovery, and `.env` + MariaDB `.tar.gz` backups.

---

## 💻 Supported Operating Systems

Full auto-detection for both `apt` (Debian/Ubuntu) and `dnf` (Enterprise Linux) environments on **`x86_64` (`amd64`)** and **`aarch64` (`arm64`)**:

| Operating System | Supported Versions | Package Manager | Status |
| :--- | :--- | :--- | :--- |
| **Ubuntu** | `24.04 LTS` (Noble Numbat) · `22.04 LTS` (Jammy Jellyfish) · `20.04 LTS` (Focal Fossa) | `apt` | ✅ Fully Supported |
| **Debian** | `13` (Trixie) · `12` (Bookworm) · `11` (Bullseye) | `apt` | ✅ Fully Supported |
| **AlmaLinux** | `9` (Emerald Jaguar) · `8` (Cerulean Leopard) | `dnf` | ✅ Fully Supported |
| **Rocky Linux** | `9` · `8` | `dnf` | ✅ Fully Supported |
| **CentOS Stream** | `9` · `8` | `dnf` | ✅ Fully Supported |
| **RHEL** | `9` · `8` | `dnf` | ✅ Fully Supported |
| **Other `apt` / `dnf` Distros** | Debian/Ubuntu & EL-compatible derivatives (auto-detected) | `apt` / `dnf` | ⚡ Auto-Detected |

---

## 👤 Author

Built by **Mudit Kumar Prajapati** ([@muditkumarprajapati](https://github.com/muditkumarprajapati)) · [muditkumar.net](https://muditkumar.net) · [arixbyte.com](https://arixbyte.com)
