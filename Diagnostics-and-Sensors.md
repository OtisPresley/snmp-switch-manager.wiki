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

## Environment Diagnostics

Environment diagnostics provide health and status information
about the switch hardware.

### Available Metrics

- Temperature (°C)
- Temperature Status (OK / Warning / Critical)
- CPU Utilization
- Memory Used
- Memory Available
- Fan Speed (RPM)

### Attributes Mode

In Attributes mode:
- A single Environment entity is created
- Each metric is exposed as an attribute
- The Lovelace card can select individual attributes

### Sensors Mode

In Sensors mode:
- Each metric is created as its own sensor entity
- Sensors can be used directly in automations and dashboards

## Power over Ethernet (PoE)

PoE diagnostics provide visibility into switch power usage.

### Available Metrics

- Used Budget (W)
- Remaining Budget (W)
- Total Budget (W)

## Diagnostics Panel

The Diagnostics Panel displays **high-signal diagnostics**
directly on the SNMP Switch Manager card.

### Default Diagnostics

By default, the card displays:

**Environment**
- Temperature (°C)
- Temperature Status

**PoE**
- Used Budget (W)
- Remaining Budget (W)

## Selecting Attributes to Display

When using Attributes mode:

1. Enable **Show Diagnostics**
2. Add a diagnostic sensor
3. Select the entity
4. Choose the attribute to display

## Custom Diagnostic OIDs

Advanced users can define custom SNMP OIDs to expose
additional switch diagnostics.

These appear alongside built-in diagnostics and can
be displayed in the card.

