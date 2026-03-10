# Kiosk Setup Guide

This guide explains how to set up Ubuntu kiosks that run local executables from `~/Téléchargements`, open them in `xterm`, and launch Google Chrome in kiosk mode.

## Before you start

You **must know the exact folder names and executable names** for the kiosk you are configuring.

Each executable is expected to be inside its own folder under:

```bash
/home/kiosk/Téléchargements/
```

Examples:

* `RfidParking/RfidParking`
* `CameraStream/CameraStream`
* `WeightStreamEntry/WeightStreamEntry`
* `ExitWeighBridge/WeightStreamExit`

If the folder name or executable name is wrong, the kiosk will fail to start that program.

## Supported executable types

The kiosks in this project use these executable categories:

* RFID
* Automate
* Weightbridge
* Camera
* Printer
* Chrome kiosk browser

## Common setup steps

### 1) Install required packages

Install `xterm` and `wget`:

```bash
sudo apt update
sudo apt install -y xterm wget
```

### 2) Install Google Chrome

If Chrome is not already installed:

```bash
cd /tmp
wget -O google-chrome.deb https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb
sudo apt install -y ./google-chrome.deb
```

Verify:

```bash
google-chrome --version
```

### 3) Create `startup.sh`

Create the file:

```bash
nano /home/kiosk/Téléchargements/startup.sh
```

Paste the kiosk-specific content from the sections below.

### 4) Fix line endings and permissions

If the file was copied from Windows, convert it:

```bash
sed -i 's/\r$//' /home/kiosk/Téléchargements/startup.sh
chmod +x /home/kiosk/Téléchargements/startup.sh
```

### 5) Create the autostart entry

```bash
mkdir -p /home/kiosk/.config/autostart
nano /home/kiosk/.config/autostart/kiosk.desktop
```

Use this content:

```ini
[Desktop Entry]
Type=Application
Name=Kiosk Startup
Exec=/bin/bash /home/kiosk/Téléchargements/startup.sh
X-GNOME-Autostart-enabled=true
Terminal=false
```

### 6) Test manually before rebooting

```bash
bash /home/kiosk/Téléchargements/startup.sh
```

If it works, reboot:

```bash
sudo reboot
```

## Shared Chrome block

Use this Chrome block in kiosk scripts:

```bash
pkill -f chrome >/dev/null 2>&1
sleep 2

google-chrome \
  --no-first-run \
  --no-default-browser-check \
  --disable-gpu \
  --disable-software-rasterizer \
  --kiosk \
  --password-store=basic \
  --user-data-dir=/home/kiosk/.chrome-kiosk \
  "https://app-emea-we-dssprod-mycimar-flow-001.azurewebsites.net/login" &
```

---

# Kiosk configurations

## 1) Parking kiosk

### Executables

* Camera: `CameraStream/CameraStream`
* RFID: `RfidParking/RfidParking`

### `startup.sh`

```bash
#!/bin/bash

sleep 10

chmod +x /home/kiosk/Téléchargements/CameraStream/CameraStream
chmod +x /home/kiosk/Téléchargements/RfidParking/RfidParking

echo "[1/3] Starting RfidParking..."
xterm -title "RfidParking" -e bash -lc 'cd /home/kiosk/Téléchargements/RfidParking && exec ./RfidParking' &
sleep 2

echo "[2/3] Starting CameraStream..."
xterm -title "CameraStream" -e bash -lc 'cd /home/kiosk/Téléchargements/CameraStream && exec ./CameraStream' &
sleep 2

echo "[3/3] Opening Chrome..."
pkill -f chrome >/dev/null 2>&1
sleep 2

google-chrome \
  --no-first-run \
  --no-default-browser-check \
  --disable-gpu \
  --disable-software-rasterizer \
  --kiosk \
  --password-store=basic \
  --user-data-dir=/home/kiosk/.chrome-kiosk \
  "https://app-emea-we-dssprod-mycimar-flow-001.azurewebsites.net/login" &
```

### One-file setup script

After creating the setup file, run these commands (replace the filename with the correct kiosk setup file name):

```bash
sed -i 's/
$//' /home/kiosk/Téléchargements/setup-.sh
chmod +x /home/kiosk/Téléchargements/setup-.sh
bash /home/kiosk/Téléchargements/setup-.sh
```

