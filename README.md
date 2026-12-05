# awesome-adafruit-feather

EspHub projects and firmware examples for Adafruit Feather ESP32 series.

## On EspHub

[EspHub](https://esphub.ai) gives coding agents such as Claude Code, Codex, and Cursor MCP tools to build, wirelessly OTA-flash, roll back, and remotely access ESP32 boards.

- **Board pages:** [Adafruit ESP32 Feather V2](https://esphub.ai/boards/adafruit/esp32-feather-v2) · [Adafruit ESP32-S3 Feather 4MB Flash 2MB PSRAM](https://esphub.ai/boards/adafruit/esp32-s3-feather-4mb) · [Adafruit ESP32-S3 Feather 8MB](https://esphub.ai/boards/adafruit/esp32-s3-feather-8mb) · [Adafruit ESP32-C6 Feather](https://esphub.ai/boards/adafruit/feather-esp32-c6) · [Adafruit ESP32-S3 Reverse TFT Feather](https://esphub.ai/boards/adafruit/feather-esp32-s3-reverse-tft) · [Adafruit ESP32-S3 TFT Feather](https://esphub.ai/boards/adafruit/feather-esp32-s3-tft) · [Adafruit HUZZAH32 ESP32 Feather](https://esphub.ai/boards/adafruit/huzzah32-feather)
- **Compare:** [ESP32-S3 boards with display](https://esphub.ai/boards/best/esp32-s3-display) · [Wi-Fi 6 / Thread / Zigbee boards](https://esphub.ai/boards/best/esp32-wifi6-thread)
- **Browse:** [All Adafruit boards](https://esphub.ai/boards/adafruit) · [All ESP32 boards](https://esphub.ai/boards) · [All projects](https://esphub.ai/projects)

## Supported Boards

| Board ID | Model | SoC | Flash | PSRAM |
|---|---|---|---|---|
| `adafruit/esp32-feather-v2` | Adafruit ESP32 Feather V2 | `esp32` | 8 MB (Quad) | Quad |
| `adafruit/esp32-s3-feather-4mb` | Adafruit ESP32-S3 Feather 4MB Flash 2MB PSRAM | `esp32s3` | 4 MB (Quad) | Quad |
| `adafruit/esp32-s3-feather-8mb` | Adafruit ESP32-S3 Feather 8MB | `esp32s3` | 8 MB (Quad) | None |
| `adafruit/feather-esp32-c6` | Adafruit ESP32-C6 Feather | `esp32c6` | 4 MB (Quad) | None |
| `adafruit/feather-esp32-s3-reverse-tft` | Adafruit ESP32-S3 Reverse TFT Feather | `esp32s3` | 4 MB (Quad) | Quad |
| `adafruit/feather-esp32-s3-tft` | Adafruit ESP32-S3 TFT Feather | `esp32s3` | 4 MB (Quad) | Quad |
| `adafruit/huzzah32-feather` | Adafruit HUZZAH32 ESP32 Feather | `esp32` | 4 MB (Quad) | None |

## Projects

| Slug | Name | Boards | EspHub Project ID |
|---|---|---|---|

## Local Validation & Build

```bash
npm run validate
npm test
python3 scripts/build.py --all --out dist
```

## Return to EspHub Bootloader

Hold the listed button while powering on the board. Keep it pressed until the application samples it at startup.

| Board | Recovery method |
|---|---|
| `adafruit/esp32-feather-v2` | Hold SW38 / BUTTON |
| `adafruit/esp32-s3-feather-4mb` | In-app recovery |
| `adafruit/feather-esp32-c6` | In-app recovery |
| `adafruit/feather-esp32-s3-reverse-tft` | In-app recovery |
| `adafruit/feather-esp32-s3-tft` | In-app recovery |
| `adafruit/huzzah32-feather` | In-app recovery |

For an in-app **Return to EspHub Bootloader** action, include `eh_agent.h` and call `eh_enter_bootloader()` after `eh_agent_start()` succeeds. The device restarts on success. If the call returns an error, report it in the application.
