# ChargeNG Bridge — Hardware Engineering Specification

> Version 0.2 — April 2026
> Status: Pre-production design
> Applies to: Bridge-Pro v1.0 and Bridge-Home v1.0

---

## 1. Overview

The ChargeNG Bridge is a proprietary ESP32-S3 based hardware module that connects any charging point — from a basic AC socket to an RS485 industrial charger — to the ChargeNG platform. It handles session metering, power monitoring, relay control, socket locking, and real-time telemetry reporting.

Two variants are produced from a shared firmware base:

| Variant | Target | Form Factor | Connectivity | Installation |
|---|---|---|---|---|
| Bridge-Pro | Commercial + semi-commercial hosts (Tier 1 + 2) | DIN rail, industrial | Wi-Fi + SIM (LTE/2G fallback) | Field engineer |
| Bridge-Home | Peer / home hosts (Tier 3) | Compact wall-mount, consumer | Wi-Fi (cellular variant available) | Self-install, app-guided |

**Connectivity philosophy:** Wi-Fi is used when available. The cellular module (SIM7600E, LTE Cat-4) provides automatic fallback when Wi-Fi is not configured or goes offline. This is essential for commercial deployments at fuel stations, roadsides, and car parks where there is no building Wi-Fi. Nigerian networks supported: MTN, Glo, Airtel, 9mobile.

Both variants run identical firmware. Configuration parameters (charger type, CT clamp ratio, relay behaviour, socket lock type) are set during onboarding via the app.

---

## 2. Bridge-Pro — Commercial Variant

### 2.1 Target Use Cases

- Dedicated charging station with 1–20 bays
- RS485 Modbus-capable industrial charger
- Fuel station EV bay
- Hotel, mall, or estate charging bank
- Any commercial host where a field engineer performs installation

### 2.2 Bill of Materials

| # | Component | Part / Description | Qty | Purpose |
|---|---|---|---|---|
| 1 | MCU | Espressif ESP32-S3-WROOM-1 (N16R8) — 16MB flash, 8MB PSRAM | 1 | Main processor |
| 2 | RS485 transceiver | Maxim MAX485 (or compatible SN75176) | 1 | RS485 Modbus to UART bridge |
| 3 | Current transformer input | Burden resistor 33Ω + filter cap 100nF — maps CT clamp output to 0–3.3V ADC | 1 | Non-invasive AC current measurement |
| 4 | Voltage sensing | 2× 470kΩ + 1kΩ resistor divider + 100nF cap — HV-isolated voltage divider for AC sensing | 1 | AC line voltage measurement |
| 5 | Relay output | 10A 240VAC SPDT relay (e.g. HF115F) + flyback diode + NPN drive transistor (2N2222) | 2 | Session power control (main + auxiliary) |
| 6 | Relay driver | ULN2003A darlington array | 1 | GPIO to relay coil drive |
| 7 | Power supply | HLK-PM01 (AC 240V → DC 5V, 600mA) — Hi-Link isolated module | 1 | Mains to 5V for board supply |
| 8 | 3.3V regulator | AMS1117-3.3 LDO + 10µF/100nF bypass caps | 1 | 5V to 3.3V for ESP32 and logic |
| 9 | CT clamp connector | 3.5mm mono jack socket (panel mount) | 1 | Accepts external 100A CT clamp |
| 10 | RS485 terminals | 3-pin screw terminal (A, B, GND) | 1 | RS485 bus connection |
| 11 | Relay output terminals | 6-pin screw terminal block (2× NO/COM/NC) | 1 | Load switching connections |
| 12 | Status LEDs | 3mm LED × 3 (Green/Blue/Red) + 330Ω resistors | 3 | Power, status, fault indication |
| 13 | USB-C connector | USB-C female receptacle (for firmware flash only) | 1 | Factory programming |
| 14 | DIN rail clip | Standard 35mm TS35 DIN rail clip (plastic snap-on) | 1 | Enclosure mounting |
| 15 | Enclosure | Gainta G210 or equivalent ABS DIN rail enclosure (90mm × 65mm × 27mm) | 1 | Mechanical protection |
| 16 | PCB | 2-layer PCB, 80mm × 60mm, 1.6mm FR4 | 1 | Main board |
| 17 | Wi-Fi antenna | PCB trace antenna (ESP32-S3 module internal) | — | Wi-Fi 2.4GHz |
| 18 | CT clamp | YHDC SCT-013-000 (0–100A, 0–50mA output, 3.5mm jack) | 1 | Non-invasive AC current sensing |
| 19 | Cellular module | SIMCom SIM7600E (LTE Cat-4, B1/B3/B8/B28 + 2G fallback) | 1 | Mobile data via MTN/Glo/Airtel/9mobile |
| 20 | SIM card socket | Nano SIM push-pull socket (Molex 67800 or equiv) | 1 | SIM card holder |
| 21 | Cellular power supply | MP2315 (or TPS563201) 5V→3.8V 3A synchronous buck converter | 1 | SIM7600 requires 3.8V, up to 2A peak — LDO would overheat |
| 22 | Cellular antenna connector | U.FL/IPEX receptacle on PCB + SMA pigtail to enclosure panel | 1 | External antenna connection |
| 23 | Cellular antenna | LTE quad-band rubber duck antenna, SMA male, 3dBi | 1 | Mounts on enclosure side panel |
| 24 | SIM7600E decoupling | 100µF electrolytic + 100nF ceramic bulk capacitors on 3.8V rail | — | Absorbs transmit current spikes |

