# Running LYRA

> Flight and single-TIFF workflows, command-line options, keyboard controls, output structure, frame exclusion criteria, and troubleshooting.

---

## Flight Workflow (Recommended)

The `run_flight.py` orchestrator runs all five phases for an entire flight, with interactive pauses for picks and quality review:

```bash
# Process an entire flight end-to-end:
python tools/LYRA/run_flight.py 126

# Use ASTRA CBDs instead of OCR:
python tools/LYRA/run_flight.py 127 --method manual

# Resume from a specific phase (skip Phases 1 + 2):
python tools/LYRA/run_flight.py 126 --resume-from 3

# Skip the Phase 2 pause (picks already done):
python tools/LYRA/run_flight.py 126 --skip-picks
```

**What the orchestrator does:**

1. **Phase 1** - Runs `detect_frames.py` on all TIFFs --> prints a CBD table --> pauses for review
2. **Phase 2** - Launches `pick_calibration.py --flight {FLT}` for interactive picks (Q = next TIFF, Esc = quit)
3. **Phase 3** - Runs `calibrate.py` on all TIFFs --> prints quality table with **GOOD** / **CHECK** flags (CHECK = `x_spacing` deviation > 15 px from flight median) --> offers to fix CHECK TIFFs interactively
4. **Phase 4** - Runs `echoes.py` on all TIFFs (echo extraction with per-frame gain correction)
5. **Phase 5** - Runs `validate_flight.py` (multi-dataset validation + crossover analysis) --> prints flight summary

---

## Single-TIFF Workflow

For processing individual TIFFs (debugging, re-processing, or testing):

```bash
# Phase 1: detect frames and assign CBDs
python tools/LYRA/detect_frames.py Data/ascope/raw/125/40_0008400_0008424-reel_begin_end.tiff

# Phase 2: interactive calibration picks
python tools/LYRA/pick_calibration.py Data/ascope/raw/125/40_0008400_0008424-reel_begin_end.tiff

# Phase 3: per-frame grid calibration
python tools/LYRA/calibrate.py Data/ascope/raw/125/40_0008400_0008424-reel_begin_end.tiff

# Phase 4: echo extraction
python tools/LYRA/echoes.py Data/ascope/raw/125/40_0008400_0008424-reel_begin_end.tiff
```

---

## Phase 1 Options

| Option | Description |
| ------ | ----------- |
| `--method segment` | Structural 7-segment OCR (default) |
| `--method ml` | RandomForest classifier (87.2% accuracy, higher anchor rate than segment) |
| `--method ensemble` | Runs both segment + ML; picks method with more sequential anchors per TIFF |
| `--method ncc` | NCC template matching (older, 79% accuracy) |
| `--method manual` | Read CBDs from ASTRA picks CSV |
| `--override 3:434 10:444` | Set anchor CBDs at specific frames; sequential propagation fills between. Auto-selects `--method manual` when ASTRA data exists. |
| `--cbd-start 432` | Bypass OCR entirely; assign 432, 433, 434, ... |

---

## Phase 2 Keyboard Controls

| Key | Action |
| --- | ------ |
| **M** | Pick main bang position (*t* = 0) |
| **R** | Pick reference line (known dB level) |
| **X** | Pick x-grid line (major graticule) |
| **Y** | Pick y-grid line (major graticule) |
| **N** | Next frame (within current TIFF) |
| **Q** | Save and quit (single mode) / save and advance to next TIFF (flight mode) |
| **Esc** | Quit entirely (flight mode only) |

> Every TIFF needs **M + R + X** picks on at least one frame.

---

## Phase 4 Review Mode

After running Phase 4, use review mode to interactively correct false-negative echo detections:

```bash
# Review bad-status frames (no_bed, weak_bed, no_surface):
python tools/LYRA/echoes.py 126/2525 --review

# Filter to specific status:
python tools/LYRA/echoes.py 126/2525 --review --status no_bed

# Show all frames including good:
python tools/LYRA/echoes.py 126/2525 --review --all
```

