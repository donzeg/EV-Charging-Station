# ChargeNG — Full Concept Document

> Version 0.3 — April 2026  
> Status: Concept / Pre-build  
> Market: Nigeria (Abuja, Lagos, Port Harcourt, Kano, Kaduna)

---

## 1. Vision Statement

Build the **dominant EV charging network platform for Nigeria** — an open marketplace where any person, business, or organisation with a charging point and available power can become a charging host, and any EV driver can find and pay for a charge at the nearest available host, wherever they are in the city.

ChargeNG is three things working together:
- **ChargeNG Network** — the open marketplace connecting drivers with every category of charging host
- **ChargeNG Bridge** — proprietary hardware deployed at host locations that brings any charger online, enables automated session management, and provides real-time monitoring
- **ChargeNG OS** — the firmware running on the Bridge that handles metering, session control, and live reporting to the platform

The model is commission-based: free to list, platform earns on every transaction it facilitates. Hosts gain digital presence, payment infrastructure, and automated session management. Drivers gain access to the largest verified charging network in Nigeria.

ChargeNG does not own charging hardware. It owns the **network layer** — the data, the relationships, and the transaction infrastructure between every host and every driver.

### The Core Insight

Nigeria has a unique power dynamic that makes ChargeNG more powerful here than anywhere else in the world. Millions of homes and businesses have invested in solar + inverter systems. Many generate significantly more power than they consume during daylight hours. That surplus power currently earns nothing — it goes to battery, tops out, and is wasted.

ChargeNG turns that surplus into income. A homeowner with a 10kW solar system and a home charging point can list on ChargeNG, install a Bridge, and earn money from drivers who need a charge. They set their price. The platform handles payment, metering, and remittance. The homeowner earns passively from power they were already generating.

This creates a charging network that no company could build top-down. It grows organically with every solar installation in every residential neighbourhood in Nigeria.

---

## 2. Market Context

### EV Adoption in Nigeria (2025–2026)
- High-income residents in Abuja and Lagos are buying EVs in increasing numbers
- Government fleet electrification programmes are beginning
- Chinese EVs (BYD, Chery, GAC) are making EVs accessible at lower price points
- Charging infrastructure is being set up by entrepreneurs, fuel stations, hotels, estates, and malls
- No dominant platform exists — the market is fragmented and early

### Target Cities (Phased)

| Phase | Cities | Rationale |
|---|---|---|
| Phase 1 | Abuja | Highest concentration of early EV adopters. Highest income density. |
| Phase 2 | Lagos | Largest city. Longest driving distances. Highest overall EV volume. |
| Phase 3 | Port Harcourt | Oil sector wealth. Corporate fleets. Strong purchasing power. |
| Phase 4 | Kano | Northern commercial hub. Growing middle class. Fleet opportunity. |
| Phase 5 | Kaduna | Industrial base. Government fleets. Regional expansion anchor. |

### The Gap

| Problem | Impact |
|---|---|
| No central directory of charging locations | Drivers cannot find where to charge |
| Pricing is opaque and inconsistent | Drivers cannot compare or plan |
| No way to check real availability remotely | Wasted trips to occupied or broken stations |
| Station operators have no payment tooling | Cash only, no digital records, no customer reach |
| No trust layer between driver and operator | Hesitation to use unfamiliar stations |
| Charger faults go undetected for days | Lost revenue for operators, frustrated drivers |
| No standardised session data | Operators cannot manage their business intelligently |
| Homeowners with solar surplus have no way to monetise excess power | Wasted energy, missed income opportunity |

---

## 3. Host Types — The Three-Tier Network

ChargeNG is not limited to commercial charging stations. Any entity with a charger and available power can become a ChargeNG host. This three-tier model is what makes the ChargeNG network uniquely large and uniquely Nigerian.

### Tier 1 — Commercial Hosts (Charging Station Operators)

Purpose-built charging infrastructure. This is what most EV charging platforms only support.

| Example | Typical Setup | Charger Power |
|---|---|---|
| Dedicated EV charging station | 4–20 charger bays, commercial grade | 7.4kW–50kW+ |
| Fuel station adding EV bays | 2–4 bays alongside pumps | 7.4kW–22kW |
| Mall / shopping centre | Parking lot chargers | 7.4kW–22kW |
| Hotel or estate charging bank | 4–12 bays for guests/residents | 7.4kW–22kW |