**Estimated unit cost (assembled, OEM order 500+ units): ₦28,000–₦38,000** *(cellular BOM adds ~₦8,000–₦12,000 vs Wi-Fi only)*

### 2.3 Electrical Schematic — Block Description

```
                          240V Mains Input
                                │
                    ┌───────────┼───────────────┐
                    │           │               │
              HLK-PM01       Relay 1          Relay 2
              (5V PSU)    (Load Control)   (Auxiliary)
                    │           │               │
                    │        To Charger       To Load
              AMS1117-3.3
                    │
              ESP32-S3
             ┌──────┴──────────────────────────────────┐
             │  GPIO 4  ─── Relay 1 driver (ULN2003)   │
             │  GPIO 5  ─── Relay 2 driver (ULN2003)   │
             │  GPIO 6  ─── LED Green                  │
             │  GPIO 7  ─── LED Blue                   │
             │  GPIO 8  ─── LED Red                    │
             │  GPIO 9  ─── RS485 TX (via MAX485 DE/RE)│
             │  GPIO 10 ─── RS485 RX                   │
             │  GPIO 11 ─── RS485 DE/RE control        │
             │  ADC1 CH0 ── CT clamp input (3.5mm jack)│
             │  ADC1 CH1 ── Voltage sense divider      │
             │  GPIO 14 ─── SIM7600E UART TX            │
             │  GPIO 15 ─── SIM7600E UART RX            │
             │  GPIO 16 ─── SIM7600E PWR_KEY            │
             │  GPIO 17 ─── SIM7600E RESET              │
             │  GPIO 18 ─── SIM7600E STATUS (input)     │
             │  USB D+/D─ ─ USB-C (flash only)          │
             └──────────────────────────────────────────┘
                    │ UART2
             ┌──────┴──────────┐
             │   SIM7600E      │
             │  LTE Cat-4      ├─── U.FL → SMA → External antenna
             │  3.8V supply    │
             │  Nano SIM slot  │
             └─────────────────┘
```

### 2.4 CT Clamp Wiring

The SCT-013-000 outputs a current proportional to the load. The burden resistor converts this to a measurable AC voltage:

- Burden resistor: 33Ω (maps 0–100A to 0–1.65V AC)
- Bias voltage: 1.65V DC bias via voltage divider (ESP32 ADC reads 0–3.3V)
- Filter cap: 100nF across burden resistor input

