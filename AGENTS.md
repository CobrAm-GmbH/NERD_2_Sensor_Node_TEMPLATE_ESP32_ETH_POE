# AGENTS.md — N.E.R.D. 2 Sensor Node Template ESP32 Ethernet/PoE

## Project overview

This repository contains the reusable ESP32-S3 Ethernet
Sensor Node template for the N.E.R.D. 2 system.

Developed by CobrAm GmbH / BlueGold Watermakers.

Development environment:
- ESP32-S3
- ESP-IDF 5.5.4
- W5500 SPI Ethernet
- HTTP communication over Ethernet

## Development status

This is an experimental development template.

It is not a completed sensor acquisition firmware
and must not be described as production-ready.

The current sensor implementation is a dummy module.

Do not invent or implement sensor functionality
unless explicitly requested.

## Purpose

This project serves as a starting point for creating
new N.E.R.D. 2 Ethernet sensor nodes.

Preserve its modular architecture and reusable structure.

Project files:
- main/sensor_template.c
- main/sensor_config.h
- main/sensors/sensor_dummy.c
- main/sensors/sensor_dummy.h

## Network configuration

Default template IP: 192.168.0.81
Default template MAC: 02:23:45:67:89:81

IMPORTANT:
These addresses conflict with the production Sensor Node.

Never connect this template and the production Sensor Node
to the same network with identical addresses.

Before deploying a new node, assign a unique IP and MAC.

Preserve existing W5500 GPIO assignments and Ethernet
initialization unless explicitly requested.

## Hardware compatibility

Do not change:
- SPI pin assignments
- Ethernet configuration
- ESP32-S3 target
- HTTP API behavior
- Existing JSON formats
- Sensor update timing

without explicit authorization.

Do not assume PoE capability is implemented in firmware.
PoE power delivery depends on the hardware.

## Development workflow

Before modifications:
1. Inspect relevant source files.
2. Explain the intended changes.
3. Identify affected components and interfaces.
4. Preserve compatibility with N.E.R.D. 2.
5. Apply minimal and reversible changes.

After modifications:
1. Review the Git diff.
2. Build with ESP-IDF 5.5.4.
3. Report build results and warnings.
4. Verify network/API compatibility.
5. Require hardware testing before release.

Do not flash devices without explicit user authorization.

## Git and documentation

- Preserve the original imported baseline.
- Use clear and descriptive commits.
- Do not rewrite repository history.
- Do not publish without explicit approval.
- Do not archive or delete other repositories automatically.
- Keep documentation consistent with verified behavior.

The repository is initially PRIVATE.