```bash
#!/bin/bash

set -e

echo "[1/7] Installing required packages..."
sudo apt update
sudo apt install -y xterm wget

echo "[2/7] Installing Google Chrome..."
cd /tmp
wget -O google-chrome.deb https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb
sudo apt install -y ./google-chrome.deb

echo "[3/7] Creating startup.sh..."
cat > /home/kiosk/Téléchargements/startup.sh <<'EOF'
#!/bin/bash

sleep 10

chmod +x /home/kiosk/Téléchargements/CameraStream/CameraStream
chmod +x /home/kiosk/Téléchargements/RfidParking/RfidParking

echo "[1/3] Starting RfidParking..."
xterm -title "RfidParking" -e bash -lc 'cd /home/kiosk/Téléchargements/RfidParking && exec ./RfidParking' &
sleep 2

echo "[2/3] Starting CameraStream..."
xterm -title "CameraStream" -e bash -lc 'cd /home/kiosk/Téléchargements/CameraStream && exec ./CameraStream' &
sleep 2

echo "[3/3] Opening Chrome..."
pkill -f chrome >/dev/null 2>&1
sleep 2

google-chrome \
  --no-first-run \
  --no-default-browser-check \
  --disable-gpu \
  --disable-software-rasterizer \
  --kiosk \
  --password-store=basic \
  --user-data-dir=/home/kiosk/.chrome-kiosk \
  "https://app-emea-we-dssprod-mycimar-flow-001.azurewebsites.net/login" &
EOF

echo "[4/7] Fixing startup.sh line endings and permissions..."
sed -i 's/
$//' /home/kiosk/Téléchargements/startup.sh
chmod +x /home/kiosk/Téléchargements/startup.sh

echo "[5/7] Ensuring executables are executable..."
chmod +x /home/kiosk/Téléchargements/CameraStream/CameraStream || true
chmod +x /home/kiosk/Téléchargements/RfidParking/RfidParking || true

echo "[6/7] Creating autostart entry..."
mkdir -p /home/kiosk/.config/autostart
cat > /home/kiosk/.config/autostart/parking-kiosk.desktop <<'EOF'
[Desktop Entry]
Type=Application
Name=Parking Kiosk Startup
Exec=/bin/bash /home/kiosk/Téléchargements/startup.sh
X-GNOME-Autostart-enabled=true
Terminal=false
EOF

echo "[7/7] Done."
```

---

## 2) Entry kiosk

### Executables

* RFID: `RfidEntry/RfidEntry`
* Weightbridge: `WeightStreamEntry/WeightStreamEntry`

### `startup.sh`

```bash
#!/bin/bash

sleep 10

chmod +x /home/kiosk/Téléchargements/RfidEntry/RfidEntry
chmod +x /home/kiosk/Téléchargements/WeightStreamEntry/WeightStreamEntry

echo "[1/3] Starting RfidEntry..."
xterm -title "RfidEntry" -e bash -lc 'cd /home/kiosk/Téléchargements/RfidEntry && exec ./RfidEntry' &
sleep 2

echo "[2/3] Starting WeightStreamEntry..."
xterm -title "WeightStreamEntry" -e bash -lc 'cd /home/kiosk/Téléchargements/WeightStreamEntry && exec ./WeightStreamEntry' &
sleep 2

echo "[3/3] Opening Chrome..."
pkill -f chrome >/dev/null 2>&1
sleep 2

google-chrome \
  --no-first-run \
  --no-default-browser-check \
  --disable-gpu \
  --disable-software-rasterizer \
  --kiosk \
  --password-store=basic \
  --user-data-dir=/home/kiosk/.chrome-kiosk \
  "https://app-emea-we-dssprod-mycimar-flow-001.azurewebsites.net/login" &
```

### One-file setup script

After creating the setup file, run these commands (replace the filename with the correct kiosk setup file name):

```bash
sed -i 's/
$//' /home/kiosk/Téléchargements/setup-.sh
chmod +x /home/kiosk/Téléchargements/setup-.sh
bash /home/kiosk/Téléchargements/setup-.sh
```

