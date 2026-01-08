# 🧪 Diagnostics & Sensors

This page explains the **switch-level diagnostics** exposed by
SNMP Switch Manager and how they appear in Home Assistant
and the Lovelace card.

Diagnostics provide insight into **switch health**, not individual ports.

---

## 🧭 Overview

Diagnostics are collected at the **device (switch) level** and include:

- 🌡️ Environmental health (temperature, fans)
- 🧠 System utilization (CPU, memory)
- ⚡ Power over Ethernet (PoE) budgets
- 🧬 Vendor-specific metrics

Diagnostics can be exposed in **two ways**:
- As **attributes** on a small number of entities
- As **individual sensor entities**

This behavior is controlled by **Attributes Mode vs Sensors Mode**.

---

## 🌡️ Environment Diagnostics

Environment diagnostics report the **health and operating state**
of the switch hardware.

### Available Metrics

Depending on the switch model, available metrics may include:

- Temperature (°C)
- Temperature Status (OK / Warning / Critical)
- CPU Utilization (%)
- Memory Used
- Memory Available
- Fan Speed (RPM)

> 💡 Not all switches expose all metrics.  
> Only values supported by your switch will appear.

<!-- IMAGE: Environment entity with attributes expanded -->

---

## 🧠 Environment Diagnostics in Attributes Mode

In **Attributes Mode**:

- A single **Environment** entity is created
- Each metric is exposed as an **attribute**
- No unnecessary entities are created

Example attributes:
- `temperature`
- `temperature_status`
- `cpu_utilization`
- `memory_used`

This mode is **recommended** for most users.

<!-- IMAGE: Attributes dropdown showing environment metrics -->

---

## 📊 Environment Diagnostics in Sensors Mode

In **Sensors Mode**:

- Each metric becomes its own Home Assistant sensor
- Sensors can be used directly in automations
- Entity count is higher

Typical sensors:
- `sensor.switch_temperature`
- `sensor.switch_cpu_utilization`
- `sensor.switch_memory_available`

<!-- IMAGE: Individual environment sensors list -->

---

## ⚡ Power over Ethernet (PoE) Diagnostics

PoE diagnostics report **overall switch power usage**, not per-port power.

### Available Metrics

- Used Power Budget (W)
- Remaining Power Budget (W)
- Total Power Budget (W)

PoE diagnostics are only created if:
- The switch supports PoE
- PoE diagnostics are enabled in Device Options

<!-- IMAGE: PoE diagnostics entity -->

---

## 🧠 PoE Diagnostics in Attributes Mode

In Attributes Mode:
- A single **PoE** diagnostics entity is created
- Metrics appear as attributes
- Ideal for display in the Lovelace card

Example attributes:
- `used_budget_w`
- `remaining_budget_w`
- `total_budget_w`

---

## 📊 PoE Diagnostics in Sensors Mode

In Sensors Mode:
- Each PoE metric becomes its own sensor
- Useful for automations and long-term statistics

Example sensors:
- `sensor.switch_poe_used_budget`
- `sensor.switch_poe_remaining_budget`

---

## 🎛️ Diagnostics Panel (Lovelace Card)

The **Diagnostics Panel** displays selected diagnostics
directly on the SNMP Switch Manager card.

It is designed to:
- Show **high-signal information**
- Avoid clutter
- Display only values that exist

<!-- IMAGE: Lovelace card showing diagnostics panel -->

---

## ⭐ Default Diagnostics (Conservative by Design)

By default, the card displays:

### Environment
- Temperature (°C)
- Temperature Status

### PoE
- Used Budget (W)
- Remaining Budget (W)

This ensures:
- Immediate value
- No empty rows
- No unsupported metrics

---

## 🎯 Selecting Diagnostics (Attributes Mode)

When using Attributes Mode:

1. Enable **Show Diagnostics** in the card
2. Add a diagnostic entry
3. Select the entity (Environment or PoE)
4. Choose the attribute to display

This allows **precise control** over what appears on the card.

<!-- IMAGE: Attribute selector UI in card -->

---

## 🧬 Custom Diagnostic OIDs (Advanced)

Advanced users may define **custom SNMP OIDs** to expose
additional diagnostics.

Use cases include:
- Vendor-specific sensors
- Chassis health metrics
- Custom enterprise MIB values

Custom diagnostics:
- Appear alongside built-in diagnostics
- Can be used in the Diagnostics Panel
- Respect Attributes vs Sensors mode

<!-- IMAGE: Custom diagnostic OID configuration -->

---

## 🧠 Key Takeaways

- Diagnostics are **switch-level**, not per-port
- Attributes Mode is recommended for most users
- Sensors Mode is best for automation-heavy setups
- The Diagnostics Panel shows **only what exists**
- Defaults are intentionally conservative

---

## 🚀 Next Step

Now that diagnostics are understood, explore how
they are presented visually.

👉 Continue to:

🎛️ **[Lovelace Card](Lovelace-Card)**
