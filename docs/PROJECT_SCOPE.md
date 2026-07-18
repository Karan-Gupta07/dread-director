# Project Scope: Dread Director

## Product statement

Dread Director is a reusable C++17 biometric pacing library for horror games. It accepts normalized player-state inputs and returns game-facing pacing decisions. A Unity horror scene is a reference implementation, not the primary product.

## Success criterion

During a live demo, a judge can observe a visible causal chain:

```text
player expression / pulse changes
→ validated VitalsSample
→ QNX Director updates PlayerState
→ Director selects pacing response
→ Unity game reacts at a matching intensity
```

The debug HUD must show the input readiness/signal quality and state values so the adaptation is observable rather than asserted.

## Must-have MVP

### SDK and QNX decision node

- Portable C++17 `director-core` with no Unity and no SmartSpectra headers.
- `VitalsSample`, `PlayerState`, readiness flags, baseline calibration, arousal, sustained stress, and composure trend.
- `Director` API: `ingest`, `shouldEscalate`, `nextEventIntensity`, `pickTarget`, callbacks for escalation/panic/recovery.
- Designer-owned JSON profile for thresholds and pacing.
- QNX executable receives local vitals messages over UDP and emits Director messages over UDP.
- Use OpenCV's **DNN module** with a tiny ONNX model for local Director inference if the QNX OpenCV port includes `opencv2/dnn.hpp`; preserve a deterministic heuristic fallback.

### Sensor node

- SmartSpectra C++ runs only on a documented supported Linux host.
- Webcam input requests only the minimum useful metrics: pulse, face expression, HRV, and validation status.
- Adapter converts callback payloads to `VitalsSample` and sends packets over the isolated local network.
- Sensor validation gates all state integration: no face, poor framing, too dark/bright, or low frame rate must be surfaced in the HUD.

### Unity reference demo

- Unity 6 URP, one small night-watch/security-room scene.
- A 60-second diegetic calibration sequence: player is still, webcam can see their face, baseline pulse and HRV windows warm up.
- Two escalating scare effects: light/ambient manipulation and a single apparition + sting.
- A recovery beat after panic; no constant punishment.
- Keyboard-driven fake Director mode so game development and rehearsals do not depend on hardware.
- UDP receiver that replaces fake events with QNX events without altering game-effect code.
- Debug HUD: arousal, sustained stress, composure, pulse/HRV readiness, validation status, latest Director action.

### Demo resilience

- Record and replay a valid `VitalsSample` stream.
- Have the replay mode ready if booth lighting, Wi-Fi, camera, or SmartSpectra fails.
- Bring a webcam, USB extension, and a small face-facing LED light. Seat the player 50–80 cm from camera and keep the scene's real-world demo area adequately lit.

## Solana sponsor-SDK reward feature

This is a committed sponsor-track feature, implemented **after the local state → QNX Director → Unity effect loop works**. It demonstrates an opt-in reward claim for completing the Night Watch challenge; it is not part of the real-time pacing loop.

### Reward milestone

1. Unity receives a `session_complete` / `reward_eligible` game event after the player finishes the calibration and survival loop.
2. Unity displays the achievement and a clear **Claim reward** action.
3. Only after the player's action, the Unity reward client invokes the sponsor-provided SDK to create or claim a Solana reward/badge using the sponsor's documented network and program flow.
4. The game shows transaction/claim status, plus a graceful local “reward unavailable” result if the sponsor service, wallet, or network is unavailable.
5. The exact SDK calls, cluster, token/badge type, and eligibility requirements must follow current sponsor documentation; do not invent an on-chain contract or SDK interface.

### Privacy and security boundary

- On-chain/off-chain reward metadata is limited to a game achievement or opaque session/claim ID. **Never send pulse, HRV, facial expression, audio, raw video, names, or a biometric-derived score to Solana or the sponsor SDK.**
- Reward eligibility is based on a completed gameplay session, not on “who was least scared,” a medical inference, or any health-like score.
- The QNX node never connects to a wallet, blockchain RPC, or reward service. It only produces gameplay state/events on the local network.
- Wallet connection and transaction approval occur in the Unity reward client and require an explicit player action.
- Never commit seed phrases, private keys, wallet exports, sponsor API keys, signed transactions, or participant identifiers. Use the sponsor's sanctioned test/demo environment unless the team has explicit authorization for another network.
- A reward failure must not interrupt gameplay or prevent the demo from completing.