```bash
#!/bin/bash

set -e

echo "[1/7] Installing required packages..."
sudo apt update
sudo apt install -y xterm wget

echo "[2/7] Installing Google Chrome..."
cd /tmp
wget -O google-chrome.deb https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb
sudo apt install -y ./google-chrome.deb

echo "[3/7] Creating startup.sh..."
cat > /home/kiosk/Téléchargements/startup.sh <<'EOF'
#!/bin/bash

sleep 10

chmod +x /home/kiosk/Téléchargements/RfidEntry/RfidEntry
chmod +x /home/kiosk/Téléchargements/WeightStreamEntry/WeightStreamEntry

echo "[1/3] Starting RfidEntry..."
xterm -title "RfidEntry" -e bash -lc 'cd /home/kiosk/Téléchargements/RfidEntry && exec ./RfidEntry' &
sleep 2

echo "[2/3] Starting WeightStreamEntry..."
xterm -title "WeightStreamEntry" -e bash -lc 'cd /home/kiosk/Téléchargements/WeightStreamEntry && exec ./WeightStreamEntry' &
sleep 2

echo "[3/3] Opening Chrome..."
pkill -f chrome >/dev/null 2>&1
sleep 2

google-chrome \
  --no-first-run \
  --no-default-browser-check \
  --disable-gpu \
  --disable-software-rasterizer \
  --kiosk \
  --password-store=basic \
  --user-data-dir=/home/kiosk/.chrome-kiosk \
  "https://app-emea-we-dssprod-mycimar-flow-001.azurewebsites.net/login" &
EOF

echo "[4/7] Fixing startup.sh line endings and permissions..."
sed -i 's/
$//' /home/kiosk/Téléchargements/startup.sh
chmod +x /home/kiosk/Téléchargements/startup.sh

echo "[5/7] Ensuring executables are executable..."
chmod +x /home/kiosk/Téléchargements/RfidEntry/RfidEntry || true
chmod +x /home/kiosk/Téléchargements/WeightStreamEntry/WeightStreamEntry || true

echo "[6/7] Creating autostart entry..."
mkdir -p /home/kiosk/.config/autostart
cat > /home/kiosk/.config/autostart/entry-kiosk.desktop <<'EOF'
[Desktop Entry]
Type=Application
Name=Entry Kiosk Startup
Exec=/bin/bash /home/kiosk/Téléchargements/startup.sh
X-GNOME-Autostart-enabled=true
Terminal=false
EOF

echo "[7/7] Done."
```

---

## 3) Exit kiosk

### Executables

* RFID: `RfidExit/RfidExit`
* Weightbridge: `ExitWeighBridge/WeightStreamExit`
* Printer: `Prints/PrintProgram`

### `startup.sh`

```bash
#!/bin/bash

sleep 10

chmod +x /home/kiosk/Téléchargements/RfidExit/RfidExit
chmod +x /home/kiosk/Téléchargements/ExitWeighBridge/WeightStreamExit
chmod +x /home/kiosk/Téléchargements/Prints/PrintProgram

echo "[1/4] Starting RfidExit..."
xterm -title "RfidExit" -e bash -lc 'cd /home/kiosk/Téléchargements/RfidExit && exec ./RfidExit' &
sleep 2

echo "[2/4] Starting WeightStreamExit..."
xterm -title "WeightStreamExit" -e bash -lc 'cd /home/kiosk/Téléchargements/ExitWeighBridge && exec ./WeightStreamExit' &
sleep 2

echo "[3/4] Starting PrintProgram..."
xterm -title "PrintProgram" -e bash -lc 'cd /home/kiosk/Téléchargements/Prints && exec ./PrintProgram' &
sleep 2

echo "[4/4] Opening Chrome..."
pkill -f chrome >/dev/null 2>&1
sleep 2

google-chrome \
  --no-first-run \
  --no-default-browser-check \
  --disable-gpu \
  --disable-software-rasterizer \
  --kiosk \
  --password-store=basic \
  --user-data-dir=/home/kiosk/.chrome-kiosk \
  "https://app-emea-we-dssprod-mycimar-flow-001.azurewebsites.net/login" &
```

### One-file setup script

After creating the setup file, run these commands (replace the filename with the correct kiosk setup file name):

```bash
sed -i 's/
$//' /home/kiosk/Téléchargements/setup-.sh
chmod +x /home/kiosk/Téléchargements/setup-.sh
bash /home/kiosk/Téléchargements/setup-.sh
```

