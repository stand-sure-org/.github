# Stand Sure Observability Standard

Every long-running Stand Sure daemon, MCP server, and scheduled batch job should be inspectable without adding operational clutter. This document defines the default telemetry contract across Stand Sure repositories and local workstations.

---

## 1. Signal Contract (Defaults)

| Signal | Default Path | When to Use |
| --- | --- | --- |
| **Metrics (daemons & batch jobs)** | **OTLP/HTTP push** → `http://127.0.0.1:4318/v1/metrics` with `service.name` and stable `service.instance.id` (`hostname`) | Default for Python, Go, Node, Elixir, Swift, and .NET services — requires zero per-service Prometheus scrape config and works for both daemons and short-lived jobs. |
| **Metrics (HTTP-native pull)** | Expose `/metrics` (or `/metricsz`) on loopback (`127.0.0.1:<port>`) and register a dedicated `job` file under `prometheus-configs/` | Acceptable when the runtime already ships an HTTP Prometheus exporter (e.g., ASP.NET Core). Avoid mixing services into scratch scrape jobs. |
| **Logs** | Structured JSONL (or single-line structured logs) under `~/Library/Logs/<service>/` (macOS) or stdout/journald (Linux), shipped to Loki via Vector using `fingerprint.strategy: device_and_inode` | Always include `service_name` label. Never log credentials, bearer tokens, or raw secrets. |
| **Traces** | **Opt-in** via standard `OTEL_EXPORTER_OTLP_ENDPOINT` (e.g. `http://127.0.0.1:4318/v1/traces`) | Keep off by default in high-frequency tight loops; enable for request/RPC pipelines and multi-agent traces. |

---

## 2. Minimum Metrics by Service Type

### Long-Running Daemons & HTTP/MCP Services
- **Liveness / uptime:** process start timestamp or periodic heartbeat gauge (or Prometheus `up`).
- **Throughput & errors:** `<service>_requests_total{op,status}` (or `<service>_events_total{kind,outcome}`).
- **Latency:** `<service>_request_duration_seconds` histogram with bounded low-cardinality labels (never put user IDs, file paths, or session UUIDs in metric labels).

### Scheduled Batch Jobs (`launchd` / `cron` / systemd timers)
Emit at least **three metrics** on every run (via OTLP/HTTP `:4318/v1/metrics` or Pushgateway `:9091`):
1. `<job>_last_run_timestamp_seconds`
2. `<job>_last_success_timestamp_seconds`
3. `<job>_duration_seconds`

This allows a single dead-man alert (`time() - <job>_last_success_timestamp_seconds > threshold`) across all scheduled jobs.

---

## 3. Dashboards & Alerts

- Prefer **provisioned Grafana JSON + YAML** over ad-hoc UI edits.
- Only ship a dedicated dashboard when a service has domain-specific SLOs (follow the `deploy/grafana/{dashboards,provisioning,install.sh}` pattern used by `cygnus-seshat`).
- Otherwise, rely on the shared **Service Fleet Overview** dashboard (liveness, scheduled job freshness, Loki error volume by `service_name`).

---

## 4. Per-Repository `docs/observability.md` Template

Every service or scheduled job repository should include a short `docs/observability.md` (~30–40 lines) answering five questions for operators and users:

```markdown
# Observability — <service-name>

- **Service name (`service.name`):** `<service-name>`
- **Health endpoint:** `http://127.0.0.1:<port>/health` (or `N/A — scheduled batch job`)
- **Log location:** `~/Library/Logs/<service-name>/`

## Configuration
| Environment Variable | Default | Purpose |
| --- | --- | --- |
| `OTEL_EXPORTER_OTLP_ENDPOINT` | unset (disabled) | Base OTLP/HTTP endpoint (e.g. `http://127.0.0.1:4318`) |

## Emitted Metrics
- `<metric_name>` — brief description and allowed labels.

## Quick Debug Queries
- **PromQL:** `rate(<metric_name>[5m])`
- **LogQL:** `{service_name="<service-name>"} |= "error"`
```
