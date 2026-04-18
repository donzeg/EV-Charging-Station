# ChargeNG — EV Charging Marketplace for Nigeria

> Status: Concept / Pre-build  
> Market: Abuja → Nigeria  
> Model: Two-sided marketplace (commission-based)

---

## What ChargeNG Is

ChargeNG is a **two-sided marketplace platform** connecting EV drivers with charging station operators across Nigeria — starting in Abuja.

Two groups, one platform:
- **EV Drivers** — find the nearest charging station, see live pricing, pay through the app
- **Station Operators** — list their station for free, manage pricing and availability, receive payments automatically

The platform earns a **commission on every transaction processed through the app**. Station operators pay nothing to list — they only pay when the platform brings them a paying customer.

---

## The Problem

EV adoption in Abuja is growing, but the charging infrastructure is fragmented:
- No central directory of charging locations
- Pricing is inconsistent and opaque
- Drivers don't know if a station is available before driving there
- Station operators have no digital presence or payment tooling

---

## The Solution

| For Drivers | For Station Operators |
|---|---|
| Map of all charging stations nearby | Free listing — no upfront cost |
| Live pricing per station | Dashboard to manage pricing + availability |
| Pay directly through the app | Automatic payment collection |
| See charger type, speed, availability | Weekly revenue remittance |
| Reviews and station photos | Customer analytics |

---

## Business Model

**Commission on app-based transactions.**

- Station operators list for free
- When a driver pays through the app, ChargeNG collects the full payment
- ChargeNG remits to the station operator minus commission (target: 5–8%)
- Weekly remittance cycle via bank transfer

No subscription. No listing fee. No hardware required from operators.

---

## Why This Works in Nigeria

- Paystack and Flutterwave provide reliable payment infrastructure
- Station operators have no existing payment platform — ChargeNG fills that gap
- Commission model removes all friction for operator onboarding
- Early market entry = first-mover advantage as EV adoption accelerates

---

## Tech Stack

| Component | Technology |
|---|---|
| Driver mobile app | Flutter (Android + iOS) |
| Station operator dashboard | React + TypeScript (web) |
| Backend API | Node.js + PostgreSQL |
| Payments | Paystack |
| Maps | Google Maps API |
| Real-time availability | WebSockets |

---

## Status

- [ ] Concept documented
- [ ] MVP scoped
- [ ] First 10 station operators onboarded (manual outreach)
- [ ] MVP built and live

---

## Related Documents

- [CONCEPT.md](CONCEPT.md) — Full platform architecture, business model, and build plan

---

*Concept stage — pre-build, pre-funding.*
