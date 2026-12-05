# ESP32 LoRa Remote Key Fob

A compact, battery-powered two-way wireless vehicle remote control built for the **ESP32** using the **Arduino IDE**. Pairs a low-power **LoRa RF transceiver** (SX1262 / SX1276), an **I2C OLED display** (`0.96"` / `0.91"` SSD1306), **3 tactile buttons**, and **LiPo battery charging & voltage monitoring** to communicate securely with the **[ESP32 CAN-Bus & LoRa Vehicle Gateway](../ESP32-Vehicle-Gateway)** and **[ESP32 Multi-Core Vehicle Light Controller](../VehicleLightController)**.

## Overview

Designed for pocket carry with ultra-low Deep Sleep current draw, the remote key fob wakes instantaneously on any button press, displays live fob battery percentage and vehicle status on its OLED screen, transmits authenticated rolling-code LoRa commands (press-and-hold remote engine start/stop, horn/panic vehicle finder, and auxiliary trigger), and displays real-time two-way confirmation telemetry returned from the vehicle gateway before returning to Deep Sleep.

## Key Features

* **Two-Way Long-Range LoRa RF Communication:**
  * Uses **SX1262 / SX1276** spread-spectrum LoRa (`915 MHz` NA / `868 MHz` EU) for multi-kilometer line-of-sight range and strong building penetration.
  * Secures all packets with AES encryption and a monotonic NVS-persisted rolling counter (`Preferences`) to prevent replay attacks.
  * Listens for two-way acknowledgment packets from the **ESP32 CAN-Bus & LoRa Vehicle Gateway**, displaying live engine state (`Cranking`, `Running`, `Time Left`, `Stopped`, or `Interlock Fault`), vehicle RPM, and signal RSSI/SNR.
* **3-Button Tactile Control with Accidental-Press Protection:**
  * **Button 1 — Engine Start / Stop (`GPIO 32`):** Requires a sustained **press-and-hold (`1.5 s`)** with a live on-screen progress bar to start or stop the engine—preventing accidental pocket triggers.
  * **Button 2 — Horn / Vehicle Finder (`GPIO 33`):** Short press chirps the horn / flashes lights to locate the vehicle in a parking lot; press-and-hold (`2.0 s`) triggers panic/alarm alert.
  * **Button 3 — Status / Auxiliary (`GPIO 25`):** Short press wakes the OLED and polls live vehicle status (engine state, runtime remaining, cabin/coolant temp, and battery voltage); press-and-hold toggles auxiliary functions.
* **OLED Status Display (`0.96"` 128×64 I2C SSD1306):**
  * Shows fob battery icon & percentage, LoRa link bars (RSSI), interactive hold-progress bars, command transmission status, and two-way vehicle telemetry.
  * Automatically powers down the OLED (`SSD1306_DISPLAYOFF`) when entering Deep Sleep.
* **LiPo Battery Charging, Voltage Monitoring & Deep Sleep:**
  * **Onboard USB-C LiPo Charging:** Uses a `TP4054` / `MCP73831` linear charge controller (`3.7V` single-cell LiPo pouch battery, `300–500 mAh`) with charge-status detection.
  * **ADC Battery Gauge:** Reads battery voltage via a high-impedance voltage divider (`2 × 100 kΩ` or `1 MΩ`) on an ADC1 pin (`GPIO 35`) with multi-sample averaging and a LiPo discharge curve lookup (`3.20V = 0%` to `4.20V = 100%`), plus low-battery warning alerts.
  * **Ultra-Low-Power ESP32 Deep Sleep:** Enters ESP32 Deep Sleep after `8 s` of inactivity (`< 25 µA` standby current), putting the LoRa radio and OLED into hardware sleep and waking instantaneously via `ext1` RTC GPIO wakeup when any button is pressed.

## Repository Structure

