# LYRA Pipeline

> Five-phase processing pipeline: frame detection, calibration picks, grid calibration, echo extraction, and validation.

---

## Pipeline Overview

For a full flight, use `run_flight.py` (see [[Running LYRA]]).

```
Phase 1  detect_frames.py        raw TIFF ──→ frame_index.csv
Phase 2  pick_calibration.py     TIFF + index ──→ cal_picks.json
Phase 3  calibrate.py            TIFF + index + picks ──→ cal.csv
Phase 4  echoes.py               TIFF + cal.csv ──→ echoes.csv + figures
Phase 5  validate_flight.py      echoes.csv ──→ alignment + lat/lon + validation figure
```

<img width="1376" height="300" alt="diagram_2" src="https://github.com/user-attachments/assets/3ed5721f-d3d3-4d5d-a75e-6f39ded008f7" />



---

## Phase 1: Frame Detection + CBD Assignment

**Script:** `detect_frames.py`

### Frame Detection

`detect_frames()` in `lyra.py`:

1. Compute column-mean brightness across the full TIFF; normalize to [0, 1]
2. Threshold at 0.90 to find bright inter-frame borders
3. Identify gaps (runs of bright columns) wider than `min_gap_px`
4. **Bimodal gap filter:** sort gaps by width (descending), find the largest relative drop (> 50%) between adjacent gap widths, discard all gaps below the cutoff. This separates true inter-frame separators (e.g., ~1025 px) from false intra-frame gaps (e.g., ~92 px from film blemishes). Required for F141.
5. Keep the widest N<sub>frames</sub> - 1 gaps

### CBD Assignment

The `--method` flag controls how CBD numbers are read:

| Method | Description |
| ------ | ----------- |
| `segment` (default) | Structural 7-segment OCR reads the 7-digit label printed on each frame |
| `ml` | RandomForest classifier (24 features/digit, 87.2% accuracy, higher anchor rate than segment) |
| `ensemble` | Runs both segment + ML through sequential constraint; picks method with more anchors per TIFF |
| `ncc` | NCC template matching (older method, 79% raw accuracy) |
| `manual` | Reads CBDs from ASTRA picks CSV (human-verified ground truth) |
| `--override FR:CBD` | Set anchor CBDs at specific frames; sequential propagation fills between anchors |
| `--cbd-start N` | Bypass all OCR; assign N, N+1, N+2, ... |

After raw OCR, `apply_sequential_constraint()` enforces monotonic CBD ordering and corrects isolated misreads. When ML confidence scores are available, anchors below 0.3 confidence are excluded and agreement scores are weighted accordingly.

TIFF filenames contain **reel positions** (e.g., `47_0004850_0004874`), not CBD numbers. The CBD-to-reel mapping is flight-specific and sometimes non-monotonic.

---

## Phase 2: Interactive Calibration Picks

**Script:** `pick_calibration.py`

Before Phase 3, the user provides guide clicks on a few frames to anchor the calibration. Every TIFF needs **M + R + X** picks on at least one frame.

| Key | Pick type | Purpose |
| --- | --------- | ------- |
| **M** | Main bang | *x*-position of *t* = 0 (first minimum of transmitted pulse) |
| **R** | Reference | *y*-position of a known dB line (establishes *y*<sub>ref</sub> for the TIFF) |
| **X** | X-grid | *x*-position of one or more major graticule lines |
| **Y** | Y-grid | *y*-position of major graticule lines (confirms dB spacing) |

### How Picks Propagate

Picks from one frame propagate to other frames in the same TIFF:

- **MB position** --> `tiff_mb_estimate` (median of guided frames with MB > 200 px)
- **Reference** --> `tiff_anchor` (*y*<sub>ref</sub> propagates as constant within TIFF)
- ***D*<sub>anchor</sub>** --> `D = x_grid_1 - x_MB` (constant per TIFF, propagated to unguided frames)

### Frame Exclusion