**Bridge type:** Bridge-Pro (DIN rail, RS485, full commercial spec)  
**Onboarding:** Field engineer visit, full Bridge installation, operator dashboard

---

### Tier 2 — Semi-Commercial Hosts (Businesses with a Charging Point)

Businesses that have added EV charging as an amenity or side service — not their primary business, but they have power, they have a charger, and they want to earn from it.

| Example | What They Have | Their Motivation |
|---|---|---|
| Restaurant | 1–2 chargers in car park | Attract EV-driving customers, earn during their meal |
| Church / mosque | Charger in compound | Earn during service hours (predictable solar surplus time) |
| Office building | Charger in car park | Serve staff and visitors, earn on weekends |
| Gym / sports complex | 2–4 chargers | Premium amenity, passive income |
| Supermarket / pharmacy | 1–2 chargers | Footfall + passive income |
| Workshop / mechanic | Charger on premises | Serve EV owners specifically |

**Bridge type:** Bridge-Pro or Bridge-Home depending on installation  
**Onboarding:** Self-service registration + field engineer Bridge installation  
**Key feature:** Host can set "charging hours" — only listed as available during business hours or when solar is active

---

### Tier 3 — Peer Hosts (Individuals with Home Charging)

Private individuals who have a home charging point and want to offer it as a service. This tier is what makes ChargeNG's network grow faster than any competitor could match.

| Profile | What They Have | Their Motivation |
|---|---|---|
| Solar homeowner | 5–15kW solar system, excess daytime power, Type 2 socket in garage or compound | Earn from power they're already generating |
| Inverter homeowner | Large battery bank, charging socket | Monetise battery capacity during low personal-use hours |
| EV early adopter | Home charger already installed | Earn from it when not charging their own car |
| Estate resident with compound | Space and power supply | Supplemental income |

**Bridge type:** Bridge-Home (compact, consumer-friendly, self-installable)  
**Onboarding:** App-guided self-install. ChargeNG team verifies remotely via Bridge telemetry.  
**Key feature:** Host controls availability via app — one tap to open/close to drivers. Bridge locks the socket during active sessions so the host cannot accidentally unplug a paying driver.

---

### Why Three Tiers Changes Everything

| Network Type | Stations | Spread |
|---|---|---|
| Commercial only (competitors) | Tens | Major intersections and malls only |
| Commercial + Semi-commercial | Hundreds | Major and secondary areas |
| Commercial + Semi-commercial + Peer | **Thousands** | **Every neighbourhood in every city** |

A driver running low in a residential area at 2pm on a Sunday will never find a commercial charging station nearby. They may find three ChargeNG peer hosts within 500 metres — all with solar surplus and nothing else to do with their power.

---

## 4. Platform Architecture

ChargeNG is a three-layer platform: hardware at the station, software in the cloud, apps for drivers and operators.

```
+------------------------------------------------------------------+
|                        ChargeNG Platform                          |
|                                                                    |
|  +--------------+   +-------------------+   +-----------------+  |
|  |  Driver App  |   | Operator Dashboard|   |  Operator App   |  |
|  |  (Flutter)   |   |  (React Web)      |   |  (Flutter)      |  |
|  +------+-------+   +--------+----------+   +-------+---------+  |
|         |                    |                       |             |
|         +--------------------+-----------------------+             |
|                              |                                     |
|         +--------------------------------------------+            |
|         |           ChargeNG Backend API             |            |
|         |   Node.js . PostgreSQL . Paystack           |            |
|         |   WebSockets . OCPP Server . MQTT Broker    |            |
|         +------------------+--------------------------+            |
+-----------------------------+--------------------------------------+
                              | (internet)
             +----------------+--------------+
             |                |              |
    +--------+---+  +---------+--+  +--------+--------+
    | ChargeNG   |  | ChargeNG   |  | Smart Charger   |
    | Bridge     |  | Bridge     |  | (OCPP native)   |
    | (ESP32)    |  | (ESP32)    |  |                 |
    +-----+------+  +-----+------+  +-----------------+
          |               |
   +------+--+      +------+--+
   |  Dumb   |      |  RS485  |
   | Charger |      | Charger |
   +---------+      +---------+
```

---

## 4. ChargeNG Bridge — Hardware Module

