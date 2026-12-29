<p><picture><source media="(max-width: 600px)" srcset="assets/header-phone.svg"><img src="assets/header.svg" width="100%" alt="Saiful Islam Mahin. Reliable machine and deep learning for laser links and power grids. EEE undergraduate, University of Asia Pacific."></picture></p>

Third-year EEE undergraduate at the University of Asia Pacific and research assistant at the Wireless Communication and Artificial Intelligence Lab (WiComAI).
I use machine learning and deep learning to make two physical systems more reliable: free-space optical (FSO) links for 6G and transmission-line protection.
Three conference papers in 2026, two as first author.

<p>
<a href="https://www.researchgate.net/profile/Saiful-Mahin"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/link-researchgate-dark.svg"><img src="assets/link-researchgate-light.svg" height="32" alt="ResearchGate"></picture></a>
<a href="https://www.linkedin.com/in/saifulislammahin32"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/link-linkedin-dark.svg"><img src="assets/link-linkedin-light.svg" height="32" alt="LinkedIn"></picture></a>
<a href="https://www.kaggle.com/saifulislammahin"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/link-kaggle-dark.svg"><img src="assets/link-kaggle-light.svg" height="32" alt="Kaggle"></picture></a>
<a href="mailto:mahinss399@gmail.com"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/link-email-dark.svg"><img src="assets/link-email-light.svg" height="32" alt="Email"></picture></a>
</p>

## Featured projects

Four open projects on keeping laser links reliable, tested with measured fading and real satellite cloud images. The graphics replay results from each repository.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/monsoonlink-dark.svg">
  <img src="assets/monsoonlink-light.svg" align="left" width="410" alt="One monsoon day over Bangladesh with real clouds: two laser links move between eight sites and work 70% of the day, against 23% for two fixed sites, while radio fills the gaps">
</picture>
<h3><a href="https://github.com/mahins32/monsoonlink-bangladesh">MonsoonLink: lasers through the monsoon</a></h3>
<p>Moves two satellite laser links between eight sites in Bangladesh before clouds arrive, with radio as backup.</p>
<p><b>Laser works 82% of the monsoon, against 58% for two fixed sites</b> (simulated on six monsoons of real clouds, 6 dB cloud loss allowed)<br>
<a href="https://github.com/mahins32/monsoonlink-bangladesh">Code</a> · <a href="https://github.com/mahins32/monsoonlink-bangladesh/blob/main/report/monsoonlink_report.pdf">Report</a> · <a href="https://github.com/mahins32/monsoon-aware-optical-ground-stations">Earlier version</a></p>
<br clear="both">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/floor-dark.svg">
  <img src="assets/floor-light.svg" align="left" width="410" alt="Eight seconds of measured laser power with the predicted safe floor below it and the few misses circled">
</picture>
<h3><a href="https://github.com/mahins32/fso-safe-power-floor">Safe power floors for laser links</a></h3>
<p>Predicts the power a link can count on milliseconds ahead, and tests simulated margins on real links.</p>
<p><b>Miss rate of 5.0% to 5.2% in all 84 test cases, for a 5% target</b><br>
<a href="https://github.com/mahins32/fso-safe-power-floor">Code</a> · <a href="https://github.com/mahins32/fso-safe-power-floor/blob/main/report/safe_power_floor_report.pdf">Report</a></p>
<br clear="both">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/price-dark.svg">
  <img src="assets/price-light.svg" align="left" width="410" alt="Twelve seconds of a measured laser link: the chosen speed follows the power and the share of lost data settles under the 5% limit">
</picture>
<h3><a href="https://github.com/mahins32/fso-risk-controlled-modulation">Risk-controlled adaptive modulation</a></h3>
<p>Picks the transmission speed when channel feedback arrives late, by putting a price on lost data.</p>
<p><b>Kept the 5% loss limit in 99% of 224 test cases, with 83% of the ideal throughput</b><br>
<a href="https://github.com/mahins32/fso-risk-controlled-modulation">Code</a> · <a href="https://github.com/mahins32/fso-risk-controlled-modulation/blob/main/report/risk_controlled_modulation_report.pdf">Report</a></p>
<br clear="both">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/mirrors-dark.svg">
  <img src="assets/mirrors-light.svg" align="left" width="410" alt="Test flips on a panel of 256 mirrors, and a fault map that sharpens until all 12 broken mirrors are found">
</picture>
<h3><a href="https://github.com/mahins32/optical-irs-fault-finder">Broken mirror finder for optical IRS</a></h3>
<p>Finds failed mirrors on an optical surface from received power alone, while the link keeps carrying data.</p>
<p><b>97% of faults found after 2 seconds, over 300 simulated panels with measured fading</b><br>
<a href="https://github.com/mahins32/optical-irs-fault-finder">Code</a> · <a href="https://github.com/mahins32/optical-irs-fault-finder/blob/main/report/irs_fault_finder_report.pdf">Report</a></p>
<br clear="both">

