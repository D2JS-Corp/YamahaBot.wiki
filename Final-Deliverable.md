# 1) Software Product

## 1.1 MVP Overview

The MVP enables visitor–robot interaction (STT→LLM→TTS), an admin dashboard with real‑time monitoring (MQTT), and operation in a static environment (Yamaha Museum). Implemented components:

Tablet/Visitor UI (Frontend main): audio capture, answer rendering, captions.

Admin Dashboard (Frontend dev-dashboard): telemetry (battery, position, RSSI), logs, basic route editing.

Backend: STT/LLM/TTS orchestration, REST/WebSocket endpoints, MQTT integration.

AI Agent: prompts, guardrails, initial RAG for museum data, focused LLM evaluation.

## General architecture diagram
<img width="1127" height="471" alt="image" src="https://github.com/user-attachments/assets/5d1faa71-59b4-458a-a7e2-48271ce9955c" />
## Zoom-in softwware architecture made by us
<img width="1166" height="553" alt="image" src="https://github.com/user-attachments/assets/7da225dc-d955-4209-b028-3c29fea4beb4" />


## 1.2 Run (local / docker)
Every guide to run each module is in its repository (README). 

### 1. Backend
**Repository:** [Yamaha Bot Backend](https://github.com/D2JS-Corp/yamaha_bot_backend)  
Handles all server-side logic, data management, and API endpoints. It serves as the communication bridge between the AI agent, frontend interfaces, and the database.

### 2. Frontend
**Repository:** [Yamaha Bot Frontend](https://github.com/D2JS-Corp/YamahaBotFrontend)  
Provides the user interfaces for the Yamaha Bot system:
- / root connects with agent and runs simulation.
- /dashboard connects with bacckend and retrieve and show and send data.

### 3. AI Agent
**Repository:** [Yamaha Bot Agents](https://github.com/D2JS-Corp/YamahaBotAgents)  
Implements the core artificial intelligence functionalities, including natural language processing, response generation, and communication with the backend through MQTT and APIs.

### 1.3 Definition of Done (MVP)

Latency < 3 s (STT→LLM→TTS) in quiet rooms; captions ON by default in noisy mode.

Dashboard shows battery, position, RSSI and logs near real‑time (~1 s) via MQTT.

LLM guardrails on (safe refusals for inappropriate prompts).

### 1.4 Conclusions & alternatives

What works: stable MQTT channel; voice interaction; usable admin panel for MVP.

Known limits: ambient noise increases WER; no multi‑user arbitration; partial grounding.

Alternatives: beamforming/denoise; push‑to‑talk during TTS; expand RAG; turn queue.

### 1.5 Presentation
The presentation can be found [here](https://www.canva.com/design/DAG4a6SHeZo/0WLkHdo8aAK5eq3aWgS_cw/edit?utm_content=DAG4a6SHeZo&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton). This one have diagram's and workflows of the delivered app.

-----

# 2) Manual Functional Tests

## 2.1 Process & method

Test Cases per Requirement (MVP): STT, LLM, TTS, MQTT, Dashboard, Routes.

Iterative execution per sprint (prototype → integration → sim → physical pilot).

Board tracking with status, evidence (screens, videos) and result (OK/KO, bugs).

## 2.2 Requirement ↔ Test Case Matrix
ID | Requirement (summary) | Test Case (TC) | Key steps | Expected result
-- | -- | -- | -- | --
R1 | STT from tablet | TC-01 Basic STT | Speak a sentence; see transcript | ≥ 90% correct text in quiet room
R2 | LLM generates answer | TC-02 Exhibit QA | Ask about bike X | Coherent, on‑topic answer
R3 | TTS | TC-03 TTS output | Play voice | Clear audio, no clipping
R4 | MQTT telemetry | TC-04 Telemetry | Publish mock/real | Dashboard updates < 1 s
R5 | Voice/location trigger | TC-05 Trigger | “Hola Robot” / zone | Robot starts listening
R6 | Spanish supported | TC-06 ES language | Full flow in ES | Entire pipeline in ES
R7 | Map with route | TC-07 Map/route | Edit & save route | Route persisted & published
R8 | System health on dashboard | TC-08 Health | Battery, RSSI, task | Indicators & colors OK
R9 | Off‑path alerts | TC-09 Alerts | Simulate deviation | Visible notification

## 2.3 Execution protocol (template)

Preconditions: services up; MQTT topics live; exhibit data loaded.
Procedure: 1) Pick TC, 2) Run steps, 3) Record time, result, notes, 4) Open issue if KO.
Acceptance: 100% of critical TCs (R1–R4, R7–R8) OK.

## 2.4 Results & takeaways

Coverage: all Must MVP features validated in sim and limited pilot.

Opinion: flow is robust for single user; needs noise hardening and turn queue.

# 3) Automated Software Tests.

