# Scanner Auto AI

**OBD car diagnostics, explained by AI.** A diagnostic platform for garages and technicians, built by **AwiiDev**:
plug an OBD-II adapter into the car, read the fault codes and live data, and get a clear repair plan
with ranked causes, the order of checks, estimated time and cost, then a verifiable PDF report.

> **Status:** the backend is complete (81 API endpoints covered by 94 automated tests).
> **The Android and iOS apps are in development.**

![Diagnostic report generated from a scan](screenshots/01-rapport-diagnostic.webp)

> This repository presents the project with screenshots. The source code is not published.

## How a diagnosis works

1. The technician signs in, activates the licence and picks or creates the vehicle (VIN, plate, make, model, engine, mileage).
2. The OBD-II adapter connects to the car: ELM327 over **Bluetooth, Wi-Fi or USB**.
3. The app reads the **fault codes (DTC)**, the **live data** (RPM, coolant temperature, fuel trims, MAF…) and the **freeze frame** recorded when a fault appeared.
4. The AI engine explains every code and builds a prioritised repair plan.
5. A **PDF report** with a verification QR code is generated and archived.

## Modules

### OBD scanner
- Diagnostic sessions per vehicle, with the connection type and protocol.
- Fault codes read in bulk, with their status: active, stored, permanent (permanent codes cannot be cleared).
- Live data and freeze frames, plus a **WebSocket stream** so several screens can follow the same scan in real time.

### AI diagnosis
- Knowledge base of fault codes with weighted causes, checks in order, difficulty, time and cost ranges.
- Generic OBD-II decoder for codes outside the catalogue (P, C, B, U families and subsystem).
- Aggregated report: overall severity, recommended order, total time and cost, step-by-step action plan.
- Works offline, without an external AI service; the interface is ready to be extended with an LLM and RAG.

### Vehicle inspection
- Checklists by type: pre-purchase, bodywork, engine or full inspection.
- Each point is marked OK, to watch or critical; the inspection gets a score out of 100 and a verdict.

### Fraud detection
- **Odometer check**: compares the mileage stored in several control units (dashboard, ABS, body computer…) and flags a rolled-back counter.
- **Tuning check**: modified engine map, DPF, EGR or AdBlue removed.
- A risk score with detailed findings.

### Predictive maintenance
- Service history per vehicle, a forecast of what is due, coming up or overdue, and sensor health alerts.

### Reports
- Diagnostic and inspection reports as PDF, each with a verification code and QR code that anyone can check.

### Accounts, licences and garages
- Sign-up and sign-in with short-lived tokens, refresh rotation, roles and **two-factor authentication (TOTP)**.
- Licence keys valid 1, 3 or 5 years, with quotas for computers, phones and vehicles, device activation and revocation.
- Garages with owners and members, statistics, and data isolated per user and garage.

### Also included
- Marketplace for parts, tools and services.
- In-app notifications with pluggable channels (e-mail, SMS, push, WhatsApp).
- Administration: platform statistics and a time-stamped audit log of sensitive actions.

## Screenshots

| AI diagnosis of three fault codes | Fraud detection: odometer check |
|---|---|
| ![AI diagnosis response](screenshots/03-ia-diagnostic.webp) | ![Odometer fraud check](screenshots/04-anti-fraude.webp) |

| API modules | Pre-purchase inspection report |
|---|---|
| ![API modules](screenshots/02-modules-api.webp) | ![Inspection report](screenshots/05-rapport-inspection.webp) |

The screenshots show the real output of the backend for a fictitious vehicle and demo account.
The interface shown is in French; the product is planned in French, Arabic, English and Spanish.

## Technologies

Python · FastAPI · SQLAlchemy 2 (async) · PostgreSQL · Alembic · WebSocket · JWT · TOTP 2FA ·
PDF generation with QR codes · OBD-II / ELM327 · Flutter (Android and iOS apps, in development)

## Need custom software for your business?

**AwiiDev** builds business software, websites, mobile apps and Web3 projects.

- Website: [awiidev.site](https://awiidev.site)
- WhatsApp: [+213 660 90 51 35](https://wa.me/213660905135?text=Hello%20AwiiDev%2C%20I%20saw%20Scanner%20Auto%20AI%20and%20I%20have%20a%20project.)
- Facebook: [facebook.com/awiidev](https://facebook.com/awiidev)
- GitHub: [github.com/AwiiDev](https://github.com/AwiiDev)

© AwiiDev. All rights reserved.