```bash
#!/bin/bash

set -e

echo "[1/7] Installing required packages..."
sudo apt update
sudo apt install -y xterm wget

echo "[2/7] Installing Google Chrome..."
cd /tmp
wget -O google-chrome.deb https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb
sudo apt install -y ./google-chrome.deb

echo "[3/7] Creating startup.sh..."
cat > /home/kiosk/Téléchargements/startup.sh <<'EOF'
#!/bin/bash

sleep 10

chmod +x /home/kiosk/Téléchargements/RfidExit/RfidExit
chmod +x /home/kiosk/Téléchargements/ExitWeighBridge/WeightStreamExit
chmod +x /home/kiosk/Téléchargements/Prints/PrintProgram

echo "[1/4] Starting RfidExit..."
xterm -title "RfidExit" -e bash -lc 'cd /home/kiosk/Téléchargements/RfidExit && exec ./RfidExit' &
sleep 2

echo "[2/4] Starting WeightStreamExit..."
xterm -title "WeightStreamExit" -e bash -lc 'cd /home/kiosk/Téléchargements/ExitWeighBridge && exec ./WeightStreamExit' &
sleep 2

echo "[3/4] Starting PrintProgram..."
xterm -title "PrintProgram" -e bash -lc 'cd /home/kiosk/Téléchargements/Prints && exec ./PrintProgram' &
sleep 2

echo "[4/4] Opening Chrome..."
pkill -f chrome >/dev/null 2>&1
sleep 2

google-chrome \
  --no-first-run \
  --no-default-browser-check \
  --disable-gpu \
  --disable-software-rasterizer \
  --kiosk \
  --password-store=basic \
  --user-data-dir=/home/kiosk/.chrome-kiosk \
  "https://app-emea-we-dssprod-mycimar-flow-001.azurewebsites.net/login" &
EOF

echo "[4/7] Fixing startup.sh line endings and permissions..."
sed -i 's/
$//' /home/kiosk/Téléchargements/startup.sh
chmod +x /home/kiosk/Téléchargements/startup.sh

echo "[5/7] Ensuring executables are executable..."
chmod +x /home/kiosk/Téléchargements/RfidExit/RfidExit || true
chmod +x /home/kiosk/Téléchargements/ExitWeighBridge/WeightStreamExit || true
chmod +x /home/kiosk/Téléchargements/Prints/PrintProgram || true

echo "[6/7] Creating autostart entry..."
mkdir -p /home/kiosk/.config/autostart
cat > /home/kiosk/.config/autostart/exit-kiosk.desktop <<'EOF'
[Desktop Entry]
Type=Application
Name=Exit Kiosk Startup
Exec=/bin/bash /home/kiosk/Téléchargements/startup.sh
X-GNOME-Autostart-enabled=true
Terminal=false
EOF

echo "[7/7] Done."
```

---

## 4) SAC kiosks (Ligne 1 to 4)

### Naming rule

SAC kiosks follow the same pattern. Only the line number changes.

* RFID folder: `SacRfidLigneN`
* RFID exe: `SacRfidN`
* Automate folder: `SacAutomateLigneN`
* Automate exe: `SacAutomateN`

Replace `N` with:

* `1` for SAC 1
* `2` for SAC 2
* `3` for SAC 3
* `4` for SAC 4

### Example for SAC 1

* `SacRfidLigne1/SacRfid1`
* `SacAutomateLigne1/SacAutomate1`

### Template `startup.sh`

```bash
#!/bin/bash

sleep 10

chmod +x /home/kiosk/Téléchargements/SacRfidLigneN/SacRfidN
chmod +x /home/kiosk/Téléchargements/SacAutomateLigneN/SacAutomateN

echo "[1/3] Starting SacRfidN..."
xterm -title "SacRfidN" -e bash -lc 'cd /home/kiosk/Téléchargements/SacRfidLigneN && exec ./SacRfidN' &
sleep 2

echo "[2/3] Starting SacAutomateN..."
xterm -title "SacAutomateN" -e bash -lc 'cd /home/kiosk/Téléchargements/SacAutomateLigneN && exec ./SacAutomateN' &
sleep 2

echo "[3/3] Opening Chrome..."
pkill -f chrome >/dev/null 2>&1
sleep 2

google-chrome \
  --no-first-run \
  --no-default-browser-check \
  --disable-gpu \
  --disable-software-rasterizer \
  --kiosk \
  --password-store=basic \
  --user-data-dir=/home/kiosk/.chrome-kiosk \
  "https://app-emea-we-dssprod-mycimar-flow-001.azurewebsites.net/login" &
```

### One-file setup script template

