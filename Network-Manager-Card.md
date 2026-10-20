# 🗺️ Lovelace Topology Map Card

The **SNMP Network Manager Card** (`custom:snmp-network-manager-card`) is a responsive, hardware-accelerated SVG visualizer designed specifically for Home Assistant dashboards.

---

<!-- Image Placeholder: Full Lovelace map card with search bar, zoom controls, and active devices -->
<div align="center">
  <p><em>[ Image Placeholder: Full Lovelace map card displaying core switches, access points, wired ports, and wireless clients ]</em></p>
</div>

---

## 🚀 Adding the Card to your Dashboard

The card resource is registered automatically by the integration upon startup.

### Option 1: UI Dashboard Editor
1. Click **Edit Dashboard** in the top-right corner.
2. Click **Add Card** and select **Manual** or search for **SNMP Network Manager Card**.
3. Enter the following minimal configuration:
   ```yaml
   type: custom:snmp-network-manager-card
   ```

### Option 2: Full Card Configuration Example
```yaml
type: custom:snmp-network-manager-card
title: "Home Network Topology"
layout: hierarchical
show_labels: true
show_wifi: true
zoom_level: 0.95
```

---

## 🎛️ Card Configuration Options

| Option | Type | Default | Description |
| :--- | :---: | :---: | :--- |
| `type` | `string` | **Required** | Must be `custom:snmp-network-manager-card`. |
| `title` | `string` | *(optional)* | Header title displayed at the top of the card. |
| `layout` | `string` | `hierarchical` | Layout tree algorithm: `hierarchical` (top-down tree) or `radial` (center-outwards). |
| `show_labels` | `boolean` | `true` | Show or hide node name labels and port connection badges. |
| `show_wifi` | `boolean` | `true` | Display wireless connections between Access Points and endpoints. |
| `zoom_level` | `number` | `0.95` | Initial default zoom scale on card load. |

---

## 🖱️ Interactive Controls

* **Pan Canvas**: Click and drag on empty card background to pan across large networks.
* **Smooth Zoom**: Use your mouse scroll wheel or two-finger trackpad pinch to zoom in and out.
* **Reposition Nodes**: Click and drag any node to customize your topology layout. Positions are dynamically preserved during your active dashboard session.
* **Recenter View**: Click the **Center** button in the top toolbar to automatically reset pan and zoom to fit all nodes on screen.
* **Search / Filter**: Type into the top search bar to highlight specific devices by **Name**, **IP Address**, **MAC Address**, or **Port Name**.
* **Live Refresh**: Click the **Refresh** icon to request an immediate on-demand WebSocket topology update.

---

## 🎨 Node Status & Styling

Every node in the network map features dynamic status indicators:

| Status | Icon / Color | Meaning |
| :--- | :---: | :--- |
| **Active (`up`)** | 🟢 Green Glow | Node is online, active, and actively transmitting frames across the switch or AP. |
| **Asleep (`asleep`)** | 🟡 Amber Glow / 🌙 | Device is in low-power standby, docked, or battery sleep mode according to its Home Assistant entity states. |
| **Down (`down`)** | ⚪ Muted Gray | Node is offline, disconnected from the switch, or unreachable via ping. |

---

## 🔍 Link Speeds & Tooltips

Hovering over any connecting line displays a live tooltip showing connection details:

<!-- Image Placeholder: Hover tooltip on network link showing 1Gbps bridge port Gi1/0/12 -->
<div align="center">
  <p><em>[ Image Placeholder: Hover tooltip on network link showing 1Gbps bridge port Gi1/0/12 ]</em></p>
</div>

* **Wired Links**: Shows upstream switch name, physical port label (e.g. `Gi1/0/12`), and negotiated link speed:
  - 🟣 **10 Gbps+**: Purple stroke
  - 🔵 **1 Gbps / Gigabit**: Cyan/Blue stroke
  - 🟠 **100 Mbps / Fast Ethernet**: Orange stroke
  - 🔴 **10 Mbps**: Red stroke
* **Wireless Links**: Shows Access Point name and **WiFi** badge with dashed link styling.
* **Mesh Uplinks**: Shows parent AP uplink status for wireless mesh nodes.

---

## 📱 Interactive Node Dialog & Actions

Clicking on any node opens the interactive node popup:

<!-- Image Placeholder: Node popup dialog displaying device metrics, IP, and control entities -->
<div align="center">
  <p><em>[ Image Placeholder: Node popup dialog displaying device metrics, IP, and control entities ]</em></p>
</div>

* **Device Information**: Displays MAC address, IP address, hardware model, manufacturer, and linked Home Assistant integrations.
* **Active Controls**: Access native entity switches, media player controls, lights, or buttons directly from the popup.
* **Live Ping Tool**: Click **Ping** to test real-time reachability and display round-trip latency from your Home Assistant host.
* **Manual Device Linker**: Select any registered Home Assistant device from a searchable dropdown to associate unlinked MAC endpoints.
* **Quick Exclude**: Instantly exclude transient or guest devices from the topology map with one click.
