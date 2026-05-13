---
theme: codecompose
layout: cover
coverAuthor: 이태규 연구원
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
title: "세션 1 — Sionna 입문과 전체 그림"
transition: slide-left
mdc: true
---

<style>
#slidev-goto-dialog { display: none !important; }
</style>

# 세션 1. Sionna 입문과 전체 그림

---
layout: table-of-contents
hideInToc: true
---

---

# 강의의 한 줄

> 통신 수업에서 배운 이론을
> **실제로 굴리는 도구**가 어디까지 왔는지 보여드립니다.

<!--
통신 수업에서 BER, constellation, channel model 같은 개념을 배웠을 거예요.

그게 실제로 GPU 위에서 어떻게 굴러가는지,
그리고 거기서 어디까지 더 갈 수 있는지를 보여드릴 겁니다.
-->

---
layout: section
hideInToc: false
---

# Part 1 — 통신 시뮬레이터 변천사

우리는 무엇으로 해 왔고, 왜 새 도구가 필요해졌나

---

# 통신 시뮬레이터의 진화

```mermaid
timeline
  1990s : MATLAB Toolbox
        : 유료 · CPU · GUI
  2000-10s : 오픈소스
           : ns-3 · GNU Radio · OAI
  2020s : Differentiable
        : Sionna · GPU · Python
```

<!--
30년 동안 세 단계의 변화. 각 세대는 이전 세대의 한계 때문에 등장.

우리는 지금 3세대의 초입에 있고, Sionna가 그 대표주자입니다.
-->

---

# 1세대 — MATLAB

30년 동안 통신의 표준

```mermaid {scale: 0.75}
graph LR
  M[MATLAB<br/>Comm Toolbox]
  M --> P1[검증된 알고리즘]
  M --> P2[Simulink GUI]
  M -.한계.-> L1[유료 라이선스]
  M -.한계.-> L2[CPU 중심]
  M -.한계.-> L3[AI는 별도]
  style L1 fill:#ffd4d4
  style L2 fill:#ffd4d4
  style L3 fill:#ffd4d4
```

<!--
다들 BER 곡선 한 번씩은 MATLAB으로 그려보셨을 거예요.

학교 라이선스가 끊기면 못 쓰고, GPU는 부가기능이고, 
딥러닝은 Deep Learning Toolbox로 따로 사야 됩니다.
-->

---

# 2세대 — 오픈소스

```mermaid
graph TB
  OS[오픈소스<br/>시뮬레이터]
  OS --> N[ns-3<br/>네트워크 레벨]
  OS --> G[GNU Radio<br/>SDR]
  OS --> O[OpenAirInterface<br/>RAN/Core]
  OS --> S[srsRAN<br/>5G 스택]
```

무료 · 코드 공개 · SDR 연동

<!--
2000년대 이후 오픈소스가 쏟아져 나옵니다. 

무료, 코드 공개, USRP 같은 실제 SDR과 연결도 가능.

단점은 레이어가 너무 위쪽이에요. ns-3는 MAC 이상, OAI는 풀스택. 

우리가 보고 싶은 PHY 링크 레벨 시뮬레이션을 통일된 방식으로 다루는 도구가 없습니다.
-->

---

# 3세대 — Differentiable

```mermaid
graph LR
  T[Differentiable<br/>Simulator] --> A[Python first]
  T --> B[GPU first]
  T --> C[End-to-end<br/>학습 가능]
  style T fill:#ffe4b5
```

2020년대 새 패러다임. Python · GPU · **미분 가능**

<!--
2020년대에 등장한 새로운 패러다임. 

Python 기반, GPU 기반, 그리고 결정적으로 미분 가능.

대표주자가 Sionna고, 오늘 우리가 다룰 도구입니다.
-->

---

# "미분 가능" 이란

