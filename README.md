# Centralized Floodlight Control

One Home Assistant controller for my toolshed floodlights, so automations don't fight each other or switch the lights off too early.

![Toolshed floodlight dashboard](dashboard/toolshed_floodlight_section.png)

## The problem

Several automations can control the same floodlight. One may switch it off while another still needs the light.

This project sends every request through a single controller. Overlapping requests share one countdown, so the light stays on until the last one has finished.

## How it works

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
    F --> J[Health monitoring and audit logging]
    classDef controller fill:#dbeafe,stroke:#2563eb,color:#172554
    classDef equipment fill:#fef3c7,stroke:#d97706,color:#451a03
    classDef monitor fill:#dcfce7,stroke:#16a34a,color:#14532d
    class F,G,H controller
    class I equipment
    class J monitor
```

*Figure 1: Centralized floodlight control architecture.*

Automatic requests are accepted only at night. Manual control from the dashboard works at any time.

## Shared countdown

Each accepted request grants a set lighting period, normally eight minutes. A new request can extend the current deadline but never shorten it. Changing the duration setting does not affect a countdown that is already running.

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

*Figure 2: Example of overlapping requests.*

The second request moves the deadline to eight minutes from that moment. It does not add eight minutes to the original deadline. Manual OFF cancels the countdown.

## Features

| Feature | Purpose |
|---|---|
| Centralized control | Eliminates conflicting switching decisions |
| Shared countdown | Coordinates overlapping requests |
| Deadline protection | Prevents early switch-off |
| Nighttime qualification | Blocks new automatic requests during daylight; active countdowns may finish after sunrise |
| Configurable duration | Adjusts the period granted by later requests |
| Manual override | Provides dashboard ON and OFF control |
| Restart recovery | Preserves valid lighting deadlines |
| Connectivity recovery | Restores the required state when equipment reconnects |
| Audit logging | Records activation, expiry, recovery and unexpected conditions |

## What you need

- Home Assistant
- A floodlight that Home Assistant can switch (I use a Tapo P110M)
- One or more triggers, such as door, gate, person or vehicle detection

The controller is built with YAML automations, scripts, helpers and Jinja templates. Entity names match my setup, so change them to yours before use.

## Project status

| Item | Status |
|---|---|
| Controller revision | R05 |
| Implementation | Operational |
| Regression testing | Passed within tested scope |
| Operational commissioning | In progress |
| Engineering record | v01 |
| Illustrated technical manual | Planned |

## Documentation

The [engineering record](documentation/Toolshed_Floodlight_Controller_Engineering_Record_v01.md) covers requirements, design decisions, audit messages, test evidence, known limitations and recovery procedures.

## Feedback

Suggestions and contributions are welcome. Please open an issue.
