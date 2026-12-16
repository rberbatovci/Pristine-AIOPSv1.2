# 🌐 Pristine-AIOPS: Network Monitoring & Observability Platform

## Screenshots

### Dark Mode View
![Dark mode table view](samples/Dark-Table.png)

### Light Mode Devices View
![Light mode devices view](samples/Light-Devices.png)

**Pristine-AIOPS** is a full-stack network monitoring, automation, and deep-observability platform designed for hybrid infrastructures. It seamlessly bridges the gap between network hardware (**Cisco**, **Juniper**) and endpoints (**Windows PCs**), combining active discovery, configuration management, real-time telemetry, flow analysis, and stateful alerting into a single unified engine.

## ✨ Key Features

### 🔍 Network Discovery

* **Automated Scanning:** Leverages **Nmap** to sweep subnets, identify live hosts, perform OS fingerprinting, and enumerate open ports/services across Windows workstations, Cisco IOS/IOS-XE/NX-OS, and Juniper Junos devices.

### ⚙️ Device Configuration Management

* **Ansible Integration:** Automates day-to-day device provisioning and configuration pushes across multi-vendor environments.

* **Configuration Verification:** Validates whether intended configuration states exist on target devices to detect and remediate configuration drift.

* ** Configuration Backup: ** 

### 📡 Streaming Telemetry & Host Metrics

* **Model-Driven gRPC Telemetry:** Subscribes to high-frequency streaming telemetry from Cisco and Juniper devices for real-time visibility into:

  * CPU & Memory Utilization

  * Interface Statistics (throughput, errors, drops)

  * IP ARP Tables

  * IP Routing Tables

* **Windows Endpoint Visibility:** Ingests **Sysmon** events to track process creation, termination, and active TCP/IP network connections on Windows PCs.

### 🗺️ Dynamic Topology Mapping

* **BGP-LS (Link-State):** Consumes BGP Link-State updates to dynamically construct and maintain an accurate, real-time Layer 3 network topology map.

### 🌊 Traffic & Flow Analytics

* **NetFlow & sFlow Collector:** Captures, parses, and aggregates IP traffic flows from routers and switches to identify top talkers, bandwidth bottlenecks, and anomalous traffic patterns.

### 🚨 Event Ingestion & Stateful Alerting Engine

* **Syslog & SNMP Traps:** Centralized collector for unstructured Syslogs and structured SNMP traps.

* **Custom Tagging Engine:** Define granular **Regex tags** (for Syslog payloads) and **SNMP Trap tags** to categorize and enrich incoming events automatically.

* **Stateful Signal Rules:** Build correlation rules based on event tags to generate actionable, stateful **Signals** (alerts) per device, reducing alert fatigue and tracking issue lifecycles (e.g., *Triggered*, *Acknowledged*, *Resolved*).

## 🏗️ Architecture Overview

```
+------------------------------------------------------------------------------------------------------------------------------+
|                                  NetPulse Core                                    |
|                                                                                   |
|  +-----------------+   +-------------------+   +-------------------------------+  |
|  | Discovery Engine|   | Config Automation |   |   Stateful Signal Engine      |  |
|  |     (Nmap)      |   |     (Ansible)     |   | (Regex/Trap Tags -> Signals)  |  |
|  +--------+--------+   +---------+---------+   +---------------+---------------+  |
|           |                      |                             ^                  |
|           v                      v                             |                  |
|  +-----------------------------------------------------------------------------+  |
|  |                         Unified Ingestion & Data Pipeline                   |  |
|  +----+------------------+--------------------+------------------+-------------+  |
|       ^                  ^                    ^                  ^                |
+-------|------------------|--------------------|------------------|----------------+
        |                  |                    |                  |
  [gRPC Telemetry]   [BGP-LS Updates]   [Syslog / SNMP]   [NetFlow / sFlow / Sysmon]
        |                  |                    |                  |
+-------+------------------+--------------------+--+    +----------+----------------+
|          Cisco & Juniper Network Devices         |    |        Windows PCs        |
| (CPU, Mem, Intf, ARP, Routes, Flows, Traps, Logs)|    | (Sysmon Processes & TCP)  |
+--------------------------------------------------+    +---------------------------+

```

## 🛠️ Tech Stack & Protocols

| Domain | Technologies / Protocols | 
| ----- | ----- | 
| **Supported Targets** | Cisco (IOS, IOS-XE, NX-OS), Juniper (Junos), Microsoft Windows | 
| **Discovery & Config** | Nmap, Ansible | 
| **Telemetry & Routing** | gRPC (Dial-In / Dial-Out), BGP-LS (Link-State) | 
| **Flow & Endpoint Logs** | NetFlow (v5/v9/IPFIX), sFlow, Windows Sysmon | 
| **Event & Alerting** | Syslog (RFC 3164/5424), SNMP Traps (v1/v2c/v3), Regex Engine | 

