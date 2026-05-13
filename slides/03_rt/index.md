---
theme: codecompose
layout: cover
coverAuthor: 이태규
coverDate: "2026-05-13"
version: 1
hideInToc: true
defaults:
  hideInToc: true
themeConfig:
  paginationX: r
  paginationY: b
  paginationPagesDisabled: [1]
  brandColor: "#3492eb"
  brandName: "연세대학교"
  sectionNav: true
title: "세션 3 — Sionna RT 사용법"
transition: slide-left
mdc: true
---

<style>
#slidev-goto-dialog { display: none !important; }
</style>

# 세션 3. Sionna RT 사용법

<!--
세션 2가 통계적 채널 모델(AWGN/Rayleigh)이었다면,
세션 3은 실제 도시 환경에서 직접 채널을 만드는 것.

그리고 마지막에 — 이걸 딥러닝 이미지 처리 문제로 reframe 할 수 있다는 hook.
-->


---
layout: table-of-contents
hideInToc: true
---

<!--
A부터 D까지가 RT 사용법, E가 강의 전체의 메시지. 시간이 모자라면 D를 줄이고 E를 풀어요.
-->

---

## 강의의 한 줄

> 3D 도시에 안테나 두 개 박으면,
> **CIR이 나옵니다**.
>
> 그리고 그 CIR을 만드는 일이
> **이미지-to-이미지 학습 문제**로 풀릴 수 있어요.

<!--
통신 수업에서는 "채널을 통계 모델로 가정한다"고 배우지만, 
실제 도시는 빌딩과 도로가 있는 결정론적 환경이에요.

Sionna RT는 그 결정론적 환경을 ray tracing으로 풀고, 
우리가 만진 anchor에서 채널을 직접 추출합니다.
그 추출 과정 자체를 — 결국 — 딥러닝 모델로 대체할 수 있다는 게 오늘의 메시지.
-->

---
layout: section
hideInToc: false
---

# Part A — Mitsuba scene 개념

<!--
무엇이 들어가야 ray tracing이 시작되나.
-->

---

## Ray tracer가 필요한 것

```mermaid {scale: 0.8}
graph LR
  Scene[3D Scene<br/>건물·도로·도시] --> RT[Sionna RT]
  Mat[재료 속성<br/>벽돌·콘크리트·유리] --> RT
  Tx[송신기 위치] --> RT
  Rx[수신기 위치] --> RT
  Freq[주파수] --> RT
  RT --> Out[Paths · CIR · Coverage]
  style RT fill:#76b900,color:#fff
  style Out fill:#d4f4dd
```

<!--
Ray tracer는 영화 그래픽 엔진과 거의 같은 도구. 
다른 점은 — 빛 대신 전파를 추적하고, 색 대신 재료의 전기적 속성이 중요.

입력만 다섯 가지. 출력으로 우리가 통신 분석에 쓸 모든 게 나옵니다.
-->


---

## Mitsuba 3 — 기반 엔진

```mermaid
graph LR
  Sionna[Sionna RT]
  Sionna -->|기반| Mitsuba[Mitsuba 3<br/>물리 기반 렌더러]
  Mitsuba -->|차분 가능| DrJit[Dr.Jit<br/>JIT 컴파일러]
  style Mitsuba fill:#d4e4f4
  style DrJit fill:#ffe4b5
```

<br>

- **Mitsuba 3** — Wenzel Jakob의 물리 기반 렌더러
- **Dr.Jit** — Mitsuba의 차분 가능 JIT 백엔드
- Sionna RT는 이 위에 **전파 물리**를 얹은 것

<!--
Sionna RT가 처음부터 ray tracer를 만든 게 아니에요. 
Mitsuba 3라는 검증된 그래픽 엔진 위에 전파 모델만 얹었어요.

그래서 ray tracing 자체의 정확도/속도는 그래픽 분야의 표준 수준이고, 
Sionna는 거기에 "유리/콘크리트 재료에서 전파가 어떻게 반사되나" 같은 통신 물리를 추가합니다.
-->

---

