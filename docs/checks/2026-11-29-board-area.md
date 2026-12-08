# Board area check, 17 × 20 mm (2026-11-29)

Part list from the schematic (117 parts before the changes below, 110 after). Areas are summed courtyards:
"KiCad" = KiCad's default courtyards, "tight" = body + ~0.2 mm (what JLC can place). Antenna and
buck-inductor sizes were assumed (parts not chosen at the time).

| Section | KiCad (mm²) | Tight (mm²) |
|---|---|---|
| MCU + 2.4 GHz match + crystals + antenna | 98 | 72 |
| LoRa (SX1262, PE4259, match) | 87 | 60 |
| Power (nPM1300 QFN, inductors, caps) | 85 | 58 |
| GNSS (MIA-M10Q, TPS62840, antenna) | 52 | 43 |
| Accelerometer | 11 | 9 |
| **Top total** | **334** | **241** |
| Dock (2 TMUX1101, 3 TPD1E10B06, 4 targets, divider) | 84 | 68 |
| Test points (10) | 23 | 14 |
| **Bottom total** | **106** | **83** |

Room: top ≈ 320 mm² after edge clearance; bottom = the two 4.5 mm side strips, ≈ 166 mm², ≈ 127 mm²
after the antenna and 2.4 GHz-match ground areas. As drawn, the top is ≈ 76 % full (tight areas):
too dense once routing and RF spacing are added.

Changes that bring both sides to ≈ 68–70 % (tight areas):
1. nPM1300 in WLCSP (CAAA): −20 mm² on top. Done.
2. Accelerometer and the GNSS buck (TPS62840, L401, caps) to the bottom side strips: −17 mm² on top. (Layout.)
3. Test points 10 → 4 (SWDIO, SWDCLK, 1V8, GND), 1.0 mm round pads (`TestPoint_Pad_D1.0mm`). Done.
   - nRESET: SWD can reset/recover the nRF54L. SWO: logs go over the dock UART.
   - GNSS TXD/RXD: unused (host link is I2C; IM R05 Table 1 "leave open"); u-center via an nRF bridge.
   - SAFEBOOT_N: now on nRF P2.01 (pin 12, plain GPIO per DS v0.8 Table 73), so firmware can force it.
   - SHPHLD: internal 50 kΩ pull-up (PS v1.3 §7.4), VBUS exits ship mode; re-add if magnet wake is chosen.
4. 2.4 GHz antenna Johanson 2450AT42E010B001E (DS rev 6.0). Done.
   - 5.0 × 2.0 × 1.5 mm, larger than assumed above (+4 mm²), but no ground clearance on either side.
   - Needs 1.1–2.5 mm of dielectric to its ground: simulated efficiency 1 % at 0.12 mm, 9.3 % at 0.7 mm,
     38 % at 1.5 mm. With L2 0.1 mm under L1 it would not work, so cut L2–L5 under it and use L6
     (≈ 1.4 mm below) as its ground; keep L6 solid there (no bottom parts under it).
   - Pins 3 & 4 (GND end) face free space, i.e. the board edge. Not mirror-symmetric: do not flip.
   - Eval-board match is a single 1.5 nH series; our pi (C214/L205/C215) covers it.
   - Check JLC/LCSC stock.

Still no spare area: keep 17 × 22 as the fallback.

Redone 2026-12-08 after the working tree was found back at f3ef330 (the 11-29 edits had not been committed).
