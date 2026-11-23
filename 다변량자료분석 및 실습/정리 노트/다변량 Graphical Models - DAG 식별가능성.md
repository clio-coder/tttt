# 다변량자료분석 및 실습 — Graphical Models: DAG 모형의 식별가능성

> **자료:** `다변량_Graphical Models.pdf` (박건웅, 제목 "Identifiability of DAG Models", 본문 80쪽 + 부록, PDF 96쪽). 출처는 **(p.슬라이드 번호)** 로 표시한다(오른쪽 아래 "n/80" 번호).
> **이 자료가 하는 일:** 관측 데이터만으로 **인과 방향(화살표)** 을 찾을 수 있는 조건(식별가능성)을 모형별로 보여 준다. 핵심 질문은 매번 같다: **"어떤 가정을 하면 관측 가능한 신호가 생기고, 그 신호로 무엇을 식별하는가?"** (p.10, p.71)
> 기호·표시 규칙은 [1번 파일](다변량%201-7장%20학습노트%201%20-%20요약·1-2장.md) 머리말과 같다. 중간고사 범위의 개념(조건부분포, 편분산, 이차형식)과 연결되는 곳은 링크로 표시했다.

---

## 0. 한눈에 보기

| 모형 (절) | 가정 | 관측 가능한 신호 | 식별 대상 | 학습 방법 |
| --- | --- | --- | --- | --- |
| 가우스 선형 SEM (2) | 선형, 정규오차, **오차분산이 같음**(또는 비슷함) | 부모를 빼먹으면 (조건부) **분산이 커짐** | DAG (순서 → 부모) | US 알고리즘 |
| 포아송 DAG (3) | 조건부 포아송 | **과대산포** $\mathrm{Var}\gt E$ | DAG | ODS |
| QVF DAG (4) | 조건부 분산이 평균의 2차식 | **상수 적률비(CMR) > 1** (젠센) | DAG | ODS |
| LiNGAM (5) | 선형, **비정규** 독립오차 | 역방향 회귀의 잔차가 회귀변수와 **종속** | DAG | DirectLiNGAM |
| 비선형 가우스 ANM (6) | $X_j=f_j(\text{부모})+\epsilon_j$, 정규오차 | 잎(leaf)의 **로그밀도 곡률이 상수** | DAG | SCORE, DiffAN |
| 유전형 듀오 (7) | 멘델 유전 + 재조합 | 부모 쪽 하플로타입에서만 **전환(switch)** | 알려진 간선의 방향 | 전달 비대칭 점수 |
| 측정오차 회귀 (8) | $W=X+E$, $\mathrm{Cov}(E)=\eta^2I$, 희소성 | 올바른 보정에서 **지지집합(0 아닌 계수)이 가장 작음** | 오차분산 $\eta^2$, 회귀 지지집합 | 근 일치(frugality) 알고리즘 |

**공부 우선순위 (계산·유도가 가능한 것부터):** ① 2절 분산 비교 유도 ② 3절 전체분산 공식으로 과대산포 ③ 4절 젠센 부등식 ④ 1절 인수분해·조건부독립 ⑤ 5절 Darmois–Skitovich 논리 ⑥ 8절 $\beta_1(\delta)$ 계산 ⑦ 6절 곡률 계산 ⑧ 7절은 개념만.

---

## 1. 도입 — 인과 발견과 DAG (p.3\~10)

### 1.1 왜 그래프 모형인가 (p.3\~4)

- **인과 발견(causal discovery):** 변수들 사이의 인과관계를 비지도로 학습. 가장 확실한 방법은 개입 실험(A/B 테스트)이지만 **개입이 불가능한 경우가 많다.**
- 대안: **DAG(방향 비순환 그래프) 모형** — 조건부독립(CI) 관계를 이용해 인과 구조를 찾는다.
- 예 (p.4): 아버지 $X_1$, 어머니 $X_2$, 자녀 $X_3=f(X_1,X_2)$. 조건부독립 집합은

| | 주변 | 조건부 |
| --- | --- | --- |
| $X_1,X_2$ | **독립** $X_1\perp X_2$ | $X_3$가 주어지면 **종속** |
| $X_1,X_3$ | 종속 | $X_2$가 주어져도 종속 |
| $X_2,X_3$ | 종속 | $X_1$이 주어져도 종속 |

  → 부모 둘은 독립이지만 공통 자녀를 조건으로 하면 종속이 된다(**충돌부, collider**, $X_1\to X_3\leftarrow X_2$). "상관은 인과가 아니지만, **독립성은 인과 발견을 도울 수 있다**."

### 1.2 용어 (p.5)

- **부모** $\mathrm{pa}(j)$: $j$로 화살표를 보내는 노드. 예: $\lbrace1,2\rbrace\to3$이면 $\mathrm{pa}(3)=\lbrace1,2\rbrace$.
- **자식** $\mathrm{ch}(j)$: 예: $1\to3$이면 $\mathrm{ch}(1)=\lbrace3\rbrace$.
- **순서(ordering)** $\pi$: 모든 화살표가 앞 → 뒤로 가도록 노드를 나열한 것. 위 예는 $\pi=(1,2,3)$ 또는 $(2,1,3)$ — **유일하지 않을 수 있다.**
- (이후 등장) 자손 $\mathrm{de}(j)$, 조상 $\mathrm{an}(j)$, 잎(leaf) = 자식이 없는 노드, 원천(source) = 부모가 없는 노드.

### 1.3 인수분해 (p.6)

$$P_G(X_1,\dots,X_p)=\prod_{j=1}^pP_j\bigl(X_j\mid X_{\mathrm{pa}(j)}\bigr)$$

