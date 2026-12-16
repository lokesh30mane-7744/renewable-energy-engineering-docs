# CSTR Anaerobic Digester Sizing & Mass-Balance Framework

This document outlines core engineering parameters and mass-balance calculations for sizing **Continuous Stirred-Tank Reactor (CSTR)** anaerobic digesters operating on agricultural residues and energy crops.

## 1. Design Philosophy: Low Total Solids (7–10% TS)
Operating industrial agricultural-residue CSTR digesters at **7% to 10% Total Solids (TS)** inside the reactor prevents pump choking, reduces parasitic mixing power, improves mass transfer, and maximizes specific methane yield per ton of feedstock.

## 2. Core Sizing Equations

### A. Active Slurry Volume ($V_{slurry}$)
Determined by the daily volumetric feed rate ($Q$, in $\text{m}^3/\text{day}$) and target Hydraulic Retention Time ($\text{HRT}$, in days):

$$V_{slurry} = Q \times \text{HRT}$$

### B. Organic Loading Rate ($\text{OLR}$)
Measures the daily Volatile Solids ($\text{VS}$) fed per unit of active digester volume ($\text{kg VS}/\text{m}^3\cdot\text{day}$):

$$\text{OLR} = \frac{M_{feed} \times \text{TS}_{feed} \times \text{VS}_{feed}}{V_{slurry}}$$

* **Typical Design Range (Mesophilic, 37–39°C):** $2.0 \text{ to } 3.5 \text{ kg VS}/\text{m}^3\cdot\text{day}$ for pre-treated lignocellulosic feedstocks.
* **Target HRT:** $30 \text{ to } 45 \text{ days}$ depending on feedstock lignin content and pre-treatment intensity.

### C. Total Digester Volume ($V_{total}$)
Includes a **10% to 15% headspace allowance** above the working liquid level to accommodate foam, scum breakup, and biogas collection:

$$V_{total} = \frac{V_{slurry}}{0.88}$$

## 3. Typical Feedstock Yield Reference (Raw Biogas & CBG)

| Feedstock | Typical TS (%) | VS (% of TS) | Approx. CBG Yield (% of Fresh Weight) |
| :--- | :---: | :---: | :---: |
| Paddy Straw (Pre-treated) | 85–90% | 80–85% | ~9–10% |
| Corn Stover | 80–85% | 85–90% | ~7–8% |
| Hybrid Napier Grass (Ensiled) | 22–28% | 85–90% | ~4.5–5.5% |
| Fresh Cattle Dung | 16–20% | 75–80% | ~2.8–3.2% |
| Poultry Litter | 65–75% | 70–75% | ~2.0–2.5% |

## 4. Mixing & Scum Prevention Guidelines
For high-fiber feedstocks, combine three mixing zones to prevent floating crust formation:
1. **Side-entry propeller agitators** for bulk radial circulation.
2. **Bottom axial-flow/recirculation pumps** to prevent grit and sand settling.
3. **Top scum-breaking sprinkler ring** using recirculated digestate to wet and submerge floating fibers.
