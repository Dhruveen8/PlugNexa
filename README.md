# PlugNexa

### Every Charger. A New Possibility.

**Discover · Connect · Charge · Earn**

Project proposal | iQOO Builders Cup | Round 1 – Open Innovation

> PlugNexa is a proposed mobile-first EV charging marketplace that unlocks spare capacity in existing charging infrastructure.

**Project status:** Concept stage. Features, integrations and financial assumptions described below are proposed, not implemented or validated.

## 1. Problem statement

EV drivers can face limited charging access, uncertain availability, incompatible connectors, waiting times and range anxiety. Apartment residents without dedicated chargers and drivers travelling outside their usual charging network are particularly affected. Meanwhile, suitable privately owned chargers may remain idle when their owners are not using them.

Installing more public charging stations is important, but existing charging capacity could also be used more effectively.

## 2. Proposed solution

PlugNexa applies the sharing-economy model to EV charging. Homeowners, residential societies, hotels, offices and other businesses can offer spare charging capacity on their own terms. Drivers can discover compatible residential, commercial and public charging options in one mobile application, compare prices and reserve participating chargers.

Hosts control availability, access rules and pricing, subject to applicable requirements. PlugNexa does not initially manufacture chargers or operate a utility. Public-network discovery and booking depend on authorised data access and operator integrations.

## 3. Target users

| Stakeholder | Proposed benefit |
|---|---|
| EV car, two-wheeler and three-wheeler drivers | Compatible charging options |
| Apartment residents | Access beyond dedicated home charging |
| Home charger owners | Income from spare capacity |
| Societies, hotels, offices and parking operators | Controlled access and charger utilisation |
| Delivery personnel and fleets | More predictable charging opportunities |
| Charging network operators | Discovery and potential partner bookings |
| Platform administrators | Verification, support and marketplace oversight |

## 4. Key innovations

| Module | Proposed functionality |
|---|---|
| Hybrid Charging Network | Residential, commercial and public charging discovery in one interface |
| SmartRoute | Suggest charging stops using destination, driver-entered battery range, compatibility and availability |
| SmartMatch | Rank chargers by compatibility, distance, price and reliability |
| SOS Mode | Prioritise nearby compatible chargers and urgent access requests; not a guaranteed rescue service |
| SmartEstimate | Estimate cost and duration using vehicle and charger inputs |
| PlugNexa Trust | Host verification, access controls, ratings, QR session records and incident reporting |
| PlugNexa Business | Future fleet and property charging management tools |

The innovation is the proposed combination of community charging, mobile intelligence and a dependable booking workflow, not a claim that peer-to-peer charging is new.

## 5. Mobile relevance and iQOO integration

The smartphone is the driver's charging companion and the host's management interface.

| Mobile capability | Application |
|---|---|
| GPS | Nearby discovery, navigation and route-aware recommendations |
| Camera | Scan QR booking tokens and capture charger labels during onboarding |
| On-device text recognition | Extract candidate charger specifications for host confirmation |
| Voice | Hands-free charger search and spoken guidance, subject to safe driving restrictions |
| On-device AI where supported | Personalised ranking and assisted label recognition |
| Biometrics | Secure local account access through OS authentication |
| Haptics and audio | Booking confirmations and timely reminders |
| iQOO performance and display | Responsive maps, smooth interactions and efficient local processing |
| Mobile connectivity | Booking synchronisation and host updates |

The prototype will use standard Android capabilities where possible. Device-specific AI and performance features must be verified on the selected iQOO model. Battery state will initially be entered by the driver; automatic vehicle telemetry requires supported vehicle integrations.

## 6. Product experience

### Driver application

- Vehicle profile and connector compatibility filters
- Map and list views with pricing, power and availability
- SmartRoute, SmartMatch, SOS and SmartEstimate
- Reservation requests, confirmations and navigation
- QR-based arrival verification, booking history and feedback
- Payment records, cancellation, refunds and support

### Host application

- Identity and site-permission verification
- Charger listing with photos, connector, power and access rules
- Availability calendar, pricing and booking acceptance
- Temporary listing pause and guest verification
- Earnings, payout records and utilisation analytics
- Incident reporting and multiple charger management

### Administration

Listing approval, user management, booking oversight, refunds, disputes, audit logs, safety incident escalation and operational metrics.

## 7. How it works

```mermaid
flowchart TD
    H[Host lists charger] --> V[Permission and safety review]
    V --> A[Approved listing and availability]
    D[Driver adds vehicle and destination] --> M[Compatibility and location matching]
    A --> M
    M --> B[Select slot and review price]
    B --> C[Host confirmation and booking]
    C --> N[Navigation and access instructions]
    N --> Q[QR arrival verification]
    Q --> S[Charging session]
    S --> P[Completion and payment record]
    P --> R[Feedback and host payout]
```

QR verification records arrival or booking confirmation; it does not prove energy delivery. Accurate energy billing requires appropriate metering.

## 8. Technical feasibility

| Layer | Proposed technology |
|---|---|
| Mobile app | Flutter / Android |
| Admin dashboard | React |
| Backend | Node.js and Express |
| Database | PostgreSQL and PostGIS |
| Authentication and notifications | Firebase services |
| Maps | Google Maps APIs or suitable alternative |
| Payments | Simulated initially; compliant payment provider later |
| Recommendations | Rule-based scoring initially; ML only if justified |
| Future charger connectivity | Supported manufacturer APIs / OCPP |

