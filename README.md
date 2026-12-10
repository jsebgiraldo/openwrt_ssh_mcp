# OpenWrt SSH MCP Server

An MCP (Model Context Protocol) server that lets an AI assistant inspect and manage an OpenWrt router over SSH, behind a command allowlist and an audit log.

## Overview

The server runs on a workstation, natively or in a Docker container, and talks to the MCP client over stdio. Each tool call is turned into one or more shell commands that run on the router over a persistent SSH session; the results come back as JSON.

It covers four areas:

- **System and network**: board and resource info through `ubus`, interface restart, Wi-Fi status, DHCP leases, firewall rules, read-only UCI configuration.
- **OpenThread Border Router**: Thread state, active dataset and network details through `ot-ctl`; create a network; start the commissioner.
- **Packages**: `opkg` update, install, remove, list and info.
- **Firmware OTA**: upload an image, validate it with `sysupgrade -T`, then flash it with or without keeping the configuration.

The point is to let an assistant handle routine router work (diagnostics, package installs, Thread bring-up, firmware updates) without giving it an unrestricted root shell. Free-form commands have to match an allowlist, and every command that runs on the router is written to an audit log.

## Hardware & stack

| Layer | Details |
|-------|---------|
| Target | OpenWrt device reachable over SSH (Dropbear), normally as `root`. Uses the standard `ubus`, `uci` and `opkg` tools. |
| Optional on the router | `ot-br-posix` (provides `ot-ctl`) for the Thread tools. An SFTP server for firmware upload, for example `openssh-sftp-server`: the upload goes through SFTP, which Dropbear does not provide. |
| Host | Python 3.10+ with `mcp`, `asyncssh`, `pydantic-settings` and `python-dotenv`. Or Docker: a multi-stage image based on `python:3.11-slim`. |
| Clients | Any MCP client that launches stdio servers. The repo includes configs for Claude Desktop (`claude_desktop_config.json`) and VS Code (`.vscode/mcp.json`). |

## Architecture

```mermaid
flowchart LR
    client["MCP client<br/>Claude Desktop, VS Code"]
    subgraph host["Host: Python process or Docker container"]
        server["server.py<br/>tool schemas + dispatch"]
        tools["tools.py<br/>OpenWRTTools"]
        sec["security.py<br/>blocklist + allowlist"]
        ssh["ssh_client.py<br/>asyncssh session"]
        audit[("audit log<br/>LOG_FILE")]
    end
    router["OpenWrt router<br/>ubus, uci, opkg, ot-ctl, sysupgrade"]

    client -- "MCP over stdio" --> server
    server --> tools
    tools -- "free-form and single-command tools" --> sec
    sec --> ssh
    tools -- "multi-step tools" --> ssh
    ssh -- "SSH / SFTP" --> router
    ssh -.-> audit
```

| Module | Role |
|--------|------|
| `server.py` | Declares the 23 tool schemas and routes each call to `OpenWRTTools`. Runs the MCP stdio loop. |
| `tools.py` | Tool implementations. Parses `ubus` JSON, DHCP lease files and `opkg` output into structured results. |
| `security.py` | `SecurityValidator` (regex blocklist, then anchored allowlist) and `AuditLogger`. |
| `ssh_client.py` | One asyncssh connection with key, password or default-key auth, a per-command timeout, and reconnect on the next call. |
| `config.py` | Settings loaded from environment variables or `.env`. |

### Command validation

- The validator checks a blocklist first (`rm -rf`, `dd if=`, `mkfs`, `reboot`, `shutdown`, `passwd`, `wget ... | sh`, `curl ... | sh`, stopping Dropbear, and others). It then requires a match against an anchored allowlist: specific `ubus` calls, `uci show` and `uci get`, `/proc` reads, `ip addr` and `ip route`, `ping`, `traceroute` and `nslookup`, a fixed set of `ot-ctl` and `opkg` subcommands, and `sysupgrade` only against `/tmp/firmware.img`.
- Validation applies to `openwrt_execute_command` and to the single-command tools built on it. The multi-step tools (system info, Thread network creation, commissioner and info, firmware OTA) send fixed command sequences straight to the SSH client.
- Setting `ENABLE_COMMAND_VALIDATION=false` turns validation off. The server logs a warning when it does.
- The audit log records every command run through the SSH client, with its status, duration and the first 200 characters of output.

### Firmware OTA flow

1. `openwrt_firmware_upload` computes the local SHA-256, copies the image to `/tmp/firmware.img` over SFTP, and compares the result with `sha256sum` on the router.
2. `openwrt_firmware_verify` runs `sysupgrade -T /tmp/firmware.img`.
3. `openwrt_firmware_flash` runs `sysupgrade -T` again, then `sysupgrade -v` to keep settings or `sysupgrade -n` for a clean install. The SSH session drops when the router reboots; call `openwrt_test_connection` to tell when it is back.

## Getting started

### Prerequisites