The ChargeNG Bridge is a proprietary ESP32-based hardware module deployed at every registered charging station. It brings any charger online — regardless of whether that charger has built-in connectivity.

A ChargeNG field engineer installs the Bridge at the station during onboarding. From that point the charger is a live, monitored node on the ChargeNG network.

### Why This Matters

Most charging stations in Nigeria today are **dumb chargers**: simple AC sockets with a relay and an indicator light. No Wi-Fi, no data, no intelligence. Without the Bridge these stations can only appear in ChargeNG as a static listing with manually toggled availability.

With the Bridge a dumb charger becomes:
- Real-time online / offline status
- Session start / stop triggered automatically on payment confirmation
- Actual kWh metering per session
- Fault detection (charger tripped, breaker off, no power)
- Temperature monitoring (thermal fault early warning)

### Bridge Connectivity Options

| Charger Type | Bridge Connection | Method |
|---|---|---|
| Dumb AC charger (most common in Nigeria) | CT clamp + relay | Current clamp measures draw; relay controls power |
| RS485 Modbus charger (industrial) | RS485 serial | Modbus register read/write — same as inverter integration |
| OCPP-capable smart charger | Wi-Fi / Ethernet | Charger connects directly to ChargeNG OCPP Central System |
| DC fast charger | RS485 or CAN bus | Model-specific integration |

### Bridge Hardware Specification

| Component | Specification |
|---|---|
| MCU | ESP32-S3 |
| Firmware | ESP-IDF + FreeRTOS |
| Primary connectivity | Wi-Fi 802.11 b/g/n |
| Cellular connectivity | SIM7600E — LTE Cat-4, B1/B3/B8/B28 + 2G fallback (MTN, Glo, Airtel, 9mobile) |
| SIM slot | Nano SIM (Bridge-Pro standard; Bridge-Home Cellular variant) |
| Failover logic | Wi-Fi primary → cellular fallback → offline local logging |
| RS485 interface | MAX485 transceiver |
| CT clamp input | Non-invasive current transformer (100A Bridge-Pro / 32A Bridge-Home) |
| Relay output | 10A / 240V (for simple charger control) |
| Voltage sensing | AC voltage divider (240V sensing) |
| Power supply | 5V from DIN rail PSU (Bridge-Pro) / USB-C (Bridge-Home) |
| Enclosure | DIN rail mount IP20 (Bridge-Pro) / compact wall-mount (Bridge-Home) |
| OTA updates | Via ChargeNG platform (Wi-Fi preferred; cellular OTA on command) |

### Bridge Firmware Capabilities
- Connects to ChargeNG MQTT broker on startup
- Reports real-time: power (W), energy (kWh), voltage, current, session state
- Receives commands: start session, stop session, reboot
- Heartbeat every 30 seconds — platform marks charger offline if heartbeat missed
- Local flash logging if internet drops — syncs on reconnect
- OTA firmware updates pushed from platform

### OCPP Support
For chargers that are already OCPP-capable (Wallbox, ABB, Schneider):
- ChargeNG backend runs an **OCPP 1.6J Central System**
- Smart charger connects directly to ChargeNG OCPP endpoint
- No Bridge needed — the charger IS the Bridge
- Full session control, metering, and fault reporting natively

### What the Bridge Changes for the Business
Without Bridge: ChargeNG is a listing and payment app — useful but replaceable.
With Bridge: ChargeNG is the **operating infrastructure** of every registered charging station. Operators cannot easily switch platforms without physically removing the Bridge. The hardware creates lock-in through genuine value, not contractual obligation.

---

## 5. ChargeNG Bridge — Hardware Variants

Two hardware variants serve the different host tiers. Same firmware core, same platform integration — different form factor and installation method.

### Bridge-Pro (Commercial + Semi-Commercial Hosts)

For Tier 1 and Tier 2 hosts. Installed by a ChargeNG field engineer.

| Component | Specification |
|---|---|
| MCU | ESP32-S3 |
| Primary connectivity | Wi-Fi 802.11 b/g/n |
| Cellular connectivity | SIM7600E — LTE Cat-4, B1/B3/B8/B28 + 2G fallback |
| SIM slot | Nano SIM (standard on Bridge-Pro) |
| RS485 interface | MAX485 transceiver |
| CT clamp input | Non-invasive CT (up to 100A) |
| Relay output | 10A / 240V |
| Voltage sensing | AC voltage divider |
| Power supply | 5V DIN rail PSU |
| Enclosure | DIN rail mount, IP20 |
| OTA updates | Via ChargeNG platform |

