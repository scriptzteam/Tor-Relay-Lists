# Tor Relay & Exit Node Lists

Automatically generated and updated list of online and offline Tor network relay, exit, and non-exit node IP addresses parsed directly from the official [Tor Onionoo API](https://onionoo.torproject.org/).

- **Last Updated:** 2026-12-17 22:37:12 UTC
- **Raw Archive Size:** 22M (`22920656` bytes)

## 📊 Node Statistics

| Filename | Description | IP Protocol | Status | Unique IP Count |
| :--- | :--- | :--- | :--- | :--- |
| `relays.txt` | All online Tor relays | IPv4 & IPv6 | Online | `9727` |
| `relays_v4.txt` | Online relays (IPv4 only) | IPv4 | Online | `7237` |
| `relays_v6.txt` | Online relays (IPv6 only) | IPv6 | Online | `2490` |
| `exits.txt` | All online Tor exit nodes | IPv4 & IPv6 | Online | `1757` |
| `exits_v4.txt` | Online exit nodes (IPv4 only) | IPv4 | Online | `1350` |
| `exits_v6.txt` | Online exit nodes (IPv6 only) | IPv6 | Online | `407` |
| `non_exits.txt` | All online Tor non-exit relays | IPv4 & IPv6 | Online | `8075` |
| `non_exits_v4.txt` | Online non-exit relays (IPv4 only) | IPv4 | Online | `5980` |
| `non_exits_v6.txt` | Online non-exit relays (IPv6 only) | IPv6 | Online | `2095` |
| `offline_relays.txt` | All offline Tor relays | IPv4 & IPv6 | Offline | `1175` |
| `offline_relays_v4.txt` | Offline relays (IPv4 only) | IPv4 | Offline | `986` |
| `offline_relays_v6.txt` | Offline relays (IPv6 only) | IPv6 | Offline | `189` |
| `offline_exits.txt` | All offline Tor exit nodes | IPv4 & IPv6 | Offline | `343` |
| `offline_exits_v4.txt` | Offline exit nodes (IPv4 only) | IPv4 | Offline | `311` |
| `offline_exits_v6.txt` | Offline exit nodes (IPv6 only) | IPv6 | Offline | `32` |
| `offline_non_exits.txt` | All offline Tor non-exit relays | IPv4 & IPv6 | Offline | `835` |
| `offline_non_exits_v4.txt` | Offline non-exit relays (IPv4 only) | IPv4 | Offline | `677` |
| `offline_non_exits_v6.txt` | Offline non-exit relays (IPv6 only) | IPv6 | Offline | `158` |
| `onionoo_details.json.gz` | Full compressed raw Onionoo payload | JSON / Gzip (Level 9) | N/A | N/A |

## 🛠️ Usage Example

```bash
grep -Fxq "192.0.2.1" non_exits.txt && echo "Matched Tor Non-Exit Relay!"
```
