Currently available collectors are listed here and planned collectors are listed in [issues](https://github.com/uption/uption/issues?q=is%3Aopen+is%3Aissue+label%3A%22Category%3A+Collector%22). Please open a new issue if you can not find a suitable collector for your needs.

Many collectors support configuring settings like timeouts and test targets. See all the supported settings from [configuration](https://github.com/uption/uption/wiki/Configuration) page.

## DNS

DNS collector makes a DNS query (A record) to a hostname and records the time to finish the query. Multiple destination DNS servers can be configured.

**Tags**:
- `dns_server`: DNS server used to complete the query.
- `host`: Target host or IP-address.

**Metrics**:
- `latency`: DNS query latency in milliseconds.

## HTTP

HTTP collector sends a HEAD request to the configured URL and records time it took to complete the request.

**Tags**:
- `url`: Target URL.

**Metrics**:
- `latency`: HTTP request latency in milliseconds.
- `status_code`: HTTP status code of the returned response.

## Ping

Ping collector sends an ICMP echo message to the configured host or IP-address and records the round trip time (RTT). This collector uses `ping` utility of the host operating system. Only `iputils-ping` is guaranteed to work. 

**Tags**:
- `host`: Target host or IP-address.

**Metrics**:
- `latency`: ICMP echo message round trip time in milliseconds.

## Wireless

Wireless collector uses Netlink protocol to gather information about wireless interfaces and connected wireless stations from the operating system. 

### Wireless interface

**Tags**:
- `name`: Interface name.
- `interface_mac`: Interface MAC-address.
- `ssid`: Connected SSID.

**Metrics**:
- `frequency`: Channel frequency in MHz.
- `channel_width`: Wireless channel width in MHz.
- `tx_power`: Transmit power level in dBm.

### Wireless stations

**Tags**:
- `interface_mac`: Interface MAC-address.
- `station_mac`: Station MAC-address (BSSID).

**Metrics**:
- `signal_strength`: Signal strength of last received PPDU in dBm.
- `rx_bytes`: Total received bytes (MPDU length) from this station.
- `tx_bytes`: Total transmitted bytes (MPDU length) to this station.
- `rx_packets`: Total received packet (MSDUs and MMPDUs) from this station.
- `tx_packets`: Total transmitted packet (MSDUs and MMPDUs) to this station.
- `tx_retries`: Total retries (MPDUs) to this station.
- `tx_failed`: Total failed packets (MPDUs) to this station.
- `rx_bitrate`: Receive bitrate in 100kbit/s.
- `rx_mcs`: Receive MCS index.
- `rx_connection_type`: Receive connection type (HT, VHT, HE).
- `tx_bitrate`: Transmit bitrate in 100kbit/s.
- `tx_mcs`: Transmit MCS index.
- `tx_connection_type`: Transmit connection type (HT, VHT, HE).