## Scene 의 구성 요소

```mermaid {scale: 0.7}
graph TB
  Sc[Scene]
  Sc --> Geo[Geometry<br/>건물·도로 메시]
  Sc --> Mat[Materials<br/>각 메시의 재질]
  Sc --> Lib[Material Library<br/>유전율·전도도]
  Geo -.attach.-> Mat
  Mat -.lookup.-> Lib
  style Sc fill:#d4e4f4
  style Lib fill:#ffe4b5
```

- **Geometry** — 어디에 무엇이 있나 (삼각형 메시)
- **Material** — 각 표면이 어떤 재질인가 (`brick`, `concrete`, ...)
- **Material Library** — 재질별 전파 속성 ($\epsilon_r$, $\sigma$)

<!--
Scene 안에는 메시 (모양) 와 재료 (라벨) 가 들어있고, 
라이브러리에 라벨별 전기적 속성이 정의돼 있어요.

Sionna 표준 라이브러리에 ITU-R 권고안 기반 재료가 미리 등록돼 있어서, 
scene을 만들 때 라벨만 잘 붙여두면 됩니다.
-->

---

## ITU-R 재료 모델 — 한 줄

전파 $f$에서 재료의 복소 유전율:

$$\epsilon = \epsilon_r - j \frac{\sigma}{2\pi f \epsilon_0}$$

| 재료 | $\epsilon_r$ | $\sigma$ |
| :--- | :--- | :--- |
| concrete | 5.24 | 0.0462 ($f^{0.7822}$) |
| brick | 3.91 | 0.0238 ($f^{0.16}$) |
| glass | 6.31 | 0.0036 ($f^{1.3394}$) |
| wood | 1.99 | 0.0047 ($f^{1.0718}$) |

<!--
통신 비전공자한테 익숙하지 않은 수식이지만 — 본질은 단순합니다. 
**재료마다 전파를 다르게 반사/투과한다는 사실을 모델링한 것.**

콘크리트는 거의 막고, 유리는 반쯤 통과시키고. 
이 차이가 도시 채널에서 path가 어떻게 형성되는지 결정해요.
-->

---

## Bundled scene — 미리 만들어져 있음

```mermaid {scale: 0.6}
graph LR
  Sionna[Sionna RT]
  Sionna --> S1[simple_street_canyon<br/>도시 골목]
  Sionna --> S2[etoile<br/>파리 개선문]
  Sionna --> S3[munich<br/>뮌헨 도심]
  Sionna --> S4[box<br/>실내 상자]
  Sionna --> S5[floor_wall<br/>평면·벽]
  style S1 fill:#d4f4dd
```

- 모두 재료 라벨이 미리 붙어있음
- 우리 페이지의 기본 scene = **`simple_street_canyon`**

<!--
Sionna에 5개 정도의 표준 scene이 번들돼 있어요. 
우리 페이지의 기본값은 골목길 scene 하나.

본인 도시를 직접 만들려면 — 
Blender나 OpenStreetMap에서 메시 만들고 재료 라벨 붙여서 import. 
그건 별도 작업.
-->

---
layout: section
hideInToc: false
---

# Part B — 페이지 둘러보기

<!--
라이브 — Scene 로딩과 Tx/Rx 배치.
-->


---

## 라이브 — Ray Tracing 페이지

