# 다변량 기말 핵심 개념 정리 — PGM 1\~3강

> **범위:** 기말 = 11/25 · 11/30 · 12/07 세 강의만 (`PGM_Lecture_1·2·3` 슬라이드). 슬라이드 Summary(1강 p.35), 각 강의 끝 연습·개념 확인 문제를 중심으로 묶었다. 자세한 슬라이드별 설명은 [11.25](../수업정리/11.25%20수업정리.md) · [11.30](../수업정리/11.30%20수업정리.md) · [12.07](../수업정리/12.07%20수업정리.md) 수업정리.
> **예상 문제:** [다변량 기말 예상 문제 (PGM 1-3강)](다변량%20기말%20예상%20문제%20(PGM%201-3강).md)
> 기호: $X_A\perp\!\!\!\perp X_B\mid X_S$ = 분포의 조건부독립(CI), $A\perp_d B\mid S$ = d‑separation, $\Theta=\Sigma^{-1}$ = 정밀도행렬.

---

## 0. 시험 정보 (12/07 수업 끝 공지)

| 항목 | 내용 |
| --- | --- |
| 형식 | **3\~4문항**, 중간 난이도, **계산기 불가** |
| 직접 언급된 범위 | ① 1강 **무방향 그래프 모형과 결합분포** ② 2강 **그래프 이론 기반 d‑separation / d‑connection** ③ **PC 알고리즘** |
| 제외 | **디퓨전**(3강 p.18 Hessian 그래프 선택) |
| 복습하라고 한 기초 | 다변량 정규분포, **벡터·행렬 미분**, **목적함수의 볼록성** |

**공부 우선순위:** ① 정상화 판정($Z$ 유한성) ② d‑separation 판정 ③ MEC·CPDAG·PC 손풀이 ④ faithfulness와 그 실패 ⑤ 정밀도 MLE와 graphical lasso 볼록성 ⑥ 조건화 vs 주변화.

---

## 1. 1강 — 모형의 정의와 조건부독립성

### 1.1 DAG 모형: 부모 조건부분포의 곱 (p.4\~7)

$$p(x)=\prod_{j=1}^p p\big(x_j\mid x_{\mathrm{pa}(j)}\big)$$

- 국소 조건부분포를 **아무렇게나 정해도** 곱은 항상 결합분포가 된다. **역위상순서(자식부터)** 로 적분하면 인자마다 1이 되기 때문 (p.6).
- 예: $A\to B\to C$ ⇒ $p(c\mid a,b)=p(c\mid b)$, 즉 $C\perp\!\!\!\perp A\mid B$.
- 부모 조합마다 조건부분포가 따로 필요하다. collider $A\to C\leftarrow B$의 $P(C\mid A,B)$는 $P(C\mid A)$와 $P(C\mid B)$로 정해지지 않는다 (상호작용 자유도).

### 1.2 무방향 모형: clique, potential, $Z$ (p.8)

- **Maximal clique:** 모든 쌍이 인접하고, 더 키울 수 없는 노드 집합. $\mathcal C(H)$ = 그래프 $H$의 maximal clique 전체.
- **Potential $\psi_C$:** clique 안 변수만의 음이 아닌 점수 함수. **적분이 1일 필요 없음.**

$$\tilde p(x)=\prod_{C\in\mathcal C(H)}\psi_C(x_C),\qquad Z=\int\tilde p,\qquad p=\tilde p/Z,\qquad 0\lt Z\lt\infty\ \text{필수}.$$

- $\tilde p$ = (joint) **kernel** = 정상화 전 가중치함수.
- **간선 없음 = 두 변수를 함께 담은 potential이 없음.** 이것이 무방향 그래프의 CI를 만드는 장치.

### 1.3 Hammersley–Clifford (p.9\~11)

> 유한 이산 곱공간에서 $p(x)\gt 0$이면: clique 분해 ⟺ global ⟺ local ⟺ pairwise Markov.

| 방향 | 조건 | 핵심 |
| --- | --- | --- |
| 분해 ⇒ Markov | 없음 | 분리집합을 고정하면 식이 (한쪽) × (다른 쪽)으로 갈라짐 |
| Markov ⇒ 분해 | $p\gt 0$ | 영확률이 있으면 실패 (4‑사이클 반례) |

