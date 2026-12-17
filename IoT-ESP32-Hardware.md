# IoT ESP32 Smart Helmet Hardware

StrapCheck supports an optional **ESP32** smart helmet module for hardware corroboration of buckle closure, strap tension, battery level, and high-G impact anomalies.

![ESP32 Smart Buckle Cutaway](assets/gallery/06_esp32_smart_buckle.jpg)

## Hardware Architecture

![ESP32 Wiring Architecture](assets/gallery/07_esp32_wiring_architecture.jpg)

| Component | ESP32 Pin | Function |
|---|---|---|
| A3144 Hall-Effect Sensor | `GPIO 4` | Detects neodymium magnet alignment inside the chin-strap buckle |
| FSR402 Force-Sensitive Resistor | `GPIO 34 (ADC)` | Estimates strap contact tension in Newtons |
| LiPo Battery Voltage Divider | `GPIO 35 (ADC)` | Reports battery percentage (`0–100%`) |
| MPU6050 6-Axis IMU | `SDA 21 / SCL 22` | Detects high-G impact spikes (`>= 4.0 G`) |

## BLE GATT & MQTT Telemetry Payload

```json
{
  "device_uid": "ESP32-STRAP-01",
  "buckle_closed": true,
  "strap_tension_n": 14.2,
  "battery_percent": 88,
  "accel_g": 1.02
}
```

## Passive Safety Isolation Guarantee
- All sensors are **read-only telemetry**.
- No relays, immobilizers, or engine cutoff circuits are connected to the two-wheeler.
- A built-in **Simulated ESP32 Mode** in `/devices` allows full live demonstrations without physical hardware.