```mermaid
graph LR
  P[파라미터<br/>안테나/재료] --> S[시뮬레이션]
  S --> R[결과<br/>BER]
  R --> Loss[손실]
  Loss -. ∂L/∂P .-> P
  style Loss fill:#ffe4b5
  style P fill:#b5e4ff
```

- 시뮬레이션 자체가 거대한 신경망
- 물리 파라미터를 gradient descent로 최적화

<!--
"미분 가능"이라는 말이 좀 추상적인데, 쉽게 말하면 시뮬레이션 자체가 거대한 신경망이 됩니다.

안테나 방향이나 재료 속성 같은 물리 파라미터를 
gradient descent로 최적화할 수 있다는 뜻이에요. 

이게 이전 세대 시뮬레이터에선 불가능했던 부분입니다.
-->

---
layout: section
hideInToc: false
---

# Part 2 — Sionna는 왜 등장했나

NVIDIA가 만든 오픈소스, 그리고 6G 전략의 첫 단추

---

# 6G의 도전

```mermaid {scale:0.9}
mindmap
  root((6G 과제))
    Sub-THz/THz
      새 전파 특성
    AI Native
      PHY까지 AI
    ISAC
      통신+센싱
    RIS
      환경 제어
    Digital Twin
      실시간 운용
```

- 공통점 — **공간적으로 일관된 채널 모델**과 **빠른 반복**

<!--
6G가 풀어야 하는 문제들. 다 공통점이 있어요 — 
공간적으로 일관된 채널 모델과 빠른 반복이 필요하다는 점.

통계적 채널 모델로는 RIS나 Digital Twin을 못 다룹니다. 
그래서 도구 자체가 바뀌어야 했어요.
-->

---

# Digital Twin — 왜 지금 중요한가

```mermaid
graph LR
  Real[실제 셀<br/>특정 도시/건물]
  Twin[Digital Twin<br/>가상 복제본]
  Real <-->|실시간 동기화| Twin
  Twin --> Sim[What-if 시뮬<br/>안테나/빔/스케줄]
  Sim -.최적 설정.-> Real
  style Twin fill:#d4f4dd
  style Sim fill:#ffe4b5
```

- 통계 채널 모델 — "평균적으로 어떻다" → 사이트별 최적화 불가
- Digital Twin — 그 도시, 그 건물의 **결정적 채널**이 필요
- 결정적 채널 = **Ray Tracing** ← Sionna RT가 등장하는 이유

<!--
6G에서 모두가 이야기하는 Digital Twin. 
단순한 시각화가 아니에요.

기지국을 어디에 둘지, 빔을 어디로 쏠지 — 
실제 환경의 가상 복제본 위에서 먼저 돌려보고 결정하자는 겁니다.

이걸 하려면 "Rayleigh로 평균적으로 어떻다"가 아니라 
"이 건물 모서리에서 반사되는 경로가 어떻게 생겼다" 같은 결정적, 사이트별 채널이 필요해요.

그래서 ray tracing이 필수가 되고, 
Sionna RT가 만들어진 거예요. Part 3에서 다시 만납니다.
-->

---

# NVIDIA의 6G 전략

```mermaid
graph LR
  Sionna[Sionna<br/>연구 도구]
  Aerial[Aerial<br/>가상 RAN]
  Twin[Aerial Omniverse<br/>Digital Twin]
  Sionna --> Aerial --> Twin
  style Sionna fill:#76b900,color:#fff
```

- Sionna는 **연구자 진입점**
- 학술 도구가 아니라 산업 전략의 일부

<!--
NVIDIA가 통신 분야에 들어오면서 만든 세 축. Sionna는 그중 연구자 진입점.

이 셋이 같은 생태계 안에 있어서 — 
Sionna로 만든 연구 결과가 
Aerial 가상 RAN과 Omniverse Digital Twin으로 자연스럽게 이어집니다. 

학술 도구가 아니라 산업 전략의 일부라는 점이 중요해요.
-->

---

# Sionna 한 줄 정의

