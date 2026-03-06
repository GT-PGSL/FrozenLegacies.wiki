# LYRA Pipeline

> Five-phase processing pipeline: frame detection, calibration picks, grid calibration, echo extraction, and validation. Each phase reads the outputs of the previous phase.

---

## Pipeline Overview

The recommended way to run the full pipeline is with `run_flight.py`, which orchestrates all five phases for an entire flight (see [[Running LYRA]]).

```
Phase 1  detect_frames.py        raw TIFF ──→ frame_index.csv
Phase 2  pick_calibration.py     TIFF + index ──→ cal_picks.json
Phase 3  calibrate.py            TIFF + index + picks ──→ cal.csv
Phase 4  echoes.py               TIFF + cal.csv ──→ echoes.csv + figures
Phase 5  validate_flight.py      echoes.csv + BEDMAP1 ──→ comparison figure
```

<img width="1376" height="300" alt="diagram_2" src="https://github.com/user-attachments/assets/3ed5721f-d3d3-4d5d-a75e-6f39ded008f7" />



---

## Phase 1: Frame Detection + CBD Assignment

**Script:** `detect_frames.py`

### Frame Detection

`detect_frames()` in `lyra.py`:

1. Compute column-mean brightness across the full TIFF; normalize to $[0,\, 1]$
2. Threshold at 0.90 to find bright inter-frame borders
3. Identify gaps (runs of bright columns) wider than `min_gap_px`
4. **Bimodal gap filter:** sort gaps by width (descending), find the largest relative drop (> 50%) between adjacent gap widths, discard all gaps below the cutoff. This separates true inter-frame separators (e.g., ~1025 px) from false intra-frame gaps (e.g., ~92 px from film blemishes). Required for F141.
5. Keep the widest $N_\text{frames} - 1$ gaps

### CBD Assignment

The `--method` flag controls how CBD numbers are read:

| Method | Description |
| ------ | ----------- |
| `segment` (default) | Structural 7-segment OCR reads the 7-digit label printed on each frame |
| `ncc` | NCC template matching (older method, 79% raw accuracy) |
| `manual` | Reads CBDs from ASTRA picks CSV (human-verified ground truth) |
| `--override FR:CBD` | Set anchor CBDs at specific frames; sequential propagation fills between anchors |
| `--cbd-start N` | Bypass all OCR; assign $N, N+1, N+2, \ldots$ |

After raw OCR, `apply_sequential_constraint()` enforces monotonic CBD ordering and corrects isolated misreads.

> **Note:** TIFF filenames contain **reel positions** (e.g., `47_0004850_0004874`), not CBD numbers. The CBD-to-reel mapping is flight-specific and sometimes non-monotonic.

---

## Phase 2: Interactive Calibration Picks

**Script:** `pick_calibration.py`

Before Phase 3, the user provides guide clicks on a few frames to anchor the calibration. Every TIFF needs **M + R + X** picks on at least one frame.

| Key | Pick type | Purpose |
| --- | --------- | ------- |
| **M** | Main bang | $x$-position of $t = 0$ (first minimum of transmitted pulse) |
| **R** | Reference | $y$-position of a known dB line (establishes $y_\text{ref}$ for the TIFF) |
| **X** | X-grid | $x$-position of one or more major graticule lines |
| **Y** | Y-grid | $y$-position of major graticule lines (confirms dB spacing) |

### How Picks Propagate

Picks from one frame propagate to other frames in the same TIFF:

- **MB position** $\rightarrow$ `tiff_mb_estimate` (median of guided frames with MB > 200 px)
- **Reference** $\rightarrow$ `tiff_anchor` ($y_\text{ref}$ propagates as constant within TIFF)
- **$D_\text{anchor}$** $\rightarrow$ $D = x_\text{grid,1} - x_\text{MB}$ (constant per TIFF, propagated to unguided frames)

### Frame Exclusion

