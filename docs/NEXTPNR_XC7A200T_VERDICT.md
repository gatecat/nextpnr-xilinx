# nextpnr-xilinx xc7a200t (Artix-7 200T) Support Verdict

**Target device:** xc7a200tfbg484-2 (Artix-7 200T) on ALINX AX7203  
**M3 milestone:** #4 VIVADO_FREE_PATH_OPERATIONAL / BOARD_SIDE_BLOCKED  
**Verdict:** PARTIAL  

## Summary

nextpnr-xilinx does **not** explicitly support xc7a200t. The xc7 flow is database-driven: a per-device BBA binary chip database (`--chipdb`) is generated with `xilinx/python/bbaexport.py --device <part>` from the Project X-Ray (prjxray) database, then passed to nextpnr at runtime. nextpnr-xilinx ships no prebuilt xc7a200t BBA database, no xc7a200t example, and does not list xc7a200t in its supported devices. The only concretely exampled xc7 device is `xc7a35tcsg324-1` (Arty A7-35, `xilinx/examples/arty-a35`).

However, the hard dependency — prjxray — **does** ship an xc7a200t tile database including the exact target package `xc7a200tfbg484-2` (`part.json`, `part.yaml`, `package_pins.csv`) plus the shared `artix7/xc7a200t/` tile grid (`tilegrid.json`, `tileconn.json`, `node_wires.json`). And `bbaexport.py` is device-agnostic (no part allow-list), so a xc7a200t BBA database can in principle be generated from prjxray-db and fed to nextpnr-xilinx — but this path is untested for xc7a200t.

## Evidence gathered (open source)

| Question | Finding | Source |
|---|---|---|
| Upstream repo | gatecat/nextpnr-xilinx (archived openXC7/nextpnr-xilinx; dev continues at openXC7/nextpnr) | github.com/gatecat/nextpnr-xilinx |
| xc7a200t explicitly in nextpnr-xilinx source? | No hits (0) for `xc7a200t` in nextpnr-xilinx source; only `fpga_interchange/examples/devices/xc7a200t/` (a *different* interchange-format lib, part xc7a200tsbg484-1) | cloned gatecat/nextpnr-xilinx |
| nextpnr-xilinx device mechanism | `--chipdb` BBA binary at runtime; generated per-device via `bbaexport.py --device <part>`; no part allow-list | xilinx/main.cc, xilinx/python/bbaexport.py |
| Shipped xc7 example/device | xc7a35tcsg324-1 (Arty A7-35) only | xilinx/examples/arty-a35, README.md |
| fasm/prjxray dependency | YES — xc7 bitstream uses fasm2frames + xc7frames2bit + prjxray tile DB | README.md, xilinx/fasm.cc |
| prjxray xc7a200t tile DB | YES — `artix7/xc7a200t/` + exact part `artix7/xc7a200tfbg484-2/` | f4pga/prjxray-db (cloned, verified locally) |
| Local toolchain | yosys present; nextpnr-xilinx, fasm2frames, xc7frames2bit, bbaexport all MISSING; no apt on macOS | `command -v` |

## Verdict rationale

- **xc7a200t_found = false** — nextpnr-xilinx does not ship or list xc7a200t as a supported device.
- **tile_database_available = true** — prjxray-db has xc7a200t including xc7a200tfbg484-2 (the exact target).
- **prjxray_dependency = true** — nextpnr-xilinx xc7 flow requires prjxray (fasm2frames/xc7frames2bit/tile DB).
- **smoke_test_result = not_runnable** — no nextpnr-xilinx/prjxray tooling installed locally; building from source is non-minimal and was not attempted.
- **verdict = PARTIAL** — the prerequisites to support xc7a200t exist (prjxray DB for the exact part, device-agnostic bbaexport), but nextpnr-xilinx itself does not explicitly ship/verify xc7a200t support. Not SUPPORTED (no BBA db/example/listing), not UNSUPPORTED (building blocks are present and untested rather than absent).

## Recommendation

Do **not** mark the xc7a200t Vivado-free PnR path as operational yet. Next step for M3 #4:
1. Generate a xc7a200tfbg484-2 BBA database: `bbaexport.py --device xc7a200tfbg484-2 --bba xilinx/xc7a200t.bba` (requires built prjxray + nextpnr-xilinx-meta submodules).
2. Build nextpnr-xilinx (`cmake -DARCH=xilinx && make`) and run a minimal place/route smoke test against that database.
3. If the smoke test passes, treat xc7a200t as SUPPORTED for LUT/FF/BRAM/IO designs; DSP48E1/BRAM hard-macro placement still needs verification (nextpnr-xilinx DSP48E1 support exists but is untested on 200T).
4. Until then, keep Vivado as the required bitstream path for xc7a200t (board programming via openFPGALoader/FT232H on AX7203 does not require Vivado).
