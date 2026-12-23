# Linux Disk Space Monitoring & Alerting

A real-world Linux infrastructure monitoring and alerting project deployed on **AWS EC2** using Prometheus, Grafana, Node Exporter, Docker Compose and Alertmanager.

This project monitors Linux server health, visualizes infrastructure metrics through Grafana dashboards, and sends Gmail notifications when disk utilization exceeds a configured threshold.

## Project Architecture

The following architecture illustrates the complete monitoring and alerting implementation, including the AWS infrastructure, monitoring services, Grafana dashboards and Gmail notifications.

![Linux Disk Space Monitoring Architecture](screenshots/00-linux-disk-space-monitoring-architecture.png)

## 1. Project Overview

This project implements a centralized monitoring solution for an Ubuntu Linux server running on AWS EC2.

Node Exporter collects system-level metrics, Prometheus scrapes and stores metrics, Grafana visualizes infrastructure performance, and Alertmanager manages email notifications when configured alert conditions are triggered.

### AWS EC2 Infrastructure

![AWS EC2 Infrastructure](screenshots/01-ec2-infrastructure-baseline.png)

### Root Filesystem Capacity

The EC2 instance's root filesystem capacity and storage baseline are verified before monitoring.

![Root Filesystem Capacity](screenshots/02-root-filesystem-capacity.png)

## 2. Technology Stack

| Technology | Purpose |
|---|---|
| AWS EC2 | Cloud infrastructure |
| Ubuntu Linux | Operating system |
| Docker | Containerization |
| Docker Compose | Multi-container orchestration |
| Node Exporter | Linux system metrics collection |
| Prometheus | Metrics collection and alert evaluation |
| Grafana | Monitoring dashboards and visualization |
| Alertmanager | Alert management and notifications |
| Gmail SMTP | Email notifications |

### Docker Environment

Docker Engine and Docker Compose versions used in the project.

![Docker Environment Versions](screenshots/03-docker-environment-versions.png)

## 3. Project Structure

```text
Linux-Disk-Space-Monitoring/
│
├── alertmanager/
│   ├── alertmanager.yml
│   └── smtp_password          # Excluded from Git
│
├── grafana/
│   └── dashboards/
│
├── prometheus/
│   ├── alerts.yml
│   └── prometheus.yml
│
├── screenshots/
│
├── .gitignore
├── .env                       # Excluded from Git
├── .env.example
├── docker-compose.yml
└── README.md
```

## 4. Deployment and Container Verification

The monitoring stack is deployed using Docker Compose.

### Running Monitoring Containers

All four monitoring services run as Docker containers.

The following screenshot shows the running containers:

![Docker Containers Running](screenshots/04-docker-containers-running.png)

Services:

- Prometheus
- Grafana
- Node Exporter
- Alertmanager

## 5. Prometheus Target Monitoring

Prometheus continuously collects metrics from the configured targets.

Both Prometheus and Node Exporter should show an UP state under **Status → Targets**.

![Prometheus Targets UP](screenshots/05-prometheus-targets-up.png)

## 6. Grafana Monitoring Dashboard

The Grafana dashboard provides real-time visibility into Linux infrastructure performance.

### 6.1 Disk Space Monitoring

Monitors:

- Root filesystem disk utilization.
- Available disk space.
- Total disk capacity.

The baseline dashboard displays normal filesystem utilization.

![Grafana Disk Monitoring](screenshots/06-grafana-baseline-dashboard.png)

### 6.2 CPU, Memory and System Load Monitoring

The dashboard provides visibility into:

- CPU utilization.
- Memory utilization.
- System load average (1 minute).

These metrics help monitor overall Linux server health and resource consumption.

## 7. Alerting Configuration

A Prometheus alert rule named `HighDiskUsage` monitors root filesystem utilization.

### Alert Configuration

| Parameter | Configuration |
|---|---|
| Alert Name | HighDiskUsage |
| Metric | Root filesystem disk usage |
| Threshold | Above 80% |
| Alert Duration | 1 minute |
| Evaluation Interval | 15 seconds |
| Severity | Warning |
| Notification | Gmail via Alertmanager |

### Alert Workflow

1. Prometheus continuously evaluates disk utilization.
2. When disk usage remains above 80% for 1 minute, the alert enters the firing state.
3. Alertmanager receives the alert.
4. Gmail sends an email notification.
5. When disk utilization returns below the threshold, the alert resolves and a resolved notification is sent.

