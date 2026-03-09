# Glossary and References

---

## Glossary

| Term | Definition |
| ---- | ---------- |
| **A-scope** | Radar display mode: single pulse return, power vs. time |
| **CBD** | Counter Block Display — unique sequential identifier for each A-scope frame along a flight track |
| **CRT** | Cathode Ray Tube (the oscilloscope display screen photographed onto 35 mm film) |
| $D_\text{anchor}$ | Distance (px) from main bang to first x-grid line; constant within a TIFF |
| $h_\text{air}$ | One-way air-column height: aircraft altitude above ice surface |
| $h_\text{eff}$ | Effective propagation distance: $h_\text{air} + h_\text{ice} / n_\text{ice}$ |
| $h_\text{ice}$ | One-way ice thickness |
| $L_\text{diel}$ | Two-way dielectric absorption loss through the ice column |
| **Main bang** | Transmitted pulse leaking into receiver; defines $t = 0$ for all travel times |
| **MDS** | Minimum Detectable Signal ($-101$ dBm at 14 MHz BW) |
| **NF** | Noise floor ($-60$ dB relative on the A-scope CRT) |
| $R_0$ | Basal reflection coefficient (dB); specular ice/seawater reference = $-0.77$ dB |
| **RIGGS** | Ross Ice Shelf Geophysical and Glaciological Survey (1973--78); provides independent $h_\text{ice}$ from seismic and 35 MHz radar |
| **SNR** | Signal-to-noise ratio (peak power minus noise floor, in dB) |
| **TIFF** | Scanned film reel segment; each TIFF typically contains 12--13 A-scope frames |
| **TWT** | Two-way travel time ($\mu$s from main bang to echo and back) |
| $y_\text{ref}$ | Y-pixel corresponding to a known dB level (calibration anchor for the power axis) |

---

## Key References

**Neal, C. S. (1977).** *Radio echo studies of the Ross Ice Shelf.* PhD thesis, University of Cambridge.
> Primary source for all system parameters, calibration constants, and saline ice physics. Table 1.1 provides the instrument specifications used throughout LYRA.

**Neal, C. S. (1979).** The dynamics of the Ross Ice Shelf revealed by radio echo-sounding. *Journal of Glaciology*, 24(90), 295--307.
> Confirms $20\log_{10}$ radar equation for specular reflections and establishes the $R_0 = -0.77$ dB seawater reference value.

**Millar, D. H. M. (1981).** *Radio echo layering in polar ice sheets.* PhD thesis, University of Cambridge.
> $G_\text{two-way} = 21.4$ dB $= 2 \times 10.7$ dB; $c_\text{ice} = 168$ m/$\mu$s.

**Schroeder, D. M. et al. (2021).** Archival radar data and the future of ice sheet research.
> Documents 70 dB dynamic range for the A-scope display system.

**Bentley, C. R., Clough, J. W., Jezek, K. C. & Shabtaie, S. (1979).** Ice-thickness patterns and the dynamics of the Ross Ice Shelf, Antarctica. *Journal of Glaciology*, 24(90), 287--294.
> RIGGS survey results; Table 5 provides $h_\text{ice}$ from seismic ($\pm 10$ m) and 35 MHz radar for 88 stations. RIGGS II (1974--75) is contemporaneous with SPRI flights F125/F126.

**Jezek, K. C. & Bentley, C. R. (1983).** Field studies of bottom crevasses in the Ross Ice Shelf, Antarctica. *Journal of Glaciology*, 29(101), 157--167.
> Independent derivation of $R_0$ from the same SPRI 60 MHz A-scope data; provides cross-validation for LYRA results.

---

*Back to [[Home]]*
