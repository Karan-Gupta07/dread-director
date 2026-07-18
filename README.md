# Dread Director

**A biometric AI Director SDK for adaptive horror games.**

`dread-director` is the reusable decision-making layer behind a small Unity reference horror game. It turns camera-derived player signals into pacing decisions—when to build tension, escalate a scare, give the player relief, or select the calmest player as a target in multiplayer.

> Built for Hack the 6ix 2026. This is a game-adaptation prototype, **not** a medical device. It must never make health claims or use biometric data for diagnosis or treatment.

## The idea

Traditional horror pacing is scripted. Dread Director adapts it from real-time player state:

```text
Webcam + SmartSpectra on Linux sensor host
        │  pulse / face expression / HRV readiness
        ▼
VitalsSample over local UDP
        ▼
QNX Raspberry Pi: Dread Director (C++17 + OpenCV DNN)
        │  escalation / intensity / recovery decisions
        ▼
Unity reference game on a laptop
        │
lights, audio, monster timing, narration, HUD
```

The **SDK/Director is the deliverable**; the Unity game proves that another game can consume its decisions.

### Solana sponsor reward integration

After a player completes the demo, Unity can offer an explicit **Claim reward** action through the sponsor-provided Solana SDK. The reward client receives a game achievement/opaque claim ID only—never raw biometrics, a fear score, video, audio, or participant identity. It runs outside the QNX loop and cannot block gameplay. See [`docs/PROJECT_SCOPE.md`](docs/PROJECT_SCOPE.md#solana-sponsor-sdk-reward-feature).

## Names and boundaries

| Surface | Name |
| --- | --- |
| GitHub repository | `dread-director` |
| C++ namespace | `dread` |
| Unity C# namespace | `DreadDirector` |
| Future Unity package | `com.hackthe6ix.dreaddirector` |
| Demo game | *Dread Director: Night Watch* (working title) |

## Hackathon MVP

A judge can sit down, look at a webcam, complete a diegetic 60-second calibration sequence, and see their state change the game in real time.

1. SmartSpectra produces live pulse and face-expression data on a supported Linux host.
2. The sensor adapter emits normalized `VitalsSample` messages over the local network.
3. The QNX Raspberry Pi runs the C++ Director and on-device OpenCV DNN inference.
4. The Director emits `escalate`, `panic`, `recovery`, and state-telemetry messages.
5. Unity receives those messages and changes one-room horror pacing: lighting, ambience, apparition timing, and an on-screen debug HUD.

The initial game is intentionally one room, one monster, and two scare assets—not a content-heavy horror game.

## Critical platform truth

SmartSpectra's documented C++ targets are Linux, macOS, and Windows; **QNX is not a documented SmartSpectra target**. Do not claim it runs natively on QNX without a vendor-provided QNX build.

The planned honest topology is:

- **Linux sensor host:** SmartSpectra + webcam adapter. This may be an ARM64 Linux Raspberry Pi or a Linux laptop.
- **QNX Raspberry Pi:** Dread Director decision core, local transport, and OpenCV DNN model inference.
- **Unity laptop:** reference game / visual presentation.

This preserves the QNX contribution: the real-time Director decision loop runs locally on QNX and does not depend on cloud inference. See [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md).

## Repository status

This repository currently contains the project contract and architecture. Implementation folders and runnable targets will be added in this order:

```text
.
├── docs/                   # architecture, MVP scope, validation notes
├── configs/                # designer-facing Director tuning profiles
├── director-core/          # portable C++17 SDK; no SmartSpectra dependency
├── sensor-host/            # Linux-only SmartSpectra adapter
├── qnx-host/               # QNX executable, UDP receiver, OpenCV DNN adapter
├── unity-demo/             # Unity 6 URP reference game
├── recordings/             # ignored local sensor captures/replay fixtures
└── AGENTS.md               # implementation context for contributors and agents
```

## Design-facing API target

The core has no Unity, QNX, SmartSpectra, or network dependency. It consumes a normalized `VitalsSample` and produces `PlayerState` and Director events.

```cpp
namespace dread {
  const PlayerState& Director::ingest(const VitalsSample& sample);
  bool Director::shouldEscalate() const;
  float Director::nextEventIntensity() const;
  int Director::pickTarget(const std::vector<PlayerState>& players) const;
}
```

Events include `onEscalate`, `onPlayerBroke`, and `onRecoveryDetected`. Designers tune thresholds and pacing from JSON configuration rather than source code.

## Scope and build order

Read [`docs/PROJECT_SCOPE.md`](docs/PROJECT_SCOPE.md) before adding features. It separates the demo-critical path from optional microphone, weapon, LLM, and blockchain ideas.

## Setup status

No buildable targets exist yet. The first implementation milestone is a deterministic C++17 `director-core` library with replayable samples, followed by the Unity fake-Director scene. See [`AGENTS.md`](AGENTS.md) for contribution rules.
