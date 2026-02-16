# API Reference

ugit v2.0 — All functions, parameters, and examples.

## Configuration

### `create_config()`

Save credentials to `/config.json` on the device.

```python
ugit.create_config(
    ssid='',           # WiFi network name
    password='',       # WiFi password
    user='',           # GitHub username
    repository='',     # GitHub repository name
    branch='main',     # Branch to pull from
    token='',          # GitHub personal access token (optional)
    ignore=None        # List of file paths to never touch (optional)
)
```

Run this once via REPL or Thonny. The config file stays on the device and is never synced to GitHub.

**Example:**
```python
ugit.create_config(
    ssid='HomeWifi',
    password='secret123',
    user='turfptax',
    repository='my-esp-project',
    ignore=['/data.json']
)
```

---

### `show_config()`

Display the current config with passwords masked.

```python
ugit.show_config()
```

**Output:**
```
  ssid: HomeWifi
  password: sec*******
  user: turfptax
  repository: my-esp-project
  branch: main
  token:
  ignore: ['/data.json']
```

---

## WiFi

### `wificonnect()`

Connect to WiFi. Returns the WLAN object.

```python
wlan = ugit.wificonnect(ssid=None, password=None)
```

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `ssid` | str | None | WiFi name. If omitted, reads from config.json |
| `password` | str | None | WiFi password. If omitted, reads from config.json |

**Returns:** `network.WLAN` object

**Raises:** `ValueError` if no credentials available, `OSError` if connection times out (30s).

**Example:**
```python
# Using config.json
wlan = ugit.wificonnect()

# Explicit credentials
wlan = ugit.wificonnect(ssid='MyWifi', password='MyPass')
```

---

## Update Functions

### `pull_all()`

Sync device filesystem with a GitHub repository. Only downloads files whose SHA1 hash differs from the local copy. Deletes local files not present in the repo (except ignored files).

```python
log = ugit.pull_all(
    user=None,          # GitHub username
    repository=None,    # Repository name
    branch=None,        # Branch (default: 'main')
    token=None,         # Access token for private repos
    ssid=None,          # WiFi SSID
    password=None,      # WiFi password
    ignore=None,        # Extra paths to protect
    isconnected=False,  # True if already on WiFi
    reset_after=True    # Reset device after update
)
```

All parameters are optional if `config.json` exists. Explicit arguments override config values.

**Returns:** List of log strings describing what happened.

**Example:**
```python
# Simple (uses config.json)
ugit.pull_all()

# Already connected, don't reset
log = ugit.pull_all(isconnected=True, reset_after=False)
```

---

### `safe_pull_all()`

Like `pull_all()`, but with pre-flight safety checks. Same parameters as `pull_all()`.

```python
log = ugit.safe_pull_all()
```

Before updating, it:
1. Checks available storage space
2. Estimates download size and backup size
3. Verifies enough free space for both
4. Creates a backup to `/ugit.backup`
5. Runs the update
6. If the update fails, prints restore instructions

**Returns:** List of log strings, or `None` if pre-flight checks failed.

**Example:**
```python
# Safe update with backup
ugit.safe_pull_all()

# If something goes wrong, restore:
ugit.restore()
```

---

### `check_for_updates()`

Preview what would change without downloading anything.

```python
result = ugit.check_for_updates(
    user=None,
    repository=None,
    branch=None,
    token=None,
    ignore=None,
    isconnected=False,
    ssid=None,
    password=None
)
```

**Returns:** Dict with three lists:
```python
{
    'new': ['/newfile.py'],        # Files on GitHub but not on device
    'changed': ['/main.py'],       # Files with different hashes
    'deleted': ['/old_file.py']    # Files on device but not on GitHub
}
```

**Example:**
```python
ugit.wificonnect()
updates = ugit.check_for_updates(isconnected=True)

if updates['new'] or updates['changed'] or updates['deleted']:
    print('Updates available!')
    ugit.pull_all(isconnected=True)
else:
    print('Everything is up to date.')
```

---

### `update()`

Update ugit.py itself to the latest version from the main branch.

```python
ugit.update(token=None)
```

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `token` | str | None | Access token. If omitted, reads from config.json |

**Example:**
```python
ugit.update()
# Reset device to use the new version
import machine
machine.reset()
```

---

## File Operations

### `pull()`

Download a single file from a raw GitHub URL.

```python
data = ugit.pull(filepath, raw_url, token='')
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `filepath` | str | Destination path on device (e.g., `/main.py`) |
| `raw_url` | str | Full raw GitHub URL |
| `token` | str | Access token (optional) |

**Returns:** The raw file content (bytes).

Creates parent directories automatically.

---

### `pull_git_tree()`

Fetch the full recursive file tree from the GitHub API.

```python
tree = ugit.pull_git_tree(user, repository, branch='main', token='')
```

**Returns:** Dict containing the GitHub tree API response with a `'tree'` key listing all files and directories.

**Raises:** `Exception` if the branch is not found.

---

## Backup & Restore

### `backup()`

Backup all files on the device to `/ugit.backup`.

```python
count = ugit.backup(ignore=None)
```

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `ignore` | list | None | Extra paths to skip (auto-protected files are always skipped) |

**Returns:** Number of files backed up, or `-1` if not enough storage space.

**Example:**
```python
count = ugit.backup()
print('Backed up %d files' % count)
```

---

### `restore()`

Restore files from `/ugit.backup`.

```python
success = ugit.restore(ignore=None)
```

**Returns:** `True` if restore completed, `False` if no backup found or invalid format.

**Example:**
```python
# After a bad update
ugit.restore()

# Then reset to use restored files
import machine
machine.reset()
```

---

## Utilities

### `storage_info()`

Print human-readable storage info and return the values.

```python
info = ugit.storage_info()
```

**Returns:** Dict with bytes values:
```python
{'total': 4194304, 'free': 3145728, 'used': 1048576}
```

**Output:**
```
Storage: 4096 KB total, 1024 KB used, 3072 KB free (75% free)
```

---

## Constants

| Constant | Value | Description |
|----------|-------|-------------|
| `__version__` | `'2.0.0'` | ugit version string |
| `_CONFIG_PATH` | `'/config.json'` | Config file location |
| `_GITHUB_API` | `'https://api.github.com/repos'` | GitHub API base URL |
| `_GITHUB_RAW` | `'https://raw.githubusercontent.com'` | GitHub raw content URL |

## Auto-Protected Files

These files are never deleted or overwritten by `pull_all()`:

| File | Purpose |
|------|---------|
| `/ugit.py` | ugit itself |
| `/config.json` | Your credentials |
| `/ugit.backup` | Backup file |
| `/ugit_log.txt` | Update log |
