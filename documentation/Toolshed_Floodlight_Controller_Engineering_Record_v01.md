# Toolshed Floodlight Controller — Engineering Record

| Document control | Value |
|---|---|
| Document revision | v01 |
| Date | 8 December 2026 |
| Installed controller | R05 |
| Status | Working engineering baseline — acceptance pending |
| Intended location | `/config/documentation/toolshed_floodlight/` |
| Companion document | Illustrated Technical Manual P01 (not yet produced) |

> **Evidence boundary:** This record consolidates the project discussion and reported commissioning results. It is not a fresh inspection of the installed R05 YAML. Exact source, trace exports and original log files should be retained alongside this record. Reported switch state is not independent proof of physical illumination.

## Contents

1. Purpose and requirements
2. Approved operational policy
3. Architecture and interfaces
4. Countdown and recovery logic
5. Audit register
6. Installation and dependency control
7. Revision history
8. Commissioning evidence
9. Outstanding acceptance tests
10. Operational limitations and maintenance
11. Backup and rollback
12. Documentation and acceptance control

## 1. Purpose and requirements

The original problem was competing automations independently controlling the toolshed floodlight. A later request could be interrupted by an earlier automation's OFF action. The kitchen door early-morning use case must be supported without requiring a person to remain visible to a camera.

| ID | Requirement |
|---|---|
| FR01 | One authoritative countdown for the toolshed floodlight. |
| FR02 | Qualifying events grant the configured duration from acceptance. |
| FR03 | Prevent premature interruption by overlapping requests. |
| FR04 | Requesters must not independently switch the floodlight OFF. |
| FR05 | A new request must never shorten an existing deadline. |
| FR06 | Recover the correct desired state after Home Assistant restart. |
| FR07 | Preserve existing camera notifications, snapshots and monitoring. |
| FR08 | Provide dashboard manual OFF. |
| FR09 | Manual OFF cancels the active countdown. |
| FR10 | Subsequent qualifying requests may activate again. |

## 2. Approved operational policy

### 2.1 Request matrix

| Source | Entity | Accepted edge | Automatic eligibility |
|---|---|---|---|
| Kitchen door | `binary_sensor.kitchen_door_contact_opening` | off → on | Night only |
| Driveway gate | `binary_sensor.driveway_gate03` | Both open and close | Night only |
| Driveway person | `binary_sensor.driveway_person` | off → on | Night only |
| Driveway vehicle | `binary_sensor.driveway_vehicle` | off → on | Night only |
| Toolshed person | `binary_sensor.toolshed_person` | off → on | Night only; no three-second qualification |
| Driveway/toolshed animal | Detection | None | Excluded |
| Toolshed vehicle | Detection | None | Excluded |
| Dashboard manual ON | Controller switch | Explicit request | Day or night |
| Dashboard manual OFF | Controller switch | Explicit request | Day or night |

Night means `sun.sun` is `below_horizon`. Sunrise blocks new automatic requests but does not cancel an already accepted countdown. This supersedes the earlier proposed immediate sunrise cutoff. Sustained detection does not continually renew the deadline; a new qualifying edge is required. Driveway person detection does not depend on Margo Working. There is no maximum continuous illumination duration while qualifying requests continue.

The independent back garden floodlight (`light.back_garden_floodlight`) retains gate-based operation with a fixed eight-minute period and restart-mode automation. It is not governed by the toolshed countdown. Manual notification tests must not activate or renew the toolshed light.

## 3. Architecture and interfaces

```mermaid
flowchart TD
  A[Automatic sensor edges] --> B[Night eligibility]
  B --> C[Serialized controller manager]
  D[Dashboard manual requests] --> C
  E[Startup / connectivity / timer / periodic reconciliation] --> C
  C --> F[Authoritative absolute deadline]
  F --> G[Display timer and controller state]
  C --> H[Command worker]
  H --> I[Tapo P110M reported state]
  I --> H
  H --> C
  C --> J[Audit log and unexpected-condition notification]
```

