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
