# Migration from v1.x

ugit v2.0 is a complete rewrite. This guide covers what changed and how to upgrade.

## Breaking Changes

| Feature | v1.x | v2.0 |
|---------|------|------|
| **Credentials** | Edit variables inside `ugit.py` | Stored in `/config.json` via `create_config()` |
| **WiFi** | `ugit.wificonnect(ssid, password)` required | `ugit.wificonnect()` reads from config |
| **Pull** | `ugit.pull_all()` re-downloads everything | Only downloads files with different SHA1 hashes |
| **Branch default** | Hardcoded to `master` | Configurable, defaults to `main` |
| **File writes** | Text mode (`'w'`) | Binary mode (`'wb'`) — fixes .mpy files |
| **Directory check** | `stat[8] == 0` | `stat[0] & 0x4000` — fixes zero-length files |
| **Module variables** | `ugit.user`, `ugit.repository`, etc. | Removed — use `create_config()` or pass as arguments |

## Step-by-Step Migration

### 1. Install v2.0

```python
import mip
mip.install("github:turfptax/ugit")
```

Or via mpremote:
```
python -m mpremote mip install "github:turfptax/ugit"
```

### 2. Create config.json

In v1.x you edited ugit.py directly:
```python
# OLD v1.x way — inside ugit.py
user = 'turfptax'
repository = 'my-project'
ssid = 'MyWifi'
password = 'MyPass'
```

In v2.0, run this once from the REPL:
```python
import ugit
ugit.create_config(
    ssid='MyWifi',
    password='MyPass',
    user='turfptax',
    repository='my-project'
)
```

### 3. Update your boot.py

**v1.x boot.py:**
```python
import ugit
ugit.pull_all()
```

**v2.0 boot.py (same!):**
```python
import ugit
ugit.pull_all()
```

The call is the same — but now it reads credentials from config.json instead of module variables.

### 4. Update any explicit calls

If you were passing credentials directly:

**v1.x:**
```python
ugit.wificonnect('MySSID', 'MyPass')
ugit.pull_all(isconnected=True)
```

**v2.0 (still works):**
```python
ugit.wificonnect('MySSID', 'MyPass')
ugit.pull_all(isconnected=True)
```

**v2.0 (better — use config):**
```python
ugit.wificonnect()
ugit.pull_all(isconnected=True)
```

## New Features to Try

After migrating, these new functions are available:

```python
# Check what changed without downloading
updates = ugit.check_for_updates()

# Safe update with backup
ugit.safe_pull_all()

# Backup and restore
ugit.backup()
ugit.restore()

# Check device storage
ugit.storage_info()

# View your config (passwords masked)
ugit.show_config()

# Update ugit itself
ugit.update()
```

## Removed Functions

These v1.x functions no longer exist:

| v1.x Function | v2.0 Equivalent |
|---------------|-----------------|
| `ugit.build_internal_tree()` | Internal only (`_build_internal_tree()`) |
| `ugit.parse_git_tree()` | Removed (tree parsing is built into `pull_all()`) |
| `ugit.is_directory()` | Internal only (`_is_directory()`) |

## Removed Module Variables

These v1.x global variables no longer exist:

| v1.x Variable | v2.0 Equivalent |
|---------------|-----------------|
| `ugit.user` | `config.json` field or `user=` parameter |
| `ugit.repository` | `config.json` field or `repository=` parameter |
| `ugit.ssid` | `config.json` field or `ssid=` parameter |
| `ugit.password` | `config.json` field or `password=` parameter |
| `ugit.internal_tree` | Returned by internal `_build_internal_tree()` |
| `ugit.git_tree` | Returned by `pull_git_tree()` |

## FAQ

**Q: Do I need to re-flash my device?**
No. Just install v2.0 and run `create_config()` once. Your other files are untouched.

**Q: Will my old boot.py still work?**
If your boot.py just calls `ugit.pull_all()`, it will work — but you need to run `create_config()` first since v2.0 doesn't read credentials from module variables.

**Q: What about my backup files from v1.x?**
v1.x backup files are not compatible with v2.0's `restore()`. Create a fresh backup with `ugit.backup()` after migrating.

**Q: I was using `master` as my branch. Does that still work?**
Yes. Set `branch='master'` in `create_config()`. The default changed to `main` to match GitHub's default, but `master` still works fine.
