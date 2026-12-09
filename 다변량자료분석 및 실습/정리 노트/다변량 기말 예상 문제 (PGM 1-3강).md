# 다변량 기말 예상 문제 — PGM 1\~3강

> **기준:** 각 강의 슬라이드의 기본 연습·개념 확인 문제보다 한 단계 어렵게 만들었다. 시험이 **계산기 불가 · 3\~4문항 · 중간 난이도**라서 모든 숫자는 손으로 끝나게 맞췄다(전부 코드로 검산함). 디퓨전(3강 p.18)은 시험에서 제외되어 넣지 않았다.
> 개념 정리: [다변량 기말 핵심 개념 정리 (PGM 1-3강)](다변량%20기말%20핵심%20개념%20정리%20(PGM%201-3강).md). 풀이는 문제 전체 뒤에 있다.
> 기호: $\perp\!\!\!\perp$ = 조건부독립, $\perp_d$ = d‑separation.

| # | 강의 | 주제 | 난이도 |
| :-: | :-: | --- | :-: |
| 1 | 1강 | 3변수 Gaussian 가중치함수의 정상화와 CI | ★★ |
| 2 | 1강 | 삼각형 vs 사슬 Ising | ★★ |
| 3 | 1강 | 분산이 다른 full conditional의 joint | ★★★ |
| 4 | 1강 | 6노드 DAG의 d‑separation, Markov blanket, moralization | ★★ |
| 5 | 2강 | Verma–Pearl, CPDAG, MEC 크기 | ★★ |
| 6 | 2강 | 오라클 PC 손풀이 + 검정 오류의 전파 | ★★★ |
| 7 | 2강 | faithfulness 위반 SEM과 PC의 결과 | ★★★ |
| 8 | 1\~3강 | LLM 분석 보고서 오류 찾기 | ★★ |
| 9 | 3강 | 정밀도 MLE 유도 + graphical lasso 볼록성 증명 | ★★★ |
| 10 | 3강 | 4변수 SEM: 조건화 vs 주변화 (Schur complement) | ★★ |
| 11 | 3강 | 2×2 graphical lasso의 닫힌 해 | ★★★ |
| 12 | 3강 | hard thresholding이 양의 정부호를 깨는 조건 | ★★ |

---

## 문제

### 문제 1 (1강) — 3변수 Gaussian 가중치함수

$x\in\mathbb R^3$에서

$$\tilde p_b(x)=\exp\Big\lbrace -\tfrac12\big(x_1^2+x_2^2+x_3^2-2bx_1x_2-2bx_2x_3\big)\Big\rbrace.$$

1. $\tilde p_b=e^{-x^\top K_bx/2}$인 대칭행렬 $K_b$를 쓰고 고유값을 구하라. (힌트: 고유벡터 후보 $(1,0,-1)$, $(1,\pm\sqrt2,1)$)
2. 정상화되는 $b$의 범위와 $Z(b)$를 구하라.
3. 이 분포의 무방향 그래프를 그리고, 인수분해만으로 $X_1\perp\!\!\!\perp X_3\mid X_2$를 보여라.
4. $b=1/2$일 때 $\mathrm{Corr}(X_1,X_3)$를 구하고, 3번과 모순이 아닌 이유를 설명하라.

### 문제 2 (1강) — 삼각형 Ising vs 사슬 Ising

$x_i\in\lbrace -1,+1\rbrace$, $b\in\mathbb R$.

- 삼각형: $\tilde p^{\Delta}(x)=\exp\lbrace b(x_1x_2+x_2x_3+x_1x_3)\rbrace$
- 사슬: $\tilde p^{\mathrm{ch}}(x)=\exp\lbrace b(x_1x_2+x_2x_3)\rbrace$

1. 두 모형의 $Z(b)$를 구하라. 정상화되는 $b$의 범위는?
2. 삼각형 모형에서 $P(X_1=X_2=X_3)$를 $b$의 함수로 구하라.
3. 사슬 모형에서는 $X_1\perp\!\!\!\perp X_3\mid X_2$이고, 삼각형 모형에서는 ($b\ne0$이면) 성립하지 않음을 보여라. 각 모형의 maximal clique로 설명하라.

### 문제 3 (1강) — 분산이 다른 full conditional

$$X\mid Y=y\sim N(ay,1),\qquad Y\mid X=x\sim N(bx,4).$$

1. 두 조건부를 모두 갖는 joint kernel이 존재하려면 $a$와 $b$가 어떤 관계여야 하는지 유도하라. (1강 p.18의 $xy$ 계수 비교 논리)
2. joint가 **확률분포로** 존재하는 $a$의 범위를 구하라.
3. $(a,b)=(0.3,0.3)$, $(0.3,1.2)$, $(0.6,2.4)$ 각각에 대해 joint의 존재 여부를 판정하라.
4. 존재하는 경우 joint의 공분산행렬을 구하고, 그 공분산에서 두 조건부분포가 다시 나오는지 확인하라.

