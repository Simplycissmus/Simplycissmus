![Patric Aeberhard, Switzerland. The trace shows a 35.22-second closing cycle of my window controller.](trace.svg)

I build **open hardware, embedded software and tools for working with Swiss public data**. My background is in statistics and digital transformation. On my workbench, a question usually starts with a measurement.

The trace above is the current drawn by two chain actuators closing a window. When the original controller failed, I kept the motors, designed a new PCB and [recorded what happened](https://github.com/Simplycissmus/windowmaster-s3-controller/blob/main/docs/calibration.md).

## Selected projects

| Project | What you can explore |
|---|---|
| [WindowMaster S3 Controller](https://github.com/Simplycissmus/windowmaster-s3-controller) | A 24 V window controller with KiCad sources, ESP-IDF firmware, MQTT and measured travel data. [See the repair](https://github.com/Simplycissmus/windowmaster-s3-controller/tree/main/hardware/photos) |
| [S3 Controllers](https://github.com/Simplycissmus/s3-controllers) | Four PC fan channels and a front-panel prototype on one ESP32-S3. [Follow the fan signal in your browser](https://simplycissmus.github.io/s3-controllers/#cooling/J_FAN1) |
| [Swiss knowledge retrieval](https://github.com/Simplycissmus/aeberhard-ai-rag-public) | A Claude Code plugin for exploring Swiss law, parliamentary records, statistics and research. Public plugin, invitation required for the service. |
| [Model railway control](https://github.com/Simplycissmus/model-railway-controller) | [V2.3](https://simplycissmus.github.io/model-railway-controller/#hardware) keeps the wiring tidy under my father’s control desk. [Try the simulator](https://simplycissmus.github.io/model-railway-controller/#simulator) or [inspect the unbuilt V2.4 RC1](https://simplycissmus.github.io/model-railway-controller/#study). |

## Earlier contributions

In 2026 I contributed two fixes to Meshtastic firmware. One [keeps the watchdog fed during GPS startup on RP2040](https://github.com/meshtastic/firmware/pull/11630). The other [logs a failed assertion and restarts the radio on RP2xx0](https://github.com/meshtastic/firmware/pull/11853).

[How I work · aeberhard.ai](https://aeberhard.ai/#workflow)
