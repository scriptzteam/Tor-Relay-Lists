# Tor Relay & Exit Node Lists

Automatically generated and updated list of online and offline Tor network relay, exit, and non-exit node IP addresses parsed directly from the official [Tor Onionoo API](https://onionoo.torproject.org/).

- **Last Updated:** 2026-12-16 07:34:29 UTC
- **Raw Archive Size:** 28M (`28689444` bytes)

## 📊 Node Statistics

| Filename | Description | IP Protocol | Status | Unique IP Count |
| :--- | :--- | :--- | :--- | :--- |
| `relays.txt` | All online Tor relays | IPv4 & IPv6 | Online | `9898` |
| `relays_v4.txt` | Online relays (IPv4 only) | IPv4 | Online | `7412` |
| `relays_v6.txt` | Online relays (IPv6 only) | IPv6 | Online | `2486` |
| `exits.txt` | All online Tor exit nodes | IPv4 & IPv6 | Online | `1721` |
| `exits_v4.txt` | Online exit nodes (IPv4 only) | IPv4 | Online | `1326` |
| `exits_v6.txt` | Online exit nodes (IPv6 only) | IPv6 | Online | `395` |
| `non_exits.txt` | All online Tor non-exit relays | IPv4 & IPv6 | Online | `8282` |
| `non_exits_v4.txt` | Online non-exit relays (IPv4 only) | IPv4 | Online | `6179` |
| `non_exits_v6.txt` | Online non-exit relays (IPv6 only) | IPv6 | Online | `2103` |
| `offline_relays.txt` | All offline Tor relays | IPv4 & IPv6 | Offline | `979` |
| `offline_relays_v4.txt` | Offline relays (IPv4 only) | IPv4 | Offline | `796` |
| `offline_relays_v6.txt` | Offline relays (IPv6 only) | IPv6 | Offline | `183` |
| `offline_exits.txt` | All offline Tor exit nodes | IPv4 & IPv6 | Offline | `354` |
| `offline_exits_v4.txt` | Offline exit nodes (IPv4 only) | IPv4 | Offline | `318` |
| `offline_exits_v6.txt` | Offline exit nodes (IPv6 only) | IPv6 | Offline | `36` |
| `offline_non_exits.txt` | All offline Tor non-exit relays | IPv4 & IPv6 | Offline | `628` |
| `offline_non_exits_v4.txt` | Offline non-exit relays (IPv4 only) | IPv4 | Offline | `480` |
| `offline_non_exits_v6.txt` | Offline non-exit relays (IPv6 only) | IPv6 | Offline | `148` |
| `onionoo_details.json.gz` | Full compressed raw Onionoo payload | JSON / Gzip (Level 9) | N/A | N/A |

## 🛠️ Usage Example

```bash
grep -Fxq "192.0.2.1" non_exits.txt && echo "Matched Tor Non-Exit Relay!"
```
