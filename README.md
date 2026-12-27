![Patric Aeberhard, Switzerland. The trace shows a 35.22-second closing cycle of my window controller.](trace.svg)

I build **open hardware, embedded software and tools for working with Swiss public data**. My background is in statistics and digital transformation. On my workbench, a question usually starts with a measurement.

The trace above is the current drawn by two chain actuators closing a window. When the original controller failed, I kept the motors, designed a new PCB and [recorded what happened](https://github.com/Simplycissmus/windowmaster-s3-controller/blob/main/docs/calibration.md).

## Selected projects

| Project | What you can explore |
|---|---|
| [WindowMaster S3 Controller](https://github.com/Simplycissmus/windowmaster-s3-controller) | A 24 V window controller with KiCad sources, ESP-IDF firmware, MQTT and measured travel data. [See the repair](https://github.com/Simplycissmus/windowmaster-s3-controller/tree/main/hardware/photos) |
| [S3 Controllers](https://github.com/Simplycissmus/s3-controllers) | Four PC fan channels and a front-panel prototype on one ESP32-S3. [Follow the fan signal in your browser](https://simplycissmus.github.io/s3-controllers/#cooling/J_FAN1) |
| [Swiss knowledge retrieval](https://github.com/Simplycissmus/aeberhard-ai-rag-public) | A Claude Code plugin for exploring Swiss law, parliamentary records, statistics and research. Public plugin, invitation required for the service. |
| [Model railway control](https://github.com/Simplycissmus/RP2040_PCF8575_Eisenbahn_Steuerung) | My father kept his switches. I wrote the RP2040 firmware and a [working model of the control desk](https://simplycissmus.github.io/RP2040_PCF8575_Eisenbahn_Steuerung/). Try switching from D2 to D4. |

## Contributing to Meshtastic

Two fixes I contributed to [Meshtastic firmware](https://github.com/meshtastic/firmware) have been merged. Both deal with what happens when a radio is left on its own.

- [GPS startup on RP2040](https://github.com/meshtastic/firmware/pull/11630) keeps the watchdog fed while the radio waits for a response from the GPS module.
- [Failed assertions on RP2xx0](https://github.com/meshtastic/firmware/pull/11853) now leave a log entry and restart the device instead of leaving it stuck.

[How I work · aeberhard.ai](https://aeberhard.ai/#workflow)