🔗 **[http://localhost:8501/Ray_Tracing](http://localhost:8501/Ray_Tracing)**

- 컨트롤 : Scene · Frequency · Tx/Rx · Solver
- 메인 : 4개 탭 — **3D Paths / Coverage Map / CIR / Animation**

<!--
페이지로 가서 — 기본값 그대로. simple_street_canyon, 3.5 GHz, Tx 1개, Rx 1개.

메인 화면에 3D 도시가 있고, 그 위에 path가 그려져 있어요. 
Tx에서 Rx까지 가는 여러 갈래 길.
-->


---

## Tx/Rx 배치

```mermaid
graph LR
  Tx[Tx 위치<br/>X·Y·Z 슬라이더] --> Sc[Scene<br/>3D 공간]
  Rx[Rx 위치<br/>X·Y·Z 슬라이더] --> Sc
  Sc --> Trace[Path Tracing<br/>다시 실행]
  Trace --> Plot[3D Paths 갱신]
  style Trace fill:#ffe4b5
```

- 컨트롤 슬라이더로 위치 변경 → 자동으로 재계산
- `@st.cache_data` 데코레이터로 캐시 — 같은 입력은 한 번만 계산

<!--
슬라이더로 Tx/Rx 위치를 움직이면 자동으로 ray tracing이 다시 실행됩니다.

같은 위치/주파수면 캐시에서 즉시 결과를 가져오니까 — 
UI는 빠르게 반응하면서도 무거운 계산은 한 번만.
-->


---

## 시연 — Tx/Rx 동적 추가

```mermaid
graph LR
  S1["+ Add Tx 버튼"] --> S2[Tx 2개]
  S2 --> S3[+ Add Rx]
  S3 --> S4[Multi-link<br/>시뮬레이션]
  style S4 fill:#d4f4dd
```

- "➕ Add Tx" 버튼 — Tx 여러 개 동시 시뮬
- 각 Tx-Rx 쌍마다 path 색깔 다르게
- 실제 셀룰러 네트워크처럼 multi-BS 환경 흉내

<!--
Add 버튼을 눌러서 Tx 2개로 늘려봅니다. 
각 Tx에서 Rx까지 다른 색깔로 path가 그려져요.

이런 multi-link 시나리오를 
5G 연구에서는 **interference**나 **cell association** 문제로 다뤄요. 
이게 실제 환경에 가까운 시뮬레이션.
-->


---

## Frequency 변경

```mermaid
graph LR
  Sub6[Sub-6 GHz<br/>3.5 GHz] -.회절·투과 강함.-> P1[Path 많음]
  mm[mmWave<br/>28 GHz] -.회절 약함.-> P2[Path 적음<br/>LOS 의존]
  THz[Sub-THz<br/>60 GHz+] -.거의 직진.-> P3[엄격한 LOS]
  style P1 fill:#d4f4dd
  style P3 fill:#ffd4d4
```

- 주파수 ↑ → 회절/투과 ↓ → multipath ↓
- 6G가 어려운 본질적 이유

<!--
주파수 슬라이더를 28 GHz로 올리면 — path 개수가 줄어드는 게 보입니다.

리시버 43, -30, 1.5

고주파일수록 빛처럼 행동해서 빌딩 모서리를 못 돌아요. 
이게 mmWave/6G에서 **빔포밍**과 **빔 추적**이 필수가 되는 이유.
-->


---
layout: section
hideInToc: false
---

# Part C — Path tracing + Coverage Map

<!--
Path는 한 점, Coverage는 모든 점.
-->


---

## Path tracing 결과 한 줄

```mermaid {scale: 0.8}
graph LR
  RT[trace_paths] --> P[Paths 객체]
  P --> A1[a · 경로 진폭]
  P --> A2[tau · 지연]
  P --> A3[theta_t/phi_t · 출발 각도]
  P --> A4[theta_r/phi_r · 도착 각도]
  P --> A5[interactions · 반사 횟수]
  style P fill:#d4e4f4
```

- 각 경로마다 — 진폭, 지연, 4개의 각도, 반사 횟수
- 한 Tx-Rx 쌍에 보통 수십 개 경로

<!--
ray tracing 한 번 돌리면 — 경로별로 이런 정보가 한꺼번에 나옵니다.

이게 통신적으로 의미 있는 이유 — 
이 정보들로부터 **CIR (channel impulse response)** 가 결정되거든요. 
그건 D에서 봅니다.
-->


---

## 라이브 — 3D Paths 탭

🔗 **3D Paths** 탭

- Tx → 건물 반사 → Rx 까지의 경로가 3D로 시각화
- 색깔 = 반사 횟수 (0=LOS, 1=1번 반사, ...)
- 호버 시 — 경로 길이, 지연 정보

![](./img/3d_path.png)

<!--
현재 화면에 그려진 게 path의 시각화. 
Tx에서 시작해서 건물에 부딪히고 Rx까지 가는 경로.

빨간색 = LOS (직진), 파란색 = 1번 반사, 
초록색 = 2번 반사... `Max bounces` 슬라이더로 조절 가능.
-->


---

## Path → Coverage Map

```mermaid
graph LR
  Tx[Tx 1개] --> Grid[지면을 격자로<br/>1m × 1m 셀]
  Grid --> Each[각 셀마다<br/>Rx 가상 배치]
  Each --> Trace[모든 셀의<br/>RSS 계산]
  Trace --> Heatmap[Coverage Map<br/>히트맵]
  style Heatmap fill:#d4f4dd
```

- Coverage Map = 지면 격자 위 모든 점에서의 RSS
- "여기에 단말이 있으면 신호 세기가 얼마인가" 의 답

<!--
Path는 특정 Rx 위치 1개에 대한 답이고, 
Coverage Map은 — **지면 위 모든 점에 대한 답**.

격자로 잘라서 각 셀마다 가상 Rx를 두고 RSS를 계산. 
그래서 path tracing보다 훨씬 무거운 계산이에요.
-->


---

## 라이브 — Coverage Map 탭

🔗 **Coverage Map** 탭

- 노란색 = 강한 신호, 보라색 = 약한 신호
- 건물 그림자가 자연스럽게 나타남
- **셀 클릭 → 그 위치로 Rx 자동 이동**

![](./img/cmap.png)

<!--
이게 coverage map이에요. 
노란/초록 영역이 신호 잘 잡히는 곳, 파란/보라 영역이 약한 곳.

빌딩 뒤에 보라색 그림자가 보이죠 — 
그게 **shadow region**, 통신적으로 골치 아픈 영역입니다.
-->


---

## Cell Size — 정확도 vs 속도

```mermaid
graph LR
  C05[0.5 m 셀] -.고해상도.-> Slow[계산 길어짐]
  C5[5 m 셀] -.저해상도.-> Fast[즉시]
  style C05 fill:#ffe4b5
  style C5 fill:#d4f4dd
```

- 0.5m → 더 디테일, 느림
- 5m → 빠른 미리보기, 디테일 손실
- **데모용은 1m가 적당**

<!--
Cell size 슬라이더로 정확도-속도 trade-off 조절. 
강의에선 1m 기본값, 본인 연구에선 0.5m로 가는 경우 많음.
-->


---
layout: section
hideInToc: false
---

# Part D — CIR 추출

<!--
통신적으로 가장 중요한 산출물.
-->


---

## CIR — Channel Impulse Response

```mermaid
graph LR
  Paths["Paths 객체<br/>a, tau, ..."] --> CIR["CIR<br/>h(t)"]
  CIR --> FT["Fourier<br/>변환"]
  FT --> Freq["Frequency<br/>Response H(f)"]
  style CIR fill:#d4e4f4
  style Freq fill:#ffe4b5
```

수식 (시간 영역):

$$h(t) = \sum_i a_i \cdot \delta(t - \tau_i)$$

<!--
CIR = 채널이 신호에 어떻게 영향을 주는가의 시간 영역 표현.

각 경로의 진폭과 지연으로 이뤄진 임펄스의 합. 
이걸 Fourier 변환하면 주파수 영역 응답이 나오고요.
-->


---

## 통계 모델과 비교

```mermaid
graph TB
  subgraph Stat["통계 모델 (세션 2)"]
    R[Rayleigh<br/>h ~ CN 0,1]
    R --> Avg[평균적 행동]
  end
  subgraph RT["Ray Tracing (세션 3)"]
    Spec[특정 도시<br/>특정 위치] --> Det[결정론적 h]
    Det --> Exact[정확한 행동]
  end
  style Avg fill:#ffe4b5
  style Exact fill:#d4f4dd
```

<br>

- 통계 모델 — "평균적 도시"에서의 채널 분포
- Ray Tracing — "이 도시 이 위치"에서의 정확한 채널
- 둘 다 필요. 보완 관계

<!--
세션 2의 Rayleigh는 "도시에서 채널이 보통 이렇더라" 의 평균적 성질이고, 
Sionna RT는 "지금 이 도시, 이 빌딩, 이 위치"의 정확한 채널.

본인 연구의 단계에 따라 다른 도구. 
알고리즘 검증은 통계 모델로 빠르게, 실제 배치 분석은 RT로 정확하게.
-->


---

## 라이브 — CIR 탭

🔗 **CIR** 탭

- 가로축 — 지연 시간 (ns)
- 세로축 — 경로 진폭 (dB)
- 각 stem = 한 경로
- LOS = 가장 빠르고 강한 첫 stem

![](./img/cir.png)

<!--
CIR이 이렇게 생겼어요. 가로축이 지연, 세로축이 강도.

첫 번째 stem이 LOS (가장 짧은 경로), 나머지는 반사 경로들. 
이 분포가 통신 시스템 설계에 핵심 정보예요 — 
**delay spread, coherence bandwidth** 같은 게 다 여기서 나옵니다.
-->


---

## Frequency Response

```mermaid
graph LR
  CIR[h_t<br/>시간 영역] -->|FFT| H[H_f<br/>주파수 영역]
  H --> Flat{flat?}
  Flat -->|Yes| OK[Narrowband OK]
  Flat -->|No| ISI[ISI 위험]
  ISI --> OFDM[OFDM 필요]
  style OFDM fill:#ffe4b5
```

<br>

- $H(f)$가 평탄 → flat fading (narrowband OK)
- $H(f)$가 출렁임 → frequency-selective → OFDM 필요

<!--
CIR을 FFT 하면 주파수 응답. 
이게 평탄하지 않으면 — 신호의 주파수 성분이 서로 다르게 왜곡돼서 **ISI** 가 발생해요.

5G가 OFDM을 쓰는 이유. 
주파수 영역에서 보면 채널이 평탄하지 않으니, 
작은 부반송파로 쪼개서 각각은 평탄하게 만들자는 아이디어.
-->


---
layout: section
hideInToc: false
---

# Part E — Reframing
[http://localhost:8501/Reframing](http://localhost:8501/Reframing)

<!--
같은 문제를 딥러닝 이미지 처리로 풀면.
-->


---

## 잠깐 — Coverage Map 다시 보기

```mermaid
graph LR
  Cov[Coverage Map] --> Img[2D 이미지]
  Img --> Pixel[각 픽셀 = RSS]
  Pixel --> Heat[히트맵]
  style Img fill:#76b900,color:#fff
```

→ 이것은 **이미지** 아닌가?

![](./img/cmap.png)

<!--
잠깐만 — 우리가 방금 만든 coverage map, 이거 사실상 2D 이미지에요.

가로축, 세로축이 공간 좌표, 각 픽셀의 값이 RSS. 
**이미지 처리 도구가 다룰 수 있는 데이터.**
-->


---

## Building Map도 이미지

```mermaid
graph LR
  Scene[3D Scene] -->|top-down 투영| BM[Building Map<br/>2D 이미지]
  BM --> Pix[각 픽셀<br/>= 빌딩 높이]
  style BM fill:#76b900,color:#fff
```

→ 건물도 **위에서 본 이미지**

![](./img/3d_path_2.png)

<!--
그리고 입력 — 도시 환경. 
이것도 위에서 내려다보면 2D 이미지로 표현할 수 있어요. 
빌딩 footprint를 회색조 이미지로.

Tx 위치는 그 이미지 위의 점 하나.
-->


---

## 그러면 — 입출력 모두 이미지

```mermaid
graph LR
  In["입력<br/>도시 이미지<br/>+ Tx 위치"] --> Model[?]
  Model --> Out["출력<br/>Coverage<br/>이미지"]
  style In fill:#d4e4f4
  style Out fill:#d4f4dd
  style Model fill:#ffe4b5
```

→ 이건 **image-to-image translation** 문제

<!--
자, 그러면 — 입력도 이미지, 출력도 이미지. 같은 해상도, 같은 좌표계.

컴퓨터 비전 사람들이 가장 잘 푸는 문제 setup이에요. 
**image-to-image translation**.
-->


---

## Ray Tracing → U-Net

```mermaid
graph TB
  subgraph Classical["전통적 (Sionna RT)"]
    R1[3D Scene] --> R2[Ray Tracing] --> R3[Coverage]
    R2 -.수십초~분.-> R3
  end
  subgraph DL["딥러닝 (RadioUNet)"]
    D1[2D 이미지] --> D2[U-Net] --> D3[Coverage]
    D2 -.수 ms.-> D3
  end
  style R2 fill:#ffe4b5
  style D2 fill:#76b900,color:#fff
```

<br>

- 동일한 입력 → 동일한 출력
- 다른 메커니즘 — 물리 vs 학습
- **속도 차이: 1000× 이상**

<!--
이걸 실제로 한 논문이 **RadioUNet** (Levie et al. 2020). 
의료 영상에 쓰던 U-Net을 그대로 가져와서 — 입력에 빌딩 맵 + Tx 위치, 
출력에 coverage map.

Ray tracing이 수십 초 걸리는 게 U-Net 추론은 수 ms. 
**천 배 빠른 coverage 추정.**
-->


---
layout: cols
---

## RadioUNet — 학습 진행

::left::

![Epoch 4](./img/radiounet_test_epoch04.png)

Epoch 4

::right::

![Epoch 7](./img/radiounet_test_epoch07.png)

Epoch 7

<!--
각 이미지에서:
- 1열 — 입력 (빌딩 footprint + 빨간 점이 Tx 위치)
- 2열 — Ground truth: Sionna RT가 만든 정답 coverage map
- 3열 — RadioUNet의 예측 (수 ms 안에 만든 것)
- 4열 — Error 맵, 빨간색일수록 오차 큼

학습이 진행되면 — 4열의 빨간색이 옅어지고 MAE가 0.038 → 0.032 정도로 떨어집니다.

이게 강의 메시지의 시각적 증거 — Sionna RT가 만든 데이터로 U-Net이 정말로 coverage map 예측을 학습합니다. 추론 시간은 RT 대비 1000배 빠름.
-->

---
layout: cols
---

## RadioUNet — 학습 진행 2

::left::

![Epoch 9](./img/radiounet_test_epoch09.png)

Epoch 9

::right::

![Epoch 11](./img/radiounet_test_epoch11.png)

Epoch 11

---
layout: cols
---

## RadioUNet — 학습 진행 3

::left::

![Epoch 13](./img/radiounet_test_epoch13.png)

Epoch 13

::right::

![Epoch 18](./img/radiounet_test_epoch18.png)

Epoch 18

---

## RadioMapSeer 데이터셋

```mermaid
graph LR
  Cities[700+ 도시 영역] --> Maps[Coverage Map<br/>56,000개]
  Maps --> RT[Sionna RT로<br/>사전 계산]
  RT --> Train[U-Net 학습]
  style Train fill:#76b900,color:#fff
```

- 700+ 실제 도시 지도
- 각 지도마다 다양한 Tx 위치
- Sionna RT가 supervised label 생성
- **Sionna가 곧 데이터셋 제작 도구**

<!--
RadioUNet 논문이 만든 데이터셋 — RadioMapSeer. 
56,000장의 supervised pair.

여기서 중요한 게 — **label을 만든 게 Sionna RT 류의 시뮬레이터**예요. 
시뮬레이터가 학습 데이터를 생성하고, 학습된 모델이 시뮬레이터를 대체. 
이게 **physics-based ML**의 표준 패턴.
-->


---

## 왜 reframe 할 만 한가

```mermaid {scale: 0.55}
graph TB
  RT_Cost[Ray Tracing 비용] --> Big[큰 시나리오<br/>실시간 X]
  Big --> Need[빠른 근사<br/>필요]
  Need --> ML[학습 기반<br/>대체]
  ML --> Use[실시간 응용]
  Use --> Apps[Apps]
  Apps --> A1[네트워크 계획]
  Apps --> A2[Cell Site 자동 배치]
  Apps --> A3[Digital Twin]
  style ML fill:#76b900,color:#fff
```

<!--
Ray tracing은 정확한데 — 도시 하나에 수 초~수십 초. 
실시간 응용이나 대규모 최적화엔 부담.

학습된 모델이 ms 단위면 — 실시간 cell site 자동 배치, 
5G 네트워크 계획, digital twin 같은 데 바로 쓸 수 있어요.
-->


---

## 통신 연구자에게 이 메시지

```mermaid {scale: 0.8}
graph TB
  Old[통신 연구<br/>=수식과 신호처리] -.확장.-> New[통신 연구<br/>=이미지·그래프·시퀀스 학습]
  New --> A[CV 도구]
  New --> B[NLP 도구]
  New --> C[GNN 도구]
  style New fill:#76b900,color:#fff
```

- Coverage map → **CV** 문제
- CSI feedback → **시퀀스 압축** 문제
- 네트워크 그래프 → **GNN** 문제
- Beam selection → **multi-armed bandit** 문제

<!--
이게 오늘 가져가셨으면 하는 메시지예요.

통신 연구는 더 이상 수식과 신호 처리만의 영역이 아닙니다. 
**본인 문제를 ML 사람들의 언어로 다시 표현**할 수 있으면, 
그 도구들이 전부 다 본인 무기가 돼요.
-->


---

## RadioUNet 외 다른 예시

```mermaid {scale: 0.9}
mindmap
  root((통신 × ML))
    Coverage Map
      RadioUNet
      DeepREM
      DeepUNet
    CSI Feedback
      CsiNet
      Transformer 압축
    Beam Selection
      KNN-Beam
      Position-aided
    Localization
      Fingerprint CNN
      WiFi CSI 학습
```

- 2024-2025년 모두 활발한 연구 영역
- **공통점** — 통신 도메인 문제를 ML 도메인 problem setup으로 reframe

<!--
이런 흐름이 한두 개가 아니에요. 
통신의 다양한 문제들이 — image-to-image, sequence compression, 
recommendation, bandit — 같은 익숙한 ML problem setup으로 변환되고 있어요.

본인 연구 주제도 그렇게 reframe 할 수 있는지 한 번 생각해 볼 만 합니다.
-->


---
layout: section
hideInToc: false
---

# 마무리


---

## 한계 — Sionna 내장 뷰어

🔗 Ray Tracing 페이지의 3D 뷰

장점:

- 즉시 결과 확인
- 인터랙티브 슬라이더
- 빠른 반복

단점:

- **발표/논문용으론 부족**
- 재료 표현 단순
- 카메라 제어 제한
- 빛/그림자 같은 분위기 X

<!--
Sionna 내장 뷰어가 라이브 데모엔 좋은데 — 발표 자료나 논문 figure로는 좀 단조로워요.

그래서 다음 세션 (Day 2 시작) 에서 — **Blender로 가져가서 발표급 시각화**를 만드는 게 강의의 색깔입니다.
-->


---

# 오늘 Day 1 정리

```mermaid
graph LR
  S1[세션 1<br/>입문] --> S2[세션 2<br/>Link-level<br/>18줄 chain]
  S2 --> S3[세션 3<br/>Sionna RT<br/>+ Reframing]
  style S3 fill:#76b900,color:#fff
```

- 세션 1 — Sionna 전체 그림
- 세션 2 — link chain 18줄, 슬라이더 시연
- 세션 3 — 도시 환경 ray tracing, **그리고 이미지 처리로 reframe**

<!--
Day 1이 끝났어요. 통신 시뮬레이션 = 코드 / GPU / Python / **이미지** 까지.

내일은 더 시각적인 주제로 — Blender, AI 통합 사례, 그리고 마무리.
-->


---
layout: outro
---

# Day 1 끝, 감사합니다.

