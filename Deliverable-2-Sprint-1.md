# Business Plan – Sprint 1

## 1. Executive Summary

### Business Description

Our project develops an autonomous museum robot for the Yamaha Museum that enhances visitor experience by providing real-time, AI-driven interaction. The robot answers visitor questions, guides them through exhibits, and relieves staff from repetitive tasks, enabling them to focus on operational priorities.

**Value Proposition** Interactive, personalized, and multilingual visitor guidance through a humanoid robot powered by cutting-edge speech recognition, natural language processing (NLP), and speech synthesis.

Problem Solved: Museums struggle to meet the growing demand for dynamic and personalized visitor experiences while optimizing staff workload. Our robot reduces staff interruptions, improves visitor satisfaction, and modernizes museum engagement.


## Management Team

The project team brings together undergraduate and graduate students from EAFIT University, each adding their own academic focus and interests to make the initiative possible:

MSc. Andrés Arteaga – Focused on configuring and setting up the robot’s hardware and navigation systems as part of his Master’s research project, with the support of his advisors Andrés Velásquez and David Velásquez.

Juan and Daniel – Both lean toward backend development and traditional web technologies, with academic experience in building robust and scalable systems. They enjoy working on the backend logic.

Sebastián – Strongly interested in Artificial Intelligence, exploring how agents can be applied to real-world situations, and learning in academic AI projects.

David – Oriented toward frontend, UX, and UI design, with academic practice in making interfaces simple and intuitive. He also enjoys figuring out how all infraestructure is build.

All of this is driven by a Yamaha representative.

## Products / Services

**Core Product:** An intelligent museum robot capable of real-time interaction with visitors.

## Key Innovations:
On-premise and on device NLP pipeline (Whisper + LLaMA + TTS) ensuring autonomy.
IoT integration for remote monitoring and control.
Dashboard for administrators to visualize telemetry, location, and visitor interaction data.

Differentiation: Unlike static apps or digital kiosks, our robot combines physical presence with intelligent conversation, delivering a unique experience. Also it's very interesting for Colombia market and students to develop his own on-premise agents, ML models and robots approaching technology independeance in API's or full-build hardware.

## Target Market

Primary: Yamaha Museum in Girardota, Antioquia, as the initial pilot.

Secondary: Other cultural institutions (museums, galleries, corporate showrooms) seeking innovative visitor engagement tools.

## Competition

Existing solutions (e.g., Nuseum, MuseAIm, amuseapp) offer mobile or web-based guides.

Weakness of competitors: Lack of physical embodiment and limited personalization.

Our Advantage: Combination of robotics + AI + IoT provides immersive, personalized interaction. It's in different lenguages. It's cheaper than industrial solutions!

## Short- and Long-term Objectives

Short-term (This semester): Deploy MVP robot at Yamaha Museum, validate usability and visitor satisfaction, with multilingual supports and refine dashboard functionalities for correct admin user understanding and management.

Long-term (Future project): Scale to multiple museums globally, expand with advanced navigation and analytics modules. Develop a platform adaptable to other industries (corporate exhibitions, theme parks, universities).

## Business Description

### History and Background

The origins of this project are closely tied to Yamaha’s Museum. The company identified a recurring challenge: factory personnel had to interrupt their production activities in order to guide or attend to museum visitors. This not only reduced operational efficiency but also limited the quality of the visitor experience. Given Yamaha’s ongoing commitment to innovation and technological advancement, the idea of creating a museum assistant robot emerged as a practical and forward-looking solution.

### Mission and Vision

Mission: To develop an interactive robotic solution that enhances the visitor experience at Yamaha’s Museum while reducing the operational burden on factory staff.

Vision: To demonstrate how emerging technologies can be integrated into cultural and corporate spaces, inspiring innovation and serving as a model for similar initiatives.

### Values

Innovation: Harnessing AI and engineering to solve real-world challenges.
Collaboration: Leveraging diverse technical skills to build a unified system.
Accessibility: Designing user-friendly and inclusive solutions for a broad audience

## Market Analysis

### Market Research
According to ICOM (International Council of Museums), there are over 95,000 museums worldwide with increasing demand for digital and interactive experiences.
Visitor expectations are evolving toward personalized, tech-driven cultural experiences, especially among younger audiences.

# Market Segmentation