### 3.1 Entity register

| Entity | Function |
|---|---|
| `switch.kasa_tool_shed_flood_light` | Physical plug control and reported state |
| `switch.toolshed_floodlight_control` | Dashboard manual request interface; desired state |
| `input_datetime.toolshed_floodlight_expiry` | Absolute deadline |
| `input_number.toolshed_floodlight_duration` | Future request duration, 1–60 minutes; normal setting 8 |
| `input_text.toolshed_floodlight_source` | Activation source |
| `timer.toolshed_floodlight` | Secondary display countdown |
| `sensor.toolshed_floodlight_controller_status` | Controller health |
| `input_boolean.toolshed_floodlight_retry_exhausted` | Retry exhaustion latch |
| `input_text.toolshed_floodlight_audit_context` | Pending audit confirmation context |
| `input_text.toolshed_floodlight_audit_last_warning` | Unexpected-warning deduplication |
| `notify.file_3` | File audit destination |

Manager automation identifier observed in earlier trace: `automation.toolshed_floodlight_automatic_requests` (verify entity ID against installed registry). Five script roles: command worker, log, timer synchronization, audit confirmation and unexpected-condition handler. Exact R05 script identifiers and source line references remain to be verified from installed YAML.

Internal events include `toolshed_floodlight_request` and `toolshed_floodlight_result`. Manual request values are `manual_on` and `manual_off`. These are internal interfaces; do not use arbitrary events in production. A future reference stub must be checked against installed source before release.

### 3.2 Dashboard interpretation

| Health | Meaning |
|---|---|
| Standby | No active deadline; reported physical switch OFF |
| Active | Active deadline; reported physical switch ON |
| Recovering | Command worker operating |
| Unavailable | Physical switch state unavailable or invalid |
| Command failed | Desired/reported mismatch with worker not operating; not necessarily proof of retry exhaustion |

Timer Idle and controller Standby are different concepts. During an outage the desired controller may be ON while the physical state is unavailable. Timer is a display aid, not the authority for expiry.

## 4. Countdown and recovery logic

### 4.1 Absolute deadline

Conceptual Jinja calculation (not a complete paste-ready package):

```jinja
{{ [old_deadline, now_ts + duration * 60] | max }}
```

The configured duration is sampled on a new accepted request. Changing the helper alone does not alter an active countdown. For example, an 8-minute request at 16:30 expires at 16:38. Changing the helper to 2 minutes at 16:31 has no effect. A new request at 16:33 protects 16:38; one at 16:37 extends it to 16:39. Durations are not cumulatively added. Actual implementation may round timestamps, as observed in one-second deadline differences.

Manual OFF clears the deadline and cancels the timer. The internal idle sentinel is `2000-01-01 00:00:00`; it is not a real scheduled expiry and should not appear in ordinary human-readable recovery messages.

### 4.2 Reconciliation and command policy

The manager serializes requests; command confirmation runs separately so long waits do not block acceptance. The approved worker policy is an initial command plus three retries, 10-second confirmation window and 30-second retry interval. Periodic reconciliation is approximately every minute and must not bypass retry exhaustion. New requests and connectivity recovery permit reevaluation. Avoid commands when the reported state already matches the desired state. Stale worker results must not override current intent.

| Situation | Required behaviour |
|---|---|
| Restart before expiry | Preserve original deadline; restore remaining time |
| Restart after expiry | Require OFF, not a fresh countdown |
| Connectivity lost before expiry | Retain deadline; report unavailable |
| Connectivity restored before expiry | Reconcile ON for remaining time only |
| Expiry while unavailable | Clear desired ON; retain pending OFF audit context |
| Connectivity restored after expiry | Reconcile OFF and confirm actual reported state |
| Already matching state | Confirm reported state without redundant command |
| Sunrise during active countdown | Finish accepted countdown normally |

