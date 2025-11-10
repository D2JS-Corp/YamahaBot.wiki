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

-----

# 2) Manual Functional Tests (20%)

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
