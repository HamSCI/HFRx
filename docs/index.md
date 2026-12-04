---
# Feel free to add content and custom Front Matter to this file.
# To modify the layout, see https://jekyllrb.com/docs/themes/#overriding-theme-defaults

layout: page
title: About
permalink: /
updated: 2026-12-04
---

<img width="800" alt="HamSCI Personal Space Weather Station logo: The HamSCI HFRx Personal Space Weather Station" src="https://github.com/user-attachments/assets/a0651ac2-537b-4f7f-a534-ad8915e99b9a" />

Welcome to our documentation site for the HamSCI HFRx Personal Space Weather Station - PSWS. Browse the pages linked in the sidebar for information about the project, how to build and admin your own PSWS, and how to contribute your received data to the HamSCI PSWS Project!

If you find an error or have a problem with any part of the project, please let us know by [**opening a new issue**](https://github.com/HamSCI/HFRx/issues/new/choose). This leaves a public record of outstanding issues and solutions that can help others. 

## Who this guide is for

This guide is for an amateur radio operator or engineering student who wants to build and deploy an HFRx station. You should be able to:
* use basic hand tools and follow an assembly drawing
* run commands in a Linux terminal

You do not need prior experience with software defined radios.

The guide follows the station from start to finish: **Preparation** (site and workspace), **Materials** (parts list), **Receiver** and **Antenna** (assembly), **Software** (computer setup), and **Operation** (running the station and getting help).

## Quick start

One USB stick turns a dedicated mini-PC into a complete station. The installation has four parts:

1. Get the mini-PC and the radio hardware. See [Materials]({{ "/materials/" | relative_url }}) and [Computer requirements]({{ "/software/#computer-requirements" | relative_url }}).
2. Download the SigMonD USB image and write it to a USB stick. See [Install SigMonD]({{ "/software/#install-sigmond" | relative_url }}).
3. Start the mini-PC from the stick and answer a few questions.
4. Wait about one hour. The station then runs and uploads its data.

> **NOTICE** Data loss. Use a mini-PC and a USB stick with no data you need. The installation erases the internal drive of the mini-PC and the whole USB stick.
{: .callout-notice}

A dedicated computer allows proper resource allocation, so the station records and processes science data properly.

## About PSWS

The HamSCI Personal Space Weather Station HF Receiver (HFRx) is the most sophisticated component of the HamSCI Personal Space Weather Station (PSWS). It is a wideband software-defined radio (SDR) station. It receives the whole MF and HF spectrum at once and turns it into high-speed digital data. It measures the Doppler shift of several standard frequency stations at the same time, for example WWV and WWVH on five frequencies. It also decodes digital modes such as WSPR and FT8. All data goes to HamSCI data servers for research.

## What is the Personal Space Weather Station project?

The Ham radio Science Citizen Investigation (HamSCI) Personal Space Weather Station (PSWS) project aims to create a geographically distributed, multi-instrument system capable of making ground-based measurements of the space environment. The PSWS is designed to be affordable and customizable, with heterogeneous instruments each capable of sensing a different aspect of the geospace environment; it is also meant to be interesting for volunteer citizen scientists, especially members of the amateur (ham) radio community, while also generating observations that will be utilized by space science researchers. 

The PSWS project is a joint endeavor between professional researchers and volunteer citizen scientists and is motivated by questions from both communities:

### Science Questions
* How does the ionosphere respond to inputs from space and from the neutral atmosphere?
* How does the ionosphere couple with the neutral atmosphere and with space?
* What are the sources of medium and large scale traveling ionospheric disturbances?
* What are the causes of Sporadic E?

### Amateur Radio Questions
* How do disturbances such as solar flares, geomagnetic storms, and traveling ionospheric disturbances affect radio wave propagation?
* How does ionospheric science help amateur radio operators improve communications?
* How can I make measurements in my own backyard that will help improve my amateur radio operations?


This project is led by [The University of Scranton](https://scranton.edu/), in collaboration with the [Tucson Amateur Packet Radio, Inc.](https://tapr.org/) (TAPR), [Case Western Reserve University](https://case.edu/),  the [University of Alabama](http://ua.edu/), the [New Jersey Institute of Technology Center for Solar Terrestrial Research (NJIT-CSTR)](https://research.njit.edu/cstr/), the [Space Science Institute](https://www.spacescience.org), and the [Massachusetts Institute of Technology Haystack Observatory](https://www.haystack.mit.edu/), as a part of [Ham Radio Science Citizen Investigation](https://hamsci.org).

## Credits

The original concept for the HFRx is credited to Rob Robinett, AI6VN, who also developed [WSPRDaemon](https://wsprdaemon.org). Michael Hauan, AC0G, and Rob Robinett wrote [SigMonD](https://github.com/HamSCI/sigmond), the station software. Phil Karn, KA9Q, wrote [ka9q-radio](https://github.com/ka9q/ka9q-radio), which lets the RX888 collect accurate and reliable data. [TAPR](https://tapr.org) helped bring the HFRx from concept to reality.

The National Science Foundation supports the PSWS network under grants AGS-2002278, AGS-1932972 and AGS-1932997 (DASI Track 1), and AGS-2432821, AGS-2432822, AGS-2432823 and AGS-2432824 (DASI Track 2).

<!--### Theory of Operation

_text_

### Youtube Video

_text_

### Contributors

_text_

## Flowchart

_text_

## Outside Resources

_text_

### Glossary

_text_-->




<!--https://docs.github.com/en/pages/setting-up-a-github-pages-site-with-jekyll/testing-your-github-pages-site-locally-with-jekyll-->