P110M native auto-off was verified disabled during dependency investigation. Default State is Last "On" State (verified 8 December). The controller remains authoritative; restoration of plug power may briefly restore its previous state before HA detects recovery. No watchdog or automatic plug power cycling is approved.

## 5. IOS070 audit register

| Code | Meaning |
|---|---|
| IOS070A | Initial automatic activation |
| IOS070B | Automatic renewal / deadline protected |
| IOS070C | Scheduled expiry and OFF confirmation |
| IOS070D | Manual ON / renewal |
| IOS070E | Manual OFF / cancellation |
| IOS070F | Kasa connectivity lost |
| IOS070G | Kasa connectivity restored |
| IOS070H | Controller startup |
| IOS070I | Command failure |
| IOS070J | Retry exhaustion |
| IOS070K | Invalid expiry |
| IOS070L | Unexpected or unclassified condition |

Audit requirements: distinguish acceptance from confirmation, initial/extended/protected deadlines, active/idle/expired recovery, scheduled OFF from actual reported confirmation, and command issued from already matching feedback. Do not infer a physical transition. Do not describe an uninterrupted absolute countdown as paused or resumed.

IOS070L follows the approved detect, record and notify pattern. A detailed file log is generated for a new warning signature; identical repetitions are suppressed in the log while a single persistent notification is updated. Notification ID: `toolshed_floodlight_unexpected_condition`. Manual dismissal is required. Normal daylight rejection, stale valid results, protected deadlines and ordinary recovery are not unexpected conditions. The mechanism cannot catch every possible template, runtime or logging failure.

## 6. Installation and dependency control

| File | Role / commissioning action |
|---|---|
| `/config/packages/toolshed_floodlight_controller.yaml` | Central controller, currently R05 |
| `/config/packages/toolshed_motion.yaml` | R05 camera notification package; independent lighting removed |
| `/config/packages/driveway_motion.yaml` | R16 camera notification package; independent lighting removed |
| `/config/packages/redacted_working_driveway_floodlight_yaml.disabled` | Retired competing lighting package |
| `/config/automations.yaml` | Gate automation R02, ID `1764348976612`; back garden light only |
| `/config/dashboard/view_garden.yaml` | R03 dashboard, duration helper exposed |

Original toolshed and driveway packages and dashboard were retained as disabled files. Preserve unrelated monitoring and camera notification logic. The dependency investigation searched YAML and `.storage` for physical entity/device references; no additional competing executable controller was identified within the inspected scope. External apps, dynamic references and uninspected future changes remain residual risks.

## 7. Revision history

| Revision | Change / evidence |
|---|---|
| R03 | Central controller commissioning baseline; operational tests passed; recovery audit deficiencies identified |
| R04 / R04a | Improved audit context, expiry confirmation and unexpected-condition reporting; R04a operational recovery tests completed |
| R05 | DEF01 timestamp precedence correction; IMP01 manager trace target 100; IMP02 five script trace targets 50; IMP03 explicit command-issued versus already-matching confirmation wording |

R05 configuration check passed and HA restarted. Extended trace retention beyond the previous five entries was observed for all six components; exact configured maxima have not been independently source-verified or saturation-tested. No R06 is presently proposed.

### DEF01 — timestamp precedence

R04a recovery after expiry displayed `1796726558` instead of a formatted date. The conditional expression must be grouped before applying the timestamp filter. Read-only HA Template test under R05:

```jinja
{% set pending = {'code': 'IOS070C', 'deadline': 1796726558} %}
{% set old_deadline = as_timestamp('2000-01-01 00:00:00') %}
Previous countdown expired — Original deadline: {{ (pending.get('deadline', old_deadline) if pending.get('code') == 'IOS070C' else old_deadline) | timestamp_custom('%d %b %H:%M:%S', true) }} — Required state: OFF
```