**Calibration:** Factory calibration sets a per-unit offset. The firmware stores calibration constants in NVS. Recalibration available via service app.

### 2.5 PCB Layout Requirements

- HLK-PM01 module: minimum 8mm clearance to all other components (high-voltage isolation)
- Relay coils: physical separation from MCU and analog signal traces
- CT clamp input: routed away from switching traces — short, direct path to ADC pin
- Voltage sense divider: located near ADC pin, shielded trace where possible
- USB-C receptacle: accessible via a port hole in the DIN enclosure end cap
- RS485 terminals: clearly labelled (A, B, GND) on silk screen
- Status LEDs: positioned to show through translucent window in enclosure lid
- SIM7600E module: placed on bottom layer, away from relay switching nodes. Minimum 10mm from relay coil
- 3.8V buck converter: placed adjacent to SIM7600E, short wide traces on input and output. 100µF bulk cap within 5mm of SIM7600E VCC pin
- Cellular antenna U.FL connector: near edge of board, direct route to SMA panel connector — keep trace under 30mm, no vias
- Nano SIM socket: placed on PCB edge aligned with SIM access slot in enclosure side panel

### 2.6 Enclosure Specification

| Property | Spec |
|---|---|
| Form factor | DIN rail mount (TS35 / EN50022) |
| Dimensions | 126mm × 65mm × 27mm (7 DIN modules wide) |
| Material | ABS |
| IP rating | IP20 (for indoor distribution board installation) |
| Cable entry | Bottom knockouts for mains, relay, and CT cables |
| LED window | Translucent red strip or 3× clear holes on lid for status LEDs |
| Programming port | USB-C socket flush on end panel |
| SIM access | Sliding door or push-open flap on left side panel — exposes nano SIM socket without opening enclosure |
| Cellular antenna | SMA female bulkhead on right side panel — rubber duck antenna screws on externally |
| Colour | Dark grey (RAL 7043) |

### 2.7 Testing Requirements (Production)

Each unit must pass the following before leaving the factory:

| Test | Method | Pass Criterion |
|---|---|---|
| Power-on test | Apply 5V via USB | LEDs cycle, ESP32 boots, Wi-Fi initialises |
| Firmware flash | Factory flash via USB-C UART | Firmware version confirmed over serial |
| Relay test | Send MQTT command | Relay 1 and 2 click, continuity confirmed |
| CT clamp test | Apply calibration load (10A at 240V) | ADC reading within ±3% of expected |
| Voltage sense test | Apply 240V (via isolation transformer) | Voltage reading within ±2% of expected |
| RS485 loopback test | Loopback A↔B | Echo test passes |
| OTA readiness | Connect to test Wi-Fi, trigger test OTA | Firmware updates successfully |
| Heartbeat test | Monitor MQTT broker | Bridge publishes heartbeat within 60s |
| Cellular power-on | Assert SIM7600E PWR_KEY | Module responds to AT command within 5s |
| SIM detection | Insert test SIM, AT+CIMI | IMSI returned — SIM read confirmed |
| Network registration | AT+CREG? | Registered on home or roaming network |
| Cellular data | Send MQTT heartbeat via cellular (Wi-Fi disabled in test) | Heartbeat received at broker |
| Signal strength | AT+CSQ | RSSI ≥ 10 (−93 dBm minimum) in factory test environment |

---

## 3. Bridge-Home — Consumer Variant

### 3.1 Target Use Cases

- Homeowner with home charging socket (Type 2 or standard 240V socket)
- Self-install — no engineer visit required
- App-guided Wi-Fi provisioning
- Optional: RS485 connection to home inverter for solar surplus detection

### 3.2 Design Principles