```bash
#!/bin/bash

set -e

LINE=N

echo "[1/7] Installing required packages..."
sudo apt update
sudo apt install -y xterm wget

echo "[2/7] Installing Google Chrome..."
cd /tmp
wget -O google-chrome.deb https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb
sudo apt install -y ./google-chrome.deb

echo "[3/7] Creating startup.sh..."
cat > /home/kiosk/Téléchargements/startup.sh <<EOF
#!/bin/bash

sleep 10

chmod +x /home/kiosk/Téléchargements/SacRfidLigne${LINE}/SacRfid${LINE}
chmod +x /home/kiosk/Téléchargements/SacAutomateLigne${LINE}/SacAutomate${LINE}

echo "[1/3] Starting SacRfid${LINE}..."
xterm -title "SacRfid${LINE}" -e bash -lc 'cd /home/kiosk/Téléchargements/SacRfidLigne${LINE} && exec ./SacRfid${LINE}' &
sleep 2

echo "[2/3] Starting SacAutomate${LINE}..."
xterm -title "SacAutomate${LINE}" -e bash -lc 'cd /home/kiosk/Téléchargements/SacAutomateLigne${LINE} && exec ./SacAutomate${LINE}' &
sleep 2

echo "[3/3] Opening Chrome..."
pkill -f chrome >/dev/null 2>&1
sleep 2

google-chrome \
  --no-first-run \
  --no-default-browser-check \
  --disable-gpu \
  --disable-software-rasterizer \
  --kiosk \
  --password-store=basic \
  --user-data-dir=/home/kiosk/.chrome-kiosk \
  "https://app-emea-we-dssprod-mycimar-flow-001.azurewebsites.net/login" &
EOF

echo "[4/7] Fixing startup.sh line endings and permissions..."
sed -i 's/
$//' /home/kiosk/Téléchargements/startup.sh
chmod +x /home/kiosk/Téléchargements/startup.sh

echo "[5/7] Ensuring executables are executable..."
chmod +x /home/kiosk/Téléchargements/SacRfidLigne${LINE}/SacRfid${LINE} || true
chmod +x /home/kiosk/Téléchargements/SacAutomateLigne${LINE}/SacAutomate${LINE} || true

echo "[6/7] Creating autostart entry..."
mkdir -p /home/kiosk/.config/autostart
cat > /home/kiosk/.config/autostart/sac${LINE}.desktop <<EOF
[Desktop Entry]
Type=Application
Name=SAC${LINE} Startup
Exec=/bin/bash /home/kiosk/Téléchargements/startup.sh
X-GNOME-Autostart-enabled=true
Terminal=false
EOF

echo "[7/7] Done."
```

### Example substitutions

#### SAC 2

* `SacRfidLigne2/SacRfid2`
* `SacAutomateLigne2/SacAutomate2`

#### SAC 3

* `SacRfidLigne3/SacRfid3`
* `SacAutomateLigne3/SacAutomate3`

#### SAC 4

* `SacRfidLigne4/SacRfid4`
* `SacAutomateLigne4/SacAutomate4`

---

## 5) VRAC kiosks (Ligne 1 to 3)

### Naming rule

VRAC kiosks also follow the same pattern. Only the line number changes.

* RFID folder: `RfidVracLigneN`
* RFID exe: `RfidVracLigneN`
* Automate folder: `AutomateVracLigneN`
* Automate exe: `AutomateVracLigneN`

Replace `N` with:

* `1` for VRAC 1
* `2` for VRAC 2
* `3` for VRAC 3

### Example for VRAC 1

* `RfidVracLigne1/RfidVracLigne1`
* `AutomateVracLigne1/AutomateVracLigne1`

### Template `startup.sh`

```bash
#!/bin/bash

sleep 10

chmod +x /home/kiosk/Téléchargements/RfidVracLigneN/RfidVracLigneN
chmod +x /home/kiosk/Téléchargements/AutomateVracLigneN/AutomateVracLigneN

echo "[1/3] Starting RfidVracLigneN..."
xterm -title "RfidVracLigneN" -e bash -lc 'cd /home/kiosk/Téléchargements/RfidVracLigneN && exec ./RfidVracLigneN' &
sleep 2

echo "[2/3] Starting AutomateVracLigneN..."
xterm -title "AutomateVracLigneN" -e bash -lc 'cd /home/kiosk/Téléchargements/AutomateVracLigneN && exec ./AutomateVracLigneN' &
sleep 2

echo "[3/3] Opening Chrome..."
pkill -f chrome >/dev/null 2>&1
sleep 2

google-chrome \
  --no-first-run \
  --no-default-browser-check \
  --disable-gpu \
  --disable-software-rasterizer \
  --kiosk \
  --password-store=basic \
  --user-data-dir=/home/kiosk/.chrome-kiosk \
  "https://app-emea-we-dssprod-mycimar-flow-001.azurewebsites.net/login" &
```

### One-file setup script template

