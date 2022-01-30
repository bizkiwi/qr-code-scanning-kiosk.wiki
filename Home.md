# QR Code Scanning Kiosk Wiki

## Introduction

### Overview

This wiki summarises the development of a Cloud-connected QR Code Scanning Kiosk suitable for use in Retail Customer Loyalty Programmes and other applications. An **Arduino MKR WiFi 1010** microcontroller was paired with a **SparkFun QR Code Reader** module scans barcodes and QR codes and uploads the scanned data to **AWS IoT Core**. 

This project was originally completed by Stephen Julian in November 2021 as the capstone project of his Bachelor of Engineering Technology (Electrical) degree. This GitHub repository delivers on the intention to publish the project work under the **MIT Licence**.


### Detailed Documentation

While this wiki summarises the project the complete original project documentation is available in Adobe PDF format at the end of this page under **[References](https://github.com/bizkiwi/qr-code-scanning-kiosk/wiki#references)**.


## Development Process

![QR Code Scanning Kiosk - Project Poster](https://github.com/bizkiwi/qr-code-scanning-kiosk/blob/main/docs/qr-code-scanning-kiosk-poster.png)


### Prototype V1: Breadboard Circuit

![QR Code Scanning Kiosk Prototype V1 - Breadboard Circuit Schematic](https://github.com/bizkiwi/qr-code-scanning-kiosk/blob/main/docs/qr-code-scanning-kiosk-prototype-v1-breadboard-circuit-schematic.jpg)

![QR Code Scanning Kiosk Prototype V1 - Breadboard Circuit Arrangement](https://github.com/bizkiwi/qr-code-scanning-kiosk/blob/main/docs/qr-code-scanning-kiosk-prototype-v1-breadboard-circuit-arrangement.jpg)


### Prototype V2: Add Adapter PCB (V1), LCD PCB


### Prototype V3: Upgrade MCU, PCB, Add Lipo Battery, RTC, NTP

![QR Code Scanning Kiosk Prototype V3 - Custom Adapter PCB (V2)](https://github.com/bizkiwi/qr-code-scanning-kiosk/blob/main/docs/qr-code-scanning-kiosk-prototype-v3-custom-adapter-pcb-v2.jpg)

![QR Code Scanning Kiosk Prototype V3 - Custom Adapter PCB (V2)](https://github.com/bizkiwi/qr-code-scanning-kiosk/blob/main/docs/qr-code-scanning-kiosk-prototype-v3-assembly.jpg)


### Prototype V4: Add BearSSL, MQTT, AWS IoT Core

![QR Code Scanning Kiosk Prototype V4 - MQTT messaging with AWS IoT Core server](https://github.com/bizkiwi/qr-code-scanning-kiosk/blob/main/docs/qr-code-scanning-kiosk-prototype-v4-mqtt-messaging-with-aws-iot-core.jpg)


### Prototype V5: Future Goals

While Prototype V5 has not been fully implemented, some planning and preparation has already taken place.

Prototype V2 introduced a PCB Breakout Board (BOB) for modules to interface with and components to be soldered to. The LCD module was connected and tested via programmatically writing some very simple output to the display via the serial data link from the Arduino MKR WiFi 1010 microcontroller. However, a Graphical User Interface (GUI) is still undeveloped.

Primary objectives for Prototype V5 include:
1. Produce a revised design iteration of the component adapter board (PCB V3) to include circuit design optimisation and repositioning of components and headers for more efficient use of available space on the PCB and future enclosure.
2. Display custom status messages on the LCD display triggered by PIR motion sensor activation and QR code scanning.

Further stretch goals include:
1. Design, implement and test an interactive touchscreen GUI for the LCD. This can be for the user to customise options for collecting their loyalty reward.
2. Design and 3D print an enclosure to protect and house the assembled device.
3. Larger PCB surface area.
4. Larger battery storage surface area enables larger capacity LiPo battery.
5. DC-IN 5.5mm Barrel connector
6. DC-DC buck voltage regulator (up to 30V IN, regulated 5V @ <3A OUT)
7. In-line self resetting power supply fuse on voltage regulator output (6V/3A)
8. Remove redundant  micro-USB power cable.
9. Remove cabling for connecting RGB LED and PIR motion sensor as they now instead interface directly with SMD female pin headers.
10. Add to PCB a DHT-12 Thermistor (Temperature and Humidity Sensor) for the purpose of proactively monitoring the internal environment of the enclosure.
11. Add to PCB a 9-pin female header for interfacing an NFC read/write module.


## References

This project was originally completed by Stephen Julian as the capstone project of his Bachelor of Engineering Technology (Electrical) studies. This GitHub repository delivers on intentions to publish the project work under the **MIT Licence**.

While this wiki summarises the project, the complete original project documentation is available in Adobe PDF format below:

**Julian, Stephen (Nov 2021). [QR Code Scanning Kiosk - MG7101 Project Slideshow](https://docs.google.com/presentation/d/1b2JS_FT17qWiwewieh1ROzXfevHRd0rcRF4f-Gl6Y3c/edit?usp=sharing)** (Google Slides, 25 pages, 1 video)

**Julian, Stephen (Nov 2021). [QR Code Scanning Kiosk - MG7101 Project Presentation](https://drive.google.com/file/d/18R_KudQJ2VZLzkD0padAc117hmE8kT0R/view?usp=sharing)** (~10MB PDF, 25 pages)

**Julian, Stephen (Nov 2021). [QR Code Scanning Kiosk - MG7101 Engineering Development Project Final Report](https://drive.google.com/file/d/1LXWWvIkojty1Dy9dK4q3Vp2sACOMbnBT/view?usp=sharing)** (~110MB PDF, 118 pages)

**Julian, Stephen (Nov 2021). [QR Code Scanning Kiosk - MG7101 Project Poster](https://drive.google.com/file/d/1coaZhHOyXM-LLmKtfWGDdVtgHp3PQIUT/view?usp=sharing)** (~8MB PDF, 1 page)