## Should-have

- ElevenLabs narration driven by Director state, using a small curated line bank and a non-blocking fallback clip.
- Microphone loudness as an **optional** local gameplay input (scream/noise meter), never a reason to store voice recordings.
- MPU6050 weapon/controller movement as an optional combat or interaction input.
- A small two-player/replay demonstration for `pickTarget`.
- Measured QNX timing/jitter visualization for the sensor-to-decision loop.

## Stretch only

- LLM-generated narration (Gemini or equivalent) behind an explicit network flag, with prewritten offline fallback lines.
- Eye/landmark-driven monster spawn targeting.
- A richer monster/level, combat system, procedural environments, or backrooms content.

## Explicitly out of scope for the hackathon MVP

- Medical measurement claims, health advice, diagnosis, treatment, or blood-pressure estimation.
- Claiming SmartSpectra is running on QNX without an official supported build.
- Cloud dependency in the QNX Director decision loop.
- Storing raw camera frames, face landmarks, audio, biometric history, API keys, wallet secrets, or player identities in Git.
- Making gameplay inaccessible or coercive: provide a pause/exit control, avoid forcing loud noise, and use a clearly visible consent/calibration start screen.
- Deploying a custom Solana program, custodying funds, issuing a real-value financial product, or creating rewards outside the sponsor SDK's documented flow.

## Input and integration prioritization

| Input / integration | Role | Demo priority | Notes |
| --- | --- | --- | --- |
| Facial fear/expression | Fast arousal signal | Must-have | No warm-up; use when face validation is good. |
| Pulse rate | Fast arousal signal | Must-have | Compare against player baseline, not an absolute target. |
| HRV / Baevsky | Slow sustained-stress signal | Must-have after warm-up | Confidence is zero until the 60-second window completes. |
| Breathing | Optional confirmation | Do not trigger on it | Motion/talking/flinching makes it unreliable. |
| Solana sponsor SDK reward | Opt-in post-session achievement claim | Sponsor-track feature | Keep biometric data and QNX out of this flow. |
| Microphone loudness | Optional game mechanic | Should-have | Use a local RMS meter; do not retain recordings. |
| MPU6050 weapon tracking | Optional input | Should-have | Do not make it required for the first playable loop. |
| LLM narrator | Presentation layer | Stretch | Must never block or decide the real-time loop. |

## Team focus proposal

| Workstream | Primary owner | First deliverable |
| --- | --- | --- |
| SmartSpectra sensor adapter + state data | Karan | Live or replayed `VitalsSample` UDP stream |
| QNX Director + OpenCV DNN | Karan | QNX receives samples and emits Director decisions |
| Unity scene + controls | Georgia / Komali | One-room playable fake-Director demo |
| Solana sponsor-SDK reward client | Karan | Explicit, post-session reward claim from Unity using fake eligibility first |
| Audio / narration / microphone | Aditi / Komali | Curated sting and optional narration fallback |
| Sensor/hardware integration | Team | Camera, LED, Pi network, replay fallback |

Ownership is a starting point only; prioritize an end-to-end working path over component completeness.

## Demo script

1. Explain: “This is a reusable AI Director, not a one-off game mechanic.”
2. Player accepts the demo and begins calibration.
3. HUD shows face/pulse readiness; HRV appears once warmed.
4. A subtle event happens; the game observes arousal/trend.
5. When the player settles, the Director schedules an intensity-scaled scare.
6. If panic is detected, the game backs off; after recovery, it re-arms.
7. Show the QNX node / timing HUD and state that OpenCV DNN inference is local.
8. On session completion, show the opt-in Solana sponsor-SDK reward claim; explain that it receives only the achievement, never biometric data.
9. Mention replay fallback only if needed; never fake a “live” run.
