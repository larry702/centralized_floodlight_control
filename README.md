# Centralize Floodlight Control

### Home Assistant — Centralized Toolshed Floodlight Management

This project consolidates multiple independent floodlight activation requests into a single controller within Home Assistant. Overlapping requests are coordinated through a shared countdown, preventing premature switch-off and providing consistent recovery and audit reporting.

## 1. Project background

Independent lighting automations can conflict when they control the same floodlight. One automation may switch it off while another still requires illumination.

This project eliminates that conflict by establishing a single controller responsible for floodlight switching decisions.

## 2. System architecture

```mermaid
flowchart TD
    A[Kitchen door] --> N[Nighttime qualification]
    B[Driveway gate] --> N
    C[Driveway person] --> N
    D[Driveway vehicle] --> N
    E[Toolshed person] --> N
    N --> F[Central floodlight controller]
    M[Dashboard manual ON / OFF] --> F
    F --> G[Shared deadline management]
    G --> H[Command and verification]
    H --> I[Tapo P110M floodlight]
    I -. Reported state .-> F
    F --> J[Health monitoring and IOS070 audit]
    classDef controller fill:#dbeafe,stroke:#2563eb,color:#172554
    classDef equipment fill:#fef3c7,stroke:#d97706,color:#451a03
    classDef monitor fill:#dcfce7,stroke:#16a34a,color:#14532d
    class F,G,H controller
    class I equipment
    class J monitor
```

*Figure 1 — Centralized floodlight control architecture.*

Qualifying automatic requests pass through nighttime qualification. Manual dashboard control is available during both daylight and darkness. Individual requesting automations no longer independently switch the toolshed floodlight.

## 3. Shared countdown management

Each accepted activation request grants a configurable lighting period, normally eight minutes. A new request can extend the existing deadline but cannot shorten it. Changing the configured duration alone does not affect an active countdown.

```mermaid
sequenceDiagram
    participant K as Kitchen door
    participant D as Driveway person
    participant C as Central controller
    participant F as Floodlight
    K->>C: 16:00 — Request 8 minutes
    C->>F: ON
    Note over C,F: Original deadline 16:08
    D->>C: 16:04 — Request 8 minutes
    Note over C,F: Extended deadline 16:12
    Note over C,F: 16:08 — Lighting remains ON
    C->>F: 16:12 — OFF
    Note over K,F: 12 minutes of continuous illumination
```

*Figure 2 — Illustrative overlapping activation requests.*

The second request extends the deadline by four minutes, rather than adding another eight minutes to the original deadline. Manual OFF can intentionally cancel the countdown.

## 4. Principal features

| Feature | Purpose |
|---|---|
| Centralized control | Eliminates conflicting switching decisions |
| Shared countdown | Coordinates overlapping requests |
| Deadline protection | Prevents premature switch-off |
| Nighttime qualification | Prevents new automatic requests during daylight; active countdowns may finish after sunrise |
| Configurable duration | Adjusts the period granted by subsequent requests |
| Manual override | Provides dashboard ON and OFF control |
| Restart recovery | Preserves valid lighting deadlines |
| Connectivity recovery | Reconciles the required state when equipment reconnects |
| Audit logging | Records activation, expiry, recovery and unexpected conditions |

## 5. Project status

The controller uses Home Assistant YAML automations, scripts, helpers and Jinja templates.

| Item | Status |
|---|---|
| Controller revision | R05 |
| Implementation | Operational |
| Regression testing | Passed within tested scope |
| Operational commissioning | In progress |
| Engineering record | v01 |
| Illustrated technical manual | Planned |

## 6. Technical documentation

The engineering record provides detailed requirements, architecture, design decisions, implementation logic, audit messages, commissioning evidence, known limitations and recovery procedures.

- `Toolshed_Floodlight_Controller_Engineering_Record_v01.md`
- `Toolshed_Floodlight_Controller_Illustrated_Technical_Manual_P01.docx` (planned)

**Documentation baseline:** 8 December 2026. Full operational acceptance remains pending.