### Bridge-Home (Peer Hosts / Home Installations)

For Tier 3 hosts. Designed for self-installation by a homeowner. No field engineer required — the app guides the host through the setup process, and the platform verifies the installation automatically via Bridge telemetry.

| Component | Specification |
|---|---|
| MCU | ESP32-S3 |
| Primary connectivity | Wi-Fi 802.11 b/g/n |
| Cellular connectivity | Optional — Bridge-Home Cellular (Bridge-Home-C) SKU adds SIM7600E |
| CT clamp input | Non-invasive CT (up to 32A — standard home charger) |
| Relay / contactor output | Controls the charging socket |
| Socket lock signal | Output to electronic lock — prevents host from unplugging during paid session |
| Status LED ring | Green = available, Blue = session active, Red = fault |
| Power supply | USB-C (5V) — plugs into any socket |
| Enclosure | Compact wall-mount box, consumer-friendly |
| Setup | QR code scan → app-guided Wi-Fi provisioning → Bridge registers on platform |
| OTA updates | Via ChargeNG platform |

**The socket lock is a critical trust feature.** During an active paid session, the Bridge sends a signal to an electronic lock on the charging cable outlet. The host physically cannot unplug the driver's car without ending the session in the app — which triggers the payment completion and refund process. This protects the driver and eliminates the most obvious fraud vector.

### Bridge Firmware Capabilities (Both Variants)
- Connects to ChargeNG MQTT broker on startup
- Reports real-time: power (W), energy (kWh), voltage, current, session state
- Receives commands: start session, stop session, reboot
- Heartbeat every 30 seconds — platform marks charger offline if missed
- Local flash logging during internet outage — syncs on reconnect
- OTA firmware updates from platform
- Solar surplus detection (optional): reads from home inverter via Modbus or CT — can auto-set availability based on real-time solar generation

### Solar Surplus Integration (Bridge-Home)

This is a uniquely Nigerian feature. The Bridge-Home can be configured to:
- Read the homeowner's inverter via RS485 (same register map as PropertyCore inverter integration)
- Monitor real-time solar generation vs home consumption
- Calculate available surplus power
- **Automatically set the ChargeNG listing as available when surplus exceeds a threshold** (e.g., solar generating 6kW, home using 2kW = 4kW available → Bridge-Home marks listing available at 3.5kW)
- **Automatically close the listing when surplus drops** (cloud cover, evening, AC turned on) → listing goes offline, no new sessions start

The homeowner does nothing. The platform intelligently opens and closes their listing based on real power availability. Drivers always find accurate availability. Hosts never accidentally offer power they don't have.

---

## 6. Business Model

### Core Revenue: Commission on Transactions

The platform earns **7% commission** on every charging session paid through the app.

Example transaction:
- Driver pays N3,500 for a charging session
- ChargeNG takes 7% = N245
- Station operator receives N3,255 (remitted weekly)

### Commission by Host Tier

| Host Tier | Commission | Rationale |
|---|---|---|
| Tier 1 — Commercial operators | 7% | Standard rate |
| Tier 2 — Semi-commercial businesses | 7% | Standard rate |
| Tier 3 — Peer / home hosts | 10% | Higher service level — platform handles all trust, payment, dispute resolution |
| Corporate / fleet accounts | 5% | High volume, predictable revenue |
| Large operators (hotel chains, estate banks) | Negotiated flat-rate | Volume discount |

### Why Peer Hosts Earn Less Per Transaction but the Platform Earns More

A peer host charging ₦1,500 for a 2-hour home session at 10% commission earns ₦150 per transaction for ChargeNG. That seems small. But if ChargeNG has 5,000 peer hosts across 5 cities each doing 2 sessions per day:

**5,000 hosts × 2 sessions × ₦1,500 avg × 10% = ₦1,500,000/day from peer hosts alone.**

This is the network effect. Each solar homeowner who joins adds permanent capacity to the network at zero cost to ChargeNG.

### Additional Revenue Streams