```text
├── RemoteKeyFob.ino                # Entry point: wakeup cause check, UI loop & Deep Sleep entry
├── config.hpp / config.cpp         # GPIO assignments, LoRa frequency/keys, hold timings & battery curve
├── inputs.hpp / inputs.cpp         # Debounced 3-button press & hold progress tracker
├── display.hpp / display.cpp       # SSD1306 I2C OLED UI, progress bars, battery gauge & status screens
├── lora_fob.hpp / lora_fob.cpp     # RadioLib SX1262/SX1276 encrypted TX, rolling counter & ACK RX
└── battery.hpp / battery.cpp       # ADC1 LiPo voltage divider reader, % mapping & USB charge detect
```

## Hardware Components

* **Microcontroller:** ESP32-WROOM-32E / ESP32-S3 / ESP32-C3 *(or integrated LoRa+OLED dev board such as Heltec WiFi LoRa 32 V3 or LilyGO T3-S3)*
* **LoRa RF Module:** SX1262 or SX1276 SPI Transceiver (`915 MHz` NA / `868 MHz` EU)
* **OLED Display:** `0.96"` `128×64` (or `0.91"` `128×32`) Monochrome I2C OLED (`SSD1306`, address `0x3C`)
* **User Inputs:** 3× Momentary Tactile Push-Buttons (Active-LOW with RTC pull-ups for Deep Sleep wakeup)
* **Battery & Charger:** `3.7V` `400 mAh` LiPo pouch cell + `TP4054` / `MCP73831` USB-C LiPo charger module + `2 × 100 kΩ` (`1%`) voltage divider resistors

## Pinout Configuration

*Note: All 3 wakeup buttons use RTC-capable GPIOs (`GPIO 25`, `GPIO 32`, `GPIO 33`) so `esp_sleep_enable_ext1_wakeup()` wakes the ESP32 from Deep Sleep on any button press.*

### 1. Tactile Push-Buttons (Active-LOW, RTC Wakeup)

| Button | ESP32 GPIO | Short Press Action | Press-and-Hold Action |
| :--- | :--- | :--- | :--- |
| **Button 1 (Start/Stop)** | `GPIO 32` | Wakes screen / shows start prompt | **Hold `1.5 s`:** Remote Engine Start / Stop |
| **Button 2 (Horn / Find)** | `GPIO 33` | **Tap:** Horn chirp / vehicle finder | **Hold `2.0 s`:** Panic / Locate strobe |
| **Button 3 (Status / Aux)** | `GPIO 25` | **Tap:** Poll live vehicle status | **Hold `1.5 s`:** Toggle Auxiliary channel |

### 2. LoRa SPI Transceiver (SX1262 / SX1276)

| LoRa Pin | ESP32 GPIO | Notes |
| :--- | :--- | :--- |
| **VCC / GND** | `3V3` / `GND` | `3.3V` low-quiescent LDO output (`< 30 µA` quiescent current) |
| **SCK** | `GPIO 18` | Hardware VSPI Clock |
| **MISO** | `GPIO 19` | Hardware VSPI MISO |
| **MOSI** | `GPIO 23` | Hardware VSPI MOSI |
| **NSS (CS)** | `GPIO 5` | SPI Chip Select (`kLoraCsPin`) |
| **RST** | `GPIO 14` | LoRa Hardware Reset (`kLoraRstPin`) |
| **DIO0 / DIO1 (IRQ)** | `GPIO 26` | Packet RX/TX Done Interrupt (`kLoraIrqPin`) |
| **BUSY** *(SX1262 only)* | `GPIO 27` | Radio busy status pin (`kLoraBusyPin`) |

### 3. I2C OLED Display & Battery Monitor

| Peripheral | Pin | ESP32 GPIO | Notes |
| :--- | :--- | :--- | :--- |
| **OLED SDA** | `SDA` | `GPIO 21` | I2C Data (`400 kHz`) |
| **OLED SCL** | `SCL` | `GPIO 22` | I2C Clock (`400 kHz`) |
| **Battery Sense** | `VBAT_ADC` | `GPIO 35` | Input-only ADC1 pin via `100 kΩ / 100 kΩ` divider (`Vbat / 2`) |
| **USB Charge Detect** | `CHRG_STAT` | `GPIO 34` | Input-only pin tied to charger `CHRG` (open-drain, active-LOW) |

