# Frequently Asked Questions (FAQ)

## General Questions

### What is ESP32 WiFi Utility?

ESP32 WiFi Utility is a comprehensive WiFi analysis, management, and testing suite for ESP32 microcontrollers. It features a CLI, Web Interface, TFT Display support, and tools like iPerf, Ping, Port Scanner, and Signal Monitor.

### Which boards are supported?

- **Generic ESP32** (NodeMCU, etc.)
- **Adafruit Feather ESP32-S3 TFT**
- **Adafruit Feather ESP32-S3 Reverse TFT**

### How do I access the Web Interface?

1. Connect to the device's WiFi (AP Mode) or connect the device to your router (Station Mode).
2. Find the IP address (print via Serial `status` command, or check TFT display).
3. Navigate to `http://<IP_ADDRESS>` in your browser.

## RTOS Architecture

### What is RTOS?

The utility uses **FreeRTOS** (Real-Time Operating System) to manage multiple concurrent tasks. This ensures the Web Interface remains responsive while WiFi scanning or other heavy tasks are running in the background.

### Why use RTOS tasks instead of `loop()`?

- **Concurrency**: Run web server, blinking LEDs, and WiFi scans simultaneously.
- **Multicore**: Utilize both cores of the ESP32.
- **Responsiveness**: No interface freezing during long operations.

### How many tasks can I run?

The system is optimized for stability. While FreeRTOS supports many tasks, we limit them to ensure memory safety. The utility manages:

- `wifi_task`: Core WiFi logic.
- `web_server_task`: HTTP requests.
- `tft_task`: Display updates.
- `serial_task`: CLI input/output.
- `monitor_task`: System health watchdog.

## Troubleshooting

### "Port not found" during upload?

- Check your USB cable (some are power-only).
- Install CP210x or CH340 drivers.
- Ensure no other software (Cura, other Serial monitors) is using the port.

### WiFi connection fails?

- Check SSID and Password case sensitivity.
- Ensure the network is 2.4GHz (ESP32 does not support 5GHz).
- Move closer to the router.

### Web Interface is slow?

- Avoid running heavy serial logs while using the web interface.
- Ensure stable power supply to the ESP32.
