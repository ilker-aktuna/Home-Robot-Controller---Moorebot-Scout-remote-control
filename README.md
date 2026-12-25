# Home Robot Controller – Moorebot Scout remote control

<p align="center">
  <img src="assets/icon.png" alt="Proje Logosu" width="120" />
</p>

**Local, cloud-free control for your Moorebot Scout home robot.**
No account, no cloud, no server, no extra hardware. Your phone talks directly to the robot.

> ⚠️ **Unofficial project.** Not affiliated with, endorsed or supported by Moorebot / Pilot Labs. "Moorebot" and "Scout" belong to their respective owners and are used here only to say which robot this works with. Use it with robots you own.

| Platform | Status |
|---|---|
| Android | ✅ Available (Google Play link: *coming soon*) |
| iOS | 🚧 Coming soon... |

<img src="assets/screenshot-main.png" alt="Main screen" width="400">

---

## Table of contents

1. [Why this project exists](#why-this-project-exists)
2. [Features](#features)
3. [Requirements](#requirements)
4. [Installation](#installation)
5. [Getting connected (step by step)](#getting-connected-step-by-step)
6. [Using the app](#using-the-app)
7. [Remote access from outside your home (optional)](#remote-access-from-outside-your-home-optional)
8. [Troubleshooting](#troubleshooting)
9. [Privacy](#privacy)
10. [Roadmap](#roadmap)

---

## Why this project exists

The robot's official app depends on the manufacturer's cloud. When the cloud is shut down or login fails, the app stops working and the robot cannot be used, even though the robot itself still runs fine.

The robot is a ROS 1 (Melodic) machine, and it speaks standard ROS topics on your local network. This project is a client that talks to those directly:

- **No cloud:** nothing leaves your network, nothing depends on a company's servers staying alive.
- **No server or middle device:** no Raspberry Pi, no home server, nothing to install on the robot. The phone is the only client.
- **Open:** you can read exactly what the app does.

That is also why remote access is built on **things you already control** (a VPN on your router, or a simple SSH tunnel through your router) instead of a relay server run by us.

## Features

- 🎮 **Driving** with on-screen joysticks, portrait and landscape layouts
- 📷 **Live camera** with selectable resolution, remembered separately for each connection type (so a slow remote link can use a smaller picture)
- 🎞️ **Efficient H.264 video** (hardware decoded, smoother and lighter on the network); classic JPEG video stays available as an option in the camera settings
- 🔊 **Two-way audio:** listen through the robot's microphone, talk through its speaker, with volume controls
- 🔋 **Battery level** and charging indicator
- 🏠 **One-tap docking:** the robot searches for its charging station and docks itself; the button changes colour and pulses when the station is found; tap again to cancel (the same button also stops a path run, and it shows a red ring while the robot is busy)
- 👤🐶🐱 **Person, dog and cat detection:** the robot's own detector is used; the app tells you what was seen (one short message at most every 5 seconds). A separate **follow** switch lets the robot follow the person, dog or cat it sees, and stops by itself at close range
- 🗺️ **Path management:** record a route by driving it, save it under a name, replay it later, delete it, or send the robot back to where the recording started. "Return to start and save" stores the way out and back as one path. A small **mini map** draws the route while you record or replay (stored paths show the whole route as a fainter line)
- 🔔 **Runs in the background when needed:** the connection stays up when the app goes to the background or the screen turns off, with a notification you can tap to come straight back (and a Stop button). If you close the app while the robot is following a path or going home, the connection stays until it is done, then closes by itself
- 🌙 **Night vision:** Auto / Day / Night
- 💡 **Camera brightness:** robot-side and phone-side
- 🔎 **Automatic robot discovery** on the local network
- 📶 **Robot Wi-Fi setup** from the app: switch between the robot's own hotspot and your home Wi-Fi
- 🌍 **Remote mode** through an SSH tunnel (host key pinned on first connection)
- 🔐 **SSH password change from the app**, also for robots whose password file is locked (see [Securing the robot](#securing-the-robot-ssh-password))
- 📝 **Log screen** for troubleshooting, and a contact form
- 🌐 **10 languages:** English, Türkçe, Deutsch, Español, Français, Italiano, 日本語, 한국어, Русский, 中文

<img src="assets/screenshot-connect.png" alt="Connect Modes" width="400">

## Requirements

- A Moorebot Scout robot that is powered on
- An Android phone (version requirement: *to be filled in*)
- For **Home Wi-Fi** mode: the phone and the robot on the same Wi-Fi network (make sure your router lets devices on the network talk to each other, i.e. "client/AP isolation" is off)
- For **Remote** mode: see [Remote access](#remote-access-from-outside-your-home-optional)
- Android 13 and newer asks once for permission to show notifications; allow it to see the background-running notification (the app works without it, you just do not see the notice)

## Installation

### Android

- **Google Play:** *link coming soon*

### iOS

🚧 Coming soon...

## Getting connected (step by step)

Follow these in order. Most people only need steps 1 and 2.

### Step 1: Try your home network (LAN) first

This is the simplest and fastest option and works if the robot is already connected to your home Wi-Fi.

1. Connect your phone to the **same Wi-Fi** as the robot.
2. Open the app, choose **Home Wi-Fi**.
3. Leave the robot IP empty to find it automatically (or type the IP if you know it).
4. Tap **Connect**.

If you see the camera picture, you are done. You can skip to [Using the app](#using-the-app).

### Step 2: If the robot is not on your Wi-Fi yet: use the robot's own hotspot

The robot can create its own Wi-Fi network. Use this when it has never been set up, or your home Wi-Fi changed.

1. Put the robot into hotspot (AP) mode. <!-- TODO: describe the exact button on the robot and what to press/hold, and how to see that hotspot mode is active -->
2. In the app choose **Robot Wi-Fi**.
3. Enter the robot's hotspot password (default: `r0123456`) and tap **Connect**. The app joins the robot's network and finds the robot (the robot's address in hotspot mode is `10.42.0.1`).

<img src="assets/screenshot-robot-wifi.png" alt="Robot Wifi mode" width="400">

### Step 3: Put the robot on your home Wi-Fi

Once connected (by hotspot), you can teach the robot your home network so that from now on Step 1 works.

1. Open the menu and choose **Robot settings**.
2. In **Home Wi-Fi the robot should join**, enter your network name and password.
3. Apply. The robot switches to your home Wi-Fi.
4. Reconnect your phone to your home Wi-Fi and use **Home Wi-Fi** mode (Step 1).

> You can also change the robot's own hotspot password on the same screen. Do this, the default password is public knowledge. We don't recommend changing the robot's hotspot name.

<p><b>Wifi Settings</b><br><img src="assets/screenshot-settings-wifi.png" alt="Controls" width="300"></p>

### Step 4 (optional): Control the robot from outside your home

See the next sections: use a **VPN** if your router supports it, or the app's **Remote** mode with an SSH tunnel.

## Using the app

| Area | What it does |
|---|---|
| Joysticks | Drive the robot (forward/back, turn) |
| Camera | Live view; resolution selector in the connection panel |
| Dock button | Sends the robot to its charging station; tap again to cancel. It also stops a running path, and shows a red ring while the robot is busy |
| Detect button | Switches person / dog / cat detection on or off (shows a short message when something is seen) |
| Follow button | Lets the robot follow the person, dog or cat it sees (turns detection on; moving the sticks turns following off) |
| Path button | Opens path management: record, save, replay, delete, return to start |
| Mini map | Appears while a path is recorded or replayed: white line = route driven, ring = start, dot = robot |
| Battery bar | Charge level (red below 30 %), bolt icon while charging |
| Audio card | Microphone/speaker on or off, volumes |
| Camera card | Video format (H.264 or JPEG), night vision Auto/Day/Night, brightness |
| Menu | Robot, Robot settings (Wi-Fi and SSH password), About & contact, Log |

<table border=0><tr>
  <td>
    <p><b>Main Controls</b><br><img src="assets/screenshot-controls.png" alt="Controls" width="300"></p>
  </td>
  <td>
    <p><b>Audio Settings</b><br><img src="assets/screenshot-settings-audio.png" alt="Audio Settings" width="300"></p>
  </td>
  <td>
    <p><b>Camera Settings</b><br><img src="assets/screenshot-settings-camera.png" alt="Camera Settings" width="300"></p>
  </td>
</tr>
<tr>
  <td colspan=3>
    <p><b>Landscape Control</b><br><img src="assets/screenshot-landscape.png" alt="Controls" width="900"></p>
  </td>
</tr>
</table>

Tips:

- **Slow video?** Choose a smaller resolution before connecting. The choice is stored separately for Home Wi-Fi, Robot Wi-Fi and Remote. With H.264 only two sizes are offered (640x360 and 1280x720): the robot's video software crashes at the other sizes with H.264.
- **Paths are not maps.** The robot has no laser scanner. A path is recorded from its wheel and motion sensors, so a replay is close but not exact, and the error grows on long paths. Short, simple routes work best, and the robot avoids obstacles on its own while replaying.
- **Robot settings** (Wi-Fi and SSH password) are only available while connected to the robot.
- **Log** shows what the app is doing; attach it when you report a problem.

### Recording and replaying a path

1. Tap the **Path** button and choose **Record new path**, then drive the route with the joysticks. The mini map shows where you have been.
2. When you reach the end, open **Path** again and choose **Save path** (give it a name). Or choose **Return to start and save**: the robot drives the way back by itself and the whole out-and-back route is saved, so replaying it ends where it started.
3. Later, open **Path**, pick a saved path and tap **Play**. Tap the dock button at any time to stop it.

Good to know: the robot stores paths itself. For the best result start a replay from (or near) the place where the recording began. Saving a path ends the recording, so the robot cannot drive back to the start after it is saved (use "Return to start and save" for that).

### Background running

The connection is kept open when you switch to another app or the screen turns off, so a path run or docking is not interrupted. A notification shows the state and takes you back to the controls when tapped; its **Stop** button stops the robot's current action. The camera, microphone, speaker and follow mode pause in the background and resume when you return. If you close the app while the robot is idle it disconnects at once; if it is following a path or going to its charging station, the notification says so and the connection closes by itself when the robot is done.

## Remote access from outside your home (optional)

By default the robot can only be reached from your local network. To use it away from home you need a path from the internet to your home network. We deliberately do **not** run a relay server (that would bring back the cloud dependency), so you choose one of the following. **Option A is preferred** when you can use it.

> ⚠️ We don't recommend exposing the robot or your home network to the internet without protection. It is recommended to change the robot's default SSH password first (see [Securing the robot](#securing-the-robot-ssh-password)). 

### Option A: VPN on your router (recommended)

If your router supports a VPN server (WireGuard, OpenVPN, or the vendor's own, e.g. FRITZ!Box, UniFi, Asus, Synology, OpenWrt...):

1. Enable the VPN server on the router and create a profile for your phone.
2. Install the VPN client on your phone and connect.
3. In the app use **Home Wi-Fi** mode with the robot's **local** address, exactly as if you were at home.

That's all. The app does not know or care that you are away.

### Option B: No VPN support? Use the app's Remote mode (tunnel to robot)

Our app establishes an encrypted tunnel to the robot and carries all robot traffic inside it, so only one port needs to be reachable from outside.

You need to do these once, on your home network (steps are generic; menus differ by router brand):

1. **A reachable address for your home.** Your internet provider must give you either a **static public IP**, or you use **Dynamic DNS**.
   - Check that your router's WAN address is a real public address (not "CGNAT"/100.64.x.x). If it is not, ask your provider for a public IP.
2. **Dynamic DNS (if your IP changes).** Create a free hostname with a Dynamic DNS provider (for example DuckDNS, No-IP, Dynu), then enter the provider details in your router's "Dynamic DNS" settings so the name always points to your home.
3. **Give the robot a fixed local IP.** In the router, create a DHCP reservation (a.k.a. static lease) for the robot so its local address never changes.
4. **Port forwarding.** In the router, forward an external TCP port to the robot's SSH port:
   `external port 8877  →  robot local IP : 22`
   (the app's default external port is 8877; using something other than 22 outside is a good idea)
5. **In the app:** choose **Remote**, enter your DNS name (or public IP), the port (8877), and the robot's SSH password (user: `linaro`). Connect.

On the first connection the app remembers the robot's SSH **host key**. If it ever changes, the app refuses and warns you (it could be a different device, or an attack).

<img src="assets/screenshot-remote.png" alt="Remote Connect" width="400">

Remote mode works best with a smaller camera resolution (for example 640x360).

### Securing the robot (SSH password)

Remote mode logs in to the robot's SSH account (user `linaro`). When a port is forwarded, **this password is the only thing protecting your robot**, so change it before you open anything on your router.

1. Connect to the robot (any connection type, a local one is fine).
2. Open the menu, choose **Robot settings** and scroll down to **Robot SSH password**.
3. Enter the current password, the new password twice, and tap **Change password**.

What to know:

- Use 8 to 64 characters: letters, digits and common symbols (no accents, emoji or line breaks).
- The app checks the new password with a fresh login. If that fails, it puts the old password back.
- If you use Remote mode, the app saves the new password for it automatically.
- Write the new password down. The app cannot reset it if you forget it. Before the change starts, the app shows the new password in clear text and asks you to confirm that you wrote it down.
- The app keeps the last password it set (stored encrypted on your phone) and shows it in the same card, so you can look it up later.
- If a change stops halfway and the result is unclear, the card shows both the old and the new password, because the robot may accept either. The steps that were tried are written to the Log screen.
- The app first writes the new password directly. Some robot firmware does not allow that, so it then tries again with **administrator rights (sudo)**, using the current password. Only the `linaro` account is changed, nothing else.
- If sudo does not work on your robot, the app adds **one line** (`chmod 4755 /usr/bin/sudo`) to the robot's startup file `/etc/rc.local`, in front of its final `exit`. Before that it makes a backup in `/tmp`, and it checks that the only difference from the old file is that line (any other difference puts the old file back). Then it asks you to **turn the robot off and on again** and to try the change once more; this time sudo works and the password is changed.
- If nothing works, the app tells you and changes nothing. In that case prefer a VPN over port forwarding, and send us the log (**Menu > About & contact**, "Attach the log"): it contains the reason and a short summary of the robot (file permissions, firmware information, no passwords) so we can add support for your robot.

## Troubleshooting

- **"Robot not found":** make sure the phone and robot are on the same network; try typing the robot IP; check that router "client isolation" is off.
- **Connected but no picture:** lower the resolution and reconnect.
- **Robot settings are empty:** connect to the robot first.
- **Remote: host key warning:** the robot's identity changed. Only accept if you know why (for example, you reset the robot).
- **H.264 picture freezes or the robot's camera restarts:** use 640x360 or 1280x720 (the other sizes are not offered with H.264), or switch the video type to JPEG in the camera card.
- **Background notification does not show:** allow notifications for the app in the phone's settings. Some phone brands also stop background apps aggressively; set the app to "unrestricted" battery use if the connection drops when the screen is off.
- **A path run or docking does not stop:** tap the dock button (it sends both stop commands the robot needs), or use **Stop** in the notification.
- **Remote: cannot connect:** check the DNS name, the port-forward, and that your provider gives you a public IP.
- Always check the **Log** screen, and include it when you [open an issue](../../issues).

## Privacy

- No account, no cloud, no server of ours.
- The app sends optional **anonymous usage events and crash reports** (Firebase Analytics and Crashlytics). The robot's address, your Wi-Fi names, host names and passwords are **never** sent. You can switch this off at any time in *About & contact*.
- If the SSH password change is not possible on your robot, a short technical summary of the robot (file permissions, firmware information) is attached to the crash report so we can add support for it.
- The **contact form** sends only what you type, plus basic device/app info. Attaching the app log is optional (a switch in the form; it may contain the robot's IP address and Wi-Fi names, never passwords).

## Roadmap

- [x] Driving, camera, two-way audio
- [x] Automatic discovery, Wi-Fi setup
- [x] Remote mode (SSH tunnel)
- [x] Battery, docking, night vision, brightness
- [x] SSH password change from the app (with sudo fallback)
- [x] More efficient video (H.264, JPEG optional)
- [x] Person / dog / cat detection and follow
- [x] Path recording, replay, return to start and mini map
- [x] Background running with notification
- [ ] Google Play release
- [ ] iOS app (coming soon...)
- [ ] Obstacle stop while driving manually (idea)
- [ ] Further map / patrol features
- [ ] Local AI (on Android phone) integration
