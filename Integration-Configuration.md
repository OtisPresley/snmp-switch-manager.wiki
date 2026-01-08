# Integration Configuration

Each switch is configured independently using the
**Device Options** menu in Home Assistant.

---

## Attributes Mode vs Sensors Mode

SNMP Switch Manager supports **two operating modes**:

| Mode | Description |
|----|----|
| **Attributes** | Aggregates data into a small number of entities with rich attributes |
| **Sensors** | Creates individual Home Assistant sensor entities |

---

### Attributes Mode (Recommended)

Attributes mode minimizes entity count while preserving full detail.

**Default entities created:**
- Environment (Diagnostics)
- PoE (Diagnostics)

These entities expose multiple values as attributes that can be
selectively displayed in the card.

<!-- IMAGE: Attributes mode entities list -->
