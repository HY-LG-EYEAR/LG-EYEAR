# LG EYEAR

**Eyes and Ears for Proactive Smart Home Orchestration through Spatial Awareness and Multi-Agent Collaboration**

Project overview and documents for [EYEAR](https://github.com/HY-LG-EYEAR) (Hanyang University, Fall 2026, CSE406 Software Engineering & ITE351 AI & Applications).

EYEAR (EYE + EAR) is a distributed perception and proactive orchestration system meant to extend the contextual awareness of an AI home hub such as LG ThinQ ON. A room-level **EYEAR Node** combines a camera, microphone, speaker, and two mmWave radars with local pre-trained models and reports semantic observations instead of raw audio and video. A **World Model** fuses all rooms into one versioned home snapshot. Four role-based agents (Cleaning, Noise, Temperature, Lighting) make proposals, and a central **Orchestrator** accepts the ones that do not conflict, lets an LLM choose among the agents' options when they do (with a deterministic fallback), and validates every command before it is sent. When a resident appears to be resting, the system asks by voice whether they are going to sleep instead of guessing.

## Demo video

[![EYEAR demonstration video](https://img.youtube.com/vi/ZBIV4sdLtt4/hqdefault.jpg)](https://www.youtube.com/watch?v=ZBIV4sdLtt4)

[Watch on YouTube](https://www.youtube.com/watch?v=ZBIV4sdLtt4)

## System

### System architecture

The Node processes everything on the device; only semantic room state and recognized text leave it. On AWS EC2, the MQTT broker connects the Node, the World Model, the Orchestrator, and the appliance simulator, and the Orchestrator sends validated commands to the (simulated) home appliances.

![System architecture: EYEAR Node on the edge, MQTT broker, World Model, task-specific ML and AI Orchestrator on AWS EC2, and home appliances](docs/images/system_architecture.png)

- **Node** turns camera, microphone, and radar input into a room state message: who is there (face, or voice when the face is not visible), where (radar position), in what posture, whether they are resting, how bright and how loud the room is. In the dark the radars carry the identity recognized earlier. When a sensor is missing or unsure the Node sends `UNKNOWN` or a lower confidence. It speaks the Orchestrator's sentences and returns what it heard as text, including commands after the wake phrase "Hi LG".
- **World Model** merges the room states, appliance states, and family profiles into one versioned home snapshot (WorldSnapshot 2.0). It only describes the home and marks what it does not know (unknown occupancy, stale evidence).
- **Orchestrator** runs the Cleaning, Noise, Temperature, and Lighting agents, each with a small scikit-learn model and a rule fallback. Non-conflicting proposals are accepted; for a conflict, the LLM can only pick one of the agents' options, and a deterministic fallback decides when the LLM is unavailable. Commands are checked against device capabilities, freshness, manual overrides, and user restrictions, and every decision is recorded.
- **Appliance simulator** stands in for six appliances (robot vacuum, washer, two air conditioners, Room 1 light and curtain): it applies commands and reports states and results.
- **App** manages the home, floor plan, devices, routines, and family members (with preferred temperature), and enrolls each member's face and voice directly on the Node over the home network. The Node keeps only features; nothing biometric reaches the backend or the cloud.

### Detailed data flow

Inside the Node, camera and microphone input go through pre-trained models, the radars and brightness through signal rules, and Room Fusion turns the results into one room state. In the cloud, four task-specific models (Cleaning, Noise, Temperature, Lighting) make proposals, and the AI Orchestrator merges them, arbitrates conflicts, and validates every command.

![Detailed data flow: camera, radars and microphone through local perception and Room Fusion on the Node, MQTT topics, World Model, four task-specific ML models, AI Orchestrator, and devices](docs/images/detailed_data_flow.png)

### Prototype scope

- One physical Node in Room 1: a macOS laptop (camera, microphone, speaker) with an HLK-LD2450 and an HLK-LD2410C radar. The living room, Room 2, and the laundry room are fed by simulated Nodes in the same message format.
- The MQTT broker (Mosquitto), World Model, appliance simulator, Orchestrator, and app backend run as services on one AWS EC2 instance and are deployed automatically from each repository's `main` branch.
- No model is trained on real household data: the Node uses pre-trained models, and the agents' models are trained on a household simulator.
- Appliances are simulated. No physical LG appliance, ThinQ ON firmware, or production LG ThinQ app is used.

## Demonstration scenario

A summer evening. Residents A and B prefer 24 °C and 26 °C. Only Room 1 has the physical Node; A is played by a team member enrolled on it.

| Step | What happens | What the system does |
| --- | --- | --- |
| t0 | Washer running; B watches TV in the living room; the vacuum is cleaning Room 2 with Room 1 next | Living-room AC on at 26 °C, airflow toward B; vacuum plan kept |
| t1 | Room 2 is done; before the vacuum enters Room 1, A walks in and is identified by face | Route conflict "keep plan vs. return to dock" → return to dock (LLM or fallback), Room 1 kept as remaining work; washer to low-noise mode; Room 1 AC on at 24 °C toward A |
| t2 | A lies down and rest evidence persists | One question, "Are you going to sleep?", addressed to A by name; vacuum start held |
| t3 | A answers "yes" | Curtain closes, light turns off |
| t4 | Room dark | Radars keep A's presence and identity; protection kept, no repeated question |
| t5 | A says "Hi LG, turn on the light" | Light on only, with a spoken acknowledgement; curtain stays closed |
| t6 | A leaves Room 1 | When Room 1 is confirmed empty: cleaning starts in Room 1 only, washer back to normal, Room 1 AC off |
| t7 | A sits next to B in the living room | Living-room AC to 25 °C, airflow toward A; no question for sitting; Room 2 is not cleaned again |

A "no", an unclear answer, or no answer leaves the lights and curtain unchanged; the other rules keep working.

## Repositories

**System components**

| Repository | Purpose | Maintainer |
| --- | --- | --- |
| [eyear-node](https://github.com/HY-LG-EYEAR/eyear-node) | Room-level sensing, local perception, voice I/O, enrollment server | Banseok Shin |
| [eyear-worldmodel](https://github.com/HY-LG-EYEAR/eyear-worldmodel) | Home-wide state, appliance simulator, and 3D simulation | Hyochang Lee |
| [eyear-orchestrator](https://github.com/HY-LG-EYEAR/eyear-orchestrator) | Agents, learned models, and central orchestration | Jungbin Song |
| [eyear-app](https://github.com/HY-LG-EYEAR/eyear-app) | Expo (React Native) mobile app and Spring Boot backend | Yewon Joung |

**Project and team**

| Repository | Purpose | Maintainer |
| --- | --- | --- |
| [LG-EYEAR](https://github.com/HY-LG-EYEAR/LG-EYEAR) | This page: system overview, course documents, presentation, and demo video | Jungbin Song |
| [eyear-team](https://github.com/HY-LG-EYEAR/eyear-team) | How the team coordinated (git-based inboxes read by each member's Claude Code agent), the connection map of all components, and the AWS EC2 server configuration (systemd services, Mosquitto, automatic deployment) | Banseok Shin |
| [.github](https://github.com/HY-LG-EYEAR/.github) | Organization profile shown on the [HY-LG-EYEAR](https://github.com/HY-LG-EYEAR) GitHub page | Jungbin Song |

## Documents

### CSE406 Software Engineering

- [Final report (PDF)](docs/SE_G05_EYEAR_Final.pdf): requirements, specification, architecture design and implementation, use cases, and discussion
- [LaTeX source (main.tex)](docs/main.tex)
- Final presentation: [PDF](docs/G05_EYEAR_Presentation.pdf) · [PowerPoint](docs/G05_EYEAR_Presentation.pptx) (Korean)

### ITE351 AI & Applications

- [Project page (Notion)](https://app.notion.com/p/LG-EYEAR-422af0b8b78680649540d6a01871888b)
- [Video (YouTube)](https://www.youtube.com/watch?v=kNRLYjJxU-A)

## Status

### Connections

| Flow | Transport | Status |
| --- | --- | --- |
| Room state and Node status: Node → World Model | MQTT | ✅ Implemented on both sides |
| Home snapshot: World Model → Orchestrator | HTTP | ✅ Implemented on both sides |
| Speech: Orchestrator → Node | MQTT | ✅ Implemented on both sides |
| Replies and "Hi LG" commands (text only): Node → Orchestrator | MQTT | ✅ Implemented on both sides |
| Device commands: Orchestrator → appliance simulator | MQTT | ✅ Implemented on both sides |
| Device states and results: simulator → World Model → Orchestrator | MQTT, HTTP | ✅ Implemented on both sides |
| Face and voice enrollment: App → Node | HTTP (home network) | ✅ Implemented on both sides |
| Family preferences: App backend → World Model | HTTP | ⚠️ Backend side only; the World Model reads profiles and routines from `config/app_demo.json` |
| Operator control (pause, resume, reset): App → Orchestrator | HTTP | ⚠️ Orchestrator side only |

Details: [eyear-team connections](https://github.com/HY-LG-EYEAR/eyear-team/blob/main/docs/connections.md) (Korean).

### Verification

- **Automated tests:** Orchestrator 102 (contract, agents, conflicts, LLM selection and fallback, dialogue, direct commands, retries, MQTT workers, full t0–t7 scenario, HTTP service), World Model 128, and Node unit tests for activity, audio, continuity, enrollment, fusion, radar, replay, room state, schema, speaker recognition, vision, and the voice session.
- **Recorded Node stream through the services:** a 227-second recording of the physical Node (lying down, lights off, a passer-by, one minute of rest, leaving) was replayed into the World Model and the Orchestrator. All snapshots were accepted and the sleep question was asked once. With the appliance simulator added, the question, a scripted "yes", the curtain and light commands, AC off, and a cleaning start appeared in order with completed results.
- **Physical Node with the EC2 services:** the Node spoke the sleep question and recognized a short spoken answer.
- **Enrollment:** a resident's face and voice were enrolled from the app on the physical Node.
- **Learned models:** evaluated on held-out simulated households only; the figures show agreement with the simulator, not accuracy in a real home.

### Limitations

- A complete t0–t7 run on the server with the physical Node, live speech, and the live LLM has not been recorded, and latency has not been measured.
- The app's preference and control connections above are implemented on one side only.
- Messages are not encrypted in transit; the broker requires a password, and internal ports are closed on the server.
- Known defects: a question to a resident whose identity is still unknown uses the raw label `UNKNOWN` instead of a name, and in one run the washer switched between low-noise and normal mode every 13–17 seconds while Room 1 occupancy fluctuated.

## Team

| Member | Role |
| --- | --- |
| Jungbin Song | AI agent and control systems, development management |
| Banseok Shin | Edge AI and sensor systems (Node), server deployment |
| Hyochang Lee | Data fusion and simulation (World Model, appliance simulator, 3D simulation) |
| Yewon Joung | Full-stack (mobile app and backend) |

Cross-component requests and updates were exchanged through git-based inboxes that each member's Claude Code agent reads at the start of a session. See [eyear-team](https://github.com/HY-LG-EYEAR/eyear-team).
