# 초분광 안개 합성 및 디헤이징 파이프라인

**언어:** [한국어](README.md) · [English](README_EN.md)

> 출판 논문과 논문에 보고된 그림을 요약한 문서입니다.

## 공개 범위

이 저장소는 문서 전용입니다. 논문 수준의 방법 설명, 논문에 보고된 결과,
출처를 표시한 논문 그림만 제공합니다. 소스 코드, 실제 HSI 데이터,
비공개 데이터, checkpoint, credentials, 내부 실험 파일은 배포하지
않습니다. 이 저장소의 수치는 출판 논문에 보고된 값을 옮긴 것이며,
여기서 새로 재계산한 결과가 아닙니다.

이 프로젝트에는 다음 출판 논문이 연결되어 있습니다.

> **전면 시점에서의 파장별 산란 특성 모델링을 통한 도메인 갭 저감형 초분광 안개 합성 데이터셋 생성 연구**

공식 DOI: [10.5573/ieie.2026.63.10.29](https://doi.org/10.5573/ieie.2026.63.10.29)

논문의 서지정보, 연구 방법, 결과 및 그림 출처는 [`docs/PUBLISHED_PAPER_KO.md`](docs/PUBLISHED_PAPER_KO.md)와 [`docs/PUBLISHED_PAPER.md`](docs/PUBLISHED_PAPER.md)에 정리되어 있습니다.

그림의 출처 표시와 재사용 조건은 [`docs/FIGURE_REUSE_KO.md`](docs/FIGURE_REUSE_KO.md)에 정리했습니다.

## 프로젝트 요약

전면 시점에서 촬영한 HSI 쌍으로부터 물리적인 안개 특성을 추정하고, 파장 의존성을 반영한 3차원 안개 모델을 구성한 뒤, 합성 Hazy–Clean 데이터셋을 생성하여 실제 안개 장면에 대한 일반화 성능을 평가하는 파이프라인입니다.

## 전체 연구 및 평가 흐름

```mermaid
flowchart LR
    classDef input fill:#E8F1FF,stroke:#356AE6,color:#102A56,stroke-width:1.5px;
    classDef estimate fill:#FFF4D6,stroke:#C88400,color:#5A3A00,stroke-width:1.5px;
    classDef synth fill:#E9F8EF,stroke:#2B8A57,color:#123D28,stroke-width:1.5px;
    classDef eval fill:#F4ECFF,stroke:#805AD5,color:#3D246B,stroke-width:1.5px;
    classDef output fill:#FFEAEA,stroke:#C53030,color:#5B1A1A,stroke-width:1.5px;

    subgraph A["01 · HSI 획득"]
        hazy["안개 HSI + 벨벳 ROI<br/>400–1,000 nm · 519개 밴드"]:::input
        clean["맑은 HSI (Clean)<br/>동일 장면 / 고정 기하"]:::input
    end

    subgraph B["02 · 안개 추출"]
        air["벨벳 ROI<br/>대기광 A(λ)"]:::estimate
        normalized["대기광 정규화<br/>I / A(λ)"]:::estimate
        dcp["변형 DCP<br/>하위 백분위수 통계"]:::estimate
        gf["Guided Filter<br/>경계 보존 필터"]:::estimate
        spatial["공간 투과율 맵<br/>영역 추출 → S(x,y)"]:::estimate
        smooth["멀티 스케일 스무딩<br/>템플릿 노이즈 제거"]:::estimate
        spectral_est["안개/맑은 HSI 대응 스펙트럼<br/>t(x,λ) 추정"]:::estimate
        mask["근적외선(NIR) 수분 흡수 대역 마스킹<br/>약 940 nm"]:::estimate
        spectral_map["분광 투과율 맵<br/>영역 추출 → R(λ)"]:::estimate
        haze["3D 안개 밀도<br/>D(x,y,λ)=S(x,y)×R(λ)"]:::synth
        transmission["3D 투과율<br/>T(x,y,λ)=1−αD(x,y,λ)"]:::synth
    end

    subgraph C["03 · 안개 합성"]
        density["농도 조절 계수 α<br/>정성: 0.8 · 1.0 · 1.5<br/>학습: 0.5 · 1.0 · 1.7"]:::synth
        formula["I=J·T+A(λ)[1−T]"]:::synth
        blur["블러 / 스무딩<br/>그림 1 표기"]:::synth
        pairs["합성 안개–맑은 HSI 쌍"]:::output
    end

    subgraph D["04 · 도메인 갭 검증"]
        spectral_eval["ROI 분광 비교<br/>분광 상관계수"]:::eval
        distribution["픽셀 분포 비교<br/>Wasserstein · Fréchet · MMD² · CovFrob"]:::eval
    end

    subgraph E["05 · 디헤이징 일반화 평가"]
        split["배경 중복 없는 분할<br/>총 1,008쌍: 672 학습 · 168 검증 · 168 테스트"]:::input
        train["5개 디헤이징 모델 학습<br/>Proposed / Option A / Option B"]:::synth
        heldout["학습에 사용하지 않은<br/>실제 안개 6개 장면"]:::input
        infer["실제 안개 추론"]:::output
        metrics["SAM_ref · W1_ref<br/>복원 오차 및 분포 오차"]:::output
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

앞의 세 하위 구성은 논문 그림 1의 안개 추출, 공간–분광 투과율 구성, 안개 합성 절차를 명시적으로 보여줍니다. 논문 본문은 공간·템플릿 경로에 Guided Filter와 멀티 스케일 스무딩을 설명하고, 그림 1은 최종 합성 뒤 블러 단계를 표시하므로 두 표현을 모두 남겼습니다. 뒤의 두 하위 구성은 논문 Ⅳ장의 세 가지 평가, 즉 분광 유사도, 픽셀 분포 유사도, 실제 안개 다운스트림 일반화를 요약합니다. 아래의 원본 그림 1은 방법 프레임워크이고, 이 Mermaid 구성도는 연구 및 평가 전체 흐름입니다.

## 논문 수록 그림

### 전체 연구 프레임워크 (논문 그림 1)

<img src="docs/figures/paper_fig1_overview.png" alt="안개 추출 및 합성 프레임워크 전체 구조" width="720">

*출판 논문 그림 1: 제안 프레임워크의 전체 구조. 출처: Park et al., 2026, [DOI 10.5573/ieie.2026.63.10.29](https://doi.org/10.5573/ieie.2026.63.10.29).*

### 농도 조절 합성 결과

<img src="docs/figures/paper_fig5_density_sweep.png" alt="세 가지 농도 계수에서 생성된 합성 안개 영상" width="420">

*출판 논문 그림 5: α = 0.8, 1.0, 1.5에서 생성된 합성 안개 결과. 출처: Park et al., 2026, [DOI 10.5573/ieie.2026.63.10.29](https://doi.org/10.5573/ieie.2026.63.10.29).*

## 출판 논문의 주요 결과

- 실제 안개와 합성 안개의 정규화 분광 상관성: **0.9347**
- Proposed 평균 `SAM_ref`: **0.2418**
- Option A 평균 `SAM_ref`: **0.2616**
- Option B 평균 `SAM_ref`: **0.2806**
- Proposed 평균 `W1_ref`: **0.0435**
- Option A 평균 `W1_ref`: **0.0448**
- Option B 평균 `W1_ref`: **0.0470**
- Wasserstein-1, Fréchet distance, MMD², covariance Frobenius norm 모두에서 Proposed가 두 ablation보다 실제 HSI 분포에 가까운 결과를 보였습니다.
- 학습에 사용하지 않은 실제 안개 6개 장면에서 5개 디헤이징 모델을 평가했습니다.

## 출판 논문

박정은, 허석행, 조용진, 방혜원, 김성호, “전면 시점에서의 파장별 산란 특성 모델링을 통한 도메인 갭 저감형 초분광 안개 합성 데이터셋 생성 연구,” *Journal of The Institute of Electronics and Information Engineers*, Vol. 63, No. 10, October 2026, pp. 1297–1310. [공식 DOI](https://doi.org/10.5573/ieie.2026.63.10.29)