```mermaid
graph TB
  S((Sionna))
  S --- G[GPU 가속]
  S --- D[Differentiable]
  S --- O[오픈소스]
  S --- P[Python]
  style S fill:#76b900,color:#fff
```

- 2022 공개 · 2024 v1.0 · 2025 v2.0 (PyTorch 전환)
- 540+ 논문 · 20만+ 다운로드 · Apache 2.0

<!--
한 줄로 — GPU 가속 + 미분 가능 + 오픈소스 + Python. 
이 네 단어가 Sionna의 정체성 전부입니다.

Apache 2.0이라 상업 이용도 자유. 
540편이 넘는 논문이 이미 인용했고, 다운로드는 20만 회 넘었어요. 
학계에선 사실상 차세대 표준으로 자리 잡는 중.
-->

---

# 왜 GPU인가

```mermaid {scale: 0.7}
graph TB
  subgraph CPU["CPU — 순차"]
    direction LR
    A1[시도1]-->A2[시도2]-->A3[시도3]-->A4[...]
  end
  subgraph GPU["GPU — 병렬"]
    direction LR
    B1[시도1]
    B2[시도2]
    B3[시도3]
    B4[시도N]
  end
```

- BER 한 점 측정 ≈ 비트 $10^6$개 전송
- 각 시도는 독립 → 병렬화 자연스러움
- **5~20× throughput**

<!--
BER 곡선 한 점 찍으려면 보통 백만 번 채널 realization을 돌려요.
그리고 각 시도가 서로 독립이라 — 병렬 처리가 너무나 자연스럽죠.

CPU로 며칠 걸리던 시뮬레이션이 GPU에선 몇 분. 
이게 Sionna가 GPU 기반으로 설계된 이유입니다.
-->

---

# 세 가지 원칙

```mermaid
graph LR
  M[Modularity] -.레고 조립.-> R[Sionna]
  E[Extensibility] -.블록 교체.-> R
  D[Differentiability] -.gradient 흐름.-> R
  style R fill:#76b900,color:#fff
```

- 신경망 쌓듯이 통신 시스템을 쌓는다.

<!--
Sionna의 모든 블록은 PyTorch의 Module처럼 동작합니다. 

레고처럼 끼워 맞추고, 
마음에 안 들면 본인 알고리즘으로 갈아끼우고, 
gradient는 전체에 흐르고.

이 세 원칙 덕분에 "Mapper만 신경망으로 교체" 같은 실험이 코드 몇 줄로 가능해집니다.
-->

---
layout: section
hideInToc: false
---

# Part 3 — 모듈 구조

Sionna가 어떻게 구성됐나. 오늘 우리가 살펴볼 부분이 어디인가

---

# 세 모듈

```mermaid
graph TB
  subgraph Sionna
    RT[Sionna RT<br/>Ray Tracer]
    PHY[Sionna PHY<br/>Link-level]
    SYS[Sionna SYS<br/>System-level]
  end
  RT -.CIR.-> PHY
  PHY -.PHY abstraction.-> SYS
  style RT fill:#d4f4dd
  style PHY fill:#d4e4f4
  style SYS fill:#f4e4d4
```

오늘은 **PHY와 RT**만. SYS는 언급만.

<!--
Sionna는 크게 세 모듈. PHY는 비트가 채널을 거쳐 비트가 되는 모든 것, 
RT는 3D 환경에서 전파를 추적, SYS는 셀이 여러 개 있는 시스템 레벨.

오늘은 PHY와 RT만 다룹니다. SYS는 별도 학습 주제로 두고 세션 6에서 잠깐 언급만.
-->

---

# Sionna PHY — 카탈로그

```mermaid {scale: 0.85}
mindmap
  root((PHY))
    Mapping
      QAM/PSK
      Mapper/Demapper
    Coding
      5G LDPC
      Polar/Conv/Turbo
    Channels
      AWGN/Rayleigh
      3GPP 38.901
    OFDM/5G NR
      Resource Grid
      PUSCH/PDSCH
    MIMO
      Precoding
      Equalization
```

