# Gaia DR3/DR4 1227155036451758208 (`WISE J141635.61+135935.0` / `TIC 310417927`)

**Independent Multi-Wavelength Verification & Deep Characterization**

> **Prior-Art Attribution:** This repository presents an independent multi-wavelength verification, photometric/spectroscopic cross-check, and orbital-kinematic characterization of the anomalous extreme warm-debris-disk K7–K8V star candidate first reported by **`@chiefofautism`** on December 12, 2026:
> - Thread start: [`x.com/chiefofautism/status/2131875326892429718`](https://x.com/chiefofautism/status/2131875326892429718)
> - Follow-up: [`x.com/chiefofautism/status/2131876974645608630`](https://x.com/chiefofautism/status/2131876974645608630)
> - Summary: [`x.com/chiefofautism/status/2131878225835970961`](https://x.com/chiefofautism/status/2131878225835970961)

---

## Executive Summary

**Gaia DR4 1227155036451758208** (`RA = 214.148460°`, `Dec = +13.993006°`, `l = 3.71°`, `b = +66.19°`) is a single (`RUWE = 0.981`), nearby (`d = 105.86 ± 0.11 pc` / `345 ly`) **K7–K8V** main-sequence star (`T_eff ≈ 4050–4190 K`, `G = 13.41 mag`) hosting an **extreme warm debris disk** (`L_IR / L_* = 1.7–2.3%`, `T_dust ≈ 197 K`, `R_dust ≈ 0.54 AU`) with a `3.0×` photospheric excess at WISE W3 (`19σ`) and a `24×` photospheric excess at WISE W4 (`14σ`).

While `@chiefofautism` correctly identified the extreme IR excess, multi-year optical variability, and high Galactic latitude (`b = +66.2°`) of this system, our independent reduction across **Palomar ZTF DR23**, **Gaia DR4**, **TESS Sector 50**, **GALEX AIS**, **AllWISE / NEOWISE-R**, and **DESI Legacy Imaging Surveys DR10** establishes:

1. **PSF-Cleaned Optical Variability Is Color-Correlated Reddening, Not Achromatic:**
   - The apparent `std_r = 0.111 mag` and extreme positive skewness (`+5.88`) in raw ZTF `zr` (`catflags = 0`) are driven by a **single corrupted frame at `MJD 59302.4169`** (`zr = 15.172 mag`, `chi = 10.94`, `sharp = +0.88`).
   - Removing `6` bad-PSF frames (`chi < 3`, `|sharp| < 0.3`) yields `std_r = 0.089 mag` (`skew = +0.019`).
   - Across `N_pairs = 312` same-night (`Δt ≤ 2.0 hr`) ZTF `zg`/`zr` pairs, brightness variations are tightly correlated (**Pearson `r = +0.970`**, `p = 6.5×10⁻¹⁹²`) with an **Orthogonal Distance Regression (ODR) slope `dr/dg = 0.788 ± 0.011`** (`d(g-r)/dg = +0.212 ± 0.011`): the star **reddens as it dims**, consistent with variable circumstellar extinction by large / gray-tilted dust grains (shallower than `R_V = 3.1` ISM `A_r/A_g ≈ 0.69`, steeper than achromatic `1.00`).
2. **Secular 2019–2021 Dimming Bowl & 2024+ Recovery:**
   - Median optical brightness dimmed by `+0.243 ± 0.008 mag` in `zg` (`+0.186 ± 0.010 mag` in `zr`, `+0.199 ± 0.014 mag` in `zi`) during 2019–2021 relative to 2024+, coinciding with the NEOWISE-R brightening/dimming bowl before recovering to a bright, bluer state in 2023–2025.
3. **Gaia DR4 Variability, Chromospheric Activity & TESS Sector 50 Reduction:**
   - Gaia DR4 classifies the star as `VARIABLE` (`phot_variable_score = 0.999984`, `prob_solarlike = 0.620`) with `P_rot = 5.622 d` (`f = 0.17786 d⁻¹`) and weak chromospheric activity (`ew_espels_halpha = -0.211 ± 0.100 nm`; Ca II IRT `activityindex = 0.01745 ± 0.00197`).
   - Direct reduction of `26.2 d` of TESS Sector 50 `10-min` FFI photometry (`TIC 310417927`) reveals a `P = 4.950 d` (`3.9 ppt` p2p, `FAP < 0.02`) rotational modulation in `TESS-SPOC PDCSAP` and a verified `2`-cadence intrinsic flare in `QLP KSPSAP` at `BTJD 2671.6405` (`+15.41 ppt`, `5.7σ`) and `2671.6613` (`+14.06 ppt`, `5.2σ`), completely absent from the `44"` neighbor control `TIC 310417929`.
4. **Old Thin-Disk Kinematics (Not a Young Moving Group Member):**
   - Full 6D Gaia DR4 kinematics (`RV = +0.49 ± 0.78 km/s`) give heliocentric `(U, V, W) = (+21.06, +1.10, -8.77) km/s` (`(U_LSR, V_LSR, W_LSR) = (+32.16, +13.34, -1.52) km/s`), placing the star in the **Galactic Thin Disk (`98.5%`**, Bensby et al. 2014 `TD/D = 0.0146`) and rejecting all canonical `<150 Myr` Young Moving Groups (`Δv > 32 km/s`, `χ² > 139`).
   - Quiescent `GALEX AIS NUV = 21.90 ± 0.42 mag` (`NUV - J = +10.84`) and ROSAT non-detection (`log(L_X / L_bol) < -3.0`) independently argue against pre-main-sequence youth, pointing instead to an **old or intermediate-age extreme warm debris disk** (consistent with a recent giant-impact / planetesimal collision cascade at `~0.5 AU`).
5. **Clean Point Source With `<3%` Mid-IR Contamination:**
   - DECaLS Legacy DR10 Tractor modeling resolves the target as a clean `PSF` source (`sep = 0.068"`) with `<3%` combined neighbor `W3` flux within `12"` and zero SIMBAD galaxies/QSOs within `108"`.

---

## Repository Contents

- `index.html` — Responsive, zero-dependency GitHub Pages research showcase & interactive figure viewer.
- `.nojekyll` — Disables Jekyll processing for direct static serving on GitHub Pages.
- `assets/` — Real multi-wavelength telescope/science figures (`*.png`) and clearly labeled artist concept renders (`render_*.jpg`).
- `data/` — Verified raw & derived datasets (`m1_report.txt`, `m1_finish_v2.txt`, `ztf_{g,r,i}.csv`, `gaia_dr4_source.csv`, `gaia_hits.json`, `simbad_5arcmin.json`, `tess_analysis_summary.json`, `sed_fit_v2.json`, `ls_dr10_tractor_30arcsec.json`).
