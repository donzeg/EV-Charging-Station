# ChargeNG — Technical Architecture Specification

> Version 0.1 — April 2026
> Status: Pre-build design
> Applies to: ChargeNG Platform v1.0

---

## 1. Overview

This document describes the software architecture of the ChargeNG platform — the services, data flows, protocols, APIs, and database structures that make the ChargeNG marketplace operate. It is the engineering reference for anyone building, extending, or deploying the platform.

**Read alongside:**
- [CONCEPT.md](CONCEPT.md) — what we are building and why
- [HARDWARE.md](HARDWARE.md) — the Bridge hardware that connects to this platform

---

## 2. System Architecture

### 2.1 High-Level Diagram

```
┌────────────────────────────────────────────────────────────────────────────┐
│                            ChargeNG Cloud                                  │
│                                                                             │
│   ┌──────────────┐   ┌──────────────┐   ┌─────────────────────────────┐   │
│   │  REST API    │   │  MQTT Broker │   │  OCPP Central System        │   │
│   │  (Express)   │   │  (Mosquitto) │   │  (OCPP 1.6J)                │   │
│   └──────┬───────┘   └──────┬───────┘   └──────────────┬──────────────┘   │
│          │                  │                           │                   │
│   ┌──────▼───────────────────────────────────────────▼──────────────┐     │
│   │                  Core Application Layer (Node.js)                │     │
│   │                                                                   │     │
│   │  ┌─────────────┐  ┌──────────────┐  ┌──────────────────────────┐│     │
│   │  │ Auth Service│  │Session Engine│  │ Metering + Billing Engine ││     │
│   │  └─────────────┘  └──────────────┘  └──────────────────────────┘│     │
│   │  ┌─────────────┐  ┌──────────────┐  ┌──────────────────────────┐│     │
│   │  │ Host Manager│  │ Driver Router│  │ Notification Dispatcher   ││     │
│   │  └─────────────┘  └──────────────┘  └──────────────────────────┘│     │
│   │  ┌─────────────┐  ┌──────────────┐  ┌──────────────────────────┐│     │
│   │  │ OTA Manager │  │ Map Service  │  │ Analytics + Reporting     ││     │
│   │  └─────────────┘  └──────────────┘  └──────────────────────────┘│     │
│   └──────────────────────────┬────────────────────────────────────────┘    │
│                              │                                               │
│   ┌──────────────────────────▼────────────────────────────────────────┐    │
│   │                        Data Layer                                  │    │
│   │          PostgreSQL + TimescaleDB          Redis Cache             │    │
│   └────────────────────────────────────────────────────────────────────┘   │
└────────────────────────────────────────────────────────────────────────────┘
         ▲                ▲                          ▲
         │                │                          │
   REST / WS         MQTT TLS                  OCPP WS
         │                │                          │
┌────────┴───────┐  ┌─────┴──────────────────┐  ┌──┴──────────────────┐
│  Client Apps   │  │  ChargeNG Bridge        │  │  OCPP Smart Charger  │
│                │  │  (Bridge-Pro /          │  │  (Wallbox, ABB, etc) │
│ Flutter Driver │  │   Bridge-Home)          │  └─────────────────────┘
│ Flutter Operator│  └────────────────────────┘
│ React Dashboard│
└────────────────┘
```

### 2.2 Service Inventory

| Service | Language / Framework | Purpose |
|---|---|---|
| API Server | Node.js + Express | REST API for all client apps |
| MQTT Broker | Mosquitto (with auth plugin) | Bridge telemetry and command bus |
| OCPP Server | Node.js + `ocpp-j` library | Handles smart charger connections (OCPP 1.6J) |
| Session Engine | Node.js (internal service) | Orchestrates payment → Bridge → session lifecycle |
| Metering Engine | Node.js (internal service) | Accumulates kWh from telemetry, triggers billing events |
| Auth Service | Node.js + JWT + bcrypt | Token issuance, refresh, role management |
| OTA Manager | Node.js | Firmware version registry, update push to Bridge devices |
| Map Service | Node.js + PostGIS | Geospatial queries — "chargers near me" |
| Notification Dispatcher | Node.js + Firebase Admin SDK | Push notifications (FCM) |
| Real-time Gateway | Socket.io | Live session status to driver and operator apps |
| Job Scheduler | node-cron | Periodic tasks: weekly payouts, inactive host alerts, telemetry aggregation |

