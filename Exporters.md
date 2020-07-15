Currently available exporters are listed here and planned exporters are listed in [issues](https://github.com/uption/uption/issues?q=is%3Aopen+is%3Aissue+label%3A%22Category%3A+Exporter%22). Please open a new issue if you can not find a suitable exporter for your needs.

Many exporters support configuring settings like timeouts and credentials. See all the supported settings from [configuration](https://github.com/uption/uption/wiki/Configuration) page.

### InfluxDB

Exports collected metrics to InfluxDB database using InfluxDB API. Exporter supports InfluxDB API v1 and v2. Supported authentication method for v1 API is Basic Authentication and token authentication for v2 API.

### Logger

Log exporter uses Uption log configuration to export messages. The messages are formatted in the same way as other log messages. It depends on your log configuration where the messages are exported (eg. stdout or file).

Example log message:
```
[uption-local] INFO [2020-06-02T13:47:27.712974699+00:00] timestamp="2020-06-02T13:47:27.712706826+00:00" source="ping" host="8.8.8.8" latency="18.668"
[uption-local] INFO [2020-06-02T13:47:28.306499668+00:00] timestamp="2020-06-02T13:47:28.305350494+00:00" source="http" url="http://example.com/" latency="407" status_code="200"
```

### Stdout

Stdout exporter prints the collected message to stdout. Currently, only one format is supported but a feature to allow configuring different formats is planned for a future release ([#72](https://github.com/uption/uption/issues/72)).

Example message:
```
[2020-06-02T13:51:30.826568564+00:00] [source="ping" host="8.8.8.8" hostname="uption-local"] latency="49.587"
[2020-06-02T13:51:31.715980180+00:00] [source="http" hostname="uption-local" url="http://example.com/"] latency="277" status_code="200"
```