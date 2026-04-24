````markdown
# Docker Engine + cAdvisor + Prometheus Monitoring Lab

This project documents a simple monitoring lab where I enabled Docker Engine metrics, deployed cAdvisor for container metrics, and scraped both with Prometheus on an Ubuntu host.
The write-up for this project can be found [here](https://dteimuno.medium.com/installing-docker-on-local-machine-enabling-prometheus-monitoring-of-docker-containers-d3cf4ee42905)
The goal was to learn monitoring step by step before scaling the setup to multiple Docker Swarm nodes.

---

## Lab Goals

- Enable **Docker Engine metrics**
- Deploy **cAdvisor** for container-level metrics
- Configure **Prometheus** to scrape:
  - Prometheus itself
  - node_exporter targets
  - Docker Engine metrics
  - cAdvisor metrics
- Run a stress container and observe resource usage with **PromQL**

---

## Architecture

- **Prometheus**: collects and stores metrics
- **Docker Engine metrics**: daemon-level Docker metrics
- **cAdvisor**: container CPU, memory, filesystem, and network metrics
- **node_exporter**: host-level Linux metrics
- **stress-ng container**: generates CPU and memory load for testing

---

## 1. Enable Docker Engine Metrics

Edit Docker's daemon configuration:

```json
{
  "metrics-addr": "0.0.0.0:9323",
  "experimental": true
}
````

Restart Docker:

```bash
sudo systemctl restart docker
```

Verify the metrics endpoint:

```bash
curl http://localhost:9323/metrics
```

### Notes

* `metrics-addr` exposes Docker daemon metrics for Prometheus scraping.
* `0.0.0.0:9323` allows remote scraping.
* For local-only testing, `127.0.0.1:9323` can be used instead.

---

## 2. Deploy cAdvisor

I used Docker Compose to run cAdvisor.

### `docker-compose.yaml`

```yaml
services:
  cadvisor:
    image: ghcr.io/google/cadvisor
    container_name: cadvisor
    privileged: true
    devices:
      - /dev/kmsg:/dev/kmsg
    volumes:
      - /:/rootfs:ro
      - /var/run:/var/run:ro
      - /sys:/sys:ro
      - /var/lib/docker:/var/lib/docker:ro
      - /dev/disk:/dev/disk:ro
    ports:
      - "8080:8080"
```

Start cAdvisor:

```bash
docker compose up -d
```

Verify:

```bash
docker ps -a
curl http://localhost:8080/metrics | head
```

### Notes

* Older tutorials may use `gcr.io/cadvisor/cadvisor` and port `8000`.
* In this lab I moved to the current pattern with:

  * `ghcr.io/google/cadvisor`
  * port `8080`

---

## 3. Prometheus Configuration

### `prometheus.yml`

```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

alerting:
  alertmanagers:
    - static_configs:
        - targets: []

rule_files: []

scrape_configs:
  - job_name: "prometheus"
    static_configs:
      - targets: ["localhost:9090"]
        labels:
          app: "prometheus"

  - job_name: "nodes"
    static_configs:
      - targets: ["52.204.41.75:9100"]
        labels:
          monitoring: "node1"
      - targets: ["32.193.185.70:9100"]
        labels:
          monitoring: "node2"

  - job_name: "docker-engine"
    static_configs:
      - targets: ["localhost:9323"]
        labels:
          server: "main"

  - job_name: "cadvisor"
    static_configs:
      - targets: ["localhost:8080"]
        labels:
          cadvisor_node: "main"
```

Validate config:

```bash
promtool check config /etc/prometheus/prometheus.yml
```

Reload or restart Prometheus after updating the config.

---

## 4. Important Lessons Learned

### `0.0.0.0` is not a scrape target

I initially tried using:

```yaml
targets: ["0.0.0.0:9323"]
```

That is not ideal as a Prometheus target. `0.0.0.0` is a bind/listen address, not a normal destination to scrape.

Use:

* `localhost:9323` if Prometheus runs on the same host
* `<server-ip>:9323` if scraping remotely

---

### Prometheus config does not affect local curl

I initially wondered whether a failed curl to cAdvisor was caused by not yet adding it to `prometheus.yml`.

It was not.

This command:

```bash
curl http://localhost:8080/metrics
```

tests the endpoint directly on the host. If that fails, the issue is with cAdvisor, port mapping, or container startup, not Prometheus.

---

### `--rm` removes evidence

I ran a stress test container with:

```bash
docker run -d --name stress-heavy --rm ...
```

When the container exited, Docker removed it immediately. That made it look like the container "disappeared."

To debug short-lived containers, it is better to omit `--rm` first.

---

### `docker service ls`, not `docker services ls`

I tried:

```bash
docker services ls
```

The correct command is:

```bash
docker service ls
```

---

### `chmod 666 /var/run/docker.sock` is not a good permanent fix

I temporarily changed socket permissions to get Docker working, but this is not recommended for long-term use.

A better fix is to add the user to the `docker` group:

```bash
sudo usermod -aG docker $USER
newgrp docker
```

---

## 5. Run a Stress Container

To generate CPU and memory load, I used `stress-ng`.

### Example

```bash
docker run -d --name stress-heavy \
  polinux/stress-ng \
  --cpu 4 \
  --vm 1 \
  --vm-bytes 512M \
  --timeout 5m
```

For easier debugging, run **without** `--rm`.

Check status:

```bash
docker ps -a
docker logs stress-heavy
docker inspect stress-heavy --format='exit={{.State.ExitCode}} oom={{.State.OOMKilled}} status={{.State.Status}} error={{.State.Error}}'
```

Watch live stats:

```bash
docker stats
```

---

## 6. Useful PromQL Queries

### Confirm scrape targets are up

```promql
up
```

### Check Docker Engine target

```promql
up{job="docker-engine"}
```

### Check cAdvisor target

```promql
up{job="cadvisor"}
```

### Container CPU usage

```promql
rate(container_cpu_usage_seconds_total[1m])
```

### Top CPU-consuming containers

```promql
topk(10, sum by (name) (rate(container_cpu_usage_seconds_total[1m])))
```

### Container memory usage

```promql
sum by (name) (container_memory_usage_bytes)
```

### Container working set memory

```promql
sum by (name) (container_memory_working_set_bytes)
```

### Show only stress containers

```promql
rate(container_cpu_usage_seconds_total{name=~".*stress.*"}[1m])
```

```promql
container_memory_usage_bytes{name=~".*stress.*"}
```

---

## 7. Suggested Next Steps

After validating everything on one node:

* add Docker metrics to all swarm nodes
* deploy cAdvisor on all nodes
* scrape them with static targets
* later move to Docker Swarm service discovery

Example multi-node static scrape approach:

```yaml
- job_name: "docker-engine"
  static_configs:
    - targets:
        - "node1-ip:9323"
        - "node2-ip:9323"
        - "node3-ip:9323"

- job_name: "cadvisor"
  static_configs:
    - targets:
        - "node1-ip:8080"
        - "node2-ip:8080"
        - "node3-ip:8080"
```

---

## 8. Summary

This lab helped me learn the difference between:

* **Docker Engine metrics** for daemon-level monitoring
* **cAdvisor metrics** for container-level monitoring
* **node_exporter metrics** for host-level monitoring

It also helped me practice:

* configuring Prometheus scrape jobs
* validating Prometheus config
* troubleshooting container ports and startup issues
* generating stress and observing it with PromQL

The biggest takeaway was to keep the setup simple at first:
**one node, one Prometheus config, one cAdvisor instance, one stress container**.

Once that works, scaling to a multi-node Docker Swarm setup becomes much easier.

---

## Commands Reference

### Docker Engine metrics

```bash
sudo vi /etc/docker/daemon.json
sudo systemctl restart docker
curl http://localhost:9323/metrics
```

### cAdvisor

```bash
docker compose up -d
docker ps -a
curl http://localhost:8080/metrics | head
```

### Prometheus config validation

```bash
promtool check config /etc/prometheus/prometheus.yml
```

### Stress testing

```bash
docker run -d --name stress-heavy \
  polinux/stress-ng \
  --cpu 4 \
  --vm 1 \
  --vm-bytes 512M \
  --timeout 5m
```

### Debug stress container

```bash
docker ps -a
docker logs stress-heavy
docker inspect stress-heavy --format='exit={{.State.ExitCode}} oom={{.State.OOMKilled}} status={{.State.Status}} error={{.State.Error}}'
docker stats
```

```
```
