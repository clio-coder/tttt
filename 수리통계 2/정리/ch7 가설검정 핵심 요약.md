# ch7 가설검정 핵심 요약

> **범위:** 중간고사 2 이후 수업 (11/24 – 12/10, 손필기 사진 11장). 가능도비 검정 (LRT), Wald·Rao 검정과 점근분포, 다항분포·분할표, 장애모수, Neyman–Pearson과 UMP, 베이즈·minimax 검정, 다중검정 (FWER·FDR).
> **기말 = 전범위.** 이 노트는 검정 부분만이다. 앞부분은 [중간고사 2 대비](중간고사%202%20대비/README.md)와 [중간고사 1 최종정리](중간고사%201%20최종정리.md).
> **연습기말고사와의 대응:** 6번 = hw5 #9 (두 Beta의 LRT), 7번 = 12/01 수업 (다항분포의 세 검정), 8번 = 12/10 수업 (FWER), 9번 = 11/24 수업 Case 3의 단측판 (분산비 LRT).

---

## 1. 검정의 기본

- **검정함수** $\phi:\mathcal X\to[0,1]$ = 기각할 확률. **검정력 함수** $\beta_\phi(\theta)=\mathbb E_\theta\phi(X)$.
- **수준 α:** $\sup_{\theta\in\Theta_0}\beta_\phi(\theta)\le\alpha$. 귀무 $\Theta_0$와 대립 $\Theta_1$은 $\Theta$의 분할.
- **랜덤화 (이산분포):** 크기를 정확히 α로 맞추려고 경계에서 확률 $\gamma$로 기각.

$$\phi(t)=\begin{cases}1 & t\gt c\cr \gamma & t=c\cr 0 & t\lt c\end{cases},\qquad\gamma=\frac{\alpha-\Pr_{\theta_0}(T\gt c)}{\Pr_{\theta_0}(T=c)},\quad\Pr_{\theta_0}(T\gt c)\le\alpha\le\Pr_{\theta_0}(T\ge c).$$

- 지수분포 평균 검정: $\frac{2n\bar X}{\theta_0}\sim\chi^2_{2n}$ (정확한 분포).

## 2. 가능도비 검정 LRT

$$W=-2\log\lambda=2\lbrace\ell(\hat\theta;x)-\ell(\hat\theta_0;x)\rbrace,\qquad\hat\theta=\text{전체 MLE},\ \hat\theta_0=\Theta_0\text{에서의 MLE}.$$

**푸는 요령:** 두 MLE를 대입해 $W$를 **익숙한 통계량의 단조함수**로 바꾸고, " $W > k$ ⟺ $\lvert T\rvert > c$" 꼴로 기각역을 쓴다. 정규모형에서는 $\ell(\hat\mu,\hat\sigma^2)=-\frac N2\log\hat\sigma^2-\frac N2$라 $W=N\log(\hat\sigma_0^2/\hat\sigma^2)$.

