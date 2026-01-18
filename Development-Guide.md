# Development Guide

## Architecture

The ESP32 WiFi Utility features a modular, non-blocking architecture designed for stability and performance.

### Key Components

- **Modular Design**: Code is organized into `lib` modules (APManager, StationConfig, WebServer, etc.).
- **No RTOS Complexity**: The project uses a simplified loop-based architecture (removed FreeRTOS complexity in v4.2.0) for better predictability.
- **NVS Configuration**: Persistent settings using ESP32 Preferences API.
- **Web Server**: Asynchronous handling of web requests.
- **Display System**: Queue-based update system for TFT displays.

### Directory Structure

```text
src/          -> Main application entry point
lib/          -> Core feature modules
docs/         -> Documentation
scripts/      -> Utility scripts
test/         -> Unity test suite
pc_test_apps/ -> Host-side test tools
```

## Build System

The project uses **PlatformIO**.

### Environments

- `esp32dev`: Standard ESP32 Development Board.
- `adafruit_feather_esp32s3_tft`: Feather S3 with TFT.
- `adafruit_feather_esp32s3_reversetft`: Reverse TFT variant.

### Build Commands

```bash
pio run                   # Build all
pio run -e esp32dev       # Build specific
pio test                  # Run tests
```

## Testing

Comprehensive testing using the Unity framework.

- **19 Test Cases**: Verify caching, network logic, and memory.
- **Run Tests**: `pio test --environment test`

## Code Style

- C++11 Standard
- Arduino Framework
- Modular "Managers" pattern (e.g., `APManager.h`, `WiFiManager.h`)
