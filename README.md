# Network Traffic Monitoring & Real-Time DDoS Early Warning System

A lab-tested network monitoring and Layer 3/Layer 4 DDoS early warning system built with open-source tools. The system captures live packet flows at the network edge, visualizes server and traffic metrics in real time, and delivers dual-channel alerts (local console/logs and Telegram Bot API) within seconds of an attack.

## Architecture Overview

![System Architecture](images/01-architecture.png)

The lab environment runs on an isolated `192.168.25.0/24` subnet with three core components:
- **Ubuntu Server (`192.168.25.129` on VMware):** Target host running **FastNetMon** (using `AF_PACKET` on `ens33` to inspect raw traffic), **Node Exporter** (port `9100`), FastNetMon metrics exporter (port `9209`), and a custom `systemd` alerting service (`notify_attack.service`).
- **Monitoring Host (Windows 11 + Docker Desktop):** Runs **Prometheus** (5-second scrape interval) and **Grafana** containers to store time-series metrics and render live dashboards.
- **Attack Simulator (Kali Linux `192.168.25.100` on VMware):** Generates controlled Layer 3 and Layer 4 flood traffic using `hping3`.

## Tech Stack

- **Traffic Detection:** FastNetMon (`AF_PACKET`, `/etc/fastnetmon.conf`, `/etc/networks_list`)
- **Metrics & Storage:** Prometheus, Node Exporter (deployed via Docker)
- **Visualization:** Grafana
- **Alerting & Automation:** Custom Bash script (`/usr/local/bin/notify_attack.sh`), `systemd`, Telegram Bot API
- **Testing & Virtualization:** VMware Workstation, Kali Linux (`hping3`)

## Key Features

- **Low-Overhead Packet Inspection:** Captures IP, port, protocol, byte/packet counts, and TCP flags (`SYN`, `ACK`, `RST`, `FIN`) directly from `ens33` without degrading normal web service performance.
- **Real-Time Threshold Detection:** Continuously evaluates PPS (Packets Per Second) and bandwidth against configured thresholds, triggering alerts in **2–5 seconds** locally and **5–10 seconds** via Telegram.
- **Dual-Channel Alerting:** Simultaneously prints and logs alerts to `/var/log/notify_attack.log` on the Ubuntu Server and pushes structured attack summaries (target IP, protocol, peak PPS, bandwidth, traffic sample) to Telegram.
- **Attack Forensics Logging:** Automatically archives per-incident traffic reports in `/var/log/fastnetmon_attacks/`.

## Implementation & Verification

### 1. Prometheus Scraping Configuration
Prometheus scrapes both `node-exporter` (`192.168.25.129:9100`) and FastNetMon metrics (`192.168.25.129:9209`) every 5 seconds. Both targets are confirmed `UP`.

![Prometheus Targets](images/02-prometheus-targets.png)
![Prometheus Config](images/02b-prometheus-config.png)

### 2. Server Resource Monitoring (Grafana + Node Exporter)
Tracks baseline CPU, RAM, Disk, System Load, and Uptime on the Ubuntu Server in real time.

![Grafana Node Exporter](images/03-grafana-node-exporter.png)

### 3. Traffic Spike Detection Under DDoS Simulation
Controlled Layer 3 (`hping3 --icmp -i u1`) and Layer 4 (`hping3 --rst -i u1 -p 80`, TCP SYN/FIN) floods were executed from Kali Linux. Normal baseline traffic (~6 p/s, ~2 kb/s) spiked to **~6 kp/s** and **~1 Mb/s**, increasing web page load time from **1.60s** to **4.56s**.

![Grafana DDoS Spike](images/04-grafana-ddos-spike.png)

### 4. Real-Time Detection & Dual-Channel Alerting Demo
Synchronized test capturing the Kali attack command, stopwatch verification (**5.29s** detection time), Grafana traffic spike, Telegram Bot alert, and Ubuntu Server console output.

![Realtime Detection Demo](images/05-realtime-detection-demo.png)

### 5. Incident Log Archiving
Each triggered incident generates a timestamped forensic report inside `/var/log/fastnetmon_attacks/`.

![Attack Logs](images/06-attack-logs.png)

## Known Limitations & Future Improvements

- **Layer 3/4 Scope Only:** Currently detects volumetric and protocol floods (L3/L4); does not inspect encrypted Layer 7 HTTP/HTTPS payloads.
- **Detection Only (No Auto-Mitigation):** Logs and alerts on attacks without automated traffic dropping (e.g., BGP FlowSpec, RTBH, or automated firewall rules).
- **Resource Saturation Risk:** Because FastNetMon and the alerting script run directly on the target VM, extreme flood volumes can exhaust CPU/RAM and delay Telegram delivery. Moving packet capture to a mirrored port (SPAN/TAP) on an out-of-band collector is the planned next step.
- **IPv4 Only:** IPv6 traffic monitoring is not yet configured.

## Author

**Doan Quang Huy** — Network & System Administration Student, Hue University of Sciences.
