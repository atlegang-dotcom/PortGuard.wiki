# Installation & Usage

[← Back to Home](Home)

## Requirements

- Python 3.10+
- [scapy](https://scapy.net/)
- **Npcap** (Windows only) — see below for why this is required
- Root (Linux/Mac) or, depending on your Npcap install configuration, Administrator (Windows) privileges to run a live capture

### Why Npcap is required

PortGuard captures raw packets directly off your network interfaces in order to see incoming SYN traffic before your operating system's own TCP stack has processed it. Reading traffic at this level is a privileged operation, and on Windows, Python has no built-in way to do it — the OS doesn't expose raw packet capture through a normal socket. **Npcap** is the driver that provides this capability; it's the same driver Wireshark and Nmap rely on for the same reason. `pip install scapy` only installs the Python library that talks to this driver — it does not install the driver itself, so Npcap must be downloaded and installed separately from [npcap.com](https://npcap.com) before PortGuard can run.

During installation, select **"Install Npcap in WinPcap API-compatible Mode"** if offered — this is the mode scapy (and most other packet-capture libraries) expect.

**On privileges:** Npcap has an install-time option, "Restrict Npcap driver's access to Administrators only." Whether PortGuard needs to be run from an Administrator terminal depends on whether that option was enabled when Npcap was installed on your machine — it is not a fixed requirement of PortGuard itself, but of how Npcap was configured. If you get a permissions-related error on startup, try running from an elevated (Administrator) terminal.

Linux and Mac don't need Npcap — raw packet capture is available natively via `libpcap`, and running with `sudo` is sufficient.

## Installation

1. **Clone the repository**
   ```
   git clone <your-repo-url>
   cd portguard
   ```

2. **Install dependencies**
   ```
   pip install -r requirements.txt
   ```
   (Windows users: also install Npcap separately — see above. `pip install` does not install it for you.)

3. **View available options**
   ```
   python -m port_guard.main -h
   ```
   Prints the full list of flags, their defaults, and short descriptions.

4. **Run**
   ```
   python -m port_guard.main
   ```
   With no arguments, PortGuard runs with its defaults: threshold `15`, window `10.0` seconds, no allowlist, no log file, listening across every interface on the machine.

5. **(Optional) Run the test suite**
   ```
   pytest -v
   ```

## Command-Line Options

| Flag | Description | Default |
|---|---|---|
| `-n`, `--threshold` | distinct ports required to trigger an alert | `15` |
| `-w`, `--window` | tracking window, in seconds | `10.0` |
| `--allowlist` | path to a file of known-safe IPs, one per line | none |
| `--log` | path to append JSON-lines alerts to | none |

Example, more sensitive threshold with logging enabled:
```
python -m port_guard.main -n 5 -w 5 --log alerts.jsonl
```

The tool runs continuously once started — it does not exit on its own. Press `Ctrl+C` to stop it.

---
[← Back to Home](Home)