Frames can be excluded by adding `"exclude": true` to `cal_picks.json`. See [[Running LYRA#frame-exclusion-criteria]] for the full list of criteria.

---

## Phase 3: Per-Frame Grid Calibration

**Script:** `calibrate.py`

For each frame, Phase 3 determines three quantities:

### 1. Main Bang Position

`detect_mb()` uses a **5-tier algorithm**:

| Tier | Strategy | When it fires |
| ---- | -------- | ------------- |
| 1 — Guided | Narrow window around guide *x*; threshold crossing 20 dB above baseline; collect **all** local minima >= 15 dB below baseline, pick the one **closest to guide** | Guide pick available |
| 2 — Guide check | Check +/-20 px around guide for signal >= 10 dB above noise | Stable-MB flights |
| 3 — First-Dip | Independent unconstrained trace (raw argmin + smooth sigma = 5); scan left-to-right for first sustained dip (>= 10 cols below noise - 10 dB) with clean pre-bang (<= 15% of 80 preceding cols below noise - 8 dB); return leading edge | Multi-pulse CRT frames (F128) |
| 4 — Broad fallback | Heavy smooth sigma = 20, left-half argmin | Variable-MB flights (F127) |
| 5 — Last resort | Use guide *x* or default 800 px | All tiers above failed |

Tier 3 targets F128's multi-pulse CRT frames, where successive radar triggers produce main-bang pulses at ~500 px intervals. Accuracy on F128: 94.3% (216/229 within 20 px), no regression on F125/F127. The `_tier3_found` flag skips the post-detection sanity check, which uses the constrained trace and would reject faint-trace MBs.

**Sanity check:** *P*<sub>MB</sub> must be >= P<sub>NF</sub> + 10 dB; if not, revert to guide. When `mb_is_pick` is set (explicit user click), the pick is trusted if there is signal >= 3 dB above noise within +/-20 px.

The main bang is the **first** peak (transmitted pulse leaking into the receiver). The second peak, which may be deeper, is T/R switch ringing and occurs *after* *t* = 0. Always pick the first acceptable minimum.

### 2. X-Grid Lines

`detect_xgrid_lines()` uses a **priority system**:

| Priority | Method |
| -------- | ------ |
| A | User guide `x_grid` clicks (exact positions) |
| A2 | *D*<sub>anchor</sub> propagation: `D = x_grid_1 - x_MB` (constant within TIFF) |
| B | Automated phase search over x₀ in [0, x_spacing), starting at *x* = 200 px |

**Quality gate:** If P<sub>MB</sub> < median(P<sub>TIFF</sub>) - 8 dB, strip *D*<sub>anchor</sub> and fall back to Priority B. Without this gate, a corrupted MB would propagate bad x-grid positions to all frames in the TIFF.

### 3. Y-Grid Lines and Noise Floor Reference

Derived from user guide picks + graticule detection.

### Sig-Start MB Guide

For flights with shifting film frame boundaries (F128), `calibrate.py` uses the CRT sweep start position (`sig_start` from `detect_signal_extent()`) to derive per-frame MB estimates. Because oscilloscope timing is independent of film advance, `D_mb = mb_x - sig_start` is constant within a TIFF even when frame boundaries shift. Outlier `sig_start` values (> 50 px from median) fall back to `tiff_mb_estimate`.

Priority order for MB guide: per-frame user pick > sig-start estimate > tiff_mb_estimate.

### Output

`F{FLT}_cal.csv` with per-frame columns: `mb_x`, `y_ref_px`, `db_per_px`, `us_per_px`, `mb_power_dB`, and detection metadata.

### Calibration Review JSON

After writing the CSV, `calibrate.py` generates `F{FLT}_cal_review.json` with flight-wide quality assessment. Flags TIFFs where the `x_spacing_px` standard deviation exceeds 10 px or the TIFF median deviates more than 15 px from the flight median. Lists individual flagged frames with their `x_spacing_px` values. The orchestrator (`run_flight.py`) uses this to flag CHECK TIFFs in the Phase 3 quality table.

---

## Phase 4: Echo Extraction + Waveform Metrics

**Script:** `echoes.py`

Phase 4 reads the per-frame calibration from Phase 3, extracts the CRT trace from the image, and detects surface and bed echoes.

### Trace Extraction

`extract_trace(robust=True)` in `lyra.py`:

The CRT echo trace is the dark line on the film. For each column, LYRA finds the darkest pixel (argmin) within the display band.

**Robust mode** (default) prevents film-grain noise from corrupting the trace:

1. Raw argmin per column
2. **Pre-filter:** replace columns in [0, x<sub>MB</sub> + skip] and near frame edges with noise-floor value
3. **Coarse Gaussian smooth** (sigma = 30) on pre-filtered trace --> stable "expected position" per column
4. **Constrained argmin (Pass A):** reject any pixel > 250 px from the expected position (catches sporadic film-grain dark pixels far from the real CRT trace)
5. **Pass B fallback:** If Pass A leaves > 40% of the echo region stuck at the noise floor (common in F128 multi-pulse frames where signal starts well above NF immediately after T/R switch), re-run with `trace_gm` (coarse smooth of raw argmin) as the guide instead of NF-clamped guide
6. **Running median filter** (window = 11 columns): rejects sporadic film artifacts (1--5 columns of anomalous dark pixels from dust, scratches, or emulsion defects) while preserving real echo features (hundreds of columns wide)
7. **Fine Gaussian smooth** (sigma = 5) on median-filtered trace --> `trace_y_s` (the magenta line in diagnostic figures)

**`trace_y` vs `trace_y_s`:** `trace_y` (black line in diagnostics) is the raw unconstrained argmin, used only for reading peak power at detected echo positions. `trace_y_s` (magenta line) is the constrained + median-filtered + smoothed trace, used for all envelope metrics: width, peakiness, asymmetry, trailing tail, leading rise.

### Graticule Masking

Before argmin, all known graticule row positions (computed from *y*<sub>ref</sub> and dB/px) are masked to 1.0 (max brightness). This prevents the 10 dB major grid lines from being picked as the "darkest pixel" - a critical fix because global TIFF normalization can make graticule lines darker than the actual CRT trace.

### Signal Extent Detection

`detect_signal_extent()` determines where the CRT sweep starts and ends:

1. Binary threshold on normalized frame (< 0.30) to find dark pixels
2. Exclude graticule rows (+/-8 px) from the count
3. Count dark pixels per column; smooth with Gaussian (sigma = 30)
4. **Adaptive threshold:**

`T = max(12, min(50, 0.25 x D_peak))`

| Condition | Threshold | Behavior |
| --------- | --------- | -------- |
| Bright frames (D<sub>peak</sub> ~ 200) | 50 | Standard detection |
| Faint frames (D<sub>peak</sub> ~ 40) | 12 | Sensitive to weak CRT traces |
| Film grain noise | ~5--6 px/col | Floor of 12 stays safely above |

The adaptive threshold recovered 22 F127 frames where faint CRT traces had silently wrong bed picks.

**Local-normalization fallback:** If the standard thresholding produces a signal extent < 500 px, the function re-tries with per-band local normalization that stretches contrast so faint CRT traces (e.g., F128) cross the binary threshold. Only relevant for weak-signal flights; strong-trace flights (F125, F127) never trigger it.

### Echo Detection

`detect_echoes()` in `lyra.py`:

1. Find all peaks in the smoothed trace after t<sub>MB</sub> + 2 us with prominence >= 5 dB and separation >= 80 px
2. Require peaks to be > 3 dB above noise floor
3. **Surface selection:** First peak in the surface window (0 to 8 us from MB). If a later peak in the window is > 15 dB stronger, promote it (rejects weak T/R ringing artifacts).
4. **Bed selection:** Scan all peaks at least 1.5 us (~126 m minimum ice thickness) after the surface. Each candidate must pass:
   - **Quiet-gap check:** Between x<sub>surface</sub> + 1 us and the candidate, the trace must return within 12 dB of the noise floor. Rejects surface-echo trailing oscillations.
   - **Width check:** The echo must be >= 0.2 us wide at NF + 10 dB. Rejects narrow film artifacts while accepting thin-ice bed echoes (~0.25 us wide in F126).
5. Among all passing candidates, select the one with the **strongest power**.

### Envelope Walking

`walk_envelope()`: from each detected peak, walk left (leading edge) and right (trailing edge) at two thresholds: NF + 5 dB and NF + 10 dB. The rightward walk is bounded by 17 us from MB to prevent extension into frame separators.

### Bed Envelope Artifact Flag

Film artifacts occasionally create spurious dark pixels within the bed echo envelope. The detection compares the constrained trace (before median filtering) to the median-filtered trace. If any column changed by > 10 dB within the bed echo envelope, the frame is flagged `bed_envelope_suspect = True` with `artifact_max_dB` recording the largest discrepancy.

Typical prevalence: ~9--11% of frames across F125 and F127.

### Waveform Shape Metrics

`compute_echo_metrics()`:

| Metric | Definition | Physical interpretation |
| ------ | ---------- | ---------------------- |
| `peak_power_dB` | Power at echo peak (raw trace) | Reflection strength |
| `SNR_dB` | P<sub>peak</sub> - P<sub>NF</sub> | Signal quality |
| `width_10_us` | Echo width at NF + 10 dB | Specular: narrow; rough: wide |
| `width_5_us` | Echo width at NF + 5 dB | Includes trailing scattering |
| `peakiness` | P<sub>peak,linear</sub> / P<sub>mean,linear</sub> | > 1: sharp; ~1: flat |
| `asymmetry` | trailing width / leading width (at +10 dB) | > 1: trailing tail; = 1: symmetric |
| `trailing_tail_us` | t<sub>trail,5</sub> - t<sub>trail,10</sub> | Subsurface scattering length |
| `leading_rise_us` | t<sub>peak</sub> - t<sub>lead,10</sub> | Onset steepness |

### Physical Interpretation

| Waveform signature | Basal condition |
| ------------------ | --------------- |
| High peakiness, low asymmetry, short trailing tail | Specular reflector / liquid water at bed |
| Low peak power, long trailing tail | Saline or frozen marine ice at bed |
| Broad symmetric echo, moderate peakiness | Rough / incoherent bed |

### Per-Frame Gain Correction

The main bang is a fixed internal signal (transmitted pulse leakage), so variation in P<sub>MB</sub> across frames reflects system gain changes (attenuator drift, CRT intensity), not geophysical signal. Phase 4 corrects for this:

1. Compute median(P<sub>MB</sub>) = flight-wide median MB power
2. Per-frame correction: dG = median(P<sub>MB</sub>) - P<sub>MB,i</sub>
3. Apply to all echo powers: P<sub>corrected</sub> = P<sub>raw</sub> + dG

The weak_bed threshold (5 dB SNR) is applied to corrected SNR. Two additional columns are added to the CSV: `mb_power_dB` and `mb_correction_dB`.

### Echo Status Categories

| Status | Meaning |
| ------ | ------- |
| `good` | Surface + bed detected; bed SNR >= 5 dB |
| `weak_bed` | Bed detected but SNR < 5 dB (marginal — inspect diagnostic figure) |
| `no_bed` | Surface detected but no bed echo found |
| `no_surface` | No surface detected; all geometry undefined |

### Output CSV Columns

`F{FLT}_echoes.csv`:

```
flight, tiff, tiff_id, frame_idx, cbd, file_id, lat, lon, mb_x,
echo_status, noise_floor_dB, mb_power_dB, mb_correction_dB,
surface_twt_us, surface_power_dB, surface_snr_dB,
surface_width_10_us, surface_width_5_us, surface_peakiness,
surface_asymmetry, surface_leading_rise_us, surface_trailing_tail_us,
bed_twt_us, bed_power_dB, bed_snr_dB,
bed_width_10_us, bed_width_5_us, bed_peakiness,
bed_asymmetry, bed_leading_rise_us, bed_trailing_tail_us,
bed_envelope_suspect, artifact_max_dB,
h_air_m, h_ice_m, h_eff_m,
surface_override, bed_override, algo_echo_status
```

- `lat`, `lon`: geographic coordinates from CBD-to-nav alignment (added by Phase 5)
- `mb_correction_dB`: per-frame gain correction applied to all echo powers
- `algo_echo_status`: algorithmic classification before any manual overrides

### Review Mode and Manual Overrides

After Phase 4, some frames may be flagged as `no_bed` or `weak_bed` even when a bed echo is visually present in the diagnostic figure. The **review mode** lets users interactively correct these false negatives.

```bash
# Review bad-status frames in a specific TIFF:
python tools/LYRA/echoes.py 126/2525 --review

# Filter to specific status:
python tools/LYRA/echoes.py 126/2525 --review --status no_bed

# Show all frames (including good):
python tools/LYRA/echoes.py 126/2525 --review --all
```

**Workflow:**

1. Load the TIFF, re-extract traces, show interactive plot (CRT image + waveform)
2. Click on the CRT image to set surface or bed positions
3. Overrides save to `F{FLT}_echo_overrides.json` (TWT-based, recalibration-safe)
4. On quit, normal mode re-runs automatically on the TIFF to apply overrides and update CSV and diagnostic PNGs

**Keyboard controls:**

| Key | Action |
| --- | ------ |
| **S** | Switch to surface mode (next click sets surface) |
| **B** | Switch to bed mode (next click sets bed) |
| **Click** | Set echo position at clicked location on CRT image |
| **D** | Delete override for current frame (revert to algorithmic) |
| **N** / Right arrow | Next frame |
| **P** / Left arrow | Previous frame |
| **Q** | Save overrides and quit |

**Visual feedback:**
- Algorithmic detections: green triangle (surface), orange triangle (bed)
- Manual overrides: semi-transparent diamond markers - magenta (surface), cyan (bed)
- Diagnostic PNGs show `[M]` annotation next to manual markers

**Override JSON format** (`F{FLT}_echo_overrides.json`):

```json
{
  "CBD0465": {
    "bed_twt_us": 11.16,
    "bed_y_px": 771.0
  }
}
```

Overrides persist across sessions. Normal `echoes.py` runs (without `--review`) automatically load and apply any existing overrides.

---

## Phase 5: Geographic Positioning + Validation

**Script:** `validate_flight.py`

Phase 5 assigns geographic coordinates to each A-scope frame (CBD-to-nav alignment), enriches the echoes CSV with lat/lon, and validates LYRA ice thicknesses against three reference datasets.

```bash
# Run standalone:
python tools/LYRA/validate_flight.py 125

# Force recomputation of alignment (default: load cached result):
python tools/LYRA/validate_flight.py 125 --recompute-alignment

# Generate standalone RIGGS station map:
python tools/LYRA/validate_flight.py --riggs-map
```

Runs automatically at the end of `run_flight.py`.

### CBD-to-Navigation Alignment

A-scope film frames carry CBD numbers but no geographic coordinates. Three independent navigation datasets exist for the 1974--75 surveys:

- **Stanford** (Rose 1978): INS-derived waypoints in `Navigation_Files/Stanford/`. The CBD column is a 0-based row index, not the film CBD.
- **Bingham** (Bingham & Siegert 2007): corrected navigation with ICE_THICKN.
- **BEDMAP1 SPRI**: lower spatial density (~8--15% of CBDs), spatial context only.

Stanford waypoints and film CBDs maintain a confirmed 1:1 ratio (0.98--1.05 across all flights, ~2 km/CBD spacing). LYRA determines the integer offset *k* such that Stanford row = film CBD + *k* using a three-stage algorithm:

1. **Windowed cross-correlation.** A 40-CBD sliding window (step 10) scans the LYRA *h*<sub>ice</sub> profile against Bingham ICE_THICKN at each candidate offset [-200, +200]. Windows with sufficient terrain variation (std > 30 m) and high correlation (*r* > 0.7) become anchor windows.

2. **Terrain-weighted consensus.** Anchor votes are weighted by *w* = sigma<sub>hice</sub> x (*r*<sub>best</sub> - *r*<sub>second</sub>). This prevents flat-ice windows (ambiguous offset) from outvoting terrain-rich windows (clear offset).

3. **RIGGS arbitration.** Candidate offsets {0, windowed consensus, global best} are evaluated against RIGGS ground-truth stations (Bentley 1984). The candidate with the lowest RIGGS RMSE is selected.

A track-geometry sanity check verifies continuous ~2 km along-track spacing; if >10% of consecutive-frame separations exceed 10 km, confidence is downgraded.

**Confidence levels:** high (RIGGS RMSE < 100 m or >=3 anchor windows with *r* >= 0.8), medium (RIGGS RMSE 100--200 m), low (RIGGS RMSE > 200 m or insufficient data).

After alignment, lat/lon are written directly into the `echoes.csv` (columns placed before `mb_x`). The alignment result is cached in `F{FLT}_alignment.json`.

### Reference Datasets

| Dataset | Type | Source | Match method |
| ------- | ---- | ------ | ------------ |
| **ASTRA** | Same-source (*d* = 0) | Manual A-scope picks from same frames | CBD match; ASTRA times corrected / 4 (/ 2 error x / 2 two-way) |
| **RIGGS** | Independent | `Data/RIGGS/riggs_stations.csv` (Bentley 1984, Table 5). 186 stations, 156 with *h*<sub>ice</sub> | Nearest good LYRA frame within 50 km (one point per station) |
| **BEDMAP1 SPRI** | Same-source (circular) | `MISSION_ID = "SPRI_7475"` | Along-track spatial match; **spatial context only**, not for validation |

**RIGGS details:** 34 seismic stations (+/-10 m accuracy, preferred) and 122 radar stations (35 MHz, independent of SPRI 60 MHz). Seismic shown as red squares, radar as orange squares in all figures.

### Validation Figure Layout

The figure has a dynamic two-row layout:

**Row 1 (always present):**
- **(a) Along-track *h*<sub>ice</sub>:** LYRA, ASTRA, RIGGS, and BEDMAP1 SPRI ice thickness vs. CBD number
- **(b) Spatial map:** Natural Earth basemap with flight track, LYRA good echoes, RIGGS station markers, BEDMAP1 overlay

**Row 2 (shown when comparison data exists):**
- **(c) ASTRA scatter:** 1:1 plot of LYRA vs. ASTRA *h*<sub>ice</sub> (same-frame comparison)
- **(d) RIGGS crossover:** 1:1 plot of LYRA vs. RIGGS *h*<sub>ice</sub> (per-station, seismic/radar distinguished)
- **(e) BEDMAP1 SPRI scatter:** 1:1 plot of LYRA vs. BEDMAP1 SPRI *h*<sub>ice</sub>

Each scatter panel shows: *n*, bias, RMSE, |diff|₅₀ (median absolute difference), and *r* (Pearson correlation). Bias convention: diff = h<sub>LYRA</sub> - h<sub>ref</sub> (positive = LYRA thicker).

### RIGGS Crossover Analysis

`riggs_crossover()` matches each RIGGS station to the nearest LYRA good-echo frame:

1. Project both RIGGS stations and LYRA good echoes to polar stereographic (EPSG:3031)
2. For each RIGGS station within the match radius (default 50 km), find the single nearest LYRA good-echo frame
3. Return a DataFrame: station name, source (seismic/radar), *h*<sub>RIGGS</sub>, *h*<sub>LYRA</sub>, distance (m), CBD, lat, lon

### RIGGS Station Map

`--riggs-map` generates a standalone map of all RIGGS stations on the Ross Ice Shelf, with a Natural Earth basemap, graticules, geographic labels, and station name annotations. Seismic stations are red squares, radar stations orange squares.

Output: `tools/LYRA/output/RIGGS_stations_map.png`

### Output

- `F{FLT}_validation.png` - two-row comparison figure
- `F{FLT}_validation.json` - per-dataset comparison stats, RIGGS crossover details
- `RIGGS_stations_map.png` - standalone station map (via `--riggs-map`)

---

*Next: [[Radar Equation and Reflectivity]] - deriving R₀ from the A-scope*
