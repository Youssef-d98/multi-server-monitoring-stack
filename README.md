# Multi-Server Distributed Monitoring Stack 🚀

A production-ready distributed infrastructure monitoring system deployed across multiple Ubuntu Virtual Machines with public IP addresses. This project architecture isolates the core visualization layer from the targeted target environments to monitor hardware metrics and real-time system logs.

## 🏗️ System Architecture

* **Management Server (VM1):** Hosts the centralized Dockerized core components (`Prometheus`, `Grafana`, `Loki`).
* **Target Environment (VM2):** The remote server is monitored via lightweight metrics and logging collection agents (`Node Exporter`, `Promtail`).

---

## 🛠️ Tech Stack & Components

| Component | Architecture Role | Description |
| :--- | :--- | :--- |
| **Prometheus** | Container (VM1) | Time-series database that pulls hardware metrics every 15 seconds. |
| **Grafana** | Container (VM1) | Visual analytics dashboard for real-time monitoring and graphing. |
| **Loki** | Container (VM1) | Highly-scalable, horizontal log aggregation system. |
| **Node Exporter** | Native Agent (VM1 & VM2) | Scrapes infrastructure hardware data (CPU, RAM, Network). |
| **Promtail** | Native Agent (VM1 & VM2) | Ships local system logs directly into the Loki instance. |

---

## ⚙️ Core Configuration Files

### 1. Central Deployment
Managed completely using Docker Compose inside `docker-compose.yml` on VM1.

### 2. Prometheus Target Discovery
The scrapers are mapped under `prometheus/prometheus.yml` to target the remote agent securely.

---

## 🔍 Key Engineering Highlights & Problem Solving
* **Clock Drift & Desynchronization Fixed:** Solved a critical telemetry issue where Grafana outputted `No Data` due to a significant clock drift on VM2. Temporarily halted NTP automatic synching and manually reset strict epochs using `timedatectl`.
* **Network Isolation:** Configured explicit targets over public IPv4 maps ensuring seamless inter-server communication.
