This page walks you through installing **SNMP Switch Manager** in
Home Assistant and preparing your switch for use.

No advanced networking knowledge is required.

---

## ✅ Requirements

Before installing, ensure you have:

- 🏠 **Home Assistant** (2024.6 or newer recommended)
- 🖧 A **managed network switch**  (or SNMP-enabled network device) with SNMP support
- 🔑 An **SNMP community string** (SNMP v2c **or** SNMP v3)
- 🌐 Network connectivity between Home Assistant and the device

> 💡 Most managed switches support SNMP out of the box, but it may
> need to be enabled in the switch’s management interface.

---

## 🔐 SNMP Prerequisites (On Your Switch)

SNMP Switch Manager supports:
  * **SNMP v2c** (community string)
  * **SNMP v3** (user + authentication/privacy settings)

On your switch, you will typically need to:

  * Enable SNMP
  * Allow access from your Home Assistant host
  * Provide **read access** to interface tables

Optional (recommended if supported/desired):

  * Provide **write access** to support updating port descriptions (`ifAlias`) and toggling administrative state

Exact steps vary by vendor.

<img width="385" height="410" alt="image" src="https://github.com/user-attachments/assets/d676fd78-a7ee-49da-b16d-46be8e546270" />

> ⚠️ Security Tip  
> If you do not need write features, use read-only credentials and restrict access to your Home Assistant IP whenever possible.

---

## 📥 Install via HACS (Recommended)

SNMP Switch Manager is distributed through **HACS** and can be installed
directly into your Home Assistant instance.

[![Open your Home Assistant instance and show the repository inside the Home Assistant Community Store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=OtisPresley&repository=snmp-switch-manager)

After installation, restart Home Assistant and add the integration:

[![Open your Home Assistant instance and add this integration.](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=snmp_switch_manager)

<!-- IMAGE: HACS repository page showing SNMP Switch Manager -->

You will be prompted for:
- 🌐 Switch IP address
- 🔑 SNMP community string
- ⏱️ Polling interval (optional)

<img width="500" height="216" alt="image" src="https://github.com/user-attachments/assets/512ea915-afff-419f-b80e-f1556385b202" />

---

## 🔄 What Happens After Installation

Once added:

- The switch appears as a **device** in Home Assistant
- Port, PoE, and diagnostic data is discovered automatically
- Entities and attributes are created based on configuration mode

No Lovelace configuration is required yet.

---

## 🎛️ Lovelace Card (Installed Separately)

The **SNMP Switch Manager Lovelace card** is installed separately
and documented later.

You can install and configure the integration **without** the card.

➡️ Card installation is covered in **Lovelace Card**.

---

## 🚀 Next Step

Once installed, the next step is to configure how data is exposed
inside Home Assistant.

👉 Continue to:

⚙️ **[Integration Configuration](Integration-Configuration)**

This is where you’ll learn about:
- Attributes Mode vs Sensors Mode
- Device options
- Diagnostics behavior