Frames can be excluded by adding `"exclude": true` to `cal_picks.json`. See [[Running LYRA#frame-exclusion-criteria]] for the full list of criteria.

---

## Phase 3: Per-Frame Grid Calibration

**Script:** `calibrate.py`

For each frame, Phase 3 determines three quantities:

### 1. Main Bang Position

`detect_mb()` uses a **4-tier algorithm**:

| Tier | Strategy | When it fires |
| ---- | -------- | ------------- |
| 1 — Guided | Narrow window around guide $x$; threshold crossing 20 dB above baseline; collect **all** local minima $\geq 15$ dB below baseline, pick the one **closest to guide** | Guide pick available |
| 2 — Guide check | Check $\pm 20$ px around guide for signal $\geq 10$ dB above noise | Stable-MB flights |
| 3 — Broad fallback | Heavy smooth $\sigma = 20$, full-frame argmin | Variable-MB flights (F127) |
| 4 — Last resort | Use guide $x$ or default 800 px | All tiers above failed |

**Sanity check:** $P_\text{MB}$ must be $\geq P_\text{NF} + 10$ dB; if not, revert to guide.

> **Physical basis:** The main bang is the **first** peak — the transmitted pulse leaking into the receiver. The second peak (which may be deeper) is T/R switch ringing and occurs *after* $t = 0$. Always pick the first acceptable minimum.

### 2. X-Grid Lines

`detect_xgrid_lines()` uses a **priority system**:

| Priority | Method |
| -------- | ------ |
| A | User guide `x_grid` clicks (exact positions) |
| A2 | $D_\text{anchor}$ propagation: $D = x_\text{grid,1} - x_\text{MB}$ (constant within TIFF) |
| B | Automated phase search over $x_0 \in [0,\; x_\text{spacing})$, starting at $x = 200$ px |

**Quality gate:** If $P_\text{MB} < \widetilde{P}_\text{TIFF} - 8$ dB (where $\widetilde{P}_\text{TIFF}$ is the TIFF-level median), strip $D_\text{anchor}$ and fall back to Priority B. This prevents a corrupted MB from propagating bad x-grid positions to all frames.

### 3. Y-Grid Lines and Noise Floor Reference

Derived from user guide picks + graticule detection.

### Output

`F{FLT}_cal.csv` with per-frame columns: `mb_x`, `y_ref_px`, `db_per_px`, `us_per_px`, `mb_power_dB`, and detection metadata.

---

## Phase 4: Echo Extraction + Waveform Metrics

**Script:** `echoes.py`

Phase 4 reads the per-frame calibration from Phase 3, extracts the CRT trace from the image, and detects surface and bed echoes.

### Trace Extraction

`extract_trace(robust=True)` in `lyra.py`:

The CRT echo trace is the dark line on the film. For each column, LYRA finds the darkest pixel (argmin) within the display band.

**Robust mode** (default) prevents film-grain noise from corrupting the trace:

1. Raw argmin per column
2. **Pre-filter:** replace columns in $[0,\; x_\text{MB} + \text{skip}]$ and near frame edges with noise-floor value
3. **Coarse Gaussian smooth** ($\sigma = 30$) on pre-filtered trace $\rightarrow$ stable "expected position" per column
4. **Constrained argmin:** reject any pixel $> 250$ px from the expected position (catches sporadic film-grain dark pixels far from the real CRT trace)
5. **Running median filter** (window = 11 columns): rejects sporadic film artifacts (1--5 columns of anomalous dark pixels from dust, scratches, or emulsion defects) while preserving real echo features (hundreds of columns wide)
6. **Fine Gaussian smooth** ($\sigma = 5$) on median-filtered trace $\rightarrow$ `trace_y_s` (the magenta line in diagnostic figures)

> **Important distinction — `trace_y` vs `trace_y_s`:**
> - `trace_y` (black line in diagnostics) = raw unconstrained argmin. Used **only** for reading peak power at detected echo positions.
> - `trace_y_s` (magenta line) = constrained + median-filtered + smoothed trace. Used for **all** envelope metrics: width, peakiness, asymmetry, trailing tail, leading rise.

### Graticule Masking

Before argmin, all known graticule row positions (computed from $y_\text{ref}$ and dB/px) are masked to 1.0 (max brightness). This prevents the 10 dB major grid lines from being picked as the "darkest pixel" — a critical fix because global TIFF normalization can make graticule lines darker than the actual CRT trace.

### Signal Extent Detection

`detect_signal_extent()` determines where the CRT sweep starts and ends:

1. Binary threshold on normalized frame ($< 0.30$) to find dark pixels
2. Exclude graticule rows ($\pm 8$ px) from the count
3. Count dark pixels per column; smooth with Gaussian ($\sigma = 30$)
4. **Adaptive threshold:**

$$T = \max\!\Big(12,\;\min\!\big(50,\; 0.25 \times D_\text{peak}\big)\Big)$$

| Condition | Threshold | Behavior |
| --------- | --------- | -------- |
| Bright frames ($D_\text{peak} \sim 200$) | 50 | Standard detection |
| Faint frames ($D_\text{peak} \sim 40$) | 12 | Sensitive to weak CRT traces |
| Film grain noise | ~5--6 px/col | Floor of 12 stays safely above |

This adaptive threshold fixed 22 F127 frames where faint CRT traces had silently wrong bed picks.

### Echo Detection

`detect_echoes()` in `lyra.py`:

1. Find all peaks in the smoothed trace after $t_\text{MB} + 2\;\mu$s with prominence $\geq 5$ dB and separation $\geq 80$ px
2. Require peaks to be $> 3$ dB above noise floor
3. **Surface selection:** First peak in the surface window (0 to 8 $\mu$s from MB). If a later peak in the window is $> 15$ dB stronger, promote it (rejects weak T/R ringing artifacts).
4. **Bed selection:** Scan all peaks at least 1.5 $\mu$s (~126 m minimum ice thickness) after the surface. Each candidate must pass:
   - **Quiet-gap check:** Between $x_\text{surface} + 1\;\mu$s and the candidate, the trace must return within 12 dB of the noise floor. Rejects surface-echo trailing oscillations.
   - **Width check:** The echo must be $\geq 0.2\;\mu$s wide at NF + 10 dB. Rejects narrow film artifacts while accepting thin-ice bed echoes (~0.25 $\mu$s wide in F126).
5. Among all passing candidates, select the one with the **strongest power**.

### Envelope Walking

`walk_envelope()`: from each detected peak, walk left (leading edge) and right (trailing edge) at two thresholds: NF + 5 dB and NF + 10 dB. The rightward walk is bounded by 17 $\mu$s from MB to prevent extension into frame separators.

### Bed Envelope Artifact Flag

Film artifacts occasionally create spurious dark pixels within the bed echo envelope region. LYRA detects this by comparing the constrained trace (before median filtering) to the median-filtered trace. If the median filter changed any column by $> 10$ dB within the bed echo envelope, the frame is flagged:

- `bed_envelope_suspect = True`
- `artifact_max_dB` = largest discrepancy (dB)

**How it works:** The running median replaces each column's value with the median of its 11-column neighborhood. Genuine echoes are unchanged (neighbors agree), but a film artifact (random dark pixel) gets outvoted by its 10 neighbors. The displacement reveals the artifact.

Typical prevalence: ~9--11% of frames flagged across F125 and F127.

### Waveform Shape Metrics

`compute_echo_metrics()`:

| Metric | Definition | Physical interpretation |
| ------ | ---------- | ---------------------- |
| `peak_power_dB` | Power at echo peak (raw trace) | Reflection strength |
| `SNR_dB` | $P_\text{peak} - P_\text{NF}$ | Signal quality |
| `width_10_us` | Echo width at NF + 10 dB | Specular: narrow; rough: wide |
| `width_5_us` | Echo width at NF + 5 dB | Includes trailing scattering |
| `peakiness` | $P_\text{peak,linear}\; /\; \bar{P}_\text{linear}$ | $> 1$: sharp; $\approx 1$: flat |
| `asymmetry` | trailing width / leading width (at +10 dB) | $> 1$: trailing tail; $= 1$: symmetric |
| `trailing_tail_us` | $t_\text{trail,5} - t_\text{trail,10}$ | Subsurface scattering length |
| `leading_rise_us` | $t_\text{peak} - t_\text{lead,10}$ | Onset steepness |

### Physical Interpretation

| Waveform signature | Basal condition |
| ------------------ | --------------- |
| High peakiness, low asymmetry, short trailing tail | Specular reflector / liquid water at bed |
| Low peak power, long trailing tail | Saline or frozen marine ice at bed |
| Broad symmetric echo, moderate peakiness | Rough / incoherent bed |

### Echo Status Categories

| Status | Meaning |
| ------ | ------- |
| `good` | Surface + bed detected; bed SNR $\geq 5$ dB |
| `weak_bed` | Bed detected but SNR $< 5$ dB (marginal — inspect diagnostic figure) |
| `no_bed` | Surface detected but no bed echo found |
| `no_surface` | No surface detected; all geometry undefined |

### Output CSV Columns

`F{FLT}_echoes.csv`:

```
flight, tiff, cbd, file_id, echo_status, noise_floor_dB,
surface_twt_us, surface_power_dB, surface_snr_dB,
surface_width_10_us, surface_width_5_us, surface_peakiness,
surface_asymmetry, surface_leading_rise_us, surface_trailing_tail_us,
bed_twt_us, bed_power_dB, bed_snr_dB,
bed_width_10_us, bed_width_5_us, bed_peakiness,
bed_asymmetry, bed_leading_rise_us, bed_trailing_tail_us,
h_air_m, h_ice_m, h_eff_m,
bed_envelope_suspect, artifact_max_dB
```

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

**How it works:**

1. Review mode loads the TIFF, re-extracts traces, and shows an interactive plot (CRT image + waveform)
2. The user clicks on the CRT image to set surface or bed positions
3. Overrides are saved to `F{FLT}_echo_overrides.json` (TWT-based, recalibration-safe)
4. After quitting review, normal mode **automatically re-runs** on the TIFF to apply overrides and update the CSV and diagnostic PNGs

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
- Manual overrides: semi-transparent diamond markers -- magenta (surface), cyan (bed)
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

## Phase 5: Validation

**Script:** `validate_flight.py`

Compares LYRA-derived ice thicknesses against **BEDMAP1** reference data along the flight track. Produces a flight summary and a comparison figure showing the spatial distribution of differences.

```bash
# Run standalone:
python tools/LYRA/validate_flight.py 125
```

This phase runs automatically at the end of `run_flight.py`.

---

*Next: [[Radar Equation and Reflectivity]] — deriving $R_0$ from the A-scope*
