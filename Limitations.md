# Limitations

[← Back to Home](Home)

1. **Detection only, not prevention.** PortGuard can only detect SYN packets sent from another device — it cannot block them. Its purpose is to alert on potential malicious port scans, not to stop them.

2. **Threshold and window dependent.** PortGuard will only detect port scans that meet or exceed the configured threshold within the configured window. Scans below the threshold, or spread out beyond the window, will not be detected. Use the allowlist to reduce false positives from known-safe sources, and be aware that a sufficiently slow scan can fall outside the detection window entirely by design.

3. **Distributed/coordinated scans.** Unless each individual source IP independently crosses the configured threshold, PortGuard cannot detect a scan carefully distributed across multiple devices (e.g. many machines each scanning a handful of ports, coordinated by a single attacker). Each source IP is tracked independently, so distributed activity below the per-IP threshold looks like ordinary, unrelated traffic from separate clients.

4. **Flag-evasion scan types.** [`is_syn_packet`](Capture) requires exactly a bare SYN flag. Scan types that deliberately use different flag combinations to evade SYN-based detection (FIN, NULL, XMAS scans) are not SYN packets at all, and pass through undetected by design.

5. **UDP scans are not detected.** PortGuard's packet filter is TCP-only; UDP traffic is dropped before it ever reaches the detection pipeline.

6. **NAT - Network Address Translation** Not necessarily a limitation, but worth noting: PortGuard is most reliably tested and used within your own local network. This is due to NAT (Network Address Translation) — your device's actual address on your network is a private IP (e.g. 192.168.x.x), which is never routed on the public internet at all; only your router's single public IP is visible externally. When an outside scanner sends traffic to that public IP, your router has no way to know which internal device it's meant for — unless a prior outbound connection from that device created a matching entry, the router simply drops it. So a remote scan against your public IP will not reach your actual machine, unless port forwarding or UPnP has explicitly opened a path to a specific device.

---
[← Back to Home](Home)