### 문제 4 (1강) — 6노드 DAG

$$A\to C,\quad B\to C,\quad C\to D,\quad D\to F,\quad B\to E,\quad E\to F.$$

1. 다음 각각이 d‑separated인지 판정하고, 열린 경로가 있으면 하나 제시하라.
   (가) $A,B\mid\varnothing$ (나) $A,B\mid\lbrace F\rbrace$ (다) $A,E\mid\varnothing$ (라) $A,E\mid\lbrace B\rbrace$ (마) $A,E\mid\lbrace D\rbrace$ (바) $A,E\mid\lbrace B,F\rbrace$
2. (라)와 (바)를 moralization 판정법(1강 p.33)으로 다시 확인하라.
3. $\mathrm{mb}(B)$, $\mathrm{mb}(C)$, $\mathrm{mb}(D)$를 구하라.
4. (다)와 (마)를 비교해, "조건을 추가하면 독립이 깨질 수 있다"는 현상을 설명하라.

### 문제 5 (2강) — Verma–Pearl과 CPDAG

$$G:\ A\to C,\ B\to C,\ C\to D,\ A\to D \qquad G':\ A\to C,\ B\to C,\ D\to C,\ A\to D.$$

1. $G$의 skeleton과 unshielded collider를 모두 적어라. $D$에서의 collider는 왜 목록에 넣지 않는가?
2. $G$의 CPDAG를 구하라. 방향이 정해지는 각 간선에 대해 v‑structure / R1 / R2 중 무엇으로 정해지는지 밝혀라. $G$의 MEC에는 DAG가 몇 개인가?
3. $G'$은 $G$와 같은 MEC인가? CI 명제 하나로 두 그래프를 구분하라.
4. $G$에서 $B\to C$를 지운 그래프의 MEC에는 DAG가 몇 개인가? CPDAG는?

### 문제 6 (2강) — 오라클 PC 손풀이와 오류의 전파

변수 $X_1,\dots,X_5$. 참 그래프는 모르고, 모집단 CI 오라클이 PC가 찾은 독립을 다음과 같이 알려 주었다(이 밖에 PC가 검정한 조합은 모두 종속).

$$X_1\perp\!\!\!\perp X_2,\quad X_1\perp\!\!\!\perp X_5,\quad X_1\perp\!\!\!\perp X_4\mid X_3,\quad X_2\perp\!\!\!\perp X_4\mid X_3,\quad X_3\perp\!\!\!\perp X_5\mid X_2,\quad X_4\perp\!\!\!\perp X_5\mid X_3.$$

1. PC의 skeleton 단계 결과(남는 간선과 각 $\mathrm{Sep}$)를 적어라.
2. 모든 unshielded triple에 대해 collider 여부를 판정하라.
3. Meek 규칙을 적용해 CPDAG를 완성하라. 이 MEC에 속한 DAG를 모두 그려라.
4. 표본 검정에서 $X_1\perp\!\!\!\perp X_2$를 놓쳐(**1종 오류**) 간선 $1-2$가 남았다고 하자. 다른 판정은 모두 맞다. PC의 최종 출력은? 참 CPDAG와 비교해 무엇이 틀렸는가?

### 문제 7 (2강) — faithfulness 위반과 PC

$\varepsilon_j$는 독립 $N(0,1)$.

$$X_1=\varepsilon_1,\quad X_2=2X_1+\varepsilon_2,\quad X_3=cX_1-\tfrac12X_2+\varepsilon_3.$$

1. $X_1\perp\!\!\!\perp X_3$가 되는 $c$를 구하라. 이때 공분산행렬 $\Sigma$를 구하라.
2. 그 $c$에서 $\mathrm{Cov}(X_1,X_3\mid X_2)$를 구하라.
3. 모집단 CI를 정확히 아는 PC는 무엇을 출력하는가? 참 그래프와 비교하라.
4. 이 분포는 PC가 출력한 그래프에 대해 faithful한가? 이것이 "데이터만으로는 참 그래프를 알 수 없다"는 말과 어떻게 연결되는지 설명하라.
5. $c=1.1$이면 ordinary faithfulness는 성립하지만 0.1‑strong faithfulness는 위반됨을 계산기 없이 보여라.

### 문제 8 (1\~3강) — LLM 분석 보고서 검토

어떤 LLM이 유전자 발현 자료(변수 8개, $n=100$)를 분석한 보고서다. **틀린 문장을 모두 찾아 이유와 함께 고쳐라.**

