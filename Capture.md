# capture.py

[← Back to Home](Home)

Three functions, responsible for recognising SYN packets and listening for live traffic. This is the only module that touches `scapy` directly.

## `is_syn_packet(packet)`

Determines whether a scapy packet is a bare SYN — the first packet of a TCP handshake attempt, not a SYN-ACK, ACK, FIN, or anything else.

**Arguments:**
- `packet` — a scapy packet object

**Returns:** `True` only if the packet has a TCP layer and its flags are exactly `"S"`.

## `extract_syn_info(packet)`

Pulls the fields PortGuard cares about out of a confirmed SYN packet, after `is_syn_packet` has already confirmed it's worth processing.

**Arguments:**
- `packet` — a scapy packet object

**Returns:** `None` if the packet isn't a SYN packet, or a dict:
```python
{"src_ip": str, "dst_port": int, "timestamp": float, "interface": list}
```

Address resolution — covering both IPv4 and IPv6 traffic — is handled via a shared `ip_filter` helper, so scans from either address family are captured under the same pipeline rather than needing separate handling.

## `start_capture(on_packet)`

Begins a live, blocking packet capture, calling `on_packet(packet)` for every packet seen. Requires root/admin — see [Installation & Usage](Installation-and-Usage).

**Arguments:**
- `on_packet` — a callback invoked once per captured packet

PortGuard listens across **every** network interface found on the device (via scapy's `get_if_list()`), so scans arriving over Wi-Fi, Ethernet, or the loopback interface are all detected under a single running process — there's no need to specify an interface manually.

## Role in the system

`capture.py` is the boundary between the live network and the rest of the application. Everything downstream of `extract_syn_info` deals in plain Python data (dicts, strings, floats) — no scapy-specific objects leak past this module, which is what keeps the rest of the codebase (tracker, detector, guard) testable without needing a live network at all.

---
[← Back to Home](Home)
