# 📦 Installation & Setup

This guide will walk you through the prerequisites and installation steps required to deploy **SNMP Network Manager** in your Home Assistant environment.

---

## 📋 Prerequisites

Before installing SNMP Network Manager, ensure you have the following:

1. **Home Assistant**: version `2025.11.2` or newer (recommended).
2. **SNMP Switch Manager**: installed and configured with at least one managed switch.
   > [!IMPORTANT]
   > SNMP Network Manager relies directly on the active switch connections maintained by **SNMP Switch Manager**. Ensure your switches are communicating properly and showing green status in SNMP Switch Manager before proceeding.
3. **Switch MIB Support**: Your switches should support standard network MIBs:
   - **Bridge-MIB** (`dot1dTpFdbPort` - `1.3.6.1.2.1.17.4.3.1.2`) or **Q-BRIDGE-MIB** (`dot1qTpFdbPort` - `1.3.6.1.2.1.17.7.1.2.2.1.2`) for port forwarding tables.
   - **IP-MIB** (`ipNetToMediaPhysAddress` - `1.3.6.1.2.1.4.22.1.2`) for switch ARP tables.
   - **LLDP-MIB** (`lldpRemSysName` - `1.0.8802.1.1.2.1.4.1.1.9`) for switch-to-switch neighbor discovery.

---

## 📥 Home Assistant Installation

### Option A: HACS (Recommended)

1. Open your Home Assistant instance and navigate to **HACS → Integrations**.
2. Click the **three dots menu** in the top-right corner and select **Custom Repositories**.
3. In the repository field, enter:  
   `https://github.com/OtisPresley/snmp-network-manager`
4. Under **Category**, select **Integration**, then click **Add**.
5. Locate **SNMP Network Manager** in the catalog and click **Download**.
6. **Restart Home Assistant** to initialize the integration and register its bundled Lovelace frontend resource.

<!-- Image Placeholder: HACS Custom Repository dialog showing SNMP Network Manager added under Integrations -->
<div align="center">
  <p><em>[ Image Placeholder: HACS Custom Repository dialog showing SNMP Network Manager added under Integrations ]</em></p>
</div>

---

### Option B: Manual Installation

1. Download the latest release from the [GitHub Releases page](https://github.com/OtisPresley/snmp-network-manager/releases).
2. Extract the archive and copy the `custom_components/snmp_network_manager` directory into your Home Assistant `/config/custom_components/` folder.
3. The directory structure must match:
   ```text
   /config/
   └── custom_components/
       └── snmp_network_manager/
           ├── __init__.py
           ├── config_flow.py
           ├── const.py
           ├── device_tracker.py
           ├── frontend.py
           ├── manifest.json
           ├── sensor.py
           ├── topology.py
           └── frontend/
               └── snmp-network-manager-card.js
   ```
4. **Restart Home Assistant**.

---

## ⚙️ Initial Integration Onboarding

1. In Home Assistant, navigate to **Settings → Devices & Services**.
2. Click **Add Integration** in the bottom-right corner.
3. Search for **SNMP Network Manager** and select it.
4. The integration will automatically discover configured switches from **SNMP Switch Manager** and initialize the topology engine.
5. Click **Submit** to finalize the setup.

<!-- Image Placeholder: Home Assistant Devices & Services page showing SNMP Network Manager tile and linked entities -->
<div align="center">
  <p><em>[ Image Placeholder: Home Assistant Devices & Services page showing SNMP Network Manager tile and linked entities ]</em></p>
</div>

---

## 🔍 Verification

Once installed, verify that the following components are created:

1. **Topology Status Sensor**: `sensor.snmp_network_topology`
   - State: `Active (X nodes)`
   - Attributes: `snapshot_id`, `collected_at`, `stats`
2. **Device Trackers**: Entities formatted as `device_tracker.<device_name>` with attributes:
   - `mac`: Physical MAC address
   - `ip`: Resolved IP address
   - `switch`: Upstream switch name
   - `port`: Physical bridge port
3. **Lovelace Frontend Resource**: Automatically registered in Lovelace resources under URL `/snmp_network_manager/snmp-network-manager-card.js`.
