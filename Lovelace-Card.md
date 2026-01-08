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

Ports are colored based on operational state and are customizable in the card configuration.

<img width="318" height="96" alt="image" src="https://github.com/user-attachments/assets/1ec6b958-7023-448d-963f-27e9dbe3c5bd" />

#### Default colors:
- 🟩 **Green** — Admin: Up · Oper: Up  
- 🟥 **Red** — Admin: Up · Oper: Down  
- 🟧 **Orange** — Admin: Down · Oper: Down  
- ⬜ **Gray** — Admin: Up · Oper: Not Present  

---

### Speed-Based Coloring

Ports are colored based on negotiated link speed but are customizable in the card configuration.

<img width="318" height="96" alt="image" src="https://github.com/user-attachments/assets/c06c78bb-5b1f-4c28-9319-478527b70963" />

You can switch modes at any time without reloading the card.

#### Default colors:

- <img src="https://singlecolorimage.com/get/9ca3af/18x18" width="18" height="18" style="vertical-align:middle" /> **Gray** — 10 Mbps
- <img src="https://singlecolorimage.com/get/f59e0b/18x18" width="18" height="18" style="vertical-align:middle" /> **Orange** — 100 Mbps
- <img src="https://singlecolorimage.com/get/22c55e/18x18" width="18" height="18" style="vertical-align:middle" /> **Green** — 1 Gbps
- <img src="https://singlecolorimage.com/get/14b8a6/18x18" width="18" height="18" style="vertical-align:middle" /> **Teal** — 2.5 Gbps
- <img src="https://singlecolorimage.com/get/0ea5e9/18x18" width="18" height="18" style="vertical-align:middle" /> **Cyan** — 5 Gbps
- <img src="https://singlecolorimage.com/get/3b82f6/18x18" width="18" height="18" style="vertical-align:middle" /> **Blue** — 10 Gbps
- <img src="https://singlecolorimage.com/get/6366f1/18x18" width="18" height="18" style="vertical-align:middle" /> **Indigo** — 20 Gbps
- <img src="https://singlecolorimage.com/get/8b5cf6/18x18" width="18" height="18" style="vertical-align:middle" /> **Violet** — 25 Gbps
- <img src="https://singlecolorimage.com/get/a855f7/18x18" width="18" height="18" style="vertical-align:middle" /> **Purple** — 40 Gbps
- <img src="https://singlecolorimage.com/get/d946ef/18x18" width="18" height="18" style="vertical-align:middle" /> **Fuchsia** — 50 Gbps
- <img src="https://singlecolorimage.com/get/ec4899/18x18" width="18" height="18" style="vertical-align:middle" /> **Pink** — 100 Gbps
- <img src="https://singlecolorimage.com/get/ef4444/18x18" width="18" height="18" style="vertical-align:middle" /> **Red** — Disconnected

> ℹ️ Speed values are automatically parsed from SNMP attributes and normalized.
> The card supports both numeric (e.g. `2500`, `100000`) and textual
> representations (e.g. `2.5G`, `25Gbps`, `100G`).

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

### What it does
- Enables **visual drag-and-drop positioning** of ports
- Supports precise alignment over custom background images
- Eliminates trial-and-error placement using raw coordinates

### How to use
1. Enable **Layout Editor** in the card editor
2. Use the on-card tools to:
   - Move ports
   - Adjust scale and offsets
   - Define port grouping and order
3. When finished, click the **close (✕) button** on the card to exit Layout Editor instantly
4. Save the card configuration to persist changes

> ℹ️ Layout Editor controls only affect layout behavior and do not change port data or device state.
> ℹ️ Layout Editor updates apply immediately.
> - Changing port order (Odd/Even vs Numeric) reflows ports instantly.
> - Resetting positions regenerates layout JSON immediately and keeps the JSON editor open.

### Generated configuration
The Layout Editor produces standard configuration values such as:

```yaml
ports_scale: 1
port_positions:
  Gi1/0/1: { x: 120, y: 80 }
  Gi1/0/2: { x: 150, y: 80 }
```

#### ❌ What was removed (and should NOT appear anywhere)
The following options are **no longer used** and should not be documented:

- `ports_offset_x`
- `ports_offset_y`

Alignment and positioning are now handled entirely through:
- `ports_scale`
- `port_positions`
- Layout Editor interactions

This keeps the configuration simpler and avoids confusion or save-time validation issues.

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

## 📈 Bandwidth Monitoring & History Graphs

When **Bandwidth Sensors** are enabled in Sensors mode in the **SNMP Switch Manager integration**, the Switch Manager card automatically enhances the port popup with real-time throughput data and historical graphs.

<img width="931" height="521" alt="image" src="https://github.com/user-attachments/assets/fc4d182d-9424-46e5-96f2-d08873c45c6d" />

### What’s included
- **RX and TX throughput values** displayed directly in the port popup
- 📊 **History graph button** per interface
- RX and TX plotted together in a single statistics graph
- Uses Home Assistant’s native **Statistics Graph** card

### Popup behavior
- The bandwidth graph opens in a **modal popup**
- Includes a **manual refresh button**
- The bandwidth graph popup includes an optional **auto-refresh interval selector**
- Refresh behavior applies immediately without closing the popup
- Prevents constant redraws and unnecessary re-renders
- Popup remains visible until explicitly closed by the user

### Conditional display
The bandwidth section is shown **only when all conditions are met**:
- Bandwidth Sensors are enabled for the device
- The interface has valid RX and TX sensor entities
- Sensor values are numeric and available

Interfaces without bandwidth sensors remain unchanged and do not show empty fields or inactive controls.

> ℹ️ No additional card configuration is required.  
> The card automatically detects and uses the bandwidth sensors created by the integration.

---

## ❓ Contextual Help

