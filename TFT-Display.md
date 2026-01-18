# TFT Display UI

The ESP32 WiFi Utility features a professional-grade TFT user interface for supported boards (Adafruit Feather ESP32-S3 TFT, Reverse TFT).

## Overview

Version 5.2.0 introduces a complete UI redesign with:

- **Branded Welcome Screen**
- **Color-Coded Status System**
- **Modular Architecture**
- **8 Distinct Display Modes**

## Color-Coded Status System

| Color         | Status           | Description         |
|:--------------|:-----------------|:--------------------|
| 🔵 **Blue**   | Connecting/Idle  | Processing, waiting |
| 🟢 **Green**  | Connected/Active | Success, ready      |
| 🔴 **Red**    | Disabled/Error   | Stopped, warning    |
| 🟡 **Yellow** | Idle             | Standby             |
| 🟣 **Purple** | Branding         | Startup             |

## Screen Modes

1. **Welcome Screen**: Purple ESP32 logo and branding on boot.
2. **Connecting**: Blue WiFi icon with "Connecting..." text.
3. **Connected**: Green WiFi icon with "Connected!" confirmation.
4. **Station Info**: Full details of connection (SSID, IP, RSSI).
5. **AP Info**: Green AP Mode header, SSID, Password, IP, QR Code.
6. **Disabled**: Red WiFi icon with "Disabled!" text.

## Usage

The display automatically updates based on the device state.

- **Start Station Mode**: Display shows blue connecting screen, then green connected info.
- **Start AP Mode**: Display shows green AP info with QR code.
- **Stop WiFi**: Display shows red disabled screen.

## QR Code Feature

In Access Point mode, the display generates a QR code. Scanning this code with a smartphone instantly connects it to the ESP32's WiFi hotspot.
