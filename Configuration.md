
## Section: general

**hostname**

- Type: string
- Required: true
- Description: Hostname that will be added as a tag to the exported messages.


## Section: logging

**level**

- Type: string
- Required: true
- Example: `"off"`, `"error"`, `"warn"`, `"info"`, `"debug"`, `"trace"`
- Description: Logging level. Log messages below this level will not be logged.

**enable_stdout**

- Type: boolean
- Required: true
- Description: If set to false, log messages will not be sent to stdout.

**log_file**

- Type: string
- Required: false
- Example: `"/var/log/uption.log"`
- Description: If defined, logs will be appended to the given file path.


## collectors

### ping

### http

## exporters

### influxdb