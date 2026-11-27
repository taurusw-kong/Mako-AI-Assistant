# Mako, a fully local voice AI assistant with a robot body

Mako is a personal voice assistant that I designed and built end to end, from the language-model server and speech pipeline to the desktop and phone apps and an ESP32 robot body. Its "brain" runs entirely on my own hardware. No conversation is sent to a cloud AI service.

This repository is a **project showcase**. The source code, model configuration, character design and personality are kept private.

## What it does

- **Talks and listens** in English, Japanese and Tamil, with natural speech synthesis and blended voices tuned by ear.
- **Remembers** the people it talks to. It learns new facts instantly when told, and reflects on its conversations overnight to keep a growing long-term memory.
- **Looks things up** on the web (news and encyclopedia search, weather) only when a question is about the outside world.
- **Runs anywhere at home** through a desktop app, an Android phone app and a smartwatch shortcut, all talking to the same brain.
- **Has a body.** An ESP32-S3 board with microphone, amplifier and speaker gives it a physical presence on the desk, with push-to-talk control.

## System design

```mermaid
flowchart LR
    subgraph Clients
        D[Desktop app]
        P[Android app]
        W[Smartwatch]
        E[ESP32-S3 robot body]
    end
    subgraph Brain["Local GPU server"]
        L[Local LLM<br/>llama.cpp]
        M[Long-term memory<br/>+ nightly reflection]
        T[Tools<br/>web search, weather]
        S[Speech<br/>recognition + TTS]
    end
    F[Fallback model<br/>on the desktop computer]
    D & P & W & E -->|private encrypted network| S
    S <--> L
    L <--> M
    L <--> T
    D -. server offline .-> F
```

- **Brain.** An open-weight language model served with llama.cpp on a GPU laptop, fully offloaded to the GPU. When that machine is off, the desktop client switches automatically to a smaller model running locally, and memory stays in sync between the two.
- **Speech.** Speech recognition in, neural text-to-speech out, with a dedicated Japanese pronunciation pipeline and per-language voice blending.
- **Networking.** Clients find the server automatically on the home network or over a private encrypted mesh network when away, and verify it with a pinned host key before connecting.
- **Robot body.** Custom firmware for the ESP32-S3 streams audio to the server and plays replies back through an I2S amplifier and speaker.

## Testing

I evaluate Mako like a model, not a demo. Exam suites of more than 500 questions cover general knowledge, held-out questions for honest generalisation, casual mixed-language conversation and open-ended reasoning, graded automatically and by reading. Every training round produces a PDF report so progress can be tracked over time.

## Built with

Python · llama.cpp · open-weight LLMs · neural TTS · ESP32-S3 (Arduino core) · Android · secure mesh networking

## Roadmap

- On-device wake word on the ESP32 body
- Moving the brain to a dedicated single-board computer with home-automation control
- Camera-based perception for the robot body

## License

All rights reserved. See [LICENSE](LICENSE). This showcase may be viewed, but no part of the project may be copied, reused or redistributed without written permission.
