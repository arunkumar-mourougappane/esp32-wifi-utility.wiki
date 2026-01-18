# Installation Guide

## Prerequisites

1. **VS Code**: Visual Studio Code editor.
2. **PlatformIO**: Extension for VS Code.
3. **Git**: Version control.

## Installation Steps

1. **Clone Repository**

    ```bash
    git clone https://github.com/arunkumar-mourougappane/esp32-wifi-utility.git
    cd esp32-wifi-utility
    ```

2. **Open in PlatformIO**
    - Open VS Code.
    - File -> Open Folder -> Select `esp32-wifi-utility`.
    - Wait for PlatformIO to initialize project.

3. **Build**
    - Click the **Build** icon (checkmark) in the bottom status bar.
    - Or run: `pio run`

4. **Upload**
    - Connect your ESP32 board via USB.
    - Click the **Upload** icon (arrow) in the bottom status bar.
    - Or run: `pio run -t upload`

5. **Monitor**
    - Click the **Serial Monitor** icon (plug) to see output.
    - Or run: `pio device monitor`

## Troubleshooting

- **Port not found**: Check USB cable and drivers (CP210x or CH340).
- **Build failed**: Ensure you selected the correct environment for your board.
