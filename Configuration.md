# Configuration file

Uption configuration can be defined in multiple formats. Repository contains an [example configuration](https://github.com/uption/uption/blob/master/uption.toml) in TOML format. Other supported formats are JSON, YAML, HJSON and INI.

Configuration file name should be `uption` appended with file extension of on of the supported file formats. For example, `uption.toml` or `uption.json`. Configuration file can be loaded from two locations:

1. From `/etc/uption/` if the folder exists.
2. Otherwise current folder is used.

It is also possible to define testing configuration file in the current folder. This file is not mandatory and it is mainly useful when developing Uption. Filename for the testing configuration is `uption.local.toml`. Testing configuration is loaded after the main configuration file so it can be used to override configuration values.

# Environment variables

All configuration options can be set also using environment variables. Environment variables have a higher precedence than the options in configuration file, so they can be used to override configuration values. Environment variable names need to be prefixed with `UPTION` and underscore is used as a separator for different sections. For example:

```
UPTION_GENERAL_HOSTNAME=uption-1
UPTION_LOGGING_LEVEL=info
UPTION_COLLECTORS_PING_ENABLED=false
```

# Configuration options

## Section: general

**hostname**

- Type: string
- Default: system hostname
- Description: Hostname that will be added as a tag to the exported messages.


## Section: logging

**level**

- Type: string
- Default: `"info"`
- Example: `"off"`, `"error"`, `"warn"`, `"info"`, `"debug"`, `"trace"`
- Description: Logging level. Log messages below this level will not be logged.

**enable_stdout**

- Type: boolean
- Default: true
- Description: If set to false, log messages will not be sent to stdout.

**log_file**

- Type: string
- Required: false
- Example: `"/var/log/uption.log"`
- Description: If defined, logs will be appended to the given file path.

## Section: collectors

**interval**

- Type: integer
- Default: 300 (5 minutes)
- Description: Collector execution interval in seconds. This value defines how often collector jobs are executed.

### Subsection: dns

**enabled**

- Type: boolean
- Default: false
- Description: Defines if this collector is enabled.

**timeout**

- Type: integer
- Default: 30
- Description: Timeout in seconds. Collection fails if a response to the sent DNS query is not received before the timeout is exceeded.

**dns_servers**

- Type: list[string]
- Required: true (if collector is enabled)
- Example (TOML): `["1.1.1.1", "8.8.8.8"]`
- Description: A list of DNS-server IP-addresses.

**hosts**

- Type: list[string]
- Required: true (if collector is enabled)
- Example (TOML): `["example.com", "8.8.8.8"]`
- Description: A list of target hosts or IP-addresses for DNS collector.

### Subsection: http

**enabled**

- Type: boolean
- Default: false
- Description: Defines if this collector is enabled.

**timeout**

- Type: integer
- Default: 30
- Description: Timeout in seconds. Collection fails if no response is received to the HTTP request before the timeout is exceeded.

**urls**

- Type: list[string]
- Required: true (if collector is enabled)
- Example (TOML): `["http://example.com/", "https://www.google.com/"]`
- Description: A list of target URLs for HTTP collector. The values need to be valid HTTP/S URLs.

### Subsection: ping

**enabled**

- Type: boolean
- Default: false
- Description: Defines if this collector is enabled.

**timeout**

- Type: integer
- Default: 30
- Description: Timeout in seconds. Collection fails if no ICMP echo response is received before the timeout is exceeded.

**hosts**

- Type: list[string]
- Required: true (if collector is enabled)
- Example (TOML): `["example.com", "8.8.8.8"]`
- Description: A list of target hosts or IP-addresses for ping collector.

### Subsection: wireless

**enabled**

- Type: boolean
- Default: false
- Description: Defines if this collector is enabled.

## Section: exporters

**exporter**

- Type: string
- Default: `"stdout"`
- Example: `"stdout"`, `"influxdb"`, `"logger"`
- Description: Defines the used exporter. Only one exporter can be active at a time.

### Subsection: influxdb

**version**

- Type: string
- Default: `"v2"`
- Example: `"v1"`, `"v2"`
- Description: InfluxDB API version.

**url**

- Type: string
- Required: true (if exporter is enabled)
- Example: `"https://eu-central-1-1.aws.cloud2.influxdata.com"`
- Description: InfluxDB API base URL.

**bucket**

- Type: string
- Required: true (for API v2)
- Description: InfluxDB v2 target bucket.

**organization**

- Type: string
- Required: true (for API v2)
- Description: InfluxDB v2 target organization.

**token**

- Type: string
- Required: true (for API v2)
- Description: InfluxDB v2 authentication token.

**database**

- Type: string
- Required: true (for API v1)
- Description: InfluxDB v1 target database.

**username**

- Type: string
- Required: true (for API v1)
- Description: InfluxDB v1 username for Basic Authentication.

**token**

- Type: string
- Required: true (for API v1)
- Description: InfluxDB v1 password for Basic Authentication.

**timeout**

- Type: integer
- Default: 30
- Description: Request timeout in seconds. Exporting fails if no response is received from the InfluxDB server before the timeout is exceeded.
