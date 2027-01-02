# Tor Relay & Exit Node Lists

Automatically generated and updated list of online and offline Tor network relay, exit, and non-exit node IP addresses parsed directly from the official [Tor Onionoo API](https://onionoo.torproject.org/).

- **Last Updated:** 2027-01-02 13:33:03 UTC
- **Raw Archive Size:** 23M (`23245546` bytes)

## 📊 Node Statistics

| Filename | Description | IP Protocol | Status | Unique IP Count |
| :--- | :--- | :--- | :--- | :--- |
| `relays.txt` | All online Tor relays | IPv4 & IPv6 | Online | `10147` |
| `relays_v4.txt` | Online relays (IPv4 only) | IPv4 | Online | `7566` |
| `relays_v6.txt` | Online relays (IPv6 only) | IPv6 | Online | `2581` |
| `exits.txt` | All online Tor exit nodes | IPv4 & IPv6 | Online | `1770` |
| `exits_v4.txt` | Online exit nodes (IPv4 only) | IPv4 | Online | `1359` |
| `exits_v6.txt` | Online exit nodes (IPv6 only) | IPv6 | Online | `411` |
| `non_exits.txt` | All online Tor non-exit relays | IPv4 & IPv6 | Online | `8484` |
| `non_exits_v4.txt` | Online non-exit relays (IPv4 only) | IPv4 | Online | `6301` |
| `non_exits_v6.txt` | Online non-exit relays (IPv6 only) | IPv6 | Online | `2183` |
| `offline_relays.txt` | All offline Tor relays | IPv4 & IPv6 | Offline | `659` |
| `offline_relays_v4.txt` | Offline relays (IPv4 only) | IPv4 | Offline | `481` |
| `offline_relays_v6.txt` | Offline relays (IPv6 only) | IPv6 | Offline | `178` |
| `offline_exits.txt` | All offline Tor exit nodes | IPv4 & IPv6 | Offline | `118` |
| `offline_exits_v4.txt` | Offline exit nodes (IPv4 only) | IPv4 | Offline | `89` |
| `offline_exits_v6.txt` | Offline exit nodes (IPv6 only) | IPv6 | Offline | `29` |
| `offline_non_exits.txt` | All offline Tor non-exit relays | IPv4 & IPv6 | Offline | `543` |
| `offline_non_exits_v4.txt` | Offline non-exit relays (IPv4 only) | IPv4 | Offline | `393` |
| `offline_non_exits_v6.txt` | Offline non-exit relays (IPv6 only) | IPv6 | Offline | `150` |
| `onionoo_details.json.gz` | Full compressed raw Onionoo payload | JSON / Gzip (Level 9) | N/A | N/A |

## 🛠️ Usage Example

```bash
grep -Fxq "192.0.2.1" non_exits.txt && echo "Matched Tor Non-Exit Relay!"
```