Observed: `Previous countdown expired — Original deadline: 08 Dec 10:42:38 — Required state: OFF`.

Status: expression PASS; installed source verification and full R05 expired-outage recovery retest remain outstanding. No dedicated garage trip is justified solely for this formatting check.

## 8. Commissioning evidence

All times below are local December UK times. PASS means the stated observation supports the test objective, not that every possible failure mode has been exercised. Evidence is transcribed or summarized from commissioning discussion; original exports are not embedded.

| Reference | Date | Objective / observed result | Status |
|---|---|---|---|
| J.01–03 | 7 Dec | Backup, dependency changes, configuration validation, restart and baseline entities | PASS reported |
| J.04–06 | 7 Dec | Duration adjustment, manual ON and natural expiry; 08:27:33 request, 08:35:34 expiry | PASS |
| J.07 | 7 Dec | Two manual cancellation cycles; no obsolete expiry observed | PASS |
| J.08 | 7 Dec | Renewal 09:18:11 moved deadline 09:25:11 → 09:26:12; remained active past original deadline | PASS |
| J.09 | 7 Dec | Helper changes alone preserved active deadline; shorter request protected, longer extended | PASS |
| J.10 kitchen | 7 Dec | 16:06:57 initial; subsequent renewals; expiry 16:19:47 | PASS |
| J.12A | 7 Dec | Genuine daylight kitchen, gate, driveway person and toolshed person events; no activation | PASS for observed types |
| J.13 | 7 Dec | Idle and active HA restart; original active deadline preserved | PASS operational |
| J.14 | 7 Dec | Idle/active/expired connectivity recovery; audit deficiencies identified | PASS operational |
| J.15 | 7 Dec | Manual camera notification tests; Firefox thumbnail and manual-run wording; no IOS070 activation | PASS observed channel |
| J.16.07A/B | 7 Dec | R04a natural expiry and manual cancellation | PASS |
| J.10 multi-source | 8 Dec | Morning dog walk, kitchen/person/gate requests; expiry 06:14:20 | PASS |
| J.16.07C | 8 Dec | Shorter duration protected 09:30:09; restored 8-minute request extended to 09:32:31 | PASS |
| J.16.07D | 8 Dec | Restart 09:35:33 retained 09:42:40 deadline; natural expiry | PASS |
| J.16.07E | 8 Dec | Six power-removal/restoration steps; see detailed record below | PASS operational; DEF01 |
| J.16.08 | 8 Dec | Worker trace confirmed corrective OFF command; plug default-state setting verified | PASS |
| J.16.10 | 8 Dec | Invalid request, duplicate suppression, changed signature and malformed result | PASS |
| J.16.14 | 8 Dec | R05 startup; authentication repair; already-matching OFF confirmation | PASS after repair |
| J.16.15 | 8 Dec | R05 ON/OFF command wording, expiry, trace retention and IOS070L | PASS observed scope |
| J.16.16 | 8 Dec | Corrected expired-deadline expression in HA Template editor | PASS expression only |
| J.10 R05 | 8 Dec | 16:17:48 kitchen activation; 16:25:49 expiry | PASS |

### 8.1 Morning multi-source test — 8 December

Initial kitchen request 05:52:00, deadline 06:00:01. Driveway person requests at 05:53:32, 05:54:45 and 05:56:54. Gate transitions between 05:57:07–05:57:15 and 06:04:53–06:05:04. Final kitchen request 06:06:19, deadline 06:14:20. OFF confirmed at 06:14:20. Fifteen requests: one initial, twelve extensions, two protected. Rapid gate transitions may represent real movement or contact chatter; not diagnosed. No return driveway-person event was recorded in supplied sequence.

### 8.2 Detailed power-loss recovery — J.16.07E

The user physically unplugged the P110M from the mains; these tests combine power and communications loss, not network-only loss.

