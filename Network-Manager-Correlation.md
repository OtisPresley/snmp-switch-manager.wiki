# 🔗 Device Correlation & Linkage

One of the most powerful features of **SNMP Network Manager** is its intelligent device correlation engine. It connects raw layer-2 SNMP data (FDB MAC tables and ARP entries) with rich Home Assistant device entries, composite device clusters, and live wireless trackers.

---

## 🧠 The Correlation Pipeline

When a device is discovered on a switch port, the engine runs through a multi-stage correlation sequence:

```mermaid
flowchart TD
    A[Discovered Endpoint MAC & IP] --> B{Manual Mapping in Store?}
    B -- Yes --> C[Use Manually Linked Device]
    B -- No --> D{MAC in Device Registry?}
    D -- Yes --> E[Match by Normalized MAC]
    D -- No --> F{Match IP / Reverse DNS?}
    F -- Yes --> G[Match by Name / IP Attribute]
    F -- No --> H[Create Standalone Endpoint Node]
    E --> I[Resolve Composite Primary Device]
    C --> I
    G --> I
    I --> J[Sync Primary IP from Entities]
    J --> K[Resolve Real-Time State: Up / Asleep / Down]
```

---

## 1. Normalized MAC Comparison

MAC addresses appear in diverse formats across vendors:
* IEEE 802: `AA:BB:CC:DD:EE:FF`
* Cisco: `aabb.ccdd.eeff`
* Hex byte stream: `0xAABBCCDDEEFF`

SNMP Network Manager standardizes all MAC comparisons end-to-end by stripping non-alphanumeric characters and converting to uppercase (`AABBCCDDEEFF`). This prevents mismatch bugs between SNMP forwarding databases and Home Assistant registry keys.

---

## 2. Composite Device Resolution

Modern Home Assistant architectures frequently combine multiple integrations (e.g., Matter, HomeKit, Android TV, and SNMP) into a single composite device cluster.

When a device entry is matched, SNMP Network Manager:
1. Queries `async_get_devices_for_composite_device_id` to inspect all sibling entries in the group.
2. Selects the primary device matching `composite_primary_config_entry`.
3. If no primary config entry is defined, it automatically selects the entry with the highest number of active, non-disabled entities.
4. Aggregates all linked integration domains (e.g. `cast`, `androidtv`, `unifi`, `esphome`) for unified display in the frontend card.

---

## 3. Universal Wireless Client Mapping

Most network switches only observe wireless client MAC addresses flowing through the wired trunk port leading to an Access Point. Without wireless correlation, all WiFi devices would appear plugged into the switch’s AP trunk port!

SNMP Network Manager solves this universally by continuously inspecting live `device_tracker.*` entity state attributes across any router or AP integration in Home Assistant:

* **AP MAC / BSSID Attributes**: Inspects `ap_mac`, `bssid`, `ap_bssid`, `ap_mac_address`, and `node_mac`.
* **AP Name Attributes**: Inspects `access_point`, `ap_name`, `connected_to`, and `mesh_node`.

When an active wireless association is detected, the engine:
1. Re-routes the client's connection edge directly to the Access Point node.
2. Converts the connection type to `wifi`.
3. Sets the UI badge to display **WiFi** instead of a physical switch port number.

<!-- Image Placeholder: Wireless client linked to an Access Point in network topology tree -->
<div align="center">
  <p><em>[ Image Placeholder: Wireless client linked to an Access Point in network topology tree ]</em></p>
</div>

---

## 4. AP Mesh Uplink Detection

In wireless mesh configurations, secondary access points communicate wirelessly with a root AP. The engine automatically monitors `_uplink_mac` diagnostic sensors created by router/mesh integrations. When an AP reports an uplink MAC, its parent link is automatically established as a `mesh` edge to the parent access point rather than a switch port.

---

## 5. Roaming vs. Static Device Safeguards

To prevent stale MAC associations when laptops or smartphones roam between subnets, strict name validation is enforced for personal roaming devices (`laptop`, `phone`, `ipad`, `iphone`, `macbook`, `workstation`, `pc`, `desktop`, `tablet`).

If a roaming device's MAC is seen under a conflicting device name, old stale linkages are disassociated automatically. Static and IoT devices (such as smart plugs, sensors, and cameras) link automatically without interruption.

---

## 6. Manual Device Linking & Unlinking

If an endpoint cannot be correlated automatically, or if you wish to override automatic correlation, you can link it manually:

<!-- Image Placeholder: Manual device linking dropdown selector in card popup dialog -->
<div align="center">
  <p><em>[ Image Placeholder: Manual device linking dropdown selector in card popup dialog ]</em></p>
</div>

1. Click on the node in the Lovelace card.
2. In the popup dialog, expand **Manual Linkage**.
3. Select the target Home Assistant device from the searchable list.
4. Click **Link Device**.
5. To undo a link, select **Unlink Device**.

Manual mappings are stored persistently in the database (`snmp_network_topology_db`) and survive restarts, exclusions, and network reboots.
