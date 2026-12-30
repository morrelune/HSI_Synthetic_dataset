# 출판 논문 기록

**언어:** [English](PUBLISHED_PAPER.md) · [한국어](PUBLISHED_PAPER_KO.md)

## 서지정보

- 국문 제목: 전면 시점에서의 파장별 산란 특성 모델링을 통한 도메인 갭 저감형 초분광 안개 합성 데이터셋 생성 연구
- 영문 제목: Research on Generating a Domain Gap Reduction Hyperspectral Fog Synthesis Dataset through Modeling Wavelength-Specific Scattering Characteristics from a Frontal View
- 저자: 박정은, 허석행, 조용진, 방혜원, 김성호
- 학술지: Journal of The Institute of Electronics and Information Engineers
- 권호: Vol. 63, No. 10
- 발행일: 2026년 10월
- 수록 페이지: 1297–1310
- DOI: [10.5573/ieie.2026.63.10.29](https://doi.org/10.5573/ieie.2026.63.10.29)

이 논문은 본 문서에서 설명하는 초분광 안개 합성 및 디헤이징 파이프라인의 출판된 기준 자료입니다. 논문 원문은 이 저장소에 복사하지 않고 공식 DOI를 연결합니다.

## 연구 목적

본 연구는 실제 초분광 안개와 합성 초분광 안개 사이의 도메인 갭을 다룹니다. RGB 영상 중심의 합성은 파장에 따른 산란 특성을 충분히 반영하기 어렵고, 실제 안개가 포함된 HSI와 깨끗한 HSI를 대응시켜 수집하는 일은 확장성이 낮습니다. 이에 전면 시점 HSI 관측으로부터 물리적인 안개 특성을 추정하고, 공간–분광 합성 안개를 생성하는 프레임워크를 제안합니다.

## 논문에 보고된 파이프라인

1. SPECIM ImSpector V10E 라인스캔 초분광 카메라로 대응되는 Hazy/Clean HSI 장면을 획득합니다.
2. 약 400–1,000 nm 범위의 519개 연속 밴드를 사용합니다.
3. 검정 벨벳 제어 표적으로부터 파장 의존적인 대기광을 추정합니다.
4. 하위 백분위수 기반 dark channel prior 변형으로 공간 안개 분포를 추정합니다.
5. 대응되는 Hazy/Clean 스펙트럼으로부터 파장별 투과율을 추정합니다.
6. 공간 성분과 분광 성분을 3차원 공간–분광 투과율 또는 안개 템플릿으로 결합합니다.
7. 고주파 추정 잡음을 줄이고 안개 구조를 보존하기 위해 멀티 스케일 스무딩을 적용합니다.
8. 소광 또는 농도 계수를 변화시켜 여러 안개 농도를 합성합니다.
9. 실제 안개와 합성 안개를 분광·통계적으로 비교하고, 실제 안개에 대한 디헤이징 일반화 성능을 평가합니다.

## 논문에 보고된 데이터셋 및 평가 설계

- 다운스트림 합성 실험에 12개의 식생 Clean 배경을 사용했습니다.
- 7개의 실제 안개 템플릿, 4개의 회전 각도, 3개의 농도 스케일(0.5, 1.0, 1.7)을 조합했습니다.
- 생성된 대응 데이터는 Clean 배경이 서로 겹치지 않도록 train/validation/test를 672/168/168쌍으로 분할했습니다.
- 학습에 사용하지 않은 실제 안개 6개 장면에서 일반화 성능을 평가했습니다.
- FFANet, AACNet, SGNet, HDMba, U-Net의 5개 디헤이징 모델을 비교했습니다.

## 논문에 보고된 결과

### 분광 유사도

실제 안개와 합성 안개의 min–max 정규화 ROI 분광 프로파일은 **Spectral Correlation 0.9347**을 달성했습니다.

### 픽셀 분포 유사도

제안 방법은 Wasserstein-1, Fréchet distance, MMD², covariance Frobenius norm 비교에서 Option A와 Option B보다 실제 HSI 픽셀 분포에 가까운 결과를 보였습니다. 제안 방법의 보고 값은 다음과 같습니다.

| 지표 | Proposed |
|---|---:|
| Wasserstein-1 | 0.0384 |
| Fréchet distance | 1.3789 |
| MMD² | 0.3989 |
| Covariance Frobenius norm | 0.7123 |

### 실제 안개 디헤이징 평가

두 지표 모두 낮을수록 좋습니다. 5개 모델에 대한 평균값은 다음과 같습니다.

| 합성 설정 | 평균 `SAM_ref` | 평균 `W1_ref` |
|---|---:|---:|
| Proposed | 0.2418 | 0.0435 |
| Option A | 0.2616 | 0.0448 |
| Option B | 0.2806 | 0.0470 |

논문에서는 제안 설정이 Option A와 Option B에 비해 평균 `SAM_ref`를 각각 약 7.6%, 13.8% 줄였고, 평균 `W1_ref`를 각각 약 2.9%, 7.4% 줄였다고 보고합니다.

## 출판 논문 그림 출처

- `figures/paper_fig1_overview.png`는 전체 프레임워크를 보여주는 논문 그림 1 원본 overview 이미지입니다.
- `figures/paper_fig5_density_sweep.png`는 농도 조절 합성 결과를 보여주는 논문 그림 5를 잘라낸 이미지입니다.

두 이미지는 출판 논문에서 가져온 것으로 논문과 공식 DOI를 함께 표시합니다. 전체 그림, 캡션 및 해석의 기준은 출판된 논문입니다.
