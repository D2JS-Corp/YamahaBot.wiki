## 8. Risks and contingences

ID | Risk | Type | Prob. | Impact | Early Signals | Mitigation (ex-ante) | Contingency (playbook)
-- | -- | -- | -- | -- | -- | -- | --
R1 | Latency > 3s in STT→LLM→TTS | Technical | M | H | CPU spikes, audio queue backlog | Quantize LLM, cache FAQs, shorter audio chunks, prefer on-device STT | Fallback to pre-cached short answers; local TTS; trim context
R2 | LLM hallucinations | Quality | M | H | Inconsistent or unverifiable answers | RAG over curated museum KB, conservative decoding, safety filters | Neutral fallback answer + link on tablet; flag for content review
R3 | Ambient noise hurting STT | Technical | M | M | High WER during peak hours | VAD, mic gain control, push-to-talk option | Force push-to-talk + subtitles on tablet
R4 | MQTT broker outage | Infra | L | H | Heartbeats lost, QoS retries | Local broker on Jetson + bridge to cloud; QoS 1; watchdog | Store-and-forward on edge; exponential backoff reconnect
R5 | Wi-Fi drop or congestion | Infra | M | M | Low RSSI, jitter | Dedicated SSID/channel, QoS prioritization | Offline mode (buffer telemetry); notify admin; resume sync
R6 | Low battery mid-tour | Operations | M | M | SoC < 20% | Route planning with SoC forecasts, alerts at 30/20/10% | Auto “go-home”/dock; pause interactions; quick battery swap
R7 | Hardware delays (sensors/chassis) | Project | M | M | Lead time > ETA | Second-source components; staged procurement | MVP in simulation (Gazebo/RViz) if hardware slips
R8 | Audio privacy concerns | Legal | L | H | Opt-out requests | Clear signage + UI notice; anonymize; short retention | “No-record” mode: ephemeral transcription; log without audio
R9 | Low dashboard adoption | UX | M | M | Long task times, frequent help | Co-design with admins; SUS checks; tooltips | 15-min training; inline help
R10 | Content misalignment with curators | Stakeholder | L | M | Frequent edits, retractions | Content approval workflow; versioning | Freeze content per cycle; batch publish


## 9. Conclusion — Project Viability
### Technical Viability

MVP scope (static map, defined routes, voice interaction) is achievable on Jetson Orin Nano + ROS, with Whisper on-device and quantized LLaMA for low latency.

Key risks (latency, hallucination, MQTT/network) have concrete mitigations and playbooks.
Verdict: Technically viable for MVP and in-gallery demo.

### Economic Viability

As per Sprint 2, fixed OPEX ≈ 2.7M COP/month; pricing (license + setup + maintenance) supports break-even ~Month 4 with two clients and ~185% ROI in year one under the base scenario.
Verdict: Attractive with 2–3 active clients.

### Operational Viability

Operates within museum hours; requires 1–2 admins.

Procedures defined for battery, connectivity loss, and on-floor incidents.
Verdict: Sustainable with brief staff training.

Overall: The project is viable technically, economically, and operationally for an MVP that can scale to multiple venues.

**But hey, It's pretty cool to have a robot!**

-------------


# Usability Testing – Execution & Results (AI Module Focus)
## Overview

**Date**: October 29, 2025

**Location**: Second floor (Innovation Lab), Block 19 (Universidad EAFIT)

Participants: Product Owners and Yamaha project members — Andrés A., Andrés, David

Scope: Admin dashboard + AI interaction on tablet/robot. 

## Protocol Compliance
**Protocol**

### Were all planned tasks executed?
Yes. We ran a simplified set centered on navigation, live data review, LLM evaluation, and interaction quality under noise.

### Were participants representative of the target audience?
Yes. POs/stakeholders acted as admin users for MVP validation.

### Were follow-up questions conducted as per protocol?
Yes, short post-task interviews on clarity, speed, AI answer quality, and robustness under noise/disorder.

## Results

### Were expected data collected (times, errors, satisfaction, observations)?
Yes :) completion times, observed errors, quick satisfaction scores, and qualitative notes on AI behavior and speech pipeline.

### Was the analysis sound with consistent conclusions?
Yes, findings drove immediate UI/AI tweaks and a small backlog for post-MVP work.

## Tasks Executed

* Navigate thorugh Robot Data, Logs, dashboard platform in general.

* Read and interpret real-time status (battery, RSSI, current task).

* LLM evaluation: ask a prepared set of museum questions (ground-truth answers available) and verify correctness, completeness, and tone.

* AI interaction quality: speak naturally with the robot to assess turn-taking, response latency, and consistency (STT → LLM → TTS).

* Noise robustness: repeat tasks with moderate background noise to test STT accuracy and downstream LLM/TTS behavior.

* Load/disorder tolerance (multi-query burst): simulate several users asking at once / back-to-back prompts; observe queueing, overlapping speech, and degradation.

## Collected Data (Summary)

* Task success (avg): ~90% (navigation + route save); LLM correctness on prepared set: ~85% exact, ~95% acceptable with minor omissions.

* Median latency (STT→LLM→TTS): ~1.8–2.6 s (quiet), ~2.8–3.4 s (noisy).

* Observed errors (median): ~1 per participant (AI sometimes doesn't have the correct answer or somethimes it doesn't hear things properly)

* Satisfaction (0–100): ~80.

* Noise impact: WER increased noticeably; mis-hearings rose under intermittent chatter; chain errors occasionally produced off-topic LLM replies.

* Load/disorder: system handled sequential turns. Not prepared for simultaneous multi-speaker input—overlap caused barge-ins and dropped partial utterances.

## Key Observations (AI Module)

Correctness: Strong on curated, exhibit-specific questions; occasional generic phrasing where evidence/sources would help.

Turn-taking: Good in quiet settings; in noise, the robot sometimes re-started listening mid-answer (barge-in sensitivity).

Robustness: Background noise degraded STT; led to 1–2 unclear words per utterance; LLM still produced coherent answers most of the time, but with lower confidence.

Throughput: Current design is single-turn oriented; parallel queries or “group questioning” not supported.

### Immediate Fixes

* Subtitles/closed captions toggle made on by default in noisy mode (tablet).

* VAD threshold & wake/stop-listening tuning to reduce barge-ins during TTS.

* Prompt guardrails + concise answer style when STT confidence is low.

* Follow-Up Improvements (Planned — Post-MVP)

* Noise handling: beamforming/denoising + adaptive VAD; confidence-aware re-prompt (“Did you mean…?”).

* LLM grounding: expand RAG with verified exhibit facts + cite-on-screen option on tablet.

* Multi-user/queueing: simple turn queue and “Please wait” state; push-to-talk only during TTS.

* Health metrics: expose STT confidence, VAD events, and retry counts in the admin dashboard.

Usability & Conclusion

* The admin UI is usable for MVP; AI pipeline is effective for single-user, moderate-noise interactions.

* Known limits: sensitivity to ambient noise and lack of multi-user arbitration.

* No blockers for MVP demo; noise hardening, grounding, and turn-queueing are the next priorities.