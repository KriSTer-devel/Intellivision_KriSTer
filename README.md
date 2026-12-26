# Intellivision for KriSTer (AMD Kria KV260)

KV260 port of **Intellivision** (`intellivision`) built on the [`KriSTer-devel`](https://github.com/KriSTer-devel) FPGA framework.

## Verification Status

- **Category:** Console
- **Status:** **PORTED + XSIM ELAB/RUN + VERILATOR SV-LINT PASS (pending morning Vivado .bit.bin & KV260 HDMI test)**
- **Port Notes:** Ported from MiSTer-devel/Intv_MiSTer; fixed ADC_BUS inout.
- **Live HDMI Test:** Pending morning KV260 hardware validation with real game ROMs *(no ROMs or BIOS files are included in this repository)*

## Upstream Attribution

- **Upstream MiSTer Core:** [https://github.com/MiSTer-devel/Intv_MiSTer](https://github.com/MiSTer-devel/Intv_MiSTer)
- **Upstream Commit:** `808bbcb4acf3`

## Repository Layout

- `rtl/` — KV260-ported HDL sources (`pll.sv`, `emu_patched.sv`, `kv260_core_emu_adapter.sv`, and Vivado-patched upstream RTL)
- `kv260/` — Portable Vivado 2024.1 build Tcl (`build_intellivision_kv260.tcl`), drop-in core manifest (`intellivision.kvcore`), and `manifest.json`

## Building

```bash
git clone https://github.com/KriSTer-devel/Template_KriSTer.git
git clone https://github.com/KriSTer-devel/Intellivision_KriSTer.git
git clone https://github.com/MiSTer-devel/Intv_MiSTer.git Intellivision_KriSTer/upstream && git -C Intellivision_KriSTer/upstream checkout 808bbcb4acf3
export KRISTER_TEMPLATE_DIR="$(pwd)/Template_KriSTer"
export UPSTREAM_CORE_DIR="$(pwd)/Intellivision_KriSTer/upstream"
vivado -mode batch -stack 2000 -source Intellivision_KriSTer/kv260/build_intellivision_kv260.tcl -tclargs --jobs 4
```

## License & Media Policy

This repository contains **source code only**. Zero copyrighted ROMs, BIOSes, bitstreams, or screenshots are distributed here.
