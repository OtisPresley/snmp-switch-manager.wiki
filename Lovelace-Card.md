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

## ⚙️ Card Options

The card exposes a large number of options:

  ### Core
  - `title` — Card title text.
  - `view` — `panel` (switch face) or `list` (rows/tiles).
  - `device` — **Preferred** device selector (Device Registry entry id/slug used by the card).
  - `device_name` — **Legacy** device selector (kept for compatibility; prefer `device`).
  - `color_mode` — `state` (default) or `speed`.

  ### Safety & Read-only Mode
  - `hide_buttons` — Hides all **Turn on / Turn off** controls from the card UI.
  
  This option is useful for wall dashboards or shared views where accidental port toggling should be avoided.
  
  ### Panel layout (panel view)
  - `ports_per_row` — Number of ports per row.
  - `panel_width` — Panel width in pixels.
  - `port_size` — Port icon size.
  - `gap` — Spacing between ports.
  - `ports_scale` — Uniform scaling factor for ports.
  - `port_scale` — **Alias** for `ports_scale` (compatibility).
  - `background_image` — Background image URL (panel view).
  - `port_positions` — Per-port `{x,y}` overrides (often generated by Layout Editor).
  - `calibration_mode` — Enables the Layout Editor (panel view).
  - `label_numbers_only` — Display only the numeric portion of interface labels.
  - `label_numbers_source` - When enabled, the `**Numbers from** option allows choosing how numbers are derived:
    - **Index** — Uses the interface index value
    - **Port name** — Extracts the right-most numeric portion of the interface name

  ### Display Scaling
  The card automatically scales to fill available space, making it readable on high-resolution (4K) displays without manual zooming or font adjustments.
  
  Scaling is applied to the entire card, including ports, labels, and popups.
  
  ### Labels (panel view)
  - `show_labels` — Show or hide port labels.
  - `label_size` — Label font size.
  - `label_numbers_only` — Display only the numeric portion of interface names (e.g., `Gi1/0/1` → `1`).
  - `label_outline` — Adds a black outline to numeric labels for improved contrast (applies only when `label_numbers_only` is enabled).
  - `label_color` — Override label text color.
  - `label_bg_color` — Override label background color.
  - `label_position` — Position labels relative to ports:
    - `below`
    - `above`
    - `inside`
    - `split` (top row above ports, bottom row below ports)
  
  > ℹ️ Labels are rendered as overlays and do **not** affect panel height or background image positioning.
  
  ### Sections & visibility
  - `info_position` — `above` or `below` (Diagnostics/Virtual Interfaces relative to ports).
  - `hide_diagnostics` — Hide diagnostics panel.
  - `hide_virtual_interfaces` — Hide virtual interfaces panel.
  - `hide_ports` — Hide specific ports (list or YAML array of port names).
  
  ### Diagnostics
  - `diagnostics_order` — Order of discovered diagnostics (e.g., hostname, manufacturer…).
  - `diagnostics_enabled` — Enable/disable individual diagnostics by key.

  #### 📊 Diagnostics: Attributes vs Sensors
  
  The SNMP Switch Manager card supports displaying diagnostics sourced from either:
  
  - Individual **sensor entities** (Sensors mode)
  - **Attributes** on aggregate sensors (Attributes mode)
  
  The card automatically adapts to either mode.
  
  #### Automatic Defaults
  When supported data exists, the card automatically adds a small set of **high-signal diagnostics**:
  
  **Environment**
  - System Temperature
  - System Temperature Status
  
  **Power over Ethernet (PoE)**
  - PoE Power Used (W)
  - PoE Power Available (W)
  
  These defaults:
  - Appear automatically
  - Can be reordered
  - Can be disabled
  - Can be removed permanently
  
  Once removed, they are **never re-added automatically**.
  
  ---
  
  #### 🔎 Selecting a Specific Attribute (Advanced)
  
  When operating in **Attributes mode**, Environment and PoE metrics are exposed as
  attributes on a single parent sensor.
  
  To display a specific attribute in the Diagnostics panel, use the following syntax:
  
  ```text
  sensor.entity_id#attribute_name
  ```

  #### Examples
  **Environment attributes via Add diagnostic sensor in the card editor UI**
  ```text
  sensor.switch_study_environment#System Temperature (°C)
  sensor.switch_study_environment#System Temperature Status
  ```

  **Power over Ethernet attributes via Add diagnostic sensor in the card editor UI**
  ```text
  sensor.switch_study_power_over_ethernet#PoE Power Used (W)
  sensor.switch_study_power_over_ethernet#PoE Power Available (W)
  ```
  
  ### Physical vs virtual classification
  - `physical_prefixes` — Comma-separated prefixes treated as Physical.
  - `physical_regex` — Optional regex override (takes precedence).
  - `virtual_overrides` — Explicit list of interfaces to treat as virtual.
  
  ### Uplinks (layout behavior only)
  - `show_uplinks_separately` — Enables uplink handling **in Layout Editor only**.
  - `uplink_ports` — List of uplink ports (used by Layout Editor / Smart Assist).
  
  ### Speed-mode click behavior
  - `speed_click_opens_graph` — When `color_mode: speed` and bandwidth sensors exist, clicking a port opens the bandwidth graph first.
  
  ### Color overrides
  - `state_colors` — Override colors used in state mode (e.g., `up_up`, `up_down`, `down_down`, etc.).
  - `speed_colors` — Override colors used in speed mode (keys like `10 Mbps`, `100 Mbps`, `Unknown`, etc.).

   Clicking a port opens a unified information dialog (used in both panel and list views) showing:

  - Interface name
  - Admin and Oper status
  - RX and TX throughput and cumulative
  - PoE power
  - Speed
  - VLAN ID / Trunk information
  - Interface index
  - Turn on/off button
  - Graph button
  
  The port power toggle updates live in the dialog as soon as the port state changes.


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
