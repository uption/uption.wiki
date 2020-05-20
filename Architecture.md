Uption has a concept of _collectors_ and _exporters_. Collectors generate metrics based on different tests and exporters export the generated data.

## Collecting data

Uption runs as a service and it has an internal scheduler that starts different collection jobs based on the configured interval. By design, only one collection job runs at a time so that different collection jobs would not intefere with each other.

## Exporting data

Data export starts as soon as new metrics become available from collectors. Internally Uption passes messages between collector scheduler and exporter scheduler. Exporter scheduler automatically retries to export a message if exporting fails, for example, because of a network error. Exponential backoff and jitter features are used to avoid network congestion.

### Exported messages

Exported messages contain the following information:

- **Timestamp**: Time when the data was collected.
- **Source**: This indicates which collector created the message. For example, `http` or `ping`.
- **Tags**: Tags are additional metadata to appended to the message. For example, ping collector adds the target host or IP-address as a tag. `hostname` tag is automatically added to all messages.
- **Metrics**: Collected metrics. For example, HTTP collector adds latency and status code metrics to the message.

