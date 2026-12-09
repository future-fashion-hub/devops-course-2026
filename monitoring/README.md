# Monitoring for devops-vm

Run from the Ubuntu VM with Docker Compose V2 and sudo access.

```bash
sudo docker compose config -q
sudo docker compose run --rm --no-deps --entrypoint /bin/promtool prometheus check config /etc/prometheus/prometheus.yml
sudo docker compose up -d
```

All endpoints bind to the VM loopback address. Open an SSH tunnel from the host with local forwards to the VM ports 9090 and 3000. No firewall changes are required.

Prometheus scrapes itself, Node Exporter, and cAdvisor. Grafana provisions the Prometheus datasource as `prometheus-lab`. Change the initial Grafana password on first login, then import `dashboard.json` into Grafana. The named volumes retain the database and metric history. To stop the lab, run `sudo docker compose down` without `-v`.

cAdvisor uses privileged access to the Docker host. Use this Compose project only on the dedicated lab VM. The isolated `monitoring-demo` is capped at half a logical CPU and 128 MiB of RAM.
