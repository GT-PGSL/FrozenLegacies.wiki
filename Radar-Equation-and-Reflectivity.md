# Radar Equation and Reflectivity

> Geometric spreading, the full radar equation for deriving R₀, a worked example, attenuator determination, and flight altitude from the A-scope.

---

## 1. Geometric Spreading: Why 20log₁₀, not 40log₁₀

The radar equation relates received power P_R to the basal reflection coefficient R₀. The choice of spreading model depends on the scattering regime.

| Scattering regime | Power falloff | Spreading term | When to use |
| ----------------- | ------------- | -------------- | ----------- |
| **Incoherent** (rough/diffuse) | ~ 1/r⁴ round-trip | 40log₁₀(r) | Rough bed, wavelength-scale roughness |
| **Specular** (coherent) | ~ 1/r² round-trip | 20log₁₀(r) | Smooth bed, flat reflector |

At 60 MHz (lambda = 5 m), the first Fresnel zone radius is:

`r_F = sqrt(lambda x h_eff / 2)`

For CBD 0465 (*h*<sub>eff</sub> = 1111 m):

`r_F = sqrt(5 x 1111 / 2) = 53 m`

Over the flat Ross Ice Shelf, the ice--bed interface is smooth at this scale => **specular reflection** => use 20log₁₀.

Confirmed independently by Neal (1979) and Millar (1981). Using 40log₁₀ would systematically overestimate spreading loss and produce R₀ values that are too high.

<img width="1376" height="500" alt="diagram_3" src="https://github.com/user-attachments/assets/be053251-df95-40e3-ba46-8ec57c7d6307" />


---

## 2. The Full Radar Equation

**R0 (dB) = P_R (dBm) - P_T (dBm) - G_spread (dB) + L_diel (dB)**

### Term 1: Absolute Received Power P<sub>R</sub>

`P_R = P_dB,scope + C + A_att`

where:
- *P*<sub>dB,scope</sub> = power read from the A-scope (relative dB scale on CRT)
- C = MDS - P<sub>NF</sub> = -101 - (-60) = -41 dBm (calibration offset)
- *A*<sub>att</sub> = attenuator setting = 40 dB (for F125)

=> `P_R = P_dB,scope - 1` [F125 standard conditions]

### Term 2: Transmit Power P<sub>T</sub>

`P_T = 60 dBm (1 kW)`

### Term 3: Geometric Spreading *G*<sub>spread</sub>

`G_spread = 20 x log10(lambda x G_linear / (8 x pi x h_eff))`

where:
- lambda = 5 m
- G<sub>linear</sub> = 10^(G<sub>eff</sub>/10) = 10^(10.7/10) = 11.75 (one-way effective gain as linear ratio)
- *h*<sub>eff</sub> = *h*<sub>air</sub> + *h*<sub>ice</sub>/n<sub>ice</sub> (effective one-way propagation path)

G<sub>eff</sub> = 10.7 dB is the effective one-way antenna gain. The same antenna is used for transmit and receive, so both *G* factors are captured by G<sup>2</sup> in the power equation, which becomes 2G in the dB-domain spreading term.

Numerically:

`G_spread = 20 x log10(2.338 / h_eff)`

### Term 4: Dielectric Loss *L*<sub>diel</sub>

Two-way absorption through the ice column:

`L_diel = 2 x alpha x h_ice`

where alpha is the absorption rate:
- Cold Antarctic ice at 60 MHz: ~1--3 dB per 100 m (depends on temperature profile)
- Saline/marine ice (Paren model): epsilon'' = 0.021 + 0.0115 x [Cl-]<sub>ppm</sub> => ~0.27 dB/m at 70 ppm chloride

---

## 3. Worked Example: CBD 0465 (F125)

From LYRA Phase 4:

| Quantity | Value | Source |
| -------- | ----- | ------ |
| P<sub>dB,scope</sub> | -24.1 dB | A-scope bed echo |
| *h*<sub>air</sub> | 853 m | Surface TWT = 5.69 us |
| *h*<sub>ice</sub> | 460 m | Bed--surface TWT difference |
| *h*<sub>eff</sub> | 853 + 460/1.78 = 1111 m | |

**Step 1 - Absolute received power:**

`P_R = -24.1 - 1 = -25.1 dBm`

**Step 2 - Geometric spreading:**