**Primary Segment:** Large cultural institutions with international reach (e.g., Yamaha Museum, company-owned museums, national museums).

**Secondary Segment:** Medium-sized museums, art galleries, and science centers seeking affordable visitor interaction tools.

**Tertiary Segment:** Non-museum spaces such as corporate showrooms, universities, and cultural events.

## Target Customers

**Demographics:** Cultural institutions aiming to modernize visitor experiences.

**Needs**: Cost-effective automation, improved visitor satisfaction, reduced staff workload.

**Behavioral Insight:** Institutions increasingly invest in AI-driven engagement to remain competitive and relevant to tech-savvy audiences.

## Competitor Analysis

* Nuseum (app-based guides): Strong in content delivery, but lacks physical presence.
* amuseapp: Cost-effective, but limited personalization.
* MuseAIm: Offers chatbot-style interaction, but not embodied.

**Our Competitive Edge:** Only solution combining AI-driven dialogue, robotic embodiment, and IoT monitoring.


# 4. Product or Service
## Product Description

**Museum Robot:** Autonomous assistant equipped with microphone, speakers, and display interface.

### Key Features:

Speech-to-Text (STT) → NLP (LLM) → Text-to-Speech (TTS) pipeline. Also a VAD analyzer to activate the pipeline.
Dashboard for administrators with telemetry and visitor data.
MQTT protocol for secure robot-to-dashboard communication.
On-device implementation with API/cloud fallback.

### Value Proposition

For visitors: Personalized, engaging, and interactive museum tours.
For administrators: Reduced staff interruptions, real-time monitoring, and analytics.
For museums: Enhanced reputation, modernization, and higher visitor satisfaction.

### Product Lifecycle

_If the project continues, a good lifecycle would be:_

* Introduction (Year 1): MVP deployment at Yamaha Museum.
* Growth (Years 2–3): Scale to other museums, add navigation and multilingual support.
* Maturity (Years 4–5): Expand into other industries (corporate and educational spaces).
* Renewal: Regular updates with AI models, improved hardware, and custom content modules.

# 5. Implementation

Code Repositories

The project is divided into multiple repositories to ensure modularity, independent development, and easier maintenance. Each repository focuses on a specific concern, avoiding code coupling and allowing parallel work by different team members.

Backend repository: https://github.com/D2JS-Corp/yamaha_bot_backend

Frontend repository (main branch for tablet and dev-dashboard branch for the dashboard): https://github.com/D2JS-Corp/YamahaBotFrontend 

AI Agent repository: https://github.com/D2JS-Corp/YamahaBotAgents

Wiki repository: https://github.com/D2JS-Corp/YamahaBot

## Schedule

The project is organized insprints following Scrum. The schedule is realistic and detailed, accounting for technical dependencies and progressive maturation of the MVP.

| Week  | Main activity                                                      | Expected deliverable                                  |
| ----- | ------------------------------------------------------------------ | ----------------------------------------------------- |
| 1–2   | Project planning and initial documentation                         | Scope and vision document                   |
| 3–4   | Prototype of interaction pipeline (basic STT → LLM → TTS)          | Functional proof-of-concept                 |
| 5–6   | Integration with tablet and visitor interface; basic UI deployment | Navigable prototype                         |
| 7–8   | MQTT communication setup with dashboard                            | Robot ↔ dashboard data channel operational  |
| 9–10  | Dashboard implementation with real-time monitoring                 | Functional dashboard                        |
| 11–12 | Testing in simulated environment (Gazebo + RViz)                   | Technical validation in simulation          |
| 13–14 | Pilot testing on the physical robot at the museum                  | Robot operating with real visitors          |
| 15–16 | Final adjustments and MVP delivery                                 | Documented MVP delivered                    |
## Key Milestones

Milestones are defined to be measurable and achievable, aligned with MVP goals:

### Conversational interaction prototype (Week 4)
- **Description:** The system captures audio and responds with synthesized voice.  
- **Success criteria:** ≥ 80% of responses are coherent and on-topic.

### Tablet–robot integration (Week 6)
- **Description:** The visitor interface launches automatically in visitor mode.  
- **Success criteria:** Visitors can interact without authentication; visitor mode loads reliably.

### MQTT channel operational (Week 8)
- **Description:** The robot publishes basic telemetry (battery, position, connection) to the dashboard.  
- **Success criteria:** Message latency < 1s for 95% of messages under normal conditions.