| Stream | Model | Phase |
|---|---|---|
| Bridge-Pro hardware | Sold to commercial hosts at cost (₦35,000–₦50,000) — justified by monitoring and automation value | Phase 2 |
| Bridge-Home hardware | Sold to peer hosts (₦18,000–₦25,000) — low price to maximise network growth | Phase 2 |
| Featured listings | Hosts pay to appear first in map results | Phase 2 |
| Premium host tier | Advanced analytics, booking system, priority support — monthly subscription | Phase 2 |
| Corporate / fleet accounts | Companies pre-load credit, platform manages fleet charging across all registered hosts | Phase 3 |
| Data insights | Anonymised charging and solar surplus data sold to energy companies, government, real estate developers | Phase 3 |
| White-label platform | Licensed to estate developers or hotel chains wanting a branded charging network | Phase 4 |
| Energy trading | As Nigeria grid evolves: V2G and demand-response programmes | Phase 5 |

### Commission Rate Strategy
- Launch: 7% commercial, 10% peer — clearly justified by the platform's trust and payment infrastructure
- Post-growth (platform dominant): commercial moves to 8-10% at scale
- Bridge-equipped hosts: same rate — Bridge is the value, not the commission

---

## 6. How a Transaction Works

### Without Bridge (Manual Confirm)
```
Driver opens app
  finds station on map
  selects station, sees price and availability
  taps "Pay & Start Session"
  Paystack payment confirmed
  Operator receives push notification
  Operator confirms start in their app
  Session timer starts
  Driver charges vehicle
  Session ends
  Platform queues operator remittance minus commission
```

### With Bridge (Automated)
```
Driver opens app
  finds station on map
  sees LIVE status: online, available, current power draw
  taps "Pay & Start Session"
  Paystack payment confirmed
  Platform sends MQTT command to Bridge: START_SESSION
  Bridge energises relay, charger powers on
  Bridge reports live: voltage, current, watts, kWh delivered
  Driver app shows live session dashboard
  Driver taps Stop OR session limit reached
  Bridge de-energises relay
  Platform logs exact kWh, calculates final amount
  Any difference from pre-authorised amount settled or refunded
  Operator remittance queued
```

---

## 7. Driver App

**Platform:** Flutter (Android + iOS)

| Feature | Description |
|---|---|
| Map Home | Full-screen map. Station pins show price, availability, charger type. Real-time WebSocket updates. |
| Station Detail | Photos, pricing, charger specs, live availability, reviews, estimated charge time |
| Live Session | Real-time kWh delivered, power draw from Bridge, estimated time to target %, stop button |
| Pay & Start | Paystack payment. One-tap for saved card. Bank transfer, USSD supported. |
| Session History | All past sessions: station, duration, kWh, cost, receipt |
| Reviews & Ratings | Rate after every session. Three dimensions: charger worked, location, speed matched listing |
| Referral System | Unique referral code. Referred driver gets N500 credit on first session. Referring driver gets N300. |
| Loyalty Points | Points earned per kWh charged. Redeemable for session discounts. |
| Notifications | Session started, complete, cheap charger nearby, price drop alerts |
| Vehicle Profile | Make/model/battery capacity enables accurate charge time estimates |
| Favourites | Save frequently used stations |
| Offline Mode | Cached station list accessible without internet |

---

## 8. Station Operator Dashboard (Web)

**Platform:** React + TypeScript

| Section | Function |
|---|---|
| Overview | Today's sessions, revenue, active sessions, charger status at a glance |
| Live Charger Status | Real-time from Bridge: online/offline, power draw, active session |
| Pricing Management | Price per kWh, flat session rates, time-of-day pricing, minimum session charge |
| Session Log | Full history: date, driver (anonymised), kWh, amount, duration, Bridge data |
| Payouts | Upcoming remittance, payout history, bank account settings |
| Station Profile | Name, photos, address, charger specs, opening hours, amenities |
| Analytics | Utilisation rate, peak hours heatmap, average session value, monthly revenue trend |
| Fault Alerts | Bridge-reported faults: charger offline, breaker tripped, thermal warning with timestamp |
| Multi-Station | Operators with multiple stations see all in one view |

---

## 9. Operator Mobile App

**Platform:** Flutter