- 사슬 확인: $p\propto\psi_{AB}\psi_{BC}$ ⇒ $p(a,c\mid b)=p(a\mid b)p(c\mid b)$. 반대로 $\psi_{AB}=p(a,b)$, $\psi_{BC}=p(c\mid b)$.
- **주의:** 존재하는 분포의 "표현"에 관한 정리. 임의 potential의 곱이 분포가 되는지($Z\lt\infty$)는 따로 확인.

| Markov 성질 | 내용 |
| --- | --- |
| pairwise | 비인접 $i,j$: $X_i\perp\!\!\!\perp X_j\mid X_{V\setminus\lbrace i,j\rbrace}$ |
| local | 이웃을 주면 나머지와 독립 |
| global | $S$가 $A,B$ 사이 모든 경로를 막으면 $X_A\perp\!\!\!\perp X_B\mid X_S$ |

### 1.4 정상화가 되는가 — 분포족별 (p.12\~22) ★계산형

| 모형 | 결론 | 근거 |
| --- | --- | --- |
| Gaussian $e^{-x^\top Kx/2}$ | $Z\lt\infty\iff K\succ 0$ (가역만으로는 부족) | $K=Q\Lambda Q^\top$ 회전 + Tonelli → 축마다 $\int e^{-\lambda z^2/2}dz$, $\lambda\le 0$이면 발산 |
| 연습 1: $e^{-(x_1^2+x_2^2-2bx_1x_2)/2}$ | $-1\lt b\lt 1$, $Z(b)=2\pi/\sqrt{1-b^2}$ | 고유값 $1\mp b$ |
| 연습 2: Ising $e^{bx_1x_2}$, $x_i=\pm1$ | 모든 $b$, $Z=4\cosh b$ | 유한 상태공간 |
| full conditional $N(ay,1)$, $N(bx,1)$ | joint ⟺ $a=b$ 이고 $\lvert a\rvert\lt 1$ | $xy$ 계수 일치 + 정상화 |
| pairwise Poisson $e^{\theta_1x+\theta_2y+cxy}/(x!y!)$ | ⟺ $c\le 0$ | $c\gt0$: 대각 항 비 → ∞; $c\le0$: $Z\le e^{e^{\theta_1}}e^{e^{\theta_2}}$ |

- 반례: 대각 1, 비대각 −2인 $2\times2$ 행렬 $K$는 $\det K=-3$으로 가역이지만 고유값이 $-1,3$ → 정상화 불가.
- **조건부에서 시작하면 두 가지 확인:** ⓐ 공통 joint가 있는가(일관성: 이산이면 오즈비, Gaussian이면 상호작용 계수 일치) ⓑ 정상화되는가.

### 1.5 d‑separation (p.24\~29) ★

**경로가 $S$에 대해 active ⟺ ① noncollider는 전부 $S$ 밖, ② collider는 전부 (자신 또는 자손이) $S$ 안.**
$A\perp_d B\mid S$ ⟺ **모든 경로가 막힘** (경로마다: $S$ 안의 noncollider가 하나라도 있거나, 자신·자손이 모두 $S$ 밖인 collider가 하나라도 있음).

| 경로 | $B\notin S$ | $B\in S$ |
| --- | :-: | :-: |
| $A\to B\to C$, $A\leftarrow B\to C$ | 열림 | 막힘 |
| $A\to B\leftarrow C$ | 막힘 | 열림 (자손이 $S$에 있어도 열림) |

- **DAG Markov:** $A\perp_d B\mid S\implies X_A\perp\!\!\!\perp X_B\mid X_S$. **d‑connected라고 종속이라 쓰지 않는다.**
- collider 수치 예 (p.29): $A,B$ 독립 Bernoulli(1/2), $P(A{=}1,B{=}1\mid C{=}1)=3/8\ne 4/9$ — explaining away.
- 연습 3: $A\to B\to C$, $A\to D\leftarrow C$에서 $S=\lbrace B\rbrace$ d‑separated, $S=\lbrace B,D\rbrace$ d‑connected.
- collider/noncollider는 **경로에서의 모양** — 같은 노드가 한 경로에선 막고 다른 경로에선 열 수 있다.
- **방향을 지우면 정보를 잃는다 (p.23):** $A\to C\leftarrow B$를 $A-C-B$로 바꾸면 $A\perp\!\!\!\perp B$는 사라지고 틀린 $A\perp\!\!\!\perp B\mid C$가 생긴다.