```bash
#!/bin/bash

set -e

LINE=N

echo "[1/7] Installing required packages..."
sudo apt update
sudo apt install -y xterm wget

echo "[2/7] Installing Google Chrome..."
cd /tmp
wget -O google-chrome.deb https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb
sudo apt install -y ./google-chrome.deb

echo "[3/7] Creating startup.sh..."
cat > /home/kiosk/Téléchargements/startup.sh <<EOF
#!/bin/bash

sleep 10

chmod +x /home/kiosk/Téléchargements/RfidVracLigne${LINE}/RfidVracLigne${LINE}
chmod +x /home/kiosk/Téléchargements/AutomateVracLigne${LINE}/AutomateVracLigne${LINE}

echo "[1/3] Starting RfidVracLigne${LINE}..."
xterm -title "RfidVracLigne${LINE}" -e bash -lc 'cd /home/kiosk/Téléchargements/RfidVracLigne${LINE} && exec ./RfidVracLigne${LINE}' &
sleep 2

echo "[2/3] Starting AutomateVracLigne${LINE}..."
xterm -title "AutomateVracLigne${LINE}" -e bash -lc 'cd /home/kiosk/Téléchargements/AutomateVracLigne${LINE} && exec ./AutomateVracLigne${LINE}' &
sleep 2

echo "[3/3] Opening Chrome..."
pkill -f chrome >/dev/null 2>&1
sleep 2

google-chrome \
  --no-first-run \
  --no-default-browser-check \
  --disable-gpu \
  --disable-software-rasterizer \
  --kiosk \
  --password-store=basic \
  --user-data-dir=/home/kiosk/.chrome-kiosk \
  "https://app-emea-we-dssprod-mycimar-flow-001.azurewebsites.net/login" &
EOF

echo "[4/7] Fixing startup.sh line endings and permissions..."
sed -i 's/
$//' /home/kiosk/Téléchargements/startup.sh
chmod +x /home/kiosk/Téléchargements/startup.sh

echo "[5/7] Ensuring executables are executable..."
chmod +x /home/kiosk/Téléchargements/RfidVracLigne${LINE}/RfidVracLigne${LINE} || true
chmod +x /home/kiosk/Téléchargements/AutomateVracLigne${LINE}/AutomateVracLigne${LINE} || true

echo "[6/7] Creating autostart entry..."
mkdir -p /home/kiosk/.config/autostart
cat > /home/kiosk/.config/autostart/vrac${LINE}.desktop <<EOF
[Desktop Entry]
Type=Application
Name=VRAC${LINE} Startup
Exec=/bin/bash /home/kiosk/Téléchargements/startup.sh
X-GNOME-Autostart-enabled=true
Terminal=false
EOF

echo "[7/7] Done."
```

### Example substitutions

#### VRAC 2

* `RfidVracLigne2/RfidVracLigne2`
* `AutomateVracLigne2/AutomateVracLigne2`

#### VRAC 3

* `RfidVracLigne3/RfidVracLigne3`
* `AutomateVracLigne3/AutomateVracLigne3`

---

# Troubleshooting

## `xterm: command not found`

Install it:

```bash
sudo apt update
sudo apt install -y xterm
```

## `$'\r': command not found`

The file has Windows line endings. Fix it:

```bash
sed -i 's/\r$//' /home/kiosk/Téléchargements/startup.sh
```

## Chrome asks for password/keyring

Use:

```bash
--password-store=basic
```

This is already included in the provided Chrome block.

## Chrome opens but closes immediately

Test manually:

```bash
google-chrome \
  --no-first-run \
  --no-default-browser-check \
  --disable-gpu \
  --disable-software-rasterizer \
  --password-store=basic \
  --user-data-dir=/home/kiosk/.chrome-kiosk \
  "https://app-emea-we-dssprod-mycimar-flow-001.azurewebsites.net/login"
```

## Executable does not start

Check:

* folder name is correct
* executable name is correct
* file is executable
* app is launched from its own folder

Example:

```bash
cd /home/kiosk/Téléchargements/RfidEntry
./RfidEntry
```

## Autostart does not work

Check that the file exists:

```bash
ls -l /home/kiosk/.config/autostart/
```

Check that `startup.sh` is executable:

```bash
chmod +x /home/kiosk/Téléchargements/startup.sh
```

---

# Quick checklist

Before configuring a kiosk, verify:

* you know the exact folder names
* you know the exact executable names
* files are under `/home/kiosk/Téléchargements/`
* `xterm` is installed
* Chrome is installed
* `startup.sh` was converted from CRLF if copied from Windows
* autostart entry exists in `~/.config/autostart/`
