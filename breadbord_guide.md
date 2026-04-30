# Breadboard Prototyping Guide

Build a working PentaFrame core on a breadboard before designing the custom PCB.
This guide uses an Orange Pi 5 (or Raspberry Pi 5) and common off-the-shelf modules.

## What you'll achieve

- A running instance of `pfmd` that auto‑detects I2C modules
- Working RF modules (CC1101, PN532, etc.) connected to GPIO
- Proof-of-concept for driver loading and hot‑plug simulation

## Shopping list

| Component | Model / Search Term | Approx. Price (USD) |
|-----------|---------------------|---------------------|
| SBC       | Orange Pi 5 (8GB) or Raspberry Pi 5 (4GB+) | $85 – $120 |
| NVMe SSD | M.2 2242 NVMe (128GB+) | $20 – $35 |
| EEPROM modules | AT24C02 I2C EEPROM breakout (×2–3) | $1 each |
| I2C devices (to simulate modules) | PN532 NFC, RDM6300 RFID, TCA9548A I2C mux | $2 – $5 each |
| Sub‑GHz | CC1101 module (433 MHz) | $2 |
| RTL-SDR | RTL-SDR Blog V3/V4 dongle | $25 |
| Wi‑Fi / BT | ESP32‑S3 DevKit | $4 |
| HID emulator | ATmega32U4 Pro Micro | $3 |
| GPS | NEO‑6M module | $4 |
| IR | TSOP4838 + IR LED + transistor | $1 |
| Breadboard + jumpers | 830‑point breadboard, dupont wires | $5 |
| Power | 5V 3A PSU + USB‑C cable | $10 |

**Total: ~$170**

## Hardware setup

### 1. Enable I2C on your SBC
```bash
sudo apt update && sudo apt install -y i2c-tools python3-smbus
# For Raspberry Pi OS: sudo raspi-config → Interface Options → I2C → Enable