통신 수업에서 배운 거의 모든 게 여기에.

<!--
PrecodingEqualization

통신 수업에서 배운 거의 모든 게 여기 들어 있다고 보시면 됩니다.

변조부터 채널 코딩, 3GPP 표준 채널 모델, OFDM, 5G NR, MIMO까지. 

세션 2에서 이 블록들을 직접 끼워 맞춰서 link chain 하나를 만들어볼 거예요.
-->

---

# Sionna RT — Ray Tracer

```mermaid
graph LR
  Scene[3D Scene] --> RT
  Tx[Tx/Rx 위치] --> RT
  Mat[재료 속성] --> RT
  RT[Sionna RT<br/>Mitsuba 3 + Dr.Jit]
  RT --> Paths[Multi-paths<br/>반사/회절]
  RT --> CIR[CIR]
  RT --> Map[Coverage Map]
  style RT fill:#d4f4dd
```

**세계 최초의 미분 가능 무선 ray tracer** · Digital twin 엔진

<!--
여기가 Sionna의 가장 차별적인 부분. 세계 최초의 미분 가능 무선 ray tracer입니다.

3D 도시 모델에 송수신기 두 개 박으면 — 모든 반사/회절 경로, CIR, coverage map이 다 나옵니다. 

그리고 재료 속성에 대해서도 gradient를 흘릴 수 있어서, 
측정 데이터로부터 재료의 전파 특성을 거꾸로 학습하는 것도 가능해요.
-->

---

# Sionna SYS — 시스템 레벨

```mermaid
graph TB
  SYS[Sionna SYS]
  SYS --> C[다중 셀<br/>Hex grid]
  SYS --> U[Mobility]
  SYS --> Sch[스케줄러<br/>PF/RR]
  SYS --> LA[Link Adaptation<br/>Power Control]
```

본 강의에선 **PHY + RT 위주**, SYS는 세션 6에서 자료만 안내.

<!--
SYS는 1.0부터 추가된 비교적 새 모듈. 

셀이 여러 개, 사용자가 여러 명, 스케줄러가 돌고 — 시스템 KPI를 보는 레벨.
6시간으로 다 다루기엔 무리라서 본 강의에서는 PHY + RT 위주. 

SYS에 관심 있는 분들을 위해 세션 6에서 자료만 안내합니다.
-->

---

# 데이터 흐름

```mermaid
graph LR
  Scene[3D 환경] --> RT[RT]
  RT --> CIR[CIR]
  CIR --> PHY[PHY]
  Bits[정보 비트] --> PHY
  PHY --> Sig[신호]
  Sig --> KPI[BER/Throughput]
  style RT fill:#d4f4dd
  style PHY fill:#d4e4f4
```

RT는 **현실 채널**을 만들고, PHY는 **그 위에 신호**를 흘린다.

<!--
두 모듈이 합쳐지는 방식. RT가 만든 CIR을 그대로 PHY의 채널로 꽂으면 — 
3GPP CDL 같은 통계 모델 대신 실제 도시 환경의 채널로 BER을 측정할 수 있습니다.

Day 2 후반에서 이 합체를 직접 보여드릴 거예요.
-->

---

# 기술 스택 메모

| 모듈 | 기반 |
| :--- | :--- |
| PHY · SYS | **PyTorch** (2.x부터) |
| RT | Mitsuba 3 + Dr.Jit |

- 1.x = TensorFlow, 2.x = PyTorch
- 본 강의는 **2.x 기준**

<!--
한 가지 주의 — 인터넷에 떠도는 Sionna 코드 중 상당수가 TensorFlow 기반입니다. 
1.x 시절이라 그래요.

2025년에 2.0이 나오면서 PyTorch로 전환됐고, 
우리는 2.x 기준으로 진행합니다. 옛 튜토리얼 보실 땐 버전 확인하세요.
-->