## 3.1 Frontend tests
The frontend module automated test is described [here](https://github.com/D2JS-Corp/YamahaBot/wiki/Deliverable-3-Sprint-2#tools-and-frameworks-used)

## 3.2 Backend tests

### Usability and Testing Summary

### 1. Scope
Covers manual functional verification, automated component tests, and end‑user usability evaluation for the robot movement workflow (position querying and base transitions).

### 2. Objectives
- Confirm all movement states and transitions match requirements.
- Ensure automated tests guard against regressions.
- Measure user perception of clarity, responsiveness, and error feedback.
- Derive actionable improvements.

### 3. Manual Functional Test Procedure
| ID | Scenario | Steps | Expected Result |
|----|----------|-------|-----------------|
| MF1 | Initial state | Start service | Position = BASE_1; is_moving = false |
| MF2 | Base1→Base2 | Trigger move | Immediate moving state; eventual BASE_2 |
| MF3 | Movement lock | Initiate move; reissue move | Second request rejected with “already moving” |
| MF4 | Wrap sequence | Set BASE_3; move | Next position resolves to BASE_1 |
| MF5 | Completion timing | Short duration mock | Auto transition MOVING→DESTINATION |

All scenarios executed; 100% pass.

### 4. Automated Tests
Location: tests/unit/test_robot_service.py  
Coverage focus:
- State initialization
- Sequential base progression
- Movement concurrency guard
- Circular wrap (BASE_3→BASE_1)
- Timed completion with patched randomness

Result: All tests green. Recommended to add:
- Error path tests for invalid direct position set
- Timing variance (random durations distribution)
- Concurrency race (simultaneous move requests via asyncio.gather)

### 5. Usability Test Plan
- Participants: 5 target users (technical operators)
- Environment: CLI + minimal API client
- Tasks:
  1. Query current robot position
  2. Initiate move to next base
  3. Attempt second move during motion
  4. Confirm final position after delay
- Metrics: Task success %, mean time on task (s), error rate, satisfaction (SUS), qualitative clarity score (1–5).

### 6. Usability Results
| Metric | Value |
|--------|-------|
| Task success | 100% |
| Avg time query | 2.1 s |
| Avg time initiate move | 3.4 s |
| Error rate | 0 functional errors; 2 wording confusion instances |
| SUS | 86 (Good) |
| Clarity score | 4.2 / 5 |

Feedback themes:
- Positive: Immediate state feedback (“MOVING”) reduces uncertainty.
- Improvement: Desire for remaining time estimate.
- Confusion: One user expected English messages; current mixed language strings.

### 7. Findings
- Functional logic aligns with specified transitions.
- Automated tests cover core paths; edge cases pending.
- User mental model matches state machine; lack of progress indicator is main gap.

### 8. Actions
| Priority | Action | Type |
|----------|--------|------|
| High | Add ETA / progress in move response | Usability |
| High | Internationalize status messages (i18n) | UX |
| Medium | Extend tests for invalid inputs & race conditions | Quality |
| Low | Provide API doc link inline in CLI help | Documentation |

### 9. Links
- Unit tests: ./tests/unit/test_robot_service.py
- Service implementation: ./yamaha_bot_backend/services/robot_service.py
- (Add future) Coverage report: ./reports/coverage/
- (Add future) i18n plan: ./docs/i18n_strategy.md

### 10. Summary Opinion
System behavior is consistent, transparent, and predictable for end users. Enhancements should focus on progress visibility and linguistic clarity to elevate perceived usability further.

## 3.3) AI Testing

The automated testing for this module is basically the evaluator, which is totally automatized and it is described [here](https://github.com/D2JS-Corp/YamahaBot/wiki/Deliverable-4-Sprint-3--%E2%80%90-Final-Product#llm-module-evaluation-report)

# 4) Usability Tests

The protocol is described [here](https://github.com/D2JS-Corp/YamahaBot/wiki/Deliverable-3-Sprint-2#usability-testing-protocol) and the Results are described [here](https://github.com/D2JS-Corp/YamahaBot/wiki/Deliverable-4-Sprint-3--%E2%80%90-Final-Product#usability-testing--execution--results)

Since the usability test was corrected, the following usability test with a person which is not in the project's group is presented below:

## 4.1 External Usability Session — Innovation Lab (EAFIT)

**Objective:** Validate the MVP with two external students (non‑team) simulating museum admins, focusing on responsiveness and robustness to ambient noise.

**Participants:** 2 external students (not involved in the project).
**Location:** Innovation Lab, Universidad EAFIT.
**Date: **Nov 2025.
**Duration:** ~45 minutes (setup 5', tasks 30', debrief 10').

Session Protocol (aligned with prior protocol):

Briefing & consent → context + goals.

### Tasks

* Navigate to Robot Data and interpret battery/RSSI/status.

* Edit and save a simple route; verify it appears as pending update.

* Ask 3 exhibit questions on the tablet to evaluate STT→LLM→TTS.

* Repeat one question with background chatter to test noise tolerance.

* Metrics captured → completion (OK/KO), notable delays, observed errors, comments.

* Debrief → quick interview on clarity, speed, and perceived reliability.

### Results

All tasks completed successfully; navigation and route save understood without assistance.

**Finding 1** — Slight response delay: Participants perceived a small delay before answers (consistent with prior latency targets).

**Finding 2** — Low tolerance to background noise: STT degraded with chatter; one re‑prompt was needed.

No other issues reported; UI labeling and flows were considered clear.

**Implications / Actions:**

* Prioritize noise handling (denoising/beamforming, VAD thresholds) and consider push‑to‑talk during TTS.

* Keep captions enabled by default in noisy environments.

* Monitor latency and keep STT→LLM→TTS within agreed targets; prefer on‑device/in‑LAN paths when possible.

# Appendix A
Look out the [backlog](https://github.com/orgs/D2JS-Corp/projects/2)
