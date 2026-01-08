SNMP Switch Manager is designed to work with a wide range of
managed network switches using **standard SNMP**.

This page explains what “supported” means, which switches are known
to work well, and what limitations to expect.

> 🚀 **New to SNMP Switch Manager?**  
> If you haven’t already, start with 📦 **[Installation](Installation)** and  
> ⚙️ **[Integration Configuration](Integration-Configuration)** to ensure
> everything is set up correctly.

---

## 🧭 What “Supported” Means

SNMP Switch Manager does **not** rely on a single vendor MIB.
Instead, it uses a combination of:

- Standard SNMP OIDs
- Common enterprise extensions
- Vendor-specific handling where required

A switch is considered **supported** if it:
- Exposes interface data via SNMP
- Reports link state and speed
- Allows read-only SNMP access

Most managed switches meet these requirements.

---

## ✅ Known Working Switches

The following vendors and models are known to work well
based on testing and user reports:

### Dell
- PowerConnect series
- N-Series (including N3xxx / N4xxx)
- E-Series PoE switches

### Cisco
- Small Business (SG / CBS series)
- Enterprise switches with standard SNMP support

### Arista
- 10G and higher-end models with standard SNMP MIBs

### D-Link
- DGS managed switch series

### Zyxel
- Managed and smart-managed switches
- VLAN and trunk data may vary by model

> 💡 Inclusion here means **tested or reported working**, not
> that every feature is available on every model.

---

## ⚠️ Feature Availability Varies

Not all switches expose the same information.

### Common limitations
- Some switches do not report CPU or memory usage
- Temperature status may be unavailable
- Fan speeds may not be exposed
- PoE data may be incomplete or missing

SNMP Switch Manager only displays data that the switch actually reports.

---

## ⚡ Power over Ethernet (PoE) Support

PoE diagnostics are available only if:
- The switch supports PoE
- PoE information is exposed via SNMP
- PoE diagnostics are enabled in Device Options

Some switches report:
- Used and remaining budget only
Others may also report:
- Total budget
- Chassis-level PoE limits

This varies by vendor.

---

## 🌡️ Environment Diagnostics Support

Environment diagnostics depend heavily on vendor implementation.

Possible metrics include:
- Temperature
- Temperature status
- CPU utilization
- Memory usage
- Fan speed

Many lower-end or smart-managed switches expose **only temperature**.

This is normal.

---

## 🧪 Vendor-Specific Behavior

Some vendors:
- Use proprietary OIDs
- Report values in non-standard formats
- Omit metrics entirely

SNMP Switch Manager includes vendor-specific handling where possible,
but not all quirks can be normalized.

Advanced users may add **Custom Diagnostic OIDs** for additional data.

---

## 🧠 What If My Switch Isn’t Listed?

If your switch:
- Supports SNMP
- Reports interface data
- Is reachable from Home Assistant

…it will likely work at least at a basic level.

If something is missing:
- Check Diagnostics & Sensors
- Verify SNMP output using `snmpwalk`
- Review Troubleshooting

---

## 🆘 Reporting Compatibility

If you find a switch that:
- Works particularly well, or
- Has quirks worth documenting

Please consider opening a GitHub issue or discussion with:
- Switch model
- Firmware version
- What works
- What does not

This helps improve support for everyone.

---

## ✅ Key Takeaways

- “Supported” means **SNMP-capable**
- Feature availability varies by switch
- Missing diagnostics are usually normal
- PoE and environment data are switch-dependent
- Custom OIDs can extend diagnostics for advanced users