- 사슬 $X_1\to X_2\to X_3$: $P(X_1,X_2,X_3)=P_1(X_1)P_2(X_2\mid X_1)P_3(X_3\mid X_2)$.
- 일반적인 연쇄법칙 $P_1(X_1)P_2(X_2\mid X_1)P_3(X_3\mid X_1,X_2)$과 같으려면 $P_3(X_3\mid X_1,X_2)=P_3(X_3\mid X_2)$, 즉 **$X_3\perp X_1\mid X_2$**. 그래프의 "빠진 화살표"가 조건부독립을 뜻한다.
- (연결) 1번 파일 2.7절의 📝 9/28 필기 예( $X_1\to X_2\to X_3$에서 $\mathop{\mathrm{Cor}}\nolimits(X_1,X_3\mid X_2)=0$)가 바로 이 구조다.

### 1.4 두 가지 근본 문제 (p.7)

1. **모형 식별가능성:** 관측 분포가 참 DAG를 **유일하게** 결정하는가? → 추가 가정이 필요(비정규 오차, 같은 오차분산, 개입 등).
2. **식별 가능한 모형의 학습:** 유한 표본, 고차원( $p\gg n$), 이상치, 측정오차, 시계열 의존 같은 어려운 상황에서 **일관성·수렴속도·강건성**이 보장되는 알고리즘.

### 1.5 조건부독립만으로는 방향을 못 정한다 (p.8\~9)

변수 두 개의 세 그래프: $G_1$ (간선 없음), $G_2$ ( $X_1\to X_2$), $G_3$ ( $X_1\leftarrow X_2$).
- 독립 여부로 $G_1$과 $\lbrace G_2,G_3\rbrace$는 구별된다.
- 그러나 $G_2$와 $G_3$는 **같은 조건부독립 관계**를 가지므로 구별할 수 없다. 대부분의 기존 알고리즘은 CI로 **골격(skeleton, 방향 없는 간선)** 만 복원한다.
- 방향을 정하려면 **추가 가정**: ① 함수 관계(예: 선형) ② 분포 가정(정규/비정규, 같은 오차분산 등).

---

## 2. 가우스 선형 SEM (p.12\~20)

### 2.1 정의 (p.12)

**선형 구조방정식 모형(SEM):** 각 변수 = 부모의 선형결합 + 독립 오차

$$X_j=\sum_{k\in\mathrm{pa}(j)}\beta_{k,j}X_k+\epsilon_j,\qquad X=BX+\epsilon$$

$B$는 부모 위치만 0이 아닌 계수행렬. 오차가 $\epsilon_j\sim N(0,\sigma_j^2)$ (서로 독립)이면 $X=(I-B)^{-1}\epsilon$이므로

$$X\sim N\Bigl(0,\ (I_p-B)^{-1}\Sigma_\epsilon(I_p-B)^{-\top}\Bigr),\qquad\Sigma_\epsilon=\mathrm{diag}(\sigma_1^2,\dots,\sigma_p^2)$$

(연결: $\mathrm{Cov}(AX)=A\Sigma A^\top$ — 3장.) ✏️ 슬라이드는 " $\epsilon_j\sim_{iid}N(0,\sigma_j^2)$"로 적었는데 분산이 $j$마다 다르면 "동일분포"가 아니므로 **독립**이 정확한 표현이다.

### 2.2 핵심 아이디어: 결과변수는 원인의 분산을 물려받는다 (p.13, 부록 p.93)

$G_2$: $X_1=\epsilon_1$, $X_2=\beta_1X_1+\epsilon_2$, $\epsilon_j\sim N(0,\sigma^2)$ (**같은 오차분산**).

**전진 선택 (주변분산 비교):**
$$\mathrm{Var}(X_2)=\beta_1^2\sigma^2+\sigma^2\gt\sigma^2=\mathrm{Var}(X_1)\quad(\beta_1\ne0)$$
→ **분산이 작은 쪽이 원인(원천).** 역방향 모형이라면 분산이 큰 변수가 원천이어야 하는데, 같은 오차분산 가정이 그 방향을 배제한다.

