# Tor Relay & Exit Node Lists

Automatically generated and updated list of online and offline Tor network relay, exit, and non-exit node IP addresses parsed directly from the official [Tor Onionoo API](https://onionoo.torproject.org/).

- **Last Updated:** 2026-12-19 13:26:56 UTC
- **Raw Archive Size:** 25M (`25495253` bytes)

## 📊 Node Statistics

| Filename | Description | IP Protocol | Status | Unique IP Count |
| :--- | :--- | :--- | :--- | :--- |
| `relays.txt` | All online Tor relays | IPv4 & IPv6 | Online | `9772` |
| `relays_v4.txt` | Online relays (IPv4 only) | IPv4 | Online | `7260` |
| `relays_v6.txt` | Online relays (IPv6 only) | IPv6 | Online | `2512` |
| `exits.txt` | All online Tor exit nodes | IPv4 & IPv6 | Online | `1756` |
| `exits_v4.txt` | Online exit nodes (IPv4 only) | IPv4 | Online | `1348` |
| `exits_v6.txt` | Online exit nodes (IPv6 only) | IPv6 | Online | `408` |
| `non_exits.txt` | All online Tor non-exit relays | IPv4 & IPv6 | Online | `8123` |
| `non_exits_v4.txt` | Online non-exit relays (IPv4 only) | IPv4 | Online | `6006` |
| `non_exits_v6.txt` | Online non-exit relays (IPv6 only) | IPv6 | Online | `2117` |
| `offline_relays.txt` | All offline Tor relays | IPv4 & IPv6 | Offline | `912` |
| `offline_relays_v4.txt` | Offline relays (IPv4 only) | IPv4 | Offline | `755` |
| `offline_relays_v6.txt` | Offline relays (IPv6 only) | IPv6 | Offline | `157` |
| `offline_exits.txt` | All offline Tor exit nodes | IPv4 & IPv6 | Offline | `152` |
| `offline_exits_v4.txt` | Offline exit nodes (IPv4 only) | IPv4 | Offline | `123` |
| `offline_exits_v6.txt` | Offline exit nodes (IPv6 only) | IPv6 | Offline | `29` |
| `offline_non_exits.txt` | All offline Tor non-exit relays | IPv4 & IPv6 | Offline | `763` |
| `offline_non_exits_v4.txt` | Offline non-exit relays (IPv4 only) | IPv4 | Offline | `634` |
| `offline_non_exits_v6.txt` | Offline non-exit relays (IPv6 only) | IPv6 | Offline | `129` |
| `onionoo_details.json.gz` | Full compressed raw Onionoo payload | JSON / Gzip (Level 9) | N/A | N/A |

## 🛠️ Usage Example

```bash
grep -Fxq "192.0.2.1" non_exits.txt && echo "Matched Tor Non-Exit Relay!"
```
