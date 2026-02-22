🚀 Self-Healing Infrastructure
Prometheus + Alertmanager + Ansible Automation




📌 Project Overview

This project demonstrates a Self-Healing Infrastructure System.

If a service (like NGINX) stops or CPU usage becomes too high:

Prometheus detects the issue

Alertmanager triggers an alert

Webhook receives the alert

Ansible automatically fixes the issue

Service recovers without human intervention






🏗️ Architecture
NGINX
   ↓
Node Exporter
   ↓
Prometheus
   ↓
Alertmanager
   ↓
Webhook (Flask)
   ↓
Ansible Playbook
   ↓
Service Restarted Automatically





📂 Project Folder Structure
self-healing-infra/
│
├── prometheus/
│   ├── prometheus.yml
│   └── alert.rules.yml
│
├── alertmanager/
│   └── alertmanager.yml
│
├── ansible/
│   ├── hosts
│   └── restart-nginx.yml
│
├── webhook/
│   └── webhook.py
│
├── logs/
│
└── README.md







🛠️ Tools Used

Prometheus (Monitoring)

Alertmanager (Alert Routing)

Ansible (Automation)

NGINX (Sample Service)

Node Exporter (System Metrics)

Python Flask (Webhook)

Ubuntu VM

🚀 STEP-BY-STEP IMPLEMENTATION GUIDE



🔹 STEP 1 — Update System



🔹 STEP 2 — Install NGINX (Sample Service)
sudo apt install nginx -y
sudo systemctl enable nginx
sudo systemctl start nginx

Verify:

systemctl status nginx





🔹 STEP 3 — Install Node Exporter


🔹 OPTION 1 — Download Latest Version 

Run this:

cd /tmp
wget https://github.com/prometheus/node_exporter/releases/latest/download/node_exporter-1.10.2.linux-amd64.tar.gz

Then:

tar -xvf node_exporter-1.10.2.linux-amd64.tar.gz
cd node_exporter-1.10.2.linux-amd64
sudo cp node_exporter /usr/local/bin/

Verify:

node_exporter --version




🚀 Now Start Node Exporter

Create user:

sudo useradd --no-create-home --shell /bin/false node_exporter

Create service file:

sudo nano /etc/systemd/system/node_exporter.service

Paste:

[Unit]
Description=Node Exporter
After=network.target

[Service]
User=node_exporter
Group=node_exporter
Type=simple
ExecStart=/usr/local/bin/node_exporter

[Install]
WantedBy=multi-user.target

Then:

sudo systemctl daemon-reload
sudo systemctl enable node_exporter
sudo systemctl start node_exporter
sudo systemctl status node_exporter
🌐 Test in Browser

Open:

http://localhost:9100/metrics







🔹 STEP 4 — Setup Project Directory




🔹 STEP 5 — Configure Prometheus

Create file:

self-healing-infra/prometheus/prometheus.yml
global:
  scrape_interval: 15s

rule_files:
  - "alert.rules.yml"

alerting:
  alertmanagers:
    - static_configs:
        - targets: ["localhost:9093"]

scrape_configs:
  - job_name: "node"
    static_configs:
      - targets: ["localhost:9100"]
🔥 Alert Rules

Create:

self-healing-infra/prometheus/alert.rules.yml
groups:
- name: node_alerts
  rules:
  - alert: HighCPUUsage
    expr: 100 - (avg by(instance)(rate(node_cpu_seconds_total{mode="idle"}[1m])) * 100) > 90
    for: 1m
    labels:
      severity: critical

  - alert: NginxDown
    expr: up{job="node"} == 0
    for: 30s
    labels:
      severity: critical






🔹 STEP 6 — Install Prometheus