### Functional admin dashboard (Week 10)
- **Description:** Real-time visualization of robot data and ability to modify routes.  
- **Success criteria:** Admin can monitor telemetry and send route updates through the dashboard.

### Simulator testing complete (Week 12)
- **Description:** Full interaction flow validated in Gazebo + RViz.  
- **Success criteria:** Simulated robot responds to interactions and publishes telemetry as expected.

### Physical pilot test (Week 14)
- **Description:** Full interaction cycle tested with real visitors at the Yamaha Museum.  
- **Success criteria:** Interaction comprehension rate ≥ 70% in real-world conditions.

### MVP delivery (Week 16)
- **Description:** Final documentation and deployed MVP at Yamaha Museum.

---

## Required Resources

To meet the schedule and hit milestones, the following resources are required:

### Human resources
| Role                     | Responsibility                                                                 |
| ------------------------- | ----------------------------------------------------------------------------- |
| Backend developers (1)    | Integrate LLM, STT/TTS pipeline, MQTT, and backend services.                  |
| Frontend developer (2)    | Visitor tablet UI and admin dashboard.                                        |
| SCRUM Master (1)          | Sprint planning, daily follow-up, coordination with hardware/robotic team.    |
| Robotics expert / advisor (1) | Support on simulation, ROS integration, and TurtleBot configuration.    |

### Technological resources
| Resource                        | Purpose                                                                 |
| ------------------------------- | ----------------------------------------------------------------------- |
| TurtleBot 4 Standard            | Mobile robot platform for pilot and integration.                        |
| Embedded tablet                 | Visitor interface and audio capture device.                             |
| NVIDIA Jetson Orin Nano         | On-device compute for STT, LLM inference (or for local model serving).  |
| Sensors                         | The robot sensors |
| Local server / Docker containers | Host backend services (FastAPI), LLM service, and MQTT broker.   |
| MQTT broker                     | Eclipse Mosquitto or equivalent for real-time messaging.                |
| Simulation environment          | Gazebo + RViz for pre-deployment testing.                               |
| Development tooling             | GitHub (backlog), Figma (prototype), CI/CD basics (optional).           |

---

## Justification

- **Human resources** cover the essential skill sets: AI/ML integration, backend, frontend, and robotics. The mix ensures parallel progress across pipeline, UI, and hardware integration.  
- **Hardware items** are required to validate functionality on the target platform (TurtleBot + Jetson) and to reproduce museum conditions (sensors and tablet).  
- **Simulation tools** reduce risk by enabling validation before physical tests, saving time and preventing costly failures during the pilot.  
- **MQTT and containerized services** provide a robust, testable communication backbone and make the system easier to deploy and maintain.  

# 6. Code Development

## Functional Requirements
All the requirements covered in this sprint can be found in the project backlog [here](https://github.com/orgs/D2JS-Corp/projects/2).

## Code Quality
In the backend repository we've develop a **CI Pipeline** to ensure correct format and naming conventions, using **Pylint** and **GitHub Actions**. We are currently developing a similar Pipeline for the frontend repositories.

## Code Management
We've separated all the components in different repositories to ensure a good code management and prevent collisions in the development phase following the **GitHub Flow** workflow. Every component can be found in this organization's repositories.

# 7. Testing

## Scope

Tested areas:

* Conversational interaction pipeline: audio capture → transcription → response generation → speech output.
* Agent logic: prompt/context handling, fallback behavior, and short-term conversational context.
* Backend flows: event ingestion, state updates, and metrics aggregation.
* Dashboard: visualization of live events, manual editing of routes, and event detail views.

## Test activities performed

### Design-level checks
- Reviewed prompt and context formatting rules and exercised example inputs to verify consistent output structure.  
- Validated dialog-history trimming logic and decision branches for low-confidence replies.  

### Integration demonstrations
- Simulated end-to-end conversations through the full pipeline in a controlled environment; tracked timestamps to validate latency targets.  
- Verified that published events appeared on the dashboard within expected time windows and that administrators could edit route steps and push updates.  

### Stakeholder demonstration
- Two walkthrough sessions with the product owner were executed.  
- During these demos, the product owner provided immediate qualitative feedback.  

Disclaimer: We did few tests in code as such since in sprint 2 we will develop and connect all the core functionalities that we worked on in sprint 1 that are worth testing more formally.
