# Section 1 - Project Overview

## 1. Problem Description and Proposed Solution

### Problem
At the Yamaha museum, visitors frequently have questions about the motorcycles on display including their features, history, and technical specifications. Currently, a Yamaha employee is responsible for guiding visitors and answering these questions, which interrupts their primary job. To address this issue, MSc. Andrés Arteaga has taken charge of designing and building a museum guide robot, with a focus on the hardware. While the hardware is still under development, there is currently no interactive software solution that provides personalized responses to visitors or allows the IoT monitoring and control of the robot’s behavior during guided tours.

### Proposed Solution
We propose developing a software system that controls and integrates a smart robot capable of interacting with visitors using Natural Language Processing (Speech-to-Text, Large Language Model, Text-to-Speech). The solution 

* Real-time communication using the MQTT for providing an admin IoT dashboard to monitor the robot's path,data and modify it.
* A web interface displayed on a tablet embedded in the robot that collects audio.
* An integrated backend in charge of handle the NLP Pipeline STT, a local LLM and TTS.


This system enhances the visitor experience with interactive communication and provides museum staff with tools to manage and improve the robot's behavior.

## 2. Team Members

| Name                        | Email (EAFIT)    | Role      |
|-----------|-----------                  |-----------|
| Daniel Santana Meza         | dsantanam   |  Developer   |
| Juan José Jara Calle        | jjjarac  | Architect |
| David Londoño Palacio       | dlondonop3   | UX/UI |
| Sebastián Andrés Uribe Ruíz | sauriber2   | SCRUM Master |

## 3. Types of Users and System Components

### User Types

**Museum Visitor**

* Profile: General public with no technical knowledge.
* Interaction: The robot should talk about museum and then asks questions to the robot and receives verbal answers. 

**System Administrator**

* Profile: Museum staff or technical personnel.
* Interaction: Uses a web dashboard to view and modify the robot’s path and review logs.

### Interacting Systems

**Hardware**

Component Specification / Version
* **Main Controller** NVIDIA Jetson Orin Nano

* **LiDAR** RPLIDAR-A1

* **Depth Camera** OAK-D-PRO

* **Simulation Environment** Gazebo + RViz

* **Robotic platform** TurtleBot 4 Standar

* **Wireless Communication** Wi-Fi + MQTT for IoT integration

* **Visitors interaction** Tablet

* **Exhibition Identification** RFID Reader M7E-HECTO

* **Human Detection** Rd-03D mmWave Sensor

**Software:**

* STT / LLM / TTS pipeline for language processing. Possibly tools as videosdk, pipecat. LLaMA, Whisper, etc.
* MQTT Broker for real-time messaging. Mosquito
* Web IoT dashboard for admin control: Sensors, Actuators. Light backend with FastAPI or Flask.
* Robot interface for user interaction and audio transmission. Frontend with React

## 4. User Interaction Flow

### Museum Visitor

**Flow description:**

* The visitor approaches the robot.
* The robot detects presence or is activated by voice or touch.
* The visitor asks a question.
* Audio is captured and sent through the tablet to the backend server.
* The backend processes the audio: STT → LLM → TTS.
* The robot plays the verbal response and displays information on the screen if needed.

### System Administrator

**Flow description:**

* The admin accesses the dashboard from a web browser.
* Views robot’s current route and interaction data.
* Watch the robot’s route, sensor, actuators, battery and status of the robot in the web.
* Sends new configuration to the robot via MQTT.
* Reviews interaction logs or session history.

## Glossary of Key Terms

| Term                      | Definition                                                                 |
|---------------------------|----------------------------------------------------------------------------|
| **IoT** (Internet of Things) | A network of interconnected physical devices embedded with sensors, software, and other technologies that collect and exchange data over the internet. |
| **STT** (Speech-to-Text)  | Converts spoken audio into written text.                                  |
| **TTS** (Text-to-Speech)  | Converts written responses into synthesized speech.                       |
| **LLM** (Large Language Model) | A powerful AI model that generates contextual responses based on input text. |
| **MQTT**                  | A lightweight messaging protocol used for real-time communication between devices. |
| **Dashboard**             | A web-based interface used by administrators to monitor and control the robot’s behavior. |
| **Static Environment**    | A fixed, controlled space with predictable conditions (e.g., the museum layout). |

