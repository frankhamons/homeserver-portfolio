# Frank Hamons — HomeServer Project

> **Live portfolio:** [frankhamons.github.io/homeserver-portfolio](https://frankhamons.github.io/homeserver-portfolio)

A self-hosted home server built from scratch on a repurposed consumer laptop — custom dashboard, a JARVIS-style AI command center (HANK 2.0) with an autonomous agent, photo/media library, document management, printer/scanner integration, network-wide DNS filtering, self-maintaining containers, and real security hardening. Every line of the dashboard was hand-written, no framework, no template.

---

## Hardware

| Component | Spec |
|-----------|------|
| Machine | ASUS Vivobook X1605ZA |
| CPU | Intel i7-1255U (10-core) |
| GPU | Intel Iris Xe (Quick Sync hardware transcoding) |
| RAM | 16GB DDR4 |
| System Drive | 512GB NVMe |
| Expansion Drive | 4TB Seagate (exFAT, udev automount) |
| OS | Ubuntu 24.04 Server |
| Remote Access | Tailscale VPN |

---

## What It Does

### 🏠 HANK Dashboard
Custom web dashboard (Node.js/Express backend, vanilla HTML/CSS/JS frontend) served over HTTPS via Tailscale certificate. Runs as a systemd service. Features:

- Live CPU/RAM/temperature monitoring with ring gauges
- Storage usage across all drives
- Real-time network activity graph
- Connected devices list (arp-scan with editable names)
- Services status panel
- Security monitor (live failed SSH attempt tracking from auth.log)
- Weather (Marysville, CA)
- Persistent music player bar

### 🎙️ HANK AI Assistant (original)
Voice + chat assistant powered by Groq's Llama 3.3 70B. Streams responses sentence-by-sentence for low latency. Voice synthesis via self-hosted Edge-TTS container (ChristopherNeural voice) with an indexed audio-slot queue guaranteeing in-order playback. Microphone input works on mobile browsers via Web Speech API over HTTPS. Model auto-switching (Llama 3.3 70B for conversation, Qwen3 32B for technical questions), Tavily web search, keyword-based long-term memory, and chat search across both Immich photo libraries.

### 🧠 HANK 2.0 — AI Command Center
A ground-up rebuild that runs alongside the original dashboard: an orb-centered HUD that works on desktop and phone, with a sandboxed **Hermes Agent** using **Gemini Flash-Lite** as its brain.
- **Hands-free voice** — "Hank" wake word, streamed Edge-TTS replies
- **Morning briefing** — Google Calendar, weather, and server health; skips items with nothing new
- **Due-date alerts** — calendar events trigger reminders when they come due
- **Telegram bot** — chat with HANK from anywhere
- **Scan-and-file Docs screen** — scan a page from the phone, HANK reads it locally (nothing leaves the server) and files it as a receipt, pay stub, W-2, important document, or general

### 🛟 Support Agent
A system-health agent that watches CPU temperature, RAM, disk, containers, and network/Tailscale connectivity, trying to catch problems before they happen. It asks how to handle new issues and learns which kinds it can fix on its own from an allow-list of safe actions; riskier fixes (like a network-interface reset) always ask first.

### 🔄 Self-Maintaining Containers
A daily check finds containers on stale images and sends one ntfy summary (deduplicated weekly). In chat, HANK lists what's out of date, waits for a yes, updates each container, checks that each one came back healthy, and reports when done. Immich stays on manual updates on purpose.

### 🛡️ Pi-hole (Network-Wide DNS)
Pi-hole v6 in its own Docker compose project. Port 53 freed by disabling systemd-resolved's stub listener; admin UI on 8081. Devices like the smart TV now resolve through it, so ad and telemetry domains are logged and blockable.

### 📸 Photos (Immich)
Immich v3 (clean reinstall with the VectorChord database migration) with separate libraries per family member — Frank and Janet each have their own admin account so collections stay independent, 5,500+ photos total, imported as external libraries with filename-only dates repaired. Auto-backup from phone camera rolls. Photos browsable directly in the dashboard.

### 📺 Movies & TV (Plex)
Plex Media Server in Docker with Intel Iris Xe Quick Sync hardware transcoding (verified via active session logs, not just settings). Accessible from anywhere including external sharing.

### 🎵 Music (Navidrome + Custom Player)
710-song library with a hand-built dashboard music player: shuffle/repeat, scrubbing, volume, genre filtering, sorted newest-first. Navidrome also available for external music apps.

### 📄 Documents
Full file manager for `/mnt/expansion/Documents`: breadcrumb navigation, thumbnail previews (images and PDF first-page via Ghostscript/ImageMagick), inline image preview modal, PDF opens in new tab, move (with navigable folder browser modal), delete, new folder creation.

### 🖨️ Print / Scan
Full integration with a WiFi network printer (originally an Epson WF-2950, since replaced with an HP):
- **Flatbed scanning** via SANE's eSCL backend with resolution (150/300/600 DPI) and color mode (Color/Grayscale/B&W) controls
- **Phone camera scanning** via native camera capture (full-resolution)
- **Direct printing** via CUPS, with Word→PDF auto-conversion
- **Live ink level monitoring** (Black/Cyan/Magenta/Yellow)
- Recent scans listed with View button

### 📁 Files
General file browser rooted at `/mnt/expansion` — covers all top-level folders (Music, Photos, Movies, TV Shows, Documents, SOFTWARE, etc.). Upload, move, delete, download, thumbnail previews for images and PDFs, new folder creation.

### 🔒 Security & Monitoring
- **UFW firewall** — default deny incoming; only necessary ports open, internal services scoped to LAN + Tailscale only
- **Fail2Ban** — sshd jail, 3 attempts → 24-hour ban, fires GeoIP lookup + ntfy push notification on every ban event
- **SSH key authentication** — ED25519 keys, password login disabled
- **Tailscale VPN** — dashboard and internal services not publicly exposed at all
- **ntfy alerts** — instant phone push notifications for CPU temperature tiers (85°C/90°C/95°C), RAM >90%, disk >90%, container downtime, and Fail2Ban bans
- **Security panel** — live failed SSH attempt tracking from auth.log
- **Pi-hole** — network-wide DNS sinkhole for ad/tracker domains
- **Approval-gated automation** — agents act alone only on allow-listed actions; updates and risky fixes need an explicit yes
- **Code audit** — fixed path traversal in file APIs, command injection in PDF thumbnailing, a broken confirm flow for container commands, and silent overwrites on file move
- **Boot ordering** — systemd `RequiresMountsFor` drop-in so Docker waits for the 4TB drive (verified with a reboot test)

---

## Tech Stack

| Category | Technology |
|----------|-----------|
| OS | Ubuntu 24.04 Server |
| Backend | Node.js + Express |
| Frontend | Vanilla HTML/CSS/JS (no framework) |
| Containers | Docker + docker-compose |
| Photos | Immich |
| Media | Plex (hardware transcoding via Intel Quick Sync) |
| Music | Navidrome |
| AI Assistant | Groq API (Llama 3.3 70B, Qwen3 32B) |
| AI Agent (HANK 2.0) | Hermes Agent + Gemini Flash-Lite |
| DNS Filtering | Pi-hole v6 |
| Remote Chat | Telegram Bot |
| Calendar | Google Calendar API |
| Voice Synthesis | Edge-TTS (self-hosted FastAPI container) |
| Remote Access | Tailscale |
| Firewall | UFW |
| Intrusion Detection | Fail2Ban |
| Push Alerts | ntfy (self-hosted) |
| Printing | CUPS + IPP |
| Scanning | SANE + eSCL |
| PDF Thumbnails | ImageMagick + Ghostscript |
| Network Scanner | arp-scan |
| Service Manager | systemd |

---

## Docker Services

| Service | Port | Purpose |
|---------|------|---------|
| immich-server | 2283 | Photo library |
| immich-machine-learning | — | AI features |
| immich-redis | — | Internal cache |
| immich-postgres | — | Database |
| navidrome | 4533 | Music streaming |
| plex | 32400 | Media streaming |
| stirling-pdf | 3004 | PDF tools |
| hank-voice | 5002 | Edge-TTS voice synthesis |
| ntfy | 8090 | Push notifications |
| filebrowser | 3003 | Web file manager (HTTPS) |
| pihole | 53 / 8081 | DNS filtering / admin UI |

---

## Disaster Recovery

Full versioned backup via tar.gz covering:
- `/opt/homeserver/` — all service configs, dashboard code (server.js, index.html, .env), docker-compose.yml
- `/etc/systemd/system/homeserver-dashboard.service`
- `/etc/sudoers.d/arp-scan`

**Restore:** `sudo tar -xzf homeserver-backup-*.tar.gz -C /` → `cd /opt/homeserver && docker compose up -d` → `sudo systemctl daemon-reload && sudo systemctl enable --now homeserver-dashboard`

---

## Project Notes

- Built after a critical data-loss incident (Python `UnicodeEncodeError` truncated `index.html` to zero bytes mid-write) — rebuilt from scratch and implemented the backup system as a direct result
- Dashboard frontend is hand-written vanilla JS/HTML/CSS — no React, no Vue, no build step
- Hardware transcoding verified live via Plex transcoder session logs, not just settings
- Fail2Ban was already installed; this project added the GeoIP + ntfy alert action on ban
- HANK 2.0 was built from scratch rather than patched onto HANK 1; only API keys and service settings carried over, so Plex, Immich, music, and documents kept running untouched during the switch

---

## Contact

**Frank Hamons** — Marysville, California  
✉ Hamons8@hotmail.com