Most editor options include a **help icon** providing detailed explanations and usage guidance.
These hints adapt based on the current view and enabled features, helping keep the interface clean while still offering advanced control when needed.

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
  - `horizontal_gap` — Spacing between ports horizontally.
  - `vertical_gap` — Spacing between ports vertically.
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

  ### Example 1:
  
  <img width="1149" height="363" alt="image" src="https://github.com/user-attachments/assets/0c292f37-d4c9-45e9-8bfb-dffd88c07b4a" />

   ```yaml
type: custom:snmp-switch-manager-card
  title: ""
  view: panel
  ports_per_row: 24
  panel_width: 1440
  show_labels: false
  color_mode: state
  label_size: 21
  info_position: below
  device_name: SWITCH-BONUSCLOSET
  diagnostics:
    - sensor.switch_bonuscloset_hostname
    - sensor.switch_bonuscloset_manufacturer
    - sensor.switch_bonuscloset_model
    - sensor.switch_bonuscloset_firmware_revision
    - sensor.switch_bonuscloset_uptime
  hide_diagnostics: false
  hide_virtual_interfaces: false
  device: switch_bonuscloset
  diagnostics_order:
    - hostname
    - manufacturer
    - model
    - firmware_revision
    - uptime
    - sensor.switch_bonuscloset_cpu_60s
    - sensor.switch_bonuscloset_memory_used
    - sensor.switch_bonuscloset_system_temperature
    - sensor.switch_bonuscloset_poe_power_used
  background_image: /local/images/N3048P_front_black.png
  port_positions:
    Gi1/0/1:
      x: 13.455978393554688
      "y": 31.68438720703125
    Gi1/0/2:
      x: 13.455978393554688
      "y": 81.15803527832031
    Gi1/0/3:
      x: 61.61798437367315
      "y": 31.68438720703125
    Gi1/0/4:
      x: 61.61798437367315
      "y": 81.15803527832031
    Gi1/0/5:
      x: 109.77999035379162
      "y": 31.68438720703125
    Gi1/0/6:
      x: 109.77999035379162
      "y": 81.15803527832031
    Gi1/0/7:
      x: 157.94199633391008
      "y": 31.68438720703125
    Gi1/0/8:
      x: 157.94199633391008
      "y": 81.15803527832031
    Gi1/0/9:
      x: 206.10400231402855
      "y": 31.68438720703125
    Gi1/0/10:
      x: 206.10400231402855
      "y": 81.15803527832031
    Gi1/0/11:
      x: 254.266008294147
      "y": 31.68438720703125
    Gi1/0/12:
      x: 254.266008294147
      "y": 81.15803527832031
    Gi1/0/13:
      x: 309.58077306332797
      "y": 31.68438720703125
    Gi1/0/14:
      x: 309.58077306332797
      "y": 81.15803527832031
    Gi1/0/15:
      x: 357.38839671922767
      "y": 31.68438720703125
    Gi1/0/16:
      x: 357.38839671922767
      "y": 81.15803527832031
    Gi1/0/17:
      x: 405.1960203751274
      "y": 31.68438720703125
    Gi1/0/18:
      x: 405.1960203751274
      "y": 81.15803527832031
    Gi1/0/19:
      x: 453.0036440310271
      "y": 31.68438720703125
    Gi1/0/20:
      x: 453.0036440310271
      "y": 81.15803527832031
    Gi1/0/21:
      x: 500.8112676869268
      "y": 31.68438720703125
    Gi1/0/22:
      x: 500.8112676869268
      "y": 81.15803527832031
    Gi1/0/23:
      x: 548.6188913428265
      "y": 31.68438720703125
    Gi1/0/24:
      x: 548.6188913428265
      "y": 81.15803527832031
    Gi1/0/25:
      x: 612.21453990107
      "y": 31.68438720703125
    Gi1/0/26:
      x: 612.21453990107
      "y": 81.15803527832031
    Gi1/0/27:
      x: 660.2668779124384
      "y": 31.68438720703125
    Gi1/0/28:
      x: 660.2668779124384
      "y": 81.15803527832031
    Gi1/0/29:
      x: 708.319215923807
      "y": 31.68438720703125
    Gi1/0/30:
      x: 708.319215923807
      "y": 81.15803527832031
    Gi1/0/31:
      x: 756.3715539351754
      "y": 31.68438720703125
    Gi1/0/32:
      x: 756.3715539351754
      "y": 81.15803527832031
    Gi1/0/33:
      x: 804.4238919465438
      "y": 31.68438720703125
    Gi1/0/34:
      x: 804.4238919465438
      "y": 81.15803527832031
    Gi1/0/35:
      x: 852.4762299579123
      "y": 31.68438720703125
    Gi1/0/36:
      x: 852.4762299579123
      "y": 81.15803527832031
    Gi1/0/37:
      x: 907.476236426312
      "y": 31.68438720703125
    Gi1/0/38:
      x: 907.476236426312
      "y": 81.15803527832031
    Gi1/0/39:
      x: 955.7011940665867
      "y": 31.68438720703125
    Gi1/0/40:
      x: 955.7011940665867
      "y": 81.15803527832031
    Gi1/0/41:
      x: 1003.9261517068614
      "y": 31.68438720703125
    Gi1/0/42:
      x: 1003.9261517068614
      "y": 81.15803527832031
    Gi1/0/43:
      x: 1052.151109347136
      "y": 31.68438720703125
    Gi1/0/44:
      x: 1052.151109347136
      "y": 81.15803527832031
    Gi1/0/45:
      x: 1100.376066987411
      "y": 31.68438720703125
    Gi1/0/46:
      x: 1100.376066987411
      "y": 81.15803527832031
    Gi1/0/47:
      x: 1148.6010246276855
      "y": 31.68438720703125
    Gi1/0/48:
      x: 1148.6010246276855
      "y": 81.15803527832031
    Te1/0/1:
      x: 1212.552734375
      "y": 84.54175567626953
    Te1/0/2:
      x: 1262.1736145019531
      "y": 84.54175567626953
    Te1/1/1:
      x: 1319.8578491210938
      "y": 84.54175567626953
    Te1/1/2:
      x: 1369.5854187011719
      "y": 84.54175567626953
  calibration_mode: false
  state_colors:
    up_up: "#118d3c"
    up_down: "#9c3030"
    down_down: "#9d6606"
  speed_colors:
    10 Mbps: "#f59e0b"
    100 Mbps: "#b6b828"
    Unknown: "#585555"
    Disconnected: "#585555"
  show_uplinks_separately: true
  uplink_ports:
    - Te1/0/1
    - Te1/1/1
    - Te1/0/2
    - Te1/1/2
  label_numbers_only: false
  port_scale: 1.8
  virtual_overrides: []
  diagnostics_enabled:
    hostname: true
    manufacturer: false
    firmware_revision: true
    uptime: true
    sensor.switch_bonuscloset_system_temperature: true
    sensor.switch_bonuscloset_poe_power_used: true
    sensor.switch_bonuscloset_poe_power_available: false
    sensor.switch_bonuscloset_system_temperature_status: false
    sensor.switch_bonuscloset_cpu_60s: true
    sensor.switch_bonuscloset_memory_used: true
  speed_click_opens_graph: false
  hide_ports: []
  label_bg_color: null
  label_color: null
  label_position: inside
  label_outline: false
  hide_control_buttons: false
  label_numbers_source: ifindex
  horizontal_port_gap: 10
  vertical_port_gap: 10
   ```
  ### Example 2: Using vertical stack card showing the switch ports duplicated with the first row showing port state colors and the second row showing port speed colors.** Thanks to [@larieu](https://github.com/larieu) for contributing this.

   <img width="524" height="771" alt="image" src="https://github.com/user-attachments/assets/fb7eee8f-68ba-42f4-b6a9-ff77449ae9fe" />

  **24 port switch:**
  ```yaml
    type: vertical-stack
    cards:
      - type: custom:snmp-switch-manager-card
        title: ""
        view: panel
        color_mode: state
        ports_per_row: 24
        panel_width: 1480
        port_size: 36
        gap: 10
        show_labels: false
        label_size: 8
        info_position: below
        hide_diagnostics: true
        hide_virtual_interfaces: true
        calibration_mode: false
        device: gs1900_24ep
        ports_scale: 1.5
      - type: custom:snmp-switch-manager-card
        title: ""
        view: panel
        color_mode: speed
        ports_per_row: 24
        panel_width: 1480
        port_size: 36
        horizontal_gap: 10
        show_labels: true
        label_size: 24
        info_position: below
        hide_diagnostics: false
        hide_virtual_interfaces: true
        calibration_mode: false
        device: gs1900_24ep
        ports_scale: 1.5
    title: SNMP Switch 24
    grid_options:
      columns: 24
      rows: auto
  ```

  **8 port switch:**
  ```yaml
    type: vertical-stack
    cards:
      - type: custom:snmp-switch-manager-card
        title: ""
        view: panel 
        color_mode: state
        ports_per_row: 8
        panel_width: 740
        port_size: 36
        horizontal_gap: 10
        show_labels: false
        label_size: 8
        info_position: below
        hide_diagnostics: true
        hide_virtual_interfaces: true
        calibration_mode: false
        device: gs1900_8hp_01
        ports_scale: 1.5
      - type: custom:snmp-switch-manager-card
        title: ""
        view: panel
        color_mode: speed
        ports_per_row: 8
        panel_width: 740
        port_size: 36
        horizontal_gap: 10
        show_labels: true
        label_size: 24
        info_position: below
        hide_diagnostics: false
        hide_virtual_interfaces: true
        calibration_mode: false
        device: gs1900_8hp_01
        ports_scale: 1.5
  title: SNMP Switch 08 - 01
  ```
  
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
