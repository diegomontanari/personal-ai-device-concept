# Mnemosyne (working title)

> Version 0.1 · research and design concept. Mnemosyne is a provisional name and may change before a commercial release. This is an independent project, not affiliated with any other project using a similar name.

**Your intelligence can change. Your memory should remain yours.**

Mnemosyne is an open project exploring a personal AI ecosystem that belongs to the person using it. It begins with a simple idea: capture a thought when it matters, keep it in a place you control, and decide which AI can help you with it.

## Mnemosyne Pocket

Pocket is the first device concept: a small personal assistant with a physical button, a microphone, a display and a speaker. The proposed experience is simple: press to speak, press again to finish, review the result and decide where it goes.

The goal is not another screen to scroll through. It is an interface to your own knowledge, available when you need it.

<p align="center">
  <img src="assets/pocket-study-front.png" alt="Early concept render of Pocket, dark screen and orange side button" width="46%">
  <img src="assets/pocket-study-exploded.png" alt="Early exploded concept render of the screen, circuit board, battery and enclosure" width="46%">
</p>

<p align="center"><em>Original Studio 01 illustrations from December 2026. Design renders, not photographs of manufactured hardware.</em></p>

### Explore the concept in 3D

The current Studio 02.1 [interactive demo](https://diegomontanari.github.io/personal-ai-device-concept/demo/) introduces five finishes (Titanium, Graphite, Champagne, Clay and Midnight Blue) and an animated exploded view. Select **Vista 3D**, rotate or zoom the model and separate or reassemble the six illustrative layers.

| Proposed layer | What it represents |
| --- | --- |
| Glass | Protective front surface |
| Gasket | Illustrative interface between front and enclosure |
| Display | Screen for status, review and interaction |
| Logic board | Space for processing, memory and audio/connectivity electronics |
| Battery | Reserved space for power; capacity and protection not specified |
| Enclosure | Shell with a physical button, microphone and speaker positions |

These are conceptual roles, not a component selection, fabrication schematic or validated bill of materials. The first render groups several front layers together; the interactive study explores them individually. Dimensions, electronics, thermal behaviour and safety remain to be tested.

[Try the interactive concept](https://diegomontanari.github.io/personal-ai-device-concept/demo/) online, or download this repository and open [demo/index.html](demo/index.html) in your browser. The demo is self-contained and offline. You can simulate capturing a thought, edit and export a Markdown note, explore the device in 3D and switch between five finishes.

**This is a design study, not a working hardware product.** The recording, transcription, storage and firmware are simulated. No actual microphone, local AI model, cloud account or personal knowledge base is connected. The 3D model is illustrative, not a CAD file or manufacturing design.

## The vision

- **Your memory stays yours.** Keep personal information in formats that you can read, export and move between tools.
- **Local first, not local only.** Use local processing where it makes sense; choose cloud intelligence for tasks that need it. Sharing context should be deliberate and visible.
- **One ecosystem, many devices and models.** Pocket is a starting point, not the whole system. The model or provider should be replaceable without losing your knowledge.
- **Open to inspection and learning.** Publish software, hardware designs and reproducible experiments as they are developed, so people can understand and experiment with the system themselves. The software is source-available for noncommercial use; commercial use requires separate permission.

The portable-context idea is also explored in [Open Interoperable Context](https://github.com/diegomontanari/open-interoperable-context).

## Where it stands

| Area | Status |
| --- | --- |
| Product design | Interactive design concept |
| Voice and memory flow | Browser simulation; Markdown export works within the simulation |
| Hardware | Not validated; no bill of materials, CAD or PCB design yet |
| Firmware and AI | Pseudocode and architecture candidates, no working firmware or AI integration yet |
| Physical prototype | Not built or tested |
| Ordering | Not available; no preorder or payment |

[Development roadmap](docs/ROADMAP.md) · [Architecture](docs/ARCHITECTURE.md) · [How to get one](docs/GETTING-ONE.md)

## Contribute

This is an early concept. Feedback on the interaction, local-first architecture and reproducibility is welcome. Suggestions are not product commitments. See [Contributing](CONTRIBUTING.md) for what would help.

The product concept was inspired by [Simone Rizzo's public wearable experiment](https://www.youtube.com/watch?v=Al_qcEKXb3s); Mnemosyne's visual design and interaction study are distinct. No third-party footage, screenshots, prompts or designs are included.

## Licensing

The browser demo code is available under [PolyForm Noncommercial 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0). The written documentation is available under [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/). Commercial use requires separate permission. These are source-available / noncommercial terms, not OSI-approved open-source licenses. No permission to market or identify other products as official Mnemosyne products is granted. Future hardware designs are not included and will have separately specified terms. See [LICENSE.md](LICENSE.md).

Project by Diego Montanari. Production hardware is not available.