- Python 3.10+ or Docker
- OpenWrt router with SSH enabled and reachable from the host
- An SSH key for the router (recommended)

### Install

```bash
git clone https://github.com/jsebgiraldo/openwrt_ssh_mcp.git
cd openwrt_ssh_mcp
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -e .
```

### Set up key-based SSH

```bash
ssh-keygen -t ed25519 -f ~/.ssh/openwrt_router -C "openwrt-mcp"
ssh root@192.168.1.1 "cat >> /etc/dropbear/authorized_keys" < ~/.ssh/openwrt_router.pub
```

### Configure

```bash
cp .env.example .env
```

| Variable | Default | Purpose |
|----------|---------|---------|
| `OPENWRT_HOST` | `192.168.1.1` | Router address |
| `OPENWRT_PORT` | `22` | SSH port |
| `OPENWRT_USER` | `root` | SSH user |
| `OPENWRT_KEY_FILE` | empty | Private key path. If neither a key file nor a password is set, asyncssh tries the default keys. |
| `OPENWRT_PASSWORD` | empty | Password auth, used only when no key file is set |
| `SSH_TIMEOUT` | `30` | Connect and per-command timeout, in seconds |
| `SSH_KEEPALIVE_INTERVAL` | `15` | Keepalive interval, in seconds |
| `ENABLE_COMMAND_VALIDATION` | `true` | Allowlist and blocklist checks |
| `ENABLE_AUDIT_LOGGING` | `true` | Audit log on or off |
| `LOG_FILE` | `openwrt_mcp.log` | Audit log path |

The server reads `.env` from the current working directory. If an MCP client starts it from another directory, pass the variables through the client's `env` block or through Docker's `--env-file` instead.

### Run

```bash
openwrt-mcp                        # console entry point
python -m openwrt_ssh_mcp.server   # equivalent
```

The server speaks MCP over stdio, so in normal use the MCP client starts it.

### Docker

```bash
docker build -t openwrt-ssh-mcp:latest .
mkdir -p logs
docker run -i --rm --network host \
  --env-file .env \
  --mount type=bind,src=$HOME/.ssh,dst=/root/.ssh,readonly \
  --mount type=bind,src=$PWD/logs,dst=/app/logs \
  --read-only --tmpfs /tmp:rw,noexec,nosuid,size=50m \
  --cap-drop ALL --security-opt no-new-privileges:true \
  openwrt-ssh-mcp:latest
```

- In the container, `OPENWRT_KEY_FILE` has to be the container path, for example `/root/.ssh/openwrt_router`.
- The image writes the audit log to `/app/logs/openwrt_mcp.log`, so mount a `logs` directory.
- `docker-compose.yml` builds the same image and applies the same runtime hardening.
- On Windows, `docker-mcp.ps1` wraps `build`, `run`, `test`, `logs`, `stop`, `shell` and `clean`. Edit `$ProjectDir` at the top of the script first.

### MCP client configuration

Docker (Claude Desktop `mcpServers` format):

```json
{
  "mcpServers": {
    "openwrt": {
      "command": "docker",
      "args": [
        "run", "--rm", "-i", "--network", "host",
        "--env-file", "/path/to/openwrt_ssh_mcp/.env",
        "--mount", "type=bind,src=/path/to/.ssh,dst=/root/.ssh,readonly",
        "--mount", "type=bind,src=/path/to/openwrt_ssh_mcp/logs,dst=/app/logs",
        "--read-only", "--tmpfs", "/tmp:rw,noexec,nosuid,size=50m",
        "--cap-drop", "ALL", "--security-opt", "no-new-privileges:true",
        "openwrt-ssh-mcp:latest"
      ]
    }
  }
}
```

Local Python, using the interpreter from the virtual environment:

```json
{
  "mcpServers": {
    "openwrt": {
      "command": "/path/to/openwrt_ssh_mcp/.venv/bin/python",
      "args": ["-m", "openwrt_ssh_mcp.server"],
      "env": {
        "OPENWRT_HOST": "192.168.1.1",
        "OPENWRT_USER": "root",
        "OPENWRT_KEY_FILE": "/path/to/.ssh/openwrt_router"
      }
    }
  }
}
```

In VS Code, `.vscode/mcp.json` starts `python -m openwrt_ssh_mcp.server` from the workspace folder.

## Usage

