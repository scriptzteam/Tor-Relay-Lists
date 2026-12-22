# Tor Relay & Exit Node Lists

Automatically generated and updated list of online and offline Tor network relay, exit, and non-exit node IP addresses parsed directly from the official [Tor Onionoo API](https://onionoo.torproject.org/).

- **Last Updated:** 2026-12-22 07:11:15 UTC
- **Raw Archive Size:** 22M (`23050099` bytes)

## 📊 Node Statistics

| Filename | Description | IP Protocol | Status | Unique IP Count |
| :--- | :--- | :--- | :--- | :--- |
| `relays.txt` | All online Tor relays | IPv4 & IPv6 | Online | `9740` |
| `relays_v4.txt` | Online relays (IPv4 only) | IPv4 | Online | `7248` |
| `relays_v6.txt` | Online relays (IPv6 only) | IPv6 | Online | `2492` |
| `exits.txt` | All online Tor exit nodes | IPv4 & IPv6 | Online | `1767` |
| `exits_v4.txt` | Online exit nodes (IPv4 only) | IPv4 | Online | `1355` |
| `exits_v6.txt` | Online exit nodes (IPv6 only) | IPv6 | Online | `412` |
| `non_exits.txt` | All online Tor non-exit relays | IPv4 & IPv6 | Online | `8082` |
| `non_exits_v4.txt` | Online non-exit relays (IPv4 only) | IPv4 | Online | `5988` |
| `non_exits_v6.txt` | Online non-exit relays (IPv6 only) | IPv6 | Online | `2094` |
| `offline_relays.txt` | All offline Tor relays | IPv4 & IPv6 | Offline | `912` |
| `offline_relays_v4.txt` | Offline relays (IPv4 only) | IPv4 | Offline | `735` |
| `offline_relays_v6.txt` | Offline relays (IPv6 only) | IPv6 | Offline | `177` |
| `offline_exits.txt` | All offline Tor exit nodes | IPv4 & IPv6 | Offline | `145` |
| `offline_exits_v4.txt` | Offline exit nodes (IPv4 only) | IPv4 | Offline | `118` |
| `offline_exits_v6.txt` | Offline exit nodes (IPv6 only) | IPv6 | Offline | `27` |
| `offline_non_exits.txt` | All offline Tor non-exit relays | IPv4 & IPv6 | Offline | `771` |
| `offline_non_exits_v4.txt` | Offline non-exit relays (IPv4 only) | IPv4 | Offline | `620` |
| `offline_non_exits_v6.txt` | Offline non-exit relays (IPv6 only) | IPv6 | Offline | `151` |
| `onionoo_details.json.gz` | Full compressed raw Onionoo payload | JSON / Gzip (Level 9) | N/A | N/A |

## 🛠️ Usage Example

```bash
grep -Fxq "192.0.2.1" non_exits.txt && echo "Matched Tor Non-Exit Relay!"
```
