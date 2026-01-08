# ⚙️ Integration Configuration

This page explains how **SNMP Switch Manager** is configured inside
Home Assistant and how your choices affect entity creation,
diagnostics, and the Lovelace card.

---

## 🧭 Overview

Each switch added to SNMP Switch Manager is configured **independently**
using Home Assistant’s **Device Options**.

Configuration determines:
- How data is exposed (entities vs attributes)
- Which diagnostics are enabled
- How PoE and environment data behave
- What the Lovelace card can display

<!-- IMAGE: Device options screen for SNMP Switch Manager -->

---

## 🔄 Configuration Flow

After adding the integration:

1. Go to **Settings → Devices & Services**
2. Select **SNMP Switch Manager**
3. Click the switch device
4. Open **Configure**

All changes apply **per switch** and do not affect other devices.

---

## 🧠 Attributes Mode vs Sensors Mode

One of the most important decisions is how diagnostics and metrics
are exposed in Home Assistant.

### 🧠 Attributes Mode (Recommended)

Attributes Mode creates **fewer entities**, each with **rich attributes**.

- ✔ Lower entity count
- ✔ Better performance
- ✔ Ideal for use with the Lovelace card
- ✔ Diagnostics selectable by attribute

Typical entities:
- Environment (Diagnostics)
- PoE (Diagnostics)

Each metric appears as an **attribute** on these entities.

<!-- IMAGE: Environment entity with attributes expanded -->

---

### 📊 Sensors Mode

Sensors Mode creates **individual Home Assistant sensors** for
each metric.

- ✔ Easier to use in automations
- ✔ Works with any Lovelace card
- ❌ Higher entity count

Typical sensors:
- Temperature
- CPU utilization
- Memory used / available
- PoE budget sensors

<!-- IMAGE: Individual sensors created in Sensors mode -->

---

### ⚠️ Switching Between Modes

Switching modes changes **which entities are created**.

When switching:
- Restart Home Assistant if prompted
- Allow time for entities to be created or removed
- Verify the device registry if switching frequently

➡️ Mode switching is safe, but should not be done repeatedly unless
testing.

---

## ⚙️ Device Options

Device Options are grouped by function.

---

### 🧩 General Options

| Option | Description |
|------|------------|
| Polling Interval | How often SNMP data is refreshed |
| Interface Naming | Controls how ports are labeled |
| Include / Exclude Rules | Filter which interfaces are monitored |

<!-- IMAGE: General device options -->

---

### 🧪 Diagnostics Options

Controls switch-level health and diagnostic data.

| Option | Description |
|------|------------|
| Enable Environment Diagnostics | Temperature, CPU, memory, fans |
| Enable PoE Diagnostics | Power usage and budgets |
| Diagnostics Mode | Attributes or Sensors |

<!-- IMAGE: Diagnostics options -->

---

### ⚡ Power over Ethernet (PoE)

PoE diagnostics provide visibility into switch power usage.

Available metrics include:
- Used budget (W)
- Remaining budget (W)
- Total budget (W)

PoE diagnostics are **switch-level**, not per-port.

<!-- IMAGE: PoE diagnostics entity -->

---

### 🧬 Custom Diagnostic OIDs (Advanced)

Advanced users can define custom SNMP OIDs to expose additional
diagnostics.

Use cases:
- Vendor-specific temperature sensors
- Chassis health metrics
- Custom enterprise MIB values

These diagnostics integrate seamlessly with the Diagnostics Panel.

<!-- IMAGE: Custom diagnostic OID configuration -->

---

## ⭐ Recommended Configuration (Most Users)

For most users, the following configuration is recommended:

- 🧠 **Attributes Mode**
- 🧪 Environment Diagnostics enabled
- ⚡ PoE Diagnostics enabled (if supported)
- 🎛️ Use the SNMP Switch Manager Lovelace card

This provides:
- Clean entity list
- High diagnostic value
- Best card experience

---

## 🚀 Next Step

Once configuration is complete, explore available diagnostics
and how they appear in Home Assistant and the card.

👉 Continue to:

🧪 **[Diagnostics & Sensors](Diagnostics-and-Sensors)**