| Group | Tool | What it does |
|-------|------|--------------|
| System & network | `openwrt_test_connection` | Runs an `echo` over SSH to check the session |
| | `openwrt_execute_command` | Runs one command, which must pass validation |
| | `openwrt_get_system_info` | `ubus call system board` and `system info`, uptime, load |
| | `openwrt_restart_interface` | `ubus call network.interface.<name> restart` |
| | `openwrt_get_wifi_status` | `ubus call network.wireless status` |
| | `openwrt_list_dhcp_leases` | Parses `/tmp/dhcp.leases` (or `/var/dhcp.leases`) |
| | `openwrt_get_firewall_rules` | `iptables -L -n -v` |
| | `openwrt_read_config` | `uci show` for `network`, `wireless`, `dhcp`, `firewall` or `system` |
| OpenThread | `openwrt_thread_get_state` | `ot-ctl state` |
| | `openwrt_thread_create_network` | New dataset with a name, channel (11-26) and PAN ID (random if omitted), commit, `ifconfig up`, `thread start`; returns the network key and hex dataset |
| | `openwrt_thread_get_dataset` | Active dataset, both readable and hex |
| | `openwrt_thread_get_info` | State, channel, PAN ID, addresses, leader data, neighbor and child tables |
| | `openwrt_thread_enable_commissioner` | Starts the commissioner and adds a wildcard joiner with a passphrase |
| Packages | `openwrt_opkg_update` / `_install` / `_remove` / `_info` | `opkg update`, `install`, `remove` and `info`; package names are checked against `[a-zA-Z0-9._-]+` |
| | `openwrt_opkg_list_installed` / `_list_available` | Parsed lists (available packages capped at 500) |
| Firmware OTA | `openwrt_firmware_version` | `/etc/openwrt_version`, `/etc/openwrt_release`, board info |
| | `openwrt_firmware_upload` | SFTP upload to `/tmp/firmware.img` with a SHA-256 check |
| | `openwrt_firmware_verify` | `sysupgrade -T` |
| | `openwrt_firmware_flash` | `sysupgrade -v` (keep settings, the default) or `-n` (clean install) |

Example requests to an assistant:

- "List the devices that have a DHCP lease."
- "Update the package lists and install `luci-app-openthread`."
- "Create a Thread network called MyHome on channel 15 and give me the dataset."
- "Upload `./openwrt-sysupgrade.bin`, verify it, and flash it keeping settings."

### Testing

```bash
pip install -e ".[dev]"
pytest                             # command-validator unit tests
npx @modelcontextprotocol/inspector python -m openwrt_ssh_mcp.server
```

`test_connection.py` and `test_mcp_tools.py` are manual checks against a live router.

### Security notes

- The server holds a root SSH session to the router. Prefer key authentication, and keep `.env` (git-ignored) and private keys out of the repository.
- Host key verification is off (`known_hosts=None` in `ssh_client.py`). Use the server on a trusted network.
- The commissioner passphrase defaults to `THREAD123`. Pass your own.

## Project status

Version 1.2.0 (`pyproject.toml`, `CHANGELOG.md`). Last change: May 2026.

Implemented:

- 23 tools: 19 in 1.0.0, plus the four firmware OTA tools in 1.2.0.
- Key, password and default-key authentication; allowlist validation; audit logging; hardened Docker runtime.
- 1.1.0 added standalone IPv6 diagnostic scripts (`check_ipv6.py`, `explain_ipv6_pd.py`, `optimize_ipv6.py`). They are not MCP tools.

Tested:

- Test notes in the repo record sessions against a Linksys WRT1900ACS on OpenWrt 24.10.4 (SSH connection, system info, interfaces, UCI reads, package listing; `SETUP_COMPLETADO.md`) and against a bcm2711 (ARMv8) board on OpenWrt 23.05.5 (`PRODUCTION_READY.md`).
- The automated tests cover only the command validator (`tests/test_security.py`). There is no CI.

Open items:

- There is no recorded test of the Thread tools on a running border router, or of the firmware OTA tools on hardware.
- `openwrt_get_firewall_rules` reads `iptables`. OpenWrt 22.03 and later default to nftables (firewall4), where that command may be missing.
- Each server instance manages one router.
- `docker-mcp.ps1` and `start-mcp-vscode.ps1` hard-code machine-specific paths and addresses.
- Planned in `CHANGELOG.md`: multi-router support, configuration backup and restore, metrics and alerting, a web UI, integration tests, and CI.

## Repository layout

```
openwrt_ssh_mcp/        Python package
  server.py             MCP server: tool schemas and dispatch (stdio)
  tools.py              Tool implementations
  security.py           Command allowlist/blocklist, audit logger
  ssh_client.py         asyncssh connection and command execution
  config.py             Settings from environment / .env
tests/                  pytest tests for the command validator
Dockerfile              Multi-stage image (python:3.11-slim)
docker-compose.yml      Same image with read-only FS, dropped capabilities, tmpfs
docker-mcp.ps1          PowerShell helper for the Docker workflow
.vscode/                VS Code MCP server config and tasks
check_ipv6.py, explain_ipv6_pd.py, optimize_ipv6.py   IPv6 diagnostic scripts
test_connection.py, test_mcp_tools.py                  Manual checks against a router
CHANGELOG.md            Release history
DOCKER_GUIDE.md, QUICKSTART_DOCKER.md, TEST_OPKG.md    Additional guides
```

## License

MIT. See [LICENSE](LICENSE).