1. **Consumer-safe** — no exposed HV terminals. All mains connections are internal and pre-wired at the factory or via an IEC cable set.
2. **Self-installable** — QR code on device, app guides user through Wi-Fi setup and charging socket connection in under 10 minutes.
3. **Compact** — can sit on a shelf, mount on a wall, or live in a weatherproof box outdoors.
4. **Solar-aware** — optional RS485 port to connect to the home inverter (DEYE, Growatt, Voltronic, etc.) and read real-time generation data.
5. **Cellular variant available** — Bridge-Home Cellular (Bridge-Home-C) adds a SIM7600E module and nano SIM slot for locations without stable home Wi-Fi. Same PCB, slightly larger enclosure, SMA antenna stub on side. Onboarding uses BLE provisioning with APN configuration instead of Wi-Fi credentials.

### 3.3 Bill of Materials

| # | Component | Part / Description | Qty | Purpose |
|---|---|---|---|---|
| 1 | MCU | Espressif ESP32-S3-WROOM-1 (N16R8) | 1 | Main processor |
| 2 | Current transformer input | Burden resistor 22Ω + filter cap 100nF | 1 | AC current sensing (up to 32A) |
| 3 | Relay / contactor output | 16A 240VAC SPDT relay (HF115F or equiv) + driver | 1 | Charging socket power control |
| 4 | Socket lock output | 5V/12V signal output (open collector) | 1 | Drives electronic socket lock |
| 5 | RS485 interface (optional) | MAX485 transceiver | 1 | Inverter Modbus communication |
| 6 | Power supply | 5V 1A USB-C power input (via external USB-C charger) | 1 | Board power |
| 7 | 3.3V regulator | AMS1117-3.3 + bypass caps | 1 | 5V to 3.3V |
| 8 | CT clamp connector | 3.5mm mono jack socket | 1 | Accepts 32A CT clamp |
| 9 | Status LED ring | WS2812B addressable RGB LED ring (8 LED) or 3× discrete LEDs | 1 | User-visible session status |
| 10 | Setup button | 6mm tactile push button | 1 | Wi-Fi reset / setup mode |
| 11 | QR code label | Printed on device — links to app onboarding flow | 1 | Self-setup |
| 12 | Enclosure | Custom ABS box 100mm × 80mm × 40mm, wall-mount keyholes | 1 | Consumer-friendly housing |
| 13 | USB-C port | USB-C receptacle (power input + firmware flash) | 1 | Power + programming |
| 14 | CT clamp | YHDC SCT-013-000 (0–32A variant, 3.5mm jack) | 1 | Non-invasive AC current sensing |
| 15 | PCB | 2-layer PCB, 80mm × 55mm | 1 | Main board |

**Estimated unit cost (assembled, OEM order 500+ units): ₦12,000–₦16,000**
**Target retail price to peer hosts: ₦18,000–₦25,000**

### 3.4 Socket Lock Mechanism

The Bridge-Home includes a dedicated output line for controlling an electronic lock on the charging cable socket. When a paid session is active:

1. Platform sends `session_start` command to Bridge via MQTT
2. Bridge energises the relay (power to charger) AND asserts the socket lock signal
3. Socket lock pin holds the Type 2 latch or energises a secondary solenoid lock on the socket
4. Host cannot physically disconnect the cable without ending the session in the app
5. If session is ended normally → relay off → lock releases
6. If internet drops for > 5 minutes during a session → Bridge releases lock and ends session locally, logs event

**Socket lock compatibility:**
- Type 2 socket with motorised lock (e.g. Phoenix Contact EV-T2M3SEQ4 or similar): lock pin directly drives the socket's internal lock signal
- Standard 240V socket with external cable lock: Bridge drives a 12V solenoid padlock through the open-collector output

### 3.5 App-Guided Onboarding Flow