### 1.6 Markov blanket과 moralization (p.30\~34)

- $\mathrm{mb}(i)=\mathrm{pa}(i)\cup\mathrm{ch}(i)\cup(\text{자식의 다른 부모})$. 증명: $p(x_i\mid x_{-i})\propto p(x_i\mid x_{\mathrm{pa}(i)})\prod_{j\in\mathrm{ch}(i)}p(x_j\mid x_{\mathrm{pa}(j)})$.
  배우자가 필요한 이유: 자식(collider)을 조건화하면 $i\to C\leftarrow S$가 열린다. 무방향에서는 blanket = 이웃.
- **moralization 판정:** $U=\mathrm{an}(A\cup B\cup S)$만 남기기 → 같은 자식의 부모끼리 연결 → 방향 제거 → $S$를 지워 $A,B$가 끊어지면 d‑separated. **조상 먼저** 남기는 이유: 관측 안 한 collider 때문에 생기는 가짜 간선 방지 (p.34).

---

## 2. 2강 — Markov equivalence와 faithfulness

### 2.1 $I(G)$, $I(P)$, Markov, faithfulness (p.2\~3)

| | 관계 | 뜻 | 성립 근거 |
| --- | --- | --- | --- |
| Markov (I‑map) | $I(G)\subseteq I(P)$ | d‑sep ⇒ CI | DAG 분해면 항상, 무방향은 HC |
| Faithfulness (perfect map) | $I(G)=I(P)$ | + CI ⇒ d‑sep (d‑connected ⇒ 종속) | **추가 가정** |

- 분해(=Markov)가 성립해도 faithfulness는 깨질 수 있다 (2.6).

### 2.2 MEC와 Verma–Pearl (p.4\~9)

- **MEC:** $I(G)$가 같은 DAG들의 묶음 — **그래프 이론 개념** (확률과 무관). 분포에서 복원할 때만 faithfulness 필요.
- **Verma–Pearl:** 같은 MEC ⟺ **skeleton 같음 + unshielded collider(v‑structure, 삼중쌍 단위) 집합 같음.** 증명은 불필요(intuition만).
- **skeleton이 같아야 하는 이유:** 인접 ⇒ 어떤 $S$로도 분리 불가, 비인접 ⇒ $S=\mathrm{pa}(i)$(j가 i의 비자손일 때)로 분리 가능.
- **v‑structure가 같아야 하는 이유:** 비인접 $A,C$의 분리집합은 가운데 $B$에 대해 일치 — $B\notin\mathrm{Sep}(A,C)\iff A\to B\leftarrow C$.
- shielded collider는 CI에 흔적을 남기지 않아 판정에 안 쓴다.
- 예 (p.7): $G_1:A\to B\leftarrow C\to D$, $G_2:A\to B\leftarrow C\leftarrow D$ 같은 MEC; $G_3$ collider 다름, $G_4$ skeleton 다름.

### 2.3 분포만으로는 방향이 안 보인다 (p.10\~11)

- $p(a)p(b\mid a)p(c\mid b)=p(b)p(a\mid b)p(c\mid b)=p(c)p(b\mid c)p(a\mid b)$ (셋 다 $A\perp\!\!\!\perp C\mid B$ 이용).
- Gaussian: $X\sim N(0,1)$, $Y=bX+\varepsilon$ ⟷ $Y\sim N(0,v)$, $X=(b/v)Y+\eta$, $\eta\sim N(0,\tau^2/v)$, $v=b^2+\tau^2$ — 같은 $N_2$. **DAG 모형은 그 자체로 식별되지 않음** (equal variance·비정규성 같은 추가 가정 필요).

### 2.4 CPDAG (p.12)