| Step | Evidence | Result |
|---|---|---|
| E01 | 09:52:54 F, idle, required OFF | PASS |
| E02 | 10:05:20 G, restored, OFF confirmed | PASS |
| E03 | 10:16:34 F, deadline 10:26:29 retained, remaining 09:54 | PASS |
| E04 | 10:19:22 G, same deadline, remaining 07:06; expiry 10:26:29, OFF confirmed 10:26:32 | PASS |
| E05 | 10:27:37 manual ON, deadline 10:42:38; 10:32:18 F; expiry while unavailable | PASS, no false confirmation |
| E06 | 10:45:53 G, expired deadline displayed as epoch; OFF confirmed 10:45:57 | PASS operational; formatting defect |

E06 confirmation delay: 199 seconds from scheduled expiry, approximately four seconds from detected recovery. Worker trace run `55082d098771b09e14d42bea5faa5536` shows `switch.turn_off` issued at 10:45:53.580821 and confirmed result at 10:45:57.074068, first attempt. This supports corrective command execution and reported state, not independently observed lamp illumination.

### 8.3 Unexpected-condition test

R04a: `commissioning_test` at 11:21:05 generated log and persistent notification. Repeats at 11:24:14/20/28 did not generate new log entries; notification timestamp updated. `commissioning_test_02` at 11:26:46 generated a new log, and malformed result at 11:28:16 generated a distinct warning. Single notification retained. R05 regression: request `commissioning_R05_trace_test` at 12:17:05 generated IOS070L and matching notification. Dismissal was requested; final dismissal not explicitly confirmed.

### 8.4 R05 startup and trace evidence

Startup 11:44:23 reported no active countdown and required OFF. P110M authentication expired repair appeared; reauthentication restored Standby at 11:50:40. Cause not established; no evidence R05 caused authentication expiry. Recovery confirmation explicitly stated no command issued because required OFF was already reported.

| Component | Visible trace count observed | Configured target |
|---|---:|---:|
| Manager | 30 | 100 |
| Worker | 7 | 50 |
| Log | 12 | 50 |
| Timer synchronization | 9 | 50 |
| Audit confirmation | 32 | 50 |
| Unexpected condition | 6 | 50 |

Counts demonstrate retention beyond five, not maximum capacity. UI showed an unexpected Save prompt when inspecting a YAML-defined script; user chose Don't save. No migration or code edit was reported.

### 8.5 R05 manual cycle

11:52:25 manual ON accepted, deadline 12:00:26; ON command confirmation 11:52:26. Scheduled OFF and OFF command confirmation at 12:00:26. Dashboard returned to OFF, 8 minutes, Idle, Standby. Confirmation delay zero at recorded timestamp resolution.

### 8.6 R05 evening kitchen cycle — latest evidence

```text
08 Dec: 16:17:48 - IOS070A: Kitchen door — Initial activation — Assigned duration: 08:00 — Deadline: 08 Dec 16:25:49 — Accepted: 08 Dec 16:17:48
08 Dec: 16:17:49 - IOS070A: Kitchen door — Required ON state reported confirmed at 08 Dec 16:17:49 — Request/recovery: 08 Dec 16:17:48 — Deadline: 08 Dec 16:25:49 — Assigned duration: 08:00 — Floodlight ON command issued in this worker episode. Reported state only; physical transition not inferred.
08 Dec: 16:25:49 - IOS070C: Scheduled OFF: 08 Dec 16:25:49 — OFF confirmation pending; reported state: on.
08 Dec: 16:25:49 - IOS070C: Expiry — Required OFF state reported confirmed at 08 Dec 16:25:49 — Scheduled OFF: 08 Dec 16:25:49 — Confirmation delay: 0s — Floodlight OFF command issued in this worker episode. Reported state only; physical transition not inferred.
```

Result: PASS, complete automatic R05 cycle. No additional renewal in supplied sequence.

## 9. Outstanding acceptance tests

