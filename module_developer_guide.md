# Module Developer Guide

Build and register your own PentaFrame expansion module.
Every module must follow the **PMC‑128 EEPROM standard** so that `pfmd` can detect and load it automatically.

## 1. Hardware requirements

- EEPROM: AT24C02 (or compatible) on I2C bus at an available address (0x50‑0x57)
- EEPROM must be powered by the module’s 3.3V rail (not the host’s) for proper hot‑plug operation.
- Module must expose its functionality via standard interfaces (I2C, SPI, UART, USB, etc.) that are mapped to PMC‑128 pins.
- For pass‑through stacking, the module must replicate all 128 contacts to its rear connector.

## 2. EEPROM data format

The first 4 bytes must be magic `PFM1`. Full memory map:

| Offset | Length | Field | Notes |
|--------|--------|-------|-------|
| 0x00 | 4 | Magic "PFM1" | Required |
| 0x04 | 2 | Module ID (uint16 big‑endian) | Unique per vendor |
| 0x06 | 16 | Serial number (ASCII) | Right‑padded with spaces |
| 0x16 | 4 | Firmware version | major.minor.patch.rev (e.g. 1,0,0,0) |
| 0x1A | 20 | Manufacturer (ASCII) | |
| 0x2E | 20 | Model name (ASCII) | |
| 0x42 | 24 | Driver hint (ASCII) | Must match a driver name in `modules.yaml` |
| 0x5A | 160 | Reserved | |
| 0xFA | 4 | CRC32 | Checksum of bytes 0x00‑0xF9 (optional initially) |

**Important:** The `driver` field must exactly match a key in `/etc/pfmd/modules.yaml`. This is how pfmd knows what to load.

## 3. Writing the EEPROM

During development, use an external I2C programmer or the host SBC itself (see `docs/BREADBOARD_GUIDE.md`).

In production, the module manufacturer should pre‑flash the EEPROM.

Minimal Python writer:
```python
import smbus2, struct, time

def write_eeprom(bus, addr, data):
    for i in range(0, 256, 16):
        bus.write_i2c_block_data(addr, i, data[i:i+16])
        time.sleep(0.005)