---
layout: section
hideInToc: false
---

# Part 4 — 환경 띄우기

시연은 Colab이 아니라 연구실 서버 + Streamlit

---

# 데모 환경 — 한눈에

```mermaid
graph LR
  Dev[강의자 노트북<br/>macOS] -->|rsync| Ou[ou 서버<br/>Ubuntu · RTX 3090]
  Ou --> D[Docker<br/>nvidia runtime]
  D --> Stack[Sionna 2.x<br/>PyTorch · Python 3.12]
  D --> ST[Streamlit<br/>:8501]
  ST -->|SSH tunnel| Brow[브라우저<br/>localhost:8501]
  style Ou fill:#d4f4dd
  style ST fill:#ffe4b5
```

오늘 시연은 보이는 건 **Streamlit 웹앱**

<!--
강의 환경 한눈에. 코드는 제 노트북에서 짜고, rsync로 ou 서버에 동기화. 

ou는 RTX 3090 달린 Ubuntu 머신이고, 거기서 Docker 컨테이너 안의 Sionna가 돕니다.

결과는 Streamlit 웹앱으로 떠 있고, SSH 터널을 통해 강의장 화면에서 브라우저로 보고 있는 거예요.
-->

---
layout: cols
---

# 왜 Colab이 아닌가

::left::

### Colab

- 빠른 시작
- 90분 세션 제한
- GPU 가변 (T4/A100 랜덤)

::right::

### 이 강의 방식

- RTX 3090 24GB
- 강의 내내 유지
- 코드가 자산 (git repo)

<br>

→ 강의 후 학생이 **repo를 그대로 들고 갈 수 있음**

<!--
Colab도 좋은 선택지인데 강의 환경으론 한계가 있어요. 
90분쯤 지나면 GPU가 바뀌거나 끊기고, T4와 A100을 무작위로 받습니다.

우리는 RTX 3090을 강의 내내 점유하고, 코드가 정리된 git repo로 남기 때문에 — 
강의 끝나고 학생들이 그대로 clone해서 본인 환경에 띄울 수 있어요. 재현성이 다른 차원입니다.
-->

---

# 프로젝트 구조

```mermaid {scale: 0.85}
graph TB
  Repo[sionna-lecture/]
  Repo --> App[app/<br/>Streamlit 데모]
  Repo --> Src[src/<br/>정리된 코드]
  Repo --> Bl[blender/]
  Repo --> Sc[scripts/<br/>사전 계산]
  Repo --> Doc[docker/]
  App --> Pages[pages/<br/>1_Link_Level<br/>2_Visualization<br/>3_Ray_Tracing<br/>4_Blender_Gallery<br/>5_Beyond]
  Src --> Phy[phy/]
  Src --> Rt[rt/]
  Src --> Viz[viz/]
  style App fill:#ffe4b5
  style Src fill:#d4e4f4
```

**데모는 얇게, 코어 로직은 따로** — `app/` 은 표면, `src/` 는 자산.

<!--
두 레이어로 나눠놨어요. 

app/은 강의장에서 화면에 보이는 표면 — Streamlit 페이지들.
src/는 실제 Sionna 활용 코드. 강의 후 학생들이 들여다보고 가져다 쓸 자산. 

데모는 얇게, 코어 로직은 따로 분리하는 구조입니다.
-->

---

# 강의 중 워크플로우

```mermaid {scale: 0.8}
sequenceDiagram
  participant Dev as 강의자 노트북
  participant Ou as ou (RTX 3090)
  participant Br as 브라우저
  Dev->>Ou: make sync (rsync)
  Dev->>Ou: make up (docker)
  Ou->>Ou: Streamlit 기동
  Dev->>Ou: make port (tunnel)
  Br->>Dev: localhost:8501
  Dev->>Br: 라이브 시연
```

