# usquectl

**English** | [繁體中文](README.zh-Hant.md)

A zero-dependency Zsh management script for running [usque](https://github.com/Diniboy1123/usque) (Cloudflare WARP MASQUE SOCKS5 proxy) reliably as a macOS `launchd` user service—with built-in, zero-downtime automatic log rotation.

---

## Why `usquectl`?

Running `usque socks --always-reconnect` directly under macOS `launchd` has a few operational rough edges:

- `launchd` opens log files in append mode (`O_APPEND`) and never rotates or truncates them, causing logs to grow indefinitely over time.
- Deleting or renaming a log file while `usque` is running does not free disk space because `launchd` continues holding the open file descriptor.
- Raw `launchctl` commands are verbose and prone to race conditions (`bootout` → `bootstrap`) or accidentally restarting an already-running proxy.

`usquectl` wraps the full lifecycle into a single self-contained `/bin/zsh` script with safe `launchd` management, unified logging, automatic `copytruncate` + `gzip` rotation, external configuration, and clean diagnostics.

---

## Features

- **macOS `launchd` Service Management**
  - Installs and manages `com.user.usque` (`RunAtLoad`, `KeepAlive`, `ThrottleInterval=5`) in the user GUI domain (`gui/$UID`).
  - Automatically removes macOS quarantine xattrs from the `usque` binary on install.
  - Waits for asynchronous `launchctl bootout` completion to avoid `Bootstrap failed: 5` race conditions.
  - Idempotent `start` (will not kill or reconnect an already-running proxy) and config-reloading `restart`.
  - XML-escaped, `plutil -lint`-validated atomic `.plist` generation (skipping redundant writes when unchanged).
- **High-Performance Zero-Fork Design**
  - Powered by built-in `zsh/stat` (`zstat`), `zsh/datetime` (`$EPOCHSECONDS`, `strftime`), native Zsh floating-point math, and `REPLY`-based helpers—eliminating external `awk`, `stat`, `date`, `cat`, and `id` subprocesses and `$(...)` subshells.
  - Uses lazy single-table i18n loading so the hourly background `logs rotate --quiet` check exits in **< 2 ms with zero forks** whenever the active log is under threshold.
  - Queries `launchd` in a single `launchctl print` pass and scopes port checks to `lsof -a -p <PID>` before falling back to full port scans.
  - Leverages macOS APFS Copy-on-Write (`cp -c` / `clonefile`) for instant, zero-I/O log snapshots during rotation (with automatic `cp -p` fallback on non-APFS volumes).
- **Automatic Zero-Downtime Log Rotation (No `sudo` Required)**
  - Merges `stdout` and `stderr` into a single `usque.log`.
  - Installs a companion background LaunchAgent (`com.user.usque.logrotate`, `ProcessType=Background`, `LowPriorityBackgroundIO=true`) that checks log size periodically (default: hourly) via the `< 2 ms` zero-fork fast path.
  - Uses **APFS CoW snapshot + in-place truncate** (`cp -c` → `: > usque.log` → offline `gzip`) so the file inode never changes and active SOCKS5 connections are never interrupted.
  - Protected with an atomic lock directory (with stale-lock recovery) and automatic pruning of old `.gz` archives.
- **Friendly Log Management CLI**
  - Live follow (`tail -F`), snapshot viewing (`--no-follow`), custom line counts (`-n`), disk usage breakdown (`logs size`), manual/forced rotation (`logs rotate`), and one-command cleanup (`logs clear`).
- **External Configuration (`usquectl.conf`)**
  - Override bind address, port, extra `usque` flags, and log rotation thresholds without modifying the script, complete with validation and `usquectl config init`.
- **Clear Diagnostics & Config Drift Detection**
  - `status` reports true process state, PID, uptime, port listener/conflict detection, log usage, logrotate schedule health, and active config source.
  - **Config Drift Detection**: `usquectl status` automatically compares `usquectl.conf` against the loaded LaunchAgent plists in pure Zsh—verifying the *actual* running port (so an active proxy is never falsely flagged offline after editing `PORT`), showing pending endpoint changes (e.g. `[pending restart -> 127.0.0.1:1099]`), and reminding you to run `usquectl restart`.
  - `test` runs a timeout-protected SOCKS5 check against Cloudflare's `cdn-cgi/trace` (parsed in pure Zsh) using HTTP keep-alive connection reuse to measure true 1-RTT latency alongside cold connect + TLS handshake time, WARP status, exit IP, location/colo, and protocol.
- **Zsh Tab Completion**
  - Built-in `usquectl completion zsh` generator providing context-aware completions and descriptions for all commands, subcommands (`logs`, `config`, `completion`), and flags (`--lang`, `--purge`, `--force`, `--timeout`, etc.).
- **Built-in i18n (English & Traditional Chinese)**
  - Defaults strictly to English (`en`) across interactive terminals and `launchd`, with on-demand Traditional Chinese (`zh`) overlay loading via `--lang`, `USQUECTL_LANG`, or `usquectl.conf`.

---

## Prerequisites

- macOS with `/bin/zsh` (built-in)
- The `usque` binary and its generated `config.json` placed in:
  ```text
  ~/Library/Application Support/usque/
  ├── usque         # executable binary (chmod +x)
  └── config.json   # registered usque WARP config
  ```

---

## Setup & Installation

### 1. Make the script executable (and optionally add it to your `PATH`)

```zsh
chmod +x /path/to/usquectl

# Optional: symlink into a directory on your PATH (e.g. ~/.local/bin or /usr/local/bin)
mkdir -p ~/.local/bin
ln -sf /path/to/usquectl ~/.local/bin/usquectl
```

> **Note:** `usquectl` resolves symlinks via `${0:A}` when generating the logrotate LaunchAgent. If you later move the actual script file, run `usquectl install` again (`usquectl status` will also warn you if the path becomes invalid).

### 2. Install and start the LaunchAgents

```zsh
usquectl install
```

This will:
1. Clear any `com.apple.quarantine` attribute on `~/Library/Application Support/usque/usque`.
2. Generate and load `~/Library/LaunchAgents/com.user.usque.plist` and `~/Library/LaunchAgents/com.user.usque.logrotate.plist`.
3. Start the SOCKS5 proxy (default `127.0.0.1:1080`) and enable automatic hourly log rotation.
4. Remove legacy `stdout.log` / `stderr.log` files if migrating from an older setup.

### 3. Verify everything is working

```zsh
usquectl status
usquectl test
```

![usquectl status output showing service, proxy, log usage, rotation, and config status](imgs/usquectl_status.png)

### 4. Enable Zsh Tab Completion (Optional)

`usquectl` includes a built-in Zsh completion generator (`usquectl completion zsh`) with context-aware hints for commands, subcommands, and flags:

![Zsh tab completion menu for top-level usquectl commands](imgs/usquectl_main_menu.png)

Choose either activation method:

**Option A — Source dynamically in `~/.zshrc` (simplest):**

```zsh
# Add to ~/.zshrc (after compinit / Oh My Zsh)
source <(usquectl completion zsh)
```

**Option B — Save to an `$fpath` directory (faster shell startup, recommended):**

Run this idempotent setup snippet (creates `~/.zshrc` if missing, places `fpath` before any early `compinit` such as `nvm`'s `bash_completion`, adds `compinit` if not already present, clears stale `.zcompdump` caches, and reloads Zsh):

```zsh
mkdir -p ~/.zsh/completions && usquectl completion zsh > ~/.zsh/completions/_usquectl
touch ~/.zshrc
grep -qxF 'fpath=(~/.zsh/completions $fpath)' ~/.zshrc || {
  { echo 'fpath=(~/.zsh/completions $fpath)'; cat ~/.zshrc; } > ~/.zshrc.tmp && mv ~/.zshrc.tmp ~/.zshrc
}
grep -Eq 'compinit|oh-my-zsh\.sh' ~/.zshrc || echo 'autoload -Uz compinit && compinit' >> ~/.zshrc
rm -f ~/.zcompdump* && exec zsh
```

> **Note for Powerlevel10k users:** If you use Powerlevel10k Instant Prompt, prefer adding `fpath=(~/.zsh/completions $fpath)` manually right *after* the instant-prompt block (and *before* `oh-my-zsh.sh` / `compinit`), then run `rm -f ~/.zcompdump* && exec zsh`.

---

## Configuration

`usquectl` works out of the box with sensible defaults. To customize settings without editing the script itself, create the optional configuration file at:

```text
~/Library/Application Support/usque/usquectl.conf
```

You can generate a commented template automatically (use `--lang zh` to generate Traditional Chinese comments and set `USQUECTL_LANG="zh"`):

```zsh
usquectl config init
# or in Traditional Chinese:
usquectl --lang zh config init
```

### Available Settings (`usquectl.conf`)

The config file uses standard Zsh syntax:

```zsh
# CLI language ("en" = English [default], "zh" = Traditional Chinese)
USQUECTL_LANG="en"

# SOCKS5 bind address and port
BIND="127.0.0.1"
PORT=1080

# Extra arguments passed to `usque socks` (zsh array)
EXTRA=(-s zt-masque.cloudflareclient.com)

# Automatic log rotation (copytruncate + gzip, zero downtime)
LOG_MAX_SIZE_MB=5        # Rotate when usque.log exceeds this size in MB (>= 1)
LOG_KEEP_COUNT=3         # Max .gz archives to keep (0 = truncate only, no backups)
LOG_CHECK_INTERVAL=3600  # Background check interval in seconds (default: 3600 = 1 hour, >= 60)
```

| Variable | Default | Constraints | Description |
| --- | --- | --- | --- |
| `USQUECTL_LANG` | `"en"` | `"en"` or `"zh"` (aliases: `zh-Hant`, `zh-HK`, `zh-TW`) | Display language for CLI output and help messages |
| `BIND` | `"127.0.0.1"` | Non-empty string | Bind address for `usque socks -b` |
| `PORT` | `1080` | Integer `1–65535` | Listening TCP port for `usque socks -p` |
| `EXTRA` | `(-s zt-masque.cloudflareclient.com)` | Zsh array | Extra flags appended to `usque socks` (set `EXTRA=()` for none) |
| `LOG_MAX_SIZE_MB` | `5` | Integer `>= 1` | Size threshold (MB) that triggers automatic rotation |
| `LOG_KEEP_COUNT` | `3` | Integer `>= 0` | Max `.gz` archives kept (`usque.log.1.gz` … `.N.gz`); `0` disables archiving |
| `LOG_CHECK_INTERVAL` | `3600` | Integer `>= 60` | `StartInterval` (seconds) for the background logrotate LaunchAgent |

### Language & Localization (`i18n`)

`usquectl` defaults strictly to English (`en`) and intentionally ignores POSIX `LANG` / `LC_ALL` so behavior stays identical in terminals and `launchd`. Language resolution follows this order of precedence:

1. **CLI flag**: `usquectl --lang zh status` (or `usquectl status --lang=zh`)
2. **Environment variable**: `USQUECTL_LANG=zh usquectl status`
3. **Config file**: `USQUECTL_LANG="zh"` in `~/Library/Application Support/usque/usquectl.conf`
4. **Default**: `en`

After editing `usquectl.conf`, apply the changes to both LaunchAgent plists with:

```zsh
usquectl restart
```

> **Note:** If `usquectl.conf` has unapplied edits, `usquectl status` automatically detects the config drift, continues checking the currently active listener port, and reminds you to run `usquectl restart`.

You can inspect all effective values and see whether `usquectl.conf` is loaded at any time:

```zsh
usquectl config show
```

---

## Command Reference

### Service Lifecycle

| Command | Description |
| --- | --- |
| `usquectl install` | Generate both plists, start `usque` and the logrotate agent, and clean up legacy `stdout.log`/`stderr.log` |
| `usquectl start` | Start `usque` if not already running (never kills an active proxy); also ensures the logrotate agent is loaded |
| `usquectl stop` | Gracefully unload `com.user.usque` and wait for `bootout` to complete |
| `usquectl restart` | Stop, reload `usquectl.conf`, regenerate both plists (applying any drifted config changes), and restart |
| `usquectl status` | Default command. Show service state, PID/uptime, active port listener status, log size, logrotate state, config source, and unapplied config drift warnings |
| `usquectl uninstall` | Unload and remove both LaunchAgent plists (preserves logs and config files) |
| `usquectl uninstall --purge` | Same as above, and also clears the `logs/` directory (always preserves `usque`, `config.json`, and `usquectl.conf`) |

### Log Management

![Zsh tab completion menu for usquectl logs subcommands](imgs/usquectl_logs_menu.png)

| Command | Description |
| --- | --- |
| `usquectl logs` | Live-follow `usque.log` using `tail -n 80 -F` (resilient to truncation/rotation) |
| `usquectl logs -n 200 --no-follow` | Print the last 200 lines and exit |
| `usquectl logs size` | Show active log size vs. threshold, list `.gz` archives with timestamps, total disk usage, and scheduler state (alias: `stats`) |
| `usquectl logs rotate` | Rotate if `usque.log` exceeds `LOG_MAX_SIZE_MB` |
| `usquectl logs rotate --force` | Force an immediate copytruncate + gzip rotation regardless of file size |
| `usquectl logs clear` | Truncate `usque.log` in-place, delete all `.gz` archives (and any legacy logs), and report freed space (alias: `clean`) |
| `usquectl logs clear --current-only` | Only truncate the active `usque.log`; keep `.gz` backups |
| `usquectl logs clear --archives-only` | Only delete `.gz` backups (and any legacy logs); keep active `usque.log` |

### Diagnostics & Config

| Command | Description |
| --- | --- |
| `usquectl test` | Test connectivity via `socks5h://${BIND}:${PORT}` and display WARP status, IP, region/colo, HTTP/TLS version, warm 1-RTT latency, and cold handshake time |
| `usquectl test --raw` | Print the raw `https://cloudflare.com/cdn-cgi/trace` response |
| `usquectl test --timeout 15` | Override the `curl` max timeout in seconds (default: `10`) |
| `usquectl config [show]` | Show effective configuration values and config file status |
| `usquectl config init [--force]` | Create a commented `usquectl.conf` template (`--force` overwrites an existing file) |
| `usquectl config path` | Print the path to `usquectl.conf` (handy with `open` or `$EDITOR`) |
| `usquectl completion [zsh]` | Output the Zsh tab-completion script (`usquectl completion --help` for setup instructions) |
| `usquectl help` / `-h` / `--help` | Display usage help |

> **Tip:** Pass `--lang <en|zh>` to any command to override the display language on the fly, or set `NO_COLOR=1` to disable ANSI color output (colors are also automatically disabled when stdout is piped).

---

## Files & Directory Layout

```text
~/Library/Application Support/usque/
├── usque                         # usque binary (user-provided)
├── config.json                   # usque WARP config (user-provided)
├── usquectl.conf                 # optional usquectl settings
└── logs/
    ├── usque.log                 # unified active log (stdout + stderr)
    ├── usque.log.1.gz            # most recent rotated archive
    ├── usque.log.2.gz            # older archive
    └── usque.log.3.gz            # oldest retained archive

~/Library/LaunchAgents/
├── com.user.usque.plist          # main SOCKS5 proxy LaunchAgent
└── com.user.usque.logrotate.plist# periodic background log rotation LaunchAgent
```

---

## License

This project is licensed under the [MIT License](LICENSE).
