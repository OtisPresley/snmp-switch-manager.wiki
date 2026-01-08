# 📦 Installation

This page walks you through installing **SNMP Switch Manager** in
Home Assistant and preparing your switch for use.

No advanced networking knowledge is required.

---

## ✅ Requirements

Before installing, ensure you have:

- 🏠 **Home Assistant** (2024.6 or newer recommended)
- 🖧 A **managed network switch** with SNMP support
- 🔑 An **SNMP community string** (SNMP v2c)
- 🌐 Network connectivity between Home Assistant and the switch

> 💡 Most managed switches support SNMP out of the box, but it may
> need to be enabled in the switch’s management interface.

---

## 🔐 SNMP Prerequisites (On Your Switch)

SNMP Switch Manager uses **SNMP v2c**.

On your switch, you will typically need to:
- Enable SNMP
- Set a **read-only** community string
- Allow access from your Home Assistant host

Exact steps vary by vendor.

<!-- IMAGE: Switch SNMP configuration screen showing SNMP enabled and community string -->

> ⚠️ **Security Tip**  
> Use a read-only community string and restrict access to your
> Home Assistant IP whenever possible.

---

## 📥 Install via HACS (Recommended)

SNMP Switch Manager is distributed through **HACS**.

### Steps

1. Open **HACS**
2. Go to **Integrations**
3. Search for **SNMP Switch Manager**
4. Click **Download**
5. Restart Home Assistant

<!-- IMAGE: HACS integration search and install screen -->

Once installed, the integration will be available in the
Home Assistant device setup flow.

---

## ➕ Add the Integration

After restarting:

1. Go to **Settings → Devices & Services**
2. Click **Add Integration**
3. Search for **SNMP Switch Manager**
4. Follow the setup wizard

You will be prompted for:
- 🌐 Switch IP address
- 🔑 SNMP community string
- ⏱️ Polling interval (optional)

<!-- IMAGE: Add integration dialog with SNMP Switch Manager selected -->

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
