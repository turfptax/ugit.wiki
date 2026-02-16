# ugit — MicroPython OTA Updates from GitHub

ugit keeps your MicroPython boards (ESP32, ESP8266, etc.) in sync with a GitHub repository over WiFi. Push code to GitHub, and your devices pull the updates automatically.

Created by [TURFPTAx](https://github.com/turfptax) for the [OpenMuscle project](https://openmuscle.org).

## Features

- **Hash-based incremental updates** — only downloads files that actually changed
- **Secure config** — WiFi passwords and tokens stored on-device in `/config.json`, never in your code
- **Safe updates** — checks storage space and backs up before updating
- **Rollback** — restore from backup if an update goes wrong
- **Update detection** — preview what changed before downloading
- **mip installable** — `mip.install("github:turfptax/ugit")`

## Quick Install

**On-device (with WiFi):**
```python
import mip
mip.install("github:turfptax/ugit")
```

**Via mpremote (USB):**
```
python -m mpremote mip install "github:turfptax/ugit"
```

## Quick Start

**One-time setup** (via REPL or Thonny):
```python
import ugit
ugit.create_config(
    ssid='YourWifi',
    password='YourPassword',
    user='your-github-username',
    repository='your-repo'
)
```

**In your boot.py or main.py** (safe to commit — no secrets):
```python
import ugit
ugit.pull_all()
```

That's it. Your device will connect to WiFi, compare file hashes with GitHub, download only what changed, and reset.

## Wiki Pages

- [[Installation]] — Install methods and verification
- [[Getting Started]] — First-time setup and usage examples
- [[API Reference]] — Complete function reference
- [[Configuration]] — config.json fields and security
- [[Migration from v1]] — Upgrading from ugit v1.x
- [[Troubleshooting]] — Common errors and solutions

## Links

- [GitHub Repository](https://github.com/turfptax/ugit)
- [OpenMuscle Project](https://openmuscle.org)
- [Issues & Feature Requests](https://github.com/turfptax/ugit/issues)