<!--
강의 흐름은 이렇게 — 강의 전에 make sync make up make port 세 번 치면 환경 준비 끝.
강의 중에 코드를 수정해야 하면 노트북에서 편집하고 make sync 한 번 더, 브라우저 새로고침. 

학생들 앞에서 실시간으로 코드를 고치는 것도 가능합니다.
-->

---

# 3개 명령이 전부

```bash
make sync   # 코드 동기화
make up     # 컨테이너 기동
make port   # 터널 → :8501
```

- 학생이 가져갈 것 = `git clone` + 위 3 명령
- Docker / CUDA 드라이버 / conda 몰라도 됨 — `make`만 알면 됨

<!--
Docker, CUDA 드라이버, conda 다 몰라도 됩니다. make 세 번이면 끝.
학생들이 본인 연구실 GPU 서버에 그대로 옮겨도 동일하게 작동하도록 만들었어요.
-->

---

# Home

🔗 **[http://localhost:8501/](http://localhost:8501/)**

- 사이드바에 5개 페이지 — 한 세션에 한 페이지
- 다음 슬라이드부터 각 페이지를 짧게 둘러봅니다.

<!--
지금 화면이 Home 페이지. 사이드바에 다섯 개 페이지가 있고, 각 페이지가 한 세션에 대응합니다.

세션 1은 오버뷰니까 Home에 머무르되, 다음 슬라이드부터 각 페이지가 어떻게 생겼는지 살짝 보여드릴게요.
-->

---

# 세션 2 · Link Level

🔗 **[http://localhost:8501/Link_Level](http://localhost:8501/Link_Level)**

- 사이드바에서 변조·채널·Eb/N0를 바꾸면 **실시간으로** constellation과 BER 곡선이 갱신

<!--
세션 2에서 사용할 페이지. 사이드바에서 modulation, channel, Eb/N0를 슬라이더로 바꾸면 — 
오른쪽 constellation과 BER 곡선이 실시간으로 갱신됩니다.

변조 방식별, 채널별 차이를 눈으로 비교할 수 있어요. 자세한 건 다음 세션에서.
-->

---

# 세션 3 · Visualization

🔗 **[http://localhost:8501/Visualization](http://localhost:8501/Visualization)**

- Eye diagram · 채널 주파수 응답 · **논문/발표용 그림**까지

<!--
세션 3은 시각화. Eye diagram, 채널 주파수 응답, 그리고 논문/발표용 publication-style 그림까지.

SNR을 떨어뜨리면 눈이 닫히는 게 화면에서 그대로 보입니다. 
본인 발표 자료의 그림 퀄리티를 한 단계 올리는 팁들을 담았어요.
-->

---

# 세션 4 · Ray Tracing

🔗 **[http://localhost:8501/Ray_Tracing](http://localhost:8501/Ray_Tracing)**

- 3D scene + Tx/Rx → 반사·회절 경로, coverage map, CIR이 한 화면에

<!--
세션 4부터 Day 2. 3D 도시 scene에 송수신기를 놓으면 — 
반사/회절 경로, coverage map, CIR이 다 시각화됩니다.

Materials (brick, concrete, glass...) 바꾸면 경로 손실이 어떻게 달라지는지도 직접 보여드릴게요.
-->

---

# 소스 코드

🔗 **[github.com/tklee-yonsei/sionna-lecture](https://github.com/tklee-yonsei/sionna-lecture/)**

- 슬라이드 · Streamlit 앱 · `src/` 코어 코드 모두 포함
- `git clone` 후 `make sync` · `make up` · `make port` 세 번이면 같은 화면 재현

<!--
오늘 본 모든 것 — 슬라이드, Streamlit 페이지, 그리고 src/ 안의 코어 코드까지 위 저장소에 있습니다.

본인 환경에 그대로 clone 해서 띄워보고, 본인 연구 주제로 확장하시면 됩니다.
-->

---
layout: outro
---

# 세션 2로 이동

Link-level 시연으로 이어집니다
