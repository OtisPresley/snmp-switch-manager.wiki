🎛️ **SNMP Switch Manager Lovelace Card**

The SNMP Switch Manager Lovelace card provides a **visual, switch-like
representation** of your network switch inside Home Assistant.

It is designed to surface **port status, speed, and diagnostics**
at a glance, without requiring dozens of entities.

> 🚀 **New to SNMP Switch Manager?**  
> If you haven’t already, start with 📦 **[Installation](Installation)** and  
> ⚙️ **[Integration Configuration](Integration-Configuration)** to ensure
> everything is set up correctly.

---

## 🧭 Overview

The card renders your switch as a **physical port layout**, similar to
what you would see in a switch management interface.

It supports:
- Port status and speed visualization
- Uplink grouping
- Optional diagnostics panel
- Advanced layout customization

The card works best when paired with **Attributes Mode**, but can also
be used with Sensors Mode.

<img width="1154" height="361" alt="image" src="https://github.com/user-attachments/assets/99446822-bd6e-4415-9b5d-fe889c1cb3a0" />

---

## 📦 Installation

The Lovelace card is installed separately from the integration.

[![Open your Home Assistant instance and show the repository inside the Home Assistant Community Store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=OtisPresley&repository=snmp-switch-manager-card)

🚫 **No manual resource configuration is required.**

This card includes its editor automatically, so you do **not** need to add any additional JavaScript resources under  
**Settings → Dashboards → Resources**.

After installation, restart Home Assistant. The card will then be available as:

**Custom: SNMP Switch Manager Card**

## ➕ Adding the Card

To add the card to a dashboard:

1. Open a Lovelace dashboard
2. Click **Edit dashboard**
3. Add a **Manual** card
4. Select **SNMP Switch Manager**

<img width="505" height="263" alt="image" src="https://github.com/user-attachments/assets/e101b512-22a3-43a1-99d8-bf021ad1cf08" />

No YAML is required for basic usage.

---

## 🖧 Port Display

Ports are rendered as individual elements representing physical
interfaces on the switch.

Each port can display:
- Link state
- Speed
- Admin / operational status
- Custom labels

Ports update automatically as SNMP data changes.

---

## 🎨 Port Coloring Modes

The card supports **two coloring modes**.

### Status-Based Coloring

Ports are colored based on operational state:

- Green: Link up
- Red: Link down
- Gray: Disconnected / not present
- Orange: Administratively down

<img width="318" height="96" alt="image" src="https://github.com/user-attachments/assets/1ec6b958-7023-448d-963f-27e9dbe3c5bd" />

---

### Speed-Based Coloring

Ports are colored based on negotiated link speed:

- Gray: Unknown / disconnected
- Red: 10 Mbps
- Orange: 100 Mbps
- Green: 1 Gbps
- Blue: 10 Gbps+

<img width="318" height="96" alt="image" src="https://github.com/user-attachments/assets/c06c78bb-5b1f-4c28-9319-478527b70963" />

You can switch modes at any time without reloading the card.

---

## 🔌 Uplink Ports

Uplink ports can be:
- Identified automatically
- Displayed separately
- Styled independently

This helps distinguish backbone links from access ports.

<img width="318" height="96" alt="image" src="https://github.com/user-attachments/assets/5a5faa16-f1d5-4f97-b724-39b591c13633" />

---

## 🧩 Layout Editor

The Layout Editor allows fine-grained control over port placement.

You can:
- Arrange ports by row
- Use numeric or odd/even ordering
- Manually position ports
- Reset layouts at any time

<img width="1115" height="459" alt="image" src="https://github.com/user-attachments/assets/6828c409-a901-4c8f-824a-bdeefc5049b7" />

Custom layouts are stored per card instance.

---

## 🧪 Diagnostics Panel

The Diagnostics Panel displays **switch-level health metrics**
directly on the card.

It is designed to be:
- Conservative by default
- High signal
- Free of clutter

<!-- IMAGE: Diagnostics panel visible on card -->
<img width="558" height="316" alt="image" src="https://github.com/user-attachments/assets/988149b9-af92-4fd4-8f64-2a478cb39605" />

---

### Default Diagnostics

By default, the card displays:

**Environment**
- Temperature
- Temperature status

**PoE**
- Used budget
- Remaining budget

Only diagnostics that **exist on the switch** are shown.

---

## 🎯 Selecting Diagnostics (Attributes Mode)

When using Attributes Mode:

1. Enable **Show Diagnostics**
2. Add a diagnostic entry
3. Select the entity (Environment or PoE)
4. Choose the attribute to display

This allows precise control over what appears on the card.

<img width="451" height="341" alt="image" src="https://github.com/user-attachments/assets/aa07b9d8-393d-4c5e-b108-a4cd1a4a1498" />

---

## ⚙️ Card Options Summary

The card exposes a large number of options, including:

- Port coloring mode
- Port spacing and sizing
- Label behavior
- Uplink handling
- Diagnostics visibility
- Layout controls

Most users can rely on defaults.

Advanced users can customize nearly every aspect.

---

## ⭐ Recommended Setup

For the best experience:

- Use **Attributes Mode**
- Enable Environment and PoE diagnostics
- Enable the Diagnostics Panel
- Use speed-based coloring for quick visibility

This provides maximum insight with minimal clutter.

---

## 🧠 Key Takeaways

- The card is optimized for **visual monitoring**
- Attributes Mode unlocks advanced diagnostics selection
- Defaults are intentionally conservative
- Layout customization is optional, not required

---

## 🚀 Next Step

For advanced scenarios and edge cases, continue to:

🛠️ **[Troubleshooting](Troubleshooting)**
