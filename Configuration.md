# Configuration

ugit v2.0 stores all credentials in `/config.json` on the device filesystem. This replaces the v1.x approach of editing variables inside `ugit.py`.

## config.json Format

```json
{
    "ssid": "YourWifiName",
    "password": "YourWifiPassword",
    "user": "github-username",
    "repository": "repo-name",
    "branch": "main",
    "token": "",
    "ignore": []
}
```

## Fields

| Field | Required | Default | Description |
|-------|----------|---------|-------------|
| `ssid` | Yes | `""` | WiFi network name |
| `password` | Yes | `""` | WiFi password |
| `user` | Yes | `""` | GitHub username or organization |
| `repository` | Yes | `""` | GitHub repository name |
| `branch` | No | `"main"` | Branch to pull from |
| `token` | No | `""` | GitHub personal access token (for private repos) |
| `ignore` | No | `[]` | List of file paths to never delete or overwrite |

## Creating the Config

Use the REPL or Thonny — never create config.json by hand in your repo:

```python
import ugit
ugit.create_config(
    ssid='HomeWifi',
    password='MyPassword',
    user='turfptax',
    repository='my-project'
)
```

## Viewing the Config

```python
ugit.show_config()
```

Output (passwords are masked):
```
  ssid: HomeWifi
  password: MyP*******
  user: turfptax
  repository: my-project
  branch: main
  token:
  ignore: []
```

## Updating the Config

Call `create_config()` again with the new values. It overwrites the entire file:

```python
ugit.create_config(
    ssid='NewWifi',
    password='NewPassword',
    user='turfptax',
    repository='different-repo',
    branch='develop'
)
```

## The ignore Field

Use `ignore` to protect files on the device that aren't in your GitHub repo:

```python
ugit.create_config(
    ssid='MyWifi',
    password='MyPass',
    user='turfptax',
    repository='my-project',
    ignore=['/data.json', '/calibration.dat', '/logs/sensor.log']
)
```

Paths should be absolute (starting with `/`). These files will never be deleted by `pull_all()` even though they don't exist in the GitHub repo.

## Auto-Protected Files

ugit automatically protects these files regardless of your `ignore` list:

| File | Reason |
|------|--------|
| `/ugit.py` | Prevents ugit from deleting itself |
| `/config.json` | Protects your credentials |
| `/ugit.backup` | Preserves your backup |
| `/ugit_log.txt` | Keeps the update log |

You don't need to add these to your `ignore` list — they're always protected.

## How Config Resolution Works

Every ugit function accepts explicit arguments that override config.json. This is useful for one-off operations:

```python
# Uses config.json for everything
ugit.pull_all()

# Uses config.json but overrides the branch
ugit.pull_all(branch='develop')

# Ignores config.json entirely
ugit.pull_all(
    user='other-user',
    repository='other-repo',
    ssid='DifferentWifi',
    password='DifferentPass'
)
```

Priority: **explicit argument > config.json > default value**

## GitHub Personal Access Token

For private repositories, you need a [GitHub Personal Access Token](https://github.com/settings/tokens):

1. Go to GitHub > Settings > Developer settings > Personal access tokens
2. Generate a new token with `repo` scope
3. Add it to your config:

```python
ugit.create_config(
    ssid='MyWifi',
    password='MyPass',
    user='turfptax',
    repository='private-repo',
    token='ghp_xxxxxxxxxxxxxxxxxxxx'
)
```

## Security Notes

**Why is the password stored in plain text?**

MicroPython devices (ESP32, ESP8266, etc.) don't have a secure keychain, encrypted storage, or hardware security module. The only option is to store credentials in a file on the device's flash filesystem. ugit mitigates this by:

- **Auto-protecting** `/config.json` from being synced or deleted
- **Masking** passwords in `show_config()` output
- **Adding** `config.json` to `.gitignore` so it can't be accidentally committed
- **Warning** users to never commit config.json to their repository

**Best practices:**
- Run `create_config()` from the REPL, never put credentials in source files
- Never commit `config.json` to any git repository
- Use a GitHub token with minimal scope (just `repo` read access)
- If a device is compromised, revoke the GitHub token immediately