**Keys:** `S` = surface mode, `B` = bed mode, click CRT image = set position, `D` = delete override, `N`/`P` = next/prev, `Q` = save and quit.

On quit, normal extraction re-runs to apply overrides and update `echoes.csv` and diagnostic PNGs. Overrides are saved to `F{FLT}_echo_overrides.json` and persist across sessions.

See [[LYRA Pipeline#review-mode-and-manual-overrides]] for full details.

---

## Phase 5 Options

```bash
# Standard validation (computes alignment + enriches echoes with lat/lon + generates figure):
python tools/LYRA/validate_flight.py 125

# Force recomputation of CBD-to-nav alignment:
python tools/LYRA/validate_flight.py 125 --recompute-alignment

# Generate standalone RIGGS station map (no flight number needed):
python tools/LYRA/validate_flight.py --riggs-map
```

Phase 5 automatically computes the CBD-to-nav alignment (cached in `F{FLT}_alignment.json`), adds `lat`/`lon` columns to the echoes CSV, and generates the validation figure. See [[LYRA Pipeline#phase-5-geographic-positioning--validation]] for the alignment algorithm details.

---

## Output Directory Structure

All outputs are written to `tools/LYRA/output/F{FLT}/`:

```
F125/
├── phase1/
│   ├── F125_frame_index.csv          # Frame boundaries + CBDs
│   ├── F125_cal_picks.json           # User guide picks
│   ├── F125_*_contact.png            # Contact sheet overview
│   └── ocr_diag/                     # OCR diagnostic figures (per-TIFF)
├── phase3/
│   ├── F125_cal.csv                  # Per-frame calibration
│   ├── F125_cal_review.json          # Quality flags (CHECK TIFFs)
│   └── F125_CBD*_cal.png             # Calibration diagnostic figures
├── phase4/
│   ├── F125_echoes.csv               # Echo results (with lat/lon after Phase 5)
│   ├── F125_echo_review.json         # Per-status frame lists for review
│   ├── F125_echo_overrides.json      # Manual override picks (if any)
│   └── F125_*_echoes.png             # Two-panel diagnostic figures
└── validation/
    ├── F125_alignment.json           # CBD-to-nav alignment result
    ├── F125_validation.png           # Two-row validation figure
    └── F125_validation.json          # Comparison statistics
```

---

## Frame Exclusion Criteria

Some frames cannot be reliably calibrated. Record in `F{FLT}_cal_picks.json` with `"exclude": true` and `"exclude_reason"`:

| Criterion | How to identify |
| --------- | --------------- |
| **Reel-begin artifact** | First frame of a TIFF; P<sub>MB</sub> >> -46 dB (e.g., -5 to -8 dB). Film leader before CRT settles. Exclude if P<sub>MB</sub> > -25 dB. |
| **Tilted graticule** | Graticule lines not parallel in the frame; no reliable grid reference |
| **CRT window shift** | ~39 px systematic offset in the sub-baseline band; Priority B finds wrong x-grid phase |
| **Faint/missing trace** | *P*<sub>MB</sub> far below the cluster median (-46 dB); main bang undetectable |
| **Mid-reel splice** | 2 partial frames detected mid-TIFF; post-splice frames may have MB at noise floor |

---

## Troubleshooting

| Problem | Solution |
| ------- | -------- |
| **Fixes have no effect** | Stale `.pyc` files. Run: `find . -path "*/__pycache__/lyra*" -delete` |
| **Phase 3 blocks with "no ref pick"** | Run `pick_calibration.py`, press **R** on any frame, **Q** to save, then re-run `calibrate.py` |
| **OCR gives wrong CBDs on F125 77xx TIFFs** | 3-digit CBDs cause the hundreds digit to be dropped. Use `--cbd-start N` or `--method manual` |
| **Non-canonical TIFF filenames** | LYRA's `ensure_canonical_name()` auto-renames using `*_rename_log*.txt` in the same directory |
| **UnicodeEncodeError on Windows** | Fixed in v2025-03-05. All LYRA scripts now use ASCII-only console output (cp1252-safe). If running an older version, pull the latest code. |

---

*Next: [[Glossary and References]]*
