# Hitchhiker's guide for FESOM2.8 tuning: GM/Redi and critical slope on the CORE2 mesh

*Patrick Scholz, Sergey Danilov (AWI), November 2026.*
*Full reports (short report + long report with all ~630 figures) and the `namelist.oce` of the three settings: Zenodo, [doi:10.5281/zenodo.24588642](https://doi.org/10.5281/zenodo.24588642).*

This page summarises a tuning of the eddy parameterisation of **FESOM2.8** on the **CORE2 mesh**, made for a FESOM2.8-REcoM setup. The goal was to get back the ocean ventilation and deep-ocean state of FESOM2.1-2.6. That state was lost in 2.7/2.8: the Southern Ocean takes up too little CFC-11, the deep ocean warms, and the deep Indo-Pacific overturning reverses. The fix uses only namelist changes. 24 tuning runs ran 3 cycles each; the three best settings were then spun up for 20 cycles (1240 years).

**Constraints:** FESOM2.8 code, namelist changes only (no code changes), no `use_momix`, partial cells off.

---

## TL;DR: recommended settings

All three recommended settings change only `&oce_dyn` in `namelist.oce`. Everything else, including the GM/Redi depth decay `scaling_GMzexp=.true.`, stays at the 2.8 default.

```fortran
&oce_dyn
...
K_GM_max   = 1000.0     ! #1 (short spinups)  | #2 (long spinups): 800.0  | #3: 1250.0   (2.8 default: 1000.0)
ODM95_Scr  = 1.0e-2     ! critical slope for the neutral-slope taper                      (2.8 default: 0.2e-2)
Redi_Kmax  = 1500.0     ! #1                  | #2: 1500.0                | #3: 1750.0   (2.8 default: 0.0 = same as K_GM_max)
...
/
```

**Which one?**
* **Short spinups (3-5 cycles, up to about 300 years): <span>#</span>1 GM1000/Redi1500.** Over the first cycles it has the smallest bias (at cycle 3 the lowest RMS bias of all tuning runs, global mean +0.02 °C against PHC3), ventilation in the observed range and less Weddell Sea convection than <span>#</span>2. GM stays at the 2.8 default.
* **Long spinups (more than about 600 years, 10 cycles): <span>#</span>2 GM800/Redi1500.** Over 20 cycles it has the smallest drift and global mean bias, and above all the strongest and most stable AMOC and the Drake Passage transport closest to observations, while <span>#</span>1 and <span>#</span>3 cool slowly towards the state of FESOM2.6/2.1. The price is the deepest Weddell Sea convection of the three and a slightly warmer upper ocean.
* **<span>#</span>3 GM1250/Redi1750** is a second choice only: Weddell convection like <span>#</span>1, but the coldest ocean and the weakest AMOC and Drake Passage transport.

### Pros and cons of the three winners

Each setting after 3 cycles (the tuning runs) and after 20 cycles (the long spinup, 1240 years). After 3 cycles the ranking put <span>#</span>1 first; this holds for short spinups. Over long runs <span>#</span>2 is the more stable setting.

#### 🔵 <span>#</span>1 GM1000 / Redi1500, Scr = 1.0e-2: recommended for short spinups (3-5 cycles)

| | ✅ Pro | ⚠️ Con |
|---|---|---|
| **after 3 cycles** | • Lowest RMS temperature bias of the 24 tuning runs and the default: global RMS 0.59 °C, Southern Ocean 0.56 °C (default 0.67 / 0.72).<br>• Global drift practically zero (-0.002 °C per cycle); deep Weddell drift reduced from +0.16 to +0.02 °C per cycle.<br>• Ventilation matches the observations: CFC-11 0.54 Gmol in 1994 (Willey 0.55 ± 0.12); 6-7 % below OCIM in 2019.<br>• Only two namelist values change; GM stays at the default. Deep Indo-Pacific overturning restored (no reversed cell).<br>• Almost in density balance globally (sigma0 and sigma2 drift close to zero; default -0.007 / -0.009 kg/m³ per cycle). | • Weddell convection area three times the default (25 vs 7.8 x 10⁵ km²).<br>• Cools the Weddell Sea at 0-2000 m by 0.06-0.12 °C per cycle and the Indian Ocean at 700-2000 m by 0.08 °C per cycle; both still on the warm side, but not yet in balance.<br>• Labrador Sea drifts warmer than the default (+0.04 vs +0.02 °C per cycle). |
| **after 20 cycles** | • Less Weddell Sea convection than <span>#</span>2: September MLD3 Weddell mean 215 m, levels off after cycle 16.<br>• Weddell Sea closer to PHC3 than <span>#</span>2 (0-700 / 700-2000 m: -0.14 / -0.24 °C); smaller upper-ocean warm bias (+0.14 °C).<br>• Ventilation in the observed range: CFC-11 0.541 Gmol in 1994.<br>• GM at the 2.8 default; no numerical instability in 1240 years.<br>• Best choice for short spinups: at cycle 3 the smallest RMS bias of all tuning runs and the global mean closest to PHC3 (+0.02 °C; <span>#</span>2 +0.06, <span>#</span>3 -0.08 °C). | • Keeps cooling: global mean -0.32 °C against PHC3 at cycle 20 (as cold as 2.6.12 at its last cycle 8), heat loss still -0.08 W/m².<br>• AMOC (maximum 30-60°N) weakens from 16.4 (cycle 1) to 14.0 Sv; Drake Passage 109 Sv, back at the 2.8 default value.<br>• Cold intermediate Indian Ocean (-1.17 °C at 700-2000 m). |

#### 🟢 <span>#</span>2 GM800 / Redi1500, Scr = 1.0e-2: favourable for long spinups (more than about 600 years)

| | ✅ Pro | ⚠️ Con |
|---|---|---|
| **after 3 cycles** | • Best Weddell Sea temperature (RMS 0.39 °C) and the deep Weddell Sea in balance (-0.01 °C per cycle).<br>• Ventilation closest to OCIM at the end of the period (-1 % in 2019; +3 % vs Willey 1994); most Southern Ocean uptake.<br>• Smallest Indian Ocean drift of the top three (-0.05 °C per cycle).<br>• Strongest AMOC of the three (13.3 Sv at 26°N, cycle 3; observed about 17 Sv) and Drake Passage closest to observations (136 Sv; observed 134-173 Sv). | • Largest Weddell convection area of all candidates (30 x 10⁵ km², mixed layer to 4450 m).<br>• Fastest cooling of the upper 2000 m of the Weddell Sea (-0.09 to -0.13 °C per cycle): it crosses zero bias within one or two more cycles. This is how the FESOM2.1-2.6 regime started (growing convection, progressive cooling), a risk for a long spinup (see after 20 cycles).<br>• GM below the 2.8 default; upper ocean and deep Ross Sea salinity slightly worse than rank 1.<br>• Largest regional drifts of the three: the Labrador Sea gets saltier (+0.02 psu per cycle) and denser (+0.01 kg/m³ per cycle, sigma0), the Weddell and Ross Seas fresher - a risk for a long spinup (see after 20 cycles). |
| **after 20 cycles** | • Smallest drift: heat loss -0.06 W/m² at cycle 20 (<span>#</span>1 -0.08, <span>#</span>3 -0.10), global temperature change -0.008 °C per cycle.<br>• Smallest global mean temperature bias: -0.20 °C against PHC3 at cycle 20 (<span>#</span>1 -0.32, <span>#</span>3 -0.54 °C); Indian Ocean 700-2000 m -0.95 °C (<span>#</span>1 -1.17, <span>#</span>3 -1.48).<br>• Strongest and most stable AMOC (maximum 30-60°N): 15.4 Sv at cycle 20 (<span>#</span>1 14.0, <span>#</span>3 12.7 Sv), only -1.0 Sv in 20 cycles.<br>• Drake Passage transport closest to observations: 124 Sv (<span>#</span>1 109, <span>#</span>3 98 Sv; observed 134-173 Sv).<br>• Most and deepest ventilation: CFC-11 0.570 Gmol in 1994 (Willey 0.55 ± 0.12), 6-9 % more than <span>#</span>1 in every region; mean CFC-11 depth 894 m.<br>• Its Weddell convection levels off earliest (cycle 13); the deep Weddell Sea stays near PHC3 (-0.04 °C); North Atlantic intermediate waters closest to PHC3. | • Deepest Weddell Sea convection: September MLD3 Weddell mean 329 m (observed 125 m, <span>#</span>1 215 m), deepest point 1720 m, deeper than 1000 m in every September.<br>• Weakest Weddell pycnocline: density step 10-200 m 0.064 kg/m³ (<span>#</span>1 0.070; observed 0.14-0.15); Weddell Sea the coldest of the three (0-700 / 700-2000 m: -0.24 / -0.38 °C).<br>• Warmest upper ocean: 0-700 m +0.27 °C against PHC3 (<span>#</span>1 +0.14 °C).<br>• The only numerical instability (cycle 16, Antarctic shelf; that year was rerun with a time step of 1800 s).<br>• GM below the 2.8 default (800 instead of 1000). |

#### ⚪ <span>#</span>3 GM1250 / Redi1750, Scr = 1.0e-2: second choice

| | ✅ Pro | ⚠️ Con |
|---|---|---|
| **after 3 cycles** | • Ventilation in range (CFC-11 -2 % vs Willey) with the smallest convection area of the top three (21 x 10⁵ km²).<br>• Low bias (global 0.60, Southern Ocean 0.59 °C); slowest Weddell cooling at 0-700 m of the top three.<br>• Strongest Indo-Pacific deep cell of the three (8.9 Sv at 30°S) and about neutral in the Labrador Sea. | • Clear cold drift elsewhere: global -0.024 and Indian Ocean 700-2000 m -0.14 °C per cycle; the strongest long-term risk of the three.<br>• Weakest AMOC (12.3 Sv) and Drake Passage transport (115 Sv) of the three. |
| **after 20 cycles** | • Weddell convection like <span>#</span>1 (September MLD3 Weddell mean 203 m).<br>• Ventilation in the observed range: CFC-11 0.528 Gmol in 1994. | • Coldest ocean: global mean -0.54 °C against PHC3 at cycle 20 (colder than 2.6.12 and 2.1.1 at their last cycle 8), Indian Ocean 700-2000 m -1.48 °C, heat loss still -0.10 W/m².<br>• Weakest AMOC (12.7 Sv, maximum 30-60°N) and Drake Passage transport (98 Sv, below the 2.8 default). |

### Key numbers

**After 3 cycles** (tuning runs; cycle 3 of 3 × JRA55-do 1958-2019, mean over 1979-2019; drift = cycle 2 → 3; MOC = residual overturning):

| | 2.8 default | **<span>#</span>1 GM1000/Redi1500** | <span>#</span>2 GM800/Redi1500 | <span>#</span>3 GM1250/Redi1750 |
|---|---|---|---|---|
| T RMS bias vs PHC3, global / Southern Ocean [°C] | 0.67 / 0.72 | **0.59 / 0.56** | 0.60 / 0.57 | 0.60 / 0.59 |
| T drift per cycle, global / deep Weddell >2 km [°C] | +0.058 / +0.163 | **-0.002 / +0.017** | +0.005 / -0.010 | -0.024 / +0.024 |
| T drift per cycle, Indian Ocean 0.7-2 km [°C] | +0.043 | -0.077 | -0.051 | -0.140 |
| CFC-11 1994 [Gmol] (Willey 2004: 0.55 ± 0.12) | 0.46 | **0.54** | 0.57 | 0.54 |
| CFC-11 2019 vs OCIM2-48L | -22 % | -6 % | -1 % | -8 % |
| AMOC at 26°N [Sv] (RAPID about 17) | 11.8 | 12.9 | 13.3 | 12.3 |
| Indo-Pacific deep cell at 30°S [Sv] | 3.2 | 7.1 | 6.3 | 8.9 |
| Drake Passage [Sv] (observed 134-173) | 109 | 124 | 136 | 115 |
| Weddell area with Sep. MLD2 > 1000 m [10⁵ km²] | 8 | 25 | 30 | 21 |

**Cycle 3 → cycle 20** (long spinup of the winners; cycle means; the AMOC here is the maximum between 30°N and 60°N, which is 2-3 Sv larger than the 26°N value above):

| | Heat flux [W/m²] | Global mean T bias [°C] | AMOC max 30-60°N [Sv] | Drake Passage [Sv] | Weddell MLD3, Sep [m] | CFC-11 1994 [Gmol] |
|---|---|---|---|---|---|---|
| <span>#</span>1 GM1000/Redi1500 | -0.06 → -0.08 | +0.02 → -0.32 | 15.5 → 14.0 | 122 → 109 | 140 → 215 | 0.543 → 0.541 |
| <span>#</span>2 GM800/Redi1500 | -0.02 → -0.06 | +0.06 → -0.20 | 16.1 → 15.4 | 133 → 124 | 160 → 329 | 0.569 → 0.570 |
| <span>#</span>3 GM1250/Redi1750 | -0.22 → -0.10 | -0.08 → -0.54 | 14.8 → 12.7 | 113 → 98 | 143 → 203 | 0.537 → 0.528 |
| observed / reference | | 0 (PHC3) | (RAPID 26°N about 17) | 134-173 | 125 (de Boyer Montégut) | 0.55 ± 0.12 (Willey) |

*Weddell MLD3: September 2011-2019, 60-78°S, 60°W-20°E. The Drake Passage values of the two tables come from different diagnostics (cycle-3 table: 1979-2019 mean of the tuning metrics; long spinup: mean over the whole 62-year cycle) and differ by a few Sv.*

> ⚠️ **On current `main`:** the same namelist values reproduce the 2.8 results (checked: the global T RMS is identical to three decimals). In the tuning code, Redi follows the GM resolution scaling (historic behaviour, `Redi_resscal=.true.`). Do not set `Redi_resscal`: it only exists in the local tuning code.

![Trade-off overview of all runs](https://raw.githubusercontent.com/wiki/FESOM/fesom2/images/fesom2.8_tuning/overview_tradeoff.jpg)
*Trade-off overview of all tuning runs after 3 cycles (one point per run). The three recommended settings are highlighted.*

---

## 1. Setup

* **Model:** FESOM2.8, CORE2 mesh, zstar, KPP. Partial cells off. GM with depth decay (`scaling_GMzexp=.true.`) and without Ferreira vertical scaling (`scaling_Ferreira=.false.`, the 2.8 default). Redi on.
* **Forcing / spinup:** JRA55-do 1958-2019 (one cycle = 62 years). Tuning runs: 3 cycles (186 years), evaluated in cycle 3, mean over 1979-2019. Long spinup of the three winners: 20 cycles (1240 years).
* **Evaluation:**
  * T/S against PHC3, as RMS and drift per region and depth band
  * MOC and Drake Passage transport
  * winter mixed layer (MLD2, MLD3) and the Weddell Sea winter pycnocline
  * transient tracers: CFC-11, CFC-12 and SF6 in reruns of cycle 3 with tracers from 1958, compared with Willey et al. (2004) and OCIM2-48L
* **Runs:** 24 GM/Redi/Scr combinations and the 2.8 reference. In addition:
  * the three winners with CVMix-TKE
  * the three winners on `main` with and without MLE
  * 1240-year (20-cycle) spinups of the three winners, compared with the 496-year spinups of the 2.8 default, 2.6.12 and 2.1.1

## 2. What the knobs do

![Sensitivity schematic](https://raw.githubusercontent.com/wiki/FESOM/fesom2/images/fesom2.8_tuning/sensitivity_schematic.jpg)

| Knob | Effect |
|---|---|
| **Critical slope `ODM95_Scr`** 0.2e-2 → 1.0e-2 | The most effective single knob. At 0.2e-2 the taper switches GM and Redi off in the steep-isopycnal Weddell and Ross Seas, so the deep Southern Ocean warms and is poorly ventilated. At 1.0e-2, the deep Southern Ocean drift drops by about 75 %, and the CFC-11 deficit (1994, against Willey et al. 2004) shrinks from -17 % to -9 %. The gain saturates above about 0.6e-2. Cost: a larger convection area, deeper Ross Sea freshening and a weaker Weddell pycnocline. |
| **Redi above GM** (`Redi_Kmax` > `K_GM_max`) | Brings the ventilation into the observed range and restores the deep Indo-Pacific overturning. The convection area grows with the Redi/GM ratio, and more Redi weakens the Weddell pycnocline. |
| **GM amplitude `K_GM_max`** | Higher GM lowers the temperature bias but raises the salinity bias, and strengthens the Weddell pycnocline slightly. At GM ≥ 1500 (with Scr = 1.0e-2), the model overshoots into a cold drift: global down to -0.06 °C, Indian Ocean down to -0.21 °C per cycle. |
| **Depth decay off** (`scaling_GMzexp=.false.`) | Adds an almost constant extra cooling: about -0.04 °C per cycle globally and -0.08 °C per cycle in the Indian Ocean at 0.7-2 km. Southern Ocean CFC-11 increases by 6-12 %. At Scr = 1.0e-2 this turns into a cold drift with a higher bias, so it is **rejected**. |

## 3. The three recommended settings in maps (after 3 cycles)

<details><summary>Temperature bias at 1000 m, zonal mean in the Southern Ocean, Indo-Pacific MOC (click to open)</summary>

![Temperature bias 1000 m](https://raw.githubusercontent.com/wiki/FESOM/fesom2/images/fesom2.8_tuning/winners_temp_bias_1000m.jpg)
*Temperature bias against PHC3 at 1000 m (cycle 3, 1979-2019).*

![Zonal-mean temperature bias Southern Ocean](https://raw.githubusercontent.com/wiki/FESOM/fesom2/images/fesom2.8_tuning/winners_temp_zonmean_SO.jpg)
*Zonal-mean temperature bias, Southern Ocean.*

![Indo-Pacific MOC](https://raw.githubusercontent.com/wiki/FESOM/fesom2/images/fesom2.8_tuning/winners_ipmoc.jpg)
*Indo-Pacific overturning: the deep cell below 2000 m is reversed in the 2.8 default and restored in the three settings.*

![Bias table](https://raw.githubusercontent.com/wiki/FESOM/fesom2/images/fesom2.8_tuning/winners_bias_table.jpg)
*RMS bias per region and depth band. Top row: 2.8 default (absolute). Other rows: change relative to the default (blue = smaller).*
</details>

### Ventilation (transient tracers)

![CFC-11 inventory](https://raw.githubusercontent.com/wiki/FESOM/fesom2/images/fesom2.8_tuning/winners_cfc11_inventory.jpg)
*CFC-11 inventory against Willey et al. (2004) and OCIM2-48L.*

![CFC-11 vs OCIM](https://raw.githubusercontent.com/wiki/FESOM/fesom2/images/fesom2.8_tuning/winners_cfc11_vs_ocim.jpg)
*CFC-11 column inventory in 2019: OCIM2-48L, and model minus OCIM.*

## 4. Weddell Sea: winter mixed layer and pycnocline ⚠️

FESOM writes two density-criterion mixed-layer depths, which differ only in the threshold (`oce_ale_pressure_bv.F90`):
* **MLD2**: 0.125 kg/m³ (Levitus); MLD2 > 1000 m is used here as the measure of deep convection (convection area)
* **MLD3**: 0.03 kg/m³ (de Boyer Montégut / CMOR, the criterion of the observed MLD climatologies); use it when comparing with observations

![MLD2 September](https://raw.githubusercontent.com/wiki/FESOM/fesom2/images/fesom2.8_tuning/winners_MLD2_sep.jpg)
*September MLD2 after 3 cycles. Colour scale 0 to -3500 m.*

![MLD3 September](https://raw.githubusercontent.com/wiki/FESOM/fesom2/images/fesom2.8_tuning/winners_MLD3_sep.jpg)
*September MLD3 after 3 cycles. Colour scale 0 to -750 m.*

**After 3 cycles** the Weddell "convection patch" seen in MLD2 is mostly a deep, weakly stratified column under a ~200 m lid: in <span>#</span>2 the September climatology of MLD2 reaches 4451 m, that of MLD3 only 570 m.

**Over the long spinup this changes.** The winter mixed layer of the winners keeps deepening and spreading for 13-16 cycles before it levels off:
* deepest September MLD3 (climatology, Weddell box): about 500-570 m at cycle 3, then 1123 m (<span>#</span>1), 1720 m (<span>#</span>2) and 1073 m (<span>#</span>3) at cycle 20; in <span>#</span>2 at least one point is deeper than 1000 m in every September
* Weddell mean September MLD3: 215 / 329 / 203 m at cycle 20 against 125 m observed (2.8 default: 103-111 m)

The cause is a **too weak Weddell winter pycnocline**. The density step between 10 and 200 m is 0.14-0.15 kg/m³ in WOA23, about 0.10 in the 2.8 default and only 0.064-0.071 in the winners at cycle 20. Higher Redi and Scr = 1e-2 weaken it, while GM and TKE strengthen it. No setting reaches the observations, and the deepening occurs in every configuration, the 2.8 default included. This points to a shared, partly structural cause: numerical diapycnal mixing and vertical resolution at 100-300 m, no ice-shelf cavities, and the repeated forcing. A 3-cycle run only sees the onset of this process. **A simple indicator for future tuning is the growth of the Weddell September MLD2 over cycles 1-3** (winners about +330 m per cycle, 2.8 default about +55 m per cycle).

![Weddell mixed layer over the spinup](https://raw.githubusercontent.com/wiki/FESOM/fesom2/images/fesom2.8_tuning/longterm_mld_cycles.jpg)
*Antarctic winter mixed layer over the whole spinup: Weddell mean September MLD2 and MLD3 and the areas with MLD2 > 1000 m and MLD3 > 500 m south of 50°S (thin: single years, dots: cycle means).*

<details><summary>Pycnocline and MLD3 maps (click to open)</summary>

![Weddell pycnocline](https://raw.githubusercontent.com/wiki/FESOM/fesom2/images/fesom2.8_tuning/longterm_pycnocline.jpg)
*Weddell Sea September pycnocline: density step 10-200 m and MLD (0.125 kg/m³) per cycle of the long spinups, and the density step of all GM/Redi runs at cycle 3 (gold: WOA23).*

![MLD3 maps](https://raw.githubusercontent.com/wiki/FESOM/fesom2/images/fesom2.8_tuning/longterm_mld3_maps.jpg)
*September MLD3 of the 2.8 default and the three winners at cycles 1, 3, 6, 8 and 20 (the 2.8 default ends at cycle 8; its last slot shows the observed climatology).*
</details>

## 5. Alternatives tested on top of the winners

**CVMix-TKE instead of KPP** (FESOM2.8, everything else identical):
* The Weddell convection area drops by about 40 %, and the Weddell pycnocline is stronger.
* The global-**mean** upper-ocean bias gets much better (<span>#</span>2 nearly unbiased).
* However, the regional errors (RMS) grow, CFC-11 is 6-7 % lower, and the deep Weddell Sea drifts warmer again (+0.03 to +0.04 °C per cycle).
* TKE slows the growth of the Weddell mixed layer but does not remove it.
* The winners were tuned with KPP. With TKE they need their own tuning: `tke_c_k` (usable range about 0.1-0.3) and/or more Redi.

**Mixed-layer eddies (`use_mle`, Fox-Kemper et al. 2008/2011; `main` only, not in 2.8):**

![MLE schematic](https://raw.githubusercontent.com/wiki/FESOM/fesom2/images/fesom2.8_tuning/mle_schematic.jpg)

* The upper-ocean bias goes down in both mean and RMS: about -0.2 °C at 0-700 m, Southern Ocean RMS -0.024 to -0.036 °C.
* The cost is ventilation: CFC-11 is 5-7 % lower in 2019.
* The loss sits mainly at 200-1000 m in the mode- and intermediate-water formation zones: 34-55°S, North Pacific, Labrador Sea. Winter MLD2 there is shallower by about 20-30 % (Southern Ocean 45-55°S) and 11-14 % (North Atlantic and North Pacific).
* So MLE does not reduce the deep convection (it removes the MLD3 extremes, not the MLD2 convection). The likely mechanism is less subduction into the thermocline, but subduction rates were not computed.

## 6. Long-term spinup: 20 cycles (1240 years)

The three winners ran 20 cycles of JRA55-do 1958-2019. The references are the 496-year (8-cycle) spinups of the 2.8 default, 2.6.12 and 2.1.1, so comparisons with them are made at their last cycle 8. From cycle 4 on, the winners run with transient tracers and `l_mslp=.true.` (shaded in the figures).

![Heat and salt content](https://raw.githubusercontent.com/wiki/FESOM/fesom2/images/fesom2.8_tuning/longterm_heat_salt.jpg)

![AMOC 30-60N](https://raw.githubusercontent.com/wiki/FESOM/fesom2/images/fesom2.8_tuning/longterm_amoc.jpg)

![Drake Passage](https://raw.githubusercontent.com/wiki/FESOM/fesom2/images/fesom2.8_tuning/longterm_drake.jpg)

* **Quasi-equilibrium only in parts:** the upper ocean, the AMOC and the Weddell convection level off after 13-16 cycles. The deep ocean does not: the net heat loss is still -0.06 to -0.10 W/m² at cycle 20 and decays with an adjustment time of about 700 years, so a fully equilibrated deep ocean would need several thousand years more.
* **Heat:** the winners warm in cycles 1-2, change sign around cycle 3 and lose most heat around cycle 7. Global mean temperature against PHC3 at cycle 20: <span>#</span>2 -0.20 °C, <span>#</span>1 -0.32 °C (as cold as 2.6.12 at cycle 8), <span>#</span>3 -0.54 °C (colder than 2.6.12/2.1.1). The 2.8 default instead keeps warming (+0.31 °C at cycle 8). The deep Arctic warms in all runs (winners +1.4 to +1.5 °C at cycle 20, still rising).
* **AMOC (maximum 30-60°N):** it weakens in all three winners, least in <span>#</span>2: from 16.4 Sv in cycle 1 to 14.0 (<span>#</span>1), 15.4 (<span>#</span>2) and 12.7 Sv (<span>#</span>3) at cycle 20, about 0.03-0.05 Sv per cycle at the end. The 2.8 default stays at 14.0 Sv, 2.6.12/2.1.1 at 12.5-12.8 Sv (cycle 8).
* **Drake Passage:** cycle 20 means <span>#</span>2 124 Sv, <span>#</span>1 109 Sv, <span>#</span>3 98 Sv, still losing 0.2-0.4 Sv per cycle (2.8 default 105 Sv, 2.6.12/2.1.1 100 Sv at cycle 8; observed 134-173 Sv).
* **Drift by region and depth:** the Hovmöller diagrams show where the drift sits. Below 1000 m the global mean temperature bias at cycle 20 is <span>#</span>2 -0.32 °C, <span>#</span>1 -0.42 °C and <span>#</span>3 -0.63 °C; the 2.8 default instead drifts warm (+0.24 °C after 496 years). <span>#</span>2 is warmer than <span>#</span>1 below about 500 m in almost every basin and colder only in the Weddell and Ross Seas. The salinity drift is nearly the same in all three winners (about -0.04 psu below 1000 m). The vertical diffusivity shows the stronger convection of <span>#</span>2: at 500 m, years with an area-mean Kv above 1e-3 m²/s occur in 29 % of the years in the Weddell Sea (<span>#</span>1 6 %, <span>#</span>3 3 %) and in 22 % in the Southern Ocean (<span>#</span>1 12 %, <span>#</span>3 4 %).

![Temperature bias Hovmoeller](https://raw.githubusercontent.com/wiki/FESOM/fesom2/images/fesom2.8_tuning/longterm_hovmoeller_temp.jpg)
*Potential temperature bias against PHC3 over the whole spinup (annual means, area-weighted regional means; rows: Global and 10 regions). Columns: the three winners (1240 years), the 2.8 default (496 years) and the difference <span>#</span>2 - <span>#</span>1. Dotted lines: cycle boundaries.*

![Salinity bias Hovmoeller](https://raw.githubusercontent.com/wiki/FESOM/fesom2/images/fesom2.8_tuning/longterm_hovmoeller_salt.jpg)
*Same for the salinity bias against PHC3.*

![Vertical diffusivity Hovmoeller](https://raw.githubusercontent.com/wiki/FESOM/fesom2/images/fesom2.8_tuning/longterm_hovmoeller_Kv.jpg)
*Vertical diffusivity: log10 of the area-mean Kv (no climatology); last column log10(<span>#</span>2 / <span>#</span>1). Thin vertical stripes below the mixed layer are years with deep convection.*

* **Ventilation:** the global CFC-11 uptake peaks at cycle 6-7 and is only 1-2 % lower at cycle 20, so the cycle-3 ventilation result holds. The tracers restart from zero in 1958 of every cycle, so each cycle is one 1958-2019 uptake experiment under the ocean state of that cycle. Regionally the uptake first shifts towards the Weddell and Ross Seas and partly back after cycle 12; <span>#</span>2 takes up 6-9 % more than <span>#</span>1 in every region.
![Tracer inventories against the cycle](https://raw.githubusercontent.com/wiki/FESOM/fesom2/images/fesom2.8_tuning/longterm_tracer_inventory.jpg)
*Global and regional inventories of CFC-11, CFC-12 and SF6 in 1994 and 2019 against the cycle (cycle 3 = tracer reruns, cycles 4-20 = long spinups; cycle 4 of <span>#</span>2 and <span>#</span>3 left out, wrong tracer start). Dashed: OCIM2-48L; grey band: Willey et al. (2004); diamond: 2.8 default in cycle 3.*

![CFC-11 inventory 1958-2019 per cycle](https://raw.githubusercontent.com/wiki/FESOM/fesom2/images/fesom2.8_tuning/longterm_cfc11_timeseries.jpg)
*CFC-11 inventory 1958-2019 of every cycle overlaid, global and Southern Ocean, with OCIM2-48L and Willey et al. (2004).*

* **Lessons:** three cycles are too short to judge the drift (the winners change the sign of their heat flux in cycle 3, and their Weddell convection grows until cycle 13-16). The ranking of the winners changes with the spinup length: <span>#</span>1 is best over the first cycles, <span>#</span>2 over long runs.

## 7. Practical notes and caveats

* **Stock FESOM2.8 is enough:** only the namelist values above change. Do not copy `Redi_resscal` (see the note in the TL;DR).
* **Restarts for warm starts** (end of 2019) exist after 3 cycles and after 20 cycles for the three winners; ask the author.
* **Numerical stability:** <span>#</span>2 blew up once in 1240 years (cycle 16, model year 1981, a shallow Antarctic shelf point with sea-ice velocity 20 m/s). Rerunning that year with a time step of 1800 s instead of 2400 s passed the event; the rest of the spinup ran with 2400 s.
* **Transient tracers:** to get gas exchange, set `l_mslp=.true.`. In the long spinup the tracers start from zero in 1958 of every cycle, so each cycle is one 1958-2019 uptake experiment.
* The tuning applies to the CORE2 mesh with KPP. Other meshes, resolutions or mixing schemes need their own check.
* 2.1.1 and 2.6.12 ran with partial cells, which gives 0.9 % more ocean volume. Heat and salt content are therefore compared as anomalies.
* PHC3 is also the initial state, so all biases against PHC3 include the drift from initialisation.

### References
* Fox-Kemper, B., Ferrari, R. and Hallberg, R. (2008): Parameterization of mixed layer eddies. Part I. *J. Phys. Oceanogr.* 38.
* Fox-Kemper, B. et al. (2011): Parameterization of mixed layer eddies. III. *Ocean Modelling* 39.
* Willey, D. A. et al. (2004): Global oceanic chlorofluorocarbon inventory. *Geophys. Res. Lett.* 31.
* de Boyer Montégut, C. et al. (2004): Mixed layer depth over the global ocean. *J. Geophys. Res.* 109.
