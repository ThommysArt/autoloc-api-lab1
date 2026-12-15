# AutoLoc monitoring notes

## Architecture

Spring Boot Actuator exposes `/actuator/health` and `/actuator/prometheus`. Micrometer formats the application metrics in Prometheus exposition format. Prometheus scrapes the Spring Boot endpoint every five seconds. Grafana queries Prometheus and displays the collected time series in the `AutoLoc — Application Monitoring` dashboard.

```text
Spring Boot Actuator
        |
        | /actuator/prometheus
        v
Micrometer Prometheus registry
        |
        v
Prometheus container ----> Grafana container
```

## Configuration

- `pom.xml` contains `spring-boot-starter-actuator` and `micrometer-registry-prometheus`.
- `application.properties` exposes only `health` and `prometheus` actuator endpoints.
- `monitoring/prometheus.yml` scrapes `host.docker.internal:8081/actuator/prometheus` every five seconds.
- `docker-compose.yml` runs Prometheus on port `9090` and Grafana on port `3000`.
- The Prometheus data source in Grafana uses `http://prometheus:9090`, the Docker service name.

## Selected metrics

| Panel | PromQL query | Meaning |
|---|---|---|
| JVM memory used | `sum by (area) (jvm_memory_used_bytes)` | Memory used by JVM heap and non-heap areas. |
| CPU usage | `process_cpu_usage` | CPU usage of the Spring Boot process. |
| HTTP request rate | `sum(rate(http_server_requests_seconds_count[1m]))` | HTTP requests per second observed by Spring Boot. |
| HTTP average response time | `sum(rate(http_server_requests_seconds_sum[1m])) / sum(rate(http_server_requests_seconds_count[1m]))` | Mean request duration over the last minute. |
| Live threads | `jvm_threads_live_threads` | Number of live JVM threads. |

The lab also suggested a p95 latency panel using `http_server_requests_seconds_bucket`. The current Spring Boot metrics expose `http_server_requests_seconds` as a summary with `_sum`, `_count` and `_max`, but no Prometheus histogram buckets, so the dashboard uses average response time instead of p95.

## Verification

- `GET /actuator/health` returned HTTP 200 with database and disk status `UP`.
- `GET /actuator/prometheus` returned HTTP 200 with JVM and HTTP metrics.
- Prometheus target `host.docker.internal:8081` was `UP`.
- Grafana dashboard `AutoLoc — Application Monitoring` contains five panels.
- Repeated requests to `/api/public/ping` and authenticated `/api/hello` generated visible request-rate and JVM metric changes.
- The default Grafana admin password was changed during verification.

## Issues resolved

1. **Port 8080 was already occupied.** A Jenkins process was listening on port 8080, so Spring Boot was configured to use port `8081` and Prometheus was pointed at `host.docker.internal:8081`. This avoided stopping an unrelated system service.
2. **Docker Desktop was installed but not running.** `docker desktop start` was used to start the Docker Desktop engine before running `docker compose up -d`.
3. **Linux container-to-host DNS.** `extra_hosts: host.docker.internal:host-gateway` was added so Prometheus can reach the Spring Boot application running on the host.
4. **Missing histogram buckets for p95.** The response-time panel was changed to average latency because the exposed metric did not include `_bucket` series.
