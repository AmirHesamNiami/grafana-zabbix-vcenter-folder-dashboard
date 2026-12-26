# VMware vCenter Folder Overview — Grafana Dashboard for Zabbix

[![Grafana](https://img.shields.io/badge/Grafana-v13%2B%20(Schema%20v2)-F46800?logo=grafana&logoColor=white)](https://grafana.com/)
[![Zabbix](https://img.shields.io/badge/Zabbix-7.0%20%7C%207.x%20%7C%208.0-D40000?logo=zabbix&logoColor=white)](https://www.zabbix.com/)
[![Plugin](https://img.shields.io/badge/Plugin-alexanderzobnin--zabbix--app-blue)](https://grafana.com/grafana/plugins/alexanderzobnin-zabbix-app/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)

> **Language:** English | [فارسی (Persian)](./README.fa.md)

A dynamic, **100% auto-discovering Grafana v13+ (Dashboard Schema v2)** dashboard that gives you instant, complete visibility into every virtual machine inside a **VMware vCenter folder — and all of its nested subfolders** — using **Zabbix** as the monitoring backend.

Pick any auto-discovered vCenter folder from the top dropdown, and the dashboard automatically:
1. Aggregates fleet-wide KPIs, top CPU/RAM consumers, filesystem saturation, live IOPS, VM power states, and active Zabbix problems into a unified **Overview** tab.
2. Discovers every child subfolder beneath that path and **dynamically generates a dedicated tab** for each subfolder with a full per-VM capacity table.

---

## Two Editions Included — Choose Your Setup

| Feature | 🟢 Default Edition (Plug-and-Play) | 🚀 Better Edition (Full Production) |
| :--- | :--- | :--- |
| **Dashboard File** | [`dashboards/vcenter-folder-overview-default.json`](./dashboards/vcenter-folder-overview-default.json) | [`dashboards/vcenter-folder-overview-better.json`](./dashboards/vcenter-folder-overview-better.json) |
| **Zabbix Template Required** | **100% Official `VMware Guest` only** (zero custom items) | Official `VMware Guest` + 2 modular add-on repos |
| **Auto-Discovering Folder Dropdown** | ✅ Yes (`QueryVariable`) | ✅ Yes (`QueryVariable`) |
| **Dynamic Subfolder Tabs** | ✅ Yes (`TabsLayout` repeat) | ✅ Yes (`TabsLayout` repeat) |
| **VM Memory Accuracy** | Native vCenter (`Guest memory usage` & `Host memory usage in percent`) | **True OS-level `htop` / Task Manager memory** via [VMware Aria Operations Memory Add-on](https://github.com/AmirHesamNiami/zabbix-vmware-aria-operations-memory) |
| **Per-Disk Datastore Mapping (`scsi0:0`–`scsi0:15`)** | — *(excluded to keep table clean)* | ✅ Full SCSI-to-Datastore columns via [VMware VM Datastore Mapping Add-on](https://github.com/AmirHesamNiami/zabbix-vmware-vm-datastore-mapping) |
| **Zabbix 7.x / 8.0 Ready (`useTrends: false`)** | ✅ Yes | ✅ Yes |

### Companion Repositories for the **Better Edition**
1. **Accurate VM Memory from VMware Aria Operations (vROps):**
   👉 [**`AmirHesamNiami/zabbix-vmware-aria-operations-memory`**](https://github.com/AmirHesamNiami/zabbix-vmware-aria-operations-memory)
   Provides `Used Memory In GB` and `Used Memory In Percent` matching Linux `htop` and Windows Task Manager ("In Use") using a native Zabbix Script item.
2. **Per-VM Virtual Disk (`scsi0:0`–`scsi0:15`) to Datastore Mapping:**
   👉 [**`AmirHesamNiami/zabbix-vmware-vm-datastore-mapping`**](https://github.com/AmirHesamNiami/zabbix-vmware-vm-datastore-mapping)
   Auto-discovers every VM's SCSI virtual disks and maps each disk to its backing vCenter datastore.

---

## Previews

### 1. Overview Tab — Unified Folder & Subfolder Telemetry
![Overview Tab Preview](./docs/images/overview-tab-preview.png)

### 2. Dynamic Subfolder Tabs — Per-VM Capacity & Datastore Table (`All Status`)
![Subfolder Table Preview](./docs/images/subfolder-table-preview.png)

### 3. Key Capabilities at a Glance
![Features Highlights](./docs/images/features-highlights-card.png)

### 4. Architecture & Data Flow
![Architecture Diagram](./docs/images/architecture-diagram.png)

---

## Key Features

- **100% Auto-Discovering Folder Dropdown:** Automatically lists all vCenter folders from Zabbix host groups (`/.+ \(vm\)$/`), and regex `/^${group:regex}(\/.+)? \(vm\)$/` recursively captures the selected folder **plus every nested subfolder**.
- **Auto-Generated Dynamic Subfolder Tabs:** Uses Grafana v2 `TabsLayout` repeating tabs (`${subgroup:text}`) — zero manual dashboard updates as your vCenter hierarchy grows.
- **Portable Datasource Variable:** Built-in `DatasourceVariable` (`alexanderzobnin-zabbix-datasource`) — pick your Zabbix instance directly from the dropdown upon import.
- **Noise-Free Storage Metrics:** Automatically excludes container and ephemeral mounts (`overlay`, `containers`, `docker`, and `boot` in percentage gauges).
- **Cross-Platform Disk Aggregation:** Sums Linux mount points (`/`, `/var`, `/data`, `/opt`, `/srv/pgsql`, etc.) and Windows drive letters (`C:\`–`Z:\`) into clean **Total Disk**, **Used Disk**, and **Free Disk** columns per VM.
- **Live Zabbix Alerting:** Integrated Zabbix Triggers (`Problems`) panel scoped to the exact selected folder tree.

---

## Dashboard Breakdown (16 Panels)

### Tab 1: `Overview`

| Section | Panel | Visualization | Description |
| :--- | :--- | :--- | :--- |
| **Memory KPIs** | `Total Memory` | Stat (Sum) | Total allocated vRAM across all VMs in the folder tree. |
| | `Total Used Memory` | Stat (Sum) | `Guest memory usage` (Default) or Aria Ops `Used Memory In GB` (Better). |
| | `Total Used Host Memory` | Stat (Sum) | Total physical ESXi host memory consumed by the VMs. |
| **Compute & Count KPIs** | `CPU Cores` / `CPU Usage` / `Count Machines` | Stat | Allocated vCPUs, real-time CPU usage (Hz/GHz), and total VM count. |
| **Storage KPIs** | `Total FS` / `Used FS` / `Live IPS` / `Live OPS` | Stat | Aggregate filesystem capacity/usage and live read/write IOPS. |
| **Storage Saturation** | `FileSystem` | Horizontal Bar Gauge | Ranked filesystem utilization (%) per VM mount (`70%` / `80%` / `90%`). |
| **Top Consumers** | `Top CPU Usage` / `Top Memory Usage` | Stat Sparkline / Glow Gauge | Top 12 VMs by CPU % and Memory %. |
| **Power States & Alerts** | `VM's States` / `Problems` | Stat / Zabbix Triggers | Live VM power states and active Zabbix problems for the selected folder tree. |

### Dynamic Tabs: `${subgroup:text}` (One Tab per Subfolder)
Each auto-discovered subfolder renders a full-screen **`All Status`** table with footer **`Sum`** totals across all VMs in that subfolder (CPU, Memory, Aggregated Disks, plus `scsi0:0`–`scsi0:15` Datastore columns in the **Better Edition**).

---

## Quick Start

1. **Choose your edition:**
   - **Zero extra setup (official Zabbix `VMware Guest` template):** download [`dashboards/vcenter-folder-overview-default.json`](./dashboards/vcenter-folder-overview-default.json).
   - **Full production edition (Aria Ops memory + Datastore columns):** first set up [`zabbix-vmware-aria-operations-memory`](https://github.com/AmirHesamNiami/zabbix-vmware-aria-operations-memory) and [`zabbix-vmware-vm-datastore-mapping`](https://github.com/AmirHesamNiami/zabbix-vmware-vm-datastore-mapping), then download [`dashboards/vcenter-folder-overview-better.json`](./dashboards/vcenter-folder-overview-better.json).
2. **Import into Grafana (`v13.0+`):**
   - Go to **Dashboards → New → Import**, upload the JSON file, and click **Import**.
3. **Select Datasource & Folder:**
   - Pick your **Zabbix Datasource** and any auto-discovered **vCenter Folder** from the top dropdowns.

---

## License

Licensed under the [MIT License](./LICENSE).
**Author:** [AmirhesamNiami](https://github.com/AmirHesamNiami)
