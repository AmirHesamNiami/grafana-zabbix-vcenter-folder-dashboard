# VMware vCenter Folder Overview — Grafana Dashboard for Zabbix

[![Grafana](https://img.shields.io/badge/Grafana-v13%2B%20(Schema%20v2)-F46800?logo=grafana&logoColor=white)](https://grafana.com/)
[![Zabbix](https://img.shields.io/badge/Zabbix-VMware%20Monitoring-D40000?logo=zabbix&logoColor=white)](https://www.zabbix.com/)
[![Plugin](https://img.shields.io/badge/Plugin-alexanderzobnin--zabbix--app-blue)](https://grafana.com/grafana/plugins/alexanderzobnin-zabbix-app/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)

> **Language:** English | [فارسی (Persian)](./README.fa.md)

A dynamic, folder-scoped **Grafana v13+ (Dashboard Schema v2)** dashboard that gives you instant, complete visibility into every virtual machine inside a **VMware vCenter folder — and all of its nested subfolders** — using **Zabbix** as the monitoring backend.

Simply type a single vCenter folder path (for example, `Datacenter/Production`), and the dashboard automatically:
1. Aggregates fleet-wide KPIs, top CPU/RAM consumers, filesystem saturation, VM power states, and live Zabbix problems into a unified **Overview** tab.
2. Discovers every child subfolder beneath that path and **dynamically generates a dedicated tab** for each subfolder with a full per-VM capacity & SCSI datastore mapping table.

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

- **Single Folder Input, Recursive Coverage:** Enter a parent folder once (`vCenter Folder` variable); regex matching `/^${group:regex}(\/.+)? \(vm\)$/` automatically captures the folder itself **plus every nested subfolder**.
- **Auto-Generated Dynamic Subfolder Tabs:** Uses Grafana v2 `TabsLayout` with variable-driven repeating tabs (`${subgroup:text}`), creating one tab per discovered subfolder with zero manual maintenance as your vCenter hierarchy grows.
- **Portable Datasource Variable:** Uses a built-in `DatasourceVariable` (`alexanderzobnin-zabbix-datasource`) so you can select your Zabbix datasource directly from the dropdown upon import — no manual JSON UID editing required.
- **Noise-Free Storage Metrics:** Automatically excludes container and ephemeral mounts (`overlay`, `containers`, `docker`, and `boot` in percentage gauges) from filesystem totals and top-usage bars.
- **Cross-Platform Disk Aggregation:** Sums Linux mount points (`/`, `/var`, `/data`, `/opt`, `/srv/pgsql`, etc.) and Windows drive letters (`C:\`–`Z:\`) into clean **Total Disk**, **Used Disk**, and **Free Disk** columns per VM.
- **Virtual Disk-to-Datastore Visibility:** Automatically maps VMware virtual disks (`scsi0:0` through `scsi0:15`) to their backing vCenter datastores right inside the per-VM table.
- **Live Zabbix Alerting:** Integrated Zabbix Triggers (`Problems`) panel filtered to the exact selected folder tree, complete with severity badges, operational data, age, new-event highlights, and problem timelines.

---

## Dashboard Breakdown

### Tab 1: `Overview`

| Section | Panel | Visualization | Description |
| :--- | :--- | :--- | :--- |
| **Memory KPIs** | `Total Memory` | Stat (Sum) | Total allocated vRAM across all VMs in the folder tree. |
| | `Total Used Memory` | Stat (Sum) | Total guest-reported used memory across all VMs. |
| | `Total Used Host Memory` | Stat (Sum) | Total physical ESXi host memory consumed by the VMs. |
| **Compute & Count KPIs** | `CPU Cores` | Stat (Sum) | Total allocated vCPUs across all VMs. |
| | `CPU Usage` | Stat (Sum, Hz/GHz) | Combined real-time CPU consumption. |
| | `Count Machines` | Stat (Count) | Total number of discovered VMs in the selected folder tree. |
| **Storage KPIs** | `Total FS` / `Used FS` | Stat (Sum) | Aggregate filesystem capacity & usage (excluding container/overlay mounts). |
| | `Live IPS` / `Live OPS` | Stat (Sum, IOPS) | Real-time aggregate disk read (`IPS`) and write (`OPS`) IOPS. |
| **Storage Saturation** | `FileSystem` | Horizontal Bar Gauge | Ranked filesystem utilization (%) per VM mount with color thresholds (`70%` / `80%` / `90%`). |
| **Top Consumers** | `Top CPU Usage` | Stat + Area Sparkline | Top 12 VMs by CPU utilization (%) with sparklines and % change indicators. |
| | `Top Memory Usage` | Circular Glow Gauge | Top 12 VMs by Memory utilization (%) using Grafana v13 segmented glow gauges. |
| **Power States** | `VM's States` | Color-Background Stat | Live power state of every VM (`Running`, `Not Running`, `Shutting Down`, `Resetting`, `Standby`, `Unknown`). |
| **Incidents** | `Problems` | Zabbix Triggers Panel | Active Zabbix alerts scoped to the selected folder tree, sorted by last change. |

### Dynamic Tabs: `${subgroup:text}` (One Tab per Subfolder)

Each auto-discovered subfolder renders a full-screen **`All Status`** table with footer **`Sum`** totals across all VMs in that subfolder:
- **`host`** — VM hostname
- **`Number of virtual CPUs`** & **`CPU usage`** (Hz/GHz)
- **`Memory size`**, **`Used Memory In GB`**, & **`Host memory usage`**
- **`Total Disk`**, **`Used Disk`**, & **`Free Disk`** (aggregated per VM)
- **`scsi0:0` – `scsi0:15`** — VMware datastore name for each attached SCSI virtual disk

---

## Prerequisites

1. **Grafana `v13.0+`** (required for `dashboard.grafana.app/v2` schema, `TabsLayout` repeating tabs, and v13 segmented gauge styling).
2. **Grafana Zabbix Plugin (`alexanderzobnin-zabbix-app`)** `v6.x+` installed and configured with an active Zabbix datasource.
3. **Zabbix Server connected to VMware vCenter** using VMware discovery (`VMware` / `VMware Guest` templates) such that VM host groups follow the standard Zabbix vCenter folder naming convention:
   ```text
   <Datacenter>/<Folder> (vm)
   <Datacenter>/<Folder>/<Subfolder> (vm)
   ```

### Expected Zabbix Items & Item Tags

Most items come directly from the official Zabbix **VMware Guest** template. If your Zabbix template uses different item names for the calculated memory/CPU percentage or datastore text items, adjust either your Zabbix template or the corresponding panel query in Grafana:

| Panel(s) | Zabbix Item Filter | Item Tag Filter | Notes |
| :--- | :--- | :--- | :--- |
| `CPU Cores`, `All Status` | `Number of virtual CPUs` | `component: cpu` | Standard VMware Guest item |
| `CPU Usage`, `All Status` | `CPU usage` | `component: cpu` | Standard VMware Guest item (Hz) |
| `Top CPU Usage` | `CPU usage in percent` | `component: cpu` | Standard or calculated item (%) |
| `Total Memory`, `All Status` | `Memory size` | `component: memory` | Standard VMware Guest item (bytes) |
| `Total Used Host Memory`, `All Status` | `Host memory usage` | `component: memory` | Standard VMware Guest item (bytes) |
| `Total Used Memory`, `All Status` | `Used Memory In GB` | `component: memory` | Custom/template item (returns bytes; rename if your template uses `Guest memory usage`) |
| `Top Memory Usage` | `Used Memory In Percent` | `component: memory` | Custom/calculated item (`guest_memory / memory_size * 100`) |
| `VM's States`, `Count Machines` | `VM state` | `component: health` | Standard VMware Guest power state (`0`–`5`) |
| `Total FS`, `Used FS`, `All Status` | `Total/Used/Free disk space on [...]` | `component: filesystem` | Standard LLD filesystem items |
| `FileSystem` | `Used ... (percentage)` | `component: filesystem` | Standard LLD filesystem % items |
| `Live IPS` / `Live OPS` | `Average number of reads/writes ...` | `component: disk` | Standard LLD virtual disk IOPS items |
| `All Status` (SCSI columns) | `/datastore/` (Text query) | *(none)* | Text item matching `datastore: ... [scsi0:0]` |

---

## Installation & Quick Start

1. **Download the dashboard JSON:**
   - [`dashboards/vcenter-folder-overview-zabbix.json`](./dashboards/vcenter-folder-overview-zabbix.json)
2. **Import into Grafana:**
   - Open Grafana → **Dashboards** → **New** → **Import**.
   - Upload `vcenter-folder-overview-zabbix.json` (or paste its JSON contents) and click **Load** → **Import**.
3. **Select your Zabbix Datasource:**
   - At the top-left variable bar, pick your Zabbix instance in the **Zabbix Datasource** dropdown.
4. **Enter your vCenter Folder Path:**
   - In the **vCenter Folder** input box, enter the host group path **without** the trailing ` (vm)` suffix.
   - Example: If Zabbix discovered host groups like `DC1/Production (vm)` and `DC1/Production/Databases (vm)`, type:
     ```text
     DC1/Production
     ```
5. **Explore:**
   - View the aggregated metrics in **Overview**, or click any auto-generated subfolder tab at the top to inspect per-VM resource allocations and SCSI datastores.

---

## Customization Tips

- **Different Zabbix Host Group Suffix:** If your Zabbix discovery rule doesn't append ` (vm)` to host group names, update the group filter regex in the panels and in the hidden `subgroup` variable (`/^${group:regex}(\/.+)? \(vm\)$/`).
- **Custom Linux Mount Points in `All Status`:** The `All Status` table sums common Linux mount points (`/`, `/var`, `/opt`, `/data`, `/app`, `/srv/pgsql`, etc.) and Windows drives (`C:\`–`Z:\`). If your VMs use additional custom mount paths (e.g., `/mnt/backup`), add them to the **Group by** and **Add field from calculation (`reduceRow`)** transformations on panel `All Status`.
- **Adjusting Top-N Count:** In `Top CPU Usage` and `Top Memory Usage`, change the Zabbix query function `top(12, last)` to show more or fewer VMs.
- **Thresholds:** Warning/critical color thresholds are set to `70%` (Yellow), `80%` (Orange), and `90%` (Dark Red) and can be tuned under each panel's **Standard options → Thresholds**.

---

## Contributing

Contributions, template improvements, and bug reports are welcome! Feel free to open an issue or submit a pull request.

## License

This project is licensed under the [MIT License](./LICENSE).
