# ⚙️ Integration Configuration & Options

SNMP Network Manager offers comprehensive configuration options accessible at any time via the Home Assistant UI without modifying YAML files.

---

## 🛠️ Accessing the Options Menu

1. In Home Assistant, navigate to **Settings → Devices & Services**.
2. Locate the **SNMP Network Manager** card and click **Configure**.

<!-- Image Placeholder: SNMP Network Manager Options Flow dialog with exclusion fields and retention settings -->
<div align="center">
  <p><em><img width="569" height="744" alt="image" src="https://github.com/user-attachments/assets/cd6991a8-d240-4f2c-9c33-31cfec247a2e" /></em></p>
</div>

---

## 📋 Configuration Parameters

| Option | Default | Description |
| :--- | :---: | :--- |
| **Exclude MACs** (`exclude_macs`) | *(empty)* | Comma-separated list of MAC addresses to exclude from topology discovery and device tracker creation (e.g. `AA:BB:CC:11:22:33, 00:11:22:33:44:55`). Delimiters and casing are normalized automatically. |
| **Exclude IPs / Subnets** (`exclude_ips`) | *(empty)* | Comma-separated list of individual IP addresses or CIDR subnets to exclude (e.g. `10.0.12.50, 192.168.100.0/24`). |
| **Exclude Names** (`exclude_names`) | *(empty)* | Comma-separated list of case-insensitive name patterns to exclude (e.g. `docker, veth, loopback, virtual`). |
| **Stale Device Purge** (`stale_days`) | `30` | Number of days a device must remain continuously `down` before it and its associated edges are permanently purged from the database and device registry. Set to `0` to disable automatic purging. |
| **State History Retention** (`history_days`) | `30` | Number of days of node state transition history (`up`, `asleep`, `down`) to retain in the database. |
| **Scan Interval** (`scan_interval`) | `60` | Frequency in seconds at which the background topology discovery engine executes a full poll across all switches. |

---

## ⚡ Adaptive Load Throttling

To ensure Home Assistant runs smoothly on low-power hardware (such as Raspberry Pi or Odroid hosts), SNMP Network Manager includes dynamic background throttling:

* **Normal Conditions**: Background polling executes at your configured `scan_interval` (default: 60s).
* **High System Load**: If the 1-minute system load average exceeds 75% of available CPU cores, background polling is automatically throttled up to a maximum of 600s until host load returns to healthy levels.

---

## 🏷️ WebSocket API Specification

SNMP Network Manager exposes native Home Assistant WebSocket commands designed for real-time frontend card synchronization and interactive operations:

### 1. `snmp_network_manager/get_topology`
Retrieves the complete cached topology snapshot, enriched with current Home Assistant Device Registry names, states, and linked integrations.
```json
{
  "id": 1,
  "type": "snmp_network_manager/get_topology"
}
```

### 2. `snmp_network_manager/ping_device`
Executes an asynchronous ping from the Home Assistant host to an endpoint IP and returns round-trip latency.
```json
{
  "id": 2,
  "type": "snmp_network_manager/ping_device",
  "ip": "10.0.12.110"
}
```
**Response:**
```json
{
  "id": 2,
  "type": "result",
  "success": true,
  "result": {
    "latency": "1.2 ms"
  }
}
```

### 3. `snmp_network_manager/exclude_device`
Excludes a device directly from the card UI by updating the config entry options.
```json
{
  "id": 3,
  "type": "snmp_network_manager/exclude_device",
  "exclude_type": "mac",
  "value": "AA:BB:CC:11:22:33"
}
```

### 4. `snmp_network_manager/link_device`
Manually associates or unlinks a MAC endpoint with a specific Home Assistant Device ID.
```json
{
  "id": 4,
  "type": "snmp_network_manager/link_device",
  "mac": "AA:BB:CC:11:22:33",
  "device_id": "c479bf73a4b67946955bc6f5d8123456"
}
```
Set `device_id` to `null` to explicitly unlink an endpoint.
