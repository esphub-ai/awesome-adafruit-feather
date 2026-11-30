# awesome-adafruit-feather

EspHub projects and firmware examples for Adafruit Feather ESP32 series.

## Supported Boards

| Board ID | Model | SoC | Flash | PSRAM |
|---|---|---|---|---|
| `adafruit/esp32-feather-v2` | Adafruit ESP32 Feather V2 | `esp32` | 8 MB (Quad) | Quad |
| `adafruit/esp32-s3-feather-8mb` | Adafruit ESP32-S3 Feather 8MB | `esp32s3` | 8 MB (Quad) | None |

## Projects

| Slug | Name | Boards | EspHub Project ID |
|---|---|---|---|
| `esp32-feather-v2-rgb-blink` | ESP32 Feather V2 RGB Blink | `adafruit/esp32-feather-v2` | `b5e14f38-80e5-469e-b264-7be5cc88a673` |
| `esp32-s3-feather-8mb-rgb-blink` | ESP32-S3 Feather 8MB RGB Blink | `adafruit/esp32-s3-feather-8mb` | `78b341c3-bb84-4cfc-94b6-32bdf15bec02` |

## Local Validation & Build

```bash
npm run validate
npm test
python3 scripts/build.py --all --out dist
```
