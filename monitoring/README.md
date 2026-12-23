# HDFS monitoring — Prometheus + Grafana

Status: **initial setup.** Targets default to an HDFS on the Docker host
(`host.docker.internal`) and the Alertmanager receiver is a no-op placeholder —
fill in real cluster hostnames and an alert destination before relying on it.

This is a standalone monitoring stack. It does not run HDFS itself; it scrapes
JMX-exporter endpoints exposed by your existing NameNode(s) and DataNode(s).
That keeps it usable whether HDFS runs on bare metal, VMs, or Docker, as long
as Prometheus can reach the exporter ports.

## Whiteboard map

```mermaid
flowchart LR
    subgraph HDFS["HDFS cluster"]
        NN["NameNode(s)<br/>active + standby<br/>JMX exporter :7071"]
        DN["DataNode(s)<br/>JMX exporter :7072"]
        HOST["Hosts (optional)<br/>node-exporter :9100"]
    end

    subgraph MON["Monitoring stack (this Compose file)"]
        PROM["Prometheus :9090<br/>scrape 15s · retain 30d<br/>recording + alert rules"]
        AM["Alertmanager :9093<br/>group · dedupe · route"]
        GRAF["Grafana :3000<br/>provisioned datasource<br/>+ HDFS overview dashboard"]
    end

    ONCALL["Slack / PagerDuty / email<br/>(destination TBD at sign-off)"]
    USER["You / on-call"]

    NN -->|"GET /metrics"| PROM
    DN -->|"GET /metrics"| PROM
    HOST -->|"GET /metrics"| PROM
    PROM -->|"firing alerts"| AM
    AM --> ONCALL
    GRAF -->|"PromQL"| PROM
    USER --> GRAF
    USER --> PROM
```

Data flow, in words:

1. Each NameNode/DataNode runs the Prometheus JMX exporter as a Java agent
   (configs in `jmx-exporter/`), exposing curated `hdfs_*` metrics on
   `:7071` / `:7072`.
2. Prometheus discovers targets from `prometheus/targets/*.json`
   (file service discovery — edit the JSON, no restart needed), scrapes every
   15s, evaluates `prometheus/alerts/hdfs.yml`, and forwards firing alerts to
   Alertmanager.
3. Alertmanager groups by alert/cluster, waits 30s to batch, repeats every
   4h, and inhibits warnings when the matching critical is already firing.
4. Grafana is provisioned from files — datasource and the
   "HDFS Overview" dashboard appear on first boot, no clicking required.

## Components

| Service | Image | Port | Notes |
|---|---|---|---|
| Prometheus | `prom/prometheus:v2.54.1` | 9090 | 30d / 10GB retention cap, lifecycle API on |
| Alertmanager | `prom/alertmanager:v0.27.0` | 9093 | Receiver is a no-op placeholder until sign-off |
| Grafana | `grafana/grafana:11.2.0` | 3000 | Admin password from `.env` |
| node-exporter | `prom/node-exporter:v1.8.2` | 9100 | Optional, `--profile host`, Linux hosts only |

Pin/upgrade these tags to whatever your project standardises on before merging.

## Alerts included

| Alert | Condition | Severity |
|---|---|---|
| `HdfsNameNodeDown` / `HdfsDataNodeDown` | target `up == 0` for 2m | critical / warning |
| `HdfsNoLiveDataNodes` | live DataNodes == 0 for 1m | critical |
| `HdfsDeadDataNodes` | dead DataNodes > 0 for 5m | warning |
| `HdfsCapacityHigh` / `HdfsCapacityCritical` | used > 80% / > 90% | warning / critical |
| `HdfsMissingBlocks` | missing blocks > 0 for 1m | critical |
| `HdfsCorruptBlocks` | corrupt blocks > 0 for 5m | critical |
| `HdfsUnderReplicatedBlocks` | > 1% of blocks for 15m | warning |
| `HdfsRpcQueueSlow` | avg RPC queue time > 100ms for 10m | warning |
| `HdfsJvmHeapHigh` | heap used > 85% of max for 15m | warning |
| `HostFilesystemAlmostFull` | node-exporter fs > 85% (optional profile) | warning |

