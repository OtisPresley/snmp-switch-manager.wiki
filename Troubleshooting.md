This page covers common questions and issues when using
**SNMP Switch Manager** and the Lovelace card.

Most issues are configuration-related and easy to resolve.

> 🚀 **New to SNMP Switch Manager?**  
> If you haven’t already, start with 📦 **[Installation](Installation)** and  
> ⚙️ **[Integration Configuration](Integration-Configuration)** to ensure
> everything is set up correctly.

---

## 🔐 SNMPv3 Authentication Fails

If SNMPv3 is configured but the device won’t connect, common causes include:

  * Wrong **auth protocol** (SHA vs MD5)
  * Wrong **privacy protocol** (DES vs AES) when using `authPriv`
  * Password policy limitations (length, allowed characters) enforced by the device
  * Username/group configuration mismatch on the device

### What to do

  1. Verify SNMPv3 works from a shell using `snmpwalk`
  2. Confirm the device’s supported protocols (many devices expose only SHA/MD5 and DES/AES options)
  3. Re-check username + security level + passwords
  4. Save Device Options and wait one polling interval

> Tip: If `snmpwalk` works but the integration does not, double-check that Home Assistant is using the same SNMP version, security level, and protocols.

---

## ❓ Sensors or Attributes Show `Unknown`

This usually means the switch does **not expose** that metric via SNMP.

Common reasons:
- The switch does not support the metric
- The OID is vendor-specific
- SNMP permissions are restricted
- The metric is temporarily unavailable

### What to do
- Verify SNMP is enabled on the switch
- Confirm the switch supports the metric
- Check that diagnostics are enabled in Device Options
- Wait one polling interval and refresh

> 💡 Only metrics supported by the switch will appear.
> Missing metrics are expected and not errors.

---

## 🔄 Switching Between Attributes Mode and Sensors Mode

Switching modes changes which entities are created.

### Expected behavior
- Entities may be created or removed
- Old entities may briefly remain
- Card diagnostics update automatically

### Recommended steps
1. Change the mode in **Device Options**
2. Restart Home Assistant if prompted
3. Allow time for entities to refresh

> ⚠️ Avoid switching modes repeatedly unless testing.

---

## ⚡ PoE Diagnostics Are Missing

PoE diagnostics are only created if:
- The switch supports PoE
- PoE is enabled on the switch
- PoE diagnostics are enabled in Device Options

### What to check
- Confirm the switch model supports PoE
- Verify PoE is enabled in the switch UI
- Check Device Options for PoE diagnostics

---

## 🌡️ Environment Diagnostics Are Incomplete

Not all switches expose:
- CPU utilization
- Memory statistics
- Fan speeds
- Temperature status

This varies widely by vendor and model.

### This is normal
SNMP Switch Manager only displays what the switch reports.
No placeholders or fake values are generated.

---

## 🎛️ Diagnostics Panel Is Empty

The Diagnostics Panel only shows:
- Diagnostics that exist
- Diagnostics explicitly selected

### Checklist
- Ensure **Show Diagnostics** is enabled in the card
- Confirm diagnostics are enabled in Device Options
- In Attributes Mode, select the attribute explicitly
- Verify the switch reports the metric

---

## 🖧 Ports Appear Missing or Misaligned

This is usually related to interface filtering or layout configuration.

### What to check
- Include / Exclude interface rules
- Interface naming options
- Custom layout settings
- Reset layout if needed

---

## 🔌 Port Speed Shows as Unknown

Port speed may show as Unknown if:
- The port is disconnected
- The switch reports a non-standard speed value
- SNMP speed reporting is vendor-specific

This does **not** indicate a failure.

---

## 🧪 Custom Diagnostic OIDs Not Appearing

Custom OIDs will not appear if:
- The OID is invalid
- The OID is not accessible via SNMP
- The OID returns a non-numeric value

### What to do
- Test the OID using `snmpwalk`
- Confirm the OID returns a value
- Ensure it is configured correctly in Device Options

---

## 🧠 General Tips

- Defaults are intentionally conservative
- Missing data is usually expected, not an error
- Attributes Mode is recommended for most users
- Restarting Home Assistant resolves many edge cases

---

## 🆘 Still Having Issues?

If you believe you’ve found a bug:

1. Confirm your switch model is supported
2. Enable debug logging
3. Gather SNMP output if possible
4. Open an issue on GitHub with details

Clear reproduction steps help resolve issues quickly.

---

## ✅ Key Takeaway

Most issues stem from:
- Switch limitations
- SNMP permissions
- Configuration choices

SNMP Switch Manager is designed to **adapt to the switch**, not
force unsupported behavior.
