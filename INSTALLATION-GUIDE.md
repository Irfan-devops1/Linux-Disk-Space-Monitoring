# Installation Guide – Linux Disk Space Monitoring & Alerting

This guide explains how to deploy the Linux Disk Space Monitoring & Alerting project on an AWS EC2 Ubuntu instance using Docker Compose, Prometheus, Node Exporter, Grafana and Alertmanager.

## 1. Prerequisites

Before starting, ensure you have:

- An AWS account.
- An Ubuntu Linux EC2 instance.
- SSH access to the EC2 instance.
- A configured EC2 key pair.
- Internet connectivity on the EC2 instance.
- A GitHub account with access to this repository.
- A Gmail account and Gmail App Password for SMTP notifications.

## 2. Configure AWS EC2 Security Group

Configure the EC2 Security Group with the following inbound rules.

| Type | Port | Source | Purpose |
|---|---:|---|---|
| SSH | 22 | Your public IP | Remote server administration |
| Custom TCP | 3000 | Your public IP, only if accessing Grafana directly | Grafana dashboard |

For a more secure configuration, use SSH tunnelling for Grafana and Prometheus instead of publicly exposing their ports.

Do not expose Prometheus (9090), Alertmanager (9093), or Node Exporter (9100) publicly.

## 3. Connect to Ubuntu EC2

From your local computer, connect to your EC2 instance:

```bash
ssh -i "your-key.pem" ubuntu@YOUR_EC2_PUBLIC_IP
```

Update the Ubuntu package index:

```bash
sudo apt update
sudo apt upgrade -y
```

## 4. Install Docker Engine and Docker Compose

Install the required dependencies:

```bash
sudo apt install ca-certificates curl -y
```

Create the Docker keyring directory:

```bash
sudo install -m 0755 -d /etc/apt/keyrings
```

Download Docker's official GPG key:

```bash
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
```

Set the required permissions:

```bash
sudo chmod a+r /etc/apt/keyrings/docker.asc
```

Add the official Docker repository:

```bash
sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF
```

Update the package index:

```bash
sudo apt update
```

Install Docker Engine, Docker CLI, containerd, Buildx and the Docker Compose plugin:

```bash
sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin -y
```

Enable and start Docker:

```bash
sudo systemctl enable --now docker
```

Verify Docker:

```bash
sudo docker --version
```

Verify Docker Compose:

```bash
sudo docker compose version
```

Test the Docker installation:

```bash
sudo docker run hello-world
```

## 5. Clone the GitHub Repository

Clone the project repository:

```bash
git clone https://github.com/Irfan-devops1/Linux-Disk-Space-Monitoring.git
```

Change to the project directory:

```bash
cd Linux-Disk-Space-Monitoring
```

**Note:** This repository is private. Authenticate using a GitHub account that has permission to access it.

## 6. Configure Environment Variables

Create the environment configuration file from the example:

```bash
cp .env.example .env
```

Open the file:

```bash
vim .env
```

Configure the following variables:

```env
SMTP_USERNAME=your_gmail_address@gmail.com
SMTP_PASSWORD=your_gmail_app_password
GRAFANA_ADMIN_PASSWORD=your_strong_grafana_password
```

Replace the example values with your own credentials.

For Gmail notifications, use a Gmail App Password rather than your normal Gmail account password.

Save the file.

Restrict its permissions:

```bash
chmod 600 .env
```

**Security:** Never upload `.env` or actual credentials to GitHub.

## 7. Create the Alertmanager SMTP Password File

The SMTP password is stored separately in a protected file that Alertmanager can access.

Load the environment variables:

```bash
set -a
. ./.env
set +a
```

Create the protected password file:

```bash
umask 077
printf '%s' "$SMTP_PASSWORD" > alertmanager/smtp_password
chmod 600 alertmanager/smtp_password
```

Clear the credentials from the current shell environment:

```bash
unset SMTP_USERNAME SMTP_PASSWORD GRAFANA_ADMIN_PASSWORD
```

Verify file permissions without displaying the password:

```bash
ls -l alertmanager/smtp_password
```

Verify that both sensitive files are ignored by Git:

```bash
git check-ignore -v .env alertmanager/smtp_password
```

Both files must be excluded from version control.

## 8. Validate Project Configuration

Validate the Docker Compose configuration:

```bash
sudo docker compose config -q
```

Validate the Alertmanager configuration:

```bash
sudo docker compose run --rm --no-deps --entrypoint=amtool alertmanager check-config /etc/alertmanager/alertmanager.yml
```

Start the monitoring stack:

```bash
sudo docker compose up -d
```

Verify the Prometheus alert rules:

```bash
sudo docker compose exec prometheus promtool check rules /etc/prometheus/alerts.yml
```

## 9. Verify Running Containers

Check the status of all containers:

