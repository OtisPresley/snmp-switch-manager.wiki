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

### 🔗 Connection & Name

These options control how Home Assistant connects to the device and how it is identified.

Location: Device Options → Connection & Name

> ℹ️ Home Assistant option forms are not dynamic — all fields may be visible at once even if they don’t apply to your selected SNMP version.

#### SNMP Version

Choose which protocol to use for this device:

  * **SNMP v2c** – community string authentication
  * **SNMP v3** – user-based authentication (recommended when available)

#### SNMP v2c Settings

  * **Community** – the v2c community string for this device
  * **Port** – UDP port (default: 161)

#### SNMP v3 Settings

  * **Username**
  * **Security Level** (ex: `authNoPriv`, `authPriv`)
  * **Authentication Protocol** (ex: SHA, MD5)
  * **Authentication Password**
  * **Privacy Protocol** (ex: DES, AES)
  * **Privacy Password**

#### Switching Between SNMP v2c and SNMP v3

You can switch a device between v2c and v3 from Device Options without deleting and re-adding the device.

Expected behavior:

  * The device **remains the same Home Assistant device**
  * Entities remain attached to the same device
  * The integration reconnects using the new credentials after saving

---

### 🧩 General Options

| Option | Description |
|------|------------|
| Polling Interval | How often SNMP data is refreshed |
| Interface Naming | Controls how ports are labeled |
| Include / Exclude Rules | Filter which interfaces are monitored |

<img width="525" height="413" alt="image" src="https://github.com/user-attachments/assets/15f9d4f1-c760-43b7-a01d-61ef2ed80706" />

---

### 🌐 Interface IP Display

This option controls whether IP addresses are shown on interface entities.

**Location:**
Device Options → Interface Management → Interface IP Display

When enabled:
- IP addresses are **hidden** on interfaces classified as **physical**
- IP addresses remain visible on **virtual** interfaces (VLANs, management, SVIs)

This prevents management or SVI IPs from appearing on physical port tiles for switches that expose them this way (e.g. Zyxel).

> ℹ️ This option is **display-only** and does not affect SNMP polling or entity creation.

> ⚠️ Disabled by default to preserve existing behavior.

---

### 🔌 Interface Port Type Classification

Interfaces are automatically classified into one of the following **Port Types**:

- **`physical`** – Front-panel switch ports (Ethernet, SFP, etc.)
- **`virtual`** – Logical interfaces such as VLANs, SVIs, loopbacks, or management interfaces
- **`unknown`** – Interfaces that cannot be reliably classified

Port Type classification is derived from SNMP data including:
- `ifType`
- Bridge participation
- Vendor-safe heuristics

The detected Port Type is always exposed as an **interface attribute** and is used internally to control display and sensor behavior.

---

### 📶 Bandwidth Sensors

Bandwidth collection can operate in one of two modes, configured per device.

#### Attributes Mode
- Bandwidth values are exposed as **attributes** on the corresponding interface entities
- No long-term history is recorded
- No additional sensor entities are created

This mode is lightweight and suitable when bandwidth data is only needed for
real-time display or conditional logic.

#### Sensors Mode
- Separate sensor entities are created for each eligible interface:
  - RX Throughput (bits per second)
  - TX Throughput (bits per second)
  - RX Total (bytes)
  - TX Total (bytes)
- Full history and statistics are recorded by Home Assistant

> ⚠️ **Sensor Count Warning**
>
> Enabling Bandwidth Sensors in **Sensors** mode can create a large number of entities:
>
> - **4 sensors per interface**
> - A 24-port switch will create **96 bandwidth sensors**
> - A 48-port switch will create **192 bandwidth sensors**
>
> It is strongly recommended to use **Bandwidth Include / Exclude rules**
> to limit which interfaces generate sensors.

#### Bandwidth Include / Exclude Rules
- Apply **only** to bandwidth sensor creation
- Are **independent** of Interface Include / Exclude rules
- Apply immediately and persist across restarts
- Exclude rules always take precedence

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

PoE diagnostics are **switch-level**, with a separate setting for creating sensors per-port.

<img width="558" height="637" alt="image" src="https://github.com/user-attachments/assets/13b3f4ed-0efb-4b6a-b516-053620e50286" />

> ℹ️ When PoE is enabled in **Sensors** mode, an additional option may be available to create
> **per-port PoE Power (W) sensors**.
>
> This option is disabled by default and only applies to **PoE-capable physical interfaces**.
> Non-PoE interfaces (e.g. Te ports) will not generate PoE sensors.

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
