# A-scope Physics

> Physics of the 60 MHz A-scope radar record: what the film shows, system parameters, grid calibration, power and travel-time interpretation, and the CBD 0465 reference frame.

---

## 1. The A-scope Record

### 1.1 What the Film Shows

Each A-scope frame is a single radar pulse return, photographed from the CRT screen of a **Tektronix 465** oscilloscope onto 35 mm film. The horizontal axis is **two-way travel time** (proportional to range from the aircraft) and the vertical axis is **received power** (in dB). A bright phosphor trace sweeps left-to-right across the screen once per radar pulse; the 35 mm camera captures each sweep as one frame.

After scanning to TIFF, each frame is approximately **3000 px wide** and **2400 px tall**. A typical TIFF reel contains 12--13 consecutive frames separated by bright inter-frame borders (~200 px wide).

<img width="1376" height="768" alt="diagram_1" src="https://github.com/user-attachments/assets/4b801ba0-3ee8-474a-99e2-67c8aa5f736f" />


### 1.2 Signal Sequence

Reading left to right within one frame:

| Pixel range | Feature | Notes |
| ----------- | ------- | ----- |
| ~200 px | Inter-frame border | Bright vertical stripe separating frames |
| ~490--520 px | PRF timing pulse | Triggers the oscilloscope sweep; **not** $t = 0$ |
| ~630--650 px | T/R switch transient | System artifact; **not** the main bang |
| ~720--830 px | **Main bang** | Transmitted pulse leaking into receiver. First local minimum = correct pick $\rightarrow$ defines $t = 0$ |
| > 830 px | Echoes | Surface echo, then bed echo (further right = deeper) |

> **Key rule:** $t = 0$ for all travel times is the **main bang position**, not the first graticule line.

The second local minimum after the main bang is T/R switch ringing — it may be deeper than the main bang but should be ignored.

### 1.3 Pixel Conventions

- **X increases to the right** — increasing time / depth
- **Y increases downward** — decreasing power
  - Higher on the image = stronger signal
  - Lower on the image = weaker signal (closer to noise floor)
- The CRT trace appears as a **dark line on a lighter background** (phosphor $\rightarrow$ film $\rightarrow$ scan inversion)

---

## 2. Radar System Parameters

From Neal (1977), Table 1.1:

| Parameter | Symbol | Value |
| --------- | ------ | ----- |
| Center frequency | $f$ | 60 MHz ($\lambda = 5$ m) |
| Transmit power | $P_T$ | 1 kW = 60 dBm |
| Pulse width | $\tau$ | 125 ns $\rightarrow$ 14 MHz receiver bandwidth |
| Antenna gain (raw) | $G$ | 12 dB |
| Cable loss | | 1 dB |
| T/R switch loss | | 0.3 dB |
| **Effective gain (one-way)** | $G_\text{eff}$ | **10.7 dB** = 12 - 1 - 0.3 |
| In-flight attenuator | $A_\text{att}$ | Variable: 20, 30, or 40 dB (40 dB confirmed for F125) |
| Minimum detectable signal | MDS | $-101$ dBm at 14 MHz BW |
| Dynamic range | | 70 dB (noise floor to main bang) |
| Speed in air | $c_\text{air}$ | 300 m/$\mu$s |
| Speed in ice | $c_\text{ice}$ | 168 m/$\mu$s (Millar 1981) |
| Refractive index of ice | $n_\text{ice}$ | 1.78 |

---

## 3. Grid Calibration

The oscilloscope CRT has a calibrated **graticule** overlaid on the phosphor screen. Both axes use regularly spaced major divisions, visible as faint lines on the scanned film.

### 3.1 Axis Scales

| Axis | Major division | Pixel spacing | Physical value |
| ---- | -------------- | ------------- | -------------- |
| X (time) | 1 major | ~205 px | 1.5 $\mu$s two-way travel time |
| X (time) | 1 minor | ~41 px | 0.3 $\mu$s (4 minor ticks per major) |
| Y (power) | 1 major | ~205 px | 10 dB received power |

> **ASTRA calibration error:** ASTRA assumed 3.0 $\mu$s/major division. The correct value is **1.5 $\mu$s/major**. All ASTRA travel times are therefore **2$\times$ too large**. Never use ASTRA geometry — use LYRA only.

### 3.2 Calibration Constants (LYRA defaults)

```python
US_PER_PX  = 1.5 / 205.54   # = 0.007299 μs/px
DB_PER_PX  = 10.0 / 205.0   # = 0.04878 dB/px
Y_REF_PX   = 1507            # frame-relative y-pixel of the −60 dB reference line
Y_REF_DB   = -60.0           # dB value at the reference row
MB_X_GUESS = 800             # expected main bang column (frame-relative)
Y_DISP_LO  = 300             # top of usable CRT display region (px)
Y_DISP_HI  = 1700            # bottom of usable CRT display region (px)
```

