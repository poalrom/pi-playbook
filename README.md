# Raspberry Pi Home Server Ansible Playbook

**Automated deployment of a secure, observable, and versatile home server on Raspberry Pi**

This Ansible playbook implements the complete architecture described in the comprehensive security guide, transforming a fresh Raspberry Pi into a hardened home server with reverse proxy, monitoring, file sharing, and containerized services.

## 🎯 Purpose

This playbook automates the deployment of a security-first home server architecture featuring:

- **Layered Security**: Host hardening, firewall, intrusion prevention, and reverse proxy
- **Service Isolation**: Docker containerization with dedicated networks
- **Centralized Monitoring**: Real-time service health monitoring with Telegram alerts  
- **Public & Local Services**: Secure internet-facing services alongside local-only file sharing
- **SSL Automation**: Automatic certificate management via Let's Encrypt

All internet traffic is funneled through a single, secure entry point (reverse proxy), while maintaining strict firewall rules and comprehensive monitoring.

## 🚀 Quick Start

### Prerequisites

1. **Fresh Raspberry Pi OS** (Lite 64-bit recommended)
2. **SSH access** with default `pi` user
3. **Ansible** installed on your control machine
4. **SSH key pair** generated (`ssh-keygen`)

### Installation

```bash
# Install Ansible (choose your platform)
brew install ansible                    # macOS
sudo apt install ansible              # Ubuntu/Debian
pip3 install ansible                  # Others

# Clone this repository
git clone <repository-url>
cd pi-playbook
```

### Configuration

1. **Update inventory.yml** with your Pi's IP address:
   ```yaml
   ansible_host: 192.168.178.112  # Change to your Pi's IP
   ```

2. **⚠️ IMPORTANT**: Change SSH port from 22 to custom port:
   ```yaml
   # In inventory.yml - initially use port 22
   ansible_ssh_port: 22
   
   # In group_vars/all.yml - set your custom port
   ssh:
     port: 2312  # Change to your desired port
   ```

3. **Configure sensitive data** in `vault.yml`:
   ```bash
   cp vault-template.yml vault.yml
   ansible-vault edit vault.yml
   ```

4. **Configure VPN for torrent client** (if using torrent-vpn role):
   ```bash
   # Copy the example WireGuard config file
   cp roles/torrent-vpn/files/myvpn.conf.example roles/torrent-vpn/files/myvpn.conf
   
   # Edit the WireGuard config file with your provider's details
   # You'll need:
   # - PrivateKey: Your WireGuard private key
   # - PublicKey: VPN server's public key
   # - Endpoint: VPN server IP address and port (e.g., 1.2.3.4:51820)
   # - AllowedIPs: Typically 0.0.0.0/0 to route all traffic through VPN
   
   # The file will be automatically deployed to /etc/wireguard/myvpn.conf
   ```

5. **Get Yandex Disk token** (for Immich backups):
   ```bash
   # Install rclone locally (on your control machine)
   # macOS:
   brew install rclone
   # Linux:
   sudo apt install rclone  # or use your package manager
   
   # Configure Yandex Disk remote
   rclone config
   # Follow prompts:
   # - Choose "n" for new remote
   # - Name: yandex-disk
   # - Storage: yandex
   # - Use auto config: yes (will open browser for authentication)
   # - Complete authentication in browser
   
   # Extract the token from rclone config file
   # macOS/Linux:
   cat ~/.config/rclone/rclone.conf | grep -A 2 "\[yandex-disk\]" | grep "token ="
   # Copy the entire token value (may be a JSON object or simple string)
   
   # Add the token to vault.yml:
   # yandex_disk_token: "your-token-here"
   ```

6. **Review settings** in `group_vars/all.yml`:
   - Network subnet
   - Service passwords
   - Domain names
   - Torrent VPN configuration (download paths, WebUI port)

### Deployment

**⚠️ CRITICAL: Run security hardening and firewall first!**

```bash
# Step 1: Initial security hardening and firewall (MUST BE FIRST)
ansible-playbook -i inventory.yml site.yml --tags security,firewall

# Step 2: Update inventory to use custom SSH port
# Edit inventory.yml and change ansible_ssh_port from 22 to 2312

# Step 3: Deploy remaining services
ansible-playbook -i inventory.yml site.yml
```

## 📋 What Gets Deployed

### Security Foundation
- **System hardening**: Updates, secure configuration
- **User management**: New admin user, removal of default `pi` user
- **SSH security**: Key-based auth, custom port, password auth disabled
- **Firewall**: UFW with strict deny-by-default rules (separate role)
- **Intrusion prevention**: Fail2Ban with automatic IP blocking

### Core Infrastructure  
- **Docker**: Container runtime with Docker Compose
- **Nginx Proxy Manager**: Reverse proxy with SSL automation
- **Dynamic DNS**: Automatic IP updates via myaddr.tools
- **External storage**: Automatic mounting and configuration
- **Rclone**: Cloud storage synchronization tool (used for backups)
- **Storage mount guard**: Aborts a backup when the external disk is missing

#### Storage mount guard

Every backup directory and every backup log lives on the external disk. The
disk is mounted with `nofail`, so the Pi boots without it whenever the
enclosure is absent, is slow to appear, or the last shutdown was unclean.

`disk-mounting` installs `/usr/local/lib/pi-playbook/require-storage-mount.sh`.
Each backup script sources it and calls `require_storage_mount` before the
first `mkdir` and before the first log redirection. The guard checks that
`/media/pi/home` is a mount point, that it holds `/dev/sda2`, and that it is
writable. If any check fails, the backup stops with exit code 1 and reports
the reason to stderr and to the journal.

