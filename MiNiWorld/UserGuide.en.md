# MiniWorld · User Guide

> Applies to `MiniWorld_Setup_1.0.0.exe` and later. The UI language can be switched in **Settings → Language**. This guide describes the Chinese UI; the English UI uses the same layout.

---

## 1. What you need

| Item | Requirement |
| --- | --- |
| PC | Windows 10 / 11, 64-bit; a discrete GPU is recommended |
| Headset | PICO 4 Ultra Enterprise with developer mode enabled |
| Cable | A USB-C cable that carries data (charge-only cables will not work) |
| Network | PC and headset on the same LAN (same router) |
| Account | Assigned by the administrator; this guide uses `test` |

Before installing, confirm two things: **the PC can see the headset**, and **both are on the same subnet**. If either fails, every later step will fail too.

---

## 2. Install the client

### 2.1 Install the program

1. Double-click `MiniWorld_Setup_1.0.0.exe`.
2. Keep the default folder `D:\MiniWorld` (avoid C: if space is tight).
3. Click through the wizard and start the app when it finishes.

![Setup wizard](docs/images/01-setup.png)

### 2.2 Add the data folder

The installer only contains the program. **The games and the Android packages ship separately in a `data` archive** (it is large).

1. Ask the administrator for the `data` archive (the download link is not public on purpose).
2. Extract it; you get one folder named `data`.
3. Copy that whole `data` folder **into the install directory**, next to `MiniWorld.exe`.

It should look like this:

```text
D:\MiniWorld\
├─ MiniWorld.exe
├─ data\                     ← must sit next to the exe
│  ├─ config.json
│  ├─ apk\
│  │  ├─ DemandClinet.apk
│  │  └─ MiNiWorld.apk
│  └─ pack\MiNiWorld\Windows\MiNiWorld.exe
├─ Tools\adb.exe
└─ translations\
```

> If "Install" complains about missing files, first check whether you ended up with `D:\MiniWorld\data\data\`. One extra nesting level is the most common mistake.

---

## 3. First launch and sign-in

Start `MiniWorld.exe`. The first run stops at the sign-in page.

![Sign-in page](docs/images/02-login.png)

1. Enter the account and password from the administrator.
2. Tick **Remember password** so it signs in automatically next time.
3. Click **Sign in**.

You land on the main window. The version number is shown under **Settings**; quote it when reporting a problem.

---

## 4. Getting around

The left sidebar has three entries:

| Entry | Purpose |
| --- | --- |
| Game Center | Posters and game descriptions |
| MiniWorld | Daily work: connect headsets, install games, start games |
| Settings | Language, broadcast NIC, version, user guide, update check |

![Game Center](docs/images/03-gamecenter.png)

---

## 5. Connect the headset and install the VR client

### 5.1 Bring the headset online

1. Connect the headset to the same Wi-Fi and open the VR client on it (it starts on boot; the icon is in the app list).
2. On the **MiniWorld** tab of the PC client, a device card should appear within seconds, with a **green dot**.

![Room page and device list](docs/images/04-room.png)

Green = online, red = offline. For a red dot, check: is the headset still on Wi-Fi, is the VR client running, and are both on the same subnet.

### 5.2 One-click install

1. Tick the checkbox on the device card (multiple devices are fine).
2. Click **Install**.
3. The bar steps through: prepare → configure → uninstall old → push client → push game → done.

![Install page](docs/images/05-install.png)

Pick the map size on the Install tab, then click **Install** on the right. Do not unplug the cable or lock the headset during installation. The first install takes a few minutes; later installs only push what changed.

### 5.3 Rename a device

![Device row](docs/images/08-device-row.png)

Click the nickname on the card, press Enter to apply or Esc to cancel. **Renaming is blocked while the device is offline** and shows "Device offline, cannot rename".

---

## 6. Start a game

1. Tick the devices you want to play on (they must be online).
2. Click **Start game**.

Two things happen at once: the PC game window launches, and the VR client starts inside each headset. **If any ticked device is offline, nothing starts**, so players never end up staring at a black screen.

---

## 7. Settings

| Item | Notes |
| --- | --- |
| Language | Chinese / English; the UI refreshes immediately |
| Broadcast NIC | Only needed when the PC has several NICs (Ethernet, Wi-Fi, virtual). Picking the wrong one causes "broadcast goes out but the headset never answers" |
| Version | Current client version |
| User guide | Opens this document |
| Check for updates | Downloads and installs a new version right from Settings |

![Settings page](docs/images/06-settings.png)

---

## 8. Checking for updates

1. Click **Check for updates** in Settings.
2. If a new version exists, a card appears with the version and release notes.
3. Click **Update now**. The download verifies itself and installation starts automatically; the client restarts when done.
4. If automatic installation does not start, click **Open download page** and install manually.

![Update card](docs/images/07-update.png)

> Updating replaces the program only. **It never touches the `data` folder**, so the games do not need to be copied again.

---

## 9. Troubleshooting

**Q: The headset stays red.**
A: Check in order — same router as the PC; the VR client is running on the headset; the correct NIC is selected under Settings → Broadcast NIC; the firewall is not blocking UDP 8889.

**Q: Clicking Install does nothing.**
A: Read the error text. Most often `data` is in the wrong place or an apk is missing from `data\apk`.

**Q: The update says "Cannot write the installer to the temp folder".**
A: The disk is full, or antivirus locked the temp folder. Free some space, or click **Open download page** and install manually.

**Q: Renaming says the device is offline.**
A: That is intentional. Wait for the green dot.

**Q: The app opens in English after installation.**
A: The language chosen in the installer is carried into the client. Switch it back under Settings → Language.

---

## 10. What to include in a bug report

- Client version (visible in Settings)
- The page and the steps that triggered it
- The last 50 lines of `logs\mini_qml_<date>.log` in the install folder

Send those three to the administrator and problems get located much faster.