| Feature | Description |
|---|---|
| Live station status | All chargers: online / offline / active / fault |
| Session notifications | Push alert for every new session |
| One-tap session confirm | For non-Bridge stations — manually confirm driver arrival |
| Quick status toggle | Mark station available / unavailable / maintenance |
| Revenue snapshot | Today's earnings, week total, pending payout |
| Fault alerts | Immediate push notification on Bridge fault report |
| Remote commands | Start/stop session, reboot Bridge |

---

## 10. Station Onboarding

### Process
1. Operator registers (online or via field agent)
2. ChargeNG field agent verifies station (48 hours in Abuja)
3. Field agent installs Bridge — connects to charger, configures Wi-Fi, tests session
4. Station goes live on map as verified + online
5. Operator has working dashboard and app. First test session run.

### What Operators Need
- A working charger
- Wi-Fi at the charging location
- A bank account
- A smartphone

### Field Strategy (City Launch)
- Identify every known station manually before launch
- Visit every operator in person: list for free, install Bridge free, 7% only when you earn
- Target: 10 stations live before public launch in each city

---

## 11. Corporate and Fleet Accounts

| Target | Type |
|---|---|
| Ride-hailing companies with EV fleets | High volume, predictable |
| Corporate employee fleets (telecoms, banks, oil sector) | Premium accounts |
| Government vehicle fleets | Strategic partnership |
| Hotel shuttles and estate vehicles | Geographic concentration |

### How It Works
- Company pre-loads credit (N500,000–N5,000,000)
- Authorised vehicles and drivers registered
- Charging at any ChargeNG station is automatic — no driver payment at point of use
- Monthly invoice with full usage breakdown per vehicle
- Commission at corporate rate (5-6%)

---

## 12. Data Model

```
Station
  id, name, operator_id, address, lat, lng, city
  charger_type, power_kw, connector_types[]
  price_per_kwh, flat_session_price, min_session_charge
  is_available, is_verified, is_bridge_equipped
  bridge_id (nullable), photos[], opening_hours

Bridge
  id, station_id, device_id (MAC)
  firmware_version, last_heartbeat_at
  status (online | offline | fault)
  connection_type (relay | rs485 | ocpp)

BridgeTelemetry
  id, bridge_id, recorded_at
  voltage_v, current_a, power_w, energy_kwh
  session_id (nullable), fault_code (nullable)

Operator
  id, name, phone, email
  bank_name, account_number, account_name
  commission_rate, payout_day, cities[]

Driver
  id, name, phone, email
  vehicle_make, vehicle_model, battery_capacity_kwh
  paystack_customer_id, referral_code, referred_by
  loyalty_points

Session
  id, station_id, driver_id, operator_id, bridge_id (nullable)
  started_at, ended_at, duration_minutes
  kwh_delivered, peak_power_kw
  amount_paid, platform_commission, operator_payout
  status (pending | active | completed | disputed | refunded)
  paystack_reference
  confirmation_method (bridge_auto | operator_manual)

Payout
  id, operator_id, period_start, period_end
  total_sessions, gross_amount, commission_amount, net_amount
  status (pending | paid), paid_at, bank_reference

Review
  id, session_id, driver_id, station_id
  rating (1-5), comment, photos[], created_at

CorporateAccount
  id, company_name, contact_name, contact_email
  credit_balance, monthly_cap
  vehicles[], authorised_drivers[]
```

---

## 13. Tech Stack

| Component | Technology | Reason |
|---|---|---|
| Driver app | Flutter | Single codebase Android + iOS |
| Operator dashboard | React + TypeScript | Web-first, no app install needed |
| Operator mobile app | Flutter | Same codebase as driver app, different role |
| Backend API | Node.js + Express | Fast to build, large ecosystem |
| Database | PostgreSQL | ACID compliance for transactions |
| Time-series data | TimescaleDB | Bridge telemetry is time-series |
| Payments | Paystack | Nigerian standard, instant settlement |
| Maps | Google Maps API | Best coverage for Nigerian cities |
| Real-time (app) | Socket.io | Live session status and map updates |
| Real-time (Bridge) | MQTT (Mosquitto) | Lightweight, reliable for ESP32 |
| OCPP server | Node.js OCPP 1.6J library | Smart charger integration |
| Push notifications | Firebase Cloud Messaging | Free, reliable |
| File storage | Cloudinary | Station photos |
| Bridge firmware | ESP-IDF + FreeRTOS | Production-grade embedded |
| Hosting (MVP) | Railway or Render | Fast to deploy |
| Hosting (production) | Hetzner VPS | Cost-effective, reliable |