> (가) PC 알고리즘을 적용했고, 반환된 그래프에 $G_3\to G_5$가 있으므로 $G_3$이 $G_5$ 발현의 원인이다.
> (나) DAG 모형은 Markov property를 만족하므로, d‑connected인 $G_1$과 $G_7$은 서로 종속이다.
> (다) 적합한 선형 SEM의 계수가 모두 0이 아니므로 faithfulness 가정은 자동으로 성립한다.
> (라) $G_2$와 $G_6$의 부분상관 검정에서 귀무가설을 기각하지 못했으므로, 두 유전자는 나머지가 주어졌을 때 조건부독립임이 증명되었다.
> (마) $S^{-1}$에서 절댓값이 0.1 미만인 비대각 원소를 0으로 바꾼 행렬을 희소 정밀도행렬 추정량으로 사용했다.
> (바) graphical lasso 목적함수는 볼록이므로, 얻은 해는 참 정밀도행렬과 같다.
> (사) CPDAG의 무방향 간선 $G_4-G_8$은 두 유전자가 서로 영향을 주고받는 양방향 관계임을 뜻한다.
> (아) 표본 상관 $r(G_1,G_2)=0.6$으로 크므로, 무방향 그래프에 $G_1-G_2$ 간선을 넣었다.

### 문제 9 (3강) — 정밀도 MLE와 graphical lasso의 볼록성

$x_1,\dots,x_n\overset{iid}{\sim}N_p(\mu,\Sigma)$, $\Theta=\Sigma^{-1}$, $S=n^{-1}\sum_i(x_i-\bar x)(x_i-\bar x)^\top\succ0$.

1. 로그우도를 $\mu,\Theta$로 쓰고, 벡터·행렬 미분으로 $\hat\mu$, $\hat\Theta$를 유도하라. 사용한 미분 공식과 trace 성질을 밝혀라.
2. $F(\Theta)=\mathrm{tr}(S\Theta)-\log\det\Theta+\lambda\sum_{i\ne j}\lvert\theta_{ij}\rvert$가 양의 정부호 행렬 집합에서 볼록임을 증명하라. (힌트: $\Theta_t=(1-t)A+tB$, $\Theta_t=A^{1/2}(I+tC)A^{1/2}$)
3. 볼록성이 graphical lasso에서 보장해 주는 것과 보장하지 않는 것을 각각 한 문장으로 써라.

### 문제 10 (3강) — 4변수 SEM: 조건화 vs 주변화

$X_2,\varepsilon_1,\varepsilon_3,\varepsilon_4$는 독립 $N(0,1)$.

$$X_1=X_2+\varepsilon_1,\qquad X_3=X_2+\varepsilon_3,\qquad X_4=X_3+\varepsilon_4.$$

1. 결합밀도의 지수에서 $\Theta$를 읽고, 무방향 그래프를 그려라. 이 SEM의 DAG를 moralize한 그래프와 같은지 확인하라.
2. $\Sigma$를 구하라.
3. $X_2=t$를 관측했을 때 $(X_1,X_3,X_4)$의 조건부 정밀도행렬과 그래프는?
4. $X_2$를 관측하지 않을 때 $(X_1,X_3,X_4)$의 주변 정밀도행렬을 Schur complement로 구하고 그래프를 그려라. 어떤 간선이 새로 생기고 어떤 간선은 생기지 않는가? 일반 규칙으로 설명하라.

### 문제 11 (3강) — 2×2 graphical lasso의 닫힌 해

3강 p.14처럼 대각을 1로 고정한 $\Theta(b)$에서, $S$의 비대각 원소가 $r\gt0$이고 벌점이 λ일 때

$$F(b)=2+2rb-\log(1-b^2)+2\lambda\lvert b\rvert,\qquad\lvert b\rvert\lt1.$$

1. $\hat b=0$일 필요충분조건이 $r\le\lambda$임을 보여라.
2. $r\gt\lambda$이면 $\hat b\lt0$이고 $\hat b/(1-\hat b^2)=-(r-\lambda)$를 만족함을 보여라.
3. $r=1/2$, $\lambda=1/8$일 때 $\hat b$를 구하라.
4. 추정된 모형의 공분산(역행렬의 비대각)이 $r-\lambda$임을 보이고, soft thresholding과 연결해 해석하라.

### 문제 12 (3강) — hard thresholding과 양의 정부호

$n=18$, $p=3$에서 $A=S^{-1}$의 대각이 모두 1이고 비대각이 $a_{12}=a_{23}=0.75$, $a_{13}=0.3$이다. 한 쌍의 양측 5% 부분상관 기준은 0.482로 주어진다.

1. 각 쌍의 표본 부분상관을 구하고, hard thresholding 후의 행렬 $\tilde A$를 쓰라.
2. $\det A$와 $\det\tilde A$를 계산하고 결론을 쓰라.
3. 비대각이 $a_{12}=a_{23}=a$, $a_{13}=0$인 행렬이 양의 정부호일 조건을 구하라.
4. graphical lasso는 왜 이 문제가 생기지 않는가?

---

## 풀이

### 풀이 1

1. 대칭행렬은 다음과 같다.

$$K_b=\begin{pmatrix}1&-b&0\cr -b&1&-b\cr 0&-b&1\end{pmatrix}$$

   $K_b(1,0,-1)^\top=(1,0,-1)^\top$이므로 고유값 1. $K_b(1,\mp\sqrt2,1)^\top=(1\pm\sqrt2b)(1,\mp\sqrt2,1)^\top$이므로 고유값 $1\pm\sqrt2b$.
