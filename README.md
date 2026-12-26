# Electrostatic Field Shielding Simulation for UHV Brazed Joints

This component implements the 2D computational modeling and logarithmic electric field intensity mapping $\(\ln(E)\)$ to confirm **electrostatic joint shielding** across the ultra-high vacuum (UHV) brazed interfaces. It evaluates high-field concentration zones at the active electrode tips against interior Faraday attenuation, verifying that external feedthrough welds remain protected from parasitic field emission under $+50.0\ \mathrm{kV}$ operation.

## 📊 Visual Output

The script renders a high-resolution (300 DPI) 2D filled contour heatmap (*Figure S. III. 9*) over the $(z, r)$ domain bounded between $\ln(E) = 4.8$ and $10.04$:
* **Active High-Field Peaks:** Resolves the Rogowski throat rim peak ($\ln(E) = 10.04$ at $z = 0\ \mathrm{mm}$, $r = \pm 0.932\ \mathrm{mm}$), the symmetric throat center cancellation null ($\ln(E) \approx 6.44$), and the Morin focal apex $P$ peak ($\ln(E) = 9.70$ at $z = d_{\mathrm{gap}}$, $r = \pm 0.2154\ \mathrm{mm}$).
* **Cathode & Anode Shielded Welds:** Confirms low field intensities at the grounded cathode rear plane joint ($\ln(E_{\mathrm{weld}}) \approx 6.1$ at $z = -15.0\ \mathrm{mm}$) and the $+50\ \mathrm{kV}$ eccentric rear shoulder joint ($\ln(E_{\mathrm{weld}}) \approx 6.4$), preventing parasitic emission.
* **Hollow Faraday Cavity Attenuation:** Visualizes the electrostatic field drop-off inside the hollow Morin anode cavity and solid Rogowski cathode body ($\ln(E) \sim 5.0 - 6.8$).

## 🛠️ Technical Details & Specifications

* **Mathematical Foundations:** Computes vectorial field superposition along the divergent Rogowski nozzle flare combined with the Morin focal apex field $\(E_{\mathrm{peak}} \propto \exp(9.70)\)$, applying spatial attenuation masks (`cavity_atten`) inside the hollow anode and solid cathode interiors over a $320 \times 220$ meshgrid.
* **Core Dependencies:** `numpy`, `matplotlib`.
* **Execution Paradigm:** Generates a publication-ready contour plot at 300 DPI using `matplotlib.pyplot.contourf` with custom annotations and callout markers.

## 🚀 Quick Start

1. Ensure you have the dependencies installed:
   ```bash
   pip install numpy matplotlib
   ```

2. Run the computational script:
   ```bash
   python uhv_brazing_field_shielding.py
   ```

## ⚖️ Legal Notice & Institutional Disclaimer

### Copyright & Intellectual Property
**Second Edition: Expanded and Revised**
© 2026, Javier Hidalgo Fernández. All rights reserved.
**ISBN:** 979-81-5319-284-0 
**D.L.:** CO 2406-2026

Without the written authorization of the copyright holder, the reproduction of this work, in whole or in part, is strictly prohibited. This explicitly includes the extraction, isolation, translation, or reuse for commercial purposes of the all-original Python source code scripts, and technical illustrations.

### Institutional Disclaimer & Academic Independence Statement
This academic work is an independent development that builds upon the public solution to the “Week 15: Maximal gravity” problem authored by David Morin (Department of Physics, Harvard University) on December 23, 2002. The simulations and adaptations to the electric field presented herein were designed, coded, and executed independently using Python, without the intervention of the original author.  This publication is an independent academic endeavor and is not affiliated with, sponsored by, or endorsed by David Morin or Harvard University.

### Digital Registry & Indexing
This volume and its associated technical supplements are officially registered in the **Safe Creative** international copyright registry under the verification tracking code: `2612208007842`. 

In strict compliance with global Open Science paradigms, the preliminary research manuscripts, source datasets, and executable computational models linked to this monograph are permanently archived and indexed for scholarly review across international scientific repositories, including **Zenodo (CERN)** and the **ResearchGate Scientific Network**.

* **Zenodo (CERN):** *https://zenodo.org/search?q=metadata.creators.person_or_org.name%3A%22Hidalgo%20Fern%C3%A1ndez%2C%20Javier%22&l=list&p=1&s=10&sort=bestmatch*

* **ResearchGate:**
*https://www.researchgate.net/profile/Javier-Hidalgo-Fernandez-2*

## 📄 Open-Source Code License

The computational Python source code contained in this repository is distributed openly under the **Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International License (CC BY-NC-ND 4.0)**.

Under the explicit legal provisions of this Creative Commons framework:
* **Attribution (BY):** You must give appropriate credit, provide a link to the license, and indicate if changes were made.
* **Non-Commercial (NC):** You may not use this material or the underlying source code for commercial purposes, commercial distributions, or direct financial gain.
* **No-Derivatives (ND):** If you remix, transform, or build upon the material, you may not distribute the modified material or derivative source code.
