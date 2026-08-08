# Grafana Observability Lab

> A practical Grafana and MySQL environment, accompanied by a roadmap of observability skills learned through Sean Bradley's Grafana course.

[![Grafana](https://img.shields.io/badge/Grafana-11.2.0-F46800?logo=grafana&logoColor=white)](https://grafana.com/)
[![Ubuntu](https://img.shields.io/badge/Ubuntu-24.04-E95420?logo=ubuntu&logoColor=white)](https://ubuntu.com/)
- A **Grafana server** with Grafana OSS 11.2.0
- A **MySQL server** with the MySQL service and a sample collector schema

The checked-in automation currently demonstrates the Grafana/MySQL portion of the lab. The wider learning roadmap covers metrics, logs, SQL data, dashboards, alerts, access control, and cloud integrations, but those topics should be read as course experience rather than as fully reproducible repository features. This project is intended for experimentation and learning rather than production deployment.

## Architecture

![Grafana observability lab architecture](./Sample%20Architecture.png)

The reference architecture illustrates how several observability signals can be combined in a Grafana deployment. Except for Grafana and MySQL, the listed components are conceptual course-lab coverage rather than services provisioned by this repository:

| Signal or system | Components | Purpose |
|---|---|---|
| Visualization | Grafana | Dashboards, panels, variables, annotations, and alerts |
| SQL data | MySQL | Relational and time-series queries |
| Logs | Loki and Grafana Alloy | Current log collection, storage, and LogQL exploration; Promtail is retained only for legacy lab and migration familiarity |
| Host metrics | Prometheus and Node Exporter | Infrastructure metrics and availability monitoring |
| Edge access | Nginx and TLS | Reverse proxy and secure browser access |
| Additional integrations | Zabbix, InfluxDB, Telegraf, Elasticsearch, SNMP | Broader monitoring and data-source exercises |

The Vagrant provisioner installs MySQL and downloads the `my2_80.sql` collector schema, but it does not import the schema or create remote-access credentials automatically. Configure those inside the lab VM before connecting Grafana.

## Skills Learned in Sean Bradley's Grafana Course

The following sections summarize the skills covered across the 63-lesson course. They are a learning record and roadmap, not a claim that all corresponding services and configurations are included in this repository. At present, the repository most directly demonstrates Vagrant provisioning for Grafana and MySQL.

### Grafana foundations

- Create alerts for high CPU and unavailable services
- Configure email and Telegram contact points and templates

### Logs

- Install Loki and Grafana Alloy services
- Configure Alloy to send logs to Loki and Grafana Cloud
- Run multiple Alloy agents and ingest Nginx and host logs
- Query logs with LogQL
- Correlate logs and metrics with annotations
- Understand legacy Promtail installations to support migration to Alloy

Grafana states that Promtail reached end of life on March 2, 2026, and future development continues in Grafana Alloy. Accordingly, Alloy is the recommended collector for new work in this learning roadmap; Promtail appears only as a legacy lab and migration topic.

### Data sources and integrations

### Administration and cloud

- Manage users, roles, teams, and organizations
- Explore Grafana Cloud
- Work with Grafana Alloy

## Network Ports


```text
.
├── README.md                  # Project guide and course learning roadmap
├── Sample Architecture.png   # Conceptual reference architecture
└── Vagrantfile               # Reproducible Grafana/MySQL VM lab
```

## References
- [Grafana documentation](https://grafana.com/docs/grafana/latest/)
- [Grafana dashboard library](https://grafana.com/grafana/dashboards/)
- [Prometheus documentation](https://prometheus.io/docs/)
- [Loki documentation](https://grafana.com/docs/loki/latest/)
- [Promtail end-of-life notice](https://grafana.com/docs/loki/latest/send-data/promtail/)
- [Grafana Alloy documentation](https://grafana.com/docs/alloy/latest/)
- [Migrate from Promtail to Alloy](https://grafana.com/docs/alloy/latest/set-up/migrate/from-promtail/)
- [Vagrant documentation](https://developer.hashicorp.com/vagrant/docs)
- [Grafana Cloud workspace](https://emman2582.grafana.net/)


## Acknowledgements

The learning roadmap summarizes skills learned from Sean Bradley's Grafana course and expanded through hands-on infrastructure exercises. Course topics are credited as learning experience; only the artifacts committed here should be treated as reproducible project functionality.