# Radar Equation and Reflectivity

> Geometric spreading, the full radar equation for deriving R₀, a worked example, attenuator determination, and flight altitude from the A-scope.

---

## 1. Geometric Spreading: Why 20log₁₀, not 40log₁₀

The radar equation relates received power P_R to the basal reflection coefficient R₀. The key question is how signal power decreases with range.

| Scattering regime | Power falloff | Spreading term | When to use |
| ----------------- | ------------- | -------------- | ----------- |
| **Incoherent** (rough/diffuse) | ~ 1/r⁴ round-trip | 40log₁₀(r) | Rough bed, wavelength-scale roughness |
| **Specular** (coherent) | ~ 1/r² round-trip | 20log₁₀(r) | Smooth bed, flat reflector |

At 60 MHz ($\lambda = 5$ m), the first Fresnel zone radius is:

$$r_F = \sqrt{\frac{\lambda \, h_\text{eff}}{2}}$$

For CBD 0465 (*h*<sub>eff</sub> = 1111 m):

$$r_F = \sqrt{\frac{5 \times 1111}{2}} = 53 \text{ m}$$

Over the flat Ross Ice Shelf, the ice--bed interface is smooth at this scale => **specular reflection** => use 20log₁₀.

This is confirmed independently by Neal (1979) and Millar (1981). Using 40log₁₀ would systematically overestimate spreading loss and produce R₀ values that are too high.

<img width="1376" height="500" alt="diagram_3" src="https://github.com/user-attachments/assets/be053251-df95-40e3-ba46-8ec57c7d6307" />


---

## 2. The Full Radar Equation

$$\boxed{R_0\;\text{(dB)} = P_R\;\text{(dBm)} - P_T\;\text{(dBm)} - G_\text{spread}\;\text{(dB)} + L_\text{diel}\;\text{(dB)}}$$

### Term 1: Absolute Received Power P<sub>R</sub>

$$P_R = P_\text{dB,scope} + C + A_\text{att}$$

where:
- *P*<sub>dB,scope</sub> = power read from the A-scope (relative dB scale on CRT)
- C = MDS - P<sub>NF</sub> = -101 - (-60) = -41 dBm (calibration offset)
- *A*<sub>att</sub> = attenuator setting = 40 dB (for F125)

$$\Rightarrow P_R = P_\text{dB,scope} - 1 \quad \text{[F125 standard conditions]}$$

### Term 2: Transmit Power P<sub>T</sub>

$$P_T = 60 \text{ dBm} \quad (1 \text{ kW})$$

### Term 3: Geometric Spreading *G*<sub>spread</sub>

$$G_\text{spread} = 20\log_{10}\!\left(\frac{\lambda \, G_\text{linear}}{8\pi \, h_\text{eff}}\right)$$

where:
- $\lambda = 5$ m
- G<sub>linear</sub> = 10^(G<sub>eff</sub>/10) = 10^(10.7/10) = 11.75 (one-way effective gain as linear ratio)
- *h*<sub>eff</sub> = *h*<sub>air</sub> + *h*<sub>ice</sub>/n<sub>ice</sub> (effective one-way propagation path)

> **Note:** G<sub>eff</sub> = 10.7 dB is the effective one-way antenna gain. The same antenna is used for transmit and receive, so both $G$ factors are captured by $G^2$ in the power equation, which becomes $2G$ in the dB-domain spreading term.

Numerically:

$$G_\text{spread} = 20\log_{10}\!\left(\frac{2.338}{h_\text{eff}}\right)$$

### Term 4: Dielectric Loss *L*<sub>diel</sub>

Two-way absorption through the ice column:

$$L_\text{diel} = 2 \,\alpha \, h_\text{ice}$$

where $\alpha$ is the absorption rate:
- Cold Antarctic ice at 60 MHz: ~1--3 dB per 100 m (depends on temperature profile)
- Saline/marine ice (Paren model): epsilon'' = 0.021 + 0.0115 x [Cl-]<sub>ppm</sub> $\Rightarrow$ ~0.27 dB/m at 70 ppm chloride

---

## 3. Worked Example: CBD 0465 (F125)

From LYRA Phase 4:

| Quantity | Value | Source |
| -------- | ----- | ------ |
| P<sub>dB,scope</sub> | -24.1 dB | A-scope bed echo |
| *h*<sub>air</sub> | 853 m | Surface TWT = 5.69 $\mu$s |
| *h*<sub>ice</sub> | 460 m | Bed--surface TWT difference |
| *h*<sub>eff</sub> | 853 + 460/1.78 = 1111 m | |

**Step 1 - Absolute received power:**

$$P_R = -24.1 - 1 = -25.1 \text{ dBm}$$

**Step 2 - Geometric spreading:**

$$G_\text{spread} = 20\log_{10}\!\left(\frac{2.338}{1111}\right) = 20 \times (-2.677) = -53.5 \text{ dB}$$