### 3.3 Per-Flight Calibration Variations

The defaults above are tuned to F125. Other flights have different oscilloscope settings. LYRA Phase 3 (`calibrate.py`) measures these per-frame from user guide picks and graticule detection.

| Flight | dB/px | $y$-spacing (px) | $x$-spacing (px) | $D_\text{anchor}$ (px) | $y_\text{ref}$ (px) | MB position (px) |
| ------ | ----- | ----------------- | ----------------- | ----------------------- | -------------------- | ---------------- |
| F125 | 0.04762 | 210 | 202--209 | 485 | 1517--1521 | ~800 |
| F127 | 0.04988 | 200.5 | ~205 | 375 | ~1512 | ~800 (variable: 254--1140) |
| F141 | 0.05025 | 199 | 201--209 | 121 | 1603--1606 | ~540 |

**Key points:**

- $D_\text{anchor}$ = distance from main bang to first x-grid line (constant within a TIFF). Physically justified because the oscilloscope sweep is time-locked to the radar transmit pulse.
- **F127:** MB position is highly variable (254--1140 px) due to inconsistent oscilloscope trigger timing. LYRA handles this with a multi-tier MB detection algorithm.
- **F141:** MB at ~540 px (not 800) because the oscilloscope was set up differently. LYRA's `tiff_mb_estimate` handles cross-flight portability.

---

## 4. Power Interpretation (Y-axis)

### 4.1 Pixels to Relative dB

The Y-axis represents **relative power in dB** (not absolute dBm). Power increases upward (lower $y$-pixel = stronger signal):

$$P_\text{dB} = P_\text{ref} - (y - y_\text{ref}) \cdot \frac{\text{dB}}{\text{px}}$$

**Example:** A surface echo at $y = 568$ px:

$$P_\text{dB} = -60.0 - (568 - 1507) \times 0.04878 = -60.0 + 45.84 = -14.2 \text{ dB}$$

### 4.2 Relative dB to Absolute dBm

$$P_\text{dBm} = P_\text{dB} + \underbrace{(\text{MDS} - P_\text{NF})}_{C} + A_\text{att}$$

For F125 standard conditions:

$$P_\text{dBm} = P_\text{dB} + (-101 - (-60)) + 40 = P_\text{dB} - 1$$

The noise floor (~$-60$ dB) maps to the MDS ($-101$ dBm) plus the attenuator setting (+40 dB). The calibration offset is $C = -101 - (-60) = -41$ dBm.

### 4.3 Key Power Levels

| Feature | Typical $y$ (px) | Power (dB) | Description |
| ------- | ----------------- | ---------- | ----------- |
| Main bang | ~310 | ~+10 | Transmitted pulse; top of dynamic range |
| Surface echo | ~570 | $-14$ | Aircraft-to-surface return |
| Bed echo | ~770 | $-24$ | Through-ice return from bed |
| Noise floor | ~1507 | $-60$ | System noise baseline |

---

## 5. Travel Time Interpretation (X-axis)

### 5.1 Two-Way Travel Time

All times are measured from the **main bang** position ($t = 0$), not from the left edge of the frame:

$$\text{TWT} = (x_\text{echo} - x_\text{MB}) \cdot \frac{\mu\text{s}}{\text{px}}$$

### 5.2 Derived Geometry

$$h_\text{air} = \frac{\text{TWT}_\text{surface}}{2} \cdot c_\text{air}$$

$$h_\text{ice} = \frac{\text{TWT}_\text{bed} - \text{TWT}_\text{surface}}{2} \cdot c_\text{ice}$$

$$h_\text{eff} = h_\text{air} + \frac{h_\text{ice}}{n_\text{ice}}$$

Where $c_\text{air} = 300$ m/$\mu$s, $c_\text{ice} = 168$ m/$\mu$s, $n_\text{ice} = 1.78$.

---

## 6. CBD 0465 Reference Measurements

Frame 8 of F125 TIFF `40_0008400_0008424`, validated against **Neal (1977) Fig 1.3a**. Use as ground truth for testing any algorithm changes.

| Echo | Frame $x$ (px) | Frame $y$ (px) | Power (dB) | TWT ($\mu$s) | Physical |
| ---- | --------------- | --------------- | ---------- | ------------ | -------- |
| Surface | 1579 | 568 | $-14.2$ | 5.69 | $h_\text{air} = 853$ m |
| Bed | 2329 | 771 | $-24.1$ | 11.16 | $h_\text{ice} = 460$ m |

- Noise floor: $-60.0$ dB ($y_\text{ref} = 1507$ px)
- Surface SNR: $+45.8$ dB
- Bed SNR: $+35.9$ dB (Neal annotation: ~40 dB)
- MB-to-bed TWT: 11.16 $\mu$s (Neal annotation: ~10 $\mu$s; +12% within hand-drawn annotation uncertainty)

---

*Next: [[LYRA Pipeline]] — five-phase processing algorithms*
