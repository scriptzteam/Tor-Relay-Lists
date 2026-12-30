# Tor Relay & Exit Node Lists

Automatically generated and updated list of online and offline Tor network relay, exit, and non-exit node IP addresses parsed directly from the official [Tor Onionoo API](https://onionoo.torproject.org/).

- **Last Updated:** 2026-12-30 08:38:37 UTC
- **Raw Archive Size:** 18M (`18069426` bytes)

## 📊 Node Statistics

| Filename | Description | IP Protocol | Status | Unique IP Count |
| :--- | :--- | :--- | :--- | :--- |
| `relays.txt` | All online Tor relays | IPv4 & IPv6 | Online | `9776` |
| `relays_v4.txt` | Online relays (IPv4 only) | IPv4 | Online | `7254` |
| `relays_v6.txt` | Online relays (IPv6 only) | IPv6 | Online | `2522` |
| `exits.txt` | All online Tor exit nodes | IPv4 & IPv6 | Online | `1757` |
| `exits_v4.txt` | Online exit nodes (IPv4 only) | IPv4 | Online | `1352` |
| `exits_v6.txt` | Online exit nodes (IPv6 only) | IPv6 | Online | `405` |
| `non_exits.txt` | All online Tor non-exit relays | IPv4 & IPv6 | Online | `8127` |
| `non_exits_v4.txt` | Online non-exit relays (IPv4 only) | IPv4 | Online | `5996` |
| `non_exits_v6.txt` | Online non-exit relays (IPv6 only) | IPv6 | Online | `2131` |
| `offline_relays.txt` | All offline Tor relays | IPv4 & IPv6 | Offline | `683` |
| `offline_relays_v4.txt` | Offline relays (IPv4 only) | IPv4 | Offline | `506` |
| `offline_relays_v6.txt` | Offline relays (IPv6 only) | IPv6 | Offline | `177` |
| `offline_exits.txt` | All offline Tor exit nodes | IPv4 & IPv6 | Offline | `136` |
| `offline_exits_v4.txt` | Offline exit nodes (IPv4 only) | IPv4 | Offline | `103` |
| `offline_exits_v6.txt` | Offline exit nodes (IPv6 only) | IPv6 | Offline | `33` |
| `offline_non_exits.txt` | All offline Tor non-exit relays | IPv4 & IPv6 | Offline | `549` |
| `offline_non_exits_v4.txt` | Offline non-exit relays (IPv4 only) | IPv4 | Offline | `404` |
| `offline_non_exits_v6.txt` | Offline non-exit relays (IPv6 only) | IPv6 | Offline | `145` |
| `onionoo_details.json.gz` | Full compressed raw Onionoo payload | JSON / Gzip (Level 9) | N/A | N/A |

## 🛠️ Usage Example

```bash
grep -Fxq "192.0.2.1" non_exits.txt && echo "Matched Tor Non-Exit Relay!"
```
