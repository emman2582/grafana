# Grafana Observability Lab

> A practical monitoring and observability environment for learning Grafana with MySQL, Loki, Promtail, Prometheus, Node Exporter, and related integrations.

[![Grafana](https://img.shields.io/badge/Grafana-11.2.0-F46800?logo=grafana&logoColor=white)](https://grafana.com/)
[![Ubuntu](https://img.shields.io/badge/Ubuntu-24.04-E95420?logo=ubuntu&logoColor=white)](https://ubuntu.com/)
[![Vagrant](https://img.shields.io/badge/Vagrant-Lab-1868F2?logo=vagrant&logoColor=white)](https://developer.hashicorp.com/vagrant)
[![VirtualBox](https://img.shields.io/badge/VirtualBox-Provider-183A61?logo=virtualbox&logoColor=white)](https://www.virtualbox.org/)
[![MySQL](https://img.shields.io/badge/MySQL-Data_Source-4479A1?logo=mysql&logoColor=white)](https://www.mysql.com/)

## Overview

This repository documents a hands-on Grafana learning environment and includes a Vagrant configuration for provisioning two Ubuntu virtual machines:

- A **Grafana server** with Grafana OSS 11.2.0
- A **MySQL server** with the MySQL service and a sample collector schema

The wider lab explores metrics, logs, SQL data, dashboards, alerts, access control, and cloud integrations. It is intended for experimentation and learning rather than production deployment.

## Architecture

![Grafana observability lab architecture](./Sample%20Architecture.png)

The reference architecture combines several observability signals in one Grafana deployment:

| Signal or system | Components | Purpose |
|---|---|---|
| Visualization | Grafana | Dashboards, panels, variables, annotations, and alerts |
| SQL data | MySQL | Relational and time-series queries |
| Logs | Loki and Promtail | Log collection, storage, and LogQL exploration |
| Host metrics | Prometheus and Node Exporter | Infrastructure metrics and availability monitoring |
| Edge access | Nginx and TLS | Reverse proxy and secure browser access |
| Additional integrations | Zabbix, InfluxDB, Telegraf, Elasticsearch, SNMP | Broader monitoring and data-source exercises |

## Local Lab Topology

| VM | Address | Resources | Provisioned software |
|---|---|---|---|
| `grafana-server` | `192.168.56.36` | 2 vCPU, 2 GB RAM | Grafana OSS 11.2.0 |
| `mysql-server` | `192.168.56.37` | 2 vCPU, 2 GB RAM | MySQL Server and `my2_80.sql` sample schema |

Both machines use the `bento/ubuntu-24.04` box, pinned to version `202502.21.0`, with VirtualBox as the provider.

## Prerequisites

Install the following before starting the lab:

- [Vagrant](https://developer.hashicorp.com/vagrant/install)
- [VirtualBox](https://www.virtualbox.org/wiki/Downloads)
- A host with at least 4 GB of free memory for the two VMs
- Git

## Getting Started

Clone the repository and start both machines:

```bash
git clone https://github.com/emman2582/grafana.git
cd grafana
vagrant up
```

After provisioning completes, open Grafana at:

```text
http://192.168.56.36:3000
```

Grafana's default local credentials are `admin` / `admin`. Grafana prompts you to change the password after the first sign-in.

### Useful Vagrant commands

```bash
vagrant status                 # Show VM status
vagrant ssh grafana-server     # Connect to the Grafana VM
vagrant ssh mysql-server       # Connect to the MySQL VM
vagrant provision              # Rerun provisioning
vagrant halt                   # Stop both VMs
vagrant destroy                # Permanently remove both VMs
```

Provisioning writes service diagnostics to the shared project directory:

- `grafana-status.log`
- `mysql-status.log`

## Connecting Grafana to MySQL

Once both machines are running:

1. Sign in to Grafana.
2. Go to **Connections → Data sources**.
3. Add a MySQL data source.
4. Use `192.168.56.37:3306` as the database host.
5. Supply a dedicated MySQL database and least-privilege user.
6. Save and test the connection.

The Vagrant provisioner installs MySQL and downloads the `my2_80.sql` collector schema, but it does not import the schema or create remote-access credentials automatically. Configure those inside the lab VM before connecting Grafana.

## Learning Roadmap

### Grafana foundations

- Install, start, upgrade, and downgrade Grafana
- Configure a domain, Nginx reverse proxy, and TLS
- Create data sources, dashboards, rows, and panel visualizations
- Work with dashboard history, variables, and repeated panels

### Metrics and alerting

- Install Prometheus and Node Exporter
- Import and build Prometheus dashboards
- Create alerts for high CPU and unavailable services
- Configure email and Telegram contact points and templates

### Logs

- Install Loki and multiple Promtail services
- Query logs with LogQL
- Ingest Nginx and host logs
- Correlate logs and metrics with annotations

### Data sources and integrations

- Query time-series and non-time-series MySQL data
- Use Zabbix and import community dashboards
- Collect Linux and SNMP metrics with InfluxDB and Telegraf
- Explore Elasticsearch with Filebeat and Metricbeat
- Build dashboards for network devices and infrastructure

### Administration and cloud

- Manage users, roles, teams, and organizations
- Explore Grafana Cloud
- Work with Grafana Agent Flow

## Network Ports

| Port | Service | Typical use |
|---|---|---|
| `22` | SSH | VM administration |
| `80`, `443` | Nginx | HTTP/HTTPS access |
| `3000` | Grafana | Grafana web interface |
| `3100` | Loki | Log ingestion and queries |
| `3306` | MySQL | Database connections |
| `9090` | Prometheus | Metrics server and UI |
| `9100` | Node Exporter | Host metrics endpoint |

Only expose ports required by your environment. Restrict database, metrics, and log endpoints to trusted networks in any internet-connected deployment.

## Repository Structure

```text
.
├── README.md                  # Project guide and learning roadmap
├── Sample Architecture.png   # Reference observability architecture
└── Vagrantfile               # Two-VM Ubuntu lab definition
```

## References

- [Grafana documentation](https://grafana.com/docs/grafana/latest/)
- [Grafana dashboard library](https://grafana.com/grafana/dashboards/)
- [Prometheus documentation](https://prometheus.io/docs/)
- [Loki documentation](https://grafana.com/docs/loki/latest/)
- [Vagrant documentation](https://developer.hashicorp.com/vagrant/docs)
- [Grafana Cloud workspace](https://emman2582.grafana.net/)

## Security Notes

- Change default credentials immediately.
- Never commit passwords, API keys, or TLS private keys.
- Use dedicated, least-privilege accounts for every data source.
- Protect Grafana with HTTPS and a firewall before exposing it publicly.
- Treat the IP addresses visible in the reference diagram as illustrative and review all firewall rules for your own environment.

## Acknowledgements

The learning roadmap is based on Sean Bradley's Grafana course material and expanded through hands-on infrastructure exercises.
