❓ **Frequently Asked Questions (FAQ)**

This page answers common questions about **SNMP Switch Manager**
and the **SNMP Switch Manager Lovelace card**.

---

## ❓ Do I need SNMP knowledge to use this?

No.

SNMP Switch Manager is designed so that:
- Default settings work for most users
- You do not need MIB files
- You do not need to know SNMP OIDs

Advanced SNMP knowledge is only required if you choose to add
**Custom Diagnostic OIDs**.

---

## ❓ Which mode should I use: Attributes or Sensors?

**Attributes Mode** is recommended for most users.

Use **Attributes Mode** if:
- You want fewer entities
- You use the Lovelace card
- You want selectable diagnostics

Use **Sensors Mode** if:
- You rely heavily on automations
- You want each metric as a standalone entity
- Entity count is not a concern

You can switch modes later if needed.

---

## ❓ Why don’t I see CPU, memory, or fan sensors?

Many switches do not expose these metrics via SNMP.

This is normal and not an error.

SNMP Switch Manager only displays:
- What the switch actually reports
- What is supported by the firmware and vendor MIBs

Missing diagnostics usually indicate a switch limitation.

---

## ❓ Why are some values shown as `Unknown`?

A value may be `Unknown` if:
- The metric is unsupported
- The switch reports a non-standard value
- The port is disconnected
- The value is temporarily unavailable

`Unknown` does **not** mean the integration is broken.

---

## ❓ Does this integration control the switch?

No.

SNMP Switch Manager is **read-only**.

It does not:
- Enable or disable ports
- Change VLANs
- Modify switch configuration
- Send SNMP set commands

It is designed for **monitoring and visibility only**.

---

## ❓ Do I need the Lovelace card to use the integration?

No.

You can:
- Use the integration alone
- Access all data via entities and attributes
- Build your own dashboards

The card is optional, but recommended for visualization.

---

## ❓ Why does PoE data not match the switch UI exactly?

PoE reporting varies by vendor.

Differences may occur because:
- The switch reports rounded values
- The UI uses derived values
- Some metrics update at different intervals

Small discrepancies are expected.

---

## ❓ Can I monitor multiple switches?

Yes.

Each switch:
- Is added as a separate device
- Has independent configuration
- Appears separately in the Lovelace card

There is no hard limit on the number of switches.

---

## ❓ Is SNMP v3 supported?

Currently, SNMP Switch Manager focuses on **SNMP v2c**.

SNMP v3 support may be considered in the future, but is not required
for most home and lab environments.

---

## ❓ What should I do before opening a GitHub issue?

Before opening an issue:

1. Check **Troubleshooting**
2. Verify SNMP is enabled and reachable
3. Confirm the switch supports the metric
4. Test with `snmpwalk` if possible

When reporting issues, include:
- Switch model
- Firmware version
- What works
- What does not

Clear details help resolve issues quickly.

---

## ✅ Key Takeaways

- Attributes Mode is best for most users
- Missing diagnostics are usually normal
- The integration is read-only
- The Lovelace card is optional
- SNMP support varies by vendor and model