# Section 2 - Needs assessment

## Functional Requirements

To identify and document the system's functional requirements, we've talked with MSc. Daniel Arteaga, David Velásquez Rendón, and Daniel Sanin.
In that order, the software we're going to develop:

Must have (Critical core functionality – MVP)

* The system must convert spoken input into text (STT) from a visitor through the tablet interface.
* The system must use a language model (LLM) to generate a relevant, context-aware response based on the transcribed question.
* The system must convert the response text into spoken output (TTS) using synthesized voice.
* The robot must send its real-time location and robot data to the admin dashboard via MQTT.
* The system must operate in a static environment (fixed museum map, fixed interaction location).
* The robot must respond to location or voice trigger to start listening.
* The system must support at least Spanish.
* The admin dashboard must display a map showing the robot’s current position and path.
* The system must allow the robot to provide exhibit-specific answers based on current location.
* The admin must be able to view system status and robot data (e.g., battery level, connection strength) from the dashboard.
* The dashboard must send alerts to the admin if the robot goes off-path or loses connection.

Should have (Important, but not critical for MVP)

* The system should log all interactions including timestamp, location, question, and response.
* The tablet interface should display the robot’s response visually, in addition to spoken output.
* The system should be able to detect noise levels and adapt STT sensitivity accordingly.
* The admin should be able to configure/update the language model or knowledge base used.
* The admin dashboard should allow modifying the robot's route and sending updates through MQTT.

Could have (Nice to have, lower priority or for future releases)

* The system could allow users to select preferred language at the start of interaction.
* The robot could be able to identify repeat visitors or questions and adapt interactions accordingly.
* The tablet could support accessibility options like large fonts or subtitles.
* The system could summarize and visualize the most common visitor questions in analytics.

## Background Research

