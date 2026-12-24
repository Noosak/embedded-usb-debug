---
name: embedded-usb-debug
description: "Engineering playbook for USB 2.0/TinyUSB/WinUSB/MS OS 2.0 descriptors, Bulk ZLP & stall recovery, ARM SWD/JTAG (ADI DP/AP, CMSIS-DAP v2, ST-Link, OpenOCD/GDB RSP), and binary wire/USBPcap/logic-trace debugging. Use when implementing or debugging USB device/host stacks, WinUSB binding, debug probes, SWD/JTAG transactions, or binary protocol captures."
---

# Embedded USB, SWD/JTAG & Debug Probe Engineering Guide

## 1. USB 2.0, TinyUSB & Windows WinUSB (`MI_00` / WCID)

### Enumeration & Windows zero-driver binding
- **Composite descriptors (`IAD` + `MI_xx`)**: Every multi-interface USB device (e.g., CMSIS-DAP v2 + CDC-ACM) must declare accurate `bNumInterfaces`, Interface Association Descriptors (IADs) for CDC, and consistent `bInterfaceNumber` across descriptors and MS OS 2.0 subset headers.
- **MS OS 2.0 / WCID auto-binding**:
  - Set `bcdUSB >= 0x0201` (or `0x0210` with BOS descriptor).
  - Provide the MS OS 2.0 Platform Capability Descriptor (`CompatibleID = "WINUSB"` + `DeviceInterfaceGUIDs` registry property) scoped to the exact vendor interface (`MI_00`).
  - Changing descriptors on Windows without bumping `bcdDevice` or clearing cached registry entries often leaves Windows serving stale bindings.
- **Never assume kernel signing**: Prefer WinUSB auto-binding or driverless network transports for normal workflows; keep any unsigned kernel driver path isolated and opt-in.

### Bulk endpoint & transfer pitfalls
- **Dual-speed FS (`64 B`) / HS (`512 B`) `wMaxPacketSize` decoupling**:
  - Never hardcode `64 B` packet slices or clamp transfer strides around Full-Speed assumptions when Full-Speed and High-Speed descriptors coexist.
  - Derive slice framing dynamically from runtime `wMaxPacketSize` (`ep_mps`), and ensure RX staging capacities satisfy `ceil(max_frame_len / ep_mps) * ep_mps <= buf_cap` across every supported USB speed.
  - Protect shared endpoint transfer and buffer state atomically across USB ISR and worker tasks.
- **ZLP (Zero-Length Packet) rule**: Whenever a variable-length Bulk transfer payload is an exact non-zero multiple of `wMaxPacketSize` (64 B on Full-Speed, 512 B on High-Speed), either send an explicit ZLP or frame messages with an explicit length header so the receiver does not hang waiting for short-packet termination.
- **STALL & disconnect recovery**: Treat `PIPE_STALL`, `NO_DEVICE`, and short transfers as normal runtime faults — clear halt (`CLEAR_FEATURE(ENDPOINT_HALT)`), reset parser/slot state cleanly, and return recoverable errors rather than hanging or panicking.
- **High-throughput batching**: Minimize USB round-trip latency by pipelining multiple IN/OUT transfers asynchronously (overlapped/async bulk submissions) and coalescing small protocol commands into larger USB packets.

## 2. ARM SWD / JTAG & Debug Probe Protocols

### ARM ADI v5 / v6 Physical & Debug Port Rules (Anchor to `ARM IHI 0031` / `IHI 0074` — Never Conflate Variants)
- **Electrical & shared-pad symmetry (`IHI 0031 §B4.1.2`)**:
  - Enable an active pull-up (`10 kΩ–100 kΩ` or internal pad pull-up) on bidirectional `SWDIO` so `Hi-Z` turnaround (`TRN`) windows cannot float or false-trigger under RF/switching noise.
  - Keep `SWCLK` pull-disabled (or matched to idle polarity) and match `SWCLK` source impedance (`R_s`) to unterminated wire `Z_0` (`~100 Ω`) rather than maximum pad drive to prevent reflection double-clocking.
  - When multiple debug/trace protocols time-share physical pads, restore every mutated pad attribute (drive strength, pull-up/down, output-enable, pin-mux) symmetrically when disconnecting or switching to another protocol on the shared pins.
