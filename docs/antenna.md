---
layout: page
title: Antennas
permalink: /antenna/
updated: 2026-12-01
---

## HF Antenna Options
There are several options for the HF antenna, depending on the nature of your site. 

<!-- | <img src="assets/images/K3DFD-LBE-1420.png" width="200"> | <img src="assets/images/K3DFD-LBE-1420.png" width="200"> | <img src="assets/images/K3DFD-LBE-1420.png" width="200"> | <img src="assets/images/K3DFD-LBE-1420.png" width="200"> |
| :---: | :---: | :---: | :---: |
| RSEAV-1 (K3LR) | Mag Loop (W8EDU) | SAS (W2NAF) | End-Fed Wire (AD8Y) | -->

| **Antenna Type**            | **Description**                                                              | **Pros**                                         | **Cons**                                                                          | **User Group**                                           | **Recommended Model**                                                                    |
|-----------------------------|------------------------------------------------------------------------------|--------------------------------------------------|-----------------------------------------------------------------------------------|----------------------------------------------------------|------------------------------------------------------------------------------------------|
| Broadband Ground Vertical   | A tall (8') antenna attached to a 6' ground rod buried 3-4' deep in soil.    | Omnidirectional, relatively low cost.            | Requires driving a ground rod into soil.                                          | Prebuilt node users and builders.                        | [RSEAV-1](https://www.dxengineering.com/part/dx-engineering/dxe-rseav-1/7264263)         |
| Broadband Magnetic Loop     | A 38" circle (think "hula hoop"), typically mounted to the side of a building. | Does not require digging.                        | Expensive; very directional.                                                      | Users in urban and permafrost environments.              | [DXE-RF-PRO-1B](https://www.dxengineering.com/part/dx-engineering/dxe-rf-pro-1b/3548256) |
| Single Antenna System (SAS) | Vertical dipole with active preamplifier.                                    | Differential antenna, rejects ground-loop noise. | Open source hardware, not a commercial product; you have to build it yourself.    | [Homebrewers.](https://en.wikipedia.org/wiki/Amateur_radio_homebrew)                                             | [SAS documentation (N6GN)](http://www.sonic.net/~n6gn/OSHW/BB/SA/SingleAntennaSystem.html)    |
| Wire Antenna                | A wire in a tree.                                                            | Very inexpensive, does not require digging.      | Uneven gain characteristics across broadband HF (less fidelity for science data). | Users with testing, temporary or low-cost installations. | [EF-SWL](https://www.dxengineering.com/part/par-end-fedz/ef-swl/6161445)                 |


### Broadband Vertical Antenna
The [RSEAV-1](https://www.dxengineering.com/part/dx-engineering/dxe-rseav-1/7264263) is an active broadband vertical antenna, and our current default recommendation for the PSWS. ("Active" means that the antenna receives power.)
You can find the [RSEAV-1 manual (PDF)](https://static.dxengineering.com/global/images/instructions/dxe-rseav-1fvi.pdf). Read this section for notes on assembly and installation that are not covered by the manual.

#### Assembly Notes
Follow the manual for each assembly step. These tips come from our build. Work over a towel and keep each part in its bag until you need it. The small nuts and screws roll away easily. Before you close the matching unit, move both J2 and J3 to pins 2 and 3 so DC power arrives on its own cable. If only one jumper moves, the antenna does not work. Apply Jet-Lube SS-30 anti-seize to all stainless steel threads and to the joints between the aluminum elements. Never put anti-seize on the RF or power connectors. Use dielectric grease on the F connectors instead. If you have a HamSCI prebuilt station, connect the antenna's DC power as shown on the [Prebuilt Station Assembly]({{ "/prebuilt/" | relative_url }}). Join the elements on a flat table so the screw holes line up. The assembled antenna is 2.59 m (8.5 ft) long, so plan where it will go. Keep the shipping box to store the antenna.

#### Site Installation Notes

> ⚠ **WARNING**  Lightning. Do not install or work on the antenna when a storm is near. A lightning strike on the antenna can kill or injure you.

> ⚠ **CAUTION**  Buried utility lines. Contact your local utility locate service (811 in the U.S.) before you drive the ground rod. Striking a buried line can cause injury or cut service.

We recommend that you trench the cable in order to make the system more durable in order to protect it from lawnmowers and animals. However, laying the cable on the ground will work for a temporary or low-cost installation. Because this is an active antenna (receives power), we advise [outdoor coax cable](https://www.truecable.com/products/rg6-quad-shield-outdoor), which has a solid copper core, to limit voltage drop across the cable run. 

### Magnetic Loop Antenna
At a cost of about $800, the [DXE-RF-PRO-1B](https://www.dxengineering.com/part/dx-engineering/dxe-rf-pro-1b/3548256) is much more expensive than the other antennas on this list. However, it's one of the easiest to install, since it doesn't require a ground rod, so this is the right choice if you're on an urban rooftop. We also recommend this antenna for field installations in places where you can't drive the RSEAV-1's ground rod into the soil, such as polar installations or areas with very rocky ground. It's bidirectional, though (as opposed to the vertical, which is omnidirectional) which may make it less effective for some science use.

### Single Antenna System (SAS)
The [SAS](http://www.sonic.net/~n6gn/OSHW/BB/SA/SADeployment.html) is an open-source antenna design by [Glenn Elmore N6GN](https://www.qrz.com/db/N6GN). It's a 6m vertical dipole with an active preamplifier, which uses CAT5 cable for the feedline. It has performed well in initial tests, but is less durable than a commercial off-the-shelf option. If you're interested in experimenting with a DIY antenna (or contributing to this open-source project) then this may be the antenna for you. 

### Wire Antenna
Why not just use an end-fed wire antenna? You can—and this may be a good option if you're demonstrating or testing your PSWS—but the science results won't be as useful because wire antennas are generally optimized for the ham radio bands and so have uneven gain characteristics across the HF spectrum. For best science results, we recommend the broadband vertical.  

## GNSS Antenna
Don't forget that you'll need a GNSS antenna for your GPS-disciplined oscillator! See the [ArduSimple GNSS antenna installation guide](https://www.ardusimple.com/gps-gnss-antenna-installation-guide/).
