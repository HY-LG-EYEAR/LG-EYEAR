# EYEAR

**Eyes and Ears for Proactive Smart Home Orchestration through Spatial Awareness and Multi-Agent Collaboration**

Project overview and documents for [EYEAR](https://github.com/HY-LG-EYEAR) (Hanyang University, CSE406 Software Engineering & ITE351 AI & Applications).

## System

### System architecture

The Node processes everything on the device; only semantic room state and recognized text go to the cloud. On AWS EC2, the MQTT broker connects the Node, the World Model, and the Orchestrator, and the Orchestrator sends commands to the (simulated) home appliances.

![System architecture: EYEAR Node on the edge, MQTT broker, World Model, task-specific ML and AI Orchestrator on AWS EC2, and home appliances](docs/images/system_architecture.png)

### Detailed data flow

Inside the Node, camera and microphone input go through pre-trained models, the radars and brightness through signal rules, and Room Fusion turns the results into one room state. In the cloud, four task-specific models (Cleaning, Noise, Temperature, Lighting) make proposals, and the AI Orchestrator merges them, arbitrates conflicts, and validates every command.

![Detailed data flow: camera, radars and microphone through local perception and Room Fusion on the Node, MQTT topics, World Model, four task-specific ML models, AI Orchestrator, and devices](docs/images/detailed_data_flow.png)

### Connections

```mermaid
flowchart LR
  N["Node (Room 1, physical)<br/>camera, mic, speaker, 2 mmWave radars<br/>eyear-node"]
  subgraph EC2["AWS EC2 (systemd, auto-deploy from main)"]
    B(["MQTT broker<br/>Mosquitto"])
    W["World Model<br/>WorldSnapshot 2.0<br/>eyear-worldmodel"]
    O["Orchestrator<br/>4 agents + LLM arbitration + validation<br/>eyear-orchestrator"]
    S["Appliance simulator<br/>worldmodel.device_sim"]
    AB["App backend<br/>Spring Boot"]
  end
  A["Mobile app<br/>Expo<br/>eyear-app"]

  N -->|room state, status, voice reply/command| B
  B -->|speak| N
  B -->|room state, device state/result| W
  W -->|HTTP: snapshots, device results| O
  O -->|speak, device command| B
  B -->|voice reply/command| O
  B -->|device command| S
  S -->|device state/result| B
  A -->|face/voice enrollment, home Wi-Fi, features only| N
  A --- AB
  AB -.->|family preferences| W
  A -.->|pause / resume / reset| O
```

Solid lines run in the demo. Dashed lines are implemented on one side only: the app backend serves family preferences and the Orchestrator accepts control requests, but in the demo the World Model reads preferences from a configuration file, and the app does not yet call the Orchestrator's control API. Other rooms are fed by simulated Nodes.

- **Node** turns camera, microphone, and radar input into semantic room state; raw audio and video stay on the Node. It speaks the Orchestrator's questions and returns the recognized reply as text.
- **World Model** merges all rooms and devices into one versioned home snapshot.
- **Orchestrator** runs the Cleaning, Noise, Temperature, and Lighting agents. Non-conflicting proposals are accepted; for a conflict, an LLM picks one of the agents' options, with a deterministic fallback. Every command is validated before it is sent.
- **App** manages the home, devices, and family members, and enrolls each member's face and voice on the Node.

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

The full chain runs end to end on AWS EC2: Node → broker → World Model → Orchestrator → appliance simulator, with spoken questions and replies between the Orchestrator and the Node. Appliances are simulated; no real LG appliance or ThinQ firmware is controlled.

## Team coordination

Cross-component requests and updates were exchanged through git-based inboxes that each member's Claude Code agent reads at the start of a session. See [eyear-team](https://github.com/HY-LG-EYEAR/eyear-team).
