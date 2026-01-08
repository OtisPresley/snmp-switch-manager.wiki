# Diagnostics & Sensors

This section describes switch-level diagnostics exposed by
SNMP Switch Manager and how they are displayed in Home Assistant
and the Lovelace card.

---

## Overview

Diagnostics are **switch-level metrics**, not per-port data.
They include:

- Environment metrics (temperature, fans, CPU, memory)
- Power over Ethernet (PoE) metrics
- Custom diagnostic OIDs

Diagnostics can be exposed as:
- Attributes (Attributes mode)
- Individual sensors (Sensors mode)