```bash
sudo docker compose ps
```

The following services should be running:

- Prometheus
- Grafana
- Node Exporter
- Alertmanager

To inspect service logs:

```bash
sudo docker compose logs --tail=50
```

## 10. Access Grafana Dashboard

Grafana is available on port 3000.

Open the following URL in your browser:

```text
http://YOUR_EC2_PUBLIC_IP:3000
```

Alternatively, create an SSH tunnel from your local computer:

```bash
ssh -i "your-key.pem" -L 3000:127.0.0.1:3000 ubuntu@YOUR_EC2_PUBLIC_IP
```

Then open:

```text
http://localhost:3000
```

Default username:

```text
admin
```

Use the `GRAFANA_ADMIN_PASSWORD` configured in your `.env` file.

**Grafana Dashboard Note:** The dashboard used in this project is configured in Grafana. The `grafana/dashboards/` directory in this repository is currently a placeholder and does not contain an exported dashboard JSON file. A fresh deployment will start Grafana, but the existing dashboard is not automatically provisioned from this repository.

## 11. Access Prometheus

Prometheus is bound to localhost on the EC2 instance.

Create an SSH tunnel from your local computer:

```bash
ssh -i "your-key.pem" -L 9090:127.0.0.1:9090 ubuntu@YOUR_EC2_PUBLIC_IP
```

Keep the SSH session open.

Open Prometheus:

```text
http://localhost:9090
```

Check the configured monitoring targets under:

**Status → Targets**

Both Prometheus and Node Exporter should show an UP status.

You can also inspect configured alerts under:

**Alerts**

## 12. Verify Alertmanager

Alertmanager runs on port 9093 and is restricted to localhost.

To access its interface, establish an SSH tunnel:

```bash
ssh -i "your-key.pem" -L 9093:127.0.0.1:9093 ubuntu@YOUR_EC2_PUBLIC_IP
```

Open:

```text
http://localhost:9093
```

Verify that Alertmanager is running and can receive alerts from Prometheus.

## 13. Test High Disk Usage Alert

The project includes a Prometheus alert named `HighDiskUsage`.

The configured alert condition is:

| Parameter | Value |
|---|---|
| Alert Name | HighDiskUsage |
| Threshold | Above 80% |
| Alert Duration | 1 minute |
| Evaluation Interval | 15 seconds |
| Severity | Warning |
| Notification | Gmail |

First, check available filesystem capacity:

```bash
df -h /
```

For a controlled test, create a temporary file on the monitored root filesystem.

Example based on the original project EC2 instance, which had approximately 18.25 GiB of total root filesystem capacity:

```bash
fallocate -l 10G ./disk-usage-test.img
```

**Important:** This 10G value is only an example for the original instance. Check available space first and adjust the test-file size to your own EC2 storage capacity. Never intentionally fill the root filesystem.

Check disk utilization:

```bash
df -h /
```

Wait for Prometheus to evaluate the condition.

Verify the alert under:

```text
http://localhost:9090/alerts
```

When disk utilization remains above 80% for the configured duration, the alert should enter the firing state.

Check Gmail for the Alertmanager notification.

## 14. Verify Disk Usage Recovery

After receiving the firing notification, remove the temporary test file:

```bash
rm -f ./disk-usage-test.img
```

Check filesystem utilization again:

```bash
df -h /
```

Wait for Prometheus to evaluate the recovery.

Verify that the alert transitions to the resolved state and that Alertmanager sends the resolved Gmail notification.

## 15. Stop Monitoring Services

To stop the containers:

```bash
sudo docker compose down
```

This stops and removes the Compose containers and network but retains named volumes.

**Warning:** Avoid using `docker compose down -v` unless you deliberately want to delete the monitoring data stored in named volumes.

To start the monitoring stack again:

```bash
sudo docker compose up -d
```

## 16. Troubleshooting

Check running containers:

```bash
sudo docker compose ps
```

Check service logs:

```bash
sudo docker compose logs --tail=100 prometheus
```

```bash
sudo docker compose logs --tail=100 grafana
```

```bash
sudo docker compose logs --tail=100 alertmanager
```

Check disk utilization:

```bash
df -h
```

Check Docker service status:

```bash
sudo systemctl status docker
```

Check the Prometheus targets to verify that metrics are being collected correctly.

## 17. Security Best Practices

- Keep `.env` excluded from Git.
- Never commit Gmail App Passwords.
- Keep `alertmanager/smtp_password` excluded from Git.
- Restrict SSH access to trusted IP addresses.
- Restrict Grafana access to trusted sources or use SSH tunnelling.
- Do not expose Prometheus and Alertmanager publicly.
- Avoid storing private SSH keys in the project repository.
- Use strong Grafana administrator credentials.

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

**Project Developer:** Irfan Ahmad
