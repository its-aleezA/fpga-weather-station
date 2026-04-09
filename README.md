# 🌤️ FPGA Weather Station

A real-time weather monitoring system built on a **Xilinx Spartan-6 FPGA** (Nexys 3 board) using Verilog HDL. The system reads live temperature and humidity data from a **DHT11 sensor** and displays it on the onboard 7-segment display — no microcontroller, no libraries, just hardware description and a handwritten protocol implementation.

> [!IMPORTANT]
> This project was developed for the BRISC FPGA Hackathon 2025. All of the code has been develped and tested on the **Xilinx Nexys 3** development board. A physical DHT11 sensor and Xilinx ISE are required to fully replicate the setup. The repository contains all Verilog source files, pin constraints, and project documentation.

**Highlights**:
* ✅ **Handwritten DHT11 Protocol**: Full single-wire communication implemented from scratch as a finite state machine — no IP cores or pre-built drivers
* ✅ **Modular Architecture**: Five cleanly separated Verilog modules, each with a single responsibility
* ✅ **Double-Dabble BCD Conversion**: Binary sensor output converted to human-readable decimal for display
* ✅ **Time-Division Multiplexed Display**: 4-digit 7-segment display driven with a custom multiplexing controller
* ✅ **Error Handling**: Timeout detection and error states prevent system lockup on sensor failure

---

## 📖 Overview

Most weather station projects rely on a microcontroller doing the heavy lifting. This one does everything in hardware. The DHT11 communicates over a single bidirectional wire using a timing-sensitive protocol — the FPGA has to pull the line low for exactly 20ms to initiate a reading, then switch to input mode and decode 40 bits of incoming data based on pulse widths measured in microseconds.

All of that timing logic lives in a state machine running off a 1MHz clock derived from the 100MHz input. Once the 40-bit payload arrives, it gets split into humidity and temperature bytes, converted from binary to BCD via the double-dabble algorithm, and sent to the display controller which cycles between temperature (°C) and humidity (%Hr) every few seconds.

---

## 🏗️ Architecture

The system is split into five Verilog modules:

| Module | Role |
|--------|------|
| `weather_station_top` | Top-level integration — ties all modules together and manages display switching |
| `DHT11` | Single-wire protocol FSM — handles all sensor communication and timing |
| `binarytoBCD` | Double-dabble conversion — splits 8-bit binary readings into decimal digits |
| `BCDto7segment` | Segment encoder — maps BCD digits to 7-segment patterns including custom characters |
| `sevenSegDisplay` | Display multiplexer — drives 4-digit display using time-division multiplexing |

### DHT11 Communication State Machine

The sensor interface walks through ten states per reading cycle:

```
IDLE → START_LOW (20ms) → START_HIGH (40µs) → WAIT_RESPONSE (80µs low)
     → WAIT_RESPONSE_HIGH (80µs high) → WAIT_BIT_LOW (50µs)
     → WAIT_BIT_HIGH → MEASURE_BIT → PROCESS_DATA → DELAY (500ms)
```

Bit values are determined by measuring the high pulse duration:
- **Logic 0**: 26–28µs high pulse
- **Logic 1**: 70µs high pulse

The 40-bit payload arrives as: `[8-bit humidity] [8-bit humidity decimal] [8-bit temperature] [8-bit temperature decimal] [8-bit checksum]`

---

## 📊 Display Format

The display alternates between two modes every few seconds:

```
Temperature:   XX°C
Humidity:      XXHr
```

Custom 7-segment patterns are defined for the degree symbol (°), `C`, `H`, and `r` — none of these exist in a standard BCD decoder so they were manually encoded.

---

## 📋 Specifications

| Parameter | Value |
|-----------|-------|
| Target Board | Xilinx Nexys 3 (Spartan-6 XC6SLX16) |
| Input Clock | 100 MHz |
| Sensor | DHT11 |
| Display | 4-digit 7-segment (onboard) |
| Update Rate | ~2 Hz (500ms intervals) |
| Temperature Accuracy | ±2°C |
| Humidity Accuracy | ±5% RH |
| Logic Cell Usage | ~150 (minimal footprint) |

---

## 🔧 Hardware Setup

### What You Need
- Xilinx Nexys 3 FPGA Development Board
- DHT11 Temperature & Humidity Sensor
- Jumper wires

### Wiring

```
DHT11 Pin    →    Nexys 3
─────────────────────────
VCC          →    3.3V
GND          →    GND
DATA         →    I/O pin (set in constraints file)
```

> [!NOTE]
> The DHT11 is sensitive to power quality. Use the onboard 3.3V rail directly and keep wires short. A noisy supply is the most common cause of inconsistent readings.

---

## 🚀 Getting Started

### 1. Prerequisites

- Xilinx ISE Design Suite (tested) or Vivado
- Nexys 3 board + DHT11 sensor
- USB programming cable

### 2. Clone the Repository

```bash
git clone https://github.com/its-aleezA/fpga-weather-station.git
cd fpga-weather-station
```

### 3. Open in Xilinx ISE

- Create a new project targeting **Spartan-6 XC6SLX16**
- Add all `.v` files from `src/`
- Set `weather_station_top` as the top module

### 4. Configure Pin Constraints

Open `constraints/top.ucf` and verify the pin assignments match your board revision. At minimum, check:
- `dht11_io` → your chosen I/O pin
- 7-segment anodes and cathodes → Nexys 3 standard assignments

### 5. Synthesize, Implement, Program

```
Run Synthesis → Run Implementation → Generate .bit file → Program FPGA
```

Connect the DHT11 after programming. The display should show a reading within one second.

---

## 🗂️ Project Structure

```text
fpga-weather-station/
├── src/
│   ├── weather_station_top.v      # Top-level module
│   ├── DHT11.v                    # Sensor FSM and protocol
│   ├── binarytoBCD.v              # Double-dabble BCD converter
│   ├── BCDto7segment.v            # Segment pattern encoder
│   └── sevenSegDisplay.v          # Display multiplexer
├── constraints/
│   └── top.ucf                    # Pin assignments
├── docs/
│   ├── fpga-weather-station-report.pdf
│   └── Hardware_demonstration.mp4
├── LICENSE
└── README.md
```

---

## 🛠️ Troubleshooting

| Symptom | Likely Cause | Fix |
|---------|-------------|-----|
| No display output | Bad pin mapping or clock issue | Re-check UCF assignments and verify clock routing |
| Readings stuck at `FF` | Sensor communication failure | Check wiring; `0xFF` is the designated error value |
| Display flickering | Refresh rate or timing violation | Adjust multiplexing counter in `sevenSegDisplay.v` |
| Inconsistent humidity/temp | Noisy power supply | Use onboard 3.3V rail, shorten sensor wires |

The LED indicator on the board reflects live data transfer activity — if it's not toggling, the FSM is not completing a read cycle successfully.

---

## 🎯 Potential Extensions

- [ ] Fahrenheit conversion mode
- [ ] LCD display support
- [ ] Wireless data logging (WiFi/Bluetooth add-on)
- [ ] Additional sensors (barometric pressure, ambient light)
- [ ] UART output for PC-side logging

---

## 👤 Author

- **[Aleeza Rizwan](https://github.com/its-aleezA)**
- **[Ayesha Akhtar](https://github.com/AyeshaAkhtar08)**
- **[Aliza Haider](https://github.com/alizahai)**

---

> [!NOTE]
> Built entirely in Verilog without any soft-core processors or vendor IP. The project covers state machine design, hardware timing, sensor interfacing, and display control — a practical end-to-end demonstration of digital design on real hardware.
