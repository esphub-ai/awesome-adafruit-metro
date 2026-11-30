# awesome-adafruit-metro

EspHub projects and firmware examples for Adafruit Metro ESP32 series.

## Supported Boards

| Board ID | Model | SoC | Flash | PSRAM |
|---|---|---|---|---|
| `adafruit/metro-esp32-s3` | Adafruit Metro ESP32-S3 | `esp32s3` | 16 MB (Quad) | Octal |

## Projects

| Slug | Name | Boards | EspHub Project ID |
|---|---|---|---|
| `rgb-blink` | Metro ESP32-S3 RGB Blink | `adafruit/metro-esp32-s3` | `62620221-aa54-4cd4-a891-d4f052cd7a93` |

## Local Validation & Build

```bash
npm run validate
npm test
python3 scripts/build.py --all --out dist
```

## Return to EspHub Bootloader

For an in-app **Return to EspHub Bootloader** action, include `eh_agent.h` and call `eh_enter_bootloader()` after `eh_agent_start()` succeeds. The device restarts on success. If the call returns an error, report it in the application.