1. Host downloads ChargeNG app → selects "Become a Host" → "Bridge-Home"
2. App shows: "Scan the QR code on your Bridge" → host scans → device ID registered to account
3. App shows: "Plug Bridge into USB-C power" → Bridge boots → LED pulses white (setup mode)
4. App initiates BLE provisioning: sends Wi-Fi SSID + password to Bridge over BLE
5. Bridge connects to Wi-Fi → connects to ChargeNG MQTT → publishes registration heartbeat
6. App shows: "Now clip the CT clamp around the live wire going to your charger socket"
7. Platform triggers a test pulse on the relay: "We've sent a test signal. Did your charger socket switch on for 2 seconds?"
8. Host confirms → calibration complete
9. App asks: "Do you have a solar inverter? (optional)" → if yes, guides RS485 connection and inverter model selection
10. Host sets pricing (₦/kWh), availability hours, and listing description
11. Listing goes live on ChargeNG map

No engineer visit. No phone call. Full verification via Bridge telemetry.

### 3.6 Solar Inverter Integration (Optional)

Supported inverters (same list as PropertyCore):

| Brand | Protocol | Notes |
|---|---|---|
| DEYE / Sunsynk | Modbus RTU (RS485) | Register map well-documented |
| Growatt | Modbus RTU (RS485) | Standard register layout |
| Voltronic / Axpert | Modbus RTU or USB serial | Common in Nigerian market |
| Victron | VE.Direct or Modbus TCP | Premium installations |
| Sofar | Modbus RTU (RS485) | Growing Nigeria market share |

**Registers read:**
- PV input power (W) — current solar generation
- Battery SOC (%) — how full the battery is
- Load power (W) — current home consumption
- Grid feed-in (W) — any export to grid (rare in Nigeria)
- Calculated surplus = PV power − Load power

**Surplus-based availability logic:**
```
if pv_power - load_power > surplus_threshold:  # e.g. 2000W surplus
    if battery_soc > soc_floor:                 # e.g. battery > 60%
        set_listing_available()
else:
    if active_session:
        # Don't cut mid-session — let it complete
        pass
    else:
        set_listing_unavailable()
```

Both `surplus_threshold` and `soc_floor` are configurable by the host in the app.

---

## 4. Firmware Architecture

Both Bridge variants run the same ESP-IDF + FreeRTOS firmware. Configuration is stored in NVS (non-volatile storage) and set during onboarding.

### 4.1 Task Structure

| FreeRTOS Task | Priority | Stack | Function |
|---|---|---|---|
| `mqtt_task` | High | 8KB | Maintains MQTT connection, publishes telemetry, receives commands |
| `metering_task` | High | 4KB | Reads ADC (CT clamp + voltage), calculates W and kWh |
| `relay_task` | High | 2KB | Controls relay and socket lock output based on session state |
| `connectivity_task` | High | 6KB | Manages Wi-Fi / cellular switchover. Monitors link health, triggers failover |
| `cellular_task` | Medium | 6KB | AT command driver for SIM7600E — registration, data context, signal monitoring |
| `modbus_task` | Medium | 4KB | RS485 Modbus polling of inverter registers (Bridge-Home only) |
| `ota_task` | Low | 8KB | Checks for and applies OTA firmware updates |
| `heartbeat_task` | Low | 2KB | Publishes heartbeat every 30 seconds |
| `provision_task` | Low | 4KB | BLE Wi-Fi provisioning (runs only in setup mode) |

### 4.2 MQTT Topic Structure

See `TECHNICAL.md` for full MQTT topic tree.

### 4.3 Session State Machine

```
        [IDLE]
           │
    Payment confirmed
    (platform → Bridge)
           │
           ▼
      [STARTING]  ── relay energised, lock asserted
           │
     CT confirms current flow
           │
           ▼
      [ACTIVE] ─────────── telemetry published every 10s
           │
     session_stop command OR
     driver unplugs OR
     internet timeout
           │
           ▼
      [STOPPING] ── relay de-energised, lock released
           │
    Final kWh logged
           │
           ▼
        [IDLE]
```

**Fault states:**
- `FAULT_NO_CURRENT` — relay on but no CT reading after 30s → session aborted, alert published
- `FAULT_OVERHEAT` — temperature sensor > 70°C (Bridge-Pro only) → relay off, alert published
- `FAULT_INTERNET_LOSS` — MQTT disconnected for > 5 minutes mid-session → session ended locally, synced on reconnect