---

## 3. Project Structure

```
chargeng-platform/
├── apps/
│   ├── driver-app/           ← Flutter — driver-facing app
│   ├── operator-app/         ← Flutter — operator mobile app
│   └── operator-web/         ← React + TypeScript — operator web dashboard
│
├── services/
│   ├── api/                  ← Express REST API server
│   │   ├── src/
│   │   │   ├── routes/       ← Route handlers (auth, stations, sessions, users, hosts)
│   │   │   ├── middleware/   ← Auth middleware, rate limiting, validation
│   │   │   ├── services/     ← Business logic (session, metering, payout)
│   │   │   └── config/       ← Environment config, database connection
│   │   └── package.json
│   │
│   ├── mqtt-broker/          ← Mosquitto config + auth plugin
│   │   ├── mosquitto.conf
│   │   ├── auth-plugin/      ← Custom dynamic auth (validates Bridge device IDs)
│   │   └── acl/              ← Access control list templates
│   │
│   ├── ocpp-server/          ← OCPP 1.6J Central System
│   │   ├── src/
│   │   │   ├── handlers/     ← BootNotification, Authorize, StartTransaction, etc.
│   │   │   └── charger-registry.js
│   │   └── package.json
│   │
│   └── jobs/                 ← Scheduled background jobs
│       ├── weekly-payouts.js
│       ├── telemetry-aggregation.js
│       └── offline-alert.js
│
├── firmware/
│   ├── bridge-firmware/      ← ESP-IDF project (Bridge-Pro + Bridge-Home same code)
│   │   ├── main/
│   │   ├── components/
│   │   └── CMakeLists.txt
│   └── factory-tools/        ← Flash scripts, NVS generator, device registry importer
│
├── infra/
│   ├── docker-compose.yml    ← Local dev: all services + DB + MQTT + Redis
│   ├── nginx/                ← Reverse proxy config
│   └── deploy/               ← VPS deployment scripts (Ubuntu + PM2)
│
├── db/
│   ├── migrations/           ← Knex.js migration files
│   └── seeds/                ← Test data seeds
│
└── docs/
    ├── CONCEPT.md
    ├── HARDWARE.md
    └── TECHNICAL.md          ← this file
```

---

## 4. Database Schema

**Engine:** PostgreSQL 16 + TimescaleDB extension (for telemetry time-series)

### 4.1 Users