---

## 14. City Expansion and Revenue Model

| Year | Cities | Stations | Avg sessions/day/station | Avg session value | Daily gross | Platform revenue (7%) |
|---|---|---|---|---|---|---|
| Year 1 | Abuja | 30 | 3 | N3,000 | N270,000 | N18,900 |
| Year 1 | Abuja + Lagos | 80 | 4 | N3,200 | N1,024,000 | N71,680 |
| Year 2 | 5 cities | 150 | 5 | N3,500 | N2,625,000 | N183,750/day |
| Year 2 | 5 cities | 150 | 5 | N3,500 | — | ~N5.5M/month |

These are conservative figures. Fleet and corporate accounts add significant volume on top.

---

## 15. Competitive Position

| Platform | Nigeria Presence | Model | Gap |
|---|---|---|---|
| PlugShare | No | Community listings | No payments, no real-time data, no hardware, no peer commerce |
| ChargePoint | No | Hardware + SaaS | Capital-intensive, commercial only, not African market |
| Google Maps | Partial | Directory only | No pricing, no payments, no operator tools, no peer hosts |
| Zap-Map | No | Aggregator + payments | UK-only, commercial stations only |
| EVmatch | No | P2P marketplace (US) | US-only, no hardware layer, no solar integration |
| **ChargeNG** | **First mover** | **Open marketplace + payments + hardware + P2P + solar integration** | None — early stage |

### Key Differentiators
1. **Three-tier host model** — commercial stations, businesses, and private homes all on one network. No competitor addresses all three.
2. **ChargeNG Bridge** — no competitor deploys hardware at Nigerian charging points. The Bridge is the trust layer and the lock-in.
3. **Solar surplus integration** — Bridge-Home reads the host's inverter and automatically manages listing availability based on real power generation. Unique to Nigeria's solar-heavy residential landscape.
4. **Commission model, zero barrier** — operators and hosts pay nothing to list. Commission only on app-sourced sessions.
5. **Built for Nigerian infrastructure** — power instability, manual fallback, USSD payments, offline-tolerant app.
6. **First mover in 5 major cities** — relationships and hardware installed before any competitor can respond.

---

## 16. Risks and Mitigations

| Risk | Mitigation |
|---|---|
| Low EV numbers today | Early entry builds habits before mass adoption |
| Operators reluctant to share commission | Zero upfront cost. Commission only on app-sourced revenue. |
| Wi-Fi unavailable at charging location | Screened at onboarding. Bridge SIM option in roadmap. |
| Paystack transaction failure | Retry flow. No session created until payment confirmed. |
| Bridge hardware supply | OEM ESP32 boards sourced and flashed locally — same strategy as PropertyCore |
| Competition from funded startup | Network effects and installed hardware base are hard to replicate quickly |

---

## 18. The Pitch — By Host Tier

**To commercial charging station operators:**
> "List your station on ChargeNG for free. We put you on the map, handle all payments, and install a device that monitors your chargers 24/7. You keep 93% of every payment we process. Zero cost. Zero risk. You only pay when you earn."

**To businesses (restaurants, hotels, offices, churches):**
> "You already have the power. Add a charger, we'll list you on ChargeNG. EV drivers will come to you specifically because you're on the map. While they charge, they're in your restaurant, your hotel, your compound. The charging earns you money. The footfall is the bonus."

**To homeowners with solar:**
> "You're generating power all day that you don't use. We give you a small device, you plug it into your home charger, and we list your home on the ChargeNG map. When a driver nearby needs a charge and you have solar surplus, they come to you, pay through the app, and you get paid weekly. Your solar system earns money while you're at work."

All three pitches close themselves. The platform wins when the host wins.

---

## 19. Related Documents

| Document | Purpose |
|---|---|
| [HARDWARE.md](HARDWARE.md) | ChargeNG Bridge engineering specification — BOM, schematic, PCB, firmware architecture, production strategy, field installation |
| [TECHNICAL.md](TECHNICAL.md) | Software architecture — system design, database schema, MQTT topic tree, REST API, payment flow, deployment |

---

*Document authored April 2026. Concept stage — pre-build.*
*Part of a structured idea portfolio for future development or funding.*
