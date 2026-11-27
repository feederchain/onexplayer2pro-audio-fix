# ✅ How to Fix Internal Speakers on the OneXPlayer 2 Pro (7840U/8840U)

This guide walks you through enabling internal speaker audio on the **OneXPlayer 2 Pro**. By default, internal speakers may not work out of the box, but a script resolves the issue with a little setup.

> ⚠️ **Known issue:** The headphone jack does not work after following this guide to fix the internal speakers.

>⚠️  Note on `hda-verb` Use
>
>This fix uses `hda-verb` to send low-level audio commands. While widely used, it carries some risk of audio instability or hardware issues.  
>**Use at your own risk.**


---

## 📝 Step-by-Step Instructions

### 1. **Download the Script**

Open a terminal on your OneXPlayer and run these commands as your regular user, using `sudo` only where shown. This guide works with the username you chose during installation.

Run these commands to create a folder in your home directory (`$HOME`) and download the script:

```bash
mkdir -p "$HOME/oxp2p-audio-fix"
curl --fail --location \
  https://raw.githubusercontent.com/feederchain/onexplayer2pro-audio-fix/main/oxp2p-audio-fix.sh \
  --output "$HOME/oxp2p-audio-fix/oxp2p-audio-fix.sh"
```

This downloads the script without running it. If the download reports an error, resolve it before continuing.

>All credit for this script goes to fortime2024 from the [One-netbook official Discord](https://discord.com/channels/547366894995243029/1210923924439699516/1399685604932849726) and [here](https://github.com/ChimeraOS/chimeraos/issues/742#issuecomment-2250951477)

---

### 2. **Install ALSA Tools**

```bash
sudo rpm-ostree install alsa-tools
```
A reboot will be recommended after the install is complete.

---

### 3. **Make script executable**

```bash
chmod +x "$HOME/oxp2p-audio-fix/oxp2p-audio-fix.sh"
```

---

### 4. **Create a systemd Service**

First, display the full path to your downloaded script:

```bash
printf '%s\n' "$HOME/oxp2p-audio-fix/oxp2p-audio-fix.sh"
```

Copy the printed path, then open the service file:

```bash
sudo nano /etc/systemd/system/fix_audio.service
```

Paste the following contents, replacing `/home/YOUR_USERNAME/oxp2p-audio-fix/oxp2p-audio-fix.sh` with the full path printed above. Keep the surrounding quotes and the `-y` option. Use the printed path exactly, even if it starts with `/var/home/`.

The service runs as root, so do not use `$HOME`, `~`, or `%h` here to refer to your regular user's home folder.

```ini
[Unit]
Description=Fix audio on the OneXplayer 2 Pro
After=sound.target
Requires=sound.target

[Service]
Type=oneshot
ExecStart=/bin/bash -c '/home/YOUR_USERNAME/oxp2p-audio-fix/oxp2p-audio-fix.sh -y'
RemainAfterExit=true

[Install]
WantedBy=multi-user.target
```

Save the file with **Ctrl+O**, press **Enter**, then exit with **Ctrl+X**. Keep the script at the path used in `ExecStart` so the service can find it after a reboot.

--- 

### 5. **Enable and Start the Service**

```bash
sudo systemctl daemon-reload
sudo systemctl enable fix_audio.service
sudo systemctl start fix_audio.service
```

---

## 🎉 Done!
The internal speakers should be working at this point.  
After a reboot, they should continue to work. If you reinstall the OS or reset your system, just re-follow this guide.