### 4.4 NVS Configuration Keys

| Key | Type | Description |
|---|---|---|
| `device_id` | string | Factory-assigned UUID |
| `charger_type` | uint8 | 0=relay, 1=RS485 Modbus, 2=OCPP passthrough |
| `ct_ratio` | float | CT clamp calibration ratio |
| `ct_offset` | float | CT clamp zero-current offset |
| `volt_cal` | float | Voltage divider calibration constant |
| `relay_pins` | uint8 × 2 | GPIO pins for relay 1 and 2 |
| `lock_pin` | uint8 | GPIO pin for socket lock output |
| `mb_slave_addr` | uint8 | Modbus address of connected charger or inverter |
| `mqtt_broker` | string | MQTT broker URL |
| `mqtt_port` | uint16 | Default 8883 (TLS) |
| `surplus_threshold` | uint16 | Minimum surplus W before listing is opened (Bridge-Home solar mode) |
| `soc_floor` | uint8 | Minimum battery SOC % before listing is opened |
| `conn_mode` | uint8 | 0=Wi-Fi only, 1=Cellular only, 2=Wi-Fi primary + cellular fallback (default) |
| `cell_apn` | string | APN string for SIM — set by onboarding app or auto-detected from IMSI |
| `cell_apn_user` | string | APN username (blank for most Nigerian networks) |
| `cell_apn_pass` | string | APN password (blank for most Nigerian networks) |
| `sim_pin` | string | SIM PIN if enabled (blank if PIN disabled — recommended) |
| `cell_roaming` | uint8 | 0=home network only, 1=allow roaming (default 0) |

### 4.5 Connectivity Management

The firmware implements a connectivity manager that handles Wi-Fi and cellular as a priority stack. This ensures the Bridge always has the best available connection without manual intervention.

**Priority order:**
1. Wi-Fi (lower cost per byte, higher bandwidth — used for OTA)
2. Cellular (always-available fallback — MQTT and telemetry only)
3. Offline mode (local flash log — syncs when either link restores)

**Failover logic:**
```
On boot:
  if wifi_ssid configured:
    attempt Wi-Fi connection (30s timeout)
    if connected → use Wi-Fi, keep cellular on standby
    if failed → attempt cellular
  else:
    go straight to cellular

During operation:
  every 60s: check active link health (ping MQTT broker)
  if Wi-Fi drops:
    attempt Wi-Fi reconnect (3 attempts, 10s each)
    if fails → switch to cellular
    continue Wi-Fi reconnect attempts in background
  if cellular drops:
    attempt cellular re-registration
    if both down → offline mode

OTA updates:
  always use Wi-Fi for OTA if available
  cellular OTA blocked by default (large binary, data cost)
  platform can override: force_ota_cellular flag in OTA command
```

**APN auto-detection:**
The firmware reads the SIM IMSI on boot and looks up a compiled-in APN table:

| Network | MCC-MNC | APN | Username | Password |
|---|---|---|---|---|
| MTN Nigeria | 621-30 | internet | — | — |
| Glo Nigeria | 621-50 | gloflat | — | — |
| Airtel Nigeria | 621-20 | internet | — | — |
| 9mobile Nigeria | 621-60 | default | — | — |

If IMSI matches a known network, APN is set automatically. Engineer or host can override via app if auto-detection fails (roaming SIM, MVNO, corporate APN).

**Signal quality reporting:**
The Bridge reports cellular signal strength (RSSI, RSRQ, network type: LTE/2G) in every heartbeat when on cellular. Platform flags units with consistently poor signal for site survey. Engineer can reposition antenna or switch to Wi-Fi if signal is marginal.

---

### 4.6 OTA Update Process

