# 🗺️ SNMP Network Manager Documentation

Welcome to the comprehensive user guide for **SNMP Network Manager**—a companion integration built seamlessly alongside **SNMP Switch Manager** to discover, correlate, and visualize your entire physical and wireless network topology directly within **Home Assistant**.

---

<!-- Image Placeholder: Full interactive network topology map displaying core switches, access points, wired ports, and wireless clients -->
<div align="center">
  <p><em>[ Image Placeholder: Full interactive network topology map displaying core switches, access points, wired ports, and wireless clients ]</em></p>
</div>

---

## 🔗 The SNMP Switch Manager & Network Manager Synergy

While **SNMP Switch Manager** focuses on deep, per-switch hardware diagnostics, active port state administration (`switch` entities), per-port PoE controls, and environmental metrics, **SNMP Network Manager** elevates your network data into a unified, cross-device topology graph.

By consuming switch clients directly from **SNMP Switch Manager**, SNMP Network Manager traverses forwarding databases (FDB), ARP tables, and LLDP neighbors with **zero duplicate configuration or SNMP credentials needed**.

```mermaid
graph TD
    A[SNMP Switch Manager] -->|Shared Switch Clients| B[SNMP Network Manager Topology Engine]
    C[Host ARP /proc/net/arp] --> B
    D[Reverse DNS Engine] --> B
    E[HA Device & Entity Registries] <-->|Correlate & Bind| B
    F[Live Wireless Trackers UniFi, Omada, ASUS, pfSense, etc.] --> B
    B --> G[Device Tracker Entities]
    B --> H[Topology Status Sensor]
    B --> I[Interactive Lovelace Map Card]
```

---

## ✨ Core Capabilities

* 🗺️ **Interactive SVG Map Card**: Pan, zoom, drag nodes, and inspect switch-port links in real time with hardware faceplate styling and reactive link speed indicators.
* 🔌 **Zero Duplicate Configuration**: Reuses configured switch clients from **SNMP Switch Manager**. No duplicate IP entries, credentials, or community strings required.
* 🖧 **L2/L3 Layered Auto-Discovery**: Interrogates Bridge-MIB (`1.3.6.1.2.1.17.4.3.1.2`), Q-BRIDGE-MIB (`1.3.6.1.2.1.17.7.1.2.2.1.2`), and LLDP (`1.0.8802.1.1.2.1.4.1.1.9`) to accurately identify physical switch-to-switch uplinks and endpoint port bindings.
* 📶 **Universal Wireless Client Correlation**: Automatically maps wireless clients to their connected Access Points across UniFi, pfSense, Omada, ASUS, OpenWrt, or generic router integrations without manual configuration or external dependencies.
* 💤 **Smart Asleep vs. Down State Resolution**: Intelligently differentiates battery-powered and sleeping devices (asleep) from truly disconnected or unreachable network nodes (down) using native Home Assistant entity tracking.
* 🏷️ **End-to-End Friendly Naming**: Normalizes raw MAC addresses, reverse DNS hostnames, and registry entries into clean, human-friendly names (e.g., `jamie's-macbook-pro` to `Jamie's Macbook Pro`).
* 🔄 **Composite Device Merging & Entity Binding**: Consolidates multi-interface or multi-integration endpoints into primary Home Assistant devices, exposing controls, sensors, and status in one unified popup dialog.
* ⏱️ **Historical Edge & State Persistence**: Preserves historical topology links across restarts and tracks per-node state change history for auditability.
* 🚫 **Granular Exclusions & Purge Rules**: Config Flow options to exclude devices by MAC, IP, or Name regex, with automated cleanup of stale offline nodes.

---

## 📖 Navigation & Topics

- 📦 **[Installation & Setup](Network-Manager-Installation)** – Prerequisites, HACS installation, and onboarding.
- ⚙️ **[Configuration & Options](Network-Manager-Configuration)** – Exclusions, retention intervals, and polling controls.
- 🗺️ **[Lovelace Map Card](Network-Manager-Card)** – Card installation, visual controls, customization, and themes.
- 🔗 **[Device Correlation & Linkage](Network-Manager-Correlation)** – Composite devices, AP mappings, and manual linking.
- 🛠️ **[Troubleshooting & FAQ](Network-Manager-Troubleshooting)** – Resolving missing edges, reverse DNS, and orphan devices.
