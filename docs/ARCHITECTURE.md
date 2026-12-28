# Architecture: a design to test, not a specification

## A proposed flow

1. A deliberate button press starts capture with an unmistakable indicator.
2. A second press finishes it. The audio is processed locally when possible.
3. The user can review, discard or confirm the draft.
4. A confirmed note is stored in a user-owned format, initially Markdown.
5. For a more demanding request, a cloud model may be chosen explicitly. Only reviewed, task-relevant context should be sent.

The browser demo implements only a simulation of steps 1–4. It makes no recording, transcription or model calls. Neither memory durability nor device security is implemented.

## Three candidates

| Candidate | Benefits | What must be measured |
| --- | --- | --- |
| Standalone | Most independent of other devices | Model memory, latency, draw, heat, battery life, enclosure |
| Personal hub | Pocket can use a model on a computer owned by the user | Connection reliability, offline behaviour, latency, authentication |
| Hybrid | Lightweight work on-device, heavier work on a personal computer or explicitly chosen cloud | Context boundaries, energy, sync, failure modes |

No candidate is selected yet. Compare them on one narrow use case first: capture, transcribe and save a short note that the user can inspect. A hub-based prototype is a reasonable starting hypothesis because the wearable need not host a full large model.

## Design constraints

- Make recording state and stop/cancel obvious; no background listening by default.
- Keep a user-owned source of truth; derived search indexes must be rebuildable.
- Keep cloud transfer optional and understandable. Do not promise privacy merely because a model runs locally.
- Handle no connection without silently transmitting or losing confirmed work.
- Separate simulation, software prototype and physical evidence. Do not label an illustrative PCB as a working design.

The actual hardware, interfaces, security model and energy budget remain to be designed and tested.
