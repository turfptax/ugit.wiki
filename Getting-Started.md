# Getting Started

## First-Time Setup

After [[Installation|installing ugit]], you need to configure it with your WiFi and GitHub details. This only needs to be done once per device.

### Step 1: Create config

Connect to your board's REPL (via Thonny, mpremote, or serial terminal) and run:

```python
import ugit

ugit.create_config(
    ssid='YourWifiName',
    password='YourWifiPassword',
    user='your-github-username',
    repository='your-repo-name'
)
```

This saves your credentials to `/config.json` on the device. The file never leaves the device and is auto-protected from being deleted or overwritten during updates.

### Step 2: Test the connection

```python
ugit.wificonnect()
```

You should see:
```
WiFi connected: 192.168.1.100
```

### Step 3: Check for updates

```python
updates = ugit.check_for_updates(isconnected=True)
print(updates)
```

This shows what files are new, changed, or would be deleted — without downloading anything.

### Step 4: Pull all files

```python
ugit.pull_all(isconnected=True)
```

ugit will download changed files from your GitHub repo and reset the device.

## Automatic OTA Updates

The most common use case is checking for updates on every boot. Add this to your `boot.py`:

```python
# boot.py
import ugit
ugit.pull_all()
```

Every time the device powers on, it will:
1. Connect to WiFi (using credentials from config.json)
2. Fetch the repository file tree from GitHub
3. Compare SHA1 hashes of every file
4. Download only files that changed
5. Delete local files not in the repo (except protected files)
6. Reset the device

On the second boot (after the update), `pull_all()` will skip all files since nothing changed — this takes only a few seconds.

## Safe Updates with Backup

If you want extra safety, use `safe_pull_all()` instead:

```python
# boot.py
import ugit
ugit.safe_pull_all()
```

This does everything `pull_all()` does, but first:
- Checks if there's enough free storage for the backup + downloads
- Creates a backup of all current files to `/ugit.backup`
- If the update fails, you can recover with `ugit.restore()`

## Manual REPL Workflow

For interactive testing and development:

```python
import ugit

# Connect to WiFi
ugit.wificonnect()

# See what's on the device
ugit.storage_info()

# Preview changes without downloading
updates = ugit.check_for_updates(isconnected=True)
print('New files:', updates['new'])
print('Changed:', updates['changed'])
print('To delete:', updates['deleted'])

# Create a backup first
ugit.backup()

# Pull updates (don't auto-reset so we stay in REPL)
ugit.pull_all(isconnected=True, reset_after=False)
```

## Using Your Own WiFi Connection

If you manage WiFi yourself, pass `isconnected=True` to skip ugit's WiFi handling:

```python
import network

wlan = network.WLAN(network.STA_IF)
wlan.active(True)
wlan.connect('MySSID', 'MyPassword')

# Wait for connection...
import time
while not wlan.isconnected():
    time.sleep(1)

import ugit
ugit.pull_all(isconnected=True)
```

## Private Repositories

For private repos, create a [GitHub Personal Access Token](https://github.com/settings/tokens) with `repo` scope and add it to your config:

```python
ugit.create_config(
    ssid='YourWifi',
    password='YourPass',
    user='your-username',
    repository='private-repo',
    token='ghp_xxxxxxxxxxxxxxxxxxxx'
)
```

## Ignoring Files

To prevent ugit from deleting specific files on the device (like local data or logs):

```python
ugit.create_config(
    ssid='YourWifi',
    password='YourPass',
    user='your-username',
    repository='your-repo',
    ignore=['/data.json', '/mylog.txt']
)
```

The following files are always protected automatically:
- `/ugit.py` — ugit itself
- `/config.json` — your credentials
- `/ugit.backup` — backup file
- `/ugit_log.txt` — update log
