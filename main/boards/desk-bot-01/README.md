# Desk Bot 01 (ESP32-S3 robot car)

Vendor robot car based on an ESP32-S3-WROOM-1 N16R8 development board. This
board definition reconstructs the hardware from the vendor wiring diagram and
BOM; the vendor's original `compact_wifi_board.cc` was not available.

> **Naming history:** this board was named `qebabe-xiaoche` until 2026-11-09.
> The old name and board identity are preserved only in
> `my_exploration/.archive/` and the historical build log.

## Hardware

| Function | Pin / part |
|---|---|
| MCU | ESP32-S3-WROOM-1 N16R8, 16 MB flash, 8 MB PSRAM |
| USB | CH343 UART port + native USB-C port |
| Microphone | INMP441, I2S |
| Amplifier | MAX98357, I2S |
| Speaker | 2415 8 Ω 1 W cavity speaker |
| Display | SSD1306 OLED 128x64, I2C |
| Buttons | BOOT, Volume+, Volume- (optional panel) |
| Motor driver | L298N, 4 inputs |
| Motors | 2x N20 3 V 30 rpm gear motors |
| Lamp | No separate lamp; the 7-LED WS2812 strip is the only light |
| Status LEDs | 7x WS2812 strip on GPIO38 |
| Power | 1S battery + protection + 3-pin switch + 5 V boost |

Status LED colors: off when idle, green while listening, blue while
speaking/notifying. Other states keep the upstream `CircularStrip` effects
(blue while booting, Wi-Fi configuring, or connecting; green blink while
activating or upgrading). `self.rgb_led.set_color` / `self.lamp.*` override these
until `self.rgb_led.restore_default_idle`.

## Pin map

| Signal | GPIO |
|---|---|
| INMP441 `WS` | 4 |
| INMP441 `SCK` | 5 |
| INMP441 `SD` | 6 |
| MAX98357 `DIN` | 7 |
| MAX98357 `BCLK` | 15 |
| MAX98357 `LRC` | 16 |
| OLED `SDA` | 41 |
| OLED `SCL` | 42 |
| Button `BOOT` | 0 |
| Button `Volume+` | 40 |
| Button `Volume-` | 39 |
| L298N `IN1` | 12 |
| L298N `IN2` | 13 |
| L298N `IN3` | 14 |
| L298N `IN4` | 21 |
| Lamp output (vendor firmware, not populated) | 18 |
| WS2812 strip (7 LEDs) | 38 |

These pins were verified by disassembling the working vendor `xiaozhi` 2.1.0
application image (`InitMotorPwm` configures LEDC channels 0-3 on GPIO 12, 13,
14, 21; `LampController` is constructed with GPIO 18) and by the vendor boot
log (`WS2812 RGB LED (GPIO38) ... 7 LEDs`). The vendor diagram/BOM's
`IN1=GPIO11`, `LED=GPIO8` mapping does not match this hardware revision.

The vendor firmware uses 20 kHz LEDC PWM at 10-bit resolution with a 50 ms
ramp; the board code uses the same frequency and resolution.

The firmware drives only the L298N `IN1`–`IN4` inputs, matching the vendor
firmware. On a stock L298N module the `ENA`/`ENB` jumper caps connect the
enable pins to 5 V; if the robot already moved with the vendor firmware, those
jumpers are already installed and no change is needed. If the motors do not
move after reflashing, check that the `ENA`/`ENB` jumpers are still in place
(or that both pins are tied high).

## Self-hosted server

This variant points the firmware at the local **standalone** `xiaozhi-server`
stack:

```text
CONFIG_OTA_URL="http://192.168.1.6:8003/xiaozhi/ota/"
```

The OTA endpoint is served by `xiaozhi-server` itself on port `8003`
(standalone deployment; there is no manager-api). The robot gets
`ws://192.168.1.6:8000/xiaozhi/v1/` from `server.websocket` in
`main/xiaozhi-server/data/.config.yaml`. If the server host or LAN IP changes,
update `CONFIG_OTA_URL` here and `server.websocket` / `vision_explain` in
`data/.config.yaml`, then rebuild and reflash.

Start the stack from `/Users/wenwu/work/apps/deskbot/server`:

```sh
my_explorations/standalone/standalone.sh up
my_explorations/standalone/standalone.sh status
```

Firmware built before this change has `:8002` compiled in. Until it is
reflashed with the `:8003` URL, it can use the OTA compatibility proxy
(`ota-proxy.sh`) for that boot:

```sh
WITH_OTA_PROXY=1 my_explorations/standalone/standalone.sh up
```

## Build

```sh
python3 scripts/build.py --list-boards
python3 scripts/build.py desk-bot-01 --name desk-bot-01
```

Then flash over the CH343 UART port:

```sh
idf.py -p /dev/cu.usbmodemXXXX flash
idf.py -p /dev/cu.usbmodemXXXX monitor
```

If `idf.py` reports a `python` vs `python3` environment mismatch, flash the
individual images directly. This also preserves NVS and the `id` partition:

```sh
python3 -m esptool --chip esp32s3 -p /dev/cu.usbmodemXXXX -b 230400 \
  --before default-reset --after hard-reset \
  write-flash --flash-mode dio --flash-size 16MB --flash-freq 80m \
  0x0 build/bootloader/bootloader.bin \
  0x8000 build/partition_table/partition-table.bin \
  0xd000 build/ota_data_initial.bin \
  0x20000 build/xiaozhi.bin \
  0x801000 build/generated_assets.bin
```

