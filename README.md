<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img src="assets/header-light.svg" width="100%" alt="Saiful Islam Mahin, EEE undergraduate at University of Asia Pacific. A three-phase current recording with a fault and breaker trip, and a 16-QAM constellation blurred by turbulence.">
</picture>

Third-year EEE undergraduate at the University of Asia Pacific (CGPA 3.96) and research assistant at the Wireless Communication and Artificial Intelligence Lab (WiComAI).
I use machine learning on two physical systems: transmission-line protection and free-space optical links.
Three conference papers in 2026, two as first author.

<p>
<a href="https://www.researchgate.net/profile/Saiful-Mahin"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/link-researchgate-dark.svg"><img src="assets/link-researchgate-light.svg" height="32" alt="ResearchGate"></picture></a>
<a href="https://www.linkedin.com/in/saifulislammahin32"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/link-linkedin-dark.svg"><img src="assets/link-linkedin-light.svg" height="32" alt="LinkedIn"></picture></a>
<a href="https://www.kaggle.com/saifulislammahin"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/link-kaggle-dark.svg"><img src="assets/link-kaggle-light.svg" height="32" alt="Kaggle"></picture></a>
<a href="mailto:mahinss399@gmail.com"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/link-email-dark.svg"><img src="assets/link-email-light.svg" height="32" alt="Email"></picture></a>
</p>

## Current research focus

Both areas are work in progress.

<table>
<tr>
<td width="50%" valign="top">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/grid-dark.svg">
  <img src="assets/grid-light.svg" width="100%" alt="Line fed by an inverter at one end and the grid at the other, with a fault and an estimated range around its location">
</picture>
<h3>Protection for inverter-rich grids</h3>
<p>Physics-guided fault protection and localization for transmission lines in grids with many inverter-based resources and realistic measurement error.</p>
<p><sub>Graph neural networks, conformal prediction, circuit-law verification</sub></p>
</td>
<td width="50%" valign="top">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/fso-dark.svg">
  <img src="assets/fso-light.svg" width="100%" alt="Free-space optical link where a building blocks the direct path and an optical reflecting surface redirects the beam to the receiver">
</picture>
<h3>Blind AMC and optical IRS for 6G FSO</h3>
<p>Uncertainty-aware modulation classification and adaptive control of optical reflecting surfaces under turbulence and misalignment.</p>
<p><sub>Automatic modulation classification, optical IRS, free-space optics</sub></p>
</td>
</tr>
</table>

## Publications

| Paper | Venue | Role | Domain | Links |
| :-- | :-- | :-- | :-- | :-- |
| [**PIRAM-Net: Multi-View Learning for Blind Modulation Recognition in Free-Space Optical Channels**](https://www.researchgate.net/publication/419662039_PIRAM-Net_Multi-View_Learning_for_Blind_Modulation_Recognition_in_Free-Space_Optical_Channels)<br>98.83 ± 0.12% accuracy and 0.9883 macro-F1 over five seeds | IEEE ICCIT 2026 | First author | FSO | [Slides](https://www.researchgate.net/publication/419659372_PIRAM-Net_Multi-View_Learning_for_Blind_Modulation_Recognition_in_Free-Space_Optical_Channels_Presentation_Slides)<br>Xplore [TBD] |
| [**Blind Modulation Format Identification in FSO Communication Using Two-Stage Hybrid CNN**](https://www.researchgate.net/publication/419864756_Blind_Modulation_Format_Identification_in_FSO_Communication_Using_Two-Stage_Hybrid_CNN)<br>87.5% accuracy at 1.62 ms inference, on 115,200 images up to 256-PSK/QAM | IEEE ICCIT 2026 | Second author | FSO | Xplore [TBD] |
| [**Dual-Localizer Fusion for Joint Transmission-Line Fault Diagnosis and Along-Line Localization**](https://www.researchgate.net/publication/419128790_Dual-Localizer_Fusion_for_Joint_Transmission-Line_Fault_Diagnosis_and_Along-Line_Localization) | ICRPSET 2026 | First author | Power systems | [Slides](https://www.researchgate.net/publication/419232756_Dual-Localizer_Fusion_for_Joint_Transmission-Line_Fault_Diagnosis_and_Along-Line_Localization_ICRPSET_2026_Presentation)<br>Xplore [TBD] |

## Hardware and code

Circuit and PCB projects: ThermoGuard Delta PCB, SENTINEL-A, the SmartCross S6-Mini adaptive traffic controller, and footstep power generation. Design files are not public yet.

- [Solar power prediction](https://github.com/mahins32/Solar-ML-Project): random forest on weather and sun-angle data, R² 0.82 on the test set against 0.72 for linear regression.
- [Movie recommender](https://github.com/mahins32/Movie-Recommendation-System): content-based recommendations over about 9,700 MovieLens titles, with a Streamlit app.

## Technical stack

| | |
| :-- | :-- |
| ML and scientific computing | Python, PyTorch, scikit-learn, NumPy, pandas, Matplotlib, Seaborn |
| Power and optical simulation | MATLAB, Simulink, Simscape Electrical |
| Hardware and PCB | KiCad, LTspice, Proteus, Arduino |