Without the guard a backup recreates the whole tree on the root SD card and
fills it. Read the refusals with:

```bash
journalctl -t immich-backup -t vaultwarden-backup -t sharepaste-backup -t snuglog-backup
```

### Monitoring & Alerting
- **Uptime Kuma**: Service monitoring dashboard with Telegram alerts
- **Glances**: System resource monitoring with web interface
- **Health checks**: Container, service, and system metric monitoring
- **Boot notification**: Telegram message for each boot, with a clean or unclean verdict

### Services
- **Samba**: Secure file sharing (local network only)
- **Immich**: Self-hosted photo and video management (public)
- **Obsidian LiveSync**: CouchDB-based sync server for Obsidian vaults (public)
- **Vaultwarden**: Self-hosted Bitwarden-compatible password manager (public)
- **Home Assistant**: Home automation platform (public)
- **Frigate**: NVR with 3-day continuous doorbell recording (local network only)
- **qBittorrent with VPN**: Torrent client with WireGuard kill switch protection (local network only)
- **Sharepaste**: Self-hosted clipboard sync, built from the `poalrom/sharepaste` repository (public)
- **Snuglog**: Self-hosted household organiser from the private `poalrom/snuglog` repository, built locally with a pinned Node/CA runtime (public)
- **App update buttons**: one Home Assistant button for each app that tracks a git repository (Sharepaste, Snuglog), which runs the update on the host

## 🔧 Service Access

After deployment, services are available at:

| Service | URL | Purpose |
|---------|-----|---------|
| **Nginx Proxy Manager** | `http://PI_IP:81` | Reverse proxy management |
| **Uptime Kuma** | `http://PI_IP:3001` | Monitoring dashboard |
| **Glances** | `http://PI_IP:61208` | System monitoring |
| **Samba** | `//PI_IP/shared` | File sharing |
| **Immich** | `http://PI_IP:2283` | Photo & video management |
| **Obsidian LiveSync** | `http://PI_IP:5984` | Obsidian sync server |
| **Vaultwarden** | `http://PI_IP:11011` | Password manager |
| **Home Assistant** | `http://PI_IP:8123` | Home automation |
| **Home Assistant (public)** | `https://has.yourdomain.com` | Home automation via reverse proxy |
| **Frigate** | `http://PI_IP:8971` | NVR and doorbell recordings |
| **qBittorrent** | `http://PI_IP:8234` | Torrent client WebUI (local network only) |
| **Sharepaste** | `https://clip.yourdomain.com` | Clipboard sync via reverse proxy |
| **Snuglog** | `http://PI_IP:8133` | Household organiser |
| **Snuglog (public)** | `https://snuglog.yourdomain.com` | Household organiser via reverse proxy |
| **SSH** | `ssh -p 2312 home-pi@PI_IP` | Secure shell access |

## 🔄 Post-Deployment Steps

### 1. Router Configuration
Configure port forwarding to enable public access:
```bash
# Forward these ports from your router to the Pi's IP
External Port 80  → PI_IP:80   (HTTP)
External Port 443 → PI_IP:443  (HTTPS)
```

### 2. SSL Certificate Setup

In Nginx Proxy Manager (`http://PI_IP:81`):
1. Add **Proxy Hosts** for your services
2. Configure **SSL certificates** with Let's Encrypt
3. Enable **Force SSL** and **HTTP/2**

Example configuration:
```
Domain: photo.yourdomain.com
Forward to: immich-server:2283
SSL: Request new certificate ✓
Force SSL: ✓
```

### 3. Monitoring Configuration

**Setup Uptime Kuma** (`http://PI_IP:3001`):
1. Create admin account
2. **Configure Telegram bot**:
   ```bash
   # In Telegram, message @BotFather:
   /newbot
   # Follow prompts, save the API token
   ```
3. **Add monitors** for each service:
   - HTTP monitors for web services
   - TCP monitors for network services
   - Docker container monitors
   - System resource monitors


### 4. Samba File Server Setup

**Configure network access**:
```bash
# Samba should already be configured and running
# Test access from other devices:

# Windows: \\PI_IP\shared
# macOS: smb://PI_IP/shared  
# Linux: smbclient //PI_IP/shared -U home-pi

# Set Samba password (if needed)
sudo smbpasswd -a home-pi
```

### 5. Immich Setup

**Initial configuration**:
```bash
# Access locally first: http://PI_IP:2283
# Create your admin account on first access

# Upload photos via web interface or mobile app
# External storage location: /media/pi/home/immich/library

# Configure public access via Nginx Proxy Manager
# Domain: photo.yourdomain.com → immich-server:2283

# Install mobile app from:
# iOS: App Store - "Immich"
# Android: Play Store - "Immich"
```

**Backup configuration**:
- Automated backups to Yandex Disk are configured via cron (daily at 4 AM)
- Backups include database and critical folders (library, upload, profile)
- Local backups stored in `/media/pi/home/backups/immich` with 3-day retention
- To manually run backup: `/usr/local/bin/backup-immich.sh`
- View backup logs: `cat /media/pi/home/log/immich-backup-rclone.log`

### 6. Obsidian LiveSync Setup

**Initial configuration**:
```bash
# CouchDB runs on http://PI_IP:5984
# Login with credentials from vault.yml

# Setup URI is displayed after deployment - copy it to configure 
# the Obsidian LiveSync plugin in your vault

# Configure public access via Nginx Proxy Manager
# Domain: vault.yourdomain.com → obsidian_livesync_couchdb:5984
```

