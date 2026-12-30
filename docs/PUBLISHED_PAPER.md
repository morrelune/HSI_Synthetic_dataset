# Published Paper Record

**Language:** [English](PUBLISHED_PAPER.md) · [한국어](PUBLISHED_PAPER_KO.md)

## Bibliographic information

- Korean title: 전면 시점에서의 파장별 산란 특성 모델링을 통한 도메인 갭 저감형 초분광 안개 합성 데이터셋 생성 연구
- English title: Research on Generating a Domain Gap Reduction Hyperspectral Fog Synthesis Dataset through Modeling Wavelength-Specific Scattering Characteristics from a Frontal View
- Authors: JungEun Park, Seokhaeng Heo, Yongjin Jo, Hyewon Bang, and Sungho Kim
- Journal: Journal of The Institute of Electronics and Information Engineers
- Volume and issue: Vol. 63, No. 10
- Publication date: October 2026
- Pages: 1297–1310
- DOI: [10.5573/ieie.2026.63.10.29](https://doi.org/10.5573/ieie.2026.63.10.29)

The paper is the published reference for the research described below.

## Research objective

The study addresses the domain gap between real and synthetic hyperspectral haze. RGB-style synthesis does not sufficiently model wavelength-dependent scattering, while paired real hazy/clean HSI acquisition is difficult to scale. The proposed framework therefore estimates physical haze characteristics from front-view HSI observations and uses them to generate spatial–spectral synthetic haze.

## Published pipeline

1. Acquire paired hazy/clean HSI scenes using a SPECIM ImSpector V10E line-scan hyperspectral camera.
2. Use 519 contiguous bands covering approximately 400–1,000 nm.
3. Estimate wavelength-dependent airlight from a black velvet controlled target.
4. Estimate the spatial haze distribution using a lower-percentile variant of the dark channel prior.
5. Estimate wavelength-dependent transmission from corresponding hazy/clean spectra.
6. Combine the spatial and spectral components into a 3D spatial–spectral transmission or haze template.
7. Apply multi-scale smoothing to reduce high-frequency estimation artifacts while preserving haze structure.
8. Vary the extinction/density coefficient to synthesize multiple haze concentrations.
9. Compare real and synthetic haze spectrally and statistically, then evaluate downstream dehazing generalization on real haze.

## Published dataset and evaluation design

- 12 clean vegetation backgrounds were used for the downstream synthesis experiment.
- The experiment combined 7 real haze templates, 4 rotation angles, and 3 density scales (0.5, 1.0, and 1.7).
- The resulting paired data were split into 672/168/168 train/validation/test pairs without overlapping clean backgrounds.
- Generalization was evaluated on 6 real haze scenes not used for training.
- Five dehazing models were compared: FFANet, AACNet, SGNet, HDMba, and U-Net.

## Published results

### Spectral similarity

The min–max-normalized ROI spectral profiles of real and synthesized haze achieved a **Spectral Correlation of 0.9347**.

### Pixel-distribution similarity

The proposed method was closer to the real HSI pixel distribution than Option A and Option B for the reported Wasserstein-1, Fréchet distance, MMD², and covariance Frobenius norm comparisons. The reported proposed-method values were:

| Metric | Proposed |
|---|---:|
| Wasserstein-1 | 0.0384 |
| Fréchet distance | 1.3789 |
| MMD² | 0.3989 |
| Covariance Frobenius norm | 0.7123 |

### Real-haze dehazing evaluation

Lower values are better for both reported metrics. The five-model averages were:

| Synthesis setting | Average `SAM_ref` | Average `W1_ref` |
|---|---:|---:|
| Proposed | 0.2418 | 0.0435 |
| Option A | 0.2616 | 0.0448 |
| Option B | 0.2806 | 0.0470 |

The paper reports that the proposed setting reduced average `SAM_ref` by approximately 7.6% and 13.8% relative to Options A and B, and reduced average `W1_ref` by approximately 2.9% and 7.4%, respectively.

## Published figure sources

- `figures/paper_fig1_overview.png` is the original overview image corresponding to Figure 1, the overall framework.
- `figures/paper_fig5_density_sweep.png` is a cropped reproduction of Figure 5, the density-controlled synthesis result.

Both images are taken from the published paper and are provided with attribution to the paper and its official DOI. The paper remains the canonical source for the complete figures, captions, and interpretation.
