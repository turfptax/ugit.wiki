# Troubleshooting

Common issues and solutions for ugit v2.0.

## WiFi Connection Issues

### OSError: -202 (DNS resolution failed)

```
OSError: -202
```

**Cause:** The device can't resolve the hostname (DNS failure).

**Solutions:**
- Check WiFi SSID and password in `show_config()`
- Move closer to the router
- Try resetting the device and reconnecting
- Use `mpremote mip install` from your PC instead (bypasses device DNS)

### WiFi connection timed out

```
OSError: WiFi connection timed out
```

**Cause:** WiFi didn't connect within 30 seconds.

**Solutions:**
- Verify SSID and password: `ugit.show_config()`
- Make sure the WiFi network is 2.4 GHz (most ESP32 boards don't support 5 GHz)
- Check if the router is reachable

## GitHub API Issues

### Branch not found

```
Exception: Branch "master" not found for user/repo
```

**Cause:** The branch name doesn't match. GitHub changed the default from `master` to `main`.

**Solution:**
```python
ugit.create_config(
    # ... your other settings ...
    branch='main'   # or 'master' if your repo uses that
)
```

### 403 Forbidden

**Cause:** GitHub rate limit (60 requests/hour for unauthenticated), or private repo without a token.

**Solutions:**
- For private repos, add a GitHub token: `ugit.create_config(token='ghp_xxx...')`
- For rate limits, wait an hour or add a token (5000 requests/hour)

### 404 Not Found

**Cause:** Repository doesn't exist, is private (without token), or username is wrong.

**Solution:** Verify settings with `ugit.show_config()` and check the repo URL on GitHub.

## File System Issues

### OSError: 20

```
OSError: [Errno 20] ENOTDIR
```

**Cause (v1.x):** Old ugit used file size to detect directories — zero-length files were misidentified as directories. This is fixed in v2.0.

**Solution:** Update to v2.0. The fix uses proper mode bit detection (`stat[0] & 0x4000`).

### Not enough space for backup

```
Not enough space for backup.
  Need: 48 KB, Free: 32 KB
```

**Cause:** The device doesn't have enough free flash to create the backup file.

**Solutions:**
- Delete unnecessary files from the device
- Use `ugit.storage_info()` to check space
- Use `pull_all()` instead of `safe_pull_all()` (skips the backup)

### UnicodeError on .mpy files

**Cause (v1.x):** Old ugit wrote files in text mode, which broke binary files like compiled `.mpy` modules. Fixed in v2.0 — files are now written in binary mode (`'wb'`).

**Solution:** Update to v2.0.

## Module Import Issues

### AttributeError: 'module' object has no attribute '__version__'

```python
>>> import ugit
>>> ugit.__version__
AttributeError: 'module' object has no attribute '__version__'
```

**Cause:** You're running v1.x, not v2.0.

**Solution:** Install v2.0:
```
python -m mpremote mip install "github:turfptax/ugit" --target /lib
```

### Old version loaded after update

**Cause:** MicroPython caches imported modules in RAM. Even if the file on disk changed, `import ugit` uses the cached version.

**Solution:** Hard reset the device after updating:
```python
import machine
machine.reset()
```

Or unplug and replug the USB cable.

### Module not found

```
ImportError: no module named 'ugit'
```

**Cause:** `ugit.py` is not in a location MicroPython searches.

**Solution:** Make sure `ugit.py` is at `/lib/ugit.py` or `/ugit.py`:
```python
import os
print(os.listdir('/lib'))  # Should include 'ugit.py'
```

## mip Install Issues

### Installing old version from a branch

**Cause:** `mip.install("github:user/repo")` always pulls from the default branch (main/master), regardless of which branch's `package.json` you reference.

**Solution for testing branches:** Use the full raw URL:
```
python -m mpremote mip install "https://raw.githubusercontent.com/user/repo/branch-name/package.json"
```

And make sure the URLs inside `package.json` also point to the correct branch.

### Branch names with slashes

```
python -m mpremote mip install "github:user/repo" --version "dev/feature"
```

**Cause:** mip can't parse branch names containing `/`.

**Solution:** Use the full raw URL method instead:
```
python -m mpremote mip install "https://raw.githubusercontent.com/user/repo/dev/feature/package.json"
```

## Memory Issues

### MemoryError or ENOMEM

**Cause:** ESP32 has limited RAM (~200 KB). Large repositories with many files can exceed available memory during the GitHub API tree fetch.

**Mitigations:**
- Keep your repository small (fewer files = less memory for the tree)
- Avoid running ugit while connected to a REPL session (serial connection uses RAM)
- Power the device from battery/wall instead of USB during updates
- Close the serial monitor before running updates

### Device resets during update

**Cause:** Usually a watchdog timer or memory issue.

**Solutions:**
- Use `safe_pull_all()` so you have a backup to recover from
- If the device is in a boot loop, connect via Thonny and run `ugit.restore()`
- As a last resort, re-flash the MicroPython firmware

## Recovery

### Restoring from backup

If an update went wrong and you have a backup:

```python
import ugit
ugit.restore()
import machine
machine.reset()
```

### Device in a boot loop

If `boot.py` calls `ugit.pull_all()` and something fails repeatedly:

1. Connect via Thonny (it can interrupt boot.py)
2. Delete or rename boot.py:
   ```python
   import os
   os.rename('boot.py', 'boot.py.bak')
   ```
3. Reset the device
4. Fix the issue, then restore boot.py
