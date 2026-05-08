# VOBOT D1 Getting Started Reference

This reference condenses the VOBOT D1 developer getting started page so it can be used quickly while generating apps, deploying them, and troubleshooting issues.

## 1. Prerequisites

You need:
- a Mini Dock / VOBOT D1 device
- a Windows, macOS, or Linux computer
- a USB-C data cable
- Thonny

## 2. Device Setup

1. Enable **Developer Mode** in the device settings.
2. After enabling it, power-cycle the device so developer mode takes effect.
3. Connect the device to the computer with a USB cable.
4. In Thonny, select the ESP32 connection.
5. Open the Files view to manage files on the device.

## 3. App Directory Rules

Each app should use its own folder.

Recommended structure:

```text
my-app/
├── __init__.py
└── resources/
    ├── icon.png
    └── other-assets...
```

Place all bundled assets inside `resources/`.

## 4. Most Important Path Constraint

The platform renames the app directory to match the value of `NAME`.

Because of that, asset paths must use the device path format:

```python
f"A:apps/{NAME}/resources/icon.png"
```

You can generalize it as:

```text
A:apps/{APP NAME}/resources/...
```

Do not rely on the local temporary folder name used during generation, or asset references may break after upload.

## 5. Key Code Pattern From The Reference

The page shows core code like this:

```python
import lvgl as lv

NAME = "Hello World"
scr = None
label = None
counter = 0

async def on_running_foreground():
    global counter
    counter += 1
    label.set_text('Hello World ' + str(counter))

async def on_stop():
    global scr
    print('on stop')
    scr.clean()
    del scr

async def on_start():
    global scr, label
    print('on start')
    scr = lv.obj()
    label = lv.label(scr)
    label.set_text('Hello World')
    label.center()
    lv.scr_load(scr)
```

Notes:
- `on_start()`: initialize the screen
- `on_running_foreground()`: run periodically in the foreground; the page notes it is triggered about every 200 ms
- `on_stop()`: clean up resources when the app stops

## 6. Deployment Method

There is no separate packaging step.

To install an app:
- use the board-side Files view in Thonny
- copy the entire app folder into the device `apps` directory

## 7. Uninstall Method

When uninstalling:
- delete only the target app folder
- do not delete the `apps` directory itself

## 8. Restart After Upload

After uploading or deleting an app, press:

```text
Ctrl+D
```

This restarts or resumes program execution on the device.

## 9. Debugging

After connecting in developer mode, you can inspect logs in Thonny.

The page notes that:
- device-side errors are printed to the log
- logs can be used to locate problems
- Thonny can also show flash usage and remaining space

## 10. Checklist For Generated Code

Before and after generating a VOBOT D1 app, check:
- whether `NAME` is defined
- whether the entry file is `__init__.py`
- whether assets are placed under `resources/`
- whether all asset paths are based on `A:apps/{NAME}/resources/...`
- whether upload instructions mention the `apps` directory
- whether the user is reminded to press `Ctrl+D`
- whether debugging points the user to Thonny logs

## 11. Verified BLE NUS Notes From Local Probe Repos

These notes come from the local VOBOT D1 BLE NUS probe and probe-upload projects. Treat them as the verified baseline for BLE JSON control, probing, and approval UI behavior.

### BLE identity

- device name: `Claude D1 Buddy`
- example app names: `Claude BLE Buddy`, `Claude BLE Probe`
- NUS service UUID: `6e400001-b5a3-f393-e0a9-e50e24dcca9e`
- RX characteristic UUID: `6e400002-b5a3-f393-e0a9-e50e24dcca9e`
- TX characteristic UUID: `6e400003-b5a3-f393-e0a9-e50e24dcca9e`

### Stable BLE implementation decisions

- Use raw `bluetooth.BLE()` for the known-good RX path.
- Do not use the old `aioble.Characteristic(...).written()` RX path for this baseline.
- Register the NUS service with `gatts_register_services()` only once per VM lifecycle.
- Cache the BLE object and RX/TX handles in `builtins` so app re-entry can reuse them.
- Use `_IRQ_GATTS_WRITE` plus `gatts_read(rx_handle)` for RX.
- Use `gatts_notify()` for TX.
- Set the RX characteristic buffer to `1024` bytes in append mode when possible.
- During normal app stop, disconnect active centrals, stop advertising, clear IRQ handlers, and clean UI state.
- Do not call `ble.active(False)` during normal app stop for this baseline.
- Repeated GATT registration can freeze the app or create service-busy behavior such as `ERR 16`.

### Advertising constraints

- Set `gap_name` before starting advertising.
- Prefer primary/name-only advertising with payload under 31 bytes.
- Let the central discover the NUS service through GATT discovery after it connects.
- Assume only one central should be connected at a time.
- If the device appears as `ESP32`, check the GAP name setup and fully restart after upload.

### Wire protocol

- Use newline-delimited UTF-8 JSON over NUS.
- RX should accumulate bytes until a full line is available.
- Split received data on `\n` or `\r`.
- Decode each complete line as UTF-8 and parse it as JSON.
- TX should JSON-encode each response and append `\n`.
- Chunk notifications at about `100` bytes.

### Supported command and approval shapes

Common incoming commands:
- `{"cmd":"status"}` returns a structured status ack.
- `name`, `owner`, and `unpair` can return simple `ok: true` acks.
- JSON containing `prompt.id` activates approval UI mode.

Status responses should include fields such as:
- `ack`
- `ok`
- `n`
- `data`

Approval responses use:

```json
{"cmd":"permission","id":"<prompt id>","decision":"once"}
```

or:

```json
{"cmd":"permission","id":"<prompt id>","decision":"deny"}
```

### Button mapping

- rotate left / left key: `19`
- rotate right / right key: `20`
- enter / press key: `10`
- back key: `27`
- duplicate/system back key: `411`, ignore it

In approval mode, rotation toggles approve/deny and press confirms the selected decision. Without an active prompt, press can send a status response.

### Screen and UI behavior

- Prefer `peripherals.screen.screen_resolution` when available.
- Use `320x240` as the active baseline fallback resolution.
- Treat the older `240x135` fallback from broken diagnostics as historical, not the default for new code.
- Size LVGL labels from the available screen width.
- Use circular scrolling for long text.
- Known usable fonts include `font_ascii_bold_22`, `font_ascii_18`, and `font_ascii_14`.

### Verified test workflows

- Web Bluetooth test: serve the probe folder with `python3 -m http.server 8844`, then open `web_ble_test.html` from the local server.
- Python/Bleak probe: run `.venv-ble/bin/python -u d1_ble_probe.py` from the probe project.
- Claude Code wrapper: run `run_claude_d1_buddy.sh` from the probe project.
- On macOS, run Bluetooth/CoreBluetooth probes from Terminal or iTerm when permission prompts matter; automation subprocesses can hit TCC permission issues.
- For Claude Code approval control, AppleScript/System Events successfully injected selected CLI responses into Terminal. Raw PTY byte writes were not reliable.

### Not verified by these local projects

Do not claim these are supported by the verified baseline unless a separate device test proves them:
- BLE OTA
- BLE file upload
- chunk retransmission protocol
- measured BLE throughput tuning
