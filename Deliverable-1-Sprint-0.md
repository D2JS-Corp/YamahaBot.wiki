# Section 1 - Project Overview

## 1. Problem Description and Proposed Solution

### Problem
At the Yamaha museum, visitors frequently have questions about the motorcycles on display including their features, history, and technical specifications. Currently, a Yamaha employee is responsible for guiding visitors and answering these questions, which interrupts their primary job. To address this issue, MSc. Andrés Arteaga has taken charge of designing and building a museum guide robot, with a focus on the hardware. While the hardware is still under development, there is currently no interactive software solution that provides personalized responses to visitors or allows the monitoring and control of the robot’s behavior during guided tours.

### Proposed Solution
We propose developing a software system that controls and integrates a smart robot capable of interacting with visitors using Natural Language Processing (Speech-to-Text, Large Language Model, Text-to-Speech). The solution 

* A web interface displayed on a tablet embedded in the robot that collects audio.
* An integrated backend in charge of handle the STT, a local LLM and TTS.
* Real-time communication using the MQTT for providing an admin dashboard to monitor the robot's path, data and modify it.

This system enhances the visitor experience with interactive communication and provides museum staff with tools to manage and improve the robot's behavior.

## 2. Team Members

| Name                        | Email (EAFIT)    | Role      |
|-----------|-----------                  |-----------|
| Daniel Santana Meza         | dlondonop3   |  ?   |
| Juan José Jara Calle        | ?   | ?   |
| David Londoño Palacio       | ?   | ?   |
| Sebastián Andrés Uribe Ruíz | ?   | ?   |

## 3. Types of Users and System Components

### User Types

**Museum Visitor**

* Profile: General public with no technical knowledge.
* Interaction: Asks questions to the robot and receives verbal answers. 

**System Administrator**

* Profile: Museum staff or technical personnel.
* Interaction: Uses a web dashboard to view and modify the robot’s path and review logs.

### Interacting Systems

**Hardware**

PONER EL HARDWARE

**Software:**

* STT / LLM / TTS pipeline for language processing.
* MQTT Broker for real-time messaging.
* Web dashboard for admin control.
* Robot interface for user interaction and audio transmission.

ESPECIFICAR BIEN QUÉ TECNOLOGÍAS VAMOS A USAR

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
* Modifies the robot’s route via a visual editor.
* Sends new path/configuration to the robot via MQTT.
* Reviews interaction logs or session history.

## Glossary of Key Terms

| Term                      | Definition                                                                 |
|---------------------------|----------------------------------------------------------------------------|
| **STT** (Speech-to-Text)  | Converts spoken audio into written text.                                  |
| **TTS** (Text-to-Speech)  | Converts written responses into synthesized speech.                       |
| **LLM** (Large Language Model) | A powerful AI model that generates contextual responses based on input text. |
| **MQTT**                  | A lightweight messaging protocol used for real-time communication between devices. |
| **Dashboard**             | A web-based interface used by administrators to monitor and control the robot’s behavior. |
| **Static Environment**    | A fixed, controlled space with predictable conditions (e.g., the museum layout). |

# Section 2 - Needs assessment

## Functional Requirements

## Background Research

## Story Mapping

## Backlog

## Sprint 1 Planning

# Architecture design

## Scope

## System Dimensions and Non-Functional Requirements

## Domain modeling

## Description of components

## System component diagram

## Prototype

## Prototype testing