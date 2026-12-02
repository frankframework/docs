---
sidebar_position: 3
---

# Metrics

The Frank!Framework collects metrics with [Micrometer](https://micrometer.io/). Besides per-pipe duration and size, the following are exported: JVM memory,
threads, GC, CPU and classloader metrics, Log4j2 metrics, and disk usage of `log.dir`.

## Enabling a Metrics Exporter

Each exporter (registry) is switched on with a property in the form `management.metrics.export.<name>.enabled`. Set it to `true` in your properties file:

```properties
management.metrics.export.prometheus.enabled=true
```

or pass it as a JVM parameter (e.g.: `-Dmanagement.metrics.export.prometheus.enabled=true`).

Multiple exporters can be enabled at the same time. Each exporter also has a `configurator` property that names the registry factory class. Keep the default
unless you want to replace the implementation.

## Supported Metric export types

| Name         | Type       | Default | Description                                                                       |
|--------------|------------|---------|-----------------------------------------------------------------------------------|
| `local`      | In-process | `true`  | Keeps metrics in memory for the Frank!Console statistics.                         |
| `prometheus` | Pull       | `false` | Exposes the endpoint `GET /metrics/prometheus` which can be scraped by Prometheus |
| `cloudwatch` | Push       | `false` | Publishes metrics to Amazon CloudWatch.                                           |
| `statsd`     | Push       | `false` | Publishes metrics to StatsD.                                                      |
| `influx`     | Push       | `false` | Publishes metrics to InfluxDB.                                                    |
| `kairos`     | Push       | `false` | Publishes metrics to KairosDB.                                                    |

## Exporter Properties

### Local

```properties
management.metrics.export.local.enabled=true
```

### Prometheus

```properties
management.metrics.export.prometheus.enabled=true
```

### Amazon CloudWatch

```properties
management.metrics.export.cloudwatch.enabled=true
management.metrics.export.cloudwatch.namespace=${instance.name.lc}
management.metrics.export.cloudwatch.step=15m
```

- `namespace`: the CloudWatch metric namespace. Defaults to the lowercase instance name.
- `step`: how often meters are published.

### StatsD

```properties
management.metrics.export.statsd.enabled=true
management.metrics.export.statsd.flavor=etsy
management.metrics.export.statsd.step=15m
```

- `flavor`: one of `etsy`, `datadog`, `telegraf` or `sysdig`.
- `step`: how often meters are published.

### InfluxDB

```properties
management.metrics.export.influx.enabled=true
management.metrics.export.influx.uri=http://localhost:8086
management.metrics.export.influx.org=waf
management.metrics.export.influx.bucket=${instance.name.lc}
management.metrics.export.influx.authAlias=influx
```

- `uri`: the InfluxDB write endpoint.
- `org`: the InfluxDB organization.
- `bucket`: the InfluxDB bucket. Defaults to the lowercase instance name.
- `authAlias`: the auth alias holding the credentials (username/password or token).

### KairosDB

```properties
management.metrics.export.kairos.enabled=true
management.metrics.export.kairos.uri=http://localhost:8080/api/v1/datapoints
management.metrics.export.kairos.authAlias=
```

- `uri`: the KairosDB write endpoint.
- `authAlias`: the auth alias holding the credentials. Leave empty for no authentication.


## See also
More information on all the separate properties can be found in the [FF!Reference](https://reference.frankframework.org/#/properties?property=management.metrics.export.local.enabled).