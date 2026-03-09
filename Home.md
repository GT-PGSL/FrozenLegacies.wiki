# Frozen Legacies — Reference Wiki

**Investigating 50 years of change beneath the Ross Ice Shelf** using archival 60 MHz airborne radar from the 1974--75 SPRI/TUD/NSF Antarctic surveys.

This wiki documents the physics, calibration, and algorithms behind the **LYRA** (Layered-echo Yield from Radiometric Archives) pipeline — a fully algorithmic A-scope waveform extraction system that replaces manual digitization with reproducible, calibrated measurements from raw TIFF scans of oscilloscope film.

---

## Pages

| Page | Contents |
| ---- | -------- |
| **[[A-scope Physics]]** | What the film shows, radar system parameters, grid calibration, power and travel-time interpretation, CBD 0465 reference measurements |
| **[[LYRA Pipeline]]** | Five-phase processing overview, frame detection, calibration picks, grid calibration algorithms, echo extraction, validation |
| **[[Radar Equation and Reflectivity]]** | Geometric spreading (specular vs incoherent), full radar equation, worked example, attenuator determination, flight altitude |
| **[[Running LYRA]]** | Flight and single-TIFF workflows, command-line options, keyboard controls, output directory structure, troubleshooting |
| **[[Glossary and References]]** | Term definitions and key literature |

---

## Quick Start

```bash
# Process an entire flight (recommended):
python tools/LYRA/run_flight.py 126

# Or run individual phases on a single TIFF:
python tools/LYRA/detect_frames.py    Data/ascope/raw/125/40_0008400_0008424-reel_begin_end.tiff
python tools/LYRA/pick_calibration.py Data/ascope/raw/125/40_0008400_0008424-reel_begin_end.tiff
python tools/LYRA/calibrate.py        Data/ascope/raw/125/40_0008400_0008424-reel_begin_end.tiff
python tools/LYRA/echoes.py           Data/ascope/raw/125/40_0008400_0008424-reel_begin_end.tiff
```

---

## LYRA Pipeline at a Glance

```
Phase 1  detect_frames.py ──→  frame_index.csv
Phase 2  pick_calibration.py ──→  cal_picks.json
Phase 3  calibrate.py ──→  cal.csv
Phase 4  echoes.py ──→  echoes.csv + diagnostic figures
Phase 5  validate_flight.py ──→  validation figure + crossover analysis
```

All values validated against Neal 1977 Fig 1.3a (CBD 0465, F125).

### Current Validation Status

| Flight | TIFFs | Frames | Status |
| ------ | ----- | ------ | ------ |
| F125 | 5 | 258 (203 good) | Phase 5 validated |
| F126 | 25 | 300 (113 good, 37.7% yield) | Phase 5 complete |
| F127 | 32 | ~570 CBDs expected | Queued |
| F128 | 82 | ~1126 frames | Phase 1 complete |
| F141 | 1 | 12 | Phase 3 validated |

**Compatible with macOS and Windows.** All console output uses cp1252-safe ASCII characters.

> A collaboration between **Georgia Tech**, **Stanford University**, and **Colorado School of Mines**.