### 7.1 Prometheus High Disk Usage Alert

Prometheus successfully detects the high disk utilization condition and changes the alert state to firing.

![Prometheus High Disk Usage Firing](screenshots/07-prometheus-high-disk-usage-firing-above-80-percent.png)

### 7.2 High Disk Usage Testing

A controlled disk utilization test was performed to validate the alert threshold.

Disk utilization increased to approximately 85%, triggering the configured alert.

![Disk Usage Spike](screenshots/08-grafana-disk-usage-spike-85-percent.png)

### 7.3 Gmail Alert Notification

Alertmanager successfully delivered a Gmail notification when disk utilization exceeded the configured threshold.

![Gmail High Disk Usage Alert](screenshots/09-gmail-high-disk-usage-alert-85-percent.png)

### 7.4 Disk Usage Recovery

Temporary disk test files were removed, and filesystem utilization returned to its normal baseline of approximately 28%.

![Disk Usage Recovery](screenshots/10-grafana-disk-usage-recovered-28-percent.png)

### 7.5 Gmail Resolved Notification

After disk utilization returned below the threshold, Prometheus resolved the alert and Alertmanager delivered a recovery notification.

![Gmail Resolved Notification](screenshots/11-gmail-high-disk-usage-resolved.png)

## 8. Validation and Testing

The project was tested using controlled infrastructure utilization changes.

The following scenarios were verified:

- Normal disk utilization monitoring.
- Disk usage increased above the configured 80% threshold.
- Prometheus alert transitioned to the firing state.
- Gmail firing notification successfully received.
- Disk usage returned to normal after removing temporary test files.
- Prometheus alert transitioned to the resolved state.
- Gmail resolved notification successfully received.
- CPU, memory and system load metrics displayed in Grafana.
- Incoming and outgoing network traffic displayed in Grafana.

## 9. Security Considerations

- Credentials stored in environment variables.
- `.env` excluded using `.gitignore`.
- SMTP password file excluded from Git.
- Prometheus and Alertmanager ports bound to localhost.
- Grafana access restricted through AWS Security Group rules.
- No private keys or application credentials committed to the repository.

## 10. Key Learning Outcomes

- AWS EC2 infrastructure deployment and management.
- Linux server administration and monitoring.
- Docker containerization and Docker Compose.
- Prometheus configuration and metrics collection.
- PromQL queries for infrastructure monitoring.
- Grafana dashboard development and visualization.
- Prometheus alert rule configuration.
- Alertmanager and Gmail SMTP integration.
- Infrastructure troubleshooting and resource utilization testing.
- Monitoring and alert lifecycle validation.

## 11. Complete Monitoring Dashboard

The complete Grafana dashboard brings together Linux infrastructure metrics in a single monitoring interface.

![Complete Grafana Monitoring Dashboard](screenshots/12-grafana-linux-complete-monitoring-dashboard.png)

## 12. Network Traffic Monitoring

Network traffic monitoring provides visibility into incoming and outgoing network activity using Node Exporter metrics and PromQL queries.

**Incoming traffic:**

```promql
rate(node_network_receive_bytes_total{device="eth0"}[1m])
```

**Outgoing traffic:**

```promql
rate(node_network_transmit_bytes_total{device="eth0"}[1m])
```

![Network Traffic Monitoring](screenshots/13-grafana-network-traffic-monitoring.png)

## 13. Future Improvements

- Add additional Linux servers for centralized monitoring.
- Configure additional CPU and memory alert rules.
- Implement automated deployment of monitoring infrastructure.
- Add persistent storage and monitoring data retention improvements.
- Introduce additional dashboards and infrastructure health checks.

---

## Author

**Irfan Ahmad**

**DevOps Engineer**

- GitHub: https://github.com/Irfan-devops1
- Project Repository: https://github.com/Irfan-devops1/Linux-Disk-Space-Monitoring
- LinkedIn: https://www.linkedin.com/in/irfan-ahmad-1b52098b/

**Project:** Linux Disk Space Monitoring & Alerting

**Cloud Platform:** Amazon Web Services (AWS)

**Monitoring Stack:** Prometheus, Grafana, Node Exporter and Alertmanager
