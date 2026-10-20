# 🛠️ Troubleshooting & FAQ

This guide provides troubleshooting steps and solutions for common network topology and device correlation scenarios in **SNMP Network Manager**.

---

## 🔍 Diagnostic Checklist

If your network map is not displaying devices as expected, check the following:

1. **SNMP Switch Manager Status**:
   - Navigate to **Settings → Devices & Services → SNMP Switch Manager**.
   - Ensure all switches report an **Online** status and have populated port entities.
2. **Switch MIB Support**:
   - Ensure your switch has SNMP enabled with at least **Read-Only** access.
   - Verify that your switch firmware supports Bridge-MIB (`1.3.6.1.2.1.17.4.3.1.2`) or Q-BRIDGE-MIB (`1.3.6.1.2.1.17.7.1.2.2.1.2`).
3. **Local ARP Table Reachability**:
   - The topology engine inspects `/proc/net/arp` on your Home Assistant host and queries switch ARP tables (`1.3.6.1.2.1.4.22.1.2`) to associate MAC addresses with IP addresses.

---

## ❓ Frequently Encountered Scenarios

### 1. Switches or APs Do Not Appear on the Map
* **Cause**: The switch is either unreachable, failed setup in SNMP Switch Manager, or classified as a non-switch device.
* **Solution**:
  1. Check Home Assistant logs for SNMP timeout warnings.
  2. Verify that the switch's system description (`sysDescr`) or name indicates it is a switch or access point.
  3. Ensure the switch has at least one active port or client connected.

---

### 2. Wired Clients Appear Connected to an Access Point Instead of a Switch
* **Cause**: The client is reporting an active WiFi BSSID attribute through a router or device tracker integration, triggering the wireless mapping override.
* **Solution**:
  1. Check the entity attributes of `device_tracker.<client_name>`. If `is_wired` is false and `ap_mac` or `bssid` is populated, the integration treats the device as wireless.
  2. If the device is connected via Ethernet, ensure the router integration correctly flags it with `is_wired: true` or `connection_type: wired`.

---

### 3. Devices Show as 'asleep' Instead of 'up'
* **Cause**: This is **expected behavior** for devices that report a sleep, standby, or docked state.
* **Explanation**: To prevent false "device offline" alerts, SNMP Network Manager inspects the state of all entities associated with the device (such as media players, televisions, battery sensors, and laptops). If an Apple TV, PlayStation, or laptop enters standby mode, the integration marks the node as `asleep` (amber glow with moon icon) rather than marking it `down`.

---

### 4. Endpoints Display Raw MAC Addresses Instead of Names
* **Cause**: The IP address has no reverse DNS PTR record, and no friendly name exists in the Home Assistant Device Registry.
* **Solution**:
  1. Configure your local router or DNS server (e.g. pfSense, Pi-hole, AdGuard Home, or dnsmasq) to provide PTR reverse DNS resolution for local DHCP leases.
  2. Alternatively, open the device in Home Assistant (**Settings → Devices & Services → Devices**) and enter a custom name. SNMP Network Manager will immediately adopt the user-defined name.

---

### 5. Ghost, Virtual, or Stale Devices on the Map
* **Cause**: Docker containers, virtual network interfaces (`veth`), or old devices that have disconnected from the network remain in the database.
* **Solution**:
  1. In **Settings → Devices & Services → SNMP Network Manager → Configure**, set **Stale Device Purge (`stale_days`)** to automatically purge offline nodes after a specific duration (default: 30 days).
  2. Add exclusion rules in the Options flow:
     - Add virtual interface prefixes (e.g. `docker, veth, vlan`) under **Exclude Names**.
     - Add specific subnets (e.g. `172.17.0.0/16`) under **Exclude IPs**.

---

## 📝 Enabling Detailed Debug Logging

To capture detailed discovery logs when reporting an issue, add the following to your `configuration.yaml`:

```yaml
logger:
  default: info
  logs:
    custom_components.snmp_network_manager: debug
    custom_components.snmp_switch_manager: debug
```

After modifying `configuration.yaml`, restart Home Assistant. The logs will display detailed FDB walks, MAC parsing, reverse DNS queries, and wireless client correlation events.

<!-- Image Placeholder: Home Assistant debug log configuration and topology discovery log entries -->
<div align="center">
  <p><em>[ Image Placeholder: Home Assistant debug log configuration and topology discovery log entries ]</em></p>
</div>

---

## 🐞 Reporting an Issue

If you encounter unexpected behavior or bugs:
1. Verify that your integration and Lovelace card are running the latest version.
2. Check the [GitHub Issues page](https://github.com/OtisPresley/snmp-switch-manager/issues) to see if the issue has already been reported.
3. Open a new issue with your debug logs and network switch hardware models.