2. 모든 고유값이 양수 ⟺ $\lvert b\rvert\lt1/\sqrt2$. $\det K_b=1\cdot(1+\sqrt2b)(1-\sqrt2b)=1-2b^2$이므로

$$Z(b)=\frac{(2\pi)^{3/2}}{\sqrt{\det K_b}}=\frac{(2\pi)^{3/2}}{\sqrt{1-2b^2}}.$$

   범위 밖에서는 고유값 하나가 0 이하 → 그 고유벡터 방향 적분이 발산 (1강 p.14).
3. 간선은 $K$의 비대각이 0이 아닌 쌍: $1-2-3$. 지수를 나누면

$$\tilde p_b=\underbrace{e^{-x_1^2/2+bx_1x_2}}_ {\psi_{12}}\cdot e^{-x_2^2/2}\cdot\underbrace{e^{-x_3^2/2+bx_2x_3}}_ {\psi_{23}}.$$

   $x_2$를 고정하면 ($x_1$만의 함수) × ($x_3$만의 함수) → $X_1\perp\!\!\!\perp X_3\mid X_2$ (1강 p.11).
4. $b=1/2$이면 $\det K=1/2$. $\Sigma=K^{-1}$의 원소를 여인수로: $\Sigma_{13}=b^2/(1-2b^2)=1/2$, $\Sigma_{11}=\Sigma_{33}=(1-b^2)/(1-2b^2)=3/2$. 따라서 $\mathrm{Corr}(X_1,X_3)=1/3\ne0$. 모순이 아니다: 3번은 $X_2$**가 주어졌을 때**의 독립이고, 주변적으로는 경로 $1-2-3$을 통해 상관된다($\theta_{13}=0$이지 $\Sigma_{13}=0$이 아님).

### 풀이 2

1. **삼각형:** 세 값이 모두 같으면(2가지) 지수 합 $=3$, 하나만 다르면(6가지) $=-1$. $Z^{\Delta}=2e^{3b}+6e^{-b}$.
   **사슬:** $Z^{\mathrm{ch}}=\sum_{x_2}\big(\sum_{x_1}e^{bx_1x_2}\big)\big(\sum_{x_3}e^{bx_2x_3}\big)=2(2\cosh b)^2=8\cosh^2b$.
   둘 다 유한 상태공간이라 **모든 $b\in\mathbb R$** 에서 정상화된다.
2. $P(X_1=X_2=X_3)=\dfrac{2e^{3b}}{2e^{3b}+6e^{-b}}=\dfrac{e^{4b}}{e^{4b}+3}$. ($b=0$이면 1/4 ✓, $b\to\infty$면 1)
3. **사슬:** maximal clique $\lbrace1,2\rbrace,\lbrace2,3\rbrace$. $x_2$ 고정 시 $e^{bx_1x_2}\cdot e^{bx_2x_3}$가 갈라지므로 조건부독립.
   **삼각형:** maximal clique는 $\lbrace1,2,3\rbrace$ 하나(완전그래프) → 그래프가 요구하는 CI가 없다. 실제로 $x_2=1$을 고정하면 $p(x_1,x_3\mid x_2=1)\propto e^{b(x_1+x_3+x_1x_3)}$에 $x_1x_3$ 항이 남아 곱으로 갈라지지 않는다. 예: $P(X_1{=}1,X_3{=}1\mid X_2{=}1)\cdot P(X_1{=}{-1},X_3{=}{-1}\mid X_2{=}1)$과 $P(X_1{=}1,X_3{=}{-1}\mid\cdot)\cdot P(X_1{=}{-1},X_3{=}1\mid\cdot)$의 비(조건부 오즈비)가 $e^{3b}e^{-b}/(e^{-b}e^{-b})=e^{4b}\ne1$.

### 풀이 3

1. 첫째 조건부: $\log p=-\frac12(x-ay)^2+\log p_Y(y)+C=-\frac12x^2+axy+h(y)$.
   둘째 조건부: $\log p=-\frac18(y-bx)^2+\log p_X(x)+C=-\frac18y^2+\frac b4xy+g(x)$.
   1강 p.18처럼 $x=0$, $y=0$을 대입해 $h,g$를 정리하고 비교하면 $(a-\tfrac b4)xy=0$ → $a=b/4$.
2. kernel $\exp\lbrace-\frac12x^2-\frac18y^2+axy\rbrace=e^{-z^\top Kz/2}$, 여기서

$$K=\begin{pmatrix}1&-a\cr -a&1/4\end{pmatrix}.$$

   $K\succ0$ ⟺ $\det K=\frac14-a^2\gt0$ ⟺ $\lvert a\rvert\lt1/2$.
3. $(0.3,0.3)$: $a\ne b/4$ → **공통 joint 없음**. $(0.3,1.2)$: $a=b/4$, $\lvert a\rvert\lt1/2$ → **존재**. $(0.6,2.4)$: 계수는 맞지만 $\det K=0.25-0.36\lt0$ → **적분 발산**.
4. $a=3/10$: $\det K=\frac14-\frac9{100}=\frac4{25}$,

