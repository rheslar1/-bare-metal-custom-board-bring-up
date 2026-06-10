# Bare-Metal Custom Board Bring-Up

Custom PCB bring-up path with low-level device drivers, board diagnostics, register checks, and a UART or USB CDC CLI for validation.

## Portfolio Purpose

This repository is an Embedded Systems project scaffold for the Rheslar portfolio. It is designed to become a hardware-backed project with build output, validation logs, and reviewable implementation evidence.

## Stack

- Custom PCB
- Bare metal C
- Device drivers
- UART CLI
- USB CDC
- Board diagnostics

## Quick Start

```bash
cmake -S . -B build
cmake --build build
./build/bare_metal_custom_board_bring_up
python -m unittest discover -s tests
```

## Implementation Slices

- Native starter executable that exposes the project identity, stack, and validation target.
- Architecture document with control boundaries, data flow, safety assumptions, and evidence plan.
- Unit smoke test that keeps source, docs, and CI files present as the repo grows.
- GitHub Actions workflow for configure, build, executable smoke run, and repository validation.

## Evidence Target

Schematic-to-firmware ownership, peripheral validation, practical debug tooling, and confidence with first-board uncertainty.

## Remote

Intended public repository: https://github.com/rheslar1/bare-metal-custom-board-bring-up