| 문제 | $W$ | 기각역 |
| --- | --- | --- |
| 1표본 정규, $\sigma^2$ 미지 | $n\log\big(1+\frac{T_n^2}{n-1}\big)\approx T_n^2$ | $\lvert T_n\rvert > t_{\alpha/2}(n-1)$ |
| 2표본 정규, 등분산, $H_0:\mu_1=\mu_2$ | $N\log\big(1+\frac{T^2}{N-2}\big)$, $N=n_1+n_2$ | $\lvert T\rvert > t_{\alpha/2}(N-2)$ |
| 등분산 검정 $H_0:\sigma_1^2=\sigma_2^2$ | $N\log(p\gamma+1-p)-n_1\log\gamma$ | $F=S_1^2/S_2^2$가 너무 작거나 큼 |
| 단측 분산 $H_0:\sigma_1^2\le\sigma_2^2$ (연습 9) | $\gamma\le1$이면 0, $\gamma > 1$이면 위 식 (증가) | $F > F_\alpha(n_1-1,n_2-1)$ |
| 두 Beta $(\mu,1)$, $(\theta,1)$ (hw5 #9, 연습 6) | $\lambda=C\thinspace T^n(1-T)^m$ | $T\le c_1$ 또는 $T\ge c_2$, $T\sim\mathrm{Beta}(n,m)$ |
| 두 지수분포 (hw5 #8) | 같은 꼴, $T=\frac{\sum X_i}{\sum X_i+\sum Y_i}$ | 같음 |

**2표본 t의 유도 (11/24 수업)**
1. 전체: $\hat\mu_1=\bar X$, $\hat\mu_2=\bar Y$, $\hat\sigma^2=\frac{SSE}N$, $SSE=\sum(X_i-\bar X)^2+\sum(Y_i-\bar Y)^2$.
2. $H_0$: $\hat\mu_0=\frac{n_1\bar X+n_2\bar Y}N$, $N\hat\sigma_0^2=SSE+n_1(\bar X-\hat\mu_0)^2+n_2(\bar Y-\hat\mu_0)^2=SSE+\frac{n_1n_2}N(\bar X-\bar Y)^2$ ( $\bar X-\hat\mu_0=\frac{n_2}N(\bar X-\bar Y){}$).
3. $W=N\log\frac{\hat\sigma_0^2}{\hat\sigma^2}=N\log\Big(1+\frac{n_1n_2}N\frac{(\bar X-\bar Y)^2}{SSE}\Big)=N\log\Big(1+\frac{T^2}{N-2}\Big)$, $T=\frac{\bar X-\bar Y}{S_p\sqrt{1/n_1+1/n_2}}$, $S_p^2=\frac{SSE}{N-2}$.
- 이분산 (Case 2)은 Welch: $T=\frac{\bar X-\bar Y}{\sqrt{S_1^2/n_1+S_2^2/n_2}}$.

**등분산 검정 (Case 3)** $\hat\sigma_i^2$ = 각 표본의 MLE, $\gamma=\hat\sigma_1^2/\hat\sigma_2^2$, $p=\frac{n_1}N$, $\hat\sigma_0^2=\frac{n_1\hat\sigma_1^2+n_2\hat\sigma_2^2}N=\hat\sigma_2^2(p\gamma+1-p)$.
- $W(\gamma)=N\log(p\gamma+1-p)-n_1\log\gamma$는 $\gamma=1$에서 최솟값 0, 양쪽으로 증가 → 양측 기각.
- $F=\frac{S_1^2}{S_2^2}=\frac{n_1/(n_1-1)}{n_2/(n_2-1)}\gamma\sim F(n_1-1,n_2-1)$ ( $H_0$).
- **단측 (연습 9):** $\gamma\le1$이면 전체 MLE가 이미 $H_0$ 안 → $\lambda=1$. $\gamma > 1$이면 제약 MLE가 경계 $\sigma_1=\sigma_2$ → $W$는 $\gamma$에 대해 증가 → $F > c$. 크기는 경계에서 최대라 $c=F_\alpha(n_1-1,n_2-1)$.

**두 Beta (연습 6)** $A=-\sum\log X_i$, $B=-\sum\log Y_i$. 전체 MLE $\hat\mu=\frac nA$, $\hat\theta=\frac mB$, 귀무 $\hat\psi=\frac{n+m}{A+B}$. 지수 부분이 모두 $e^{-(n+m)+A+B}$로 약분되어

$$\lambda=\frac{(n+m)^{n+m}}{n^nm^m}T^n(1-T)^m,\qquad T=\frac{A}{A+B}=\frac{\sum\log X_i}{\sum\log X_i+\sum\log Y_i}.$$

$H_0$에서 $A\sim\mathrm{Gamma}(n,\text{rate }\mu)$, $B\sim\mathrm{Gamma}(m,\text{rate }\mu)$ 독립 → **$T\sim\mathrm{Beta}(n,m)$**. $T^n(1-T)^m$은 $T=\frac n{n+m}$에서 최대 → $\lambda$ 작음 ⟺ $T$가 양 끝. α = 0.10이면 근사적으로 $\mathrm{Beta}(n,m)$의 5%, 95% 분위수 (정확히는 $c_1^n(1-c_1)^m=c_2^n(1-c_2)^m$과 크기 조건).

## 3. 세 점근 검정 ★★★

$H_0:\theta=\theta_0$, $\theta\in\mathbb R^d$, 점수 $\dot\ell_n(\theta)=\sum s(\theta;X_i)$, $I_1=-\mathbb E[\nabla^2\ell_1]$.

| 검정 | 통계량 | 쓰는 MLE |
| --- | --- | --- |
| LRT | $W_{\mathrm{LRT}}=2\lbrace\ell_n(\hat\theta)-\ell_n(\theta_0)\rbrace$ | 둘 다 |
| Wald | $W_{\mathrm{Wald}}=n(\hat\theta-\theta_0)^\top I_1(\hat\theta)(\hat\theta-\theta_0)$ ( $I_1(\theta_0)$도 가능) | 전체 MLE |
| Rao (score) | $W_{\mathrm{Rao}}=\dot\ell_n(\theta_0)^\top\lbrace nI_1(\theta_0)\rbrace^{-1}\dot\ell_n(\theta_0)$ | 귀무 MLE만 (전체 MLE 불필요) |

$H_0$에서 셋 다 $\xrightarrow{d}\chi^2_d$ (11/26 증명).
1. **LRT ≈ Wald:** $\hat\theta$ 근방 Taylor, $\dot\ell_n(\hat\theta)=0$ → $W_{\mathrm{LRT}}=-(\hat\theta-\theta_0)^\top\ddot\ell_n(\tilde\theta)(\hat\theta-\theta_0)$. $-\frac1n\ddot\ell_n(\tilde\theta)\to I_1(\theta_0)$, $\sqrt n(\hat\theta-\theta_0)=O_p(1)$ → $n(\hat\theta-\theta_0)^\top I_1(\theta_0)(\hat\theta-\theta_0)+o_p(1)$.
2. **Wald ≈ Rao:** $0=\dot\ell_n(\hat\theta)\approx\dot\ell_n(\theta_0)-nI_1(\theta_0)(\hat\theta-\theta_0)$ → $\hat\theta-\theta_0\approx\frac1nI_1^{-1}\dot\ell_n(\theta_0)$ → 이차형식이 $\frac1n\dot\ell_n^\top I_1^{-1}\dot\ell_n$.
3. 점근정규성 $\sqrt n(\hat\theta-\theta_0)\to N(0,I_1^{-1})$ → 이차형식 → $\chi^2_d$.

- **불변성:** LRT와 Rao는 재모수화해도 값이 같다 (가능도 기반). Wald는 $\hat\theta-\theta_0$의 꼴에 의존해 모수화에 따라 바뀐다.
- **유한 표본에서는 다르다:** 비율의 신뢰구간 $\hat p\pm z_{\alpha/2}\sqrt{\hat p(1-\hat p)/n}$ = Wald, 검정 $Z=\frac{\hat p-p_0}{\sqrt{p_0(1-p_0)/n}}$ = score.

**예제 (수업)**

| 모형, $H_0$ | LRT | Wald | Rao |
| --- | --- | --- | --- |
| 지수 평균 $\theta$, $\theta=\theta_0$, $u=\bar X/\theta_0$ | $2n(u-\log u-1)$ | $n(1-\frac1u)^2$ | $n(u-1)^2$ |
| Beta $(\theta,1)$, $\theta=1$ (Ex 14.9) | $2n(\log\hat\theta-1+\frac1{\hat\theta})$ | $n(1-\frac1{\hat\theta})^2$ | $n(1+\frac1n\sum\log x_i)^2$ (= Wald) |
| 라플라스 $\frac12e^{-\lvert x-\theta\rvert}$ (Ex 14.10) | $2(\sum\lvert x_i-\theta_0\rvert-\sum\lvert x_i-\hat\theta\rvert)$, $\hat\theta$=중앙값 | $n(\hat\theta-\theta_0)^2$ | $\frac1n\lbrace\sum\mathrm{sgn}(x_i-\theta_0)\rbrace^2$ = 부호검정 |

(라플라스: $\dot\ell_n=\sum\mathrm{sgn}(x_i-\theta)=2\#(+)-n$, $I_1=\mathbb E(\pm1)^2=1$)

## 4. 다항분포와 분할표 ★★★ — 연습 7

$X\sim\mathrm{Multi}(n;p_1,\dots,p_k)$, 자유모수 $\theta=(p_1,\dots,p_{k-1})^\top$, $p_k=1-\sum_{j<k}p_j$, $H_0:p=p_0$.
- **MLE:** 라그랑주 $\sum x_j\log p_j+\lambda(1-\sum p_j)$ → $p_j=x_j/\lambda$, 합이 1이라 $\lambda=n$ → $\hat p_j=\frac{X_j}n$.
- **LRT:** $W_{\mathrm{LRT}}=2\sum_jX_j\log\frac{X_j}{np_{0j}}$ ( $G^2$) $\to\chi^2_{k-1}$.
- **점수:** $U_j(\theta)=\frac{X_j}{p_j}-\frac{X_k}{p_k}$ ( $j < k$).
- **정보:** $\partial^2_{jj}\ell=-\frac{X_j}{p_j^2}-\frac{X_k}{p_k^2}$, $\partial^2_{jg}\ell=-\frac{X_k}{p_k^2}$ → 기댓값 ( $\mathbb EX_j=np_j$)

$$I_1(\theta)=\mathrm{diag}(p_1^{-1},\dots,p_{k-1}^{-1})+p_k^{-1}\mathbf 1\mathbf 1^\top .$$

- **정확한 항등식:** $\lbrace nI_1(\theta_0)(\hat\theta-\theta_0)\rbrace_j=n\frac{\hat p_j-p_{0j}}{p_{0j}}-\frac n{p_{0k}}(\hat p_k-p_{0k})=\frac{X_j}{p_{0j}}-\frac{X_k}{p_{0k}}=U_j(\theta_0)$. 근사가 아니라 등식.
- 그래서 $W_{\mathrm{Rao}}=U^\top(nI_1)^{-1}U=n(\hat\theta-\theta_0)^\top I_1(\theta_0)(\hat\theta-\theta_0)$.
- **Rao = Pearson:** $d_j=\hat p_j-p_{0j}$, $d_k=-\sum_{j<k}d_j$ →

$$n\Big(\sum_{j\lt k}\frac{d_j^2}{p_{0j}}+\frac{(\sum_{j\lt k}d_j)^2}{p_{0k}}\Big)=n\sum_{j=1}^k\frac{d_j^2}{p_{0j}}=\sum_{j=1}^k\frac{(X_j-np_{0j})^2}{np_{0j}} .$$

- **Wald ( $I_1(\hat\theta){}$) = Neyman:** $\sum_j\frac{(X_j-np_{0j})^2}{X_j}$ — 관측도수가 분모. **어떤 $X_j=0$이면 정의되지 않거나 폭발**한다. Pearson은 기대도수가 분모라 안전.

**분할표 독립성 ( $a\times b$)** $H_0:p_{jk}=p_{j\cdot}p_{\cdot k}$.
- 모수 수: 전체 $ab-1$, 귀무 $(a-1)+(b-1)$ → 자유도 $(a-1)(b-1)$.
- $\hat p_{jk}=\frac{X_{jk}}n$, $\hat p_{j\cdot}=\frac{X_{j\cdot}}n$, $\hat p_{\cdot k}=\frac{X_{\cdot k}}n$, 기대도수 $\hat E_{jk}=\frac{X_{j\cdot}X_{\cdot k}}n$.
- $G^2=2\sum\sum X_{jk}\log\frac{X_{jk}}{\hat E_{jk}}\approx\sum\sum\frac{(X_{jk}-\hat E_{jk})^2}{\hat E_{jk}}$ (분모에 기대도수 → 0으로 나누기 방지).

## 5. 장애모수가 있는 경우 ★★

$\theta=(\xi,\eta)$, $\xi$는 $q$차원 (검정 대상), $\eta$는 $p$차원 (장애모수). $H_0:\xi=\xi_0$, $\hat\theta_0=(\xi_0,\hat\eta_0)$.
- $W_{\mathrm{LRT}}=2\lbrace\ell_n(\hat\theta)-\ell_n(\hat\theta_0)\rbrace$, $W_{\mathrm{Wald}}=n(\hat\xi-\xi_0)^\top S(\hat\theta)(\hat\xi-\xi_0)$, $W_{\mathrm{Rao}}=\dot\ell_n(\hat\theta_0)^\top\lbrace nI_1(\hat\theta_0)\rbrace^{-1}\dot\ell_n(\hat\theta_0)$ → 셋 다 **$\chi^2_q$** (자유도 = 제약의 수).
- **효율적 정보** $S=I_{\xi\xi}-I_{\xi\eta}I_{\eta\eta}^{-1}I_{\eta\xi}=\lbrace(I^{-1})_ {\xi\xi}\rbrace^{-1}\le I_{\xi\xi}$ — $\eta$를 모르는 대가로 정보가 줄어든다.
- **증명 아이디어 (12/03):** $Z_n=\frac1{\sqrt n}\dot\ell_n(\theta_0)\to N(0,I)$. $B=I_{\xi\eta}I_{\eta\eta}^{-1}$, $U_n=Z_{\xi,n}-BZ_{\eta,n}$.
  - $\mathrm{Cov}(U_n,Z_{\eta,n})=I_{\xi\eta}-BI_{\eta\eta}=0$ ( $\eta$ 방향 점수와 무관), $\mathrm{Cov}(U_n)=I_{\xi\xi}-I_{\xi\eta}I_{\eta\eta}^{-1}I_{\eta\xi}=S$.
  - $V_n=S^{-1/2}U_n\to N_q(0,I_q)$ → $U_n^\top S^{-1}U_n=V_n^\top V_n\to\chi^2_q$.
  - Rao: $\dot\ell_n(\hat\theta_0)=(\dot\ell_\xi(\hat\theta_0),0)$이고 $\sqrt n(\hat\eta_0-\eta_0)=I_{\eta\eta}^{-1}Z_{\eta,n}+o_p(1)$ → $\frac1{\sqrt n}\dot\ell_\xi(\hat\theta_0)\approx U_n$ → $W_{\mathrm{Rao}}\approx U_n^\top S^{-1}U_n$.

## 6. Neyman–Pearson과 UMP ★★★

**MP 검정:** 수준 α 검정 $\phi^\ast$가 모든 수준 α 검정 $\phi$에 대해 $\beta_{\phi^\ast}(\theta_1)\ge\beta_\phi(\theta_1)$.

**NP 보조정리** $H_0:\theta=\theta_0$ vs $H_1:\theta=\theta_1$, $f_i=f(\cdot;\theta_i)$.

$$\phi^\ast(x)=\begin{cases}1 & f_1(x) \gt  kf_0(x)\cr \gamma & f_1(x)=kf_0(x)\cr 0 & f_1(x) \lt  kf_0(x)\end{cases},\quad\mathbb E_{\theta_0}\phi^\ast=\alpha\ \Rightarrow\ \text{MP}.$$

**증명:** 모든 $x$에서 $(\phi^\ast-\phi)(f_1-kf_0)\ge0$ (부호가 같다). 적분하면 $\beta_{\phi^\ast}(\theta_1)-\beta_\phi(\theta_1)\ge k\lbrace\mathbb E_{\theta_0}\phi^\ast-\mathbb E_{\theta_0}\phi\rbrace=k(\alpha-\mathbb E_{\theta_0}\phi)\ge0$. $\blacksquare$

**예제**
- 정규 평균 ( $\sigma$ 기지), $\mu_1 > \mu_0$: $\frac{f_1}{f_0}=\exp\lbrace\frac{n(\mu_1-\mu_0)}{\sigma^2}(\bar x-\frac{\mu_0+\mu_1}2)\rbrace$ → $\frac{\sqrt n(\bar X-\mu_0)}\sigma\ge z_\alpha$.
- 이항 $T\sim\mathrm{Bin}(10,p)$, $0.5$ vs $0.7$, α = 0.05: $\frac{f_1}{f_0}=(\frac73)^t(\frac35)^{10}$은 $t$에 증가. $\Pr_{0.5}(T\ge9)=\frac{11}{1024}$, $\Pr_{0.5}(T=8)=\frac{45}{1024}$ → $\gamma=\frac{0.05\cdot1024-11}{45}\approx0.893$. $\phi^\ast$: $T\ge9$ 기각, $T=8$이면 0.893, $T\le7$ 채택.
- 포아송: $\sum X_i > c$ ( $\sim\mathrm{Poi}(n\lambda_0)$, 랜덤화). 지수 (평균): $\sum X_i > c$, $\frac{2\sum X_i}{\theta_0}\sim\chi^2_{2n}$.

**UMP (단측):** 대립의 모든 $\theta_1$에서 같은 MP 검정이 나오면 UMP.
- **단조가능도비 (MLR):** $f_\theta=h(x)c(\theta)e^{\eta(\theta)T(x)}$에서 $\eta$가 증가 → $\frac{f_{\theta_1}}{f_{\theta_2}}$가 $T$의 증가함수 ( $\theta_1 > \theta_2$) → $H_0:\theta\le\theta_0$ vs $\theta > \theta_0$의 UMP = " $T > c$" ( $\mathbb E_{\theta_0}\phi=\alpha$).
- **양측은 보통 UMP가 없다:** 오른쪽 대립에 최적인 검정 ( $\bar X$ 큼)과 왼쪽에 최적인 검정이 다르다.

## 7. 베이즈 검정과 minimax 검정 ★★

$R_0(\phi)=c_0\mathbb E_{\theta_0}\phi$ (1종 손실), $R_1(\phi)=c_1\mathbb E_{\theta_1}(1-\phi)$ (2종 손실), 사전 $(\pi_0,\pi_1)$.
- **베이즈 위험** $r(\pi,\phi)=\pi_0R_0+\pi_1R_1=\pi_1c_1+\int(\pi_0c_0f_0-\pi_1c_1f_1)\phi\thinspace dx$ → 피적분이 음수인 곳에서 $\phi=1$:

$$\phi_\pi(x)=I\Big\lbrace\frac{f_1(x)}{f_0(x)} \gt  \frac{\pi_0c_0}{\pi_1c_1}\Big\rbrace .$$

- **minimax:** $\inf_\phi\max(R_0,R_1)$. **정리:** 사전 $\pi^\ast$의 베이즈 검정 $\phi^\ast$가 $R_0(\phi^\ast)=R_1(\phi^\ast)$이면 minimax.
  - 증명: $\max(R_0(\phi),R_1(\phi))\ge\pi_0^\ast R_0(\phi)+\pi_1^\ast R_1(\phi)\ge\pi_0^\ast R_0(\phi^\ast)+\pi_1^\ast R_1(\phi^\ast)=R_1(\phi^\ast)=\max(R_0(\phi^\ast),R_1(\phi^\ast))$. $\blacksquare$ (중간고사의 "상수위험 베이즈 ⇒ minimax"와 같은 논리)
- **예 (12/08):** $X_i\sim N(\theta,1)$, $n=4$, $0$ vs $1$: $\frac{f_1}{f_0}=e^{4(\bar x-0.5)}$ → $\bar x > 0.5+\frac14\log k$.

| 검정 | 기각역 | $R_0$ | $R_1$ |
| --- | --- | --- | --- |
| NP, α = 0.05 | $\bar x > \frac{1.645}2=0.8225$ | 0.05 | 0.36 |
| 베이즈, $(\pi_0,\pi_1)=(0.8,0.2)$, $c_0=c_1$ | $k=4$: $\bar x > 0.5+\frac{\log4}4=0.847$ | 0.045 | 0.379 |
| minimax, $c_0=c_1$ | $\bar x > 0.5$ (두 오류 확률을 같게) | 0.159 | 0.159 |

## 8. 다중검정 ★★★ — 연습 8

|  | 채택 | 기각 | 합 |
| --- | --- | --- | --- |
| 참인 $H_0$ | $U$ | $V$ (1종 오류) | $m_0$ |
| 거짓인 $H_0$ | $T$ (2종 오류) | $S$ | $m-m_0$ |
| 합 | $m-R$ | $R$ | $m$ |

- **FWER** $=\Pr(V\ge1)$ — 실수를 하나라도 할 확률. **FDR** $=\mathbb E[\mathrm{FDP}]$, $\mathrm{FDP}=\frac V{\max(1,R)}$ — 기각한 것 중 틀린 비율의 기댓값.
- **약한 통제:** 모든 $H_0$가 참일 때만 FWER ≤ α. **강한 통제:** 어떤 참/거짓 조합에서도 FWER ≤ α.
- **Bonferroni** ( $p_i\le\frac\alpha m$ 기각, 의존성 무관, 강한 통제):

$$\mathrm{FWER}=\Pr\Big(\bigcup_{i\in\mathcal H_0}\lbrace p_i\le\tfrac\alpha m\rbrace\Big)\le\sum_{i\in\mathcal H_0}\Pr(p_i\le\tfrac\alpha m)=\frac{m_0}m\alpha\le\alpha .$$

  (귀무에서 $p_i\sim U(0,1)$, 또는 $\Pr(p_i\le t)\le t$)
- **Šidák** ( $p_i\le\alpha_L=1-(1-\alpha)^{1/m}$, **독립**일 때): $\mathrm{FWER}=1-(1-\alpha_L)^{m_0}\le1-(1-\alpha_L)^m=\alpha$. $\alpha_L\ge\frac\alpha m$이라 Bonferroni보다 조금 덜 보수적.
- **BH (FDR 통제):** $p_{(1)}\le\dots\le p_{(m)}$, $\hat k=\max\lbrace k:p_{(k)}\le\frac km\alpha\rbrace$ → $H_{(1)},\dots,H_{(\hat k)}$ 기각.
- **FDR ≤ FWER:** ① $m_0=m$이면 $V=R$ → $\mathrm{FDR}=\Pr(R\ge1)=\mathrm{FWER}$ (약한 통제에서 같다). ② 일반적으로 $\mathrm{FDR}=\Pr(V\ge1)\mathbb E[\frac VR\mid V\ge1]\le\Pr(V\ge1)$ ( $\frac VR\le1$). → FWER 통제는 FDR 통제를 함의, FDR이 덜 엄격해 검정력이 크다.
- **연습 8 (가중 Bonferroni):** 자료를 보기 전에 순서를 정하고 $i$번째를 $p_i\le\frac\alpha{2^i}$로 검정 → $\mathrm{FWER}\le\sum_{i\in\mathcal H_0}\frac\alpha{2^i}\le\alpha\sum_{i\ge1}2^{-i}=\alpha$. 가중치의 합이 1 이하이고 **자료와 무관하게 미리 정했으므로** 강하게 통제한다 (의존성 무관). 다만 뒤쪽 가설은 문턱이 극히 작아 검정력이 거의 없다.
- **p-hacking:** 여러 번 해 보고 유의한 것만 보고, 표본크기를 늘려 가며 검정 — $\mu=\mu_0$여도 언젠가 기각된다.

## 9. 셀프 체크

- [ ] 2표본 t를 LRT에서 유도 ( $N\hat\sigma_0^2=SSE+\frac{n_1n_2}N(\bar X-\bar Y)^2$)
- [ ] 분산비 LRT의 $W(\gamma)$, 단측이면 왜 $F > F_\alpha$인지
- [ ] 두 Beta/지수 LRT → $T\sim\mathrm{Beta}(n,m)$
- [ ] LRT ≈ Wald ≈ Rao의 Taylor 두 줄, 불변성
- [ ] 다항: $I_1$, $U(\theta_0)=nI_1(\theta_0)(\hat\theta-\theta_0)$, Rao = Pearson, Wald = Neyman ( $X_j=0$ 문제)
- [ ] 장애모수: $S=I_{\xi\xi}-I_{\xi\eta}I_{\eta\eta}^{-1}I_{\eta\xi}$, 자유도 $q$, 분할표 $(a-1)(b-1)$
- [ ] NP 증명 한 줄, 이항 랜덤화 $\gamma$, MLR → 단측 UMP
- [ ] 베이즈 검정 문턱 $\frac{\pi_0c_0}{\pi_1c_1}$, 위험 같으면 minimax
- [ ] Bonferroni·Šidák 증명, BH 절차, FDR ≤ FWER 증명
