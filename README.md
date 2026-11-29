# Tor Relay & Exit Node Lists

Automatically generated and updated list of online and offline Tor network relay, exit, and non-exit node IP addresses parsed directly from the official [Tor Onionoo API](https://onionoo.torproject.org/).

- **Last Updated:** 2026-11-29 00:44:24 UTC
- **Raw Archive Size:** 44M (`46023408` bytes)

## 📊 Node Statistics

| Filename | Description | IP Protocol | Status | Unique IP Count |
| :--- | :--- | :--- | :--- | :--- |
| `relays.txt` | All online Tor relays | IPv4 & IPv6 | Online | `9388` |
| `relays_v4.txt` | Online relays (IPv4 only) | IPv4 | Online | `7060` |
| `relays_v6.txt` | Online relays (IPv6 only) | IPv6 | Online | `2328` |
| `exits.txt` | All online Tor exit nodes | IPv4 & IPv6 | Online | `1640` |
| `exits_v4.txt` | Online exit nodes (IPv4 only) | IPv4 | Online | `1253` |
| `exits_v6.txt` | Online exit nodes (IPv6 only) | IPv6 | Online | `387` |
| `non_exits.txt` | All online Tor non-exit relays | IPv4 & IPv6 | Online | `7855` |
| `non_exits_v4.txt` | Online non-exit relays (IPv4 only) | IPv4 | Online | `5902` |
| `non_exits_v6.txt` | Online non-exit relays (IPv6 only) | IPv6 | Online | `1953` |
| `offline_relays.txt` | All offline Tor relays | IPv4 & IPv6 | Offline | `944` |
| `offline_relays_v4.txt` | Offline relays (IPv4 only) | IPv4 | Offline | `689` |
| `offline_relays_v6.txt` | Offline relays (IPv6 only) | IPv6 | Offline | `255` |
| `offline_exits.txt` | All offline Tor exit nodes | IPv4 & IPv6 | Offline | `156` |
| `offline_exits_v4.txt` | Offline exit nodes (IPv4 only) | IPv4 | Offline | `111` |
| `offline_exits_v6.txt` | Offline exit nodes (IPv6 only) | IPv6 | Offline | `45` |
| `offline_non_exits.txt` | All offline Tor non-exit relays | IPv4 & IPv6 | Offline | `790` |
| `offline_non_exits_v4.txt` | Offline non-exit relays (IPv4 only) | IPv4 | Offline | `579` |
| `offline_non_exits_v6.txt` | Offline non-exit relays (IPv6 only) | IPv6 | Offline | `211` |
| `onionoo_details.json.gz` | Full compressed raw Onionoo payload | JSON / Gzip (Level 9) | N/A | N/A |

## 🛠️ Usage Example

```bash
grep -Fxq "192.0.2.1" non_exits.txt && echo "Matched Tor Non-Exit Relay!"
```