$$\Sigma=K^{-1}=\frac{25}{4}\begin{pmatrix}1/4&3/10\cr 3/10&1\end{pmatrix}=\begin{pmatrix}25/16&15/8\cr 15/8&25/4\end{pmatrix}.$$

   확인: $X\mid Y$의 회귀계수 $\Sigma_{12}/\Sigma_{22}=(15/8)/(25/4)=3/10=a$, 잔차분산 $25/16-(15/8)^2/(25/4)=25/16-9/16=1$ ✓. $Y\mid X$: $\Sigma_{12}/\Sigma_{11}=(15/8)/(25/16)=6/5=b$, 잔차분산 $25/4-(15/8)^2/(25/16)=25/4-9/4=4$ ✓.

### 풀이 4

1.

| 질문 | 판정 | 근거 |
| --- | --- | --- |
| (가) $A,B\mid\varnothing$ | **sep** | $A\to C\leftarrow B$: collider $C$와 자손 $D,F$가 $S$ 밖. $A\to C\to D\to F\leftarrow E\leftarrow B$: collider $F$가 $S$ 밖 |
| (나) $A,B\mid\lbrace F\rbrace$ | **conn** | $A\to C\leftarrow B$: $C$의 자손 $F\in S$ → 열림 |
| (다) $A,E\mid\varnothing$ | **sep** | $A\to C\leftarrow B\to E$: collider $C$ 막힘. $A\to C\to D\to F\leftarrow E$: collider $F$ 막힘 |
| (라) $A,E\mid\lbrace B\rbrace$ | **sep** | 첫 경로는 $C$(collider, 자손 없음)와 $B$(noncollider ∈ S)에서 막힘. 둘째 경로는 $F$에서 막힘 |
| (마) $A,E\mid\lbrace D\rbrace$ | **conn** | $A\to C\leftarrow B\to E$: $C$의 자손 $D\in S$ → $C$ 열림, $B\notin S$ → 열림 |
| (바) $A,E\mid\lbrace B,F\rbrace$ | **conn** | $A\to C\to D\to F\leftarrow E$: $C,D\notin S$, collider $F\in S$ → 열림 |

2. (라) $\mathrm{an}(\lbrace A,E,B\rbrace)=\lbrace A,B,E\rbrace$ → 간선 $B-E$뿐, $A$ 고립 → **분리** ✓.
   (바) $\mathrm{an}(\lbrace A,E,B,F\rbrace)$ = 전체. $C$의 부모 $A-B$, $F$의 부모 $D-E$를 결혼. $B,F$를 지워도 $A-C-D-E$가 남음 → **연결** ✓.
3. $\mathrm{mb}(B)=\lbrace C,E\rbrace\cup\lbrace A\rbrace=\lbrace A,C,E\rbrace$ (자식 $C$의 다른 부모 $A$). $\mathrm{mb}(C)=\lbrace A,B\rbrace\cup\lbrace D\rbrace=\lbrace A,B,D\rbrace$ ($D$의 다른 부모 없음). $\mathrm{mb}(D)=\lbrace C\rbrace\cup\lbrace F\rbrace\cup\lbrace E\rbrace=\lbrace C,E,F\rbrace$.
4. 아무것도 조건화하지 않으면 $A\perp\!\!\!\perp E$가 보장되지만, collider $C$의 **자손** $D$를 조건화하면 $A\to C\leftarrow B\to E$가 열린다. 무방향 그래프의 분리는 조건을 추가해도 깨지지 않지만, d‑separation은 collider(또는 그 자손)를 조건화하면 깨진다.

### 풀이 5