```mermaid
flowchart LR
    D[Driver app] --> API[Backend API]
    H[Host app] --> API
    A[Admin dashboard] --> API
    API --> B[Booking and availability]
    API --> M[Matching and route engine]
    API --> DB[(Geospatial database)]
    API --> X[Maps and notifications]
    API -. Future .-> P[Payments and charger APIs]
```

Core records: users, vehicles, host profiles, charger listings, availability slots, bookings, payment records, incidents and audit events. Server-side slot locking prevents double booking. Booking, payment and payout states remain separate. Role-based access, encrypted transport and minimal personal-data collection are planned.

### Hackathon demonstration scope

Use sample listings and simulated transactions to demonstrate discovery, compatibility, host availability, booking, route recommendations, urgent discovery, cost estimates and QR verification. No new physical charging hardware is required for this software demonstration. Real-time charger status, remote control and automated energy billing are outside the initial scope.

## 9. Business model and electricity pricing

Potential revenue streams include booking commissions, disclosed convenience fees, premium host tools, fleet subscriptions and commercial partnerships. Pricing could be per session, time slot or measured kWh, subject to metering and regulatory feasibility.

Illustrative transaction only:

| Item | Amount |
|---|---:|
| Customer booking value | INR 200 |
| Platform commission (assumed 10%) | INR 20 |
| Host share before expenses | INR 180 |
| Assumed platform variable costs | INR 8 |
| Platform contribution before fixed costs and taxes | INR 12 |

Host earnings must account for electricity, wear, access effort and applicable taxes. These figures are assumptions, not forecasts or validated prices. Commission is not profit. Actual tariffs, payment costs, refunds, acquisition costs and repeat usage must be tested.

## 10. Trust, safety and privacy

- Verify host identity, property authority, equipment specifications and relevant permissions.
- Require competent electrical safety review before opening private chargers to real bookings.
- Protect exact residential addresses until appropriate confirmed-booking disclosure.
- Distinguish host-confirmed availability from hardware-supported live status.
- Publish clear access, parking, cancellation, refund and complaint procedures.
- Suspend unsafe or inaccurate listings and maintain an incident escalation process.
- Use secure payment providers and avoid storing raw card details.
- Review Indian electricity rules, DISCOM tariffs, property permissions, tax, privacy, consumer protection and insurance before commercial operation.

## 11. Competitive positioning

Existing networks such as Bolt.Earth, Statiq, Tata Power EZ Charge and ChargeZone are alternatives or potential partners. The project does not claim to be India's first charger-sharing marketplace. Its proposed advantage is a reliable, locally dense hybrid network with mobile-first matching, reservations and route-aware discovery. Competitor capabilities and actual differentiation require validation.

## 12. Real-world impact

PlugNexa aims to improve charging accessibility, reduce uncertainty and unnecessary detours, create incremental host income and increase utilisation of existing infrastructure. It may particularly benefit drivers without home charging and communities with limited public charging options. These outcomes are goals, not measured results. Residential AC charging may not meet urgent fast-charging needs.

## 13. Validation and implementation roadmap

| Phase | Deliverables |
|---|---|
| Round 1 | Idea proposal and product architecture |
| Hackathon prototype | Mobile workflows, sample listings and simulated bookings |
| Discovery | Interview 20 drivers and 10 potential hosts; evaluate alternatives and pricing |
| Controlled pilot | Recruit 15–25 candidate hosts, aim for 10–15 permission-cleared listings and 20 completed bookings |
| Commercial MVP | Real payments, verification, support and reliable operations |
| Advanced development | Supported charger telemetry, metering and business tools |
| Expansion | Replicate proven local operations and partnerships |

Pilot targets are proposed, not completed milestones. Choose one compact geography and customer segment before expansion. An initial 90% booking completion target can be tested; any safety-critical incident requires immediate action regardless of aggregate performance.

Track useful search matches, verified active hosts, booking completion, compatibility failures, repeat usage, host retention, refunds, incidents, customer acquisition cost and contribution per booking.

## 14. Advantages and challenges

| Advantages | Challenges |
|---|---|
| Uses existing charging capacity | Host density and availability |
| Potentially lower infrastructure investment | Safety, permissions and liability |
| Additional host income | Electricity cost and pricing uncertainty |
| Unified mobile discovery | Hardware and operator interoperability |
| Potentially scalable marketplace | Low transaction margins and competition |

## 15. Alignment with hackathon judging criteria

| Criterion | Weight | Proposal response |
|---|---:|---|
| Innovation | 25 | Hybrid network, SmartRoute, SmartMatch and trust workflows |
| Mobile relevance | 25 | GPS, camera, voice, biometrics, haptics and supported on-device AI |
| Feasibility | 25 | Existing infrastructure, standard software stack and phased pilot |
| Real-world impact | 25 | Charging access, host income and infrastructure utilisation |

## 16. References and acknowledgements

The PlugNexa concept is developed from the team's original home-charger sharing proposal. The supplied *ChargeShare Startup Master Guide & Implementation Playbook*, version 1.0 (9 October 2026), informed the proposed marketplace operations, verification, pricing experiments and pilot framework. Its financial and operational targets are illustrative. The team should confirm permission to use any third-party material before publication; this proposal does not reproduce the guide in full.

Further research resources (not independently reverified for this submission):
- [Bureau of Energy Efficiency](https://beeindia.gov.in/)
- [Ministry of Power](https://powermin.gov.in/)
- [PM E-DRIVE](https://pmedrive.heavyindustries.gov.in/)
- [Bolt.Earth](https://bolt.earth/)

---

**PlugNexa — Turning existing chargers into a connected charging network.**