```sql
CREATE TABLE users (
    id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    phone         VARCHAR(20) UNIQUE NOT NULL,   -- primary identifier
    email         VARCHAR(255) UNIQUE,
    full_name     VARCHAR(255) NOT NULL,
    role          VARCHAR(20) NOT NULL DEFAULT 'driver',  -- driver | host | admin
    password_hash TEXT NOT NULL,
    created_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

### 4.2 Hosts

A user with role `host` has a corresponding `hosts` record linking to their station(s).

```sql
CREATE TABLE hosts (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL REFERENCES users(id),
    host_type       VARCHAR(20) NOT NULL,  -- commercial | semi_commercial | peer
    business_name   VARCHAR(255),
    bank_account    JSONB,                 -- {bank, account_number, account_name}
    verified        BOOLEAN DEFAULT false,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

### 4.3 Stations

```sql
CREATE TABLE stations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    host_id         UUID NOT NULL REFERENCES hosts(id),
    name            VARCHAR(255) NOT NULL,
    address         TEXT NOT NULL,
    location        GEOMETRY(Point, 4326) NOT NULL,  -- PostGIS point (lng, lat)
    price_per_kwh   NUMERIC(10,2) NOT NULL,
    currency        CHAR(3) NOT NULL DEFAULT 'NGN',
    available       BOOLEAN NOT NULL DEFAULT false,
    available_from  TIME,                -- null = 24h
    available_to    TIME,
    photos          TEXT[],              -- Cloudinary URLs
    amenities       TEXT[],              -- ['restaurant', 'wifi', 'shade']
    instructions    TEXT,                -- "Enter through main gate, ask for security"
    charger_type    VARCHAR(20) NOT NULL, -- type2 | ccs | chademo | socket
    max_power_kw    NUMERIC(6,2),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_stations_location ON stations USING GIST (location);
CREATE INDEX idx_stations_available ON stations (available) WHERE available = true;
```

### 4.4 Bridges

```sql
CREATE TABLE bridges (
    id              UUID PRIMARY KEY,            -- device UUID assigned at flash time
    station_id      UUID REFERENCES stations(id), -- null if unassigned
    variant         VARCHAR(20) NOT NULL,         -- pro | home
    firmware_version VARCHAR(20),
    last_seen       TIMESTAMPTZ,
    status          VARCHAR(20) DEFAULT 'offline', -- offline | idle | session_active | fault
    fault_code      VARCHAR(50),
    config          JSONB,                        -- charger_type, ct_ratio, etc.
    registered_at   TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

### 4.5 Sessions

```sql
CREATE TABLE sessions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    station_id      UUID NOT NULL REFERENCES stations(id),
    driver_id       UUID NOT NULL REFERENCES users(id),
    bridge_id       UUID REFERENCES bridges(id),
    status          VARCHAR(20) NOT NULL DEFAULT 'pending',
                    -- pending | starting | active | stopping | completed | failed | refunded
    started_at      TIMESTAMPTZ,
    ended_at        TIMESTAMPTZ,
    kwh_delivered   NUMERIC(10,3) DEFAULT 0,
    duration_mins   INTEGER,
    amount_gross    NUMERIC(12,2),  -- total paid by driver
    commission_pct  NUMERIC(5,2),   -- 7.00 or 10.00
    commission_amt  NUMERIC(12,2),
    host_payout     NUMERIC(12,2),
    payment_ref     VARCHAR(255),   -- Paystack reference
    payment_status  VARCHAR(20),    -- pending | paid | refunded
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

### 4.6 Telemetry (TimescaleDB Hypertable)

```sql
CREATE TABLE bridge_telemetry (
    time            TIMESTAMPTZ NOT NULL,
    bridge_id       UUID NOT NULL,
    session_id      UUID REFERENCES sessions(id),
    power_w         NUMERIC(8,2),
    current_a       NUMERIC(6,3),
    voltage_v       NUMERIC(6,2),
    kwh_cumulative  NUMERIC(10,3),
    temperature_c   NUMERIC(5,2),
    status          VARCHAR(20)
);

SELECT create_hypertable('bridge_telemetry', 'time');
CREATE INDEX ON bridge_telemetry (bridge_id, time DESC);
```

### 4.7 Payouts

```sql
CREATE TABLE payouts (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    host_id         UUID NOT NULL REFERENCES hosts(id),
    period_start    DATE NOT NULL,
    period_end      DATE NOT NULL,
    session_count   INTEGER NOT NULL,
    total_kwh       NUMERIC(10,3),
    gross_amount    NUMERIC(12,2),
    commission      NUMERIC(12,2),
    net_payout      NUMERIC(12,2),
    status          VARCHAR(20) DEFAULT 'pending',  -- pending | processing | paid | failed
    transfer_ref    VARCHAR(255),  -- Paystack Transfer reference
    paid_at         TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

### 4.8 Corporate Accounts

```sql
CREATE TABLE corporate_accounts (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    company_name    VARCHAR(255) NOT NULL,
    contact_user_id UUID REFERENCES users(id),
    balance         NUMERIC(12,2) NOT NULL DEFAULT 0,
    credit_limit    NUMERIC(12,2) DEFAULT 0,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE fleet_vehicles (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    corporate_id        UUID NOT NULL REFERENCES corporate_accounts(id),
    driver_user_id      UUID REFERENCES users(id),
    plate_number        VARCHAR(20),
    vehicle_model       VARCHAR(100),
    rfid_token          VARCHAR(50) UNIQUE  -- for RFID-based auth at OCPP stations
);
```

---

## 5. MQTT Architecture

### 5.1 Broker Configuration

| Setting | Value |
|---|---|
| Broker | Mosquitto 2.x |
| Protocol | MQTT 3.1.1 + MQTT 5.0 |
| Port | 8883 (MQTTS — TLS) |
| Authentication | Username = Bridge device UUID, Password = device secret (assigned at factory flash) |
| ACL | Each Bridge can only publish to its own telemetry topics and subscribe to its own command topics |
| QoS | QoS 1 for all Bridge telemetry and commands (at-least-once delivery) |
| Persistence | Enabled — sessions and offline messages retained for 24h |

### 5.2 Topic Structure

```
chargeng/
├── bridge/
│   └── {bridge_id}/
│       ├── telemetry          ← Bridge publishes: power, current, voltage, kWh, status
│       ├── heartbeat          ← Bridge publishes every 30s: {firmware_version, uptime, wifi_rssi}
│       ├── alert              ← Bridge publishes: {fault_code, description, timestamp}
│       ├── solar              ← Bridge-Home publishes: {pv_w, load_w, surplus_w, battery_soc}
│       └── cmd/
│           ├── session        ← Platform sends: {action: start|stop, session_id, max_kwh}
│           ├── relay          ← Platform sends: {relay: 1|2, state: on|off}
│           ├── lock           ← Platform sends: {state: lock|unlock}
│           ├── ota            ← Platform sends: {url, sha256, version}
│           └── config         ← Platform sends: updated NVS config keys
│
├── station/
│   └── {station_id}/
│       └── status             ← Platform broadcasts availability changes to all subscribers
│
└── system/
    └── broadcast              ← Platform-wide announcements (maintenance windows, etc.)
```

### 5.3 Telemetry Payload Format

**Bridge → Platform (telemetry topic):**
```json
{
  "ts": 1713456789,
  "bridge_id": "abc123",
  "session_id": "def456",
  "power_w": 3450.5,
  "current_a": 14.38,
  "voltage_v": 239.9,
  "kwh": 1.234,
  "status": "session_active",
  "temp_c": 32.1
}
```

**Platform → Bridge (session start command):**
```json
{
  "action": "start",
  "session_id": "def456",
  "max_kwh": 20.0,
  "max_duration_mins": 120
}
```

**Platform → Bridge (OTA command):**
```json
{
  "version": "1.2.3",
  "url": "https://ota.chargeng.ng/firmware/bridge-1.2.3.bin",
  "sha256": "a3f1bc..."
}
```

---

## 6. REST API

### 6.1 Authentication

All endpoints (except auth) require a Bearer token in the `Authorization` header.

```
Authorization: Bearer <JWT access token>
```

JWT payload:
```json
{
  "sub": "<user_id>",
  "role": "driver|host|admin",
  "iat": 1713456789,
  "exp": 1713543189
}
```

Token expiry: **1 hour** access token, **30 day** refresh token.

### 6.2 Endpoint Reference

#### Auth

| Method | Path | Description |
|---|---|---|
| POST | `/auth/register` | Register with phone + name + password |
| POST | `/auth/login` | Phone + password → access + refresh tokens |
| POST | `/auth/refresh` | Exchange refresh token for new access token |
| POST | `/auth/logout` | Revoke refresh token |
| POST | `/auth/otp/send` | Send OTP to phone (for phone verification) |
| POST | `/auth/otp/verify` | Verify OTP code |

#### Stations (Driver-facing)

| Method | Path | Description |
|---|---|---|
| GET | `/stations` | Search stations by location (`?lat=&lng=&radius_km=`) |
| GET | `/stations/:id` | Get station details, current availability, Bridge status |
| GET | `/stations/:id/reviews` | Get station reviews |
| POST | `/stations/:id/reviews` | Submit a review after completed session |

#### Sessions

| Method | Path | Description |
|---|---|---|
| POST | `/sessions` | Initiate a session: `{station_id, payment_method}` |
| GET | `/sessions/:id` | Get session status and live telemetry (polls or use WS) |
| POST | `/sessions/:id/stop` | Driver requests session stop |
| GET | `/sessions/history` | Driver's session history |

#### Payments

| Method | Path | Description |
|---|---|---|
| POST | `/payments/initiate` | Init Paystack payment for session, returns checkout URL |
| POST | `/payments/webhook` | Paystack webhook receiver (session payment confirmed) |
| GET | `/payments/:session_id` | Get payment status for a session |

#### Host Management

| Method | Path | Description |
|---|---|---|
| POST | `/host/register` | Register as a host |
| GET | `/host/stations` | List own stations |
| POST | `/host/stations` | Add a new station |
| PATCH | `/host/stations/:id` | Update station details, pricing, availability |
| DELETE | `/host/stations/:id` | Remove station |
| GET | `/host/stations/:id/bridge` | Get Bridge status for station |
| GET | `/host/sessions` | Session history across all stations |
| GET | `/host/payouts` | Payout history |
| GET | `/host/analytics` | kWh, sessions, earnings summary |

#### Bridge / OTA (Admin + Engineer)

| Method | Path | Description |
|---|---|---|
| POST | `/bridge/register` | Register Bridge at station during commissioning |
| GET | `/bridge/:id/status` | Current Bridge online/fault status |
| POST | `/bridge/:id/command` | Send direct command (relay, config) |
| GET | `/ota/firmware` | List available firmware versions |
| POST | `/ota/deploy` | Push OTA update to Bridge or group of Bridges |

#### Corporate / Fleet

| Method | Path | Description |
|---|---|---|
| POST | `/fleet/accounts` | Create corporate account |
| POST | `/fleet/accounts/:id/topup` | Add credit to corporate account |
| GET | `/fleet/accounts/:id/usage` | Fleet charging usage report |
| POST | `/fleet/vehicles` | Add vehicle to fleet |
| POST | `/fleet/sessions` | Start session under fleet account |

---

## 7. Payment Flow — Detailed

ChargeNG uses **Paystack** as the primary payment processor.

### 7.1 Standard Driver Payment

```
Driver taps "Start Charging"
         │
         ▼
POST /sessions  → Session record created (status: pending)
         │
         ▼
POST /payments/initiate → Paystack transaction initialised
         │              → Returns checkout URL (or inline payment sheet in app)
         ▼
Driver completes payment in Paystack UI
         │
         ▼
Paystack sends webhook to POST /payments/webhook
  {event: "charge.success", reference: "xxxx", amount: 350000}
         │
         ▼
Session Engine:
  1. Mark payment as confirmed
  2. Publish MQTT cmd/session {action: "start", session_id: ...} to Bridge
  3. Update session status → starting
         │
         ▼
Bridge:
  1. Receives start command
  2. Energises relay + asserts socket lock
  3. Publishes telemetry status: session_active
         │
         ▼
Platform: session status → active
Driver app: live kWh counter begins
         │
         ▼
Driver taps "Stop" OR session limit reached
         │
         ▼
Platform: publishes MQTT cmd/session {action: "stop"}
Bridge: relay off, lock released, publishes final kWh
         │
         ▼
Metering Engine: calculates final kWh, computes:
  amount = kwh * price_per_kwh
  commission = amount * commission_pct / 100
  host_payout = amount - commission
         │
         ▼
Session record updated: status completed
Payout Engine: adds to host's weekly payout batch
Driver: push notification "Session complete — 4.23 kWh delivered"
```

### 7.2 Manual Fallback (No Bridge)

If a station has no Bridge or Bridge is offline:
1. Session is created with `bridge_id = null`
2. Payment collected up front (estimated amount based on stated duration)
3. Driver shows payment confirmation screen to host (QR or reference code)
4. Host manually starts charger
5. Session marked complete when driver manually ends it
6. kWh is entered manually by driver or estimated from duration + charger power rating

Manual sessions earn commission at the same rate. Hosts are encouraged to get a Bridge to remove the manual step.

---

## 8. Real-time Gateway (Socket.io)

Clients connect to the Socket.io server for live session updates without polling.

### 8.1 Events — Server → Client

| Event | Payload | When |
|---|---|---|
| `session:telemetry` | `{kwh, power_w, duration_s}` | Every 10s during active session |
| `session:status` | `{status}` | When session status changes |
| `station:available` | `{station_id, available}` | When Bridge reports idle/active |
| `bridge:fault` | `{bridge_id, fault_code, message}` | On Bridge fault alert |
| `session:complete` | `{session_id, kwh, amount}` | On session completion |

### 8.2 Rooms

Clients join rooms scoped to what they need:
- `session:{session_id}` — driver joins for their active session
- `host:{host_id}` — operator joins for all their station updates
- `station:{station_id}` — available for public availability display

---

## 9. Notification Strategy

Push notifications via **Firebase Cloud Messaging (FCM)**.

| Event | Recipients | Message |
|---|---|---|
| Payment confirmed | Driver | "Payment received. Your charger is starting." |
| Session started | Driver | "Charging started — {station_name}" |
| Session complete | Driver | "Charging complete — {kwh} kWh delivered" |
| Session complete | Host | "Session complete at {station_name} — ₦{payout} earned" |
| Bridge went offline | Host | "Your charger at {station_name} has gone offline" |
| Bridge fault | Host | "Fault at {station_name}: {fault_description}" |
| Payout processed | Host | "Your weekly payout of ₦{amount} has been sent" |
| New review | Host | "{driver_name} left a review for {station_name}" |

---

## 10. Development Environment Setup

### 10.1 Prerequisites

| Tool | Version | Purpose |
|---|---|---|
| Node.js | 20 LTS | Backend services |
| npm | 10+ | Package management |
| PostgreSQL | 16 | Main database |
| TimescaleDB | Latest | PostgreSQL extension for telemetry |
| Redis | 7 | Session cache, rate limiting |
| Mosquitto | 2.x | Local MQTT broker |
| Docker Desktop | Latest | Run all infra locally |
| Flutter | 3.22+ | Mobile apps |
| ESP-IDF | 5.2 | Bridge firmware |

### 10.2 Local Dev Quickstart

```bash
# Clone repo
git clone https://github.com/chargeng/chargeng-platform.git
cd chargeng-platform

# Start all infrastructure services
docker compose up -d postgres mosquitto redis

# Install API dependencies
cd services/api
npm install

# Run migrations
npm run db:migrate

# Seed test data
npm run db:seed

# Start API server in dev mode
npm run dev
```

**Environment variables (services/api/.env):**
```env
DATABASE_URL=postgresql://chargeng:password@localhost:5432/chargeng_dev
REDIS_URL=redis://localhost:6379
MQTT_BROKER=mqtt://localhost:1883
MQTT_USERNAME=platform_service
MQTT_PASSWORD=<platform_service_secret>
JWT_SECRET=<long_random_string>
PAYSTACK_SECRET_KEY=sk_test_xxxx
FIREBASE_SERVICE_ACCOUNT=./firebase-service-account.json
CLOUDINARY_URL=cloudinary://xxx:xxx@xxx
```

### 10.3 Docker Compose (Local Dev)

```yaml
# infra/docker-compose.yml
version: "3.9"
services:
  postgres:
    image: timescale/timescaledb:latest-pg16
    ports: ["5432:5432"]
    environment:
      POSTGRES_DB: chargeng_dev
      POSTGRES_USER: chargeng
      POSTGRES_PASSWORD: password
    volumes:
      - postgres_data:/var/lib/postgresql/data

  redis:
    image: redis:7-alpine
    ports: ["6379:6379"]

  mosquitto:
    image: eclipse-mosquitto:2
    ports: ["1883:1883", "8883:8883"]
    volumes:
      - ./services/mqtt-broker/mosquitto.conf:/mosquitto/config/mosquitto.conf

volumes:
  postgres_data:
```

### 10.4 Building the Bridge Firmware

```bash
# Install ESP-IDF v5.2
# https://docs.espressif.com/projects/esp-idf/en/stable/esp32s3/get-started/

cd firmware/bridge-firmware

# Configure target
idf.py set-target esp32s3

# Set Bridge variant (pro or home)
idf.py menuconfig
# Component config → ChargeNG Bridge → Bridge Variant

# Build
idf.py build

# Flash to connected Bridge via USB
idf.py flash -p /dev/ttyUSB0

# Monitor serial output
idf.py monitor -p /dev/ttyUSB0
```

---

## 11. Deployment Architecture

### 11.1 Production Infrastructure

| Component | Hosting | Spec |
|---|---|---|
| API Server | VPS (DigitalOcean / AWS EC2) | 4 vCPU, 8GB RAM — PM2 cluster mode |
| MQTT Broker | Same VPS or dedicated | Mosquitto with TLS, auth plugin |
| OCPP Server | Same VPS | Node.js process, PM2 |
| PostgreSQL + TimescaleDB | Managed DB (DigitalOcean Managed PG or Supabase) | 4 vCPU, 16GB RAM, daily backups |
| Redis | Managed Redis (DigitalOcean or Upstash) | 1GB RAM sufficient for Phase 1 |
| Nginx | Same VPS | Reverse proxy, SSL termination, WebSocket upgrade |
| SSL | Let's Encrypt (Certbot) | Auto-renewal, 90-day certs |
| Object Storage | Cloudinary | Station photos |
| CDN | Cloudflare | Static assets, DDoS protection |

### 11.2 Domain Structure

| Domain | Purpose |
|---|---|
| `api.chargeng.ng` | REST API |
| `mqtt.chargeng.ng` | MQTT broker (port 8883) |
| `ocpp.chargeng.ng` | OCPP WebSocket endpoint |
| `ws.chargeng.ng` | Socket.io real-time gateway |
| `ota.chargeng.ng` | Firmware binary delivery |
| `app.chargeng.ng` | Operator web dashboard |

### 11.3 Deployment Process

```bash
# On server (Ubuntu 22.04 LTS):

# Install Node.js 20 LTS
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo bash -
sudo apt install -y nodejs

# Install PM2
sudo npm install -g pm2

# Install Nginx
sudo apt install -y nginx certbot python3-certbot-nginx

# Deploy API
cd /opt/chargeng/services/api
npm install --production
npm run db:migrate
pm2 start ecosystem.config.js
pm2 save
pm2 startup
```

**PM2 ecosystem config:**
```javascript
// ecosystem.config.js
module.exports = {
  apps: [
    {
      name: "chargeng-api",
      script: "src/index.js",
      instances: "max",
      exec_mode: "cluster",
      env: { NODE_ENV: "production" }
    },
    {
      name: "chargeng-ocpp",
      script: "services/ocpp-server/src/index.js",
      instances: 1,
      env: { NODE_ENV: "production" }
    },
    {
      name: "chargeng-jobs",
      script: "services/jobs/index.js",
      instances: 1,
      env: { NODE_ENV: "production" }
    }
  ]
};
```

---

## 12. Security Considerations

| Area | Implementation |
|---|---|
| API authentication | JWT (HS256), short expiry (1h access / 30d refresh) |
| Password storage | bcrypt (cost factor 12) |
| MQTT auth | Per-device credentials, strict ACL (Bridge can only access its own topics) |
| MQTT transport | TLS 1.2+ only (port 8883) — plaintext port 1883 disabled in production |
| API transport | HTTPS only, HSTS enforced |
| OTA firmware | HTTPS download, SHA256 verification before applying |
| Rate limiting | express-rate-limit on all auth endpoints (5 attempts / 15 min per IP) |
| Paystack webhook | Signature verification (HMAC-SHA512 against `X-Paystack-Signature` header) |
| Database | Parameterised queries via Knex.js (no raw string interpolation) |
| Environment secrets | Never in source control — `.env` + server environment variables only |
| CORS | Origin whitelist: app domains only — `*` never in production |

---

## 13. Version History

| Version | Date | Changes |
|---|---|---|
| 0.1 | April 2026 | Initial document — architecture, schema, MQTT, API, deployment |

---

*See also: [CONCEPT.md](CONCEPT.md) — Platform concept and business model | [HARDWARE.md](HARDWARE.md) — Bridge hardware engineering specification*
