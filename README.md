# PulseHb: Reading Hemoglobin from a Face

### Reading Hemoglobin from a Face: Interpretable Contactless Estimation via Remote Photoplethysmography

**Vipendra Singh, Trishna Saikia, Anup Kumar Gupta, Puneet Gupta, and Pasi Liljeberg**

Indian Institute of Technology Indore, India · University of Turku, Finland

## Overview

**PulseHb** is a physiologically motivated and interpretable framework for estimating hemoglobin (Hb) concentration from facial RGB videos using remote photoplethysmography (rPPG). Unlike conventional rPPG approaches that combine RGB channels into a single pulse waveform, PulseHb preserves channel-specific pulsatile and baseline information to capture temporal dynamics and wavelength-dependent optical responses associated with Hb concentration.

The framework combines reliability-based facial region selection with multi-domain feature engineering and machine learning-based regression for contactless Hb estimation.

## Proposed Framework

<p align="center">
  <img src="assets/pulsehb_workflow.png" alt="Overview of the PulseHb framework for contactless hemoglobin estimation from facial RGB videos" width="100%">
</p>

<p align="center"><em>Overview of the proposed PulseHb framework.</em></p>

1. **Facial rPPG signal extraction:** Extract the forehead and cheek regions, divide them into 7 × 7 pixel blocks, and obtain block-wise RGB temporal signals.
2. **Reliable ROI block selection:** Select the block with the highest combined RGB spectral reliability score.
3. **Physiological signal decomposition:** Separate the selected RGB signals into pulsatile (AC) and baseline (DC) components.
4. **Multi-domain feature engineering:** Extract 66 amplitude, statistical, dynamic waveform, cross-channel, and Beer–Lambert-inspired optical features.
5. **Hemoglobin estimation:** Concatenate the extracted features and use machine learning regressors to estimate Hb concentration in g/dL.

*Note: The facial image in the workflow is AI-generated and does not represent any participant in the MCD-rPPG dataset.*

## Dataset and Evaluation

PulseHb is evaluated on the publicly available **MCD-rPPG dataset**, comprising 3,600 facial video recordings from 600 subjects, captured using three camera settings under rest and post-exercise conditions. Six regression models are evaluated using three temporal feature representations: 20-second chunks, aggregated window features, and full-recording features.

Evaluation uses five repetitions of subject-independent 5-fold cross-validation with inner subject-wise 3-fold cross-validation for hyperparameter selection.

## Key Results

Best-performing configuration (by MAE) for each camera:

| Camera | Feature strategy | Regression model | MAE (g/dL) ↓ | RMSE (g/dL) ↓ | PCC ↑ |
| --- | --- | --- | ---: | ---: | ---: |
| USB Video | Full | Random Forest | **1.230 ± 0.003** | 1.624 ± 0.005 | **0.299 ± 0.011** |
| Full HD | Chunks | Elastic Net | 1.245 ± 0.005 | 1.634 ± 0.006 | 0.254 ± 0.013 |
| Iriun | Chunks | Ridge | 1.280 ± 0.006 | **1.617 ± 0.007** | 0.294 ± 0.012 |

Results are reported as mean ± standard deviation across five repetitions. Feature importance and ablation analyses identify Beer–Lambert-inspired inter-channel optical ratios as the most informative features. Although PulseHb improves upon the mean-Hb baseline across all three cameras, correlation with reference Hb remains modest. Further independent validation is required before clinical use.

## Code Availability

The complete implementation, along with installation and usage instructions, will be made publicly available in this repository shortly.

## Citation

If you find this work useful in your research, please cite the following paper. The citation below is provisional and will be updated with the final publication details.

```bibtex
@article{10.1088/1361-6579/aecb13,
  author  = {Singh, Vipendra and Saikia, Trishna and Gupta, Anup Kumar and Gupta, Puneet and Liljeberg, Pasi},
  title   = {Reading hemoglobin from a face: interpretable contactless estimation via remote photoplethysmography},
  journal = {Physiological Measurement},
  year    = {2026},
  doi     = {10.1088/1361-6579/aecb13},
  url     = {https://doi.org/10.1088/1361-6579/aecb13}
}
```

## Contact

For questions regarding this work, please contact the corresponding author, Vipendra Singh (mscphd2303141018@iiti.ac.in).