## LoRa Fob Command & ACK Protocol

Each wireless packet is AES-encrypted with a `32-bit` monotonic rolling counter (`Preferences` namespace `"FobAuth"`) and `16-bit` MAC/CRC:

| Command | Code | Trigger | Gateway Response / OLED Display |
| :--- | :--- | :--- | :--- |
| **`FOB_CMD_START_STOP`** | `0x01` | Hold Button 1 (`1.5 s`) | `Cranking...` -> `Running (14m left)` / `Stopped` / `Fault: Hood Open` |
| **`FOB_CMD_HORN_FIND`** | `0x02` | Tap Button 2 | `Horn Chirp Sent` + RSSI confirmation |
| **`FOB_CMD_PANIC`** | `0x03` | Hold Button 2 (`2.0 s`) | `Panic Active` / `Panic Cleared` |
| **`FOB_CMD_STATUS_REQ`** | `0x04` | Tap Button 3 | Live Engine RPM, Runtime Remaining, Coolant Temp & Vehicle Battery |
| **`FOB_CMD_AUX_TOGGLE`** | `0x05` | Hold Button 3 (`1.5 s`) | `Aux Toggled` confirmation |

## Getting Started (Arduino IDE)

1. Install **ESP32 Arduino Core 3.x / ESP-IDF 5.x**.
2. Install the following libraries via **Sketch > Include Library > Manage Libraries**:
   * **RadioLib** (by Jan Gromeš)
   * **Adafruit SSD1306** & **Adafruit GFX Library** (by Adafruit)
3. Configure your regional LoRa frequency (`915.0E6` NA / `868.0E6` EU), spreading factor, sync word, and shared AES key in `config.hpp` to match your **[ESP32 CAN-Bus & LoRa Vehicle Gateway](../ESP32-Vehicle-Gateway)**.
4. Upload the sketch via USB-C and verify the OLED displays the battery percentage and enters Deep Sleep after `8 s`.

## Roadmap

* [ ] Implement `battery.cpp` ADC1 voltage divider calibration, LiPo percentage curve, and USB charging animation
* [ ] Implement `display.cpp` SSD1306 UI with hold-to-start progress bar, signal strength bars, and two-way status icons
* [ ] Implement `lora_fob.cpp` RadioLib driver with AES encryption, NVS rolling counter, and retry/ACK timeout handling
* [ ] Implement `ext1` RTC Deep Sleep & instant button wakeup with hardware radio/OLED sleep sequencing
* [ ] Design 3D-printable keychain enclosure with recessed tactile buttons and USB-C charge port cutout

## Contributing

Contributions, bug reports, and feature requests are welcome. All contributions submitted to this repository are governed by the same **AGPL-3.0** license.

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/imu-braking-threshold`)
3. Commit your changes (`git commit -m 'Add configurable G-force braking threshold'`)
4. Push to the branch (`git push origin feature/imu-braking-threshold`)
5. Open a Pull Request

## License & Attribution

**ESP32 Multi-Core Vehicle Light Controller**  
Copyright (C) 2026 Rocky Andersen

This firmware is licensed under the **GNU Affero General Public License v3.0 (AGPL-3.0)**. See the [LICENSE](./LICENSE) file for the full legal text.

### Summary of Terms
* **Keep Source Open:** If you modify this firmware, distribute it on hardware, or connect it to a network/web interface, you must release the complete corresponding source code under the same AGPL-3.0 license.
* **No Hardware Lockdowns:** Commercial hardware running this firmware must allow end-users to flash modified versions of the code.
* **Preserve Credit:** All original copyright notices, author attributions, and license texts must remain intact in any copies or derivative works.

### Commercial Licensing
If you are a business or hardware manufacturer looking to integrate this firmware into a proprietary, closed-source commercial product without AGPL-3.0 obligations, please contact Rocky Andersen (`rlandersen@net-shadow.net`) to inquire about a private commercial license.

