# Tor Relay & Exit Node Lists

Automatically generated and updated list of online and offline Tor network relay, exit, and non-exit node IP addresses parsed directly from the official [Tor Onionoo API](https://onionoo.torproject.org/).

- **Last Updated:** 2026-12-28 21:06:40 UTC
- **Raw Archive Size:** 18M (`17972841` bytes)

## 📊 Node Statistics

| Filename | Description | IP Protocol | Status | Unique IP Count |
| :--- | :--- | :--- | :--- | :--- |
| `relays.txt` | All online Tor relays | IPv4 & IPv6 | Online | `9762` |
| `relays_v4.txt` | Online relays (IPv4 only) | IPv4 | Online | `7248` |
| `relays_v6.txt` | Online relays (IPv6 only) | IPv6 | Online | `2514` |
| `exits.txt` | All online Tor exit nodes | IPv4 & IPv6 | Online | `1744` |
| `exits_v4.txt` | Online exit nodes (IPv4 only) | IPv4 | Online | `1342` |
| `exits_v6.txt` | Online exit nodes (IPv6 only) | IPv6 | Online | `402` |
| `non_exits.txt` | All online Tor non-exit relays | IPv4 & IPv6 | Online | `8128` |
| `non_exits_v4.txt` | Online non-exit relays (IPv4 only) | IPv4 | Online | `6002` |
| `non_exits_v6.txt` | Online non-exit relays (IPv6 only) | IPv6 | Online | `2126` |
| `offline_relays.txt` | All offline Tor relays | IPv4 & IPv6 | Offline | `674` |
| `offline_relays_v4.txt` | Offline relays (IPv4 only) | IPv4 | Offline | `495` |
| `offline_relays_v6.txt` | Offline relays (IPv6 only) | IPv6 | Offline | `179` |
| `offline_exits.txt` | All offline Tor exit nodes | IPv4 & IPv6 | Offline | `136` |
| `offline_exits_v4.txt` | Offline exit nodes (IPv4 only) | IPv4 | Offline | `104` |
| `offline_exits_v6.txt` | Offline exit nodes (IPv6 only) | IPv6 | Offline | `32` |
| `offline_non_exits.txt` | All offline Tor non-exit relays | IPv4 & IPv6 | Offline | `542` |
| `offline_non_exits_v4.txt` | Offline non-exit relays (IPv4 only) | IPv4 | Offline | `394` |
| `offline_non_exits_v6.txt` | Offline non-exit relays (IPv6 only) | IPv6 | Offline | `148` |
| `onionoo_details.json.gz` | Full compressed raw Onionoo payload | JSON / Gzip (Level 9) | N/A | N/A |

## 🛠️ Usage Example

```bash
grep -Fxq "192.0.2.1" non_exits.txt && echo "Matched Tor Non-Exit Relay!"
```
