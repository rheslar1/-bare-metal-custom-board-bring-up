# Bare-Metal Custom Board Bring-Up Design Package

## Purpose

Custom PCB bring-up path with low-level device drivers, board diagnostics, register checks, and a UART or USB CDC CLI for validation.

This package defines the project as an implementation-ready embedded system. It covers system architecture, requirements, interface boundaries, runtime design, validation evidence, and phased delivery.

## Project Profile

| Field | Value |
| --- | --- |
| Repository | `rheslar1/bare-metal-custom-board-bring-up` |
| Primary stack | C++17, C++ Design Patterns, SOLID, Custom PCB, Bare metal C, Device drivers, UART CLI, USB CDC, Board diagnostics |
| Review proof point | Schematic-to-firmware ownership, peripheral validation, practical debug tooling, and confidence with first-board uncertainty. |

## Artifacts

- [System Design](system-design.md)
- [Requirements](requirements.md)
- [Interface Control](interface-control.md)
- [Runtime Design](runtime-design.md)
- [Validation Plan](validation-plan.md)
- [Implementation Roadmap](implementation-roadmap.md)
- [Draw.io UML](diagrams/system-design.drawio)
- [PNG UML](diagrams/system-design.png)
