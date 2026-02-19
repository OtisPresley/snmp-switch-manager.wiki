# 🖧 SNMP Switch Manager

Welcome to the **SNMP Switch Manager** documentation.

SNMP Switch Manager is a **Home Assistant integration** that provides
deep visibility into managed network switches using **SNMP**, paired
with a powerful **Lovelace card** designed specifically for switch
visualization.

This Wiki is the **complete user guide** for:
- 🔧 The **SNMP Switch Manager integration**
- 🎛️ The **SNMP Switch Manager Lovelace card**

---

<img width="1150" height="418" alt="image" src="https://github.com/user-attachments/assets/56ac7b6a-53d6-4f4b-a9bb-edc4ad4ab241" />

---

## ✨ What SNMP Switch Manager Does

SNMP Switch Manager allows Home Assistant to **monitor, visualize, and
diagnose** managed network switches, including:

- 🔌 **Physical port status** (up, down, disconnected)
- 🚀 **Port speed detection** (10M → 10G+)
- 🧷 **VLAN and interface metadata**
- ⚡ **Power over Ethernet (PoE)** usage and budgets
- 🌡️ **Environmental health metrics**
- 🧪 **Vendor-specific diagnostics**

All data is collected using **standard SNMP**, making the integration
compatible with a wide range of enterprise and prosumer switches.

---

## 🎯 Design Goals

SNMP Switch Manager is intentionally designed to be:

- 🧠 **Smart** – avoids unnecessary entities
- ⚡ **Efficient** – optimized polling and updates
- 🎛️ **Visual** – ports appear in a physical layout
- 🧩 **Flexible** – adapts to many switch vendors
- 🏠 **Home Assistant–native** – follows HA best practices

---

## 🧱 Architecture Overview

SNMP Switch Manager consists of **two complementary components**:

### 🔧 Home Assistant Integration
- Communicates with the switch using SNMP
- Collects port, VLAN, PoE, and diagnostics data
- Exposes data as **entities and/or attributes**

### 🎛️ Lovelace Card
- Displays ports in a switch-like layout
- Supports status-based and speed-based coloring
- Shows selected diagnostics directly on the card
- Provides advanced layout and grouping controls

<img width="512" height="768" alt="image" src="https://github.com/user-attachments/assets/1fb42e1c-9eac-4f7e-8e2e-5d893b30c8f8" />

---

## 🧠 Attributes Mode vs Sensors Mode

SNMP Switch Manager supports **two operating modes** that control how
data is exposed in Home Assistant:

| Mode | Description |
|------|------------|
| 🧠 **Attributes Mode** | Fewer entities with rich attributes (recommended) |
| 📊 **Sensors Mode** | Individual Home Assistant sensors for each metric |

This choice affects:
- 🔢 Entity count
- 🧪 Diagnostic visibility
- 🎛️ How the Lovelace card selects data

➡️ Covered in depth in **Integration Configuration**.

---

## 👥 Who This Is For

This integration is ideal for:

- 🏠 Home Assistant power users
- 🧑‍💻 Home lab and networking enthusiasts
- 🖧 Anyone running a managed switch with SNMP enabled

You **do not** need:
- ❌ SNMP MIB knowledge
- ❌ Python experience
- ❌ Enterprise networking expertise

---

## 🧭 How to Use This Wiki

For the best experience, read the pages **in order**:

### 🚀 Start Here
- 📦 **Installation**
- ⚙️ **Integration Configuration**

### 🔍 Then Explore
- 🧪 **Diagnostics & Sensors**
- 🎛️ **Lovelace Card**

Advanced topics and troubleshooting are available if needed.

---

## 🔗 Quick Navigation

### 🚀 Getting Started
- 📦 [Installation](Installation)
- ⚙️ [Integration Configuration](Integration-Configuration)

### 🧪 Diagnostics & Compatibility
- 🌡️ [Diagnostics & Sensors](Diagnostics)
- 🖧 [Supported Switches](Supported-Switches)

### 🎛️ Visualization
- 🖧 [Lovelace Card](Lovelace-Card)

### 🛠️ Help & Reference
- ❓ [Troubleshooting](Troubleshooting)
- 📖 [FAQ](FAQ)

---

> 💡 **Tip**: Most users should start with **Attributes Mode** and the
> Lovelace card for the best balance of performance and visibility.