1. Nuseum (Interactive AI Audioguide)

    Access: Web-based, no download required
    [arXiv](https://arxiv.org/abs/1607.04763)
    [Architectural Digest+12Dreambridge+12Tailbox AI+12](https://dreambridge.global/museum-app/en/)
    [arXiv+1Chron+1](https://arxiv.org/abs/2403.15151)

    Description: shows interactive question interface and suggested follow-up topics

    Differentiator:
        Visitor-facing chatbot via smartphone
        Personalized Q&A and topic suggestions
        - No robot integration or location-based navigation control

2. amuseapp (Virtual Guide Chatbot + Smart Audio Guide)

    Access: Website and app for cultural venues/heavy usage at Italian museums
    [nuseum](https://www.nuseum.ai/)
    [Wikipedia](https://en.wikipedia.org/wiki/Be_My_Eyes)
    [Invisiblestudio+3amuseapp+3amuseapp+3](https://amuseapp.art/en/funzionalita/virtual-guide-chatbot/)

    Screenshots: interfaces for AI chatbot answering real-time visitor questions; multilingual menu; summary analytics dashboard for admins

    Differentiator:
        Chatbot interacts with visitors in real time
        Multilingual, audio-based guide
        - No mobile robot component, no path editing or MQTT data exchange

3. MuseAIm (Pacific Science Center Chatbot)

    Access: Open source agent on GitHub
    [amuseapp](https://amuseapp.art/en/museums/)

    Screenshots: chat UI, exhibit-specific dialog, playful persona

    Differentiator:
        Exhibit-specific knowledge and playful personality
        Context-aware based on exhibit type or user profile
        - Doesn't integrate with robot navigation or admin dashboard


## Story Mapping

The user story mapping was made in MIRO, click <a href="https://miro.com/app/board/uXjVJZ5el_4=/?share_link_id=711723133794" target="_blank">here</a> to go.

## Backlog

The Backlog was made in GitHub Projects, click <a href="https://github.com/users/SebasUr/projects/8" target="_blank">here</a> to go.

## Sprint 1 Planning

| **US Name**                               | **Description**                                                                                                            | **Task**                                                                                                        | **Acceptance Criteria**                                                         | **Effor (Fibonacci)** |
|-------------------------------------------|----------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------|-----------------------|
| Load tablet in visitor mode automatically | As a visitor, I want the tablet to automatically open in visitor mode so I can interact with the robot without logging in. | Setup visitor mode as default, Lock out admin controls, Auto-launch browser/app                                 | No login screen appears, Visitor mode interface loads automatically             | 3                     |
| Generate response using LLM               | As a visitor, I want the robot to understand and generate a relevant response to my question.                              | Connect LLM or QA engine, Send transcribed question and exhibit context, Return a response in selected language | 90% of responses are coherent and on-topic, Response appears within 3 seconds   | 5                     |
| Display response visually on tablet       | As a visitor, I want to see the response as text so I can read along or catch missed words.                                | Create response UI component, Style for readability                                     | Response shows simultaneously with audio, Text is properly aligned and readable | 3                     |
| Login as admin and access dashboard       | As an admin, I want to securely log in so that I can access robot controls and data.                                       | Add login form, Implement token/session-based auth, Restrict access by role                                     | Only admins see admin features, Session expires after inactivity                | 2                     |
| Show live robot data                      | As an admin, I want to see the robot's system status and data so I can monitor its health.                                 | Parse MQTT status data, Display battery, CPU, network, Update in near real time                                 | All data updates within 3 seconds, Color indicators reflect health state        | 3                     |
| Enable MQTT-based data flow from robot    | As a system, I want to send robot data via MQTT so that the dashboard and tablet stay updated.                             | Define MQTT topics, Send periodic updates, Handle connection failures                                           | Data received with <1s delay, No missed messages during normal use              | 3                     |

# Architecture design

## Scope

The scope of this MVP focuses on implementing the core functionalities required for a functional prototype of the intelligent museum guide robot. While the complete solution envisions a fully autonomous robot capable of dynamic interaction, indoor navigation, and comprehensive data analysis, the MVP will concentrate on the following key aspects:

1. Audio Interaction Pipeline: Integrating a basic conversational system using Speech-to-Text (STT), a Large Language Model (LLM), and Text-to Speech (TTS) to allow the robot to understand and respond to visitors’ questions about the motorcycles and museum.

2. Web Interface for Interaction: Deploying a simple web application on the robot's embedded tablet to capture audio and display visual content.

3. MQTT Communication: Establishing a real-time communication channel between the robot and the admin system using the MQTT protocol for sending and receiving operational robot data.

4. Admin Dashboard: Developing a dashboard to visualize the robot’s route, data of sensors and actuators, and battery / component status with a log of that information.

5. Static Environment Operation: Ensuring all functionality works within a fixed, pre-mapped museum space. This pre-mapped environment allows the robot to accurately identify its location and determine which exhibition it should present, enabling it to deliver appropriate information and subsequently receive and answer visitor questions.

This MVP will serve as a foundation for future development phases, which may include advanced navigation, improved AI interaction, autonomous behavior, and multilingual support.

## System Dimensions and Non-Functional Requirements

### System Dimensions

The system will operate in a static indoor environment (the Yamaha museum), where the layout and number of users are relatively stable and predictable.

**Expected Users:**

* Visitors: Up to 30–50 users per hour during peak museum hours.

* Admin Users: 1–2 administrators managing the dashboard concurrently.

**Expected System Load:**

* Speech interactions: Up to 1–2 audio requests per minute.

* MQTT messages: Robot will publish status updates and telemetry every 2–5 seconds. Expected throughput: ~10–30 messages/min.

* Dashboard access: Occasional queries or edits (1–3 per minute during admin activity).

**Response Time Goals:**

* Speech-to-response latency: Less than 3 seconds per interaction.

* Dashboard updates: Real-time or under 1 second for MQTT-based updates.

**Availability Context:**

* The system is expected to run during museum hours only (e.g., 8 hours/day).

* No 24/7 uptime required in the MVP phase.

### Non-Functional Requirements

### Non-Functional Requirements

| Category        | Requirement                                                                                           |
|-----------------|-------------------------------------------------------------------------------------------------------|
| **Performance** | Response to user input (voice interaction) must be processed within 3 seconds.                        |
| **Scalability** | The system is designed for single-robot operation, with future support for scaling to multiple robots.|
| **Reliability** | The system should be able to recover from minor errors (e.g., MQTT disconnection).                    |
| **Security**    | Only authenticated admins can access and modify robot routes through the dashboard.                   |
| **Usability**   | The interface should be intuitive for non-technical users, especially for museum staff and visitors.  |
| **Accessibility** | Interface should be usable on touch screens with clear icons and large text. Future versions may consider voice commands for admin. |
| **Maintainability** | Modular codebase and containerized services (if applicable) to support easy updates and maintenance. |
| **Localization** | MVP will support a single language (Spanish or English), with the potential for multilingual support in future iterations. |

## Domain modeling

The following are the main entities that define the business domain and the proposed solution for the smart museum guide robot:

### Main Entities

| Entity          | Description                                                                 |
|-----------------|-----------------------------------------------------------------------------|
| **Visitor**     | A museum guest who interacts with the robot through spoken questions.       |
| **AdminUser**   | Authorized personnel who access the dashboard to monitor and edit the robot’s route. |
| **Robot**       | A mobile hardware platform that receives commands and responds via TTS.     |
| **Tablet**      | The embedded device used to capture visitor audio and display visual content. |
| **AudioRequest**| Represents each voice interaction initiated by the visitor.                 |
| **SpeechModule**| Handles STT (speech-to-text) and TTS (text-to-speech) processes.            |
| **LLMService**  | Service that receives text and generates contextual responses using AI.     |
| **MQTTBroker**  | Message broker responsible for exchanging data between the robot and dashboard. |
| **Dashboard**   | Web interface used by the admin to visualize, configure, and update the robot’s behavior. |
| **Route**       | A defined set of waypoints or commands representing the robot's movement path. |
| **LogEntry**    | Records of interactions or system events for monitoring and debugging.      |

![Sin título(1)](https://github.com/user-attachments/assets/72720ee9-6e6d-4ad5-9069-b8b35fc653d1)

## Description of components

| **Component**         | **Description**                                                                                                                                     | **Technologies**                                                                 |
|-----------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------|
| **Tablet Interface**  | Captures the visitor's voice input and displays visual content (e.g., motorcycle images, info, routes).                                            | HTML/CSS/JS, React (Frontend), Web Audio API, WebRTC                                   |
| **SpeechModule**      | Handles Speech-to-Text (STT) and Text-to-Speech (TTS) to process user input and synthesize robot responses.                                       | OpenAI Whisper (STT), gTTS / ElevenLabs (TTS), Python, PIPECAT, Kuroro, Pipecat                          |
| **LLMService**        | Receives the transcribed input and generates a context-aware response using an LLM.                                                               | LLAMA Local RAG                                   |
| **AudioRequest Manager** | Handles creation, forwarding, and tracking of user voice requests and their responses.                                                        | Python (REST service), Queue system (async handling with Celery or threading)   |
| **Robot Controller**  | Central unit that handles route execution, audio playback, and interaction with the tablet and MQTT.                                               | ROS (Robot Operating System), Python                                            |
| **MQTT Broker**       | Manages real-time communication between the robot and the dashboard (bi-directional).                                                             | Eclipse Mosquitto (MQTT broker), MQTT.js / Paho MQTT                            |
| **Admin Dashboard**   | Web-based interface that allows admins to monitor robot status, edit routes, and review logs.                                                     | FastAPI (Backend), React (Frontend), PostgreSQL (DB), WebSockets (live updates)  |
| **Route Manager**     | Manages the predefined movement paths the robot can follow through the museum.                                                                    | ROS                     |
| **Log System**        | Collects and stores all interaction logs, system errors, and route history for analysis and debugging.                                             | Filesystem logs |

## General Architecture Diagram

![Untitled](https://github.com/user-attachments/assets/47fae187-a07f-4ab6-8fc9-db293fd381aa)

![ArchByUs](https://github.com/user-attachments/assets/a52d700b-940d-442d-b4d2-c720b260f2c6)
Red printed is what we're going to develop.

## Prototype
You can check the prototype here: [Prototype in Figma](https://www.figma.com/design/WMbf41VUEy5KtcHKXCQw9U/Yamaha-museum-Bot?node-id=0-1&t=96rI8JHbwe3e6ITB-1)
## System Component diagram
![Component Diagram](https://i.ibb.co/cKZP6sjT/Captura-de-pantalla-2025-07-30-205416.png)

## Prototype testing
![Prototype test](https://github.com/user-attachments/assets/144a411d-382a-40cb-92d0-f6db42c49c80)
