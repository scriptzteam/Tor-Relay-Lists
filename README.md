# Tor Relay & Exit Node Lists

Automatically generated and updated list of online and offline Tor network relay, exit, and non-exit node IP addresses parsed directly from the official [Tor Onionoo API](https://onionoo.torproject.org/).

- **Last Updated:** 2026-12-24 00:34:41 UTC
- **Raw Archive Size:** 22M (`22834489` bytes)

## 📊 Node Statistics

| Filename | Description | IP Protocol | Status | Unique IP Count |
| :--- | :--- | :--- | :--- | :--- |
| `relays.txt` | All online Tor relays | IPv4 & IPv6 | Online | `9780` |
| `relays_v4.txt` | Online relays (IPv4 only) | IPv4 | Online | `7270` |
| `relays_v6.txt` | Online relays (IPv6 only) | IPv6 | Online | `2510` |
| `exits.txt` | All online Tor exit nodes | IPv4 & IPv6 | Online | `1762` |
| `exits_v4.txt` | Online exit nodes (IPv4 only) | IPv4 | Online | `1352` |
| `exits_v6.txt` | Online exit nodes (IPv6 only) | IPv6 | Online | `410` |
| `non_exits.txt` | All online Tor non-exit relays | IPv4 & IPv6 | Online | `8126` |
| `non_exits_v4.txt` | Online non-exit relays (IPv4 only) | IPv4 | Online | `6012` |
| `non_exits_v6.txt` | Online non-exit relays (IPv6 only) | IPv6 | Online | `2114` |
| `offline_relays.txt` | All offline Tor relays | IPv4 & IPv6 | Offline | `784` |
| `offline_relays_v4.txt` | Offline relays (IPv4 only) | IPv4 | Offline | `636` |
| `offline_relays_v6.txt` | Offline relays (IPv6 only) | IPv6 | Offline | `148` |
| `offline_exits.txt` | All offline Tor exit nodes | IPv4 & IPv6 | Offline | `115` |
| `offline_exits_v4.txt` | Offline exit nodes (IPv4 only) | IPv4 | Offline | `89` |
| `offline_exits_v6.txt` | Offline exit nodes (IPv6 only) | IPv6 | Offline | `26` |
| `offline_non_exits.txt` | All offline Tor non-exit relays | IPv4 & IPv6 | Offline | `673` |
| `offline_non_exits_v4.txt` | Offline non-exit relays (IPv4 only) | IPv4 | Offline | `550` |
| `offline_non_exits_v6.txt` | Offline non-exit relays (IPv6 only) | IPv6 | Offline | `123` |
| `onionoo_details.json.gz` | Full compressed raw Onionoo payload | JSON / Gzip (Level 9) | N/A | N/A |

## 🛠️ Usage Example

```bash
grep -Fxq "192.0.2.1" non_exits.txt && echo "Matched Tor Non-Exit Relay!"
```