1. Bridge publishes heartbeat with current firmware version
2. Platform checks version against current release in OTA registry
3. If update available, platform publishes `ota_url` to Bridge's command topic
4. Bridge downloads firmware binary from HTTPS URL (TLS, certificate pinned)
5. Writes to OTA partition (ESP32 dual-partition OTA layout)
6. Verifies SHA256 hash before committing
7. Reboots into new firmware
8. Publishes new version in next heartbeat — platform confirms update complete

---

## 5. Production Strategy

### 5.1 PCB Fabrication

| Parameter | Specification |
|---|---|
| Board layers | 2-layer |
| Substrate | FR4, 1.6mm |
| Copper weight | 1oz (35µm) top and bottom |
| Minimum trace width | 0.3mm signal, 1.5mm power |
| Minimum via | 0.3mm drill, 0.6mm pad |
| Surface finish | HASL (lead-free) or ENIG |
| Solder mask | Green (Bridge-Pro), White (Bridge-Home) |
| Silkscreen | Both sides — component labels and version marking |
| Panelisation | 4-up panel for assembly efficiency |
| Fab | JLCPCB or PCBWay (China) — well-established quality for these specs |

### 5.2 Assembly Strategy

**Phase 1 (0–500 units): Manual assembly + reflow**
- PCB ordered bare from fab (JLCPCB)
- SMD components placed manually or by JLCPCB SMT service
- Through-hole components (terminals, jacks, relays) hand-soldered
- HLK-PM01 module soldered and conformal-coated
- ESP32-S3 module soldered last (after reflow)

**Phase 2 (500+ units): Full PCBA at contract manufacturer**
- Full turnkey assembly at JLCPCB or Seeed Fusion PCBA
- Pick-and-place for all SMD
- Wave solder for through-hole
- Post-assembly AOI (automated optical inspection)
- In-circuit test fixture for electrical validation

### 5.3 Firmware Flashing Strategy

- Factory flash via USB-C UART bootloader (GPIO0 pulled low for boot mode)
- Flash script: `esptool.py` commands in a batch production script
- Each unit flashed with: bootloader, partition table, application firmware, factory NVS partition (device_id assigned at flash time)
- Device ID generated as UUIDv4 and registered in ChargeNG device registry at flash time
- QR code label printed with device ID and provisioning URL — applied to unit after flash verification

### 5.4 Sourcing Strategy (Nigeria Context)

| Component | Source | Notes |
|---|---|---|
| ESP32-S3-WROOM-1 | Mouser / LCSC / Taobao | Stock in China, import by air for Phase 1 |
| HLK-PM01 PSU | LCSC / Hi-Link direct | Genuine part critical — copies are fire hazards |
| MAX485 | LCSC | Standard CMOS part, widely stocked |
| HF115F relay | LCSC | Common, confirm 240VAC rating |
| SCT-013-000 CT clamp | YHDC direct / Taobao | Shipped with unit in Box |
| DIN enclosure | Gainta, Bud Industries, or Chinese equiv | Sample before committing to bulk |
| PCB fabrication | JLCPCB (China) | 5-day turnaround, affordable |
| Assembly | JLCPCB PCBA or local EMS | Evaluate local EMS for Phase 2 |

**Import route:** Air freight (DHL/FedEx) for components, sea for bulk enclosures. Clear customs through Lagos or Abuja. Use a licensed customs agent.

### 5.5 Quality Control

| Stage | QC Action |
|---|---|
| Incoming inspection | Sample check on CT clamps and relays for correct rating |
| Post-assembly | Visual inspection, power-on test, firmware flash verification |
| Production test | Automated test jig: relay actuation, CT clamp reading, RS485 loopback, MQTT connect |
| Pre-shipment | 100% power-on test, sample 5% for full functional test |

---

## 6. Certification and Compliance

### 6.1 Required Certifications (Nigeria)

| Certification | Body | Requirement |
|---|---|---|
| NAFDAC / SON type approval | Standards Organisation of Nigeria (SON) | Required for electronic equipment sold in Nigeria |
| NEMSA approval | Nigerian Electricity Management Services Authority | Required for EV charging equipment connected to mains |
| CE marking (optional but recommended) | European conformity | Accepted by Nigerian importers as quality signal |
| FCC / IC (optional) | US / Canada radio | Not required for Nigeria, but some OEM boards carry this |

