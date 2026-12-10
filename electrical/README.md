# electrical

Brief: `docs/electrical.md`. Shared numbers: `docs/interface.md`.

| Folder | What |
|---|---|
| `board/` | Main board KiCad project (6-layer, 17 × 22 mm, JLC06161H-3313), placement in progress. `connections_nrf54l10.csv` is the draft pin/net table. Release outputs go in `board/fab/<rev>/` (Gerber, BOM, CPL). |
| `flex/` | `flex_strip.py` → `flex_strip.dxf`/`.png` (layers EDGE, TOP_CU, BOT_CU, HOLES, BOARD, PARTS; 1 unit = 1 mm). Jointly owned with mechanical. **Not yet updated** for the 2026-11-12 interface changes (223 mm strip, pod section, Hall sensor, tail holes). |
| `dock/` | Charging + UART dock: VBUS, GND, TX, RX at 1.8 V via a CH343P USB-UART. Notes in `dock/README.md`; SWD is no longer on the dock (internal test pads). |
| `kicad_lib2/` | Submodule `wdawson61/kicad_lib2`. Run `git submodule update --init` after cloning. |
