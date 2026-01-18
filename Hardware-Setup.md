# Hardware Setup

The ESP32 WiFi Utility supports multiple hardware platforms.

## Supported Boards

### 1. ESP32 Development Board (Generic)

- **Target**: `env:esp32dev`
- **Processor**: ESP32 (Xtensa LX6)
- **Features**: Core WiFi functionality, Serial/Web Interface.
- **Display**: None (Serial/Web only).

### 2. Adafruit Feather ESP32-S3 TFT

- **Target**: `env:adafruit_feather_esp32s3_tft`
- **Processor**: ESP32-S3 (Xtensa LX7)
- **Display**: Built-in 1.14" TFT.
- **LED**: NeoPixel RGB.
- **Features**: Full UI on device.

### 3. Adafruit Feather ESP32-S3 Reverse TFT

- **Target**: `env:adafruit_feather_esp32s3_reversetft`
- **Display**: Reverse orientation.

## Wiring

**Standard ESP32:**

- Connect via USB for Serial + Power.
- No external wiring required for basic functionality.

**Feather S3 TFT:**

- Built-in display and LED used automatically.
- Connect via USB-C.

### Optional Peripherals

- **External Antenna**: Recommended for better range on supported boards.
