# SNMP Switch Manager

Welcome to the **SNMP Switch Manager** documentation.

SNMP Switch Manager is a Home Assistant integration that provides
deep visibility into managed network switches using SNMP, paired
with a purpose-built Lovelace card for visualization.

This Wiki serves as the **authoritative user guide** for both:
- The **SNMP Switch Manager integration**
- The **SNMP Switch Manager Lovelace card**

---

## What This Integration Does

SNMP Switch Manager allows Home Assistant to monitor and visualize
managed network switches, including:

- Physical port status and speed
- VLAN and interface metadata
- Power over Ethernet (PoE) usage
- Environmental and hardware health metrics
- Vendor-specific diagnostic information

All data is collected using **SNMP**, making the integration compatible
with a wide range of enterprise and prosumer switches.

---

## Key Design Goals

SNMP Switch Manager is designed to be:

- **Flexible** – supports many vendors and switch models
- **Efficient** – avoids unnecessary entity creation
- **Visual** – ports are represented in a physical layout
- **Scalable** – works for small switches and large chassis devices
- **Home Assistant–native** – follows HA best practices

---

## Integration + Card Architecture

SNMP Switch Manager consists of two parts:

### 1️⃣ Home Assistant Integration
- Communicates with the switch via SNMP
- Collects port, VLAN, PoE, and diagnostic data
- Exposes data as **entities and/or attributes**

### 2️⃣ Lovelace Card
- Displays ports in a switch-like layout
- Supports status-based and speed-based coloring
- Shows selected diagnostics directly on the card
- Allows advanced layout customization

These two components are designed to work together, but the integration
can also be used without the card if desired.

---

## Attributes Mode vs Sensors Mode (Important Concept)

SNMP Switch Manager supports **two operating modes**:

| Mode | Description |
|----|----|
| **Attributes Mode** | Fewer entities, rich attributes (recommended) |
| **Sensors Mode** | Individual Home Assistant sensors for each metric |

This choice affects:
- How many entities are created
- How diagnostics are exposed
- How the Lovelace card selects data

➡️ This is covered in detail in **Integration Configuration**.

---

## Who This Documentation Is For

This guide is written for:
- Home Assistant users
- Network-aware home lab enthusiasts
- Anyone running a managed switch with SNMP enabled

You **do not** need:
- SNMP MIB knowledge
- Python experience
- Enterprise networking expertise

---

## How to Use This Wiki

It is recommended to read the pages **in order**, especially if you are
new to the integration.

### Start here:
- 📦 **Installation**
- ⚙️ **Integration Configuration**

Then explore:
- 🧪 **Diagnostics & Sensors**
- 🎛️ **Lovelace Card**

Advanced topics and troubleshooting are available later if needed.

---

## Quick Navigation

- [Installation](Installation)
- [Supported Switches](Supported-Switches)
- [Integration Configuration](Integration-Configuration)
- [Diagnostics & Sensors](Diagnostics-and-Sensors)
- [Lovelace Card](Lovelace-Card)
- [Troubleshooting](Troubleshooting)

---

<!-- IMAGE: Full dashboard showing SNMP Switch Manager card with ports and diagnostics -->
