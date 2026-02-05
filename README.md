# Prometheus Installation (Ubuntu 22.04)

## What is Prometheus?
Prometheus is an open-source monitoring tool used to collect and query metrics from servers and applications.

## Installation Steps

### Create user
sudo useradd --system --no-create-home --shell /bin/false prometheus

### Create directories
sudo mkdir -p /etc/prometheus /data

### Download & install
cd /tmp
wget https://github.com/prometheus/prometheus/releases/download/v2.45.0/prometheus-2.45.0.linux-amd64.tar.gz
tar -xvf prometheus-2.45.0.linux-amd64.tar.gz
sudo mv prometheus-2.45.0.linux-amd64/prometheus /usr/local/bin/
sudo mv prometheus-2.45.0.linux-amd64/promtool /usr/local/bin/
sudo mv prometheus-2.45.0.linux-amd64/prometheus.yml /etc/prometheus/

sudo chown -R prometheus:prometheus /etc/prometheus /data

### Create service
sudo nano /etc/systemd/system/prometheus.service

(Add service config)

### Start
sudo systemctl enable prometheus
sudo systemctl start prometheus

## Access
http://<server-ip>:9090
