# Tor Relay & Exit Node Lists

Automatically generated and updated list of online and offline Tor network relay, exit, and non-exit node IP addresses parsed directly from the official [Tor Onionoo API](https://onionoo.torproject.org/).

- **Last Updated:** 2026-12-30 22:44:58 UTC
- **Raw Archive Size:** 18M (`18173441` bytes)

## 📊 Node Statistics

| Filename | Description | IP Protocol | Status | Unique IP Count |
| :--- | :--- | :--- | :--- | :--- |
| `relays.txt` | All online Tor relays | IPv4 & IPv6 | Online | `9771` |
| `relays_v4.txt` | Online relays (IPv4 only) | IPv4 | Online | `7257` |
| `relays_v6.txt` | Online relays (IPv6 only) | IPv6 | Online | `2514` |
| `exits.txt` | All online Tor exit nodes | IPv4 & IPv6 | Online | `1759` |
| `exits_v4.txt` | Online exit nodes (IPv4 only) | IPv4 | Online | `1352` |
| `exits_v6.txt` | Online exit nodes (IPv6 only) | IPv6 | Online | `407` |
| `non_exits.txt` | All online Tor non-exit relays | IPv4 & IPv6 | Online | `8120` |
| `non_exits_v4.txt` | Online non-exit relays (IPv4 only) | IPv4 | Online | `5999` |
| `non_exits_v6.txt` | Online non-exit relays (IPv6 only) | IPv6 | Online | `2121` |
| `offline_relays.txt` | All offline Tor relays | IPv4 & IPv6 | Offline | `695` |
| `offline_relays_v4.txt` | Offline relays (IPv4 only) | IPv4 | Offline | `501` |
| `offline_relays_v6.txt` | Offline relays (IPv6 only) | IPv6 | Offline | `194` |
| `offline_exits.txt` | All offline Tor exit nodes | IPv4 & IPv6 | Offline | `139` |
| `offline_exits_v4.txt` | Offline exit nodes (IPv4 only) | IPv4 | Offline | `105` |
| `offline_exits_v6.txt` | Offline exit nodes (IPv6 only) | IPv6 | Offline | `34` |
| `offline_non_exits.txt` | All offline Tor non-exit relays | IPv4 & IPv6 | Offline | `558` |
| `offline_non_exits_v4.txt` | Offline non-exit relays (IPv4 only) | IPv4 | Offline | `397` |
| `offline_non_exits_v6.txt` | Offline non-exit relays (IPv6 only) | IPv6 | Offline | `161` |
| `onionoo_details.json.gz` | Full compressed raw Onionoo payload | JSON / Gzip (Level 9) | N/A | N/A |

## 🛠️ Usage Example

```bash
grep -Fxq "192.0.2.1" non_exits.txt && echo "Matched Tor Non-Exit Relay!"
```
