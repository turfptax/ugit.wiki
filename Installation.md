# Installation

## Using mip (Recommended)

`mip` is MicroPython's built-in package manager.

### On-device (WiFi required)

Connect to your board's REPL and run:

```python
import mip
mip.install("github:turfptax/ugit")
```

This downloads `ugit.py` to your device's `/lib` directory.

### Via mpremote (USB)

If your board is connected via USB, install from your computer:

```
python -m mpremote mip install "github:turfptax/ugit"
```

To install to a specific directory:

```
python -m mpremote mip install "github:turfptax/ugit" --target /lib
```

## Manual Install

Download `ugit.py` from the [GitHub repository](https://github.com/turfptax/ugit) and copy it to your board:

**Using mpremote:**
```
python -m mpremote cp ugit.py :/lib/ugit.py
```

**Using Thonny:** Open `ugit.py` in Thonny and save it to the device at `/lib/ugit.py` or `/ugit.py`.

## Verify Installation

Connect to the REPL and run:

```python
import ugit
print(ugit.__version__)
```

You should see:
```
2.0.0
```

## Where Files Go

MicroPython searches these locations when you `import ugit`:

1. `/lib/ugit.py` — the standard library location (mip installs here)
2. `/ugit.py` — the root of the filesystem

Either location works. If ugit exists in both, `/lib` takes priority.

## Requirements

- MicroPython v1.20+ (for `mip` support)
- WiFi-capable board (ESP32, ESP8266, Pico W, etc.)
- `urequests` module (included in most MicroPython firmware)

## Updating ugit

To update ugit itself to the latest version:

```python
import ugit
ugit.update()
```

This downloads the latest `ugit.py` from the main branch. Reset the device afterward to use the new version.