- **Line reset, turnaround & parity**: Issue `>= 50` high clocks (`SWDIO = 1`), switch sequence (`0xE79E` LSB-first for SWDv1, or Dormant Selection Alert for SWDv2), trailing reset/idle clocks, then read `DPIDR`; enforce exact `TRN` cycles, odd parity, and trailing idle clocks.
- **ACK & transport-specific sticky error clearing (`SW-DP` vs. `JTAG-DP` differ in silicon)**:
  - On `WAIT` (`0b010`): retry up to a bounded budget (with `ORUNDETECT` awareness); never spin unboundedly.
  - **SW-DP (`IHI 0031 §B2.2.1`)**: `STICKYERR`, `STICKYCMP`, `STICKYORUN`, and `WDATAERR` in `DP.CTRL/STAT` are read-only; clear them exclusively by writing `STKERRCLR | STKCMPCLR | ORUNERRCLR | WDERRCLR` (`0x1E`) to **`DP.ABORT`**.
  - **JTAG-DP (`IHI 0031 §B2.2.2`)**: `JTAG-DP ABORT` (`IR = 0b1000`) implements **only bit 0 (`DAPABORT`)** (`bits [31:1]` are `SBZ/RAZ` and do **not** clear sticky flags); clear `STICKYERR` (`0x20`), `STICKYCMP` (`0x10`), and `STICKYORUN` (`0x02`) by writing `1`s (**W1C**, `0x32`) directly to **`DP.CTRL/STAT`** during JTAG bring-up and fault recovery.
- **AP read pipelining**: The first AP read returns dummy/previous data; flush the final word via `DP.RDBUFF` and respect `APBANKSEL` and `TAR` auto-increment wrap boundaries (`1 KB` architectural minimum).

### CMSIS-DAP v2 / ST-Link / OpenOCD / GDB RSP
- Keep probe protocol parsing/dispatch strictly decoupled from the underlying USB/network transport layer.
- For high memory throughput: coalesce contiguous `MEM-AP` `DRW` reads/writes into `DAP_TransferBlock` / burst operations, respect `TAR` 1 KB auto-increment wrap boundaries, and pipeline requests in flight to hide USB/Wi-Fi RTT.
- Respect compliance boundaries: implement only documented/standard probe protocols; never spoof proprietary anti-clone authentication.

## 3. Binary Capture & Forensics (Wireshark/USBPcap/sigrok + optional `rea-re`)

- When debugging live wire mismatches, inspect saved `.pcap` / `.pcapng` / USBPcap or logic-analyzer captures via native `tshark` / `sigrok-cli` (or `rea` MCP tools `inspect_pcap_capture`, `inspect_packet_capture`, `decode_signal_recording` when the demand-paged `rea-re` plugin is enabled) rather than guessing byte offsets.
- Always state exact byte offsets, endianness, packet timestamps, and observed vs expected frames when diagnosing stalls or CRC/framing errors.

## Boundary & Stop Conditions

- **Out of boundary**: Covers documented standard USB/WinUSB/ADIv5/v6/CMSIS-DAP/OpenOCD protocols only; proprietary anti-clone auth, undocumented vendor 1-wire debug protocols, and analog SI measurements are out of scope.
- **Forbidden wrong defaults**: Never conflate SW-DP (`DP.ABORT` `0x1E`) with JTAG-DP (`DP.CTRL/STAT` W1C `0x32`), hardcode `64 B` FS slices on HS endpoints, invent undocumented vendor register bits, or bypass vendor security/auth.
- **Fail-closed stop**: Emit `[BLOCKED_SPEC_UNANCHORED]` when official protocol spec/TRM/capture is missing, `[BLOCKED_MISSING_PREREQ]` when probe/analyzer capture is absent, and `[OUT_OF_BOUNDARY]` for proprietary anti-clone requests.
