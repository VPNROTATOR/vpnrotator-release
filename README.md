 🌐 **Official Website & Full Documentation (9 Languages):** https://vpnrotator.github.io/vpnrotator-release/

> [!NOTE]
> 
>
> **Upcoming Feature Preview:** Version 40 – Pre-release phase: ⛓️ MULTI-HOP DOUBLE VPN ⛓️
>
> <img width="396" height="41" alt="Képernyőkép 2027-01-02 150708" src="https://github.com/user-attachments/assets/7456facc-24aa-4d2a-8573-c3fffb828e40" />
> <img width="365" height="118" alt="hud_en" src="https://github.com/user-attachments/assets/14133e3f-dcc7-4258-aac5-3f146991d22d" />
> <img width="820" height="146" alt="log_v40" src="https://github.com/user-attachments/assets/166ef6a6-0eec-4896-b47b-1cc914473c4b" />

> [!IMPORTANT]
> 🛠️ **Next Milestone:** `v40.5 – v41 – Testing phase`









# Bassiana VPN Rotator

**Automated, lightweight Windows system tray utility for continuous privacy and dynamic IP management over WireGuard tunnels — complete with Cloudflare WARP fallback.**

[![Download Latest Release](https://img.shields.io/badge/Download-Latest%20Release%20(v39.0)-brightgreen?style=for-the-badge&logo=windows)](../../releases/latest)
[![Buy Lifetime License](buy_button.png)](https://kotya6.gumroad.com/l/dacvu)
[![Total Downloads](https://img.shields.io/github/downloads/VPNROTATOR/vpnrotator-release/total?style=for-the-badge&color=blue)](../../releases)
[![User Guide](https://img.shields.io/badge/Read-User%20Guide%20%26%20Help-orange?style=for-the-badge&logo=bookstack)](https://vpnrotator.github.io/vpnrotator-release/readmeEN-US.html)


### What's New in v39.0.0.0

### 🔌 PORT FORWARDING - P2P / FILE SHARING (MAXIMUM SPEED & SECURITY):

The application features built-in NAT-PMP Port Forwarding support, which automatically opens and keeps the external port alive every 45 seconds through the VPN tunnel. With an open port (active mode), P2P clients can accept incoming connections, making legitimate file sharing and data transfers significantly faster and more reliable.

* **VPN Requirement:** Works with any WireGuard VPN provider that supports standard NAT-PMP port forwarding (e.g., Proton VPN Plus P2P servers). *(Note: Most free VPN servers block P2P traffic.)*
* **Automatic qBittorrent Sync:** Enable **Port Forwarding - Torrent** in the tray menu (default port: `8080`). In qBittorrent, go to `Tools → Options → Web UI`, enable the Web User Interface, and check **"Bypass authentication for clients on localhost"**. Your listening port will now update automatically on every server switch!
* **Other P2P / File-Sharing Clients (Transmission, Deluge, etc.):** Click the **Active Port** item in the tray menu — the program copies the port number to the clipboard so you can paste it into your client.
* **Zero IP-Leak Pro Tip:** In qBittorrent, go to `Options → Advanced → Network interface` and bind it to the WireGuard adapter so no traffic can ever leak during server rotation.


<img width="416" height="258" alt="Képernyőkép 2026-12-26 103838" src="https://github.com/user-attachments/assets/81e85f7c-edb0-4040-89fc-bcb234e31124" />

### 🎥 Video Walkthrough

👉 **[Watch Full 7-Minute Demo Video on YouTube](https://www.youtube.com/watch?v=rvjGzi-8P5g)**


<img width="190" height="152" alt="softpedia_100_clean" src="https://github.com/user-attachments/assets/38be5f2c-a7d6-4c7c-b337-c9f6401ac307" />


🛡️ **[Read Official Softpedia Review (4.5/5 ⭐ Editor · 4.9/5 ⭐ User Rating, 38 votes)](https://www.softpedia.com/get/Internet/Secure-Browsing-VPN/Bassiana-VPN-Rotator.shtml)**




### What's New in v38.5.0.0

* **Built-in Email Notifications:** Added support for sending email alerts via all major email providers (including AOL, Mac/iCloud, Comcast, Gmail, Outlook, and custom SMTP servers).
* **Self-Healing Process Watchdog:** If the main rotation executable is terminated (via Task Manager or due to a system error), the Watchdog automatically restarts it within **5 seconds**. Stopping the Watchdog manually is protected and requires **Administrator privileges**.
* **Connection & Tunnel Health Monitoring:** The Watchdog continuously monitors server connectivity. If a connection drops, the WireGuard tunnel freezes, or internet access is lost, it detects the issue within **1 minute**, automatically flushes/cleans the stuck tunnel, and switches to the next available server.

> [!NOTE]
> 17.12.2026
> ### 📖 Multilingual HTML Help & User Guide (9 Languages)
> The installer now includes the complete offline HTML documentation. You can switch between all 9 languages directly from the header menu inside the help file:
> 
> * 🇺🇸 **English**                            
> * 🇪🇸 **Spanish**  
> * 🇭🇺 **Hungarian** 
> * 🇵🇹 **Portuguese** 
> * 🇹🇷 **Turkish** 
> * 🇷🇺 **Russian** 
> * 🇩🇪 **German** 
> * 🇵🇱 **Polish** 
> * 🇨🇿 **Czech** 

### Live Log Example: Smart Traffic Guard & Self-Healing Watchdog in Action

The log snippet below demonstrates how **Bassiana VPN Rotator** protects active downloads and automatically recovers from dead VPN tunnels without user intervention:


```text
[2026-12-13 17:41:23] [TRAFFIC GUARD] High bandwidth usage detected (4988 KB/s > 500 KB/s), server switch postponed...
[2026-12-13 17:41:36] [TRAFFIC GUARD] Traffic dropped below threshold, resuming server rotation...
[2026-12-13 17:41:39] Connecting new tunnel: NL-Server-01
[2026-12-13 17:41:43] Switch successful: NL-Server-01 | Successful: 8, Failed: 0
[2026-12-13 17:51:49] Connecting new tunnel: NL-Server-02
[2026-12-13 17:51:53] Switch successful: NL-Server-02 | Successful: 9, Failed: 0
[2026-12-13 18:01:59] Connecting new tunnel: NO-Server-01
[2026-12-13 18:02:03] Switch successful: NO-Server-01 | Successful: 10, Failed: 0
[2026-12-13 18:02:30] WATCHDOG: No outbound internet access via the VPN tunnel -> Immediate server switch.
[2026-12-13 18:02:36] Connecting new tunnel: NL-Server-03
[2026-12-13 18:02:41] Switch successful: NL-Server-03 | Successful: 11, Failed: 0
[2026-12-13 18:12:47] Connecting new tunnel: NO-Server-02
[2026-12-13 18:12:51] Switch successful: NO-Server-02 | Successful: 12, Failed: 0
```

**What happened here?**
1. **Traffic Guard (`17:41:23`):** Detected a ~5 MB/s transfer and waited 13 seconds until it finished so your download wouldn't break.
2. **Watchdog Recovery (`18:02:30`):** Although `NO-Server-01` established a WireGuard handshake, it had no outbound internet access. Within **27 seconds**, the Watchdog detected the dead tunnel, flushed it, and switched to `NL-Server-03` with zero failed rotations (`Failed: 0`).



<img width="376" height="456" alt="Email Alert Settings AOL" src="email_alert_settings_aol.png" />
<h3><strong>It even works with 30-year-old SMTP providers ! It automatically fills in the settings for known SMTP providers.</strong></h3>
Older or traditional email providers also work directly with your regular email address and login password (no App Password required if your provider supports standard SMTP authentication).


## Overview

**Bassiana VPN Rotator** runs quietly in your Windows system tray and automatically rotates your WireGuard VPN connections at customizable intervals. Whether you use **Free** VPN configs, **Pro/Paid** subscriptions, or your own **self-hosted VPS**, it keeps your IP address fresh without interrupting active downloads or sensitive sessions.

### 🎥 Video Walkthrough

👉 **[Watch Full 7-Minute Demo Video on YouTube](https://www.youtube.com/watch?v=rvjGzi-8P5g)**


<img width="190" height="152" alt="softpedia_100_clean" src="https://github.com/user-attachments/assets/38be5f2c-a7d6-4c7c-b337-c9f6401ac307" />


🛡️ **[Read Official Softpedia Review (4.5/5 ⭐ Editor · 4.9/5 ⭐ User Rating, 38 votes)](https://www.softpedia.com/get/Internet/Secure-Browsing-VPN/Bassiana-VPN-Rotator.shtml)**

---



## Key Features

* **Universal WireGuard Compatibility:** Works with standard `.conf` files from **any VPN provider** (Free tiers, Pro subscriptions, or custom VPS servers).
* **Automated IP Rotation:** Cycles through your WireGuard configurations (`C:\VPN`) on a custom schedule.
* **Cloudflare WARP Fallback:** Seamlessly switches to WARP whenever WireGuard is turned off or unavailable, ensuring zero-gap protection.
* **Smart Traffic-Aware Switching (Traffic Limit):** Monitors real-time bandwidth (`KB/s`) and pauses server rotation during active downloads, streaming, or heavy transfers (adjustable from `250 KB/s` to `2.5 MB/s+`).
* **Banking Mode (Timed Rotation Pause):** Locks your current IP address for **15 min, 30 min, 60 min, or 2 hours** so online banking, payments, and logins are never interrupted mid-session.
* **Country Filtering & Favorites:** Restrict automatic rotation to specific countries (e.g., CH, NL, NO, PL, US, JP) or pick any server manually with one click.
* **Leak Check & Alerts:** One-click IP/DNS/WebRTC leak check shortcut (via ipleak.net), live system tray status indicator with countdown timer, detailed logs, and optional SMTP Email Alerts..

* **Dark Mode & 15 Languages:** Full Dark Mode interface localized into **15 languages** (English, Hungarian, German, Spanish, Russian, French, Italian, Polish, Romanian, Portuguese, Turkish, Czech, Slovak, Croatian, and Serbian).

---

## Quick Start

1. **[Download the latest installer](../../releases/latest)** from the **Releases** page.
2. Place your WireGuard `.conf` files into `C:\VPN` (or click **Open Config Folder** directly from the app menu).
3. Launch **Bassiana VPN Rotator** from the Windows system tray and configure your preferred rotation interval.

---

## Licensing

* **10-Day Free Trial:** Try all features with no restrictions for 10 days.
* **HWID-Bound Activation:** After the trial period, a license key is required (**[Buy Lifetime License on Official Store](https://kotya6.gumroad.com/l/dacvu)** or via the *About & Registration* window). Each license key is bound to a single PC's unique Hardware ID (**HWID**).
* **Hardware Change / Reinstall:** We understand that PC upgrades and occasional Windows reinstalls happen—free replacement keys are happily provided upon sharing your original order ID and new HWID *(within reasonable limits; frequent or recurring monthly resets cannot be covered)*.

**[Click here to buy](https://kotya6.gumroad.com/l/dacvu)**




---
## Screenshots

<img width="1600" height="1100" alt="Brassiana_VPN_Rotator_System_Final" src="https://github.com/user-attachments/assets/80c0b753-e8d1-4f7f-bcb6-7ce1d9c2c0ba" />
<img width="667" height="841" alt="Képernyőkép 2026-12-03 100409" src="https://github.com/user-attachments/assets/50898c84-983a-4b8a-88a5-153e665a06fb" />
<img width="618" height="467" alt="Képernyőkép 2026-12-03 100426" src="https://github.com/user-attachments/assets/78a9f22b-9dd6-45a1-a329-2e013508727e" />
<img width="355" height="185" alt="Képernyőkép 2026-12-03 100527" src="https://github.com/user-attachments/assets/d08ada06-b7db-4c8c-b347-a0ac40b35353" />
<img width="647" height="792" alt="Képernyőkép 2026-12-03 100548" src="https://github.com/user-attachments/assets/d104ea63-867a-4d03-afdf-a670aa419035" />
<img width="617" height="210" alt="Képernyőkép 2026-12-03 100617" src="https://github.com/user-attachments/assets/74f46926-bce2-4289-95fd-c1a4cbec2498" />
<img width="717" height="302" alt="Képernyőkép 2026-12-03 100643" src="https://github.com/user-attachments/assets/d7e6b995-b796-41d2-821e-aa5a85f1b1fd" />
<img width="392" height="260" alt="Képernyőkép 2026-12-03 100708" src="https://github.com/user-attachments/assets/3a65fbe4-6f0e-485c-8079-e065a0b00fa8" />
<img width="438" height="252" alt="Képernyőkép 2026-12-03 100808" src="https://github.com/user-attachments/assets/edef68c5-36e4-4df1-995e-105e92566fac" />
<img width="727" height="166" alt="Képernyőkép 2026-12-03 100830" src="https://github.com/user-attachments/assets/18b07553-49e3-4fc5-b969-eb19a2956651" />
<img width="376" height="456" alt="Email Alert Settings AOL" src="email_alert_settings_aol.png" />