`G_spread = 20 x log10(2.338 / 1111) = 20 x (-2.677) = -53.5 dB`

**Step 3 - R₀ (neglecting dielectric loss):**

`R0 = P_R - P_T - G_spread = (-25.1) - (60) - (-53.5) = -31.6 dB`

**Step 4 - Dielectric correction** (assuming ~1.5 dB/100 m for 460 m column):

`L_diel = 2 x 1.5 x 4.6 = 13.8 dB`

**R0,corrected = -31.6 + 13.8 = -17.8 dB**

Consistent with the ASTRA survey-wide F125 mean of -18.1 dB. Values well below the seawater reference (-0.77 dB) indicate dielectric attenuation from saline or marine ice at the base of the Ross Ice Shelf.

<img width="1376" height="450" alt="diagram_4" src="https://github.com/user-attachments/assets/f8ba2512-3462-412e-9533-ce8641c1f89b" />


### Reference Value

Smooth ice over seawater: R₀ = -0.77 dB (Neal 1979). Values significantly below this indicate dielectric attenuation from saline ice, frozen marine ice, or other basal anomalies.

### Measurement Uncertainty

Total R₀ uncertainty: **+/-5 dB** (Neal 1977, Section 6.3):
- +/-3.5 dB from power measurement (CRT reading precision, calibration drift)
- < 3 dB from dielectric loss model (temperature profile uncertainty)



---

## 4. Determining the Attenuator Setting

### Background

The SPRI 60 MHz radar had a manually adjustable in-flight attenuator (20, 30, or 40 dB). The setting was **not recorded digitally** - it was a rotary switch. Knowing it is critical: a 10 dB error propagates directly into R₀.

### Method: Fresnel Surface Echo Comparison

Compare **measured** surface echo power to the **predicted** power from the radar equation, assuming a known surface reflectivity.

The Fresnel reflection coefficient for the air--ice interface:

`R_surface = ((n_ice - 1) / (n_ice + 1))^2 = (0.78 / 2.78)^2 = 0.0787`

`R_surface (dB) = 10 x log10(0.0787) = -11.0 dB`

The difference between predicted P_R (from known P_T, *G*, lambda, *h*<sub>air</sub>) and the observed A-scope reading gives the attenuator + calibration offset.

### F125 Confirmation: 40 dB

Confirmed through two independent methods:

1. **Fresnel surface echo method** (Frames 1--4 of TIFF 8400): measured surface echo yields attenuator = 39.6 +/-0.7 dB
2. **ESM Figure cross-check** (Neal PhD Figs 5.4a/b): attenuator scale markings at 40 dB for F125 segments - direct visual confirmation

> Frames 5+ are excluded from the Fresnel method due to a Y-axis calibration drift of ~200 px (~10 dB systematic error).

### Other Flights

40 dB is assumed for all 12 flights based on:
- Operator typically used 40 dB for open-ice-shelf surveys
- 20 dB would saturate; 30 dB would clip surface echo at low altitude
- Cross-flight consistency of *P*<sub>MB</sub> (~-46 dB) supports a uniform setting
- The +/-5 dB total R₀ uncertainty already accounts for possible attenuator mis-identification

---

## 5. Determining Flight Altitude

### Method: Surface Echo Travel Time

Flight altitude is determined directly from the A-scope - no external altimeter record is used.

`h_air = TWT_surface / 2 x c_air = TWT_surface / 2 x 300 [meters]`

### Typical Values

For the 1974--75 SPRI Ross Ice Shelf surveys:
- Survey altitude: 800--1000 m above the ice surface
- Surface TWT: 5.3--6.7 us (corresponding to 795--1005 m)

### Ice Thickness

`h_ice = (TWT_bed - TWT_surface) / 2 x c_ice`

The refractive index n<sub>ice</sub> = c<sub>air</sub>/c<sub>ice</sub> = 1.78 converts ice thickness to an equivalent air path for the geometric spreading correction:

`h_eff = h_air + h_ice / n_ice`

### Why Not Use a Separate Altimeter?

The SPRI aircraft had radar and barometric altimeters, but those records are not digitized or paired to individual A-scope frames. The A-scope surface echo gives altitude at the exact moment of each pulse without interpolation, and over ice shelves surface elevation varies slowly enough that per-pulse TWT is the most direct source.

---

*Next: [[Running LYRA]] - commands, options, and troubleshooting*
