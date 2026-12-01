---
layout: page
title: Receiver Hardware
permalink: /rcvr/
updated: 2026-12-01
---



<!-- ## and ### headings appear in sidebar automatically (limit set in sidebar.html)-->

## Receiver Assembly
The HF PSWS Receiver is a direct-sampling, GPS-disciplined Software Defined Radio (SDR) system able to simultaneously receive and process the full MF and HF bands (from 0.3 to 30 MHz). The instrument uses a commercially available RX-888 MkII 16-bit SDR receiver, with additional filters and a GPSDO interface (described in detail below) custom-designed built, supplied and supported by Turn Island Systems, via project participant Paul Elliott 9WB6CXC). To complete the instrument, it requires a computer to run orchestration software, such a Beelink, an external GPSDO, and an antenna.

The receiver makes two primary types of observations: HF Doppler measurements (measurements of the Doppler shifts of the transmissions of HF government time standard stations, such as WWV and CHU) and WSPR/FST4W decodes (signal and noise estimates for each WSPR spot, and Doppler shift measurements, when precision frequency references are available).


<img width="1153" height="768" alt="Assembled HFRx receiver on its mounting plate" src="https://github.com/user-attachments/assets/09158652-4179-42b9-b3e7-08c8a1aafb6c" />

## Fabricate Mounting Plate and Cover

