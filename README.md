# Nikon 1 J1 — Firmware Reverse Engineering & Ghidra 12.2 Decompilation

Complete Nikon 1 container decryption (`0x20` plaintext spaces + 3-table XOR with 512-entry `T3`), module + package CRC-16 (`0x1021`) verification, bit-for-bit repacking, and **Ghidra 12.2 C decompilation (12275 functions)** for the **Nikon 1 J1** (`J1_0140.bin`) — powered by **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** (`open-camera-firmware.mjs`).

## Highlights

- **Support Status**: **CFW-FULL** — bit-for-bit verified `unpack` / `repack` with module + package CRC-16 regeneration
- **Processor**: `ARM:LE:32:v7`
- **Firmware Tested**: `J1_0140.bin` (13.09 MB)
- **SHA-256**: `ec9720657ae05313fea5adc887cd7f2de4376ee1e7813f8d239eb3dbf357d009`
- **Modules**: `ax75014004.bin`, `bx75014000.bin`
- **Ghidra 12.2 Decompilation**: **12275 functions** exported (`decompiled/ax75014004.c.gz`).

## Quick Usage

```bash
node open-camera-firmware.mjs info J1_0140.bin
node open-camera-firmware.mjs unpack J1_0140.bin unpacked/
node open-camera-firmware.mjs --brand nikon repack unpacked/ J1_0140_custom.bin
```
