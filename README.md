# NVIDIA Jetson Nano 4 GB: Post-Setup Checklist and Performance Guide

A practical, categorized setup and tuning checklist for the **NVIDIA Jetson Nano Developer Kit (4 GB RAM, `tegra210`)** running **JetPack 4.6.x / L4T R32.7.x** (tested on an Ubuntu 20.04 + ROS 2 Foxy setup while keeping the GNOME desktop GUI).

Many Jetson Nano installations ship with desktop bloat, Wi-Fi power saving, missing CUDA paths, and conservative kernel defaults that eat ~1.5 GB of the 4 GB RAM at idle and cause SSH lag or dropped ROS 2 packets. Applying the steps below on a test unit reduced boot RAM usage from **1,573 MiB used** (`2,207 MiB` available) to **868 MiB used** (**2,927 MiB available**, `0 MiB` swap used) without removing the desktop environment.

> **Safety note:** Back up any system config (`/etc/fstab`, `/etc/gdm3/custom.conf`, `~/.bashrc`) before editing, and verify changes before rebooting.

---

## Contents

1. [Finding the Jetson on Your Network and Connecting via SSH](#1-finding-the-jetson-on-your-network-and-connecting-via-ssh)
2. [Baseline System Health Check](#2-baseline-system-health-check)
3. [Freeing RAM While Keeping the Desktop GUI](#3-freeing-ram-while-keeping-the-desktop-gui)
4. [Power Mode, Max Clocks, and Fan Daemon Ordering](#4-power-mode-max-clocks-and-fan-daemon-ordering)
5. [Wi-Fi Stability (Disable Power Saving)](#5-wi-fi-stability-disable-power-saving)
6. [Desktop Auto-Login, Screen Lock, and File Permissions](#6-desktop-auto-login-screen-lock-and-file-permissions)
7. [MicroSD Wear Reduction and Kernel Network Buffers](#7-microsd-wear-reduction-and-kernel-network-buffers)
8. [CUDA Path, Package Hygiene, and ROS 2 Foxy Tuning](#8-cuda-path-package-hygiene-and-ros-2-foxy-tuning)
9. [Post-Reboot Verification Checklist](#9-post-reboot-verification-checklist)

> **Optional Companion Tool:** Need to route all system traffic (`apt`, `curl`, ROS 2 tools) through a SOCKS5/HTTP/Shadowsocks proxy with SSH bypass and background control? See the companion `socks-tun` tool (`socks-tun.sh`).

---

## 1. Finding the Jetson on Your Network and Connecting via SSH

JetPack does not use a single fixed default username on modern images; you choose the username during first-boot setup.

### On the Jetson (if a monitor or serial console is attached)

```bash
whoami        # Username
hostname      # Device hostname
hostname -I   # LAN IP address
```

### From your laptop (no monitor attached)

* **Router admin page:** Check **Connected Devices / DHCP Clients** on your router (often `http://192.168.0.1` or `192.168.1.1`) for the IP and hostname.
* **Scan for SSH on your subnet:**
  ```bash
  nmap -p 22 --open 192.168.0.0/24
  ```
* **mDNS discovery (`.local`):**
  ```bash
  sudo apt install avahi-utils
  avahi-browse -rpt _ssh._tcp
  ```

> If your laptop is connected to a VPN (WireGuard, OpenVPN, etc.) that routes all traffic or blocks LAN subnets, disconnect the VPN while discovering and connecting to the Jetson.

### Connect and set up SSH keys

```bash
ssh <username>@<jetson-ip>
ssh-copy-id <username>@<jetson-ip>   # Optional: passwordless login from your laptop
```

---

## 2. Baseline System Health Check

Run these read-only checks before changing anything to see where RAM, CPU, and storage are going:

```bash
jetson_release -v 2>/dev/null || cat /etc/nv_tegra_release
free -h && swapon --show
df -h -x tmpfs -x devtmpfs
systemctl --failed --no-pager
systemd-cgtop -n 1 -b -m | head -n 25
sudo dmesg -T --level=err,crit,alert,emerg | tail -n 25
```

**Notes on common Jetson Nano `dmesg` messages:**
* `imx219 8-0010: board setup failed` is normal if you only have one CSI camera plugged into CAM0 (`/dev/video0`, bus 7) and CAM1 (bus 8) is empty.
* `tegradc tegradc.1: dpd enable lookup fail:-19` is normal when only one display output is connected.
* Watch instead for `mmc` I/O errors, `under-voltage` warnings, or unexpected `oom` / `killed process` entries.

---

## 3. Freeing RAM While Keeping the Desktop GUI

On a 4 GB Jetson Nano, GNOME + background services easily consume over 1.5 GB at idle.

### Disable unused system services and timers

Check which of these you actually use before disabling them (`docker`, `snapd`, printing, cellular modems, Bluetooth, and background auto-updaters):

```bash
# Check if any Snap apps or Docker containers are actually in use first
snap list
sudo docker ps -a

# Disable unused services and background timers
sudo systemctl disable --now \
  docker.service docker.socket containerd.service \
  snapd.service snapd.socket snapd.seeded.service \
  cups.service cups.socket cups.path cups-browsed.service \
  ModemManager.service bluetooth.service kerneloops.service \
  rpcbind.service rpcbind.socket whoopsie.service \
  ubuntu-advantage.service ua-reboot-cmds.service \
  openvpn.service rsync.service \
  fwupd-refresh.timer apt-daily.timer apt-daily-upgrade.timer motd-news.timer

sudo systemctl stop fwupd.service packagekit.service colord.service
```

* You can still start Docker anytime on demand with `sudo systemctl start docker`.
* Run OS updates manually whenever convenient with `sudo apt update && sudo apt upgrade`.
* Keep `nvargus-daemon`, `fan-daemon`, `jtop`, `avahi-daemon`, `NetworkManager`, and `gpsd` (if using GPS/MAVROS).

### Disable heavy GUI autostart apps (per-user, reversible)

Instead of modifying `/etc/xdg/autostart`, copy unwanted `.desktop` entries into `~/.config/autostart/` and set `Hidden=true`. This stops background updaters, software centers, file indexers, and calendar daemons without breaking your desktop session:

```bash
mkdir -p ~/.config/autostart

for f in \
  blueman.desktop \
  gnome-software-service.desktop \
  update-notifier.desktop \
  org.gnome.Evolution-alarm-notify.desktop \
  snap-userd-autostart.desktop \
  org.gnome.DejaDup.Monitor.desktop \
  print-applet.desktop \
  org.gnome.SettingsDaemon.PrintNotifications.desktop \
  tracker-extract.desktop \
  tracker-miner-fs.desktop \
  zeitgeist-datahub.desktop \
  geoclue-demo-agent.desktop \
  ubuntu-report-on-upgrade.desktop \
  gnome-welcome-tour.desktop
do
  if [ -f "/etc/xdg/autostart/$f" ]; then
    cp "/etc/xdg/autostart/$f" "$HOME/.config/autostart/$f"
    if grep -q '^Hidden=' "$HOME/.config/autostart/$f"; then
      sed -i 's/^Hidden=.*/Hidden=true/' "$HOME/.config/autostart/$f"
    else
      echo "Hidden=true" >> "$HOME/.config/autostart/$f"
    fi
  fi
done
```

To restore any item later, delete its file from `~/.config/autostart/`.

### Turn off GNOME animations

Disabling desktop window animations reduces GPU compositing overhead and makes the UI feel snappier:

```bash
gsettings set org.gnome.desktop.interface enable-animations false
```

*(Optional alternative: if you run headless over SSH and do not need a monitor, switching to `sudo systemctl set-default multi-user.target` frees the remaining GNOME Shell and Xorg RAM; start the GUI anytime with `sudo systemctl start gdm`.)*

---

## 4. Power Mode, Max Clocks, and Fan Daemon Ordering

### Lock `MAXN` and maximum clocks on boot

Check current clocks and power mode:

```bash
sudo nvpmodel -q
sudo jetson_clocks --show
```

To enforce `MAXN` (mode `0`) and max clocks (`1.479 GHz` CPU, `921.6 MHz` GPU, `1.6 GHz` EMC) at boot, `/etc/rc.local` typically runs:

```bash
#!/bin/bash
sleep 10
nvpmodel -m 0
jetson_clocks
exit 0
```

> **Power supply warning:** Running `MAXN` with locked clocks alongside cameras and USB peripherals requires a **5V 4A DC barrel-jack power supply** (with the J48 jumper installed), not a 5V 2A micro-USB charger, to prevent brownouts under load.

### Fix `fan-daemon.service` early-boot GPU race

If you use a custom `fan-daemon` that invokes `jetson_clocks` on startup, starting before NVIDIA's GPU initialization finishes logs:

`Error: Failed to max GPU frequency!`

Create a systemd drop-in so `fan-daemon` waits for `nv.service` and `nvpmodel.service`:

```bash
sudo mkdir -p /etc/systemd/system/fan-daemon.service.d
sudo tee /etc/systemd/system/fan-daemon.service.d/override.conf >/dev/null <<'EOF'
[Unit]
After=nv.service nvpmodel.service
Wants=nvpmodel.service
EOF

sudo systemctl daemon-reload
systemd-analyze verify fan-daemon.service
```

---

## 5. Wi-Fi Stability (Disable Power Saving)

On Jetson Nano with USB Wi-Fi adapters (such as Realtek `0bda:c811`), NetworkManager often enables Wi-Fi power saving (`wifi.powersave = 3`), causing SSH freezes, high latency jitter, and dropped packets.

### Pitfall: NetworkManager `conf.d` alphabetical order

Ubuntu ships `/etc/NetworkManager/conf.d/default-wifi-powersave-on.conf` (`wifi.powersave = 3`). Because `d` comes **after** `9` in ASCII sorting, a file named `99-wifi-powersave-off.conf` gets overridden by `default-wifi-powersave-on.conf` on reboot. Name your override `zz-wifi-powersave-off.conf`:

```bash
sudo tee /etc/NetworkManager/conf.d/zz-wifi-powersave-off.conf >/dev/null <<'EOF'
[connection]
wifi.powersave = 2
EOF

# Apply immediately without restarting NetworkManager over SSH
sudo iw dev wlan0 set power_save off

# Verify both runtime state and parsed NetworkManager config
iw dev wlan0 get power_save
NetworkManager --print-config | grep -i powersave
```

*(For heavy ROS 2 camera/point-cloud streaming, wired Gigabit Ethernet on `eth0` will still outperform Wi-Fi on latency and reliability.)*

---

## 6. Desktop Auto-Login, Screen Lock, and File Permissions

### Enable GDM3 auto-login and disable idle screen lock

If your Jetson is an embedded/robotics device on a trusted local network and you want it to boot straight into the desktop without a password prompt:

1. Back up `/etc/gdm3/custom.conf` and enable automatic login under `[daemon]`:
   ```bash
   sudo cp /etc/gdm3/custom.conf /etc/gdm3/custom.conf.bak
   ```
   Edit `/etc/gdm3/custom.conf`:
   ```ini
   [daemon]
   WaylandEnable=false
   AutomaticLoginEnable = true
   AutomaticLogin = <username>
   ```
2. Disable the 5-minute idle screen lock (while keeping auto-suspend off so SSH never drops):
   ```bash
   gsettings set org.gnome.desktop.screensaver lock-enabled false
   gsettings set org.gnome.desktop.screensaver ubuntu-lock-on-suspend false
   gsettings get org.gnome.settings-daemon.plugins.power sleep-inactive-ac-timeout  # Should be 0
   ```

### Fix "must use `sudo` for everything" in your home folder

Running GUI apps or scripts with `sudo` inside `/home/<username>` (for example, `sudo nautilus` or `sudo` commands writing to `~/Desktop` or `~/.dbus`) flips ownership of files and `~/.dbus` to `root:root`, blocking normal desktop and terminal actions.

Check and restore ownership:

```bash
# Find any root-owned files inside your home directory
sudo find "$HOME" -xdev ! -user "$USER" -ls

# Restore ownership on affected files/folders
sudo chown -R "$USER:$USER" "$HOME/.dbus" "$HOME/Desktop/ws"
```

Also check `/media/$USER/` for stale empty `root`-owned mount directories left behind by interrupted mounts (`sudo rmdir /media/$USER/<stale-empty-dir>`).

> **Ubuntu 20.04 GUI quirk:** The built-in `desktop-icons@csoriano` GNOME extension on Ubuntu 20.04 does not support dragging files from a file manager window directly onto the desktop wallpaper. Open **Files**, select **Desktop** in the left sidebar, and paste or drag into that folder window instead.

---

## 7. MicroSD Wear Reduction and Kernel Network Buffers

### Mount `/` with `noatime`

By default, `/etc/fstab` mounts `/` with `defaults` (`relatime`). Adding `noatime` eliminates extra access-time metadata writes to the microSD card on every read:

1. Back up `/etc/fstab` first:
   ```bash
   sudo cp /etc/fstab /etc/fstab.bak
   ```
2. Change `defaults` to `defaults,noatime` on the `/` (`ext4`) line in `/etc/fstab`:
   ```text
   /dev/root            /                     ext4           defaults,noatime                             0 1
   ```
3. Verify syntax before rebooting and remount live:
   ```bash
   sudo findmnt --verify
   sudo mount -o remount /
   mount | grep ' / '
   ```

### Tune UDP receive buffers and filesystem cache pressure

Default Linux UDP buffers (`net.core.rmem_max = 212992` bytes) are too small for high-bandwidth ROS 2 / DDS camera streams, and `vm.vfs_cache_pressure = 100` drops directory/inode cache aggressively.

```bash
sudo tee /etc/sysctl.d/99-jetson-perf.conf >/dev/null <<'EOF'
# Increase UDP receive buffer for ROS 2 / DDS camera and sensor streams
net.core.rmem_max = 8388608
net.core.rmem_default = 2097152

# Keep directory/inode metadata cached longer to reduce microSD reads
vm.vfs_cache_pressure = 50
EOF

sudo sysctl -p /etc/sysctl.d/99-jetson-perf.conf
```

*(Swap note: Keeping `zram` at higher priority alongside a disk `/swapfile` as overflow fallback prevents OOM crashes during `colcon build` on 4 GB RAM.)*

---

## 8. CUDA Path, Package Hygiene, and ROS 2 Foxy Tuning

### Add CUDA 10.2 to `PATH`

CUDA is installed at `/usr/local/cuda`, but `/usr/local/cuda/bin` is often missing from `PATH`. Back up `~/.bashrc` and add:

```bash
cp ~/.bashrc ~/.bashrc.bak

cat <<'EOF' >> ~/.bashrc
if [ -d /usr/local/cuda/bin ] && [[ ":$PATH:" != *":/usr/local/cuda/bin:"* ]]; then
  export PATH="/usr/local/cuda/bin:$PATH"
fi
EOF
```

### Switch ROS 2 Foxy middleware to CycloneDDS

On Jetson Nano + ROS 2 Foxy, `rmw_cyclonedds_cpp` generally uses less CPU/memory and handles Wi-Fi discovery better than the default `rmw_fastrtps_cpp`:

```bash
sudo apt update
sudo apt install -y ros-foxy-rmw-cyclonedds-cpp

echo 'export RMW_IMPLEMENTATION=rmw_cyclonedds_cpp' >> ~/.bashrc
```

Verify in a fresh shell:

```bash
ros2 doctor --report | grep -A 3 -i "RMW MIDDLEWARE"
```

*(Note: If you have multiple active interfaces such as `wlan0` and a VPN `tun0`, CycloneDDS may warn that it selected an interface arbitrarily. Pin `wlan0` or `eth0` via `CYCLONEDDS_URI` if discovery picks the wrong interface.)*

### Package, Python, and timezone hygiene (especially after an 18.04 to 20.04 upgrade)

* **Verify package consistency:**
  ```bash
  sudo dpkg --audit
  sudo apt-get check
  pip3 check
  ```
* **Install missing Python dependencies** if `pip3 check` flags `rospkg` or `testresources`:
  ```bash
  sudo apt install -y python3-rospkg python3-testresources
  ```
* **Purge leftover removed (`rc`) package configs** (verify the list first):
  ```bash
  dpkg -l | awk '$1 == "rc" {print $2, $3}'
  # If safe to clean:
  sudo dpkg --purge $(dpkg -l | awk '$1 == "rc" {print $2}')
  ```
* **Set your local timezone:**
  ```bash
  sudo timedatectl set-timezone <Region/City>
  ```
* **OpenCV + CUDA caution on Ubuntu 20.04 + ROS 2 Foxy:** Upgrading a JetPack 4.6 system to Ubuntu 20.04 installs Ubuntu's CPU-only `OpenCV 4.2.0` (`cv2.cuda.getCudaEnabledDeviceCount() == 0`). Do **not** blindly overwrite system `libopencv4.2` if you use ROS 2 `cv_bridge`, or ROS packages linked against it may break. Build OpenCV with CUDA in an isolated prefix or virtual environment only if your workload requires `cv2.cuda.*`.

---

## 9. Post-Reboot Verification Checklist

After rebooting (`sudo reboot`), confirm everything stuck cleanly:

```bash
# 1. Boot time and failed services (should be 0 failed)
systemd-analyze
systemctl --failed --no-pager

# 2. RAM usage and auto-login session
free -m
who

# 3. Clocks and fan daemon
journalctl -u fan-daemon -b --no-pager
sudo jetson_clocks --show | head -n 10

# 4. Wi-Fi power saving off
iw dev wlan0 get power_save

# 5. Mount options, sysctl, CUDA, and ROS 2 middleware
mount | grep ' / '
sysctl net.core.rmem_max net.core.rmem_default vm.vfs_cache_pressure
which nvcc && nvcc --version | tail -n 2
echo "$RMW_IMPLEMENTATION"
```