- MEC 안 모든 DAG에서 같은 방향 → 화살표(compelled), 갈리면 → 무방향(reversible).
- 무방향 간선 ≠ 양방향 인과 ≠ MRF 간선. **각자 독립적으로 방향을 정하면 안 됨** (순환·새 v‑structure 금지).
- 노드 3개: DAG 25개 → MEC 11개. 화살표가 남는 건 collider 3개뿐. 노드 4개: DAG 543개 → MEC 185개. 완전그래프 MEC는 $p!$개 DAG(순서 하나 ↔ DAG 하나).
- 동치류 중 DAG 하나를 임의 반환한 결과를 인과로 해석하면 **틀린 보고서** (교수님 강조).

### 2.5 PC 알고리즘과 Meek 규칙 (p.13\~18) ★손풀이

**전제:** 숨은 공통원인 없음, faithfulness, CI를 정확히 앎.

1. 완전 무방향 그래프에서 시작. $\lvert S\rvert=0,1,2,\dots$ 순으로, 인접 쌍 $(i,j)$마다 $i$**의 현재 이웃 중에서** $S$를 고른다.
2. $X_i\perp\!\!\!\perp X_j\mid X_S$이면 간선 삭제, $\mathrm{Sep}(i,j)=S$ 기록 (하나면 충분).
3. 비인접 $i,j$의 공통 이웃 $k\notin\mathrm{Sep}(i,j)$ ⇒ $i\to k\leftarrow j$.
4. Meek 규칙으로 강제 방향 추가 → CPDAG.

| 규칙 | 상황 | 결론 | 반대면 생기는 것 |
| --- | --- | --- | --- |
| R1 | $A\to B-C$, $A,C$ 비인접 | $B\to C$ | 새 collider $A\to B\leftarrow C$ |
| R2 | $A-B$, $A\to C\to B$ | $A\to B$ | 순환 $B\to A\to C\to B$ |
| R3 | $A-B$, $A-C$, $A-D$, $C\to B\leftarrow D$, $C,D$ 비인접 | $A\to B$ | $B\to A$면 $C\to A\leftarrow D$ 새 collider |

- 주변 검정부터 하는 이유: 조건부 검정보다 쉬움. 전수조사는 $\binom p2 2^{p-2}$번.
- **Meek = 그래프 논리(데이터 불필요), PC = 데이터 → CI 검정 → skeleton → v‑structure → Meek.**
- 한계: 1종 오류(간선 남김)·2종 오류(간선 삭제)가 방향까지 전파, 다중검정 보정은 보수적, 검정 횟수를 미리 모름. v‑structure 없는 그래프(트리)는 방향 정보 없음.

### 2.6 Faithfulness 실패와 strong faithfulness (p.19\~26)

- **p.19:** $X_1=\varepsilon_1$, $X_2=X_1+\varepsilon_2$, $X_3=X_1-X_2+\varepsilon_3$ ⇒ $X_3=-\varepsilon_2+\varepsilon_3$, $X_1\perp\!\!\!\perp X_3$인데 간선 $1\to3$. 조건부공분산 $\mathrm{Cov}(X_1,X_3\mid X_2)=1/2$ → 데이터는 $1\to2\leftarrow3$처럼 보임. PC가 실제 간선을 지움.
- 일반: $\mathrm{Cov}(X_1,X_3)=c+ab$ → $c=-ab$**에서 상쇄**. 위반 영역은 측도 0.
- **α‑strong faithfulness:** Markov인 비특이 Gaussian $P$가, d‑connected인 **모든 $(i,j,S)$** 에 대해 $\lvert\rho_{ij\mid S}\rvert\gt\alpha$. **α는 신호 하한(≠ 유의수준).** d‑separated 조합은 Markov로 이미 0이라 검사 제외.
- 유한 표본: $\lvert\rho\rvert\le\alpha$를 0과 구분 못 함 → 상쇄 곡면이 **두께 있는 띠** → $b=1$ 단면의 약 47% 위반 (p.24). 노드 8개면 위반 90%+.
- p.25: $\rho_{13}\approx0.035$, $n=100$이면 Fisher $z$ 표준오차 $1/\sqrt{97}\approx0.102$ → 간선 삭제.
- 정당화: 데이터로 확인 불가 → 다른 알고리즘 비교, 사전지식 일치.

