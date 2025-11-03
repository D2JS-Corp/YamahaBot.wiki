#  Sprint 3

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

But hey, It's pretty cool to have a robot!