Currently available exporters are listed here and planned exporters are listed in [issues](https://github.com/uption/uption/issues?q=is%3Aopen+is%3Aissue+label%3A%22Category%3A+Exporter%22). Please open a new issue if you can not find a suitable exporter for your needs.

Many exporters support configuring settings like timeouts and credentials. See all the supported settings from [configuration](https://github.com/uption/uption/wiki/Configuration) page.

### InfluxDB

Exports collected metrics to InfluxDB database using InfluxDB API. Exporter supports InfluxDB API v1 and v2. Supported authentication method for v1 API is Basic Authentication and token authentication for v2 API.

### Stdout

Stdout exporter prints the collected message to stdout. Currently, only one format is supported but a feature to allow configuring different formats is planned for a future release ([#72](https://github.com/uption/uption/issues/72)).

Example message:
```
[2020-05-20T15:54:51.281101282+00:00, source=ping host=8.8.8.8 hostname=uption-local] latency=20.907
[2020-05-20T15:54:51.452742003+00:00, source=http hostname=uption-local url=https://www.google.com/] latency=144 status_code=200
```