### 6.2 Safety Standards to Target

| Standard | Area |
|---|---|
| IEC 61851-1 | EV conductive charging — general requirements |
| IEC 62955 | Residual direct current monitoring device (for AC EV charging) |
| IEC 62196-2 | EV plugs, socket-outlets, connectors — Type 2 interface |
| IEC 60950-1 / IEC 62368-1 | Safety for IT and audio/video equipment (covers ESP32 module) |
| ANSI/ISA-12.12 | Electrical equipment for hazardous areas (if outdoor deployment) |

### 6.3 Electrical Safety Notes

- HV mains section (>50VAC) must be physically separated from low-voltage section on PCB
- Creepage and clearance to IEC 60664-1 for 300V working voltage: minimum 3mm clearance, 6mm creepage
- HLK-PM01 is pre-certified — do not modify or remove the isolation barrier
- All relay outputs must be rated for the maximum load (10A 240VAC for Bridge-Pro)
- Units deployed outdoors must use an external IP65 enclosure — Bridge enclosures are IP20

---

## 7. Field Installation — Bridge-Pro

### 7.1 Tools Required

- Flat head and Phillips screwdrivers
- Wire stripper and crimping tool
- Multimeter
- Clamp meter (for CT verification)
- Laptop or tablet with ChargeNG engineer app

### 7.2 Installation Steps

1. **Site survey**: Confirm mains supply voltage (220–240VAC), circuit breaker rating, charger type, available DIN rail space in distribution board
2. **Power isolation**: Isolate the circuit feeding the charger at the MCB before any work
3. **Bridge-Pro mounting**: Snap Bridge-Pro onto DIN rail in distribution board
4. **Mains power connection**: Connect 240V live and neutral to HLK-PM01 input terminals
5. **Relay wiring**: Route charger supply cable through Bridge-Pro relay output terminals (break the live, not neutral)
6. **CT clamp**: Clip SCT-013-000 around the live conductor of the charger supply cable. Connect 3.5mm jack to Bridge-Pro
7. **RS485 connection** (if applicable): Connect A, B, GND from charger RS485 port to Bridge-Pro terminal block
8. **Power on**: Restore MCB. Bridge-Pro LEDs should cycle (boot sequence) then settle to slow green pulse (online, idle)
9. **Engineer app commissioning**: Scan Bridge QR code in engineer app → select charger type → run relay test → confirm CT reading → set station configuration → submit
10. **Verification**: Platform confirms Bridge is online and publishing telemetry. Station listing updated to live.

### 7.3 Troubleshooting Guide

| Symptom | Likely Cause | Action |
|---|---|---|
| No LEDs on power-up | HLK-PM01 not receiving mains | Check mains connections and MCB |
| Red LED solid | MQTT connection failed | Check Wi-Fi credentials, router signal in DB |
| CT reading zero during active session | CT clamp not installed or loose | Re-clip CT around correct conductor |
| Relay clicks but charger doesn't start | Relay wiring incorrect | Verify relay terminals on live conductor |
| RS485 communication error | Wrong baud rate or slave address | Check charger manual, update in engineer app |

---

## 8. Version History

| Version | Date | Changes |
|---|---|---|
| 0.1 | April 2026 | Initial document — Bridge-Pro and Bridge-Home specs, firmware architecture, production strategy || 0.2 | April 2026 | Added cellular (SIM7600E LTE) to Bridge-Pro — BOM, schematic, PCB layout, enclosure, testing. Added Bridge-Home Cellular variant. Added connectivity management section with Wi-Fi/cellular failover logic and Nigerian APN table. Updated firmware task structure and NVS config keys. |
---

*See also: [CONCEPT.md](CONCEPT.md) — Platform concept and business model | [TECHNICAL.md](TECHNICAL.md) — Software architecture and API specification*
