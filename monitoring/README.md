# VM monitoring practice 14
Copy the four configuration files to ~/monitoring on the dedicated VM. Check docker compose config -q and promtool check config before docker compose up -d.
All monitoring ports listen only on 127.0.0.1. Use SSH port 2222 and a local SSH tunnel for 9090 and 3000. Change the initial Grafana password; never commit it.
Import dashboard.json into Grafana. The provisioned Prometheus datasource has UID prometheus-lab.
Run the 120-second bounded CPU/RAM experiment only in monitoring-demo. Stop and start node-exporter to reproduce the scrape incident.
Prometheus and Grafana data use named volumes. docker compose down preserves them; down -v destroys them.
Stop the lab with docker compose down after saving evidence. Keep volumes until defense.
