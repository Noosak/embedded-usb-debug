# Embedded USB, SWD & JTAG Debug Plugin

Lightweight forward-engineering plugin for USB 2.0/TinyUSB/WinUSB/MS OS 2.0, Bulk ZLP and stall recovery, ARM ADIv5/v6 SWD/JTAG, CMSIS-DAP v2, and OpenOCD/GDB RSP.

## Bundled Components

- `skills/embedded-usb-debug`: Standard protocol and debug-probe pitfall card (zero heavy MCP or WSL binding; optionally pairs with demand-paged `rea-re` for `.pcap` / sigrok captures).

## Verification

```sh
python -B scripts/verify_plugin.py --install-hooks
python -B scripts/verify_plugin.py
```
