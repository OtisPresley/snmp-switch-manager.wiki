This page explains how **SNMP Switch Manager** is configured inside
Home Assistant and how your choices affect entity creation,
diagnostics, and the Lovelace card.

> 🚀 **New to SNMP Switch Manager?**  
> If you haven’t already, start with 📦 **[Installation](Installation)** and  
> ⚙️ **[Integration Configuration](Integration-Configuration)** to ensure
> everything is set up correctly.

---

## 🧭 Overview

Each switch added to SNMP Switch Manager is configured **independently**
using Home Assistant’s **Device Options**.

Configuration determines:
- How data is exposed (entities vs attributes)
- Which diagnostics are enabled
- How PoE and environment data behave
- What the Lovelace card can display

<img width="399" height="384" alt="image" src="https://github.com/user-attachments/assets/8bacf1ab-cf63-4799-b1fb-d2cf4571e5e4" />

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

<img width="558" height="816" alt="image" src="https://github.com/user-attachments/assets/f8e6abe4-89f9-4be5-b4dd-51012fcdec61" />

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

<img width="318" height="397" alt="image" src="https://github.com/user-attachments/assets/7bf43813-0585-4a82-b0e5-5af880e4753d" />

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

<img width="525" height="413" alt="image" src="https://github.com/user-attachments/assets/15f9d4f1-c760-43b7-a01d-61ef2ed80706" />

---

### 🖱️ Interface IP Display

SNMP Switch Manager provides fine-grained control over how IP addresses are displayed on interfaces.

#### Hide IP field on Physical Interfaces

When enabled, IP addresses are hidden on interfaces classified as **physical** ports.

This is useful for switches that expose their management or VLAN IP address on an interface
that appears to be a physical port (for example, `GigabitEthernet3` on some Zyxel models).

**Behavior:**
- Physical interfaces → IP field hidden
- Virtual / logical interfaces (VLAN, management, SVI) → IP field shown

This option affects **display only** and does not change SNMP polling or entity creation.

---

### 🖱️ Port Type Attribute

Each interface includes a `Port Type` attribute to help distinguish between physical and logical interfaces.

#### Possible values
- **physical** – A real switch port participating in forwarding/bridging
- **virtual** – A logical interface such as VLAN, management, SVI, or aggregate
- **unknown** – Unable to classify reliably

#### How Port Type is determined
Port Type is derived from SNMP data using:
- Interface type (`ifType`)
- Bridge membership (when available)
- Vendor-safe heuristics

Interface names alone are **not** used to determine Port Type, as vendors may name
logical interfaces similarly to physical ports.

The Port Type attribute is always shown and can be used by the Lovelace card
and future UI features.

---

### 🧪 Diagnostics Options

Controls switch-level health and diagnostic data.

| Option | Description |
|------|------------|
| Enable Environment Diagnostics | Temperature, CPU, memory, fans |
| Enable PoE Diagnostics | Power usage and budgets |
| Diagnostics Mode | Attributes or Sensors |

<img width="470" height="328" alt="image" src="https://github.com/user-attachments/assets/aa8c1830-d895-4a4a-b9bc-947362dda314" />

---

### ⚡ Power over Ethernet (PoE)

PoE diagnostics provide visibility into switch power usage.

Available metrics include:
- Used budget (W)
- Remaining budget (W)
- Total budget (W)

PoE diagnostics are **switch-level**, not per-port.

<img width="558" height="637" alt="image" src="https://github.com/user-attachments/assets/13b3f4ed-0efb-4b6a-b516-053620e50286" />

---

### 🧬 Custom Diagnostic OIDs (Advanced)

Advanced users can define custom SNMP OIDs to expose additional
diagnostics.

Use cases:
- Vendor-specific temperature sensors
- Chassis health metrics
- Custom enterprise MIB values

These diagnostics integrate seamlessly with the Diagnostics Panel.

<img width="588" height="757" alt="image" src="https://github.com/user-attachments/assets/94d0c4e5-cda5-45a0-b4f7-9df0399e8b45" />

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

🧪 **[Diagnostics & Sensors](Diagnostics)**