### 7. Vaultwarden Setup

**Initial configuration**:
```bash
# Vaultwarden runs on http://PI_IP:11011
# Access the web interface to create your admin account

# Data is stored in: /opt/stacks/vaultwarden/data

# Configure public access via Nginx Proxy Manager
# Domain: vwdn.yourdomain.com → 127.0.0.1:11011
# SSL: Request new certificate ✓
# Force SSL: ✓
# WebSocket Support: ✓ (required for real-time sync)

# Install Bitwarden clients and connect to your self-hosted instance:
# - Desktop: https://bitwarden.com/download/
# - Mobile: iOS App Store / Android Play Store - "Bitwarden"
# - Browser extensions: Available for Chrome, Firefox, Safari, Edge

# In the client, set the server URL to: https://vwdn.yourdomain.com
```

**Version management**: see [Image version management](#-image-version-management).
- The server image is pinned in `group_vars/all.yml` (`vaultwarden.version`), currently `1.37.5`.
- To upgrade: bump `vaultwarden.version` to the desired tag from
  [vaultwarden releases](https://github.com/dani-garcia/vaultwarden/releases),
  then run `ansible-playbook -i inventory.yml site.yml --tags vaultwarden`.
  Rebuild/preload its security-runtime derivative first; the service role
  recreates the container from that local image.
- Take a snapshot first — stop the container so SQLite closes cleanly, then archive the data
  directory outside `/media/pi/home/backups/vaultwarden` (that path is pruned after 3 days):
  ```bash
  cd /opt/stacks/vaultwarden && docker compose stop
  tar -czf /media/pi/home/backups/pre-<version>-vaultwarden-data.tar.gz -C /opt/stacks/vaultwarden data
  ```
- To roll back, restore that archive over `/opt/stacks/vaultwarden/data` and set
  `vaultwarden.version` back to the previous tag.

**Security Notes**:
- Signups are disabled by default (SIGNUPS_ALLOWED=false)
- Invitations are disabled by default (INVITATIONS_ALLOWED=false)
- Only create accounts manually through the admin interface
- Enable 2FA for all accounts
- Regular backups are recommended (data stored in `/opt/stacks/vaultwarden/data`)

**Backup configuration**:
- Automated backups to Yandex Disk are configured via cron (daily at 4 AM)
- Backups include the entire Vaultwarden data directory (SQLite database and attachments)
- Local backups stored in `/media/pi/home/backups/vaultwarden` with 3-day retention
- To manually run backup: `/usr/local/bin/backup-vaultwarden.sh`
- View backup logs: `cat /media/pi/home/log/vaultwarden-backup-rclone.log`

### 8. Home Assistant Setup

**Initial configuration**:
```bash
# Home Assistant runs on http://PI_IP:8123
# Public access is configured as https://has.yourdomain.com
# Access the web interface to create your administrator account

# Configuration is stored in: /opt/stacks/home-assistant/config

# The container uses host networking for local discovery integrations.
# D-Bus is mounted read-only for Bluetooth support.
# configuration.yaml is rendered from the Ansible template.
# Custom integrations are managed through Home Assistant's built-in Marketplace (2026.11+).
# The Yandex Smart Home YAML configuration exposes switch.pc and vacuum.s7.

# To validate configuration before restart:
docker exec homeassistant python -m homeassistant --script check_config --config /config
```

**MQTT broker setup**:

1. Set `mqtt_broker_username` and a strong `mqtt_broker_password` in
   `vault.yml`, then rerun the Home Assistant and firewall roles.
2. In Home Assistant, go to **Settings → Devices & services → Add integration**,
   select **MQTT**, and enter:
   - Broker: `127.0.0.1`
   - Port: `1883`
   - Username and password: the MQTT values from `vault.yml`
3. Configure LAN devices with the Raspberry Pi address on port `1883` and the
   same credentials. UFW permits this endpoint only from `network.local_subnet`.

To verify an authenticated publish without storing the password in shell
history:

```bash
read -rp 'MQTT username: ' MQTT_USERNAME
read -rsp 'MQTT password: ' MQTT_PASSWORD; echo
printf '%s %s\n%s %s\n' -u "$MQTT_USERNAME" -P "$MQTT_PASSWORD" | \
  docker exec -i mosquitto mosquitto_pub -o /dev/stdin \
  -h 127.0.0.1 -p 1883 -t manual/mqtt-test -m ok
unset MQTT_USERNAME MQTT_PASSWORD
```

**OpenThread Border Router setup**:

The Home Assistant role runs the official OpenThread Border Router container
with the Thread-flashed Connect ZBT-2. Before deployment, confirm the stable
serial path in `home_assistant.thread.device` and keep the adapter connected to
the Raspberry Pi through its USB extension cable.

After running the role:

1. Go to **Settings → Devices & services → Add integration**.
2. Select **OpenThread Border Router** and enter `http://127.0.0.1:18081`.
3. Open the **Thread** integration and create/select the new Home Assistant
   Thread network as the preferred network.
4. In the Home Assistant companion app, open the Thread integration and select
   **Send credentials to phone** before adding Matter-over-Thread devices.

The REST API and optional OTBR web interface listen only on the Raspberry Pi's
loopback interface, on ports `18081` and `18080`. They are not exposed through
UFW or the reverse proxy.

Useful diagnostics on the Raspberry Pi:

```bash
docker logs otbr
docker exec otbr ot-ctl state
docker exec otbr ot-ctl dataset active
ip link show wpan0
curl http://127.0.0.1:18081/node
```

**Matter-over-Thread setup**:

The Home Assistant role also runs the standalone Open Home Foundation Matter
Server. Its controller fabric is stored persistently under the Home Assistant
stack directory. Home Assistant Container cannot install the supported Matter
Server app, so complete this one-time integration setup after deployment:

1. Go to **Settings → Devices & services → Add integration** and select
   **Matter**.
2. Disable the option to install or use the Home Assistant Matter Server app.
3. Enter `ws://127.0.0.1:5581/ws` as the custom Matter Server URL.
4. In **Settings → Devices & services → Thread → Configure**, confirm that the
   intended Thread network has credentials, shows the OpenThread border router,
   and is preferred.
5. Synchronize those credentials to the phone used for commissioning:
   - Android: **Settings → Companion app → Troubleshooting → Sync Thread
     credentials**.
   - iPhone: open the Thread integration and select **Send credentials to
     phone**.
6. In the Home Assistant Companion app, go to **Settings → Matter → Add
   device**, choose **No, it's new**, and scan the device's Matter QR code.

The active OTBR dataset at the time this configuration was deployed is
`Google-EBC4`. Decide whether to keep that network or replace it before pairing
Matter-over-Thread devices. Changing the Thread dataset afterward can require
resetting and recommissioning devices.

Useful Matter Server diagnostics on the Raspberry Pi:

```bash
docker ps --filter name=matter-server
docker logs matter-server
curl http://127.0.0.1:5581/
```

The Matter Server port is managed by `home_assistant.matter.port` and is not
opened through UFW or the reverse proxy. Home Assistant OS with the official
Matter Server app is the supported Home Assistant Matter installation; this
standalone Docker deployment is self-managed and follows the upstream
[Matter Server Docker guidance](https://github.com/matter-js/matterjs-server/blob/main/docs/docker.md).

**Notes**:
- Home Assistant Container does not include the Supervisor or add-ons.
- Home Assistant 2026.11+ replaces HACS with the built-in Marketplace integration.
- The Roborock S7 YAML mapping is managed through
  `home_assistant.yandex_smart_home` in `group_vars/all.yml`.
- PC control uses HASS.Agent Satellite MQTT availability as its state source.
  Configure the Satellite service to publish to the broker and create its
  graceful shutdown command before deploying this configuration.
- The managed PC inputs under `home_assistant.yandex_smart_home.pc` are:
  - Availability topic: `homeassistant/sensor/TV-satellite/availability`
  - Startup button: `button.media_pc_power_switch_pc_power_button`
  - Shutdown button: `button.tv_satellite_shutdown`
- `switch.pc` reports on while HASS.Agent Satellite is online or during its
  15-second startup window. Satellite, network, and MQTT failures are therefore
  indistinguishable from a powered-off PC.
- Yandex Smart Home is not installed by this playbook. Install it through
  Marketplace/UI, rerun the Home Assistant role so it detects the component and
  renders the YAML configuration, then add the integration in
  **Settings → Devices & services** and select the YAML entity filter.
- The default timezone is `system.timezone` from `group_vars/all.yml`.
- Nginx Proxy Manager creates `has.<ddns_domain>` and forwards it to `127.0.0.1:8123` with WebSocket support.

### 9. Frigate Setup

**Initial configuration**:
```bash
# Frigate runs on http://PI_IP:8971
# Doorbell recordings are stored in: /media/pi/home/frigate/recordings
# The Calex RTSP stream is configured through frigate_doorbell_rtsp_url in vault.yml

# Frigate records the doorbell stream continuously and keeps the last 3 days.
# To change retention, update frigate.retention_days in group_vars/all.yml.
```

**Notes**:
- Frigate uses the RTSP stream directly and does not depend on Tuya doorbell events.
- The first visit to the Frigate UI creates or displays the initial login flow depending on the Frigate image version.
- Continuous recording requires the RTSP stream to remain reachable from the Raspberry Pi.

### 10. Torrent VPN Setup

**Initial configuration**:
```bash
# qBittorrent WebUI is available at http://PI_IP:8234
# User name: read it from the config, it is not managed by the playbook.
#   sudo grep 'WebUI.Username' /opt/stacks/qbittorrent/config/qBittorrent/qBittorrent.conf
# Password: seeded as "adminadmin" only when the config holds none.
# ⚠️ IMPORTANT: Change the password on first login!

# Verify VPN connection:
sudo systemctl status wg-quick@myvpn

# Check WireGuard interface:
ip addr show myvpn
# or
wg show myvpn

# Verify kill switch is working:
# - qBittorrent should only bind to WireGuard interface (myvpn)
# - Firewall rules prevent traffic outside VPN
# - If VPN disconnects, torrent traffic is blocked

# Download location: /media/pi/home/samba/shared/downloads
# Incomplete downloads: /media/pi/home/samba/shared/downloads/.incomplete
```

qBittorrent's `/incomplete` path resolves to `/downloads/.incomplete` inside
the container. Both paths use the `/downloads` mount, which lets qBittorrent
rename files when the download finishes. When upgrading an existing stack,
let active downloads and moves finish before redeploying. To carry unfinished
downloads across, stop qBittorrent and move the contents of the old
`/media/pi/home/torrents/incomplete` directory into the new `.incomplete`
directory, preserving their relative paths.

**VPN Configuration**:
- WireGuard config is located at `/etc/wireguard/myvpn.conf`
- VPN service runs as `wg-quick@myvpn`
- The playbook automatically configures firewall rules to:
  - Allow WireGuard server connection (outgoing UDP, port from config)
  - Allow DNS resolution (outgoing)
  - Block all other outgoing traffic when VPN is active (kill switch)
  - Allow qBittorrent WebUI access from local network only

**Port Forwarding for Torrent Speed**:
If you use a custom WireGuard server (e.g., wg-easy), you need to forward the torrent listening port on the VPN server to improve download speeds. Without this, peers cannot connect to you directly.

On your WireGuard server host, run:
```bash
# Replace <PI_WG_IP> with the Pi's WireGuard tunnel IP
# Find it with: docker exec gluetun ip addr
iptables -t nat -A PREROUTING -i eth0 -p tcp --dport 6881 -j DNAT --to-destination <PI_WG_IP>:6881
iptables -t nat -A PREROUTING -i eth0 -p udp --dport 6881 -j DNAT --to-destination <PI_WG_IP>:6881
iptables -A FORWARD -p tcp --dport 6881 -j ACCEPT
iptables -A FORWARD -p udp --dport 6881 -j ACCEPT

# Make persistent across reboots
apt install iptables-persistent
netfilter-persistent save
```

**Troubleshooting**:
```bash
# Check VPN connection status
sudo journalctl -u wg-quick@myvpn -f

# Verify WireGuard interface status
wg show myvpn

# Verify qBittorrent is bound to VPN interface
docker exec qbittorrent ip addr show

# Test VPN connectivity
ping -I myvpn 8.8.8.8

# Check firewall rules
sudo ufw status numbered | grep -E "(WireGuard|DNS|8234)"
```

### 11. Sharepaste Setup

```bash
# Sharepaste runs on http://127.0.0.1:8443 and is public at
# https://clip.yourdomain.com through Nginx Proxy Manager.

# The role clones https://github.com/poalrom/sharepaste over SSH and builds
# the server image from source/server.

# The first run prints a deploy key and stops. Add the printed key at
# https://github.com/poalrom/sharepaste/settings/keys/new and re-run.

# Create an operator account:
docker exec sharepaste sharepaste user create <name>

# Data: /opt/stacks/sharepaste/data (SQLite, backed up daily at 04:30)
```

### 12. Snuglog Setup

**Only the production environment is managed by this playbook.**

```bash
# Snuglog production runs on http://PI_IP:8133 and is public at
# https://snuglog.yourdomain.com through Nginx Proxy Manager.

# The role clones the private repository https://github.com/poalrom/snuglog
# over SSH into /opt/stacks/snuglog. That checkout is also the Docker Compose
# project directory, because the managed docker-compose.local.yml binds
# "./data/production/postgres".

# The first run prints a deploy key and stops. Add the printed key at
# https://github.com/poalrom/snuglog/settings/keys/new and re-run.

# env.production is rendered from group_vars/all.yml and vault.yml. Never edit
# it on the host: the next playbook run overwrites it.

# The role builds snuglog-production:local from the checked-out source.
# docker-compose.local.yml and Dockerfile.security are managed by this playbook;
# the upstream registry-based compose file is not used. No GHCR login or
# per-commit CI image is required.
#
# Dockerfile.security pins snuglog.node_image and the CA trust stage. Both the
# role and update button build before running migrations or replacing the old
# application container, so the old app keeps serving during the build.
# A clean build on the Pi can take about 16 minutes; cached builds are faster.
#
# Before an update, keep a database dump and tag the current image if rollback
# is needed. To start that saved image without rebuilding:
# docker image tag snuglog-production:rollback-<timestamp> snuglog-production:local
# docker compose -f docker-compose.local.yml -f docker-compose.security.yml \
#     up -d --no-build app-production
# Image rollback requires a compatible schema; otherwise restore its DB backup.

# The image only starts the server. The role starts the database, stamps the
# baseline schema, applies the drizzle migrations with one-off containers, and
# then starts the app. An unmigrated database makes every request answer 500,
# because the Better Auth MCP plugin reads its own tables during boot.

# Postgres cluster: /opt/stacks/snuglog/data/production/postgres (SD card;
# the external disk is exFAT and cannot hold postgres file ownership).
# Posters and frames: /media/pi/home/snuglog/production/watchlist-images
# Shopping photos: /media/pi/home/snuglog/production/shopping-images
# Inventory photos: /media/pi/home/snuglog/production/inventory-images
# (external disk; all three compose binds use create_host_path: false, so the role
# checks the disk and creates these directories before migrations or app start).
# WATCHLIST_IMAGE_DIR and SHOPPING_IMAGE_DIR in env.production point to their
# mounted paths inside the container, so uploads survive container replacement.
# INVENTORY_IMAGE_DIR is set by docker-compose.local.yml to
# /app/data/inventory-images, backed by the inventory photos directory above.

# Database backup: daily at 05:00, pg_dumpall to
# /media/pi/home/backups/snuglog and rclone to yandex-disk:snuglog-backups.
# Watchlist images are not backed up; they are re-fetched from TMDB.
```

**Staging is not managed**:

```bash
# The staging containers share the "snuglog" Compose project name, so every
# compose call in this role names docker-compose.local.yml explicitly and
# never removes orphans.

# They are stopped and hold no data directory: production was migrated off the
# staging database, and the old cluster was set aside. Start them by hand if you
# need them, and Postgres will initialise a fresh, empty cluster:
cd /opt/stacks/snuglog
docker compose -f docker-compose.staging.yml up -d
```

### 13. Boot Notification Setup

The board can reset without writing a single log line. Nothing on the Pi can
report such a reset while the Pi has no power, so the alert goes out at the
next boot instead.

**Create the bot**:
```bash
# 1. Message @BotFather in Telegram and run /newbot. Keep the token.
# 2. Send any message to your new bot.
# 3. Read the chat id:
curl -s "https://api.telegram.org/bot<TOKEN>/getUpdates" | grep -o '"chat":{"id":[-0-9]*'
```

**Configure and deploy**:
```bash
# Put both values in vault.yml. An empty token skips the role.
#   telegram_bot_token: "1234567890:AA..."
#   telegram_chat_id: "-1001234567890"
ansible-playbook -i inventory.yml site.yml --tags boot-notify

# Send a test message now, without waiting for a reboot
ssh -p 2312 home-pi@PI_IP "sudo systemctl start boot-notify.service"

# Read what the script decided
ssh -p 2312 home-pi@PI_IP "journalctl -t boot-notify -n 20"
```

**Message contents**: hostname, boot time, kernel, current uptime, the duration
of the previous boot from the monotonic clock, a clean or unclean verdict,
temperature, `throttled` and the under-voltage alarm. No shutdown markers in
the previous boot means the board lost power or reset.

**Rate limit**: at most `boot_notify.max_per_window` messages (5) for each
`boot_notify.window_seconds` (3600). A reset loop therefore cannot flood the
chat. Every silent boot keeps a line in
`/var/lib/pi-playbook/boot-notify.state`, and the next message reports how many
boots stayed silent, so no reset goes unreported.

**Clock**: the Pi has no RTC, so the script waits up to
`boot_notify.clock_wait_seconds` (60) for NTP. The message says so when the
clock is still unsynchronised.

### 14. App Update Buttons in Home Assistant

Sharepaste and Snuglog follow their git repositories and build their images
locally on the Pi. The `app-update` role turns that into one button for each app
in Home Assistant.

**How it works**:
```bash
# 1. app-update.service subscribes to the mosquitto broker as home-pi. That
#    user owns the checkouts, holds the GitHub key and is in the docker group.
# 2. It announces one button and one status sensor for each app over MQTT
#    Discovery, so Home Assistant creates the entities without any YAML.
# 3. A press publishes "update" to pi-playbook/app-update/<app>/set.
# 4. The service runs /usr/local/bin/update-<app>.sh: fetch the newest commit,
#    build the image with the pinned Node/CA stage, migrate (Snuglog only),
#    start the containers without rebuilding, wait for the port, remove the
#    images left untagged. The old app keeps serving during the image build.
#    Snuglog checks the external disk and prepares all three image directories
#    before fetching code or starting migration containers.
# 5. The status sensor reports idle, running, success, failed, timeout or
#    interrupted. Its attributes carry both commits, the duration and the last
#    30 log lines.
```

**Entities** (device "Pi app updates" under the MQTT integration):

| Entity | Purpose |
|--------|---------|
| `button.pi_app_updates_update_sharepaste` | Update Sharepaste |
| `button.pi_app_updates_update_snuglog` | Update Snuglog |
| `sensor.pi_app_updates_sharepaste_update_status` | Result of the last Sharepaste update |
| `sensor.pi_app_updates_snuglog_update_status` | Result of the last Snuglog update |

The listener's Python/Paho client publishes retained `online` only after the
command subscription is acknowledged, including after every reconnect. Its
Last Will publishes `offline` when the connection is lost. Reconnects also
republish Discovery and the saved update status; they do not restart the
listener or deploy an app. Checking that `app-update.service` is active alone
does not prove that Home Assistant's buttons are available.

**Operate it**:
```bash
# Deploy
ansible-playbook -i inventory.yml site.yml --tags app-update

# Watch a run
ssh -p 2312 home-pi@PI_IP "journalctl -u app-update.service -f"

# Run the same update without Home Assistant
ssh -p 2312 home-pi@PI_IP "/usr/local/bin/update-snuglog.sh"

# Press the button from a shell on the Pi
ssh -p 2312 home-pi@PI_IP "mosquitto_pub -h 127.0.0.1 -u <mqtt_user> \
    -P <mqtt_password> -t pi-playbook/app-update/snuglog/set -m update"
```

**Limits**:
- The button only moves the checkout and rebuilds the containers. `compose.yml`,
  `env.production` and every other rendered file stay owned by the playbook, so
  a template change still needs an ansible run.
- One update runs at a time. Presses that arrive during a run are dropped: the
  run they would start rebuilds the commit that the finished run already built.
- `git reset --hard origin/<branch>` drops local edits to tracked files in the
  checkout, exactly like the playbook does. Untracked runtime state (`data/`,
  `node_modules/`, the rendered env files) survives.
- "interrupted" means the service restarted while an update was running. The
  containers can be in any state; read the journal before the next press.
- The subscriber reads MQTT credentials from its environment. Publishing still
  passes the password to `mosquitto_pub` as a command line argument, so local
  accounts can briefly read it with `ps`. The environment file is root-only.
- A new app needs one entry under `app_update.apps` in `group_vars/all.yml`.
- A release that adds an image bind needs its directory in the Snuglog role and
  `app_update.apps.snuglog.storage_directories`, plus its container path in
  `env.production`. Deploy those playbook changes before using the update button.

## 🛠️ Selective Deployment

Deploy specific components using tags:

```bash
# Security hardening only (run first!)
ansible-playbook -i inventory.yml site.yml --tags security

# Firewall configuration (run after security hardening)
ansible-playbook -i inventory.yml site.yml --tags firewall

# Core infrastructure
ansible-playbook -i inventory.yml site.yml --tags docker,nginx

# Monitoring services
ansible-playbook -i inventory.yml site.yml --tags kuma,glances

# Home automation
ansible-playbook -i inventory.yml site.yml --tags home-assistant

# Home automation with public proxy registration
ansible-playbook -i inventory.yml site.yml --tags home-assistant,nginx

# Doorbell NVR
ansible-playbook -i inventory.yml site.yml --tags frigate,firewall

# File services
ansible-playbook -i inventory.yml site.yml --tags samba

# Photo & video management
ansible-playbook -i inventory.yml site.yml --tags immich

# Rclone installation and configuration (required for immich and vaultwarden backups)
ansible-playbook -i inventory.yml site.yml --tags rclone

# Note: Immich backups are automatically configured when running the immich role
# if yandex_disk_token is set in vault.yml

# Obsidian sync server
ansible-playbook -i inventory.yml site.yml --tags obsidian

# Password manager
ansible-playbook -i inventory.yml site.yml --tags vaultwarden

# Note: Vaultwarden backups are automatically configured when running the vaultwarden role
# if yandex_disk_token is set in vault.yml

# Clipboard sync
ansible-playbook -i inventory.yml site.yml --tags sharepaste

# Household organiser
ansible-playbook -i inventory.yml site.yml --tags snuglog

# Note: both clone from GitHub. The first run prints a deploy key and stops if
# the Pi cannot authenticate to GitHub yet. Both apps build locally with their
# pinned Node/CA stages; neither needs a per-commit registry image.

# Torrent client with VPN (requires VPN config file)
ansible-playbook -i inventory.yml site.yml --tags torrent

# Dynamic DNS
ansible-playbook -i inventory.yml site.yml --tags ddns

# Boot notification via Telegram
ansible-playbook -i inventory.yml site.yml --tags boot-notify

# App update buttons in Home Assistant
ansible-playbook -i inventory.yml site.yml --tags app-update
```

## 📌 Image Version Management

Application release pins live in `group_vars/all.yml`. Most services run local
`pi-security/<service>:<security_runtime_revision>` derivatives whose recipes
live in `roles/security-runtime/`. They retain the configured application
release and refresh distro TLS packages, system CA bundles, and embedded
Node/Go verification runtimes. The recipe SHA256 label prevents an old
preloaded image from satisfying a changed application/runtime pin.

| Variable | Image |
|----------|-------|
| `immich.version` | Base images for `immich-server` and `-machine-learning` |
| `home_assistant.version` | `ghcr.io/home-assistant/home-assistant` |
| `home_assistant.mqtt.image` | `eclipse-mosquitto` |
| `home_assistant.thread.image` | `openthread/border-router` |
| `home_assistant.matter.image` | `ghcr.io/matter-js/matterjs-server` |
| `frigate.version` | `ghcr.io/blakeblackshear/frigate` |
| `vaultwarden.version` | `vaultwarden/server` |
| `uptime_kuma.version` | `louislam/uptime-kuma` |
| `nginx_proxy_manager.version` | `jc21/nginx-proxy-manager` |
| `obsidian_livesync.version` | `couchdb` |
| `roles/torrent-vpn/templates/gluetun-security.Dockerfile.j2` | Pinned Gluetun source/image, rebuilt with patched Go |
| `torrent_vpn.qbittorrent_version` | `lscr.io/linuxserver/qbittorrent` |
| `glances.version` | `nicolargo/glances` |
| `tinymediamanager.version` | `tinymediamanager/tinymediamanager` |
| `snuglog.node_image` / `sharepaste.node_image` | Pinned `node` base for local application builds |

The Immich database and cache base images stay pinned by digest in
`roles/security-runtime/defaults/main.yml`; their PostgreSQL major and vector
extensions are preserved when applying PostgreSQL minor updates. Snuglog's PostgreSQL 16
derivative is selected by `docker-compose.security.yml`, rendered alongside
the app checkout and included by the role and app-update script.

Snuglog carries no application version variable: it builds the checked-out
commit into `snuglog-production:local`. The role and update button use the same
managed local compose file and retain the Node/CA pin when refreshing app code.

### TLS runtime maintenance

The 2026-12-17 revision uses Node 22.24.0 / 24.24.0 / 26.15.1, Go 1.27.5, and
certifi 2026.11.20, and ensures emSign C1, C3 and G3 stay distrusted in system,
Python and bundled Java stores. Other emSign roots are not removed. Sharepaste
and Snuglog derive a managed `Dockerfile.security` from their current app
Dockerfiles; the update buttons refresh app stages while retaining each pinned
Node/CA stage. The recipe also keeps the fingerprint filter after installing
the verified certifi wheel so distrusted roots cannot return.

```bash
# Host TLS packages and rebuilt rclone only; do not rewrite cloud credentials.
ansible-playbook -i inventory.yml security-update.yml --tags tls-packages,rclone-install

# Build changed derivatives, then deploy only the intended service.
ansible-playbook -i inventory.yml security-update.yml --tags security-runtime
ansible-playbook -i inventory.yml site.yml --tags <tag>

# On a memory-constrained Pi, render recipes without compiling there.
ansible-playbook -i inventory.yml security-update.yml \
    --tags security-runtime --skip-tags security-runtime-build
```

Prefer building those rendered recipes on a separate ARM64-capable BuildKit
host with `--platform linux/arm64`. Pass the Dockerfile's SHA256 as
`--build-arg SECURITY_RUNTIME_RECIPE=<sha256>`, tag the result
`pi-security/<recipe-directory>:20261217`, and stream it through
`docker image save ... | ssh ... docker image load` before the build step.
The role accepts only images with a matching recipe label. Gluetun and
Sharepaste use their service-specific Dockerfiles instead.

The `rclone-install` tag installs stable rclone 1.76.1 rebuilt with Go 1.27.5,
retains the previous binary, and does not touch `rclone.conf`. It accepts a
prebuilt binary in the versioned root-owned cache after checking its release,
Go toolchain, architecture and static linking.

Limits: Debian Bookworm's vendor OpenSSL `3.0.22-1~deb12u2` (DLA-4859-1) fixed
[CVE-2026-35189](https://security-tracker.debian.org/tracker/CVE-2026-35189);
keep vendor package ownership and do not replace it with cross-release
libraries. Nginx Proxy Manager keeps `ssl_session_tickets off` configured in
its custom HTTP include; OpenSSL can still issue stateful TLS 1.3 tickets with
`ssl_session_tickets off`, which is
[documented behavior](https://docs.openssl.org/3.5/man3/SSL_CTX_set_options/#notes).
A host CA refresh alone never updates container, Node, certifi, or bundled-Java
trust.

The production Pi also has a local Snuglog deployment outside the managed
GHCR path. Its runtime rebuild must preserve that checkout and local Compose
file; running the regular Snuglog role switches back to the configured GHCR
deployment. Keep the app repository's CI Node base current before using that
deployment path.


### Upgrade procedure

```bash
# 1. Read the upstream release notes between the running and the target version.
# 2. Stop the service and copy its data outside the pruned backup directories:
ssh -p 2312 home-pi@PI_IP
cd /opt/stacks/<service> && docker compose stop
sudo tar -czf /media/pi/home/backups/pre-upgrade-$(date +%F)/<service>.tar.gz \
    -C /opt/stacks/<service> data

# 3. Bump the app pin in group_vars/all.yml and rebuild its TLS derivative.
ansible-playbook -i inventory.yml security-update.yml --tags security-runtime
ansible-playbook -i inventory.yml site.yml --tags <tag>

# 4. Verify the running version and the data before the next service:
docker ps --format '{{.Names}} {{.Image}} {{.Status}}'
```

A changed base-image pin invalidates the derivative's recipe checksum. Build
or preload it before deploying its role. Large image transfers can take
minutes on the Pi's SD card.

### Rollback

Restore the data copy and set the variable back to the previous tag. This works
only when the upgrade applied no schema migration. Immich, Home Assistant,
Uptime Kuma, Nginx Proxy Manager, Frigate 0.18+ and tinyMediaManager all
migrate their store forward and never migrate it back, so for those the data
copy is the only rollback.

### Upgrade caveats

- **Frigate 0.18+** writes `version: 0.18-0` in `config.yml`, and the file is
  rendered from `roles/frigate/templates/config.yml.j2` (which now tracks the
  `0.18-0` schema). Port the template before jumping to future minor releases
  (such as 0.19+) so Ansible does not revert migrated configuration.
- **Matter server**: `ghcr.io/matter-js/matterjs-server` (CSA-certified)
  replaces the archived `python-matter-server`. It runs unprivileged as
  `1000:1000` and migrates legacy Python storage one way on first start; always
  back up `/opt/stacks/home-assistant/matter` before upgrading.
- **Glances 5.x**: moved its REST API from `/api/4/` to `/api/5/`. Update any
  external API consumers accordingly.

## 🔒 Security Features

### Firewall Rules Applied
| Service | Port | Source | Purpose |
|---------|------|--------|---------|
| SSH | 2312 | Local only | Secure administration |
| HTTP | 80 | Internet | Reverse proxy entry |
| HTTPS | 443 | Internet | Secure web traffic |
| Samba | 137,138,139,445 | Local only | File sharing |
| Immich | 2283 | Local only | Photo & video management |
| Nginx Proxy Manager | 81 | Local only | Reverse proxy management |
| Uptime Kuma | 3001 | Local only | Monitoring dashboard |
| Glances | 61208 | Local only | System monitoring |
| Vaultwarden | 11011 | Local only | Password manager |
| Home Assistant | 8123 | Local only | Direct port; public access goes through HTTPS reverse proxy |
| Frigate | 8971 | Local only | NVR and doorbell recordings |
| qBittorrent WebUI | 8234 | Local only | Torrent client management |
| Snuglog | 8133 | Local only | Direct port; public access goes through HTTPS reverse proxy |
| WireGuard | Dynamic (UDP) | VPN server | VPN connection (outgoing) |
| DNS | 53/udp | Any | DNS resolution (outgoing) |

### Security Hardening
- ✅ Default user removal
- ✅ Key-based SSH authentication only
- ✅ Custom SSH port
- ✅ Fail2Ban intrusion prevention
- ✅ UFW firewall with deny-by-default
- ✅ Regular security updates
- ✅ Service isolation via Docker networks
- ✅ WireGuard VPN kill switch for torrent traffic (prevents leaks if VPN disconnects)

## 🔧 Maintenance & Troubleshooting

### Service Management
```bash
# Check service status
sudo systemctl status ssh fail2ban
docker ps

# Check logs
sudo journalctl -u ssh
sudo journalctl -u fail2ban
docker logs <container-name>

# Update a Docker service: see "Image Version Management"
ansible-playbook -i inventory.yml site.yml --tags <tag>

# System updates
sudo apt update && sudo apt upgrade -y
```

### Common Issues
```bash
# SSH connection issues
ssh -p 2312 -vvv home-pi@PI_IP

# Firewall status
sudo ufw status verbose

# Service connectivity
nmap -p 80,443,2312 PI_IP

# Disk space
df -h
```
