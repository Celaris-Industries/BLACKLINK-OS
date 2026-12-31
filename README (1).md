# BLACKLINK OS

**A sovereign intelligence and operations platform built for families, alliances, and field teams who refuse to depend on someone else's infrastructure.**

BLACKLINK OS is a full-stack command platform that fuses real-time situational awareness, encrypted communications, field operations, and organizational management into a single system. It's designed from the ground up around one principle: the people using it own their data, their comms, and their operational picture. No third-party cloud. No vendor lock-in. No trust required.

---

## What This Is

BLACKLINK is what happens when you stop waiting for the government or a defense contractor to build the tools your community actually needs.

It started as a personal project. A map. Some flight data. A way to see what was moving overhead. Over time it grew into something bigger, because the problems it was solving kept getting bigger. Now it's a platform that handles everything from family governance to field operations to global monitoring, and it does all of it on infrastructure you own and control.

This isn't a startup. There's no Series A. There's no exit strategy. This is a long-term build for people who think in generations, not quarters.

---

## Core Architecture

- **Frontend:** React
- **Backend:** Node.js
- **Database:** MongoDB
- **Containerization:** Docker
- **Mapping:** 3D tactical map with live flight tracking, terrain visualization, and overlay drawing
- **Comms Integration:** Matrix/Element for encrypted messaging, OpenTAK Server for field clients (ATAK)
- **Field Protocol:** VEIL (Verified Encrypted Intelligence Layer), the foundational protocol that makes the whole system work

### VEIL Protocol

VEIL is BLACKLINK's core intellectual property and the thing that separates it from every other platform in this space.

The concept: a sovereign data mesh where each node (family, team, organization) owns its own local data ontology and federates only the slices it chooses outward. Zero-knowledge proofs let nodes answer queries from other nodes without revealing the underlying data. CRDTs handle conflict-free synchronization across the mesh. The whole thing is designed to operate natively over LoRa, MANET radios, and fully disconnected environments.

In plain terms: your data stays yours. You share what you want, when you want, with who you want, and nobody, not even the platform operator, can see what you didn't choose to share.

---

## Modules

### Command Dashboard
The nerve center. Live 3D tactical map, blue force tracking with predictive movement, asset management, and full mission context. When an operation starts, the dashboard locks to that mission and shows only what matters.

### Family & Alliance Management
Built for multi-family alliances. Each family manages its own members, vehicles, and assets. Heads of family control access and approve resource use. The system scales from a single household to a full coalition without changing architecture.

### AOI Watch (Area of Interest Monitoring)
Select a geographic region, attach actor profiles, and let the system monitor for activity. Ships, flights, satellites, news. The system comes pre-loaded with baseline knowledge for major state and non-state actors and learns patterns of life over time.

Sub-features include:
- Threat correlation engine (multi-actor coincidence detection)
- Predictive movement (6/12/24h asset position projection)
- Multi-AOI chaining with feeder watches on origin bases
- Escalation tiers (GREEN / YELLOW / ORANGE / RED)
- Shared watches between allied families with handoff/shift management

### Operations Mode
Full tactical operations support:
- Operator icons with vitals, waveform, and status
- Click-to-PTT to specific operators
- Digital SALUTE/SALT quick-tap reporting
- Comms log with voice-to-text and keyword alerts
- Resource/asset map (vehicles, supply caches, rally points, CCPs, LZs)
- Shared whiteboard overlay (pushes to ATAK field clients)
- Checkpoint/objective tracker with ROE layer
- Body cam geotagged snapshots
- Auto-populated 9-line medevac workflow
- Full mission replay
- AI-generated after-action reports

### QUARTERMASTER (Payload & Loadout)
Asset and payload management with 3D visualization. Covers drones, vehicles, trailers, generators, mesh nodes, and comms gear. Drone payloads are medical, food, resupply, or custom. Only admins can add new payload types. Each payload entry shows the 3D model, max capacity, servo rail assignment, and compatibility with the drone controller software.

