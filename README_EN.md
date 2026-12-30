# Synthetic HSI Dehazing Pipeline

**Language:** [한국어](README.md) · [English](README_EN.md)

> Summary of the published paper and its reported figures.

## Public scope

This is a documentation-only repository. It contains a paper-level description
of the method, reported results, and attributed paper figures. It does not
distribute source code, HSI payloads, private data, checkpoints, credentials,
or internal experiment files. The numerical values in this repository are
transcribed from the published paper; they are not newly recomputed here.

This project has a published paper:

> **Research on Generating a Domain Gap Reduction Hyperspectral Fog Synthesis Dataset through Modeling Wavelength-Specific Scattering Characteristics from a Frontal View**

Official DOI: [10.5573/ieie.2026.63.10.29](https://doi.org/10.5573/ieie.2026.63.10.29)

The full publication record and the paper figure notes are in [`docs/PUBLISHED_PAPER.md`](docs/PUBLISHED_PAPER.md) and [`docs/PUBLISHED_PAPER_KO.md`](docs/PUBLISHED_PAPER_KO.md).

Figure attribution and reuse conditions are documented in [`docs/FIGURE_REUSE.md`](docs/FIGURE_REUSE.md).

## Project in one sentence

The pipeline estimates physical haze characteristics from paired front-view HSI observations, builds a wavelength-aware 3D haze model, generates synthetic hazy–clean pairs, and evaluates whether models trained on them generalize to unseen real haze.

## End-to-end research and evaluation flow

```mermaid
flowchart LR
    classDef input fill:#E8F1FF,stroke:#356AE6,color:#102A56,stroke-width:1.5px;
    classDef estimate fill:#FFF4D6,stroke:#C88400,color:#5A3A00,stroke-width:1.5px;
    classDef synth fill:#E9F8EF,stroke:#2B8A57,color:#123D28,stroke-width:1.5px;
    classDef eval fill:#F4ECFF,stroke:#805AD5,color:#3D246B,stroke-width:1.5px;
    classDef output fill:#FFEAEA,stroke:#C53030,color:#5B1A1A,stroke-width:1.5px;

    subgraph A["01 · HSI acquisition"]
        hazy["Hazy HSI with velvet ROI<br/>400–1,000 nm · 519 bands"]:::input
        clean["Clean HSI<br/>same scene / fixed geometry"]:::input
    end

    subgraph B["02 · Haze extraction"]
        air["Velvet ROI<br/>airlight A(λ)"]:::estimate
        normalized["Airlight normalization<br/>I / A(λ)"]:::estimate
        dcp["Modified DCP<br/>lower-percentile statistic"]:::estimate
        gf["Guided Filter<br/>edge-preserving cleanup"]:::estimate
        spatial["Spatial transmission map<br/>crop → S(x,y)"]:::estimate
        smooth["Multi-scale smoothing<br/>template denoising"]:::estimate
        spectral_est["Hazy/Clean corresponding spectra<br/>t(x,λ) estimation"]:::estimate
        mask["NIR water-absorption band mask<br/>around 940 nm"]:::estimate
        spectral_map["Spectral response map<br/>crop → R(λ)"]:::estimate
        haze["3D haze density<br/>D(x,y,λ)=S(x,y)×R(λ)"]:::synth
        transmission["3D transmission<br/>T(x,y,λ)=1−αD(x,y,λ)"]:::synth
    end

    subgraph C["03 · Haze synthesis"]
        density["Density coefficient α<br/>qualitative: 0.8 · 1.0 · 1.5<br/>training: 0.5 · 1.0 · 1.7"]:::synth
        formula["I=J·T+A(λ)[1−T]"]:::synth
        blur["Blur / smoothing<br/>as shown in Fig. 1"]:::synth
        pairs["Synthetic Hazy–Clean pairs"]:::output
    end

    subgraph D["04 · Domain-gap validation"]
        spectral_eval["ROI spectral comparison<br/>Spectral Correlation"]:::eval
        distribution["Pixel-distribution comparison<br/>Wasserstein · Fréchet · MMD² · CovFrob"]:::eval
    end

    subgraph E["05 · Dehazing generalization"]
        split["Background-disjoint split<br/>1,008 pairs: 672 train · 168 val · 168 test"]:::input
        train["Train five models<br/>Proposed / Option A / Option B"]:::synth
        heldout["Six unseen real-haze scenes"]:::input
        infer["Inference on real haze"]:::output
        metrics["SAM_ref · W1_ref<br/>restoration and distribution error"]:::output
    end

    hazy --> air
    hazy --> normalized
    air --> normalized
    normalized --> dcp --> gf --> spatial
    hazy --> spectral_est
    clean --> spectral_est
    air --> spectral_est
    spectral_est --> mask --> spectral_map
    spatial --> smooth --> haze
    spectral_map --> haze
    haze --> transmission
    density --> transmission
    transmission --> formula
    clean --> formula
    air --> formula
    formula --> blur --> pairs
    pairs --> split --> train --> infer
    heldout --> infer --> metrics
    hazy --> spectral_eval
    pairs --> spectral_eval
    hazy --> distribution
    pairs --> distribution
```

The first three subgraphs make the paper's Fig. 1 method explicit: Haze Extraction, spatial–spectral transmission construction, and Haze Synthetic generation. The paper text applies guided filtering and multi-scale smoothing to the spatial/template path, while Fig. 1 labels a final blur step; both are shown here. The last two subgraphs summarize the three evaluation tracks in Section IV: spectral similarity, pixel-distribution similarity, and downstream real-haze generalization. The original Fig. 1 below is the method framework; this Mermaid diagram is the end-to-end research and evaluation flow.

## Selected paper figures

### Overall framework (Paper Fig. 1)

<img src="docs/figures/paper_fig1_overview.png" alt="Overall structure of the proposed haze extraction and synthesis framework" width="720">

*Figure 1 from the published paper: overall structure of the proposed framework. Source: Park et al., 2026, [DOI 10.5573/ieie.2026.63.10.29](https://doi.org/10.5573/ieie.2026.63.10.29).*

### Density-controlled synthesis

<img src="docs/figures/paper_fig5_density_sweep.png" alt="Synthesized haze images at three density settings" width="420">

*Figure 5 from the published paper: synthesized haze at α = 0.8, 1.0, and 1.5. Source: Park et al., 2026, [DOI 10.5573/ieie.2026.63.10.29](https://doi.org/10.5573/ieie.2026.63.10.29).*

## Published results

- Normalized real-vs-synthetic haze spectral correlation: **0.9347**.
- Proposed average `SAM_ref`: **0.2418**, compared with **0.2616** for Option A and **0.2806** for Option B.
- Proposed average `W1_ref`: **0.0435**, compared with **0.0448** for Option A and **0.0470** for Option B.
- The proposed method was closer to real HSI pixel distributions than both ablations across Wasserstein-1, Fréchet distance, MMD², and covariance Frobenius norm.
- Five dehazing models were evaluated on six unseen real-haze scenes.

## Publication

박정은, 허석행, 조용진, 방혜원, 김성호, “전면 시점에서의 파장별 산란 특성 모델링을 통한 도메인 갭 저감형 초분광 안개 합성 데이터셋 생성 연구,” *Journal of The Institute of Electronics and Information Engineers*, Vol. 63, No. 10, October 2026, pp. 1297–1310. [Official DOI](https://doi.org/10.5573/ieie.2026.63.10.29)