| Test | Procedure / acceptance criterion | Status |
|---|---|---|
| Nighttime toolshed person | Genuine new detection; A or B identifying source; correct deadline | Pending |
| Nighttime driveway vehicle | Genuine vehicle edge; A or B identifying source; correct deadline | Pending |
| Excluded detection types | Correlate animal and toolshed vehicle edges with absence of controller request; account for simultaneous eligible events | Remaining verification |
| Daylight driveway vehicle | Genuine vehicle edge above horizon; no activation or renewal | Pending |
| Sunrise crossing | Observe an accepted active countdown across sunrise; no premature OFF; no new automatic request after sunrise | Pending |
| DEF01 installed source | Inspect exact R05 conditional/filter grouping and trace settings | Pending |
| R05 expired recovery | Collect naturally occurring recovery evidence showing formatted original deadline | Deferred evidence |
| Command failure/exhaustion | No independent forced failure test completed; decide acceptance treatment | Untested |
| Extended HA outage beyond deadline | No independent runtime test completed | Untested |
| J.17 / K | Review evidence, limitations, documents and user acceptance | Pending |

Use genuine household events rather than unnecessary physical trips. Keep normal duration at eight minutes. Collect IOS070 logs after 16:25:49 on 8 December. For negative tests, collect source sensor history as well as logs: absence of a log alone does not establish a detection occurred. Do not manipulate `sun.sun` or introduce a temporary bypass.

## 10. Operational limitations and maintenance

- HA may detect loss/recovery after a polling delay. Events occurring while HA is offline may be missed. Abrupt power loss may lose recent helper persistence.
- Reported plug state is not a direct measurement of light output. Last On State may restore the plug before HA reconciliation.
- External manual plug control may be reversed by the controller. Use the dashboard controller for ordinary operation; coordinate maintenance before external switching.
- No automatic watchdog, camera power cycling or plug power cycling is authorized.
- Retain camera notifications and independent back garden lighting. Do not reintroduce direct physical plug control in requester packages.
- Trace retention is finite; export important traces promptly. Preserve logs and sensor history before recorder retention removes evidence.
- Retry failure paths and concurrency edge cases are not exhaustively tested. Do not infer a full reliability guarantee from successful normal cycles.

## 11. Backup and rollback

Confirmed earlier backup checkpoint: `2026_december_07b_b4_toolshed_floodlight_controller_R03_ install` (name as recorded in discussion). A pre-R05 backup was reported; exact filename needs confirmation. Recommended full-volume R05 checkpoint: `2026_december_08b_HA_Toolshed_Floodlight_R05_Regression_Passed`. Completion of this latest backup has not been confirmed.

Rollback must restore a coherent set of controller, requester packages, gate automation and dashboard. Do not enable legacy direct lighting automations while the central controller remains active. Before any rollback, capture current logs and source, identify the matching backup, obtain user authorization, validate configuration and verify standby/activation/expiry after restart. A full-volume restore is disruptive and is not required for ordinary read-only investigation.

## 12. Documentation and acceptance control

This Markdown file is the authoritative working engineering record, subject to source reconciliation. The illustrated DOCX will provide operator-focused diagrams, screenshots, procedures and troubleshooting. A commented disabled program stub is a separate proposed deliverable, not active configuration. The separate HA lifecycle audit package is deferred and outside this controller's scope.

### Document revision register

| Revision | Date | Description |
|---|---|---|
| v01 | 8 Dec 2026 | Initial consolidated engineering baseline through R05 evening kitchen test; open tests and evidence boundaries recorded |

### Acceptance checklist

- [ ] Reconcile exact installed R05 source and entity identifiers.
- [ ] Complete or explicitly accept outstanding operational tests and limitations.
- [ ] Confirm full-volume backup filename and completion.
- [ ] Archive original logs, traces and relevant screenshots.
- [ ] Produce and review illustrated technical manual and reference stub.
- [ ] Obtain user acceptance and update document revision/status.

**End of working record — v01.**
