# TetherLink

<p align="center">
  <a href="https://tetherlink-team.github.io/TetherLink/"><img src="https://img.shields.io/badge/Website-Official%20Site-00FF66?style=flat-square&logo=googlechrome&logoColor=black" alt="Official Website" /></a>
  <img src="https://img.shields.io/badge/Platform-Windows%2010%2F11%20%7C%20Linux-blue?style=flat-square" alt="Platform" />
  <img src="https://img.shields.io/badge/Mobile-Android%208%2B%20(No%20Root)-brightgreen?style=flat-square" alt="Mobile" />
  <img src="https://img.shields.io/badge/Engine-v1.3.0-blueviolet?style=flat-square" alt="Version" />
  <img src="https://img.shields.io/badge/Status-Stable%20Release-orange?style=flat-square" alt="Status" />
</p>

A high-performance **System-wide USB tethering bridge** for **Windows 10/11, Linux CLI, and Android 8.0+ (no root required on Android)**. Engineered to bypass carrier hotspot caps and throttling **when TTL 65 changes or manual proxy setups fail** — with **no manual PC proxy configuration**, full UDP/TCP routing for **online games and large downloads**, and a **48-hour free trial**.

> **Platform & Official Distribution Notice**  
> **TetherLink (`tetherlink-team`)** supports **Windows 10/11, Linux CLI, and Android 8.0+ only**. There is currently **no iOS, macOS, Chromebook, or direct phone-to-phone version**.  
> Official downloads are distributed **exclusively via GitHub Releases and Gumroad**. This project is **not affiliated with any Google Play, App Store, or SOCKS5 proxy apps using a similar name**.

---

### ⚡ Quick Start
- 🌐 **[Official Website & Documentation](https://tetherlink-team.github.io/TetherLink/)** - Setup overview, guides & 48-hour free trial details
- 📖 **[Hotspot Bypass Guide](https://tetherlink-team.github.io/TetherLink/bypass-hotspot-limit-guide.html)** - Troubleshooting TTL 65 failures, separate APNs & carrier throttling
- 🚀 **[Download Latest Release (v1.3.0)](https://github.com/tetherlink-team/TetherLink/releases/latest)** - Standalone packages for Windows, Linux & Android *(keep native "USB Tethering" OFF)*

---

### 🎯 Why a System-Wide USB Bridge? (When TTL 65 or Manual Proxies Fail)

- **Works Beyond TTL 65**: Many carriers detect tethering via separate APNs, IPv6 leaks, or packet inspection (DPI), where changing PC TTL alone stops working. TetherLink routes traffic directly over USB Debugging without activating the phone's native hotspot interface.
- **No Manual PC Proxy Setup**: Unlike SOCKS5/HTTP proxy setups that require per-browser or per-app configuration, TetherLink creates a system-wide virtual network connection automatically.
- **Games & Large Downloads Supported**: Full UDP/TCP routing keeps standard desktop apps, online games, and sustained multi-stream downloads working over USB.
- **No Root on Android**: Only USB Debugging is required on the phone. Administrator/`sudo` privileges on the PC are used solely to configure the virtual network interface.

---

### 📊 Verified Real-World Benchmarks

https://github.com/user-attachments/assets/f5df4a79-ec05-4083-928a-0e9e0e1933b9

*(Demo clip recorded on v1.2.0)*

<p align="center">
  <img width="586" height="254" alt="att-usage-95gb" src="https://github.com/user-attachments/assets/78a62367-c5e9-40aa-95c1-3a87435f3f9f" />
</p>

- **Gigabit Line Speed & Low Latency**: Tested at **1,145.48 Mbps** download / **106.45 Mbps** upload with **26ms ping**.
- **Zero Hotspot Metering**: Verified with **94.76 GB** of continuous heavy traffic (**0.00 GB** hotspot deducted on carrier account).
- **Multi-Stream Load Stability**: Sustained **257.78 MB/s** simultaneous parallel transfers without connection drops or throttling.

---

### 🌐 Carrier Compatibility (Developer & Community Reports)

- **United States**
  - Developer / early test confirmations: **AT&T, T-Mobile, Verizon**
  - Community user reports (r/NoContract & field feedback): **Metro by T-Mobile, Visible, Mint Mobile**
- **France**: Bouygues Telecom
- **South Korea, India & Philippines**: Confirmed on major regional carriers
- **Rwanda**: Verified on local cellular network


---

### 🪟 Windows Setup (GUI)

> **Zero Complex Setup**: Standalone native client with built-in network driver and auto-routing. No root required on Android (Administrator permission is used solely for the virtual adapter).

1. Install `TetherLink_Mobile_v1.1.1.apk` on your phone and enable **USB Debugging** *(Keep system "USB Tethering" OFF)*.
2. Connect USB cable, allow the prompt, and tap **Start** in the mobile app.
3. Launch `TetherLink.exe` (or run installer) and click **Connect TetherLink Bridge**.
4. (Optional) In the desktop client, keep **"Keep Phone Screen Awake (Prevents Throttling)"** checked to prevent OS-level USB bus sleep.
5. (Optional) Enable **"Auto-Connect (When Mobile App is Active)"** for automatic reconnection after reboots or cable replugs, and minimize to the **System Tray** to monitor live speeds and session data.
---

### 🐧 Linux Setup (CLI)

> **Zero Prerequisites**: Fully standalone bridging engine bundled. No external packages required. No root required on Android (`sudo` on Linux is used solely to set up the virtual network interface).

1. Install `TetherLink_Mobile_v1.1.1.apk` on your phone and enable **USB Debugging** *(Keep system "USB Tethering" OFF)*.
2. Run installation:
```bash
chmod +x TetherLink_Installer.run
sudo ./TetherLink_Installer.run
```
3. Launch & manage TetherLink:
```bash
# Run the tunnel daemon
sudo tetherlink

# Auto-connect standby mode (auto-reconnects when phone is ready)
sudo tetherlink --auto

# Check trial or license status
sudo tetherlink --status

# Activate Lifetime Pro
sudo tetherlink --key YOUR_LICENSE_KEY
```
*(To uninstall: `sudo /opt/tetherlink/uninstall.sh`)*

---

### 💡 Troubleshooting & Device Tips

- **OnePlus / Oppo / Realme (OxygenOS / ColorOS):**
  If throughput fluctuates or drops to kb/s, OnePlus aggressively throttles background network sockets.
  - Go to `Settings` → `Battery` → `Battery Optimization` (or `App Battery Management`).
  - Find **TetherLink** and set it to **"Don't optimize"** (Allow background activity).

- **Carrier 5G Tower Stability (T-Mobile / Verizon):**
  If speeds fluctuate wildly in low-band 5G areas (n71/n5), temporarily switching the phone's network mode to **"LTE/4G only"** can lock in stable latency and prevent carrier tower hopping.