---

## 3. 3강 — 정밀도행렬과 무방향 그래프 학습 (디퓨전 제외)

### 3.1 그래프는 $\Theta$에서 읽는다 (p.2)

$$\rho_{jk\mid -jk}=-\frac{\theta_{jk}}{\sqrt{\theta_{jj}\theta_{kk}}},\qquad X_j\perp\!\!\!\perp X_k\mid X_{-jk}\iff\theta_{jk}=0.$$

- potential 관점: $-\tfrac12x^\top\Theta x=-\tfrac12\sum_j\theta_{jj}x_j^2-\sum_{j\lt k}\theta_{jk}x_jx_k$ → $\theta_{jk}=0$이면 $x_j,x_k$를 묶는 인자가 없음 (1강 $K$ = $\Theta$).
- $\Sigma_{jk}=0$ = **주변** 독립, $\theta_{jk}=0$ = **나머지 전부를 준** 조건부독립.

### 3.2 정밀도 MLE (p.3) ★행렬 미분

$$\ell(\mu,\Theta)=\frac n2\log\det\Theta-\frac12\sum_i(x_i-\mu)^\top\Theta(x_i-\mu)\ \Rightarrow\ \hat\mu=\bar x,\ \ \ell=\frac n2\lbrace\log\det\Theta-\mathrm{tr}(S\Theta)\rbrace+C.$$

- 이차형식 합 → trace (순환성). $\nabla_\Theta\log\det\Theta=\Theta^{-1}$, $\nabla_\Theta\mathrm{tr}(S\Theta)=S$ ⇒ $\hat\Theta=S^{-1}$ ($S$는 분모 $n$, $S\succ0$ 필요).
- $S^{-1}$은 정확한 0을 주지 않음 → 검정 또는 벌점 필요. $p\ge n$이면 $S^{-1}$ 없음.

### 3.3 검정과 hard thresholding (p.4\~5)

- $r_{ij}=-a_{ij}/\sqrt{a_{ii}a_{jj}}$ ($A=S^{-1}$), $T=r\sqrt{\nu/(1-r^2)}\sim t_\nu$, $\nu=n-p$; 기준 $\lvert r\rvert\gt c/\sqrt{\nu+c^2}$.
- 다중검정: $n=105$, $p=5$에서 0.195 → Bonferroni 0.276. **기각 실패 = 증거 부족** (독립 증명 아님).
- **hard thresholding은 양의 정부호를 깰 수 있음**: $\det A=0.014\to\det\tilde A=-0.28$.

### 3.4 Soft thresholding과 graphical lasso (p.8\~9) ★볼록성

$$\min_b\tfrac12(b-z)^2+\lambda\lvert b\rvert\Rightarrow\hat b=\mathrm{sign}(z)\max\lbrace\lvert z\rvert-\lambda,0\rbrace\quad(\text{구간 나눠 미분, 원점은 좌우 기울기 비교}).$$

$$\hat\Theta_\lambda=\arg\min_{\Theta\succ0}\Big\lbrace\mathrm{tr}(S\Theta)-\log\det\Theta+\lambda\sum_{i\ne j}\lvert\theta_{ij}\rvert\Big\rbrace.$$

- **볼록성:** 선분 $\Theta_t=(1-t)A+tB$에서 trace는 일차, $-\log\det\Theta_t$는 2계 미분 ≥ 0, 절댓값은 볼록 → 합 볼록. 두 변수 예: $F(t)=2+2t-\log(1-t^2)+2\lambda\lvert t\rvert$, $F''=2(1+t^2)/(1-t^2)^2\gt0$. $S$가 특이해도 무관.
- 볼록 → 해 존재·국소=전역. **참 $\Theta$와 같다는 보장은 아님** (오차는 λ에 의존).
- $\lambda=0$이면 $S^{-1}$; $\lambda\gt0$이면 양의 정부호를 유지하며 정확한 0.

### 3.5 확장들 (한 줄씩)