Thresholds are starting points — tune them against a week of real data.

## Run it

```bash
cp .env.example .env        # set a real Grafana admin password
# 1. Point targets at your cluster:
#    prometheus/targets/namenode.json, datanode.json
# 2. Expose JMX metrics on each HDFS node (see below), then:
docker compose up -d
docker compose ps
curl -s localhost:9090/-/healthy
# Prometheus targets:  http://localhost:9090/targets
# Grafana:             http://localhost:3000  (admin / $GRAFANA_ADMIN_PASSWORD)
```

Default targets point at `host.docker.internal:7071/7072`, i.e. an HDFS
running on the same host as Docker. For a real cluster, replace them with
one entry per node and keep the `cluster` / `role` labels — dashboards and
alerts group on them. In an HA setup, scrape both NameNodes and label them
`ha_state: active|standby`; capacity/block alerts should be reviewed so a
standby doesn't double-fire (see sign-off questions).

### Exposing HDFS metrics (one-time, per node)

Download the JMX exporter javaagent jar, then add to the daemon's opts, e.g.
in `hadoop-env.sh`:

```bash
# NameNode
export HDFS_NAMENODE_OPTS="-javaagent:/opt/jmx_prometheus_javaagent.jar=7071:/opt/hdfs-monitoring/jmx-exporter/namenode.yml $HDFS_NAMENODE_OPTS"
# DataNode
export HDFS_DATANODE_OPTS="-javaagent:/opt/jmx_prometheus_javaagent.jar=7072:/opt/hdfs-monitoring/jmx-exporter/datanode.yml $HDFS_DATANODE_OPTS"
```

Restart the daemon and check `curl localhost:7071/metrics | grep hdfs_`.
MBean names/ports vary by Hadoop version and config (e.g. the RPC port in
`RpcActivityForPort8020`) — if a metric is missing, compare against the
node's `/jmx` endpoint and adjust the patterns in `jmx-exporter/*.yml`.
If you can't restart daemons to add a javaagent, the alternative is a
sidecar exporter that polls `/jmx`; that changes the target config but not
Prometheus/Grafana/alerts much — flag it at sign-off.

## Validate before merging

```bash
docker compose config -q
docker run --rm -v "$PWD/prometheus:/etc/prometheus" \
  --entrypoint promtool prom/prometheus:v2.54.1 \
  check config /etc/prometheus/prometheus.yml
docker compose up -d && curl -s 'localhost:9090/api/v1/targets' | head
```

Then fire a test alert (stop one DataNode exporter, or temporarily lower a
threshold) and confirm it lands in Alertmanager and your chosen receiver.

## Configuration TODOs

1. **Alert destination** — Slack channel, PagerDuty, email, or other?
   (Alertmanager receiver is a placeholder until then.)
2. **Where HDFS runs** — bare metal / VMs / Kubernetes / Docker? Hostnames
   and whether NameNode HA is in play (affects targets and alert routing).
3. **JMX javaagent OK?** It needs a daemon restart per node. If not, we
   switch to polling `/jmx` from a sidecar.
4. **Retention & HA** — single Prometheus with 30d local retention, or do
   you need a pair / long-term storage (Thanos, Mimir, remote-write)?
5. **Auth** — Grafana local admin only, or SSO (OIDC/LDAP)? Should
   Prometheus/Alertmanager sit behind your reverse proxy / VPN?
6. **Thresholds** — capacity 80/90, RPC queue 100ms, heap 85%: sane for
   your cluster size and workload?
7. **Repo details for the PR** — repo URL, base branch, and where in the
   tree this should live (e.g. `monitoring/`).