🔹 Step 1 — Download Correct File
cd /tmp
wget https://github.com/prometheus/prometheus/releases/download/v3.9.1/prometheus-3.9.1.linux-amd64.tar.gz
🔹 Step 2 — Extract
tar -xvf prometheus-3.9.1.linux-amd64.tar.gz
cd prometheus-3.9.1.linux-amd64
🔹 Step 3 — Copy Binaries
sudo cp prometheus promtool /usr/local/bin/
🔹 Step 4 — Create Required Directories
sudo mkdir -p /etc/prometheus
sudo mkdir -p /var/lib/prometheus
🔹 Step 5 — Copy Config File
sudo cp prometheus.yml /etc/prometheus/
🚀 Now Create Prometheus Service
sudo useradd --no-create-home --shell /bin/false prometheus
sudo chown -R prometheus:prometheus /etc/prometheus /var/lib/prometheus

Create service:

sudo nano /etc/systemd/system/prometheus.service

Paste:

[Unit]
Description=Prometheus
After=network.target

[Service]
User=prometheus
Group=prometheus
Type=simple
ExecStart=/usr/local/bin/prometheus \
  --config.file=/etc/prometheus/prometheus.yml \
  --storage.tsdb.path=/var/lib/prometheus

[Install]
WantedBy=multi-user.target

Then:

sudo systemctl daemon-reload
sudo systemctl enable prometheus
sudo systemctl start prometheus
sudo systemctl status prometheus
🌐 Test

Open:

http://localhost:9090






🔹 STEP 7 — Configure Alertmanager

Create:

self-healing-infra/alertmanager/alertmanager.yml
route:
  receiver: "ansible-webhook"

receivers:
  - name: "ansible-webhook"
    webhook_configs:
      - url: "http://localhost:5001/alert"






🔹 Step 1 — Download Correct Version
cd /tmp
wget https://github.com/prometheus/alertmanager/releases/download/v0.31.1/alertmanager-0.31.1.linux-amd64.tar.gz
🔹 Step 2 — Extract
tar -xvf alertmanager-0.31.1.linux-amd64.tar.gz
cd alertmanager-0.31.1.linux-amd64
🔹 Step 3 — Copy Binaries
sudo cp alertmanager amtool /usr/local/bin/
🔹 Step 4 — Create Directories
sudo mkdir -p /etc/alertmanager
sudo mkdir -p /var/lib/alertmanager
🔹 Step 5 — Create User
sudo useradd --no-create-home --shell /bin/false alertmanager
sudo chown -R alertmanager:alertmanager /etc/alertmanager /var/lib/alertmanager
🚀 Create Alertmanager Service
sudo nano /etc/systemd/system/alertmanager.service

Paste:

[Unit]
Description=Alertmanager
After=network.target

[Service]
User=alertmanager
Group=alertmanager
Type=simple
ExecStart=/usr/local/bin/alertmanager \
  --config.file=/etc/alertmanager/alertmanager.yml \
  --storage.path=/var/lib/alertmanager

[Install]
WantedBy=multi-user.target
🔹 Step 6 — Create Basic Config File
sudo nano /etc/alertmanager/alertmanager.yml

Paste basic config:

global:
  resolve_timeout: 5m

route:
  receiver: "null"

receivers:
  - name: "null"
🔹 Step 7 — Start Service
sudo systemctl daemon-reload
sudo systemctl enable alertmanager
sudo systemctl start alertmanager
sudo systemctl status alertmanager
🌐 Test

Open:

http://localhost:9093




🔹 STEP 8 — Setup Webhook


🔹 STEP 8 — Setup Webhook

Install Flask:

sudo apt install python3-flask -y

Create:

self-healing-infra/webhook/webhook.py



from flask import Flask, request

app = Flask(__name__)

@app.route("/")
def home():
    return "Webhook server is running ✅"

@app.route("/webhook", methods=["POST"])
def webhook():
    data = request.json
    print("Received data:", data)
    return "OK", 200

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5001)





🔹STEP 9 — Install & Configure Ansible
sudo apt install ansible -y

Create inventory:

self-healing-infra/ansible/hosts
localhost ansible_connection=local

Create playbook:

self-healing-infra/ansible/restart-nginx.yml
---
- name: Restart NGINX Service
  hosts: localhost
  become: yes
  tasks:
    - name: Restart nginx
      service:
        name: nginx
        state: restarted





