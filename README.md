# Linux Disk Space Monitoring & Alerting

A real-world Linux infrastructure monitoring and alerting project deployed on **AWS EC2** using Prometheus, Grafana, Node Exporter, Docker Compose and Alertmanager.

The project monitors Linux server health, visualizes infrastructure metrics through Grafana dashboards, and sends email notifications when disk usage exceeds a configured threshold.

## Project Overview

This project implements a centralized monitoring solution for an Ubuntu Linux server running on AWS EC2.

Node Exporter collects system-level metrics, Prometheus scrapes and stores the metrics, Grafana visualizes infrastructure performance, and Alertmanager handles email notifications when configured alert conditions are triggered.

## Architecture

```mermaid
flowchart TD
    A[AWS EC2 - Ubuntu Linux]
    B[Node Exporter]
    C[Prometheus]
    D[Grafana Dashboard]
    E[Alertmanager]
    F[Gmail Notifications]

    A --> B
    B --> C
    C --> D
    C --> E
    E --> F
```

## Technology Stack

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

## Monitoring Capabilities

The Grafana dashboard provides real-time visibility into the following infrastructure metrics:

### Disk Monitoring
- Root filesystem disk utilization
- Available disk space
- Total disk capacity

### System Monitoring
- CPU utilization
- Memory utilization
- System load average (1 minute)

### Network Monitoring
- Incoming network traffic
- Outgoing network traffic

## Alerting Configuration

A Prometheus alert rule named `HighDiskUsage` monitors root filesystem utilization.

**Alert configuration:**

| Parameter | Configuration |
|---|---|
| Alert Name | HighDiskUsage |
| Metric | Root filesystem disk usage |
| Threshold | Above 80% |
| Alert Duration | 1 minute |
| Evaluation Interval | 15 seconds |
| Severity | Warning |
| Notification | Gmail via Alertmanager |

**Alert workflow:**

1. Prometheus continuously evaluates disk utilization.
2. When disk usage remains above 80% for 1 minute, the alert enters the firing state.
3. Alertmanager receives the alert.
4. Gmail sends an email notification.
5. When disk utilization returns below the threshold, the alert resolves and a resolved notification is sent.

## Project Structure

```text
Linux-Disk-Space-Monitoring/
│
├── alertmanager/
│   ├── alertmanager.yml
│   └── smtp_password          # Excluded from Git
│
├── prometheus/
│   ├── alerts.yml
│   └── prometheus.yml
│
├── grafana/
│   └── dashboards/
│
├── screenshots/
│
├── .gitignore
├── .env                       # Excluded from Git
├── .env.example
├── docker-compose.yml
└── README.md
```

## Deployment Guide

### 1. Prerequisites

- AWS account
- Ubuntu Linux EC2 instance
- Docker Engine
- Docker Compose plugin
- Git

### 2. Clone the Repository

```bash
git clone https://github.com/Irfan-devops1/Linux-Disk-Space-Monitoring.git

cd Linux-Disk-Space-Monitoring
```

### 3. Configure Environment Variables

Create a `.env` file in the project root directory.

```bash
vim .env
```

Add the following configuration:

```env
SMTP_USERNAME=your_gmail_address
SMTP_PASSWORD=your_gmail_app_password
GRAFANA_ADMIN_PASSWORD=your_strong_password
```

Save the file.

**Security:** Never upload `.env` or SMTP credentials to GitHub.

### 4. Start Monitoring Services

```bash
docker compose up -d
```

### 5. Verify Running Containers

```bash
docker compose ps
```

### 6. Access Grafana

Open the following address in your browser:

```text
http://YOUR_EC2_PUBLIC_IP:3000
```

Log in using the Grafana admin credentials configured in your `.env` file.

### 7. Access Prometheus

Prometheus is bound to localhost on the EC2 instance. To access it securely from your local computer, create an SSH tunnel:

```bash
ssh -i "your-key.pem" -L 9090:127.0.0.1:9090 ubuntu@YOUR_EC2_PUBLIC_IP
```

Open:

```text
http://localhost:9090
```

## Validation and Testing

The project was tested using controlled disk utilization changes.

The following scenarios were verified:

- Normal disk utilization monitoring.
- Disk usage increased above the configured 80% threshold.
- Prometheus alert transitioned to the firing state.
- Gmail notification successfully received.
- Disk usage returned to normal after removing temporary test files.
- Prometheus alert transitioned to the resolved state.
- Gmail resolved notification successfully received.
- CPU, memory, system load and network traffic metrics displayed in Grafana.

## Security Considerations

- Credentials stored in environment variables.
- `.env` excluded using `.gitignore`.
- SMTP password file excluded from Git.
- Prometheus and Alertmanager ports bound to localhost.
- Grafana access restricted through AWS Security Group rules.
- No private keys or application credentials committed to the repository.

## Screenshots

Screenshots of the deployed infrastructure, monitoring dashboards and alert testing will be added in this section.

| Screenshot | Description |
|---|---|
| `01-ec2-infrastructure-baseline.png` | EC2 infrastructure and baseline |
| `02-prometheus-targets-up.png` | Prometheus targets showing UP |
| `03-grafana-baseline-dashboard.png` | Initial Grafana dashboard |
| `07-prometheus-high-disk-usage-firing-80-percent.png` | Prometheus firing alert |
| `08-grafana-disk-usage-spike-85-percent.png` | Disk utilization above 80% |
| `09-gmail-high-disk-usage-alert-85-percent.png` | Gmail firing notification |
| `10-grafana-disk-usage-recovered-28-percent.png` | Disk utilization recovery |
| `11-gmail-high-disk-usage-resolved.png` | Gmail resolved notification |
| `12-grafana-linux-complete-monitoring-dashboard.png` | Complete monitoring dashboard |
| `13-grafana-network-traffic-monitoring.png` | Incoming and outgoing traffic |

## Key Learning Outcomes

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

## Future Improvements

- Add additional Linux servers for centralized monitoring.
- Configure more CPU and memory alert rules.
- Implement automated deployment of monitoring infrastructure.
- Add persistent storage and monitoring data retention improvements.
- Introduce additional dashboards and infrastructure health checks.

---

## Author

**Irfan Ahmad**
**DevOps Engineer**

- GitHub: https://github.com/Irfan-devops1
- Project Repository: https://github.com/Irfan-devops1/Linux-Disk-Space-Monitoring
- Portfolio: https://irfan-devops1.github.io/
- LinkedIn: https://www.linkedin.com/in/irfan-ahmad-1b52098b/
- Email: irfanhmd448@gmail.com

**Project:** Linux Disk Space Monitoring & Alerting
**Cloud Platform:** Amazon Web Services (AWS)
**Monitoring Stack:** Prometheus, Grafana, Node Exporter and Alertmanager