### Convoy System
Plan and monitor multi-vehicle movements with:
- Exaggerated 3D terrain with realistic vehicle models
- Fleet selection from the family vehicle database
- Live occupant tracking and speed
- Drone ISR feed overlay
- Rally points, gas stops, and fuel planning (Miles to Empty entered before departure)
- Rehearsal mode with simulated traffic, weather, and evasion scenarios
- Passive SDR detection of law enforcement and surveillance cameras

### Drive (File Management)
Organizational file storage and sharing within the platform.

### Situations Module
Real-time event and threat tracking with aging pins, environmental intelligence (weather, terrain line-of-sight, light conditions), and AI threat assessment heat mapping.

### Contacts & Relationships
Organizational relationship management integrated across all modules.

### Business Deals Tracking
Deal pipeline and status tracking built into the platform.

---

## Field Hardware

### Vehicle Node (Two-Unit Split Design)

**Roof Panel** (wide, thin, sealed):
- Compute bay: Raspberry Pi 5, RTL-SDR, u-blox GPS, OBD-II interface (screwed shut, passive cooled)
- Networking bay: Dual-WAN LTE modem/router with IP67 bulkhead ethernet port for Starlink cable
- External antennas: LoRa whip, cellular puck, GPS patch (or combo shark-fin)

**Cabin Unit** (dash/console mounted):
- 7" touchscreen
- Meshtastic LoRa radio (kept in cabin so mesh relay survives roof panel failure)
- LiPo battery with power management board (ignition sense, 30-60s clean shutdown)
- Single USB-C or ribbon cable connection to roof panel

**Connectivity:** Starlink primary backhaul, 4G LTE automatic failover.

### MANET Field Unit (Per-Operator)
- MANET radio (mesh networking)
- Radio jack for handheld
- Encrypt/decrypt module (radio is a dumb pipe, never sees plaintext)
- Self-contained battery

### Field Comms Architecture
Everything encrypted, always. The MANET unit handles all encrypt/decrypt so the radio hardware never touches plaintext. Starlink is primary backhaul to HQ through VPN. HF radio (Xiegu G90) is automatic fallback when Starlink drops. Field hub sits on high ground overlooking the operational area.

---

## Drone Integration

Drones run ArduPilot. BLACKLINK provides check-only oversight toward drones, not direct control. Available commands from BLACKLINK:
- Loiter
- Orbit path
- Follow
- Waypoint

That's it. No manual flight control. No firmware pushes. No kill switch from BLACKLINK. If internet drops, the drone keeps its last task and field operators retask locally through ATAK on the mesh. BLACKLINK auto-syncs missed data when connectivity restores.

This is intentional. Resilience over control.

---

## Security

- Biometric access with role-based views
- Encrypted data at rest and in transit
- Own-login authentication (no Google/OAuth sign-in)
- Matrix account linking (one-time setup, reconnect only on server URL change or compromise)
- VEIL protocol ensures data sovereignty at every layer
- Interoperability module supports CoT, VMF, and Link 16

---

## Infrastructure

Self-hosted. The reference deployment runs on dedicated rack hardware with encrypted disks, connected through a private Tailscale tailnet. Backup power is designed for 24+ hours of autonomous operation.

BLACKLINK OS is built to run on hardware you can put your hands on.

---

## Philosophy

Most platforms in this space are built to be sold. They're designed around contracts, compliance checklists, and quarterly earnings. The user is a line item.

BLACKLINK is built to be used. By the people who built it. For as long as they need it. The architecture reflects that: no telemetry, no usage tracking, no analytics dashboard watching what you do. The platform serves the operator, not the other way around.

If you're looking for a polished enterprise product with a sales team and an onboarding specialist, this isn't it. If you're looking for a system that actually works when the grid goes down and nobody's coming to help, keep reading.

---

## Status

Active development. Not currently accepting outside contributions.

---

## License

BLACKLINK OS is released under the **BLACKLINK Proprietary License v1.0**. See [LICENSE](LICENSE) for full terms.

**VEIL (Verified Encrypted Intelligence Layer)** is proprietary technology. All rights reserved.

---

*Built for the people who show up when it matters.*
