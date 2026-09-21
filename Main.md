# main.py

[← Back to Home](Home)

Three functions — the orchestration layer that wires everything else together and is the only module allowed to start a live capture.

## `print_welcome()`

Prints the welcome message shown when the application starts.

## `print_status(args, interfaces, allowlist)`

Prints the active run configuration.

**Arguments:**
- `args` — the parsed args object from [cli.py](Cli)
- `interfaces` — the list of interfaces being listened on
- `allowlist` — the set of allowlisted IPs, from `allowlist.load_allowlist`

Prints: which interfaces are being listened on, the threshold, the window (in seconds), whether an allowlist is loaded (and how many IPs it contains), and whether alerts are being logged to a file.

## `run(argv=None)`

The CLI entry point.

**Arguments:**
- `argv` — argument list, or `None` to use `sys.argv`

**Wiring, in order:**
1. `args = parse_args(argv)`
2. `interfaces = list_interfaces()`
3. `allowlist = load_allowlist(args.allowlist)` if provided, else an empty set
4. `tracker = PortActivityTracker()`
5. Print the welcome banner and status
6. Define `on_packet(packet)`: call `handle_packet(...)`; if it returns an alert, print it (and log it, if `--log` was set); periodically call `tracker.prune(...)` to keep memory bounded over a long-running capture
7. `start_capture(on_packet)` — blocks until interrupted

## Role in the system

`main.py` is the only place in the codebase that understands the capture as an ongoing, long-running process rather than a single event — which is why housekeeping (`tracker.prune`) lives here rather than in [guard.py](Guard), which only ever sees one packet at a time.

---
[← Back to Home](Home)
