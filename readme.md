# 🧅 Matrix Synapse — Tor Hidden Service Homeserver

> A hardened, privacy-first Matrix Synapse homeserver exposed **exclusively** via a Tor V3 Hidden Service.  
> No clearnet exposure. No IP leakage. Full End-to-End Encryption (E2EE). Censorship-resistant by design.

---

## Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
  - [1. System Preparation](#1-system-preparation)
  - [2. Install Matrix Synapse](#2-install-matrix-synapse)
  - [3. Configure Synapse](#3-configure-synapse)
  - [4. Install and Configure Tor](#4-install-and-configure-tor)
  - [5. Install and Configure Nginx](#5-install-and-configure-nginx)
  - [6. Configure Well-Known URI Discovery](#6-configure-well-known-uri-discovery)
  - [7. Start and Enable Services](#7-start-and-enable-services)
  - [8. Deploy Element Web](#8-deploy-element-web)
- [Security Hardening](#security-hardening)
- [E2EE Key Verification](#e2ee-key-verification)
- [Connecting a Client](#connecting-a-client)
- [Maintenance](#maintenance)
- [Troubleshooting](#troubleshooting)
- [License](#license)

---

## Overview

This project deploys a **Matrix Synapse** homeserver that is:

- Accessible **only** via a [Tor V3 Hidden Service](https://community.torproject.org/onion-services/) (`.onion` address)
- Reverse-proxied through **Nginx** with hardened security headers
- Protected against clickjacking, referrer leakage, and onion address disclosure
- Configured with **Element Web** as the client, served via the same onion address
- Fully verified with **Green Shield** E2EE across all sessions

---

## Architecture

```
Client (Tor Browser / Element + Tor)
        │
        ▼
  [ Tor Network ]
        │
        ▼
  Tor Hidden Service  (:80 onion → localhost:8080)
        │
        ▼
  Nginx Reverse Proxy  (localhost:8080)
  ├── Security Headers
  ├── proxy_read_timeout 120s
  └── proxy_buffering off
        │
        ▼
  Matrix Synapse  (localhost:8008)
```
<p align="center">
  <img src="./documents/matrix_tor_architecture.svg" alt="Matrix Synapse over Tor Architecture">
</p>
---

## Prerequisites

| Requirement | Version |
|---|---|
| Ubuntu / Debian | 22.04 LTS or later |
| Python | 3.10+ |
| Tor | 0.4.7+ |
| Nginx | 1.18+ |
| Matrix Synapse | 1.100+ |
| Element Web | Latest stable |

> **Note:** This guide assumes a fresh, dedicated server or VPS with root/sudo access. The server must **never** be exposed on a public IP for Matrix traffic.

---

## Installation

### 1. System Preparation

Update the system and install base dependencies:

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y curl wget gnupg apt-transport-https lsb-release \
    software-properties-common build-essential python3-pip
```

Create a dedicated user for Synapse: 
This step of creating a dedicated user is optional, for tor hidden services we can directly use the primary user in the system.

```bash
sudo adduser --system --home /opt/synapse --no-create-home --group synapse
sudo mkdir -p /opt/synapse
sudo chown synapse:synapse /opt/synapse
```

---

### 2. Install Matrix Synapse

Add the official Matrix repository and install Synapse:

```bash
# Add the Matrix.org signing key
sudo wget -O /usr/share/keyrings/matrix-org-archive-keyring.gpg \
    https://packages.matrix.org/debian/matrix-org-archive-keyring.gpg

# Add the repository
echo "deb [signed-by=/usr/share/keyrings/matrix-org-archive-keyring.gpg] \
    https://packages.matrix.org/debian/ $(lsb_release -cs) main" | \
    sudo tee /etc/apt/sources.list.d/matrix-org.list

# Install Synapse
sudo apt update
sudo apt install -y matrix-synapse-py3
```

During installation, you will be prompted for a **server name**. Enter your `.onion` address (e.g., `youraddress.onion`). You can update this after generating the onion address in Step 4.
you can find the "youraddress.onion" in "/etc/tor/torrc" configuration file after updating the config changes for tor and networking .

---

### 3. Configure Synapse

Edit the main Synapse configuration:

```bash
sudo nano /etc/matrix-synapse/homeserver.yaml
```

Key settings to configure:

```yaml
# Server identity — set to your .onion address
server_name: "youraddress.onion"

# Bind only to localhost — never expose directly
listeners:
  - port: 8008
    tls: false
    type: http
    x_forwarded: true
    bind_addresses:
      - '127.0.0.1'
    resources:
      - names: [client, federation]
        compress: false

# Database (PostgreSQL recommended for production)
database:
  name: psycopg2
  args:
    user: synapse_user
    password: your_secure_password
#generate a secure hashed password using command sudo head -c 64 /dev/urandom | base64 
    database: synapse
    host: localhost
    cp_min: 5
    cp_max: 10

# Disable open registration (invite-only or admin-created accounts)
enable_registration: false 
# this makes invite only registration for the server

# Media store
media_store_path: /opt/synapse/media_store

# Logging
log_config: "/etc/matrix-synapse/log.yaml"
```

> **Security:** `x_forwarded: true` ensures Synapse reads the real client IP from Nginx's `X-Forwarded-For` header.

---

### 4. Install and Configure Tor

Install Tor from the official Tor Project repository:

```bash
# Add Tor Project repository
sudo wget -qO- https://deb.torproject.org/torproject.org/A3C4F0F979CAA22CDBA8F512EE8CBC9E886DDD89.asc | \
    sudo gpg --dearmor -o /usr/share/keyrings/tor-archive-keyring.gpg

echo "deb [signed-by=/usr/share/keyrings/tor-archive-keyring.gpg] \
    https://deb.torproject.org/torproject.org $(lsb_release -cs) main" | \
    sudo tee /etc/apt/sources.list.d/tor.list

sudo apt update
sudo apt install -y tor deb.torproject.org-keyring
```

Configure the Hidden Service by editing `/etc/tor/torrc`:

```bash
sudo nano /etc/tor/torrc
```

Add the following block:

```
# Matrix Synapse Hidden Service
HiddenServiceDir /var/lib/tor/matrix_hidden_service/
HiddenServiceVersion 3
HiddenServicePort 80 127.0.0.1:8080
```

Restart Tor and retrieve your `.onion` address:

```bash
sudo systemctl restart tor

# Your V3 onion address (56-character string ending in .onion)
sudo cat /var/lib/tor/matrix_hidden_service/hostname
```

> **Important:** Copy this `.onion` address and update `server_name` in `homeserver.yaml` (Step 3).

Set correct permissions on the hidden service directory:

```bash
sudo chmod 700 /var/lib/tor/matrix_hidden_service/
sudo chown -R debian-tor:debian-tor /var/lib/tor/matrix_hidden_service/
```

---

### 5. Install and Configure Nginx

Install Nginx:

```bash
sudo apt install -y nginx
```

Remove the default site and create a new configuration:

```bash
sudo rm /etc/nginx/sites-enabled/default
sudo nano /etc/nginx/sites-available/matrix
```

Paste the following hardened configuration:

```nginx
server {
    listen 127.0.0.1:8080;
    server_name localhost;

    # ── Security Headers ──────────────────────────────────────────────────────
    add_header X-Frame-Options "DENY" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header Referrer-Policy "no-referrer" always;
    add_header X-XSS-Protection "1; mode=block" always;
    add_header Content-Security-Policy "default-src 'self'; frame-ancestors 'none';" always;

    # Prevent onion address leakage in server tokens
    server_tokens off;

    # ── Matrix Synapse Client API ─────────────────────────────────────────────
    location /_matrix {
        proxy_pass http://127.0.0.1:8008;
        proxy_set_header X-Forwarded-For $remote_addr;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header Host $host;

        # Tuned for stable real-time Matrix client sync (long-polling)
        proxy_read_timeout 120s;
        proxy_send_timeout 120s;
        proxy_buffering off;

        client_max_body_size 50M;
    }

    # ── Matrix Synapse Admin API (restricted) ─────────────────────────────────
    location /_synapse/admin {
        # Restrict admin endpoints to localhost only
        allow 127.0.0.1;
        deny all;
        proxy_pass http://127.0.0.1:8008;
    }

    # ── Well-Known Discovery ──────────────────────────────────────────────────
    location /.well-known/matrix/client {
        return 200 '{"m.homeserver":{"base_url":"http://youraddress.onion"}}';
        add_header Content-Type application/json;
        add_header Access-Control-Allow-Origin "*";
    }

    location /.well-known/matrix/server {
        return 200 '{"m.server":"youraddress.onion:80"}';
        add_header Content-Type application/json;
    }

    # ── Element Web ───────────────────────────────────────────────────────────
    location / {
        root /var/www/element;
        index index.html;
        try_files $uri $uri/ /index.html;
    }
}
```

Enable the site:

```bash
sudo ln -s /etc/nginx/sites-available/matrix /etc/nginx/sites-enabled/matrix
sudo nginx -t        # Verify configuration
sudo systemctl reload nginx
```

---

### 6. Configure Well-Known URI Discovery

This allows Matrix clients to auto-discover your homeserver via the `.onion` address.

Create the well-known directory:

```bash
sudo mkdir -p /var/www/element/.well-known/matrix
```

Create the client discovery file:

```bash
sudo nano /var/www/element/.well-known/matrix/client
```

```json
{
  "m.homeserver": {
    "base_url": "http://youraddress.onion"
  }
}
```

Create the server discovery file:

```bash
sudo nano /var/www/element/.well-known/matrix/server
```

```json
{
  "m.server": "youraddress.onion:80"
}
```

> Replace `youraddress.onion` with the actual `.onion` hostname from Step 4.

---

### 7. Start and Enable Services

```bash
# Enable and start all required services
sudo systemctl enable --now tor
sudo systemctl enable --now nginx
sudo systemctl enable --now matrix-synapse

# Verify all services are running
sudo systemctl status tor
sudo systemctl status nginx
sudo systemctl status matrix-synapse
```

Check Synapse logs for any errors:

```bash
sudo journalctl -u matrix-synapse -f
```

---

### 8. Deploy Element Web

Download the latest Element Web release:

```bash
# Check https://github.com/element-hq/element-web/releases for the latest version
ELEMENT_VERSION="v1.11.75"
cd /tmp

wget https://github.com/element-hq/element-web/releases/download/${ELEMENT_VERSION}/element-${ELEMENT_VERSION}.tar.gz
tar -xzf element-${ELEMENT_VERSION}.tar.gz

sudo mkdir -p /var/www/element
sudo cp -r element-${ELEMENT_VERSION}/* /var/www/element/
```

Create the Element configuration file:

```bash
sudo cp /var/www/element/config.sample.json /var/www/element/config.json
sudo nano /var/www/element/config.json
```

Update the key fields:

```json
{
  "default_server_config": {
    "m.homeserver": {
      "base_url": "http://youraddress.onion",
      "server_name": "youraddress.onion"
    }
  },
  "brand": "Element",
  "integrations_ui_url": "",
  "integrations_rest_url": "",
  "integrations_widgets_urls": [],
  "bug_report_endpoint_url": "",
  "features": {},
  "default_federate": false,
  "default_theme": "dark",
  "room_directory": {
    "servers": ["youraddress.onion"]
  },
  "enable_presence_by_hs_url": {
    "http://youraddress.onion": false
  }
}
```

Set correct ownership:

```bash
sudo chown -R www-data:www-data /var/www/element
```

---

## Security Hardening

The following hardening measures are applied in this deployment:

| Measure | Detail |
|---|---|
| **No clearnet exposure** | Synapse binds to `127.0.0.1` only; Tor is the sole ingress |
| **X-Frame-Options: DENY** | Prevents clickjacking via iframes |
| **Referrer-Policy: no-referrer** | Prevents `.onion` address leakage in outbound HTTP headers |
| **X-Content-Type-Options: nosniff** | Blocks MIME-type sniffing attacks |
| **server_tokens off** | Hides Nginx version from response headers |
| **Admin API restricted** | `/_synapse/admin` blocked to all except localhost |
| **Registration disabled** | `enable_registration: false` prevents unauthorized signups |
| **Tor V3 Hidden Service** | 56-character onion address with modern ED25519 cryptography |

---

## E2EE Key Verification

This deployment supports full End-to-End Encryption with **Green Shield** verification across all sessions.

**Initial setup:**

1. Log in to Element via the `.onion` address in Tor Browser
2. Navigate to **Settings → Security & Privacy**
3. Click **Set up Secure Backup** and save your Security Key in a safe offline location
4. Cross-sign new sessions via **Security & Privacy → Verify this session**

**Verifying another device:**

1. Open a direct message with yourself or another user
2. Click the shield icon → **Verify**
3. Use **Emoji verification** or **QR code** to confirm the session
4. Once verified, the shield turns **green** — confirming no man-in-the-middle

> All session keys are stored locally. The homeserver never has access to plaintext message content.

---

## Connecting a Client

To connect **Element Desktop** or **Element Web** from another machine:

1. Install [Tor Browser](https://www.torproject.org/) or configure SOCKS5 proxy at `127.0.0.1:9050`
2. In Element, select **Edit** on the sign-in screen
3. Set the homeserver URL to: `http://youraddress.onion`
4. Log in with your credentials

For **Element Desktop**, enable the built-in Tor proxy under **Settings → General → Use a proxy**.

---

## Maintenance

**Updating Synapse:**

```bash
sudo apt update && sudo apt upgrade matrix-synapse-py3
sudo systemctl restart matrix-synapse
```

**Rotating the onion address** (generates a new hidden service key):

```bash
sudo systemctl stop tor
sudo rm -rf /var/lib/tor/matrix_hidden_service/
sudo systemctl start tor
sudo cat /var/lib/tor/matrix_hidden_service/hostname
# Update youraddress.onion everywhere in config files
```

**Backing up the onion private key** (critical — losing this loses your address):

```bash
sudo cat /var/lib/tor/matrix_hidden_service/hs_ed25519_secret_key | base64 > onion_key_backup.b64
# Store this file securely offline
```

**Viewing logs:**

```bash
sudo journalctl -u matrix-synapse --since "1 hour ago"
sudo journalctl -u tor -f
sudo tail -f /var/log/nginx/error.log
```

---

## Troubleshooting

**Synapse fails to start — port already in use:**

```bash
sudo ss -tlnp | grep 8008
sudo fuser -k 8008/tcp
```

**Tor hidden service not reachable:**

```bash
sudo systemctl status tor
sudo journalctl -u tor --since "10 min ago"
# Ensure HiddenServiceDir permissions are 700 and owned by debian-tor
```

**Element shows "Homeserver not found":**

- Verify you are accessing via Tor (SOCKS5 proxy active)
- Confirm `.well-known` files are being served correctly:
  ```bash
  curl --socks5-hostname 127.0.0.1:9050 http://youraddress.onion/.well-known/matrix/client
  ```
- Check Nginx is listening on `127.0.0.1:8080`:
  ```bash
  sudo ss -tlnp | grep 8080
  ```

**E2EE verification failing / key mismatch:**

```bash
# Reset cross-signing keys (will require re-verification of all sessions)
# In Element: Settings → Security & Privacy → Reset cross-signing keys
```

---

## License

MIT License — see [LICENSE](LICENSE) for details.

---

> Built with privacy as a first principle. No telemetry. No analytics. No clearnet.