| 방법 | 핵심 |
| --- | --- |
| adaptive lasso / SCAD | 같은 λ가 강한 신호까지 줄이는 편향 완화. $w_{ij}=1/\lvert\tilde\theta_{ij}\rvert^\gamma$ (연습 1: 초기 0.20 → 0, 0.80 → 0.175) |
| sparse + low‑rank | 숨은 공통요인 $L$ 분리 (센서 예: 관측 정밀도 $I-\frac14\mathbf 1\mathbf 1^\top$). 정답이 단순할 때만 |
| joint glasso | group = 같이 0, fused = 값까지 비슷 |
| QUIC / ACCORD | 계산: log det가 병목 → 이차근사 / 의사우도 |
| 공통 원리 | **가능도 + 문제 조건을 벌점으로** |

### 3.6 조건화 vs 주변화 (연습 2)

- **조건화:** $X_S$를 주면 나머지의 정밀도 = $\Theta$의 부분행렬 → 0은 그대로.
- **주변화:** $X_S$를 빼면 나머지의 정밀도 = Schur complement $\Theta_{AA}-\Theta_{AS}\Theta_{SS}^{-1}\Theta_{SA}$ → 빠진 변수의 이웃끼리 간선이 생긴다.
- 연습 2: $X_1=2X_2+\varepsilon_1$, $X_3=X_2+\varepsilon_3$ → 그래프 $1-2-3$, $X_2$를 안 보면 정밀도 비대각 $-1/3$.

---

## 4. LLM 답안 검토형 — 틀린 주장 모음

| 틀린 주장 | 바른 설명 |
| --- | --- |
| Markov property 하에서 d‑connected이므로 종속 | 종속은 faithfulness가 있어야 |
| 간선 계수가 모두 0이 아니므로 faithful | $c=-ab$ 상쇄 가능 (p.19) |
| faithfulness면 CI로 모든 방향 결정 | MEC(CPDAG)까지만 |
| PC가 준 DAG의 화살표 = 인과 | 동치류 중 임의 반환일 수 있음 |
| CPDAG 무방향 간선 = 양방향 / 각자 아무 방향 | 미확정이며 순환·새 v‑structure 금지 |
| HC가 있으니 potential 곱이면 분포 | $0\lt Z\lt\infty$ 확인 필요 |
| 역행렬이 있으니 $e^{-x^\top Kx/2}$는 정규밀도 | $K\succ0$ 필요 |
| 상관이 크니 간선이 있다 | 간선은 $\theta_{jk}\ne0$ |
| 검정 기각 실패 = 조건부독립 | 증거 부족; 약한 의존은 놓침 (strong faithfulness) |
| α‑strong의 α = 유의수준 | 신호 하한 |
| $S^{-1}$ 작은 원소를 0으로 = 희소 정밀도 추정 | 양의 정부호 깨짐 |
| glasso는 볼록이니 참 $\Theta$를 준다 | 해의 존재만 보장 |
| 전체 그래프를 moralize해서 d‑sep 판정 | 조상 집합 먼저 |

## 5. 서술 답안 템플릿

- **Faithfulness 위반 예:** $X_1=\varepsilon_1$, $X_2=X_1+\varepsilon_2$, $X_3=X_1-X_2+\varepsilon_3$ (독립 정규). $X_3=-\varepsilon_2+\varepsilon_3$이므로 $X_1\perp\!\!\!\perp X_3$. 그러나 $1\to3$ 간선이 있어 어떤 $S$로도 d‑separated가 아니다. 독립인데 d‑separated가 아니므로 faithfulness 위반 (직접효과와 간접효과의 상쇄).
- **4번 (방향 결정):** faithfulness는 $I(P)=I(G)$만 보장하고, 같은 MEC의 DAG들은 $I(G)$가 같으므로 CI로 구분 불가. 식별 가능한 것은 CPDAG까지.
- **α‑strong (기하):** ordinary faithfulness 위반은 상쇄 곡면 위에서만 일어나 측도 0이다. 유한 표본에서는 $\lvert\rho\rvert\le\alpha$를 0과 구분하지 못해 곡면이 폭을 가진 띠가 되므로, d‑connected인 모든 $(i,j,S)$에서 $\lvert\rho_{ij\mid S}\rvert\gt\alpha$를 요구하는 더 강한 정량적 가정이 필요하다.
