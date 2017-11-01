# InfluxDB Output

This module lets you send your collected statistics to [InfluxDB](https://www.influxdata.com/time-series-platform/influxdb/) which you can then read back with something like [Grafana](https://grafana.com/)

## Configuration

```toml
[output.influxdb]
enabled=true
address="http://localhost:8086"
username=""
password=""
timeout="5s"
insecure=false
database="nbntest"
```

### Enabled (bool)
This is quite self explanatory

### Address (url)
The http url for your [InfluxDB](https://www.influxdata.com/time-series-platform/influxdb/) installation

### Username (string)
Optional username for your [InfluxDB](https://www.influxdata.com/time-series-platform/influxdb/) installation

### Password (string)
Optional username for your [InfluxDB](https://www.influxdata.com/time-series-platform/influxdb/) installation

### Timeout (duration)
The timeout for sending data to your [InfluxDB](https://www.influxdata.com/time-series-platform/influxdb/) installation.

A duration a sequence of decimal numbers, each with optional fraction and a unit suffix, such as "300ms", "1.5h" or "2h45m". Valid time units are "ns", "us" (or "µs"), "ms", "s", "m", "h".

### Insecure (bool)
This only takes effect if you specify a https url, if you have a self signed certificate or otherwise invalid ssl certificate then please set this to true


### Database (string)
The database to create and write to