|  Item  |  Source  |
|---------|----------|
| 8" X 10" X 1/8" (3.17mm) Aluminum Sheet | [Amazon](https://a.co/d/0e5haOCW) |
| 8" X 10" X 1/8" (3.17mm) Plexiglas Sheet | [Amazon](https://a.co/d/046o1dCD) |
| *4 5X M4 hex brass spacer 50mm (or 40+10mm) female to female | [Amazon](https://a.co/) |
| 4 QTY Rubber 'feet' | [Amazon](https://a.co/) |  

If sourcing a 50mm hex brass spacer is difficult, use a combination of a 40mm + 10mm hex space to provide the sufficient headroom  

Lay out and drill the mounting holes per this plan:
<img width="1050" height="809" alt="Drilling plan for the mounting holes in the 8 x 10 in aluminum plate" src="https://github.com/user-attachments/assets/17e8cbbb-925a-48c2-a16b-f07f3ecf7f47" />


## Fabricate Component Mounts and Hold-Downs

|  Item  |  Source  |
|---------|----------|
| 40mm Fan Holder | [Fan holder STL (Google Drive)](https://drive.google.com/file/d/1ZR34g1ZgH7q--fjzyhHHjl_GkNwuVO9y/view?usp=sharing) |
| TIS 30Mhz Filter | [Filter mount STL (Google Drive)](https://drive.google.com/file/d/1IrFu1ZWpXSL4lWpJRmOSIEOuSLvdFMrz/view?usp=sharing) |
| Leo Bodnar LBE-1420 | [LBE-1420 mount STL (Google Drive)](https://drive.google.com/file/d/1xLlqFm57mBD5PPnAO138lJIPyoZd7v_A/view?usp=sharing) |
| RX-888 Mk II SDR | [RX-888 mount STL (Google Drive)](https://drive.google.com/file/d/1ySCSn3g5AbmjJ8bsmYNKOUIU5xIs7jpk/view?usp=sharing) |

PLA works fine for these components. While you can use ABS, there are no heavy structural requirements. 15% infill is sufficient.  
<img width="1153" height="768" alt="3D-printed hold-downs for the fan, filter, GPS clock and RX-888" src="https://github.com/user-attachments/assets/78566f5b-1802-4ac2-9dab-d14514dd2a59" />

Download the required .stl files from this repository: [HFRx PSWS .stl files](https://drive.google.com/drive/folders/1YeJeeC-uSJrnpS0maQg5exwwV9ubscKA?usp=sharing)  

## Modify the RX-888 SDR 
Before connecting the RX-888 SDR to anything, there are some necessary modifications to make. We need a sampling clock with an accuracy of 10 mHz, which is higher what the RX-888 internal oscillator provides, so we need to connect the RX-888's circuit board to an external clock. And the RX-888 has poor thermal control which can be addressed by adding a large thermal pad to the bottom of the board. [The RX888 Clock Kit and Thermal Pad ](https://tapr.org/product/rx888-clock-kit-and-thermal-pad/) contains the supplies to make these modifications, and the manual for it is available online [RX888 Clock Kit Manual](https://turnislandsystems.com/wp-content/uploads/2024/05/RX888-Kit-2.pdf).

### Parts Required

| Item                  | Source                                                                                                                  | Information  &  Support                                                                                        |
|-----------------------|-------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------|
| RX888 MkII SDR        | [OpenSourceLabs](https://opensourcesdrlab.com/products/rx888-mkii-16bit-sdr-receiver-radio-ltc2208-adc-upgrade-rx888-1) | [ExtIO_sddc docs (GitHub)](https://github.com/ik1xpv/ExtIO_sddc) [Linux Drivers](https://github.com/cozycactus/SoapyRX888) |
| GPS Clock+Thermal kit | [TAPR RX-888 Clock kit and thermal pad](https://tapr.org/product/rx888-clock-kit-and-thermal-pad/)                      | [TAPR clock kit instructions (PDF)](https://turnislandsystems.com/wp-content/uploads/2024/05/RX888-Kit-2.pdf)                       |

###  Modification Procedure

> **NOTICE**  Static discharge can damage the RX-888 board. Wear an anti-static wrist strap before you open the case. A damaged board must be replaced.

- [ ] Step 1: Open the RX888 MkII and remove the board.    
- [ ] Step 2: Remove the two white pads from the non-component side  
<img width="740" height="488" alt="pads" src="https://github.com/user-attachments/assets/031d3a64-56fa-4f1e-a52c-d24328f6e6bd" />

- [ ] Step 3: Place the blue foam cooling pad that came with the GPS Clock+Thermal kit on the non-component side of the SDR board, copper foil side up.   
<img width="740" height="488" alt="Thermal Pad" src="https://github.com/user-attachments/assets/50c9989b-edc1-4cc8-878a-d6f8b7c2d508" />

- [ ] Step 4: Remove or open internal timing clock jumper to disable internal clock. Attach the coax from the TAPR Clock+Thermal kit antenna to the U.FL socket next to the jumper   
<img width="740" height="413" alt="GPS_timing_connect" src="https://github.com/user-attachments/assets/ef435490-7ea6-43c3-960f-3f56e7807f60" />  

 - [ ] Step 5: Carefully slide the SDR board about 3/4 of the way back into the case. Do not damage the copper foil.  
<img width="488" height="740" alt="Slide TAPR pad into RX888" src="https://github.com/user-attachments/assets/140f98f3-94b2-46de-8986-50746bd41b3e" />  

- [ ] Step 6: Place the SMA female TAPR Clock+Thermal kit connector through the provided end plate and tighten with provided nut.   
<img width="940" height="562" alt="TAPR GPS Adapter" src="https://github.com/user-attachments/assets/7a14f2a0-31b8-4d86-9a5c-cf59cf80b3aa" />  

- [ ] Step 7: Slide the board completely into the SDR case and affix the new endplate to the SDR  
<img width="410" height="489" alt="TAPR GPS Adapter in-place" src="https://github.com/user-attachments/assets/64c58919-6650-4212-849b-a20278f6dd6d" />


## Configure the Leo Bodnar LBE-1420 GPS clock output
 - Visit the [Leo Bodnar website](http://www.leobodnar.com/shop/) and select your GPS Disciplined Oscillator model and download the configuration software for your operating system. Note: Use a different PC than the PSWS Beelink to run the Bodnar configuration software.
 - Connect the GPS to your PC — the LED will light up and start the configuration software  

<img width="452" height="582" alt="Leo Bodnar configuration software with the Hz box set to 27000000" src="https://github.com/user-attachments/assets/2811b0fa-656c-4631-af6c-79cc22c9bde3" />  

 - In the `Hz` box, enter `27000000` and click **Set Frequency** > This sets the output to **27 MHz**, which is the required clock frequency for the RX-888
 - Disconnect the GPS from your PC
 - Confirm LBE-1420 GPSDO via the `Diagnostics` button:

<img width="543" height="445" alt="Leo Bodnar Diagnostics window showing GPS lock" src="https://github.com/user-attachments/assets/9160507b-0668-4c48-b2ff-e8ed64deb28a" />

Connect the LBE-1420 GPS clock's SMA output to the RX-888 TAPR clock-modified GPS-in on the new end board, then connect both the RX888 and the LBE-1420 devices to the PSWS Beelink computer via their USB cables to a USB-3 port (blue tab).

> 📷 **Receiver Setup Schematic:** The Beelink PC, RX-888 Receiver, and GPS Disciplined Oscillator are connected as follows:
> - 🟡 Yellow — GPS Oscillator to RX-888
> - 🔴 Red — GPS Oscillator to PC
> - 🟢 Green — RX-888 to PC

## Assemble System
<img width="1153" height="690" alt="Components and 3D-printed hold-downs laid out on the taped aluminum plate, next to the drilling drawing for the base" src="https://github.com/user-attachments/assets/8ed33bf5-7327-4655-8c0a-be01fbc78bbc" />

### System Diagram
<img width="1126" height="883" alt="System diagram: antenna, filter, time sync, RX-888, GPS clock and Beelink PC" src="https://github.com/user-attachments/assets/7aa3be83-437b-482b-9f17-ad3fe38da1c9" />  
