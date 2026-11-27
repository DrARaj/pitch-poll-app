<div align="center">

<img src="assets/icon.png" width="96" alt="Pitch Poll icon">

# Pitch Poll

**Live jury and audience scoring for pitch competitions**<br>
Public Health Innovation Challenge · IIPH Gandhinagar

<img src="https://github.com/Anmol-Baranwal/Cool-GIFs-For-GitHub/assets/74038190/80728820-e06b-4f96-9c9e-9df46f0cc0a5" width="560" alt="Animated laptop">

<br>

[![Latest version](https://img.shields.io/github/v/release/DrARaj/pitch-poll-app?style=for-the-badge&label=latest&color=03314f)](https://github.com/DrARaj/pitch-poll-app/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/DrARaj/pitch-poll-app/total?style=for-the-badge&color=c9965e)](https://github.com/DrARaj/pitch-poll-app/releases)
[![Windows 10 and 11](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D4?style=for-the-badge&logo=windows&logoColor=white)](#install)
[![Release date](https://img.shields.io/github/release-date/DrARaj/pitch-poll-app?style=for-the-badge&color=03314f&label=released)](https://github.com/DrARaj/pitch-poll-app/releases/latest)

<br>

[![Download Pitch Poll](https://img.shields.io/badge/⬇%20Download%20Pitch%20Poll-for%20Windows-c9965e?style=for-the-badge&labelColor=03314f)](https://github.com/DrARaj/pitch-poll-app/releases/latest)

</div>

---

## What it does

One program runs the whole show on the event laptop:

- **Host window**: run each pitch, open voting, reveal results, show the leaderboard.
- **Big Screen**: the projector view, with the countdown, live voting bar and the reveal.
- **Laptop backup**: keeps a full copy of the online event every 5 seconds; one click takes over if the internet fails.
- **Health check**: tells you the day before whether the website, the database and the backup are ready.

<div align="center">
<img src="assets/app.png" width="760" alt="The Pitch Poll start window">
<br><sub>The start window</sub>
<br><br>
<img src="assets/big-screen.jpg" width="760" alt="The Big Screen welcome page">
<br><sub>The Big Screen</sub>
</div>

## Install

1. Open the **[latest release](https://github.com/DrARaj/pitch-poll-app/releases/latest)** and, under **Assets**, download one file:

   | File | Use it when |
   |---|---|
   | `PitchPoll-Setup-<version>.exe` | Normal install on the event laptop (Desktop and Start-menu shortcut) |
   | `PitchPoll-portable-<version>.exe` | No install: run it from a USB stick or the Downloads folder |

2. Double-click it. Windows may say **"Windows protected your PC"** because the app is not code-signed yet: click **More info**, then **Run anyway**.
3. Open **Pitch Poll**. Everything is already set up for the event's website; nothing to type.
4. Open the **Health check** tab and run it once. Everything should be green.

## Updates

From version 1.0.2 the app checks for new versions each time it opens. When one is out, a bar shows **Install update**: one click downloads it, checks it against the SHA-256 listed on the release, and installs it. Your settings and event archives stay.

*Using 1.0.0 or 1.0.1? Download the latest version above once by hand; after that, updates come by themselves.*

## On the day

- **Start online event** opens the Host window and the Big Screen and keeps the laptop backup running.
- Log in with the **host password** (ask the event organiser). The app never saves it: it asks each time an online event starts.
- No internet? Use **Offline event**: everything runs on the laptop and phones join on the same wifi.
- The website works without the app too: **https://phic2026-vote.netlify.app**

## Reports to the developer

The app sends short usage reports (app version, start and stop times, health-check results, crashes) and a copy of each event record to the developer, so problems can be found and fixed. The app can only send these; it cannot read anything back. Switch it off any time in **Setup → Reports to the developer**.

---

## About the developer

<div align="center">

**Dr Ankit Raj**

<img src="https://raw.githubusercontent.com/DrARaj/pitch-poll-app/main/profile-3d-contrib/profile-night-view.svg" width="760" alt="Dr Ankit Raj's GitHub contributions in 3D">

<br><br>

<img src="https://forthebadge.com/images/badges/built-with-love.svg" alt="Built with love">

<br><br>

<img src="https://user-images.githubusercontent.com/74038190/214644145-264f4759-7633-441e-9d67-d8dda9d50d26.gif" width="140" alt="Handshake">

<sub>Thank you for running Pitch Poll at your event.</sub>

</div>

<sub>Page made with badges from [shields.io](https://shields.io) and [forthebadge](https://forthebadge.com) (via [beautify-github-profile](https://github.com/rzashakeri/beautify-github-profile)), animations from [Cool-GIFs-For-GitHub](https://github.com/Anmol-Baranwal/Cool-GIFs-For-GitHub), and the 3D calendar from [github-profile-3d-contrib](https://github.com/yoshi389111/github-profile-3d-contrib), updated daily.</sub>