Do not flash `build/merged-binary.bin` at `0x0`; it can overwrite the `id`
partition and NVS.

## Partition layout

This board keeps the vendor partition layout, including the custom `id`
partition at `0x800000`:

| Partition | Offset | Size |
|---|---|---|
| `nvs` | `0x9000` | 16 KB |
| `otadata` | `0xd000` | 8 KB |
| `phy_init` | `0xf000` | 4 KB |
| `ota_0` | `0x20000` | ~4 MB |
| `ota_1` | `0x410000` | ~4 MB |
| `id` | `0x800000` | 4 KB |
| `assets` | `0x801000` | ~8 MB |

**Preserve the `id` partition.** It contains the vendor device ID used by the
activation/license service. `idf.py flash` writes individual images and does
not erase it. A merged image written at `0x0` may overwrite it; keep the full
16 MB backup described in `my_exploration/robot/hardware.md` and restore the
partition if needed.

The upstream XiaoZhi firmware does not implement the vendor's
`espdeviceverifyservice.ytqhz.com` license check, so this board code preserves
the `id` partition but does not read it. Use the vendor firmware/backup if you
need the original activation flow.

## MCP tool console over HTTP

`McpHttpConsole` (`main/boards/common/mcp_http_console.{h,cc}`) serves a
browser console on port 81 and is started from `StartNetwork()` even when no
camera is attached:

```text
http://Xiaozhi-CE50:81/          controls generated from tools/list
http://Xiaozhi-CE50:81/mcp       JSON-RPC POST endpoint
http://Xiaozhi-CE50:81/snapshot  receiver for self.screen.snapshot
http://Xiaozhi-CE50:81/snapshot.jpg
```

It reuses the real `McpServer`, so every tool (including the 7 user-only ones)
can be exercised without the LLM or the xiaozhi server. Long tools return
`202` and the page polls `/mcp/result?id=N`; that keeps the HTTP task free
while `self.screen.snapshot` posts its JPEG back to the same server. There is
no authentication: LAN use only.

## Camera snapshot over HTTP

Besides the `self.camera.take_photo` MCP tool (which returns the photo to the
server for the main conversation, or to the opt-in legacy VLM tool), the board
serves the camera directly on the LAN:

```text
http://Xiaozhi-CE50/           one-button viewer page
http://Xiaozhi-CE50/photo.jpg  take one photo, get a JPEG (?q=1..95)
```

`Xiaozhi-CE50` is the DHCP hostname derived from the Wi-Fi MAC, so it survives
IP changes. The numeric lease is not stable (it moved from `192.168.1.13` to
`192.168.1.5` on 2026-11-14). For a fixed address, reserve the MAC
`1c:29:04:3e:ce:50` on the router; otherwise look it up by MAC with
`arp -an | grep -i 1c:29:04:3e:ce:50` or in the router's client list.

`CameraHttpServer` (`main/boards/common/camera_http_server.{h,cc}`) is started
from `StartNetwork()` and answers a GET by calling `Capture()` and then
`Camera::WriteJpeg()`. Nothing is uploaded anywhere, so it also works with
the xiaozhi server stopped. Each request costs the ~1.2 s UVC stream start plus
the 1 s auto-exposure settle; the stream closes again right after the capture
(`CONFIG_XIAOZHI_CAMERA_UVC_STREAM_IDLE_SEC=0`). No polling: the page captures
only when the button is pressed.

## Known limitations

- The S3 2.1.0 motor tool names are implemented: `self.motor.move_forward`,
  `move_backward`, `spin_around`, `turn_left`, `turn_right`, `quick_forward`,
  `quick_backward`, `wiggle`, `dance`, `stop`, plus `self.motor.drive` and a
  simple `self.car.act`.
- The newer C3 2.2.x `self.motor.sequence` / `self.car.act` action-sequence
  system is not present in the S3 2.1.0 dump and is not replicated here.
- Fall detection for `move_forward` / `quick_forward` is not implemented because
  this unit has no edge/distance sensor.
- The vendor's advanced `self.rgb_led.*` effects are not replicated. The
  on-board 7-LED WS2812 strip is the status LED and is also controllable through
  `self.lamp.*` and `self.rgb_led.set_color/turn_off/restore_default_idle`.
- The vendor firmware was built with ESP-IDF `v5.5.2-dirty`; this repo targets
  ESP-IDF 6.x. Expect minor API/behavior differences.
- The OLED orientation (`DISPLAY_MIRROR_X/Y`) may need adjusting for the
  actual enclosure.
- There is no separate lamp on this unit. The `self.lamp.*` and
  `self.rgb_led.*` tools drive the 7-LED WS2812 strip; the vendor's GPIO18 lamp
  output is still driven for compatibility.
- Motors do not turn below roughly 60 % duty with the L298N on this rail, so
  non-zero speed commands are mapped into 60-100 % duty.
- No LiDAR/VL53L0X or built-in camera. External USB UVC camera support is
  compiled in (`CONFIG_ESP_VIDEO_ENABLE_USB_UVC_VIDEO_DEVICE=y`); see
  `my_exploration/camera/README.md`.