1. skeleton: $A-C$, $B-C$, $C-D$, $A-D$. unshielded collider: $A\to C\leftarrow B$ ($A,B$ 비인접) 하나. $D$의 부모 $C,A$는 인접하므로 shielded → 제외(어떤 $S$로도 $A,C$를 분리할 수 없어 CI에 흔적이 없음).
2. v‑structure: $A\to C$, $B\to C$. **R1:** $B\to C-D$, $B,D$ 비인접 → $C\to D$. **R2:** $A-D$, $A\to C\to D$ → $A\to D$. 모든 간선이 정해짐 → CPDAG $=G$, **MEC 크기 1**.
3. $G'$의 $C$는 부모 $A,B,D$ → unshielded collider $A\to C\leftarrow B$, $B\to C\leftarrow D$ ($A,D$는 인접이라 shielded). v‑structure 집합이 다르므로 **다른 MEC**. 구분하는 CI: $G'$에서 $B\perp_d D\mid\varnothing$ (모든 경로가 collider $C$에서 막힘)이지만 $G$에서는 $B\to C\to D$가 열려 있어 d‑connected. (반대로 $G$에선 $B\perp_d D\mid\lbrace A,C\rbrace$, $G'$에선 아님.)
4. $A\to C\to D$, $A\to D$는 삼각형 → unshielded collider 없음 → CPDAG는 세 간선 모두 무방향, **MEC 크기 $3!=6$**.

### 풀이 6

1. 남는 간선: $1-3$, $2-3$, $3-4$, $2-5$. $\mathrm{Sep}(1,2)=\mathrm{Sep}(1,5)=\varnothing$, $\mathrm{Sep}(1,4)=\mathrm{Sep}(2,4)=\mathrm{Sep}(4,5)=\lbrace3\rbrace$, $\mathrm{Sep}(3,5)=\lbrace2\rbrace$.
2.

| triple | Sep | 판정 |
| --- | --- | --- |
| $1-3-2$ | $\varnothing$, $3\notin$ | **collider** $1\to3\leftarrow2$ |
| $1-3-4$ | $\lbrace3\rbrace$ | noncollider |
| $2-3-4$ | $\lbrace3\rbrace$ | noncollider |
| $3-2-5$ | $\lbrace2\rbrace$ | noncollider |

3. R1: $1\to3-4$ ($1,4$ 비인접) → $3\to4$. $2-5$: $2$로 들어오는 화살표가 없어 어떤 규칙도 적용 안 됨 → 무방향. **CPDAG:** $1\to3\leftarrow2$, $3\to4$, $2-5$. MEC: $2\to5$인 DAG와 $5\to2$인 DAG 두 개($5\to2$여도 $2$의 부모가 하나라 새 v‑structure 없음).
4. 간선 $1-2$가 남으면 skeleton: $1-2$, $1-3$, $2-3$, $3-4$, $2-5$. $1-3-2$는 이제 shielded라 판정 불가. 대신 $1-2-5$가 unshielded가 되고 $\mathrm{Sep}(1,5)=\varnothing$에 2가 없으므로 $1\to2\leftarrow5$ (가짜 v‑structure). 이어서 R1: $5\to2-3$ → $2\to3$; R2: $1\to2\to3$ → $1\to3$; R1: $2\to3-4$ → $3\to4$.
   **출력:** $1\to2\leftarrow5$, $2\to3$, $1\to3$, $3\to4$ (전부 방향이 정해짐). 가짜 간선 $1-2$, 가짜 v‑structure, 그리고 참에서는 미정이던 $2-5$가 반대 방향 $5\to2$로 "확정"됨. **검정 오류 하나가 v‑structure와 Meek 규칙을 타고 그래프 전체로 전파**된다(교수님이 지적한 PC의 약점).

### 풀이 7

1. $\mathrm{Cov}(X_1,X_3)=c+ab=c+2\cdot(-\tfrac12)=c-1=0$ → $c=1$.
   $\mathrm{Var}X_2=a^2+1=5$, $\mathrm{Cov}(X_1,X_2)=2$, $\mathrm{Cov}(X_2,X_3)=ca+b\cdot5=2-\tfrac52=-\tfrac12$, $\mathrm{Var}X_3=c^2+b^2\cdot5+2cb\cdot2+1=1+\tfrac54-2+1=\tfrac54$.

$$\Sigma=\begin{pmatrix}1&2&0\cr 2&5&-1/2\cr 0&-1/2&5/4\end{pmatrix}.$$

2. $\mathrm{Cov}(X_1,X_3\mid X_2)=0-\dfrac{2\cdot(-1/2)}{5}=\dfrac15\ne0$.
3. $\lvert S\rvert=0$에서 $X_1\perp\!\!\!\perp X_3$ → **실제 간선 $1-3$ 삭제**, $\mathrm{Sep}(1,3)=\varnothing$. $1-2$, $2-3$은 어떤 $S$로도 독립이 아님(예: $\mathrm{Cov}(X_2,X_3\mid X_1)=-\tfrac12$, $\mathrm{Cov}(X_1,X_2\mid X_3)=2$). triple $1-2-3$에서 $2\notin\varnothing$ → $1\to2\leftarrow3$. 참 그래프(삼각형, $1\to2$, $1\to3$, $2\to3$)와 비교하면 간선 하나가 빠지고 $2\to3$의 방향이 뒤집혔다.
4. 이 분포의 CI는 $X_1\perp\!\!\!\perp X_3$ **하나뿐**이고, $G'=1\to2\leftarrow3$의 $I(G')$도 $\lbrace1\perp_d3\mid\varnothing\rbrace$ 하나뿐 → $I(P)=I(G')$, 즉 $P$**는 $G'$에 대해 faithful**하다. 같은 분포가 참 그래프(삼각형)에 대해서는 Markov지만 unfaithful이고, $G'$에 대해서는 faithful이다. 분포(데이터)는 둘을 구분하지 못하며, faithfulness 가정은 $G'$을 고르게 만든다. 그래서 faithfulness는 데이터로 검증할 수 없는 **가정**이다.
5. $c=1.1$: $\mathrm{Cov}(X_1,X_3)=0.1\ne0$ → 이 쌍의 ordinary faithfulness는 성립. $\mathrm{Var}X_3=1.21+1.25-2.2+1=1.26\gt1$이므로 $\lvert\rho_{13}\rvert=0.1/\sqrt{1.26}\lt0.1$ → d‑connected인 $(1,3,\varnothing)$에서 $\lvert\rho\rvert\le0.1$ → **0.1‑strong faithfulness 위반**.

### 풀이 8

| 문장 | 판정 | 이유 |
| --- | :-: | --- |
| (가) | ✘ | PC는 MEC(CPDAG)까지만 식별. 반환된 DAG의 화살표는 동치류 중 임의 선택일 수 있음 — CPDAG에서 compelled인지 확인해야 함 |
| (나) | ✘ | Markov는 d‑sep ⇒ CI만. d‑connected ⇒ 종속은 faithfulness가 필요 |
| (다) | ✘ | 계수가 모두 0이 아니어도 경로 상쇄($c=-ab$)로 깨질 수 있음 |
| (라) | ✘ | 기각 실패 = 증거 부족. $n=100$에선 약한 의존($\lvert\rho\rvert\lesssim0.2$)을 놓침(strong faithfulness 문제) |
| (마) | ✘ | hard thresholding은 양의 정부호를 깰 수 있음 → graphical lasso 사용 |
| (바) | ✘ | 볼록성은 해의 존재·전역최적만 보장. 참값과의 오차는 λ와 표본에 의존 |
| (사) | ✘ | 방향을 데이터로 못 정했다는 뜻(둘 중 하나). 양방향 인과가 아님 |
| (아) | ✘ | 무방향 그래프 간선은 $\theta_{12}\ne0$(나머지를 준 부분상관)로 판단. 주변 상관이 커도 $\theta_{12}=0$일 수 있음 |

모두 틀린 문장이다. 시험에서는 "틀린 이유 + 바른 서술"을 함께 쓴다.

### 풀이 9

1. $\ell(\mu,\Theta)=\frac n2\log\det\Theta-\frac12\sum_i(x_i-\mu)^\top\Theta(x_i-\mu)+C$.
   $\nabla_\mu\ell=\Theta\sum_i(x_i-\mu)=n\Theta(\bar x-\mu)=0$ → $\hat\mu=\bar x$ ($\Theta$ 가역).
   대입하면 $\sum_i(x_i-\bar x)^\top\Theta(x_i-\bar x)=\mathrm{tr}\big(\Theta\sum_i(x_i-\bar x)(x_i-\bar x)^\top\big)=n\thinspace\mathrm{tr}(S\Theta)$ (스칼라 = trace, 순환성).
   $\ell=\frac n2\lbrace\log\det\Theta-\mathrm{tr}(S\Theta)\rbrace+C$, $\nabla_\Theta\log\det\Theta=\Theta^{-1}$, $\nabla_\Theta\mathrm{tr}(S\Theta)=S$ → $\frac n2(\Theta^{-1}-S)=0$ → $\hat\Theta=S^{-1}$, $\hat\Sigma=S$. ($\ell$이 $\Theta$에 대해 오목하므로 최대.)
2. $A,B\succ0$, $\Theta_t=(1-t)A+tB$ ($t\in[0,1]$, 양의 정부호 유지).
   - $\mathrm{tr}(S\Theta_t)=(1-t)\mathrm{tr}(SA)+t\thinspace\mathrm{tr}(SB)$: **일차함수**.
   - $C=A^{-1/2}(B-A)A^{-1/2}$(대칭, 고유값 $\mu_k$)로 두면 $\Theta_t=A^{1/2}(I+tC)A^{1/2}$이고 $1+t\mu_k\gt0$. $-\log\det\Theta_t=-\log\det A-\sum_k\log(1+t\mu_k)$, $\frac{d^2}{dt^2}=\sum_k\frac{\mu_k^2}{(1+t\mu_k)^2}\ge0$ → **볼록**.
   - $\lvert(1-t)a+tb\rvert\le(1-t)\lvert a\rvert+t\lvert b\rvert$ (삼각부등식) → 벌점 항 **볼록**.
   - 볼록함수의 합 → $F$는 볼록. ($B\ne A$면 어떤 $\mu_k\ne0$이라 $-\log\det$는 엄밀히 볼록.)
3. **보장:** 국소 최소 = 전역 최소이고(엄밀 볼록이라 해가 있으면 유일), 반복 최적화가 그 해로 수렴할 수 있다. **보장 안 함:** 그 해가 참 정밀도행렬과 같거나 0 패턴(간선)이 참과 일치한다는 것.

### 풀이 10

1. 지수 $=x_2^2+(x_1-x_2)^2+(x_3-x_2)^2+(x_4-x_3)^2$를 전개하면

$$\Theta=\begin{pmatrix}1&-1&0&0\cr -1&3&-1&0\cr 0&-1&2&-1\cr 0&0&-1&1\end{pmatrix}\quad\Rightarrow\quad 1-2-3-4.$$

   SEM의 DAG는 $2\to1$, $2\to3$, $3\to4$ → collider가 없어 moral graph = skeleton = $1-2-3-4$ ✓.
2. $X_1=X_2+\varepsilon_1$ 등에서 직접:

$$\Sigma=\begin{pmatrix}2&1&1&1\cr 1&1&1&1\cr 1&1&2&2\cr 1&1&2&3\end{pmatrix}.$$

3. 조건부 정밀도 = $\Theta$에서 $(1,3,4)$ 행·열을 뽑은 부분행렬

$$\Theta_{AA}=\begin{pmatrix}1&0&0\cr 0&2&-1\cr 0&-1&1\end{pmatrix}$$

   → 간선 $3-4$만, $X_1$은 고립.
4. $\Theta_{AA}-\Theta_{A2}\theta_{22}^{-1}\Theta_{2A}$, $\Theta_{A2}=(-1,-1,0)^\top$, $\theta_{22}=3$:

$$\begin{pmatrix}1&0&0\cr 0&2&-1\cr 0&-1&1\end{pmatrix}-\frac13\begin{pmatrix}1&1&0\cr 1&1&0\cr 0&0&0\end{pmatrix}=\begin{pmatrix}2/3&-1/3&0\cr -1/3&5/3&-1\cr 0&-1&1\end{pmatrix}.$$

   ($\Sigma_{AA}$의 역행렬과 같음.) **새로 생긴 간선 $1-3$**, $1-4$는 여전히 없음. 규칙: 변수를 주변화하면 **그 변수의 이웃들끼리 서로 연결**된다($X_2$의 이웃 $\lbrace1,3\rbrace$). $X_4$는 $X_2$의 이웃이 아니므로 $1-4$는 생기지 않는다.

### 풀이 11

1. $F$는 볼록이므로 0에서의 subgradient가 0을 포함하면 최소. $b=0$에서 매끄러운 부분의 기울기는 $2r$(로그항의 미분은 $2b/(1-b^2)=0$), 벌점의 subgradient는 $[-2\lambda,2\lambda]$. $0\in2r+[-2\lambda,2\lambda]$ ⟺ $\lvert r\rvert\le\lambda$.
2. $r\gt\lambda$이면 $0^-$에서 기울기 $2r-2\lambda\gt0$ → 왼쪽으로 내려가므로 $\hat b\lt0$. $b\lt0$에서 $F'(b)=2r+\frac{2b}{1-b^2}-2\lambda=0$ → $\dfrac{\hat b}{1-\hat b^2}=-(r-\lambda)$.
3. $r-\lambda=3/8$: $8b=-3(1-b^2)$ → $3b^2-8b-3=0$ → $(3b+1)(b-3)=0$ → $\hat b=-1/3$ ($\lvert b\rvert\lt1$).
4. 역행렬은

$$\Theta(b)^{-1}=\frac1{1-b^2}\begin{pmatrix}1&-b\cr -b&1\end{pmatrix}$$

   이므로 비대각 $=-\hat b/(1-\hat b^2)=r-\lambda$ (예: $\tfrac{1/3}{8/9}=\tfrac38$). 즉 모형 공분산은 **표본 공분산 $r$을 λ만큼 0 쪽으로 줄인 값**이고, $r\le\lambda$이면 0이 된다 — 공분산 쪽에서 본 soft thresholding $\mathrm{sign}(r)\max(\lvert r\rvert-\lambda,0)$. 3강 p.16 QUIC가 $\lvert S_{ij}-W_{ij}\rvert\le\lambda$인 간선을 건너뛰는 것과 같은 조건이다.

### 풀이 12

1. 대각이 1이므로 $r_{ij}=-a_{ij}$: $\lvert r_{12}\rvert=\lvert r_{23}\rvert=0.75\gt0.482$ → 유지, $\lvert r_{13}\rvert=0.3\lt0.482$ → 0. $\tilde A$는 $a_{13}$만 0.
2. $\det A=1(1-0.5625)-0.75(0.75-0.225)+0.3(0.5625-0.3)=0.4375-0.39375+0.07875=0.1225$.
   $\det\tilde A=1(1-0.5625)-0.75\cdot0.75=0.4375-0.5625=-0.125\lt0$.
   검정 전엔 양의 정부호였는데 hard thresholding 후 행렬식이 음수 → **유효한 정밀도(공분산)행렬이 아니다.**
3. $\det=1(1-a^2)-a\cdot a=1-2a^2$, 주소행렬식 $1$, $1-a^2$. 양의 정부호 ⟺ $1-2a^2\gt0$ ⟺ $\lvert a\rvert\lt1/\sqrt2\approx0.707$. $a=0.75$는 이를 넘으므로 1–3 원소의 "보정"이 사라지면 깨진다.
4. graphical lasso는 최적화를 처음부터 $\Theta\succ0$**인 집합 안에서** 하고($-\log\det\Theta$가 경계에서 $+\infty$), 0 패턴과 나머지 값을 **동시에** 조정하므로 결과가 항상 양의 정부호다.
