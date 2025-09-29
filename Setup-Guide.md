# Raspberry Pi SSH Setup Guide

## Connection Details

- **Hostname**: `pi.local`
- **Username**: `karim`
- **OS**: Debian GNU/Linux (Raspberry Pi OS)
- **WiFi Network**: INFINITUM5DB4

## SSH Connection Command

```bash
ssh karim@pi.local
```

## Disconnecting from SSH

To stop the SSH connection and return to your local terminal:

```bash
exit
```

**Alternative methods:**
- `Ctrl + D` - Quick exit
- `~.` - Force disconnect (if session is frozen)
- `Ctrl + C` then `exit` - Interrupt command then exit

## Troubleshooting

If you encounter host key verification issues, remove the old key:

```bash
ssh-keygen -R pi.local
```

Then reconnect with:

```bash
ssh -o StrictHostKeyChecking=no karim@pi.local
```

## Hardware Information

- **Model**: Raspberry Pi 5 Model B Rev 1.0
- **Revision**: d04170
- **Architecture**: aarch64 (64-bit ARM)
- **Memory**: 8GB RAM (7.9GB available)
- **Storage**: 256GB SD Card (228GB usable)
- **Temperature**: ~41.7°C (normal operating temperature)

## Network Configuration

- **WiFi Interface**: wlan0 (d8:3a:dd:a5:1d:15)
- **IP Address**: 192.168.1.152/24
- **IPv6**: 2806:105e:f:9894:fcac:34a3:2602:619/64
- **Ethernet**: eth0 (d8:3a:dd:a5:1d:14) - Not connected
- **WiFi Network**: INFINITUM5DB4

## System Information

- **OS**: Debian GNU/Linux 12 (bookworm)
- **Kernel**: Linux 6.12.25+rpt-rpi-2712
- **Disk Usage**: 4.9GB used / 212GB available (3% full)
- **Swap**: 512MB (unused)
- **Last Connection**: September 28, 2025

## Active Services

- SSH server (OpenBSD) - Running and enabled
- Bluetooth service
- Avahi mDNS/DNS-SD Stack
- CUPS printing system  
- Cron daemon
- D-Bus System Message Bus
- Sound card services (ALSA)

## Development Tools Installed

- **Git**: Version 2.39.5-0+deb12u2
- **Python**: Available (check with `python3 --version`)
- **System Tools**: Various utilities and libraries

## Security Notes

- SSH is enabled and running on default port 22
- User `karim` has sudo privileges
- Host key fingerprint: SHA256:LPmDLgiyauSHnej8cCVqZWRzoLlO8YCiRbzWn1zMRUE

---

# iPad Pro + Raspberry Pi 5 Development Setup Progress

## Project Goal

Configure Raspberry Pi 5 to work seamlessly with iPad Pro via USB-C Thunderbolt 4 and USB0 Ethernet, utilizing:
- Blink Shell for SSH connections
- RealVNC Viewer for remote desktop access  
- Code-Server for portable development environment
- USB0 Ethernet for latency-free connection with static IP anywhere

## Setup Progress Tracker

### ✅ **Phase 1: Initial OS Setup & Updates** (COMPLETED)

**What was completed:**
1. **Raspberry Pi OS Installation**
   - Downloaded Raspberry Pi Imager from https://www.raspberrypi.com/software/
   - Selected Raspberry Pi 5 as target device
   - Installed "Raspberry Pi OS Full (64-bit)" for VNC compatibility
   - Pre-configured via "Edit Settings":
     - Hostname: `pi`
     - Username: `karim` with password
     - WiFi settings: INFINITUM5DB4
     - SSH enabled

2. **System Updates**
   ```bash
   sudo apt update
   sudo apt full-upgrade
   ```

3. **Initial SSH Connection Established**
   - Successfully connected via WiFi using `ssh karim@pi.local`
   - Verified system specifications and network configuration

**Current Status:** ✅ Base system ready, SSH working, connected via WiFi

### ✅ **Phase 2: Dependencies Installation** (COMPLETED)

**Completed:**
- Installed dnsmasq for DHCP services
- System ready for USB Ethernet configuration

### ✅ **Phase 3: USB Ethernet Configuration** (COMPLETED)

**Completed Configuration:**
- Boot files modified (config.txt & cmdline.txt)
- USB0 network interface configured (`10.55.0.1`)
- DHCP services configured
- System rebooted and applied

### ✅ **Phase 4: Connectivity Setup** (COMPLETED)

**SSH Access:**
- ✅ **Mac SSH**: `ssh karim@pi.local` - Working
- ✅ **iPad SSH via Blink**: Working after SSH config fix
  - Fixed `/etc/ssh/sshd_config`: `PasswordAuthentication yes`
  - Restarted SSH service
- ✅ **USB Ethernet + RealVNC**: Working (direct terminal + desktop access)

**System Updates:**
- ✅ Package management confirmed working:
  ```bash
  sudo apt update
  sudo apt full-upgrade -y
  ```

### ✅ **Phase 5: Code-Server Installation** (MOSTLY COMPLETED)

**Installation:**
- ✅ **Code-server installed**: Version 4.104.2
  ```bash
  curl -fsSL https://code-server.dev/install.sh | sh
  ```
- ✅ **Service configured**:
  ```bash
  sudo systemctl start code-server@karim
  sudo systemctl enable code-server@karim
  ```
- ✅ **Config file located**: `/home/karim/.config/code-server/config.yaml`

**🔄 Current Issue:**
- Code-server web interface not accessible via `http://<PI_IP>:8080`

**Troubleshooting Steps Needed:**
1. Check code-server service status
2. Verify port 8080 binding and firewall
3. Check config.yaml settings
4. Test local access first

### ⏳ **Phase 3: USB Ethernet Configuration** (PENDING)

**Planned:**  
- Configure USB0 Ethernet interface
- Set up static IP addressing
- Enable USB gadget mode

### ⏳ **Phase 4: VNC Setup** (PENDING)

**Planned:**
- Install and configure VNC server
- Optimize for iPad Pro display
- Set up secure VNC access

### ⏳ **Phase 5: Code-Server Installation** (PENDING)

**Planned:**
- Install Code-Server for web-based VS Code
- Configure for remote development
- Add extensions and languages

### ⏳ **Phase 6: iPad Pro Integration** (PENDING)

**Planned:**
- Test USB-C Thunderbolt 4 connection
- Configure Blink Shell settings
- Test RealVNC Viewer connectivity
- Optimize for mobile development workflow