## 🚀 Getting Started

### Prerequisites

* **OS:** Linux (Ubuntu 22.04+ / RHEL 9+ recommended)

* **Python:** 3.9 or higher

* **System Packages:** `nmap`, `ansible`

* **Network Access:** Ensure firewall rules permit inbound traffic on your configured collector ports (e.g., UDP `1160` for Syslog, UDP `1161` for SNMP Traps, UDP `1162` for NetFlow/sFlow, TCP `1163` for gRPC, and TCP `179` for BGP-LS).

### Installation

1. **Clone the repository:**

   ```
   git clone https://github.com/rberbatovci/Pristine-AIOPSv1.2.git
   cd Pristine-AIOPSv1.2
   docker compose up -d
   
   ```
1. **Generate Backend RSA key**

   ```
   mkdir -p /your-path/Pristine-AIOPSv1.2/secrets/device_ssh_key
   chmod 700 /your-path/Pristine-AIOPSv1.2/secrets/device_ssh_key
   ssh-keygen -t rsa -b 2048 -f /your-path/Pristine-AIOPSv1.2/secrets/device_ssh_key/backend_rsa -C "pristine-aiops-backend"
   printf '%s' 'MyPassword' | sudo tee /your-path/Pristine-AIOPSv1.2/secrets/device_ssh_key/passphrase >/dev/null
   
   ```

1. **Generate Backend RSA key**

   ```
   sudo mkdir -p /your-path/Pristine-AIOPSv1.2/data/redis
   sudo chown -R 999:999 /your-path/Pristine-AIOPSv1.2/data/redis
   sudo chmod -R u+rwX,g+rwX /your-path/Pristine-AIOPSv1.2/data/redis
   
   ```


## 📖 Usage Examples

### 1. Defining Custom Event Tags & Stateful Signal Rules

Configure regex patterns and SNMP OID mappings to tag incoming events and trigger stateful device signals:

```
# Example: rules.yaml
tags:
  - name: "BGP_PEER_DOWN"
    type: "syslog_regex"
    pattern: "%BGP-5-ADJCHANGE: neighbor (?P<peer_ip>\\d+\\.\\d+\\.\\d+\\.\\d+) Down"

  - name: "LINK_DOWN_TRAP"
    type: "snmp_trap"
    oid: "1.3.6.1.6.3.1.1.5.3" # linkDown

signal_rules:
  - name: "Critical BGP Session Loss"
    match_tag: "BGP_PEER_DOWN"
    severity: "CRITICAL"
    stateful: true
    clear_on_tag: "BGP_PEER_UP"

```

### 2. Running Sysmon Agent on Windows PC

Start docker on your Windows, pull Windows Sysmon Agent, set your variables and cert and run:

```
New-Item -ItemType Directory -Force -Path C:\ProgramData\winagent | Out-Null
docker pull ghcr.io/rberbatovci/windows-sysmon-agent:latest
docker create --name winagent-extract ghcr.io/rberbatovci/windows-sysmon-agent:latest
docker cp winagent-extract:/agent/winagent.exe C:\ProgramData\winagent\winagent.exe
docker rm winagent-extract

Set-Location C:\ProgramData\winagent
$env:COLLECTOR_ADDR = "192.168.1.201:1167"
$env:COLLECTOR_TOKEN = "your-token-here"
$env:COLLECTOR_CA_FILE = "C:\Sysmon\cert\server.crt"
.\winagent.exe

```

## 🗺️ Roadmap

* \[x\] Nmap subnet, Operating Systems and UDP/TCP port discovery

* \[x\] Ansible to push, test and backup configuration.

* \[x\] Stateful signal detection on Syslogs, SNMP Traps and Telemetry

* \[x\] Syslog ingestion with RegEx tagging

* \[x\] SNMP Trap ingestion with SnmpTrapOid tagging

* \[x\] NetFlow, sFlow for traffic

* \[x\] BGP-LS topology mapping & gRPC telemetry streaming

* \[x\] gRPC telemetry streaming

* \[x\] Sysmon events to detect processes, udp/tcp connections and dns on Windows

* \[ \] 802.1x Authentication 

* \[ \] AI dashboard to classify and correlate signals

* \[ \] Web-based interactive topology visualizer & dashboard UI

* \[ \] Webhook integrations (Slack, Microsoft Teams, PagerDuty)

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to check the [issues page](https://github.com/yourusername/your-repo-name/issues).

1. Fork the Project

2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)

3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)

4. Push to the Branch (`git push origin feature/AmazingFeature`)

5. Open a Pull Request

## 📄 License

Distributed under the MIT License. See `LICENSE` for more information.
