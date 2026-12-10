# Nordic nPM1300-CAAA (WLCSP-35) reference layout 1.1

Copied from Nordic's download (nPM1300-CAAA Reference Layout 1_1) for the U2 land pattern.

Read from config1 Gerbers (2026-12-08):
- Ball grid 0.419 mm (columns) x 0.44 mm (rows), 7 x 5, matches PS v1.3 Table 37.
- Copper pads: round 0.211 mm (GTL aperture 0.0083 in).
- Solder mask openings: round 0.363 mm (GTS 0.0143 in), i.e. non-solder-mask-defined, 0.076 mm clearance.
- Paste: round 0.211 mm, 1:1 with copper (GTP).
- Vias in pads: 0.15 mm laser microvias L1-L2 (TX3 drill file) on about 12 interior balls.
  A 0.211 mm pad cannot hold a JLC mechanical via (pad too small for the annular ring), so the
  cattraxV2 fan-out has to avoid via-in-pad on these or use JLC's HDI option if available.
  Decided 2026-12-09: cattraxV2 uses 0.25 mm pads (mask 0.35, paste 0.23) with JLC filled via-in-pad
  (0.15/0.25) on the inner balls that need it, and an ENIG finish.

Kept (2026-12-08): configuration 1 only (both bucks used, as on cattraxV2) — schematic and PCB PDFs,
BOM (L1/L2 = Samsung CIGT201610EH2R2MNE), the top copper / mask / paste Gerbers, the L1-L2 microvia
drill file (TX3) and pick-and-place. The full download (Altium files, configurations 2-4) is not kept here.
