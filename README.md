# GreenNode vMonitor data source for Grafana

A Grafana data source plugin for
[GreenNode vMonitor Platform](https://docs.greennode.ai/vmonitor) — the GreenNode
service for collecting, analysing and alerting on metric and log data from
GreenNode, other clouds, or on-premise environments.

The plugin covers two of vMonitor's three service groups, **Metric** and
**Log**; Synthetic tests are not supported.

- **Query editor** mirrors the vMonitor widget builder: metric, statistic,
  dimension filters, group-by, and the Rank / Rollup / Rate / Timeshift / Reduce
  functions.
- **Expression mode** evaluates arithmetic over sibling queries by their refId,
  e.g. `A / B * 100`.
- **Log queries** against a vMonitor log project, with the same filter operators
  as the vMonitor log search, rendered as log lines, a table, or a count over
  time.
- **Alerting** on metrics, and on the count of matching logs — the equivalent of
  vMonitor's Metric Alarm, and of a log alarm's *Frequency* and *Flatline*
  types. Quiet periods are reported as `0` rather than as missing data, so a
  rule can fire on logs stopping as well as spiking; a log **Group by** raises
  one alert instance per group value.
- **Template variables** via `metrics()`, `dimensions(metric)`,
  `dimensionValues(metric, key)`, `infrastructure(product[, region])` and
  `regions(product)`.
- **Bundled dashboards** for Host, vServer, vLB, vDB (relational and Kafka),
  vStorage (project and bucket) and vBackup.

## Requirements

- Grafana >= 12.3.0
- Node.js >= 22 and Go (matching `go.mod`) to build from source
- A GreenNode IAM access key (client id + client secret) with vMonitor read
  permission

## Configuration

| Field | Description |
| --- | --- |
| API URL | vMonitor API base URL. Defaults to `https://vmonitorapis.vngcloud.vn/vmonitor-api/api`. The log search API is derived from it and is not configurable. |
| Client ID | IAM access key id. |
| Client Secret | IAM access key secret. Stored encrypted and only ever read by the backend. |
| Token URL | IAM token-exchange endpoint. Leave blank for the default. |

The backend exchanges the access key for a Bearer token and caches it until it
expires; the secret never reaches the browser.

### Dashboards

The bundled dashboards populate their resource picker from the vMonitor
*infrastructure* endpoints rather than from the metric dimensions, so they list
every resource of a product — including those without detailed monitoring
enabled. Each panel query carries a `product:<name>` dimension filter, which is
what makes the platform-level metrics of an unmonitored resource reachable.

Host dashboards are the exception: their metrics come from the in-VM agent and
carry no `product` dimension.

## Development

### Backend

Build the plugin binaries for every supported platform:

```bash
mage -v
```

Run `mage -l` to list the other targets.

### Frontend

```bash
npm install
npm run dev     # watch mode
npm run build   # production build
```

### Run it locally

```bash
export VM_CLIENT_ID=... VM_CLIENT_SECRET=...
npm run server
```

That starts Grafana on <http://localhost:3000> with `dist/` mounted as the
plugin and the data source provisioned from
`provisioning/datasources/datasources.yml`. Build the backend and frontend at
least once first, otherwise `dist/` is empty.

### Checks

```bash
npm run typecheck
npm run lint
go vet ./...
```

## Packaging

```bash
npm run build && mage -v
npm run sign
```

See the Grafana docs on
[packaging a plugin](https://grafana.com/developers/plugin-tools/publish-a-plugin/package-a-plugin).

## GreenNode documentation

- [vMonitor Platform](https://docs.greennode.ai/vmonitor)
- [What is vMonitor Platform Metric?](https://docs.greennode.ai/vmonitor/vmonitor-platform-la-gi/vmonitor-platform-metric-la-gi)
- [What is vMonitor Platform Log?](https://docs.greennode.ai/vmonitor/vmonitor-platform-la-gi/vmonitor-platform-log-la-gi)
- [Metric query](https://docs.greennode.ai/vmonitor/dashboards/dashboard/query/metric-query)
  and [Log query](https://docs.greennode.ai/vmonitor/dashboards/dashboard/query/log-query)
- [Metric Alarm](https://docs.greennode.ai/vmonitor/dashboards/alarm/metric-alarm)
  and [Log Alarm](https://docs.greennode.ai/vmonitor/dashboards/alarm/log-alarm)

## License

Apache-2.0. See [LICENSE](LICENSE).
