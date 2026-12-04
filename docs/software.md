---
layout: page
title: Computer and Software
permalink: /software/
updated: 2026-12-04
---

This page covers the station computer and the SigMonD station software. By the end, you will have a running station that uploads its data. This page summarizes the full [SigMonD appliance guide](https://hamsci.github.io/sigmond/sigmond-proxmox/INSTALL/).

## Computer requirements

The station needs its own dedicated computer. Use a mini-PC with:

* an AMD Ryzen CPU with at least 6 cores / 12 threads (8 cores / 16 threads preferred)
* 16 GB of memory or more
* an internal NVMe drive of 500 GB or more (the installer writes only to an NVMe drive)
* two USB 3 ports

HamSCI uses Beelink mini-PCs with the AMD Ryzen 7 5825U (8 cores / 16 threads). The Ryzen 5 5560U (6 cores / 12 threads) is also validated. Do not use a laptop.

Sources include [us.bee-link.com](https://us.bee-link.com) and Amazon (search for "Beelink mini PC"). Names, specifications and prices change quickly. Not every model is suitable. Send questions to hamsci@hamsci.org before you order.

## Why a dedicated computer

A dedicated computer allows proper resource allocation, so the station records and processes science data properly. The receiver streams more than 2 Gbit/s of data. If the computer falls behind, the station loses samples without an error message.

## Install SigMonD

SigMonD (Signal Monitor Daemon) is the station software. You install it from a USB stick. The process takes about one hour, and most of that time is waiting.

### Before you start

You need:

* the station computer, connected to the receiver hardware (see [Receiver]({{ "/rcvr/" | relative_url }}))
* a USB stick of 16 GB or more
* a second computer to write the USB stick
* a monitor and a USB keyboard for the station computer
* a wired Ethernet connection to a router with internet access (Wi-Fi is not recommended)

> **NOTICE** Data loss. Use a station computer and a USB stick with no data you need. The installation erases the internal drive of the station computer and the whole USB stick.
{: .callout-notice}

### Write the USB stick on a Mac or Linux computer

A script downloads the newest SigMonD image (about 6 GB), checks it, and writes it to the stick.

1. Insert the USB stick into the second computer.
2. Open a terminal.
3. Run these two commands:

   ```bash
   curl -fsSLO https://raw.githubusercontent.com/HamSCI/sigmond-appliance/main/sigmond-flash-latest.sh
   bash sigmond-flash-latest.sh
   ```

4. Select the USB stick when the script asks.
5. Confirm that the script can erase the stick.
6. Enter your password.

   The script writes the stick and reads it back. When the script shows `VERIFIED`, the stick is ready.

   If the script does not show `VERIFIED`, run it again. If it fails again, [open an issue](https://github.com/HamSCI/HFRx/issues/new/choose).

Go to [Install the station](#install-the-station).

### Write the USB stick on a Windows computer

1. Open the [SigMonD image folder](https://drive.google.com/drive/folders/1Eym7xsP_qVvbGOVmlXER73K3jx6J7dQs) on Google Drive.
2. Download the newest image file. Its name starts with `sigmond-v` and ends with `-release.img`, for example `sigmond-v3.95-20261124-release.img`.
3. Download the `.sha256` file with the same name.
4. Write the image to the USB stick with [balenaEtcher](https://etcher.balena.io/).

   balenaEtcher checks the stick after it writes it.

Do not use files with names that start with `sigmond-appliance-`. These are older releases. Do not use the files in the `pending` folder. These are untested builds.

### Install the station

1. Insert the USB stick into the station computer.
2. Start the station computer from the USB stick.
3. Answer the questions on the monitor.

The [SigMonD appliance guide](https://hamsci.github.io/sigmond/sigmond-proxmox/INSTALL/) explains each question. It also tells you how to start the computer from the USB stick.

### Check your work

When the installation is complete, the monitor shows the station's addresses and logins. You can then disconnect the monitor and the keyboard.

If the installation stops, see the troubleshooting table in the [SigMonD appliance guide](https://hamsci.github.io/sigmond/sigmond-proxmox/INSTALL/). You can also [open an issue](https://github.com/HamSCI/HFRx/issues/new/choose).

## Station software

| Item | Description |
|---|---|
| Host | Proxmox VE 9.1 on the station computer |
| Station | A Debian 13 Linux virtual machine on the host |
| Station software | [SigMonD](https://github.com/HamSCI/sigmond). It installs, configures and monitors [ka9q-radio](https://github.com/ka9q/ka9q-radio) and the programs that record WSPR, FT8/FT4, HF time standards, the magnetometer, HFDL, CODAR, meteor scatter and beacon TEC. |
| Remote support | Each station opens a support connection to the HamSCI fleet gateway. The HamSCI team uses it to help keep the station running. The station operator can turn it off. |

SigMonD was written by Michael Hauan, AC0G, and Rob Robinett, AI6VN.
