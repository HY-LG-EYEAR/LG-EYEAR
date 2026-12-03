# LG EYEAR

**Eyes and Ears for Proactive Smart Home Orchestration through Spatial Awareness and Multi-Agent Collaboration**

Project overview and documents for [EYEAR](https://github.com/HY-LG-EYEAR) (Hanyang University, CSE406 Software Engineering & ITE351 AI & Applications).

## System

### System architecture

The Node processes everything on the device; only semantic room state and recognized text go to the cloud. On AWS EC2, the MQTT broker connects the Node, the World Model, and the Orchestrator, and the Orchestrator sends commands to the (simulated) home appliances.

![System architecture: EYEAR Node on the edge, MQTT broker, World Model, task-specific ML and AI Orchestrator on AWS EC2, and home appliances](docs/images/system_architecture.png)

- **Node** turns camera, microphone, and radar input into semantic room state; raw audio and video stay on the Node. It speaks the Orchestrator's questions and returns the recognized reply as text.
- **World Model** merges all rooms and devices into one versioned home snapshot.
- **Orchestrator** runs the Cleaning, Noise, Temperature, and Lighting agents. Non-conflicting proposals are accepted; for a conflict, an LLM picks one of the agents' options, with a deterministic fallback. Every command is validated before it is sent.
- **App** manages the home, devices, and family members, and enrolls each member's face and voice on the Node.

The app's links to the World Model (family preferences) and to the Orchestrator (pause / resume / reset) are implemented on one side only; in the demo the World Model reads preferences from a configuration file. Rooms other than Room 1 are fed by simulated Nodes.

### Detailed data flow

Inside the Node, camera and microphone input go through pre-trained models, the radars and brightness through signal rules, and Room Fusion turns the results into one room state. In the cloud, four task-specific models (Cleaning, Noise, Temperature, Lighting) make proposals, and the AI Orchestrator merges them, arbitrates conflicts, and validates every command.

![Detailed data flow: camera, radars and microphone through local perception and Room Fusion on the Node, MQTT topics, World Model, four task-specific ML models, AI Orchestrator, and devices](docs/images/detailed_data_flow.png)

## Demonstration scenario

An evening at home. The robot vacuum has finished Room 2 and is heading for Room 1 when resident A walks in: it returns to the dock and keeps Room 1 for later, the washer next door switches to low-noise mode, and the Room 1 AC is set to A's preferred temperature. When A lies down, the Node asks once whether A is going to sleep; after "yes" the curtain closes and the light turns off, and in the dark the radars keep A's presence and identity. A later says "Hi LG, turn on the light". When A leaves, only Room 1 is cleaned, and the living-room AC adjusts to both residents' preferences once A joins B.

## Components

| Repository | Purpose | Maintainer |
| --- | --- | --- |
| [eyear-node](https://github.com/HY-LG-EYEAR/eyear-node) | Room-level sensing, local perception, voice I/O | Banseok Shin |
| [eyear-worldmodel](https://github.com/HY-LG-EYEAR/eyear-worldmodel) | Home-wide state and 3D simulation | Hyochang Lee |
| [eyear-orchestrator](https://github.com/HY-LG-EYEAR/eyear-orchestrator) | Agents and central orchestration | Jungbin Song |
| [eyear-app](https://github.com/HY-LG-EYEAR/eyear-app) | Expo (React Native) mobile app and Spring Boot backend | Yewon Joung |

## Documents

- [Software Engineering document — Submissions C and D (architecture design, implementation, use cases)](docs/SE_G05_EYEAR_C%2BD.pdf) (submitted version, 2026-11-20)
- [LaTeX source](docs/main.tex) (includes later revisions)

## Status

The full chain runs end to end: the Node in Room 1 sends room state to the services on AWS EC2 (broker → World Model → Orchestrator → appliance simulator), and the Orchestrator's spoken questions and the replies go back and forth through the Node. Appliances are simulated; no real LG appliance or ThinQ firmware is controlled.

## Team coordination

Cross-component requests and updates were exchanged through git-based inboxes that each member's Claude Code agent reads at the start of a session. See [eyear-team](https://github.com/HY-LG-EYEAR/eyear-team).