**Step 3 - R₀ (neglecting dielectric loss):**

$$R_0 = P_R - P_T - G_\text{spread} = (-25.1) - (60) - (-53.5) = -31.6 \text{ dB}$$

**Step 4 - Dielectric correction** (assuming ~1.5 dB/100 m for 460 m column):

$$L_\text{diel} = 2 \times 1.5 \times 4.6 = 13.8 \text{ dB}$$

$$\boxed{R_{0,\text{corrected}} = -31.6 + 13.8 = -17.8 \text{ dB}}$$

This is consistent with the ASTRA survey-wide F125 mean of $-18.1$ dB. Values well below the seawater reference ($-0.77$ dB) indicate dielectric attenuation from saline or marine ice at the base of the Ross Ice Shelf.

<img width="1376" height="450" alt="diagram_4" src="https://github.com/user-attachments/assets/f8ba2512-3462-412e-9533-ce8641c1f89b" />


### Reference Value

Smooth ice over seawater: R₀ = -0.77 dB (Neal 1979). Values significantly below this indicate dielectric attenuation from saline ice, frozen marine ice, or other basal anomalies.

### Measurement Uncertainty

Total R₀ uncertainty: **$\pm\, 5$ dB** (Neal 1977, Section 6.3):
- $\pm\, 3.5$ dB from power measurement (CRT reading precision, calibration drift)
- $< 3$ dB from dielectric loss model (temperature profile uncertainty)



---

## 4. Determining the Attenuator Setting

### Background

The SPRI 60 MHz radar had a manually adjustable in-flight attenuator (20, 30, or 40 dB). The setting was **not recorded digitally** - it was a rotary switch. Knowing it is critical: a 10 dB error propagates directly into R₀.

### Method: Fresnel Surface Echo Comparison

Compare **measured** surface echo power to the **predicted** power from the radar equation, assuming a known surface reflectivity.

The Fresnel reflection coefficient for the air--ice interface:

$$R_\text{surface} = \left(\frac{n_\text{ice} - 1}{n_\text{ice} + 1}\right)^{\!2} = \left(\frac{0.78}{2.78}\right)^{\!2} = 0.0787$$

$$R_\text{surface}\;\text{(dB)} = 10\log_{10}(0.0787) = -11.0 \text{ dB}$$

The difference between predicted P_R (from known P_T, *G*, lambda, *h*<sub>air</sub>) and the observed A-scope reading gives the attenuator + calibration offset.

### F125 Confirmation: 40 dB

Confirmed through two independent methods:

1. **Fresnel surface echo method** (Frames 1--4 of TIFF 8400): measured surface echo yields attenuator = $39.6 \pm 0.7$ dB
2. **ESM Figure cross-check** (Neal PhD Figs 5.4a/b): attenuator scale markings at 40 dB for F125 segments - direct visual confirmation

> Frames 5+ are excluded from the Fresnel method due to a Y-axis calibration drift of ~200 px (~10 dB systematic error).

### Other Flights

40 dB is assumed for all 12 flights based on:
- Operator typically used 40 dB for open-ice-shelf surveys
- 20 dB would saturate; 30 dB would clip surface echo at low altitude
- Cross-flight consistency of *P*<sub>MB</sub> (~$-46$ dB) supports a uniform setting
- The $\pm\, 5$ dB total R₀ uncertainty already accounts for possible attenuator mis-identification

---

## 5. Determining Flight Altitude

### Method: Surface Echo Travel Time

Flight altitude is determined directly from the A-scope - no external altimeter record is used.

$$h_\text{air} = \frac{\text{TWT}_\text{surface}}{2} \times c_\text{air} = \frac{\text{TWT}_\text{surface}}{2} \times 300 \quad \text{[meters]}$$

### Typical Values

For the 1974--75 SPRI Ross Ice Shelf surveys:
- Survey altitude: 800--1000 m above the ice surface
- Surface TWT: 5.3--6.7 $\mu$s (corresponding to 795--1005 m)

### Ice Thickness

$$h_\text{ice} = \frac{\text{TWT}_\text{bed} - \text{TWT}_\text{surface}}{2} \times c_\text{ice}$$

The refractive index n<sub>ice</sub> = c<sub>air</sub>/c<sub>ice</sub> = 1.78 converts ice thickness to an equivalent air path for the geometric spreading correction:

$$h_\text{eff} = h_\text{air} + \frac{h_\text{ice}}{n_\text{ice}}$$

### Why Not Use a Separate Altimeter?

The SPRI aircraft had radar and barometric altimeters, but:
1. Those records are not digitized or paired to individual A-scope frames
2. The A-scope surface echo provides altitude at the exact moment of each pulse - no interpolation needed
3. Over ice shelves, surface elevation varies slowly, so per-pulse TWT is the most direct and reliable source

---

*Next: [[Running LYRA]] - commands, options, and troubleshooting*
