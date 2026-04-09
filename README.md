# Grideōs Simulation Documentation

Technical documentation for the Grideōs interactive simulation suite. 12 live demonstrations covering cybersecurity detection pipelines and spatial intelligence applications.

## Live Simulations

### Grideōs Spatial Platform

| Simulation | Description | Link |
|-----------|-------------|------|
| Surface Parking Enforcement | ZK privacy-preserving parking enforcement with LiDAR plate capture and asymmetric encrypted enforcement | [Launch](https://sim.grideos.com/sim/grideos-parking) |
| Underground Parking Guidance | Multi-level GPS-denied vehicle guidance via LiDAR node handoff with ZK session hash identity | [Launch](https://sim.grideos.com/sim/grideos-underground) |
| Construction Logistics | 3D volumetric load estimation with anomaly detection for manifest discrepancies | [Launch](https://sim.grideos.com/sim/grideos-logistics) |
| YYC Airport Terminal | Perimeter security and crowd density analysis with ICAO Annex 17 compliance | [Launch](https://sim.grideos.com/sim/grideos-airport) |
| Retail Analytics | Customer flow analysis, dwell anomaly detection, and asset protection | [Launch](https://sim.grideos.com/sim/grideos-retail) |

### Ironwall Cybersecurity

| Simulation | Description | Link |
|-----------|-------------|------|
| Edge Judge Detection | Full detection flow: WebAuthn attestation, Groth16 proof verification, Cryptographic Guillotine, session isolation, ZK broadcast | [Launch](https://sim.grideos.com/sim/edge-judge) |
| Hardware Breach Detection | LiDAR/ToF scanning, breach detection, IMU safety kill switch, IEC 60825-1 compliance | [Launch](https://sim.grideos.com/sim/spatial-node) |
| 5-Layer Verification | Hardware attestation, WebAuthn challenge, session isolation, ZK proofs, integrated verdict | [Launch](https://sim.grideos.com/sim/integrated) |
| Hospitality Scenario | Edge Judge protecting guest reservation systems with economic attrition | [Launch](https://sim.grideos.com/sim/hospitality) |
| Construction Safety | Exclusion zone enforcement, equipment kill switch, OSHA 1926 compliance | [Launch](https://sim.grideos.com/sim/construction) |

### Citadel Network Dashboard

| Dashboard | Description | Link |
|-----------|-------------|------|
| Command Dashboard | Real-time Citadel Network monitoring with Edge Judge, Heartbeat, Egress Gate, and ZK verification | [Launch](https://sim.grideos.com/dashboard) |

## Technology

- Single-file self-contained HTML (no CDN dependencies)
- React 18 with Babel standalone for JSX compilation
- Canvas-based real-time visualizations
- Served via Rust/WASM Cloudflare Workers
- Dark theme (#0a0f1a background, #00d4a0 cyan accent)

## About

Built by [Grideōs Global Corp.](https://grideos.com) | Calgary, Alberta, Canada

## License

MIT (documentation only; simulation source code is proprietary)