## Current research focus

Two open problems I am working on now.

<table>
<tr>
<td width="50%" valign="top">
<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/grid-phone-dark.svg">
  <source media="(max-width: 600px)" srcset="assets/grid-phone-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/grid-dark.svg">
  <img src="assets/grid-light.svg" width="100%" alt="A nine-bus test grid with two inverters: a fault strikes, the faulted line opens and the estimated range narrows">
</picture>
<h3>Protection for inverter-rich grids</h3>
<p>Finding the faulted line and locating the fault with graph neural networks and conformal prediction, in grids with many inverter-based resources.</p>
<p><b>Core gap:</b> inverters keep fault current small, which weakens classic relays, and engineers cannot yet trust a neural network to open a breaker.</p>
</td>
<td width="50%" valign="top">
<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/fso-phone-dark.svg">
  <source media="(max-width: 600px)" srcset="assets/fso-phone-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/fso-dark.svg">
  <img src="assets/fso-light.svg" width="100%" alt="A laser link around a building over an optical reflecting surface, with the receiver naming one of nine modulation formats">
</picture>
<h3>Blind AMC and optical IRS for 6G FSO</h3>
<p>Uncertainty-aware recognition of nine modulation formats, BPSK to 256-QAM, with Transformers, on laser links steered by an optical IRS.</p>
<p><b>Core gap:</b> the receiver is not told which format is sent, and turbulence and misalignment blur dense formats until they look alike.</p>
</td>
</tr>
</table>

## Publications

| Paper | Venue | Role | Domain | Links |
| :-- | :-- | :-- | :-- | :-- |
| [**PIRAM-Net: Multi-View Learning for Blind Modulation Recognition in Free-Space Optical Channels**](https://www.researchgate.net/publication/419662039_PIRAM-Net_Multi-View_Learning_for_Blind_Modulation_Recognition_in_Free-Space_Optical_Channels)<br>98.83 ± 0.12% accuracy and 0.9883 macro-F1 over five seeds | IEEE ICCIT 2026 | First author | FSO | [Paper](https://www.researchgate.net/publication/419662039_PIRAM-Net_Multi-View_Learning_for_Blind_Modulation_Recognition_in_Free-Space_Optical_Channels) |
| [**Blind Modulation Format Identification in FSO Communication Using Two-Stage Hybrid CNN**](https://www.researchgate.net/publication/419864756_Blind_Modulation_Format_Identification_in_FSO_Communication_Using_Two-Stage_Hybrid_CNN)<br>87.5% accuracy at 1.62 ms inference, on 115,200 images up to 256-PSK/QAM | IEEE ICCIT 2026 | Second author | FSO | [Paper](https://www.researchgate.net/publication/419864756_Blind_Modulation_Format_Identification_in_FSO_Communication_Using_Two-Stage_Hybrid_CNN) |
| [**Dual-Localizer Fusion for Joint Transmission-Line Fault Diagnosis and Along-Line Localization**](https://www.researchgate.net/publication/419128790_Dual-Localizer_Fusion_for_Joint_Transmission-Line_Fault_Diagnosis_and_Along-Line_Localization) | ICRPSET 2026 | First author | Power systems | [Paper](https://www.researchgate.net/publication/419128790_Dual-Localizer_Fusion_for_Joint_Transmission-Line_Fault_Diagnosis_and_Along-Line_Localization) |

## More code and hardware

- [MT-AttCNN-BiLSTM](https://github.com/mahins32/MT-AttCNN-BiLSTM_PROTECT90): one network for transmission-line fault type and location, on the PROTECT90 dataset.
- [HaiFormer-6G](https://github.com/mahins32/HaiFormer-6G): a graph and transformer framework for 6G network management, on GÉANT backbone traffic.
- [Solar power prediction](https://github.com/mahins32/Solar-ML-Project): random forest on weather and sun-angle data, R² 0.82 on the test set against 0.72 for linear regression.
- [Movie recommender](https://github.com/mahins32/Movie-Recommendation-System): content-based recommendations over about 9,700 MovieLens titles, with a Streamlit app.
- **Circuits and PCBs:** ThermoGuard Delta PCB, SENTINEL-A, the SmartCross S6-Mini adaptive traffic controller, and footstep power generation. Design files are not public yet.

## Technical stack

| Area | Tools and methods |
| :-- | :-- |
| Deep learning models | CNN, BiLSTM, GRU, attention, Transformer, graph neural networks |
| Methods | Multi-task learning, multi-view fusion, two-stage hybrid networks, conformal prediction for uncertainty |
| ML and scientific computing | Python, PyTorch, PyTorch Geometric, TensorFlow/Keras, scikit-learn, NumPy, pandas, Matplotlib, Seaborn |
| Power and optical simulation | MATLAB, Simulink, Simscape Electrical |
| Hardware and PCB | KiCad, LTspice, Proteus, Arduino |
