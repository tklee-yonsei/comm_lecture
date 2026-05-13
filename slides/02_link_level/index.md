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
title: "세션 2 — Link-level 시뮬레이션 시연"
transition: slide-left
mdc: true
---

<style>
#slidev-goto-dialog { display: none !important; }
</style>

# 세션 2. Link-level 시뮬레이션 시연

[http://100.116.107.68:8501/](http://100.116.107.68:8501/)

<!--
세션 1에서 "GPU + Python + 미분가능"이라 말한 걸 코드로 보여주는 시간.

Sionna 공식 Beginners 튜토리얼 Part 1-2 범위 — Mapper / Channel / Demapper.
-->


---
layout: table-of-contents
hideInToc: true
---

<!--
Part A에서 코드를 한 줄씩 보고, B와 C는 그 코드의 파라미터를 바꿔가며 결과를 비교합니다.
마지막 D에서 — 통신 이론 말고 Python 시스템 관점에서 Sionna를 어떻게 다루는지.
-->

---

## 강의의 한 줄

> 통신 시스템 한 chain이
> **코드 18줄**

<!--
통신 수업에서 BER 곡선 한 점 찍으려면 
변조, 채널, demap, BER 계산을 다 손으로 짜야 했을 거예요.

Sionna에서는 그게 함수 한 개, 본체 18줄짜리 코드가 됩니다.
오늘 그 18줄을 한 줄씩 뜯어보고, 슬라이더로 결과가 어떻게 바뀌는지 직접 확인합니다.
-->


---
layout: section
hideInToc: false
---

# Part A — 4-블록 chain

<!--
통신 chain의 가장 단순한 형태. Mapper / Channel / Demapper / BER.
-->


---

## 핵심 4-블록

```mermaid
graph LR
  Src[BinarySource<br/>비트 생성] --> Map[Mapper<br/>비트→심볼]
  Map --> Ch[Channel<br/>AWGN/Rayleigh]
  Ch --> Dem[Demapper<br/>심볼→LLR]
  Dem --> HD[hard_decisions<br/>+ compute_ber]
  style Map fill:#d4e4f4
  style Ch fill:#d4f4dd
  style Dem fill:#d4e4f4
```

→ Sionna PHY의 모든 link-level chain은 이 골격

<!--
이게 통신 시스템의 가장 추상적인 한 사이클. 
비트가 들어가서 비트가 나오는 것 — 그 사이에 변조, 채널, 복조가 있을 뿐.

5G도 결국 이 골격을 정교화한 거예요. 우리는 가장 단순한 형태부터 시작합니다.
-->


---

## 4-블록을 더 자세히

```mermaid
graph LR
  B[비트<br/>0,1,1,0,...] -->|2bit씩| S[심볼<br/>I+jQ 복소수]
  S -->|채널 통과| R[수신 심볼<br/>잡음 섞임]
  R -->|확률 계산| L[LLR<br/>0보다 클 확률]
  L -->|0/1 결정| BH[복원 비트<br/>0,1,1,1,...]
  style S fill:#d4e4f4
  style R fill:#d4f4dd
  style L fill:#ffe4b5
```

- **Mapper** — 비트를 복소 평면의 점 (constellation point) 으로
- **Channel** — 점에 잡음을 더함
- **Demapper** — 받은 점이 어느 비트일 확률을 LLR로 출력
- **Hard decision** — LLR 부호로 0/1 결정

[http://localhost:8501/Step_by_Step](http://localhost:8501/Step_by_Step)

<!--
추상적으로 보면 — 0과 1의 비트열을 어떻게든 안전하게 보내는 게 목표.

그 사이에 복잡한 채널이 있으니까, 비트를 점으로 그리고 (mapping), 
받은 점에서 거꾸로 비트를 추정 (demapping).
-->


---

## Sionna 클래스 매핑

| 블록 | Sionna 2.x 클래스 |
| :--- | :--- |
| 비트 생성 | `BinarySource()` |
| Mapper | `Mapper("qam", num_bits_per_symbol)` |
| 채널 | `AWGN()` · `FlatFadingChannel(...)` |
| Demapper | `Demapper("app", "qam", num_bits_per_symbol)` |
| 노이즈 변환 | `ebnodb2no(ebno_db, k, coderate)` |
| BER | `compute_ber(bits, bits_hat)` |

→ 각 클래스는 `torch.nn.Module`처럼 호출 가능.

<!--
각 블록이 PyTorch의 nn.Module처럼 동작합니다. 인스턴스 만들고 호출하면 텐서가 흘러요.

한 가지만 미리 짚고 넘어갑시다 — `ebnodb2no` 라는 함수. 다음 슬라이드에서 풀어볼게요.
-->


---

## Eb/N0 — 통신의 SNR 단위

```mermaid
graph LR
  Eb[Eb<br/>비트 1개를 보내는 데<br/>들어간 에너지]
  N0[N0<br/>잡음의 강도]
  R[Eb/N0<br/>비트당 신호 vs 잡음]
  Eb --> R
  N0 --> R
  style R fill:#ffe4b5
```

- $E_b$ — energy per bit (비트당 신호 에너지)
- $N_0$ — noise power spectral density (잡음 강도)
- $E_b/N_0$ — **비트당 SNR**, 통신의 표준 단위
- dB 단위로 표현 — 0 dB = 같음, 10 dB = 신호가 10배 셈

[http://localhost:8501/Step_by_Step](http://localhost:8501/Step_by_Step)

<!--
통신 시뮬레이션 어디서나 보는 단위. 그냥 SNR이 아니라 **비트당** SNR이에요.

왜 비트당? — 변조 방식을 공정하게 비교하기 위해서. 16-QAM은 QPSK보다 한 심볼에 비트를 더 많이 실으니까 심볼당 에너지로 비교하면 불공정해요. **같은 정보 한 비트당 얼마 썼는지**로 통일해서 봅니다.
-->


---

## ebnodb2no — 한 줄로 환산

```python
no = ebnodb2no(
    ebno_db=8.0,              # 8 dB
    num_bits_per_symbol=2,    # QPSK
    coderate=1.0,             # 코딩 없음
)
# no = 노이즈 분산 (선형값)
```

흐름:

```mermaid
graph LR
  In[Eb/N0 dB<br/>예: 8 dB] --> F[ebnodb2no]
  F --> Out[노이즈 분산 N0<br/>예: 0.158]
  Out --> AWGN[AWGN 채널이<br/>이 값으로<br/>잡음 생성]
  style F fill:#d4e4f4
  style Out fill:#d4f4dd
```

<!--
통신 논문은 보통 dB 단위로 SNR을 표현하는데, 실제 시뮬레이션에선 잡음의 분산 값이 필요해요.

이 환산을 손으로 하면 — 변조 차수, 코드율, 대역폭 다 고려해야 해서 잘 틀려요. `ebnodb2no` 한 줄로 안전하게.
-->


---

## simulate_link — 본체 18줄 (1/3)

```python
from sionna.phy.mapping import BinarySource, Demapper, Mapper
from sionna.phy.utils import compute_ber, ebnodb2no, hard_decisions

def simulate_link(modulation, ebno_db, num_bits=100_000, channel="awgn"):
    # 1. 변조 차수 결정
    num_bits_per_symbol = SUPPORTED_MODULATIONS[modulation]
    #   QPSK=2, 16QAM=4, 64QAM=6
    num_symbols = max(1, num_bits // num_bits_per_symbol)
```

<!--
함수의 첫 부분. 변조 방식 이름에서 "한 심볼에 비트를 몇 개 실을지"를 꺼냅니다.

QPSK는 2비트, 16QAM은 4비트, 64QAM은 6비트. 이 숫자가 이 함수 전체를 끌고 가는 단 하나의 핵심 변수.
-->


---

## simulate_link — 본체 (2/3)

```python
    # 2. 블록 인스턴스 생성
    source   = BinarySource()
    mapper   = Mapper("qam", num_bits_per_symbol)
    demapper = Demapper("app", "qam", num_bits_per_symbol)

    # 3. 비트 → 심볼
    bits = source([1, num_symbols * num_bits_per_symbol])
    x    = mapper(bits)

    # 4. Eb/N0를 노이즈 분산으로 환산
    no   = ebnodb2no(torch.tensor(float(ebno_db)),
                     num_bits_per_symbol, coderate=1.0)
```

<!--
블록 3개를 만들고, 비트열을 생성, mapper로 심볼로 변환.

노이즈 분산은 방금 본 `ebnodb2no` 한 줄로.
-->


---

## 잠깐 — 이 호출 문법

```python
source = BinarySource()                            # ← 인스턴스
bits   = source([1, num_symbols * num_bits_per_symbol])  # ← 그 인스턴스를 함수처럼
```

<br>

```mermaid
graph LR
  A["BinarySource()"] -->|클래스 인스턴스 생성| Inst[source]
  Inst -->|"(shape)"| Call["__call__"]
  Call --> Out[비트 텐서]
  style A fill:#d4e4f4
  style Inst fill:#d4f4dd
  style Call fill:#ffe4b5
```

<br>

- `BinarySource()` — 클래스의 **인스턴스 생성** (`nn.Module` 과 동일)
- `(...)` — 인스턴스를 함수처럼 호출 → 내부적으로 `__call__`
- 인자 `[1, N]` — 개수가 아니라 **출력 텐서의 shape**
  - 1번째 차원 = batch · 2번째 = 실제 비트 수

<!--
이 한 줄에 Python 관례 두 개가 한꺼번에 들어 있어요. 
처음 보면 어색할 수 있는 부분이라 짚고 갑니다.

첫째 — **인스턴스를 함수처럼 호출**. `source = BinarySource()` 로 인스턴스를 만들고, 그 인스턴스를 `source(...)` 로 호출. 클래스에 `__call__` 메서드가 있으면 가능한 패턴이고, PyTorch `nn.Module`이 정확히 이 방식이에요.

왜 이렇게? — 무거운 setup은 `__init__`에서 한 번, 가벼운 연산은 `__call__`에서 반복. Mapper나 Demapper도 똑같이 동작합니다.

둘째 — **인자가 개수가 아니라 shape**. `source(100)` 이 아니라 `source([1, 100])`. NumPy의 `np.zeros((1, 100))` 처럼 출력 텐서의 모양을 직접 명시하는 거예요. 
첫 차원이 batch라서 1을 끼워둔 거고, 둘째 차원이 우리가 만들 비트의 실제 개수.

Part D에서 이 패턴들을 한 번 더 정리합니다 — 
Sionna가 결국 PyTorch 라이브러리라는 맥락에서.
-->


---

## simulate_link — 본체 (3/3)

```python
    # 5. 채널 통과 (AWGN 또는 Rayleigh)
    y_plot, y_demap, no_demap = apply_channel(channel, x, no)

    # 6. 심볼 → LLR → 비트
    llr      = demapper(y_demap, no_demap)
    bits_hat = hard_decisions(llr)

    # 7. BER 계산
    ber = float(compute_ber(bits, bits_hat))
    return ber  # + rx/tx 샘플 (시각화용)
```

<!--
채널 통과 후 demapper에 넣고, LLR을 0/1로 결정. 마지막으로 원래 비트와 비교해서 BER 산출.

총 본체 18줄. 시드 처리와 shape 잡는 코드 빼면 더 짧아져요. 이게 통신 chain 한 사이클의 전부입니다.
-->


---

## "한 chain = 18줄" — 정리

```mermaid {scale:0.55}
graph TB
  L1[1-3줄: 변조 차수 결정]
  L2[4-6줄: 블록 인스턴스]
  L3[7-8줄: 비트→심볼]
  L4[9줄: Eb/N0 환산]
  L5[10줄: 채널 통과]
  L6[11-12줄: 복조]
  L7[13줄: BER]
  L1 --> L2 --> L3 --> L4 --> L5 --> L6 --> L7
  style L5 fill:#d4f4dd
  style L7 fill:#ffe4b5
```

→ 통신 chain이 PyTorch 모듈 7번 호출하면 끝

<!--
18줄이라고 했지만 실제 핵심 호출은 7번. 이걸로 통신 시스템 한 사이클이 완성됩니다.

이게 Sionna의 위력 — 추상화 레벨이 적절해서, 복잡한 통신 시스템도 짧게 표현됩니다.
-->


---

## 라이브 — Link Level 페이지

🔗 **[http://localhost:8501/Link_Level](http://localhost:8501/Link_Level)**

- 선택: QPSK · AWGN · Eb/N0 = 8 dB
- 우측: constellation 4점이 깨끗하게 보임
- 페이지 하단 **"코드 보기"** 펼치기 → 위 코드와 동일

<!--
페이지로 가서 — QPSK, AWGN, 8 dB로 시작. constellation이 4점으로 깨끗하게 보이죠. BER도 거의 0.

페이지 맨 아래 "코드 보기" 펼치면 방금 본 코드가 그대로 들어있습니다. **화면에 보이는 모든 게 이 함수 호출 결과**예요.
-->


---
layout: cols
---

## Constellation 보는 법

::left::

```mermaid {scale: 0.85}
graph LR
  TX[ideal<br/>빨간 X 표시] -.이상적 위치.-> Plot[I-Q 평면]
  RX[rx 샘플<br/>파란 점들] -.노이즈 영향.-> Plot
  style TX fill:#ffd4d4
  style RX fill:#d4e4f4
```

<br>

- **빨간 X** — Mapper가 보낸 이상적 점 (constellation point)
- **파란 점들** — 채널 통과 후 받은 심볼들
- 구름이 X 주변에 모이면 노이즈 작음
- 구름이 다른 영역까지 침범하면 에러 발생

::right::

![](./img/constellation.png)

<div class="text-xs text-gray-500 mt-1 text-center">QPSK · AWGN · 8 dB</div>

<!--
Constellation 그림에서 빨간 X는 "보낸 점", 파란 구름은 "받은 점". 구름이 빨간 X 주변에 머무를수록 깨끗한 채널.

구름이 옆 영역까지 넘어가면 — demapper가 잘못된 심볼로 결정해서 BER 에러가 발생합니다.
-->


---
layout: section
hideInToc: false
---

# Part B — 변조 방식별 BER

<!--
같은 chain, 변조만 바꾸면 어떻게 달라지나.
-->


---

## 세 가지 변조

| | bits/symbol | 심볼 수 | 효율 |
| :--- | :--- | :--- | :--- |
| QPSK | 2 | 4 | × 1 |
| 16-QAM | 4 | 16 | × 2 |
| 64-QAM | 6 | 64 | × 3 |

<br>

```mermaid
graph LR
  Q[QPSK<br/>4점] --> M[16QAM<br/>16점] --> H[64QAM<br/>64점]
  Q -. 효율 ↑ .-> H
  H -. 잡음 견딤 ↓ .-> Q
  style Q fill:#d4e4f4
  style H fill:#ffd4d4
```

<!--
같은 시간에 더 많은 비트를 보내려면 한 심볼에 더 많은 비트를 실어야 합니다. 16-QAM은 4비트, 64-QAM은 6비트.

대신 점들이 빽빽해져서 같은 노이즈에서도 잘못 결정할 확률이 올라갑니다. **효율과 견고함의 트레이드오프**.
-->


---

## 같은 8 dB, 다른 변조

```mermaid
graph LR
  subgraph QPSK_8["QPSK · 8 dB"]
    Q1[4점이 깨끗]
    Q2[BER ≈ 0]
  end
  subgraph QAM64_8["64QAM · 8 dB"]
    H1[64점 빽빽]
    H2[BER ≈ 10⁻¹]
  end
  style QPSK_8 fill:#d4f4dd
  style QAM64_8 fill:#ffd4d4
```

<br>

- **QPSK** — 한 칸이 평면의 1/4. 잡음이 와도 못 넘어옴
- **64-QAM** — 한 칸이 평면의 1/64. 잡음 조금만 와도 옆 칸 침범

<!--
직관적으로 — 같은 평면을 4칸으로 나누면 각 칸이 크고, 64칸으로 나누면 각 칸이 작습니다.

칸이 작으면 잡음이 조금만 흔들어도 옆 칸으로 넘어가요. 그래서 같은 노이즈에서 BER이 폭발적으로 늘어납니다.
-->


---

## 라이브 — Modulation 슬라이더

🔗 **[Link_Level](http://localhost:8501/Link_Level)** - Modulation 셀렉터

🔗 **[Step_by_Step](http://localhost:8501/Step_by_Step)**

체크포인트:

- **QPSK · 8 dB** → 4점 깨끗, BER ≈ 0
- **16-QAM · 8 dB** → 16점, 약간 흐려짐
- **64-QAM · 8 dB** → 64점, 군집이 서로 침범

<!--
선택에서 변조를 QPSK → 16-QAM → 64-QAM 으로 바꿔봅니다. Eb/N0는 8 dB로 고정.

QPSK는 4개의 깨끗한 점, 16-QAM도 아직 분리 가능, 64-QAM에선 점들이 서로 밀집해서 노이즈 안에 묻히기 시작해요.
-->


---

## BER vs Eb/N0 — 정의

```mermaid
graph LR
  S[Eb/N0 sweep<br/>-2 ~ 16 dB] --> R[각 점에서<br/>BER 측정]
  R --> P[곡선 그리기<br/>로그 스케일]
  P --> Z[왼쪽이 좋음<br/>같은 BER을<br/>더 적은 에너지로]
  style Z fill:#d4f4dd
```

- 가로축 — Eb/N0 (dB)
- 세로축 — BER (로그 스케일)
- 통신 곡선의 표준 표현 방식

<!--
통신 논문 어디나 나오는 그 곡선. 가로축이 SNR, 세로축이 BER이고, BER은 로그 스케일.

"왼쪽 곡선이 좋다" — 같은 BER을 더 적은 송신 에너지로 달성한다는 의미.
-->


---

## 라이브 — Sweep 버튼

🔗 **[Link_Level](http://localhost:8501/Link_Level)** · **BER vs Eb/N0 sweep** 버튼

```mermaid
graph LR
  S[Sweep 버튼] --> R[3 변조 × 2 채널<br/>= 6개 곡선]
  R --> O[로그 스케일<br/>왼쪽이 좋음]
```

- 굵은 선 = 현재 선택 옵션
- 수직 점선 = 현재 슬라이더 위치

<!--
sweep 버튼을 누르면 — 3 변조 × 2 채널 = 6개 BER 곡선이 한 번에 나옵니다.

한 번 누르면 캐시되니까 두 번째부터는 즉시.
-->


---
layout: cols
---

## AWGN 곡선 해석

::left::

```mermaid {scale: 0.85}
graph LR
  Q[QPSK<br/>왼쪽 끝] --> M[16QAM<br/>~3 dB 오른쪽] --> H[64QAM<br/>~4 dB 오른쪽]
  style Q fill:#d4f4dd
  style H fill:#ffd4d4
```

<br>

- 비교 대상 — **AWGN uncoded 실선 3개** (LDPC·Rayleigh 곡선은 무시)
- 같은 BER 10⁻³ 달성에:
  - QPSK ≈ 7 dB
  - 16-QAM ≈ 10 dB
  - 64-QAM ≈ 14 dB

→ **고차 변조는 효율 ↑, 에너지 ↑**

::right::

![AWGN BER curves — 3 modulations × 2 channels × 2 coding](./img/awgn_curve.png)

<!--
AWGN 실선 곡선만 봤을 때 — QPSK가 가장 왼쪽 (= 같은 BER을 더 낮은 SNR에서 달성).

16-QAM, 64-QAM 순으로 오른쪽으로 밀려있어요. **고차 변조는 더 많은 에너지를 요구**합니다.
-->


---

## Part B 정리

```mermaid
graph TB
  Eff[효율 ↑<br/>같은 시간에<br/>더 많은 비트]
  Pow[전력 ↑<br/>같은 BER을 위해<br/>더 많은 에너지]
  Eff <-->|trade-off| Pow
  style Eff fill:#d4f4dd
  style Pow fill:#ffe4b5
```

- 변조차수 ↑ → 스펙트럼 효율 ↑
- 동시에 → 같은 BER을 위해 더 높은 Eb/N0 필요
- 실제 5G — 채널 품질을 보고 변조를 동적으로 선택 (AMC)

<!--
5G가 채널 좋을 때 64-QAM, 나쁠 때 QPSK를 쓰는 이유가 이 곡선 때문이에요.

이걸 Adaptive Modulation이라고 부릅니다. 적절히 골라 쓰면 효율과 견고함을 둘 다 챙길 수 있어요.
-->


---
layout: section
hideInToc: false
---

# Part C — 채널 모델 비교

<!--
AWGN과 Rayleigh — 같은 chain, 다른 채널.
-->


---

## 두 채널의 수식

**AWGN** — 텍스트북 baseline

$$y = x + n, \quad n \sim \mathcal{CN}(0, N_0)$$

**Rayleigh-flat** — SISO block fading

$$y = h \cdot x + n, \quad h \sim \mathcal{CN}(0, 1)$$

```mermaid
graph LR
  X[심볼 x] --> AW[AWGN<br/>+n] --> Y1[y = x + n]
  X --> RY[Rayleigh<br/>·h then +n] --> Y2[y = hx + n]
  style AW fill:#d4f4dd
  style RY fill:#ffe4b5
```

<!--
AWGN은 잡음만 더해지는, 통신 수업의 첫날 채널.

Rayleigh-flat은 거기에 **랜덤한 곱셈 h가 추가**됩니다. h는 매번 새로 추첨되는 복소 가우시안 — 채널이 좋을 때도 나쁠 때도 있는 페이딩.
-->


---

## 코드 — 두 채널 분기

```python
# src/phy/channels.py
from sionna.phy.channel import AWGN, FlatFadingChannel

def apply_channel(name, x, no):
    if name == "awgn":
        y = AWGN()(x, no)
        return y, y, no

    elif name == "rayleigh-flat":
        # SISO flat block fading, one h per symbol, ZF equalized.
        n = x.shape[-1]
        x_b = x.reshape(n, 1)
        channel = FlatFadingChannel(num_tx_ant=1, num_rx_ant=1, return_channel=True)
        y_b, h = channel(x_b, no)

        h_flat = h.reshape(-1)
        y_flat = y_b.reshape(-1)
        y_eq_flat = y_flat / h_flat
        no_eq = no / (h_flat.abs() ** 2)

        return y_flat.reshape(1, n), y_eq_flat.reshape(1, n), no_eq.reshape(1, n)

    # _ensure_channel(name) above means we never reach here, but mypy/readers
    # appreciate the explicit dead branch.
    raise AssertionError(f"unreachable: {name!r}")
```

<!--
Rayleigh에선 한 가지 더 — 등화(equalization). 채널 h를 알면 받은 y를 h로 나눠서 x를 복원할 수 있어요. Zero-Forcing이라고 부릅니다.

단점은 h가 작을 때 노이즈도 같이 증폭된다는 것. 마지막 줄의 `no / |h|²` 가 그 효과를 노이즈 분산에 반영합니다.
-->


---

## 라이브 — 채널 토글

🔗 **[Link_Level](http://localhost:8501/Link_Level)** · Channel 라디오

체크포인트:

- **AWGN · 8 dB · QPSK** → 깨끗한 4점
- **Rayleigh · 8 dB · QPSK** → 점들이 원형으로 흩어짐

<!--
채널을 Rayleigh로 바꾸면 — constellation 모습이 완전히 달라집니다. 4점이 아니라 4개의 호처럼 퍼져요.

이게 등화 *전*의 모습이에요. 페이지 캡션에 적혀있듯이, 페이딩 h의 변화가 진폭으로 흔들리는 거.
-->


---

## BER 곡선 비교

```mermaid
graph TB
  subgraph AWGN_C["AWGN — 가파른 폭포"]
    A1[10dB → 10⁻³]
    A2[12dB → 10⁻⁵]
  end
  subgraph Ray_C["Rayleigh — 완만한 경사"]
    R1[10dB → 10⁻¹]
    R2[20dB → 10⁻³]
  end
  style AWGN_C fill:#d4f4dd
  style Ray_C fill:#ffe4b5
```

- AWGN — SNR 조금만 올려도 BER 폭락
- Rayleigh — SNR을 한참 올려야 BER이 떨어짐
- 같은 BER 10⁻³ 달성에 **~10 dB 차이**

<!--
같은 QPSK라도 채널이 바뀌면 곡선 모습이 완전히 달라요.

AWGN은 가파른 폭포 모양, Rayleigh는 완만한 경사. 같은 BER을 위해 10 dB 정도 더 보내야 한다는 의미.
-->


---

## 왜 Rayleigh가 어려운가

🔗 **[Channel_Models](http://localhost:8501/Channel_Models)** · 채널 모델

```mermaid
graph LR
  H[h 추첨] --> Q[h 크기 확인]
  Q -->|h 큼| Good[좋은 채널<br/>거의 AWGN]
  Q -->|h 작음| Bad[나쁜 채널<br/>잡음 증폭]
  Bad --> Err[에러 폭증]
  style Bad fill:#ffd4d4
  style Err fill:#ffd4d4
```

- 평균적으로는 AWGN과 같은 잡음
- 하지만 **h가 가끔 매우 작아짐 → 그 순간 BER 폭증**
- 평균 BER이 이 "나쁜 순간"들에 지배됨

<!--
Rayleigh가 어려운 본질적 이유 — 평균 SNR은 같아도 **나쁜 순간이 반드시 발생**한다는 것.

그 나쁜 순간에 한꺼번에 많은 에러가 나오고, 전체 평균 BER을 끌어올립니다. 이걸 "fading-limited"라고 불러요.
-->


---

## Part C 정리

```mermaid
graph LR
  Real[실제 무선 환경<br/>모바일/와이파이] -.닮음.-> Ray[Rayleigh]
  Wire[유선 baseline<br/>광케이블] -.닮음.-> AW[AWGN]
  style Ray fill:#ffe4b5
  style AW fill:#d4f4dd
```

<br>

- AWGN — 텍스트북 baseline. 광케이블에 가까움
- Rayleigh — 실제 모바일 무선 환경에 가까움
- **다양성 (diversity)** — 통신 연구의 큰 주제 (안테나/시간/주파수 여러 개)

<!--
실제 우리가 쓰는 무선 환경은 Rayleigh에 가깝습니다.

그래서 통신 연구의 큰 줄기 중 하나가 **다양성** — 안테나 여러 개, 시간 여러 슬롯, 주파수 여러 톤을 써서 "모든 채널이 동시에 나빠질 확률"을 낮추는 거예요.
-->


---
layout: section
hideInToc: false
---

# Part D — Python 관점

<!--
통신 이론에서 빠져나와, **Python 개발자 관점**에서 Sionna 보기.
-->


---

## 통신 도구가 아니라 PyTorch 라이브러리

```mermaid
graph LR
  P[PyTorch] --> S[Sionna<br/>도메인 특화 모듈]
  S --> M[Mapper<br/>= nn.Module]
  S --> A[AWGN<br/>= nn.Module]
  S --> D[Demapper<br/>= nn.Module]
  style P fill:#ee4c2c,color:#fff
  style S fill:#76b900,color:#fff
```

→ **PyTorch 써본 사람한텐 익숙한 패턴**

<!--
Sionna를 따로 떼어놓고 보면 새 도구 같지만, 실제로는 PyTorch 위에 올린 도메인 특화 라이브러리예요.

torchvision, torchaudio 같은 위치에 있다고 보시면 됩니다. nn.Module 패턴, 텐서 in/out, 그게 전부.
-->


---

## Callable 패턴

```python
# 1. 인스턴스화 (한 번만)
mapper = Mapper("qam", 2)

# 2. __call__ (반복)
x1 = mapper(bits1)   # OK
x2 = mapper(bits2)   # 같은 인스턴스, 다시 호출 OK
```

---

## Callable 패턴 2

같은 패턴:

```mermaid
graph LR
  C[클래스<br/>인스턴스] --> Call1[호출 1]
  C --> Call2[호출 2]
  C --> CallN[호출 N]
  style C fill:#d4e4f4
```

- `BinarySource()`, `Mapper(...)`, `AWGN()`, `Demapper(...)` 다 똑같음
- **stateful + callable** — PyTorch 모듈의 표준 패턴

<!--
통신 블록을 함수처럼 호출하는 게 어색해 보일 수 있는데, PyTorch의 표준 패턴이에요.

무거운 setup은 `__init__`에서 한 번, 가벼운 연산은 `__call__`에서 반복. transformer 모델 만들 때랑 같은 구조.
-->


---

## 디버깅 = Tensor shape 추적

```python
bits = source([1, 200])           # (1, 200)   bool
x    = mapper(bits)               # (1, 100)   complex64  (QPSK: 2bit→1심볼)
y    = AWGN()(x, no)              # (1, 100)   complex64
llr  = demapper(y, no)            # (1, 200)   float32    (심볼→비트당 LLR)
bhat = hard_decisions(llr)        # (1, 200)   bool
ber  = compute_ber(bits, bhat)    # scalar
```

→ **모든 디버깅의 핵심 = shape 변화 추적**

<!--
통신 chain의 디버깅 = PyTorch 모델 디버깅과 똑같아요. `print(x.shape)` 가 답.

비트 200개 → 심볼 100개 (QPSK는 2:1), 심볼 100개 → LLR 200개 (각 비트당). 이 비율이 안 맞으면 그 자리가 버그.
-->


---

## 첫 차원 = batch

```mermaid {scale:0.8}
graph LR
  Shape["shape = (batch, ...)"]
  Shape --> B1[배치 1번에<br/>1개 시뮬]
  Shape --> B100[배치 1번에<br/>100개 시뮬]
  Shape --> B1000[배치 1번에<br/>1000개 시뮬]
  style B1000 fill:#d4f4dd
```

```python
# 1개 시뮬레이션
bits = source([1, 200])      # (1, 200)

# 1000개 병렬 시뮬레이션 — 코드 한 군데만 바꿈
bits = source([1000, 200])   # (1000, 200)
```

→ **batch만 키우면 GPU 활용도 ↑**

<!--
PyTorch 관례 — 첫 차원이 항상 batch. Sionna도 똑같음.

1개 시뮬레이션 짠 다음 batch만 1000으로 키우면 — 1000개를 동시에 GPU에서 돌립니다. 코드 수정 한 곳.
우리 `simulate_link` 도 batch=1이지만, 더 큰 sweep 돌릴 땐 batch만 키워서 처리량을 올릴 수 있어요.
-->


---

## 시스템 관점에서 본 src/phy

```mermaid
graph TB
  Repo[src/phy/]
  Repo --> Chains[chains.py<br/>chain 조립]
  Repo --> Channels[channels.py<br/>채널 어댑터]
  Repo --> Ber[ber.py<br/>sweep 헬퍼]
  Chains --> Sionna[sionna.phy.*<br/>외부 의존성]
  Channels --> Sionna
  style Sionna fill:#76b900,color:#fff
```

- `chains.py` — Sionna 블록을 조합해서 시뮬레이션 함수 제공
- `channels.py` — Sionna 채널을 우리 인터페이스로 래핑
- `ber.py` — sweep 같은 분석 헬퍼

<!--
일반적인 Python 프로젝트 구조 그대로. 외부 라이브러리 (Sionna) 를 우리 도메인 인터페이스로 한 번 감싸는 거.

`apply_channel(name, x, no)` 같은 우리 함수가 — `if name == "awgn":` 으로 분기해서 Sionna 클래스를 호출. **adapter 패턴**이에요.
-->


---

## simulate_link — 내부 구조

```mermaid {scale:0.6}
graph TB
  Compat[simulate_awgn<br/>backwards-compat]
  Main[simulate_link<br/>공개 API]
  U[_run_uncoded<br/>private 헬퍼]
  L[_run_ldpc<br/>private · 확장 영역]
  R[LinkResult<br/>frozen dataclass]

  Compat -->|위임| Main
  Main -->|coding=none| U
  Main -.coding=ldpc.-> L
  U --> R
  L -.-> R

  style Compat fill:#f4e4d4
  style Main fill:#76b900,color:#fff
  style U fill:#d4e4f4
  style L fill:#e0e0e0,color:#666
  style R fill:#ffe4b5
```

- **simulate_link** — 검증 + 분기. 사용자가 호출하는 유일한 함수
- **_run_uncoded / _run_ldpc** — 분기별 구현. underscore = private 관례
- **LinkResult** — `frozen=True` 불변 결과 객체
- **simulate_awgn** — 옛 호출 호환용 shortcut

<!--
익숙한 Python 패턴들이에요. **Dispatcher** (인자에 따라 분기), **Facade** (복잡한 내부를 단순 API로 가림), **Frozen dataclass** (불변 결과). 모두 통신과 무관한 시스템 설계 패턴입니다.

_run_ldpc 점선 부분은 오늘 강의 범위 밖이지만 코드에는 들어있어요. 이렇게 분기로 깔끔하게 추가할 수 있는 게 dispatcher 패턴의 장점.

LinkResult 가 frozen인 이유 — 시뮬레이션 결과는 일단 만들어지면 안 바뀌어야 함. 캐싱이나 비교를 안전하게 하기 위해.
-->


---

## 확장하기 — 본인 채널 추가

```python
# channels.py 에 분기 한 줄 추가
def apply_channel(name, x, no):
    if name == "awgn":
        ...
    elif name == "rayleigh-flat":
        ...
    elif name == "my-custom":              # ← 추가
        return my_channel(x, no)
```

- 새 채널 모델: 함수 하나
- 새 변조: `SUPPORTED_MODULATIONS` 딕셔너리에 한 줄
- 새 분석: `ber.py` 같은 헬퍼 추가

<!--
본인 연구에 새 채널 모델이 필요하면 — 함수 하나 추가하고 분기에 한 줄. 그게 전부.

통신 이론 깊이 아는 것보다, 이렇게 모듈을 깔끔하게 끼워 맞추는 능력이 실제 연구 코드에서 더 중요해요.
-->


---

## Part D 메시지

```mermaid
graph LR
  T1[PyTorch 패턴] --> S[Sionna<br/>친숙함]
  T2[Shape 추적] --> S
  T3[Adapter 래핑] --> S
  T4[Batch 차원] --> S
  style S fill:#76b900,color:#fff
```

→ **통신 이론 깊이 몰라도, Python 시스템 감각이 있으면 충분.**

<!--
이게 오늘 가져가셔야 할 핵심 메시지 중 하나예요.

Sionna는 통신 도구가 아니라 PyTorch 라이브러리이고, Python으로 시스템을 다뤄본 사람한테는 진입장벽이 거의 없어요. **통신 이론은 점진적으로 채우면 됩니다.**
-->


---
layout: section
hideInToc: false
---

# 마무리


---

## 오늘 본 것

```mermaid
graph LR
  C[simulate_link<br/>본체 18줄] --> A[Sionna API<br/>7번 호출]
  A --> B[변조 비교<br/>3 × constellation]
  A --> Ch[채널 비교<br/>2 × BER 곡선]
  A --> Py[Python 패턴<br/>PyTorch 그대로]
  style C fill:#d4e4f4
  style A fill:#d4f4dd
  style Py fill:#ffe4b5
```

- **18줄짜리 함수** 하나로 통신 chain 한 사이클
- 슬라이더만 바꿔도 — 변조 비교, 채널 비교, BER 곡선
- 도구는 결국 **PyTorch 라이브러리**

<!--
Sionna가 통신 연구의 진입장벽을 어떻게 낮췄는지 보셨을 거예요.

옛날엔 학기 프로젝트로나 만들던 BER 곡선이, 이제는 슬라이더 한 번에 나옵니다. **추상화의 힘**.
-->


---

## 더 알고 싶다면

Sionna 공식 Beginners 튜토리얼:

- **Hello, world!** — 가장 짧은 시작
- **Part 1: Getting Started** — 우리가 본 범위
- **Part 2: Differentiable** — 시뮬레이션이 PyTorch 학습 그래프와 연결되는 모습
- **Part 3: Advanced** — OFDM, 5G NR 까지
- **Part 4: Learned Receivers** — 신경망 수신기

🔗 [nvlabs.github.io/sionna/phy/tutorials/beginners.html](nvlabs.github.io/sionna/phy/tutorials/beginners.html)

<!--
오늘 우리가 본 건 Sionna 공식 Beginners 튜토리얼 Part 1-2 정도 범위. 충분히 깊이 들어갔다고 보시면 됩니다.

시뮬레이션 자체에 신경망을 학습시키는 Part 3-4는 본 강의 범위 밖. 관심 있으시면 위 링크에 나와있어요.
-->


---

## 다음 — 세션 3

```mermaid
graph LR
  Now[지금<br/>코드 → 결과] --> Next[세션 3<br/>결과를 잘 보여주기]
  Next --> V1[Eye Diagram]
  Next --> V2[Channel Frequency Response]
  Next --> V3[Publication 스타일]
  style Next fill:#ffe4b5
```

🔗 **[/Visualization](http://localhost:8501/Visualization)** 로 이동.

<!--
세션 2에선 **어떻게 시뮬레이션을 돌리는가**에 집중했어요.

세션 3에선 같은 결과를 **어떻게 보여줄 것인가** — Eye diagram, 채널 주파수 응답, 그리고 본인 논문/발표에 그대로 가져다 쓸 수 있는 그림 패턴들.
-->


---
layout: outro
---

# 잠깐 쉬고, 세션 3

결과 시각화로 이어집니다