**후진 선택 (조건부분산 비교):** 이변량 정규의 조건부분산 $\mathrm{Var}(X_1\mid X_2)=\sigma_{11}-\sigma_{12}^2/\sigma_{22}$ ([Result 4.6](다변량%201-7장%20학습노트%202%20-%203-4장.md#result-46-조건부분포-p142143---증명까지-외울-것))에 $\sigma_{11}=\sigma^2$, $\sigma_{12}=\beta_1\sigma^2$, $\sigma_{22}=(\beta_1^2+1)\sigma^2$를 넣으면

$$\mathrm{Var}(X_1\mid X_2)=\sigma^2-\frac{\beta_1^2\sigma^4}{\beta_1^2\sigma^2+\sigma^2}=\frac{\sigma^2}{1+\beta_1^2}\lt\sigma^2=\mathrm{Var}(X_2\mid X_1)$$

→ **조건부분산이 작은 쪽이 결과(잎).** (정규라 조건부분산이 상수이므로 슬라이드의 $E(\mathrm{Var}(\cdot\mid\cdot))$는 그 값 그대로.)

**결론:** 주변분산(앞에서부터) 또는 조건부분산(뒤에서부터)을 비교하면 참 그래프를 정할 수 있다.

### 2.3 오차분산이 달라도 되는 경우 (p.14)

$X_1=\epsilon_1$, $X_2=\beta_1X_1+\epsilon_2$, $\epsilon_j\sim(0,\sigma_j^2)$ (정규일 필요 없음, $\beta_1=1$):

| $\sigma_1^2$ | $\sigma_2^2$ | $\mathrm{Var}(X_2)=\sigma_2^2+\beta_1^2\sigma_1^2$ | $\mathrm{Var}(X_1)$ | 전진 선택 |
| --- | --- | --- | --- | --- |
| 1 | 1 | 2 | 1 | 성공 |
| 1 | 2 | 3 | 1 | 성공 |
| 2 | 1 | 3 | 2 | 성공 |

(보충) 항상 되는 것은 아니다. 예: $\sigma_1^2=4$, $\sigma_2^2=1$, $\beta_1=0.5$면 $\mathrm{Var}(X_2)=1+1=2\lt4$라 틀린 방향을 고른다. 그래서 아래 2.5의 조건이 필요하다.

### 2.4 $p$변량: 순서를 하나씩 정한다 (p.15)

$X_1\to X_2\to X_3\to X_4$ 꼴의 그래프에서
1. 첫 번째: $\mathrm{Var}(X_1)\lt\mathrm{Var}(X_2),\mathrm{Var}(X_3),\mathrm{Var}(X_4)$
2. 두 번째: $\mathrm{Var}(X_2\mid X_1)\lt\mathrm{Var}(X_3\mid X_1),\mathrm{Var}(X_4\mid X_1)$
3. 세 번째: $\mathrm{Var}(X_3\mid X_1,X_2)\lt\mathrm{Var}(X_4\mid X_1,X_2)$

→ 이미 뽑은 변수들로 조건을 건 **조건부분산이 가장 작은 변수**를 다음 순서로.

### 2.5 식별 조건 (p.16)

$\Sigma^{-1}$(정밀도 행렬)의 대각원소 = 조건부분산의 역수라는 사실을 이용한다.

- **(A) 같은 오차분산** (Peters & Bühlmann, 2014): 모든 $\sigma_j^2$가 같으면 식별 가능.
- **(B) 전진 선택** (Park & Kim): 순서상 $j$가 $m$번째일 때, 앞의 원소들과 후보 $k\in\mathrm{de}(j)$를 묶은 $S$에 대해

$$\bigl(\Sigma_{S,S}^{-1}\bigr)_ {jj}\gt\bigl(\Sigma_{S,S}^{-1}\bigr)_ {kk}\iff\sigma_j^2\lt\sigma_k^2+\sum_{k'\in\mathrm{an}(k)\setminus\lbrace\pi_1,\dots,\pi_{r-1}\rbrace}\beta_{k'\to k}^2\sigma_{k'}^2$$

  ( $\beta_{k'\to k}$ = $k'$에서 $k$로 가는 모든 경로 효과의 합.) 해석: **원인의 오차분산이 "후보의 오차분산 + 아직 조건 안 건 조상들에게서 물려받은 분산"보다 작으면** 전진 선택이 맞는 변수를 고른다.
- **(C) 후진 선택** (Ghoshal & Honorio, 2018): 잎 쪽부터, 조건부 정밀도로 비교

$$\bigl(\Sigma_{T,T}^{-1}\bigr)_ {jj}\lt\bigl(\Sigma_{T,T}^{-1}\bigr)_ {\ell\ell}\iff\frac1{\sigma_j^2}\lt\frac1{\sigma_\ell^2}+\sum_{\ell'\in\mathrm{ch}(\ell)\setminus\lbrace\pi_{r+1},\dots,\pi_p\rbrace}\frac{\beta_{\ell\ell'}^2}{\sigma_{\ell'}^2}$$

### 2.6 US(Uncertainty Scoring) 알고리즘 (p.17)

- **입력:** 가우스 선형 SEM의 i.i.d. 표본 $n$개. **출력:** 추정 그래프.
- **1단계 (순서):** 조건부분산을 정밀도 행렬로 계산

$$\mathrm{Var}(X_j\mid X_S)=\frac1{\bigl[(\Sigma_{(j,S),(j,S)})^{-1}\bigr]_ {jj}}$$

  (연결: 블록 역행렬의 $(1,1)$ 원소 = 슈어 보수의 역수 = 편분산의 역수, [Theorem 3 증명](다변량%201-7장%20학습노트%202%20-%203-4장.md#46-wishart-분포와-s의-표본분포-p155170)과 같은 공식.)
- **2단계 (부모):** 순서가 정해지면 조건부독립 검정

$$H_0:X_{\pi_j}\perp X_{\pi_k}\mid X_{\lbrace\pi_1,\dots,\pi_{j-1}\rbrace\setminus\lbrace\pi_k\rbrace}$$

  기각되면 $\pi_k\to\pi_j$ 간선. (정규에서는 편상관 = 0 검정.)
- 저차원에서 일관성 있음. 전진(USF)·후진(USB) 버전이 있다.
- 실제 예 (p.18\~19): 88명 학생의 수학 5과목 점수(bnlearn). 무방향 가우스 그래프 모형(Edwards)과 US 알고리즘의 결과 비교.
- 다른 알고리즘 (p.20): 고차원 — 공간 축소(HGSM), 정규화 회귀(HLSM, DGSM), 표본 최적 접근 / 이상치 — 이상치 탐지(RGSM), 강건 추정량(LTS-LSM).

---

## 3. 포아송 DAG 모형 (p.22\~24)

### 3.1 정의 (p.22)

각 노드가 부모가 주어졌을 때 포아송이고, 모수가 부모에만 의존:

$$X_j\mid X_{\mathrm{pa}(j)}\sim\mathrm{Poisson}\bigl(g_j(X_{\mathrm{pa}(j)})\bigr)\quad(g_j\text{는 임의의 양의 함수})$$

예: $X_1\sim\mathrm{Poi}(\lambda_1)$, $X_2\mid X_1\sim\mathrm{Poi}(g_2(X_1))$, $X_3\mid X_2\sim\mathrm{Poi}(g_3(X_2))$.

### 3.2 핵심 아이디어: 과대산포 (p.23)

포아송은 $\mathrm{Var}(X)=E(X)$.
- $G_1$ (독립): 둘 다 $\mathrm{Var}=E$.
- $G_2$ ( $X_1\to X_2$): $X_1$은 $\mathrm{Var}=E$인데, $X_2$는 **전체분산 공식**으로

$$\mathrm{Var}(X_2)=E[\mathrm{Var}(X_2\mid X_1)]+\mathrm{Var}[E(X_2\mid X_1)]\gt E[\mathrm{Var}(X_2\mid X_1)]=E[E(X_2\mid X_1)]=E(X_2)$$

  ( $\mathrm{Var}[E(X_2\mid X_1)]\gt0$일 때, 그리고 조건부 포아송이라 $\mathrm{Var}(X_2\mid X_1)=E(X_2\mid X_1)$.)
→ **부모가 있는 변수는 과대산포( $\mathrm{Var}\gt E$), 원천은 등산포.** 세 그래프가 모두 구별된다.

### 3.3 식별 정리 (p.24)

모든 노드 $j$, 공집합이 아닌 $\mathrm{pa}_0(j)\subset\mathrm{pa}(j)$, $S\subset\mathrm{pa}(j)\setminus\mathrm{pa}_0(j)$에 대해

$$\mathrm{Var}\bigl(E(X_j\mid X_{\mathrm{pa}(j)})\mid X_S\bigr)\gt0$$

이면 포아송 DAG 모형은 식별 가능하다.
- 뜻: **모든 부모가 모수(평균)의 변동에 기여**해야 한다(일부 부모만 조건으로 걸어도 평균이 여전히 변해야 함).
- 연결함수 $g_j$의 형태를 몰라도 되고, 변수 간 양의 의존성에 대한 제약도 없다.

---

## 4. QVF DAG 모형 (p.26\~32)

### 4.1 정의 (p.26)

조건부분산이 조건부평균의 **2차 함수**:

$$\mathrm{Var}(X_j\mid X_{\mathrm{pa}(j)})=\beta_0E(X_j\mid X_{\mathrm{pa}(j)})+\beta_1E(X_j\mid X_{\mathrm{pa}(j)})^2$$

| 분포 | $\beta_0$ | $\beta_1$ |
| --- | --- | --- |
| 이항 $\mathrm{Bin}(N,p)$ | 1 | $-\frac1N$ |
| 포아송 $\mathrm{Poi}(\lambda)$ | 1 | 0 |
| 음이항 $\mathrm{NB}(R,p)$ | 1 | $\frac1R$ |
| 감마 $\mathrm{Gamma}(\alpha,\beta)$ | 0 | $\frac1\alpha$ |

(검산: 이항 $\mathrm{Var}=Np(1-p)=m-\frac{m^2}N$, $m=Np$.)

### 4.2 상수 적률비(CMR) 성질 (p.27)

$E(X^2)=\mathrm{Var}(X)+E(X)^2$이므로, $f_j(m)=\beta_0m+(1+\beta_1)m^2$로 두면

$$\frac{E(X_j^2\mid X_{\mathrm{pa}(j)})}{f_j\bigl(E(X_j\mid X_{\mathrm{pa}(j)})\bigr)}=1$$

- 이항: $f(m)=m+(1-\frac1N)m^2$, 포아송: $f(m)=m+m^2$.
- $1+\beta_1\gt0$이면 $f_j$는 **강볼록**.

### 4.3 핵심 아이디어: 젠센 부등식 (p.28)

- $G_1$: $E(X_j^2)=f(E(X_j))$, 비율 = 1.
- $G_2$: $X_2$는

$$E(X_2^2)=E\bigl[E(X_2^2\mid X_1)\bigr]=E\bigl[f(E(X_2\mid X_1))\bigr]\gt f\bigl(E[E(X_2\mid X_1)]\bigr)=f(E(X_2))$$

  ( $f$ 강볼록 + 젠센, $E(X_2\mid X_1)$이 상수가 아닐 때.)
→ 적률비 $E(X_j^2)/f(E(X_j))$가 **1이면 원천, 1보다 크면 부모가 있음.** 포아송의 과대산포는 이것의 특수한 경우다( $\mathrm{Var}\gt E\iff E(X^2)\gt E(X)+E(X)^2$).

### 4.4 식별 정리 (p.29)

모든 $j$에서 **$\beta_{j1}\gt-1$** 이면 QVF DAG 모형은 식별 가능하다.
- **방향 Ising 모형(이진 변수)은 CMR로 식별 불가:** 베르누이 = $\mathrm{Bin}(1,p)$라 $\beta_1=-1$ → $f(m)=m$이 선형이라 젠센 부등식이 등호가 된다. ( $X^2=X$이므로 $E(X^2)=E(X)$ 항상.)
- 마르코프 확률장과 달리 **노드마다 다른 분포**를 섞을 수 있다. 예: $X_1\sim\mathrm{Bin}(N,p)$, $X_2\mid X_1\sim\mathrm{Poi}(\lambda(X_1))$.

### 4.5 학습: ODS(Overdispersion Scoring) (p.30\~32)

- **과대산포 점수:** $\widehat{\mathrm{Var}}(X_j\mid X_S)-\widehat E(X_j\mid X_S)$ (포아송형). $j$번째 순서의 조건집합 $S$ = 앞의 $j-1$개.
- **어려움:** 표본 복잡도(조건집합이 커질수록 조건부 적률 추정이 어려움), 계산 복잡도.
- **공간 축소:** **도덕화 그래프(moralized graph)** 로 조건집합 크기를 줄인다.
- 실제 예: 2009/10 NBA 선수 441명, 18개 카운트 변수 → ODS로 추정한 DAG.

**2\~4절 정리 (p.33):** 가우스 선형 SEM은 **조건부분산**, 포아송은 **과대산포**, QVF는 **상수 적률비** — 모두 **"부모를 빼먹으면 생기는 추가 산포"** 라는 적률 제약으로 다음 순서를 식별한다.

---

## 5. LiNGAM — 선형 비정규 비순환 모형 (p.35\~43)

### 5.1 정의 (p.35)

$$X_j=\sum_{k\in\mathrm{pa}(j)}b_{jk}X_k+\varepsilon_j$$

- **비순환:** $b_{jk}\ne0$은 $k\to j$. 부모가 자식보다 앞서는 순서가 있다.
- **독립 오차:** $\varepsilon_j$들은 서로 독립 (관측되지 않은 공통 원인 없음).
- **비정규 오차:** 각 $\varepsilon_j$는 평균 0, 유한 양의 분산, **정규가 아님.**
- 두 변수: $X\to Y$이면 $X=\varepsilon_X$, $Y=\beta X+\varepsilon_Y$, 그래서 $X\perp\varepsilon_Y$.

### 5.2 상관 0 너머를 본다 (p.36\~37)

어느 방향으로 회귀해도 잔차와 회귀변수의 **상관은 0**이다(최소제곱의 성질). 그러나 비정규면 **역방향 잔차는 회귀변수와 여전히 종속**이다.

**순방향:** $Y=\beta X+\varepsilon$, $X\perp\varepsilon$ → 잔차 $\varepsilon$은 $X$와 **독립**.
**역방향:** $X$를 $Y$로 회귀한 잔차

$$R=X-\gamma Y=(1-\gamma\beta)X-\gamma\varepsilon,\qquad\gamma=\frac{\mathrm{Cov}(X,Y)}{\mathrm{Var}(Y)}$$

**Darmois–Skitovich 정리:** 독립인 변수들의 두 선형결합이 독립이면, **두 결합 모두에서 계수가 0이 아닌 변수는 정규**여야 한다.
- $Y=\beta X+\varepsilon$과 $R=(1-\gamma\beta)X-\gamma\varepsilon$에서 $X$와 $\varepsilon$ 모두 두 식에 0이 아닌 계수로 들어간다. ( $1-\gamma\beta\ne0$이고 $\gamma\ne0$.)
- 둘 중 하나라도 비정규면 → $Y$와 $R$은 **종속**(공분산은 0인데도).
- **그래서 비정규면 방향이 식별된다.** 반대로 모두 정규면 무상관 = 독립이라 두 방향이 구별되지 않는다(1.5절).

### 5.3 반사(reflection)로 보는 기하 (p.38)

$X,Y$를 표준화하고 상관이 $\rho$, $c=\sqrt{1-\rho^2}$, $Z=(Y-\rho X)/c$ (순방향 잔차), $R=(X-\rho Y)/c$ (역방향 잔차)라 하면

$$\begin{pmatrix}Y\cr R\end{pmatrix}=\underbrace{\begin{pmatrix}\rho&c\cr c&-\rho\end{pmatrix}}_ {H_\rho}\begin{pmatrix}X\cr Z\end{pmatrix}$$

$H_\rho$는 **반사(거울) 행렬**(직교, 행렬식 $-1$). 순방향의 $(X,Z)$가 독립인 "직사각형" 모양(예: 균등분포)이면, 반사된 $(Y,R)$은 기울어진 모양이 되어 $Y$의 양 끝에서 $R$의 범위가 줄어든다 → 종속이 눈에 보인다. (정규면 반사해도 원형이라 구별 불가 — 회전·반사에 불변.)

### 5.4 DirectLiNGAM: 원천을 찾고 제거 (p.39\~40)

1. **원천 찾기:** 후보 $X_j$로 다른 모든 변수를 회귀하고 $X_j$와 각 잔차의 **독립성**을 검사. 원천은 모두 통과, 원천이 아니면 적어도 하나 실패.
2. **영향 제거:** 잔차 변수들로 같은 과정을 반복 → 원천 → 잎 순서.
3. **간선 복원:** 각 변수를 앞선 변수들로 회귀, 0이 아닌 계수 = 부모.

**4노드 사슬 예** ( $X_1=\varepsilon_1$, $X_2=aX_1+\varepsilon_2$, $X_3=bX_2+\varepsilon_3$, $X_4=cX_3+\varepsilon_4$, $abc\ne0$):

| 단계 | 남은 변수 | 고르는 원천 |
| --- | --- | --- |
| 1 | $X_1,X_2,X_3,X_4$ | $X_1$ → 잔차 $R_2=\varepsilon_2$, $R_3=b\varepsilon_2+\varepsilon_3$, $R_4=cR_3+\varepsilon_4$ |
| 2 | $\varepsilon_2,R_3,R_4$ | $\varepsilon_2$ → 잔차 $\varepsilon_3$, $S_4=c\varepsilon_3+\varepsilon_4$ |
| 3 | $\varepsilon_3,S_4$ | $\varepsilon_3$, 마지막 $S_4$ |

→ 순서 1, 2, 3, 4, 앞선 변수로 회귀해서 세 간선 복원.

- 실제 예 (p.41): 이중 진자(각도 $\theta_i$, 각속도 $\omega_i$, 2,035 시점). 각 시계열에 ARMA를 적합한 잔차로 DirectLiNGAM → 물리 모형이 예측한 각도 → 각속도 방향을 둘 다 복원.
- 다른 알고리즘 (p.42\~43): ICA-LiNGAM(혼합행렬 추정), Pairwise LiNGAM(우도비 방향 점수), 고차원(Wang & Drton 고차 적률, OptLiNGAM 거리 공분산), 잠재 교란(ParceLiNGAM, RCD, BANG), 시계열(VAR-LiNGAM).

---

## 6. 비선형 가산잡음모형(ANM) (p.45\~57)

### 6.1 선형 잔차로는 부족하다 (p.45)

$X\sim N(0,1)$, $Y=X^2+\varepsilon$, $\varepsilon\sim N(0,1)$ 독립.
- $\mathrm{Cov}(X,Y)=E(X^3)=0$ — **선형 상관이 0**이라 선형 회귀는 아무 관계도 못 찾는다 (1번 파일의 "상관 0 ≠ 독립" 예와 같다).
- 인과 잔차 $Y-X^2=\varepsilon$은 $X$와 독립, 선형 적합 잔차 $Y-1$은 $X$와 종속.
- 질문: 회귀함수를 추정하기 **전에** 결합밀도로 잎을 찾을 수 있을까?

### 6.2 핵심 아이디어: 잎의 로그밀도 곡률은 상수 (p.46\~47)

다른 좌표를 고정하고 $x_j$ 방향으로 $\log p(x)$를 보면: 높이 → 기울기 $s_j(x)=\partial_j\log p$ (**스코어**) → 곡률 $H_{jj}(x)=\partial_j^2\log p$.
- 정규 조각 직관: $X_j\mid X_{-j}\sim N(m,\sigma_j^2)$이면 로그밀도 조각은 포물선이고, 다른 좌표가 바뀌면 중심 $m$은 움직여도 **곡률은 $-1/\sigma_j^2$로 고정.**

가우스 ANM $X_j=f_j(X_{\mathrm{pa}(j)})+\varepsilon_j$, $\varepsilon_j\sim N(0,\sigma_j^2)$ 독립:

$$\log p(x)=\text{const}-\sum_j\frac{\bigl(x_j-f_j(x_{\mathrm{pa}(j)})\bigr)^2}{2\sigma_j^2}$$

- **잎**은 자기 항에만 나온다 → $H_{jj}(x)=-1/\sigma_j^2$ **상수.**
- **부모**는 자식들의 항에도 나온다 → 자식 메커니즘이 비선형이면 곡률이 $x$에 따라 **변한다.** (Rolland et al., 2022, Lemma 1)

### 6.3 두 변수 예: 곡률 계산 (p.48, 부록 p.91)

$Y=X^2+\varepsilon$, $X,\varepsilon\sim N(0,1)$:

$$\ell(x,y)=-\frac12x^2-\frac12(y-x^2)^2+\text{const}$$

- $\partial_x\ell=-x+2x(y-x^2)$, $\quad H_{XX}=-1+2(y-x^2)-4x^2=-1+2y-6x^2$ (자식 항에서 두 개가 생김: 잔차 항 $2(y-x^2)$, 기울기 제곱 $-(2x)^2$)
- $\partial_y\ell=-(y-x^2)$, $\quad H_{YY}=-1$ (어디서나)
- $A=(0,0)$에서 $H_{XX}=-1$, $B=(1,1)$에서 $H_{XX}=-1+2-6=-5$ → $X$의 곡률은 변하고 $Y$는 상수 → **$Y$가 잎.**

### 6.4 4노드 사슬: 잎을 하나씩 (p.49)

$X_1=\varepsilon_1$, $X_{j+1}=X_j^2+\varepsilon_{j+1}$, 오차 i.i.d. $N(0,1)$. 남은 사슬 $X_{1:k}$에서

$$H_{jj}^{(k)}=\begin{cases}-1-4x_j^2+2\varepsilon_{j+1}&j\lt k\cr -1&j=k\end{cases}$$

곡률의 분산 $V_j=\mathrm{Var}(H_{jj}^{(k)})$: $j\lt k$이면 $V_j=16\mathrm{Var}(X_j^2)+4\gt0$, 마지막만 0 → **잎 순서 $X_4,X_3,X_2,X_1$**, 뒤집으면 위상 순서 1, 2, 3, 4.

**규칙:** 각 단계에서 **추정한 곡률의 분산이 가장 작은 변수를 잎으로** 골라 제거.

### 6.5 곡률을 추정하는 두 방법 (p.50\~54, 부록 p.92)

| | SCORE (Rolland et al., 2022) | DiffAN (Sanchez et al., 2023) |
| --- | --- | --- |
| 추정 방법 | **스타인 항등식**으로 미분을 알려진 커널(RBF)로 넘겨 각 관측점의 곡률을 계산 | **디노이징**(확산 모형)으로 스코어를 학습하고 그 야코비안으로 곡률 |
| 잎 제거 후 | 남은 열로 커널을 **다시 적합** | 같은 학습된 네트워크로 **스코어를 보정** (재학습 없음) |

- 스타인 항등식: $E[k(X)H_{jj}(X)]=E[\partial_j^2k(X)-k(X)s_j(X)^2]$.
- DiffAN의 원리: 관측 $x_0$에 직접 잡음을 더한 $u=a_tx_0+\sigma_tz$를 주고 $z$를 맞히게 학습하면, 최적 예측은 $E[Z\mid U=u]$이고 잡음 밀도의 스코어 $s_t(u)=-E[Z\mid U_t=u]/\sigma_t$를 얻는다.
- DiffAN의 잎 제거 보정: 잎 $\ell$을 지우면 $s_j^{(-\ell)}=s_j-H_{j\ell}s_\ell/H_{\ell\ell}$. 사슬에서 $X_4$를 지우면 $s_3^{(4)}=-\varepsilon_3+2x_3(x_4-x_3^2)$에서 보정항 $2x_3(x_4-x_3^2)$이 빠져 $s_3^{(3)}=-\varepsilon_3$, $H_{33}^{(3)}=-1$.

### 6.6 순서에서 그래프로 (p.55)

순서를 찾은 뒤 각 변수를 앞선 변수들로 (비선형) 회귀하고 **가지치기(pruning)** 로 부모만 남긴다.
- 예: $E[X_3\mid X_1=x_1]=x_1^4+1$ ( $X_1$ 혼자서도 예측력 있음), 하지만 $X_2$를 넣으면 평균이 $X_2$에만 의존( $x_2^2$) → 인접 간선 세 개만 남음.

### 6.7 벤치마크와 다른 방법 (p.56\~57, 부록 p.94)

- CausalRivers(강 유량 네트워크): 순서 일치율 SCORE 71.7%, CaPS 73.3%, NoGAM 74.2%, FiCS 97.5%.
- Sachs 단백질 신호(853개 관측, 11변수, 참 간선 17개): SHD/SID — SCORE 12/45, DiffAN 13/56, CAM 12/55. 여기서는 SCORE가 DiffAN보다 가까움.
- 다른 방법: 회귀 기반 RESIT(잔차 독립), CAM(가법 모형 우도) / 스코어 기반 SCORE, DiffAN, NoGAM, CaPS, SciNO, FiCS(국소 피셔 정보).

---

## 7. 유전형 듀오 방향 결정 (p.59\~61)

**목표가 달라진다:** DAG 전체가 아니라 **이미 아는 간선 하나의 방향** — 유전형을 아는 부모–자녀 쌍에서 누가 부모인가?

- **비대칭의 원천: 재조합.** 전달되는 염색체는 부모의 두 하플로타입 사이를 **전환(switch)** 할 수 있다. 그 구간 동안 물려받은 서열은 자녀의 한 하플로타입에 계속 머문다.
- **방법:** 각 블록 $t$에서 네 가지 하플로타입 쌍을 비교하고, 블록에 걸쳐 가장 잘 지지되는 경로 $(U_t,V_t)$를 추적. 예: $(1,1)\to(2,1)\to(1,1)$은 $U_t$만 전환되고 $V_t$는 고정 → **첫 번째 사람이 부모.**
- **한계:** 위상(phasing) 오류가 전환을 만들거나 숨길 수 있다. 전환이 없으면 방향 정보가 없다.
- **사례 (1000 Genomes):** 트리오 50개 → 방향을 아는 듀오 100개. 전달 비대칭 점수를 위상 추정 10회에 걸쳐 평균하면 100개 중 95개를 맞게 정함(단일 실행 76.1%, 위상 IBD 방식 59.0%).

---

## 8. 측정오차(EIV) 회귀 (p.63\~70, 부록 p.95\~96)

### 8.1 측정오차가 조건부독립을 숨긴다 (p.63)

가우스 사슬 $X_1\to X_2\to X_3$에서 참값 대신 $Z_j=X_j+E_j$만 관측(오차는 독립).
- 참값: $X_1\perp X_3\mid X_2$ ( $X_2$를 알면 $X_1$은 $X_3$에 정보가 없음).
- 관측값: $Z_1\not\perp Z_3\mid Z_2$ — $Z_2$는 $X_2$를 **부분적으로만** 알려 주므로 $Z_1$이 $Z_3$ 예측에 여전히 도움이 된다.
- → 오염된 데이터로 바로 인과를 추정하면 **틀린 간선**이 생긴다. "관측 공분산에서 잡음을 얼마나 빼야 하는가?"

### 8.2 EIV 모형 (p.64)

$Y=\beta^\top X+\varepsilon$, $W=X+E$, $\mathrm{Cov}(E)=\eta^2I$. 관측은 $(W,Y)$.

$$\mathrm{Cov}(W)=\Sigma_X+\eta^2I,\qquad\mathrm{Cov}(W,Y)=\mathrm{Cov}(X,Y)=\Sigma_X\beta$$

- $\eta^2$를 알면: $\Sigma_W-\eta^2I$로 정규방정식을 풀면 된다.
- 모르면: 가능한 각 보정값 $\delta$마다 후보 회귀 $\beta(\delta)=(\Sigma_W-\delta I)^{-1}\Sigma_{WY}$.

### 8.3 계산 예: 잡음 때문에 여분의 변수가 뽑힌다 (p.65\~66)

사슬 $X_1\to X_2\to Y$, $Y=X_2+\varepsilon$, $\mathrm{Var}(X_1)=\mathrm{Var}(X_2)=1$, $\mathrm{Cov}(X_1,X_2)=0.5$, 각 예측변수에 오차분산 0.30.

$$\Sigma_W=\begin{pmatrix}1.30&0.50\cr0.50&1.30\end{pmatrix},\qquad\Sigma_{WY}=\begin{pmatrix}0.50\cr1\end{pmatrix}$$

| 회귀 | $\beta_1$ | $\beta_2$ |
| --- | --- | --- |
| 참 예측변수 $X$ | 0 | 1 |
| 잡음 있는 $W$ ( $\delta=0$) | 0.104 | 0.729 |
| 올바른 보정 $\delta=0.30$ | 0 | 1 |

(검산: $\lvert\Sigma_W\rvert=1.44$, $\beta(0)=\frac1{1.44}(0.65-0.5,\ -0.25+1.3)=(0.104,\ 0.729)$ ✔)

여분 계수를 $\delta$의 함수로 쓰면

$$\beta_1(\delta)=\frac{0.5(0.30-\delta)}{(1.30-\delta)^2-0.5^2}$$

분모는 허용 범위에서 양수, 분자는 **정확히 $\delta=0.30$에서 0** → 참 오차분산에서 적합이 가장 **희소**해진다. ( $\delta=0.15$면 $\beta_1=0.070$, $\delta=0.45$면 $-0.159$.)

### 8.4 검소성(frugality)으로 오차분산 식별 (p.67)

**검소성 조건:** 틀린 분산은 모두 참 분산보다 **0이 아닌 계수가 더 많다.** 그러면

$$\eta^2=\arg\min_{\delta\text{ admissible}}\lVert\beta(\delta)\rVert_0,\qquad\beta=\beta(\eta^2)$$

- 조건인 이유: 위 예에서 두 참 예측변수가 **무상관**이면 $\beta_1$은 모든 $\delta$에서 0이라 $\eta^2$에 대한 정보가 없다.
- **허용 범위 (부록 p.95):** 보정한 결합 공분산이 양정치여야 하므로 슈어 보수로

$$0\le\delta\lt\Lambda^\ast=\lambda_{\min}\Bigl(\Sigma_W-\frac{\Sigma_{WY}\Sigma_{YW}}{\sigma_Y^2}\Bigr)$$

  예에서 $\sigma_Y^2=2$, $\Lambda^\ast=0.675$ (검산 ✔).

### 8.5 표본 알고리즘과 실제 예 (p.68\~70)

- 표본에서는 여러 계수의 근이 정확히 같은 $\delta$에서 나오지 않는다 → ① 추정 계수 경로의 근을 찾고 ② 각 후보 근 $\delta$에서 $\tau$ 이내에 근을 가진 **서로 다른 계수의 수**를 세고 ③ 가장 많은 후보(동점은 평균)를 고른다.
- 태하리 PM2.5 (2020\~2023, 719일): 오전 8시 편차 $U_8$을 다른 22개 시간대로 설명. $\hat\eta^2=3.788$로 보정하면 SCAD 적합이 07시(0.441)·09시(0.543)만 남기고 10시는 0 → **인접 시간대**로 재구성된다.

---

## 9. 요약 — 각 제약이 식별하는 것 (p.71)

| 모형 | 관측 가능한 특징 | 식별 대상 |
| --- | --- | --- |
| 가우스·포아송·QVF | 빠진 부모 때문에 생기는 **추가 산포** | 순서를 통한 DAG |
| LiNGAM | **역방향 잔차의 종속** | 순서를 통한 DAG |
| 비선형 가우스 ANM | 잎에서 **로그밀도 곡률이 상수** | 순서를 통한 DAG |
| 유전형 듀오 | 부모 쪽 전달 경로의 **전환** | 알려진 간선의 방향 |
| 희소 EIV | 올바른 분산에서 **지지집합이 가장 작음** | 오차분산과 지지집합 |

"모형이 **무엇을 확인해야 하는지**, 그리고 그 성질이 **무엇을 식별할 수 있는지** 알려 준다."

---

## 10. 예상 문제와 풀이

**G1.** $X_1=\epsilon_1$, $X_2=\beta X_1+\epsilon_2$, $\epsilon_j\overset{\text{iid}}\sim N(0,\sigma^2)$, $\beta\ne0$. 주변분산과 조건부분산을 비교해 방향을 식별할 수 있음을 보여라.
**G2.** 포아송 DAG $X_1\to X_2$에서 $\mathrm{Var}(X_2)\gt E(X_2)$임을 보이고, 필요한 조건을 쓰라.
**G3.** QVF DAG에서 CMR 함수 $f$를 구하고, 젠센 부등식으로 $E(X_2^2)\gt f(E(X_2))$를 보여라. 이진 변수(방향 Ising)에서 실패하는 이유는?
**G4.** LiNGAM에서 역방향 잔차가 회귀변수와 무상관인데도 종속인 이유를 Darmois–Skitovich 정리로 설명하라. 오차가 모두 정규면 왜 방향을 못 정하는가?
**G5.** $Y=X^2+\varepsilon$에서 $H_{XX}$, $H_{YY}$를 계산하고 어느 쪽이 잎인지 판정하라.
**G6.** 8.3의 EIV 예에서 $\beta_1(\delta)$를 유도하고 $\delta=0.30$에서 0이 됨을 보여라.

**풀이 요점**
- **G1.** $\mathrm{Var}(X_2)=(\beta^2+1)\sigma^2\gt\sigma^2=\mathrm{Var}(X_1)$ → 분산 작은 쪽이 원천. $\mathrm{Var}(X_1\mid X_2)=\sigma^2/(1+\beta^2)\lt\sigma^2=\mathrm{Var}(X_2\mid X_1)$ → 조건부분산 작은 쪽이 잎. 핵심 가정은 **같은 오차분산**(다르면 2.3의 반례처럼 실패 가능).
- **G2.** 전체분산 공식 $\mathrm{Var}(X_2)=E[\mathrm{Var}(X_2\mid X_1)]+\mathrm{Var}[E(X_2\mid X_1)]$, 조건부 포아송이라 첫 항 $=E(X_2)$. 조건: $\mathrm{Var}[E(X_2\mid X_1)]=\mathrm{Var}[g_2(X_1)]\gt0$ (부모가 실제로 평균을 바꿈).
- **G3.** $f(m)=\beta_0m+(1+\beta_1)m^2$. $E(X_2^2)=E[f(E(X_2\mid X_1))]\gt f(E(X_2))$ ( $f$ 강볼록, $E(X_2\mid X_1)$ 비상수). 베르누이는 $\beta_1=-1$이라 $f(m)=m$ 선형 → 등호.
- **G4.** $Y=\beta X+\varepsilon$, $R=(1-\gamma\beta)X-\gamma\varepsilon$에서 $X,\varepsilon$ 모두 두 식에 0 아닌 계수 → 비정규 성분이 있으면 독립일 수 없다. 모두 정규면 $(Y,R)$이 결합정규이고 무상관 = 독립이라 역방향도 "독립 잡음" 모형이 되어 구별 불가.
- **G5.** $H_{XX}=-1+2y-6x^2$ (변함), $H_{YY}=-1$ (상수) → $Y$가 잎.
- **G6.** $2\times2$ 역행렬 공식으로

$$(\Sigma_W-\delta I)^{-1}=\frac1{(1.3-\delta)^2-0.25}\begin{pmatrix}1.3-\delta&-0.5\cr-0.5&1.3-\delta\end{pmatrix}$$

  첫 행에 $\Sigma_{WY}=(0.5,1)^\top$를 곱하면 $\beta_1=\frac{(1.3-\delta)(0.5)-0.5\cdot1}{(1.3-\delta)^2-0.25}=\frac{0.5(0.3-\delta)}{(1.3-\delta)^2-0.25}$, 분자가 $\delta=0.3$에서 0.
