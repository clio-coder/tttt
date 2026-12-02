# 심수기 퀴즈 총정리 (11/30, 범위 11/4–11/25 수업 7번)

> **(12/3 추가) 끝난 퀴즈 (Quiz 3).** 답안: `Quiz3_Answer_Key.pdf` — VAE의 $R+KL$ 계산·추정, 두 점 데이터의 conditional score·posterior·DSM 최소점. 분석과 이어지는 기말 대비 문제는 [기말고사 대비문제](../문제풀이/기말고사%20대비문제.md).

> **범위**: [11/4 linear attention·LN·ViT](../수업정리/11.04%20수업정리.md) · 11/9 [Swin](../수업정리/11.09%20수업정리%201%20-%20Swin%20Transformer.md), [생성 모델·MLE=KL](../수업정리/11.09%20수업정리%202%20-%20생성%20모델%20입문.md) · [11/11 VAE](../수업정리/11.11%20수업정리.md) · [11/16·11/18 VAE 마무리·ODE·SDE](../수업정리/11.16-11.18%20수업정리.md) · [11/23 Fokker–Planck·OU](../수업정리/11.23%20수업정리.md) · [11/25 score·DSM](../수업정리/11.25%20수업정리.md)
> 출제 공지는 자료에 없다. 순위는 **판서 분량, 별표·박스, "Check by yourself"** 로 정한 것이다.
> 표시: 🔴 증명·유도 · 🧮 계산 · ★ 직접 풀라고 남긴 것 · ⚠️ 헷갈리는 것. 문제의 수치는 스크립트로 검산했다.

## 0. 한 장 흐름

```
[11/4]  attention은 O(N²) ─▶ linear attention: sim → φ(q)ᵀφ(k), 곱하는 순서를 바꿔 O(N)
        정규화: BN(채널) / LN-CNN(이미지 한 장) / LN-TF(토큰 하나)   │  ViT: 패치 = 토큰, GELU = xΦ(x)
[11/9]  Swin: window 안에서만 → 4NC² + 2NM²C = O(N)
        생성 모델: p_θ ≈ p_data  ⇒  MLE ⇔ cross entropy 최소화 ⇔ KL(p_data‖p_θ) 최소화
          │ 잠재 변수 z로 생성하려면 log p(x) = log∫p_θ(x|z)p(z)dz 가 필요한데 적분이 안 됨
[11/11] ELBO: log p(x) ≥ E_q[log p_θ(x|z)] − KL(q_φ(z|x)‖p(z))   (Jensen)
[11/16] Gaussian KL 닫힌 꼴 증명 + reparameterization z = μ + σε  ⇒ 학습 가능한 손실
          │ "encoder를 배우지 않고 정해진 방식으로 잡음을 더하면?"
[11/18] ODE(flow model) ─ + σ dW ─▶ SDE(diffusion model), Euler → Euler–Maruyama
[11/23] SDE의 밀도 = Fokker–Planck eq.  │ OU: X_t|X_0 ~ N(e^{−βt}X_0, σ_t²)  (data → noise)
        거꾸로 가려면 score ∇log p_t 가 필요 (reverse SDE)
[11/25] score를 NN으로: DSM — 모르는 ∇log p_t 대신 아는 −ε/σ_t 를 맞혀도 손실은 상수 차이
```

## 1. 출제 예상 순위

| 순위 | 내용 | 형태 | 근거 | 노트 |
| :---: | --- | --- | --- | --- |
| 1 | **DSM 증명** (score 손실 = DSM + 상수) | 🔴 | 판서 3쪽, 이번 범위에서 가장 긴 증명 | 11/25 §5 |
| 2 | **ELBO 유도** (Jensen) | 🔴 | VAE의 핵심 | 11/11 §4 |
| 3 | **Gaussian KL 닫힌 꼴** 증명 | 🔴 | 별표, 11/11에서 식만 쓰고 11/16에 증명 | 11/16 §1.2 |
| 4 | **OU의 $X_t\mid X_0$** (평균: 기댓값 0, 분산: Ito isometry) | 🔴🧮 | 박스 "Why (∗) holds?", 별표 | 11/23 §4 |
| 5 | **정상 밀도가 FP를 만족** | 🔴★ | "Check by yourself" | 11/23 §4.1 |
| 6 | **conditional score $=-\varepsilon/\sigma_t$** , $\lambda(t)=\sigma_t^2$ | 🔴🧮 | 여러 겹 동그라미 | 11/25 §4 |
| 7 | **MLE ⇔ KL 최소화** | 🔴 | 판서 3쪽, 빨강 박스 | 11/9-2 §5 |
| 8 | **Fokker–Planck eq. 유도** | 🔴 | 판서 2쪽 | 11/23 §2 |
| 9 | **linear attention $O(N)$** | 🔴🧮 | 판서 4쪽, 형광·박스 | 11/4 §1 |
| 10 | **BN / LN(CNN) / LN(TF)** 계산 | 🧮 | 판서 수치 예 | 11/4 §2 |
| 11 | **reparameterization** 과 $\nabla_\phi R$ | 🔴🧮 | 11/11, 11/16 두 번 | 11/16 §2 |
| 12 | reverse SDE, 샘플링 알고리즘, $Y_t=\bar X_{T-t}$ | 🔴 서술 | 11/25 판서 4쪽 | 11/25 §1–2 |
| 13 | **Swin 계산량** $2NM^2C$ | 🔴🧮 | 판서 3쪽 (슬라이드는 "advanced") | 11/9-1 §3–4 |
| 14 | Brownian motion 정의, ODE → SDE, Euler·Heun·Euler–Maruyama | 🧮 서술 | 11/18 필기 | 11/16 §3–7 |
| 15 | ViT 단계·식, GELU, ViT vs CNN, autoencoder가 생성에 안 되는 이유 | 서술 | 밑줄·동그라미 | 11/4 §4–6, 11/11 §3 |

**시간이 없으면 1–6만** 백지에 써 본다.

## 2. 공식 한 장

| 주제 | 공식 |
| --- | --- |
| attention = 가중평균 | $\hat v_i=\frac{\sum_j\mathrm{sim}(q_i,k_j)v_j}{\sum_j\mathrm{sim}(q_i,k_j)}$ , $\mathrm{sim}(q,k)=\exp(q^\top k/\sqrt D)$ |
| linear attention | $\tilde v_i=\frac{S^\top\phi(q_i)}{\phi(q_i)^\top z}$ , $S=\sum_j\phi(k_j)v_j^\top$ , $z=\sum_j\phi(k_j)$ , $\phi=\mathrm{ELU}+1$ ( $x+1$ / $e^x$ ) |
| 정규화 축 | BN: 같은 채널 (배치·공간 전체) · LN(CNN): 이미지 한 장 전체 · LN(TF): 토큰 하나의 특징 |
| ViT | $z_0=[x_{class};x_p^1E;\dots;x_p^NE]+E_{pos}$ , $z'=\mathrm{MSA}(\mathrm{LN}(z))+z$ , $z=\mathrm{MLP}(\mathrm{LN}(z'))+z'$ , $y=\mathrm{LN}(z_L^0)$ |
| GELU | $x\Phi(x)$ |
| MSA / W-MSA | $4NC^2+2N^2C$ / $4NC^2+2NM^2C$ ( $N=hw$ , window $N/M^2$ 개) |
| cross entropy | $H(P_{data},P_\theta)=KL(P_{data}\Vert P_\theta)+H(P_{data})$ |
| ELBO | $\log p(x)\ge\mathbb E_{q_\phi(z\mid x)}[\log p_\theta(x\mid z)]-D_{KL}(q_\phi(z\mid x)\Vert p(z))$ |
| Gaussian KL | $D_{KL}(N(\mu,\Sigma)\Vert N(0,I))=\frac12(\mathrm{tr}\Sigma+\lVert\mu\rVert^2-d-\log\det\Sigma)$ |
| VAE 손실 | $\sum_i\frac1{\tau^2}\mathbb E_\varepsilon\lVert x_i-f_\theta(\mu_\phi+\Sigma_\phi^{1/2}\varepsilon)\rVert^2+\mathrm{tr}\Sigma_\phi+\lVert\mu_\phi\rVert^2-\log\det\Sigma_\phi$ |
| reparameterization | $z=\mu_\phi+\sigma_\phi\varepsilon$ , $\nabla_\phi R=\frac{\partial R}{\partial z}[\nabla_\phi\mu_\phi+\varepsilon\nabla_\phi\sigma_\phi]$ |
| flow | $\frac d{dt}\psi_t(x_0)=u_t(\psi_t(x_0))$ , $\psi_0(x_0)=x_0$ |
| Euler / Heun | $X_{t+h}=X_t+hu_t(X_t)$ / $X_t+\frac h2(u_t(X_t)+u_{t+h}(\tilde X_{t+h}))$ |
| Brownian motion | $W_t-W_s\sim N(0,(t-s)I)$ , 독립 증분, $W_{t+h}=W_t+\sqrt h\varepsilon$ |
| Euler–Maruyama | $X_{t+h}=X_t+hu_t(X_t)+\sqrt h\thinspace\sigma_t\varepsilon_t$ |
| Fokker–Planck | $\partial_tp_t=-\partial_x(fp_t)+\frac{g^2}2\partial_x^2p_t$ |
| Ito isometry | $\mathbb E[(\int_0^tH_sdW_s)^2]=\int_0^t\mathbb E\lvert H_s\rvert^2ds$ |
| OU | $dX=-\beta Xdt+\sigma dW$ : $X_t\mid X_0\sim N(e^{-\beta t}X_0,\sigma_t^2I)$ , $\sigma_t^2=\frac{\sigma^2}{2\beta}(1-e^{-2\beta t})$ , 극한 $N(0,\frac{\sigma^2}{2\beta}I)$ |
| reverse SDE | $d\bar X=(f-g^2\nabla_x\log p_t)dt+gd\bar W$ |
| conditional score | $\nabla\log p_{t\mid0}=-\frac1{\sigma_t^2}(X_t-e^{-\beta t}X_0)=-\frac\varepsilon{\sigma_t}$ , $\lambda(t)=\sigma_t^2$ |
| score의 정체 | $\nabla\log p_t(X_t)=\mathbb E[\nabla\log p_{t\mid0}(X_t\mid X_0)\mid X_t]$ |

## 3. 🔴 증명 체크리스트 (뼈대만 보고 백지에)

| ☐ | 증명 | 뼈대 |
| --- | --- | --- |
| ☐ | DSM | $u=\mathbb E[\tilde u\mid X_t]$ : $\frac{\nabla p}p$ → 주변화 → $\nabla p=p\nabla\log p$ → Bayes → posterior 기댓값 ∥ 손실: 제곱 전개 ( $\lVert u\rVert^2$ 은 $C_1$ ) → $u$ 대입 → $s_t$ 는 $X_t$ 의 함수 → tower → $\lVert\tilde u\rVert^2$ 더하고 빼기 ( $C_2$ ) → 완전제곱 |
| ☐ | ELBO | $\log\int p_\theta(x\mid z)p(z)dz$ → $q/q$ 곱해 $\log\mathbb E_q$ → Jensen → 로그 분리 → $-D_{KL}$ |
| ☐ | Gaussian KL | $\log q-\log p$ → $\frac12(-\log\det\Sigma-\mathbb E[(z-\mu)^\top\Sigma^{-1}(z-\mu)]+\mathbb E[z^\top z])$ → $u^\top Au=\mathrm{tr}(Auu^\top)$ 로 $d$ → $\mathrm{tr}\Sigma+\lVert\mu\rVert^2$ |
| ☐ | OU | $X_t=e^{-\beta t}X_0+\sigma e^{-\beta t}\int_0^te^{\beta s}dW_s$ → 평균: Ito 적분 0 → 분산: Ito isometry → $\int_0^te^{2\beta s}ds$ |
| ☐ | ★ 정상 밀도 | $p'=-\frac{2\beta}{\sigma^2}xp$ → $\frac{\sigma^2}2p'=-\beta xp=fp$ → 미분 |
| ☐ | conditional score | 다변량 정규 로그밀도 → $x$ 로 미분 → $X_t-e^{-\beta t}X_0=\sigma_t\varepsilon$ |
| ☐ | MLE ⇔ KL | $\prod\to\sum\log$ → 대수의 법칙 → $\arg\min H(P_{data},P_\theta)$ → $H=KL+H(P_{data})$ , $H(P_{data})$ 는 $\theta$ 와 무관 |
| ☐ | Fokker–Planck | $\partial_t\mathbb E[\varphi]$ 차분 → Euler–Maruyama → Taylor 2차 → $\mathbb E[Z]=0,\mathbb E[Z^2]=1$ → 부분적분 1번·2번 → 모든 $\varphi$ |
| ☐ | linear attention | softmax = sim 가중평균 → $\phi(q_i)^\top\phi(k_j)$ → $\phi(q_i)$ 를 $\sum_j$ 밖으로 → $S,z$ 한 번만 |
| ☐ | W-MSA | 행렬곱 $O(mnk)$ → window 하나 $2(M^2)^2C$ → $\times N/M^2$ |
| ☐ | $Y_t$ | $s=T-t$ , $ds=-dt$ → $\bar W_s=W_T-W_{T-s}$ → 증분 $W_t-W_{t-h}\sim N(0,h)$ |

## 4. 예상 문제

### 문제 1. DSM (🔴)

$u_t=\nabla\log p_t(X_t)$ , $\tilde u_t=\nabla\log p_{t\mid0}(X_t\mid X_0)$ , $s_t=s_\theta(X_t,t)$ . (a) $u_t=\mathbb E[\tilde u_t\mid X_t]$ 를 보여라. (b) $\mathbb E_{X_t}\lVert s_t-u_t\rVert^2=\mathbb E_{X_0}\mathbb E_{X_t\mid X_0}\lVert s_t-\tilde u_t\rVert^2+C$ 를 보여라.

<details><summary>풀이</summary>

(a) $\nabla\log p_t(x_t)=\frac{\nabla p_t(x_t)}{p_t(x_t)}=\frac1{p_t(x_t)}\int\nabla p_{t\mid0}(x_t\mid x_0)p_0(x_0)dx_0$ (주변화) $=\int\nabla\log p_{t\mid0}(x_t\mid x_0)\frac{p_{t\mid0}(x_t\mid x_0)p_0(x_0)}{p_t(x_t)}dx_0$ ( $\nabla p=p\nabla\log p$ ) $=\int\nabla\log p_{t\mid0}\thinspace p_{0\mid t}(x_0\mid x_t)dx_0$ (Bayes) $=\mathbb E[\tilde u_t\mid X_t=x_t]$ .

(b) $\mathbb E\lVert s_t-u_t\rVert^2=\mathbb E[\lVert s_t\rVert^2-2\langle s_t,u_t\rangle]+C_1$ , $C_1=\mathbb E\lVert u_t\rVert^2$ .

(a)를 넣고, $s_t$ 는 $X_t$ 만의 함수라 조건부 기댓값 안으로 넣을 수 있다: $\langle s_t,\mathbb E[\tilde u_t\mid X_t]\rangle=\mathbb E[\langle s_t,\tilde u_t\rangle\mid X_t]$ .

tower property로 $=\mathbb E_{X_0,X_t}[\lVert s_t\rVert^2-2\langle s_t,\tilde u_t\rangle]+C_1$ .

$\lVert\tilde u_t\rVert^2$ 을 더하고 빼면 $=\mathbb E_{X_0,X_t}\lVert s_t-\tilde u_t\rVert^2+C_2$ , $C_2=C_1-\mathbb E\lVert\tilde u_t\rVert^2$ . $\theta$ 와 무관하므로 최소점이 같다. ∎

</details>

### 문제 2. ELBO (🔴🧮)

(a) ELBO를 유도하고 쓴 부등식과 근거를 적어라. (b) $z\in\lbrace0,1\rbrace$ , $p(z)=(\frac12,\frac12)$ , 어떤 $x$ 에서 $p(x\mid z=0)=0.8$ , $p(x\mid z=1)=0.2$ , $q(z\mid x)=(0.7,0.3)$ 일 때 $\log p(x)$ 와 ELBO를 구하라. (c) $q$ 를 무엇으로 잡으면 등호인가?

<details><summary>풀이</summary>

(a) $\log p(x)=\log\int p_\theta(x\mid z)p(z)dz=\log\mathbb E_q\big[\frac{p_\theta(x\mid z)p(z)}{q(z\mid x)}\big]\ge\mathbb E_q\big[\log\frac{p_\theta(x\mid z)p(z)}{q(z\mid x)}\big]=\mathbb E_q[\log p_\theta(x\mid z)]-D_{KL}(q\Vert p(z))$ . Jensen ( $\log$ 는 오목).

(b) $p(x)=0.5\cdot0.8+0.5\cdot0.2=0.5$ , $\log p(x)\approx-0.693$ . 재구성항 $0.7\log0.8+0.3\log0.2\approx-0.639$ , KL $0.7\log1.4+0.3\log0.6\approx0.082$ → ELBO $\approx-0.721$ ( $\lt-0.693$ ).

(c) posterior $q=p(z\mid x)=(0.8,0.2)$ . 차이는 $D_{KL}(q\Vert p(z\mid x))\approx0.028$ (보충).

</details>

### 문제 3. Gaussian KL (🔴🧮)

$D_{KL}(N(\mu,\Sigma)\Vert N(0,I_d))$ 를 유도하고, $\mu=(1,-1)$ , $\Sigma=\mathrm{diag}(1,\frac14)$ 일 때 값을 구하라.

<details><summary>풀이</summary>

$\log q-\log p=-\frac12\log\det\Sigma-\frac12(z-\mu)^\top\Sigma^{-1}(z-\mu)+\frac12z^\top z$ ( $\frac d2\log2\pi$ 소거).

$\mathbb E_q[(z-\mu)^\top\Sigma^{-1}(z-\mu)]=\mathrm{tr}(\Sigma^{-1}\mathbb E_q[(z-\mu)(z-\mu)^\top])=\mathrm{tr}(I)=d$ . $\mathbb E_q[zz^\top]=\Sigma+\mu\mu^\top$ → $\mathbb E_q[z^\top z]=\mathrm{tr}\Sigma+\lVert\mu\rVert^2$ . 따라서 $\frac12(\mathrm{tr}\Sigma+\lVert\mu\rVert^2-d-\log\det\Sigma)$ . ∎

값: $\frac12(1.25+2-2-\log0.25)=\frac12(1.25+1.386)\approx1.318$ .

</details>

### 문제 4. OU process (🔴🧮★)

$dX_t=-\beta X_tdt+\sigma dW_t$ . (a) $X_t\mid X_0$ 의 평균과 분산을 유도하라. (b) $\beta=\frac12$ , $\sigma=1$ , $t=2\ln2$ , $X_0=4$ 일 때 분포는? (c) $p(x)\propto e^{-\beta x^2/\sigma^2}$ 이 정상 해임을 FP eq.로 보여라.

<details><summary>풀이</summary>

(a) $d(e^{\beta t}X_t)=\sigma e^{\beta t}dW_t$ → $X_t=e^{-\beta t}X_0+\sigma e^{-\beta t}\int_0^te^{\beta s}dW_s$ . Ito 적분의 기댓값은 0이라 평균 $e^{-\beta t}X_0$ . 분산 $\sigma^2e^{-2\beta t}\mathbb E[(\int_0^te^{\beta s}dW_s)^2]=\sigma^2e^{-2\beta t}\int_0^te^{2\beta s}ds=\frac{\sigma^2}{2\beta}(1-e^{-2\beta t})$ (Ito isometry).

(b) $e^{-\beta t}=\frac12$ , 분산 $1\cdot(1-\frac14)=0.75$ → $N(2,0.75)$ .

(c) $p'=-\frac{2\beta}{\sigma^2}xp$ 이므로 $\frac{\sigma^2}2p'=-\beta xp=fp$ . 미분하면 $\frac{\sigma^2}2p''=\partial_x(fp)$ , 즉 $-\partial_x(fp)+\frac{\sigma^2}2p''=0=\partial_tp$ . ∎

</details>

### 문제 5. conditional score와 reverse 스텝 (🔴🧮)

문제 4(b)의 설정. (a) $X_t=2.75$ 의 conditional score를 두 가지 방법(정의, $-\varepsilon/\sigma_t$ )으로 구하라. (b) $\lambda(t)=\sigma_t^2$ 이면 DSM 손실은 어떤 꼴인가? (c) $\bar X_k=2$ , score $=-1$ , $\Delta t=0.1$ , $Z_k=1$ 일 때 reverse 한 스텝은? (d) score 없이 부호만 바꾸면 왜 안 되나?

<details><summary>풀이</summary>

(a) $-\frac{2.75-2}{0.75}=-1$ . $\varepsilon=\frac{0.75}{\sqrt{0.75}}\approx0.866$ , $-\varepsilon/\sigma_t=-0.866/0.866=-1$ .

(b) $\sigma_t^2\lVert s_\theta+\varepsilon/\sigma_t\rVert^2=\lVert\sigma_ts_\theta+\varepsilon\rVert^2$ — 더한 잡음을 맞히는 문제.

(c) $\bar X_{k-1}=\bar X_k-\Delta t(-\beta\bar X_k-\sigma^2s)+\sigma\sqrt{\Delta t}Z=2-0.1(-1+1)+0.316\approx2.316$ .

(d) 새로 뽑은 $Z$ 는 forward의 잡음을 빼 주지 못하고 또 더한다 ( $-Z\overset{D}{=}Z$ ). 분산이 커진다.

</details>

### 문제 6. MLE와 KL (🔴)

$x_i\sim P_{data}$ i.i.d.일 때 $n\to\infty$ 에서 $\arg\max_\theta\sum\log P_\theta(x_i)\iff\arg\min_\theta KL(P_{data}\Vert P_\theta)$ 를 보여라.

<details><summary>풀이</summary>

$\frac1n\sum\log P_\theta(x_i)\to\mathbb E_{P_{data}}[\log P_\theta]$ (대수의 법칙) 이므로 MLE는 $\arg\min\mathbb E_{P_{data}}[-\log P_\theta]=\arg\min H(P_{data},P_\theta)$ . 그리고 $KL(P_{data}\Vert P_\theta)=\mathbb E[\log P_{data}]-\mathbb E[\log P_\theta]=H(P_{data},P_\theta)-H(P_{data})$ . $H(P_{data})$ 는 $\theta$ 와 무관하므로 최소점이 같다. ∎

</details>

### 문제 7. Fokker–Planck (🔴)

(a) $dX=fdt+gdW$ ( $g=g(t)$ )의 FP eq.를 유도하라. (b) $f=0$ , $g=\sigma$ 이면 어떤 식인가? $p_t=N(0,\sigma^2t)$ 가 해임을 확인하라.

<details><summary>풀이</summary>

(a) test function $\varphi$ 에 대해 $\partial_t\mathbb E[\varphi(X)]\approx\frac1{\Delta t}\mathbb E[\varphi(X+\Delta tf+\sqrt{\Delta t}gZ)-\varphi(X)]$ . Taylor: $\Delta t\varphi'f+\sqrt{\Delta t}\varphi'gZ+\frac12\varphi''g^2\Delta tZ^2+O(\Delta t^{3/2})$ . $\mathbb E[Z]=0$ , $\mathbb E[Z^2]=1$ ( $Z\perp X$ ) → $\mathbb E[\varphi'f+\frac12g^2\varphi'']$ . 부분적분: $\int\varphi\partial_tp=\int\varphi(-\partial_x(fp)+\frac12g^2\partial_x^2p)$ . 모든 $\varphi$ 이므로 결론. ∎

(b) $\partial_tp=\frac{\sigma^2}2\partial_x^2p$ . $p=(2\pi\sigma^2t)^{-1/2}e^{-x^2/2\sigma^2t}$ 이면 $\partial_tp=p\big(-\frac1{2t}+\frac{x^2}{2\sigma^2t^2}\big)$ , $\partial_x^2p=p\big(\frac{x^2}{\sigma^4t^2}-\frac1{\sigma^2t}\big)$ 라 $\frac{\sigma^2}2$ 를 곱하면 같다. ∎

</details>

### 문제 8. Linear attention (🔴🧮)

(a) $O(N)$ 이 되는 이유를 식으로 설명하라. (b) $\phi=\mathrm{ELU}+1$ (성분별 $x\ge0$ 이면 $x+1$ , 아니면 $e^x$ ), $q_1=(1,0)$ , $k_1=(0,1)$ , $k_2=(1,-1)$ , $v_1=2$ , $v_2=4$ 일 때 $\tilde v_1$ 은?

<details><summary>풀이</summary>

(a) $\tilde v_i=\frac{\sum_j\phi(q_i)^\top\phi(k_j)v_j}{\sum_j\phi(q_i)^\top\phi(k_j)}$ 에서 $\phi(q_i)$ 가 $j$ 와 무관해 합 밖으로 나온다. $S=\sum\phi(k_j)v_j^\top$ ( $O(Nrd_v)$ ), $z=\sum\phi(k_j)$ ( $O(Nr)$ )를 한 번만 계산하고 $i$ 마다 $O(rd_v)$ . $N\times N$ 행렬을 만들지 않는다.

(b) $\phi(q_1)=(2,1)$ , $\phi(k_1)=(1,2)$ , $\phi(k_2)=(2,e^{-1})$ . $S=(1\cdot2+2\cdot4,\ 2\cdot2+4e^{-1})\approx(10,5.472)$ , $z\approx(3,2.368)$ . $\tilde v_1=\frac{20+5.472}{6+2.368}\approx3.044$ .

</details>

### 문제 9. BN vs LN (🧮)

CNN, $B=2$ , $C=2$ , $H=1$ , $W=2$ (행 = 채널): $X^{(1)}$ = [[2, 4], [6, 8]], $X^{(2)}$ = [[0, 2], [2, 4]]. $X^{(1)}$ 의 첫 값 2를 BN, LN(CNN), LN(TF)로 정규화하라.

<details><summary>풀이</summary>

BN: 채널 1 = {2, 4, 0, 2}, $\mu=2$ , $\sigma^2=2$ → $0$ .

LN(CNN): 이미지 1 = {2, 4, 6, 8}, $\mu=5$ , $\sigma^2=5$ → $-3/\sqrt5\approx-1.342$ .

LN(TF): 토큰 1 = (2, 6), $\mu=4$ , $\sigma^2=4$ → $-1$ .

</details>

### 문제 10. Swin 계산량 (🔴🧮)

(a) W-MSA의 attention 비용을 유도하라. (b) $h=w=28$ , $M=7$ , $C=192$ 일 때 window 개수와, attention 부분(곱 두 번) 비용이 full의 몇 분의 1인지 구하라.

<details><summary>풀이</summary>

(a) window 하나 토큰 $M^2$ 개 → $2(M^2)^2C=2M^4C$ , window $N/M^2$ 개 → $2NM^2C$ . $M,C$ 고정이면 $O(N)$ (MSA는 $2N^2C$ 라 $O(N^2)$ ).

(b) $N=784$ , window $784/49=16$ 개. $2N^2C=236{,}027{,}904$ vs $2NM^2C=14{,}751{,}744$ → $\frac1{16}$ ( $=M^2/N$ ).

</details>

### 문제 11. Reparameterization (🔴🧮)

(a) 왜 필요한가? (b) $\mu=\phi_1x$ , $\sigma=\phi_2x$ , $z=\mu+\sigma\varepsilon$ , $f(z)=3z$ , $R=\frac12(f(z)-x)^2$ . $x=2$ , $\phi_1=0.5$ , $\phi_2=0.25$ , $\varepsilon=2$ 일 때 $\partial R/\partial\phi_1$ , $\partial R/\partial\phi_2$ 는?

<details><summary>풀이</summary>

(a) $z\sim N(\mu_\phi,\sigma_\phi^2)$ 를 그냥 뽑으면 $\partial z/\partial\phi$ 가 없어 backprop이 끊긴다. $z=\mu+\sigma\varepsilon$ 로 쓰면 무작위성은 $\varepsilon$ 에만 있고 $\mu,\sigma$ 로 미분된다. $\mathbb Ez=\mu$ , $\mathrm{Var}z=\sigma^2$ 라 분포는 그대로.

(b) $\mu=1$ , $\sigma=0.5$ , $z=2$ , $f=6$ . $\frac{\partial R}{\partial z}=3(6-2)=12$ . $\frac{\partial R}{\partial\phi_1}=12\cdot x=24$ , $\frac{\partial R}{\partial\phi_2}=12\cdot\varepsilon x=48$ .

</details>

### 문제 12. ODE·SDE 수치 방법 (🧮)

(a) $u_t(x)=-2x$ , $X_0=1$ 의 flow와 $X_1$ 의 참값. (b) $h=0.5$ 로 Euler 2스텝, Heun 2스텝의 $X_1$ . (c) Brownian motion의 정의와 $W_{t+h}=W_t+\sqrt h\varepsilon$ 에서 왜 $\sqrt h$ 인가?

<details><summary>풀이</summary>

(a) $\psi_t(x_0)=e^{-2t}x_0$ (초기조건 $\psi_0=x_0$ , $\frac d{dt}\psi_t=-2\psi_t=u_t(\psi_t)$ ), $X_1=e^{-2}\approx0.135$ .

(b) Euler: $1\to0\to0$ . Heun: $\tilde X=0$ , $X=1+0.25(-2-0)=0.5$ → 다음 $0.25$ .

(c) $W_0=0$ , 연속, $W_t-W_s\sim N(0,(t-s)I)$ , 겹치지 않는 증분은 독립. $\mathrm{Var}(W_{t+h}-W_t)=h$ 이려면 표준편차가 $\sqrt h$ .

</details>

### 문제 13. 짧은 답

<details><summary>(a) ViT의 다섯 단계와 global token</summary>패치 분할 → linear projection(또는 CNN feature: hybrid) → positional encoding → 맨 앞 global token → Transformer + head. global token은 토큰들을 분류용 고정 차원 벡터로 모으는 보조 토큰</details>
<details><summary>(b) 224×224×3, 패치 16: 토큰 수와 패치 벡터 차원</summary>196개 (+ global 1), 16·16·3 = 768</details>
<details><summary>(c) GELU</summary>xΦ(x), Φ는 표준정규 CDF</details>
<details><summary>(d) ViT vs CNN</summary>CNN: local, translation equivariance O. ViT: global, X. 작은 데이터는 ResNet, 큰 데이터(JFT-300M)는 ViT가 앞섬</details>
<details><summary>(e) patch merging과 shifted window의 역할</summary>patch merging: 2×2를 합쳐 공간 절반·채널 두 배(계층 구조). shifted window: 층마다 window를 옮겨 window 사이 정보 교환</details>
<details><summary>(f) explicit vs implicit density, PixelCNN의 장단점</summary>explicit: p<sub>model</sub>을 정의하고 푼다, implicit: 정의 없이 샘플링만. PixelCNN: likelihood 계산 가능, 순차 생성이라 느림 (32×32에 1024번 forward)</details>
<details><summary>(g) autoencoder를 생성에 바로 못 쓰는 이유와 해결</summary>prior p(z)를 모름 → KL로 q<sub>φ</sub>(z|x)를 N(0, I)에 맞춤</details>
<details><summary>(h) autoencoder가 항등함수가 되면 되는데도 유용한 이유</summary>x의 정보를 작은 차원의 z에 눌러 담아야 재구성할 수 있어서</details>
<details><summary>(i) Gaussian decoder가 제곱오차가 되는 이유</summary>log N(x; μ<sub>θ</sub>(z), I) = −½‖x − μ<sub>θ</sub>(z)‖² + 상수</details>
<details><summary>(j) flow model과 diffusion model</summary>ODE(무작위성은 출발점뿐) vs SDE(매 순간 잡음). 둘 다 X₀ ∼ p<sub>init</sub> → X₁ ∼ p<sub>data</sub></details>
<details><summary>(k) SDE로 이미지를 생성하는 순서</summary>T가 크면 p<sub>T</sub> ≈ N(0, σ<sub>T</sub>²I) → X<sub>T</sub>를 뽑음 → score N.N.을 넣은 reverse SDE를 k = k<sub>f</sub>, …, 1로 돌림</details>
<details><summary>(l) score N.N.을 쓰는 이유, (A1)과 (A2)</summary>p<sub>t</sub>를 몰라 ∇log p<sub>t</sub>를 NN으로 배움. (A1) denoising score matching, (A2) sliced score matching</details>

---

## 5. ⚠️ 자주 틀리는 것 (자료의 오기 포함)

| 헷갈리는 것 | 바른 것 |
| --- | --- |
| 시간 방향 | 11/16–18: $t=1$ 이 데이터. 11/23–25: $t=0$ 이 데이터, $T$ 가 잡음 |
| OU의 극한 분산 | $\frac{\sigma^2}{2\beta}$ (11/18 필기의 $\sigma^2$ 은 오기) |
| OU의 상수 | 11/18은 $\theta$ , 11/23은 $\beta$ (같은 것) |
| $\sigma$ vs $\sigma_t$ | $\sigma$ = SDE의 잡음 상수, $\sigma_t$ = $X_t\mid X_0$ 의 표준편차 |
| conditional score | $-\varepsilon/\sigma_t$ ( $\sigma_t^2$ 으로 나누지 않음. $-\frac{1}{\sigma_t^2}$ 은 $X_t-e^{-\beta t}X_0$ 앞) |
| reverse 알고리즘 | $\sigma^2\nabla_x\log p_t$ (판서는 $\nabla_x$ 빠짐), score 앞은 − , 잡음은 + |
| FP 둘째 항 | $\frac{g^2}2$ ( $g$ 가 아니라 제곱의 반), 첫 항은 − |
| Gaussian KL | $\frac12$ 이 **전체**에 곱해짐, $-d$ 를 잊지 말 것 |
| VAE 손실의 $\frac1{\tau^2}$ | 재구성항에만 |
| Jensen 방향 | $\log$ 는 오목: $\log\mathbb E\ge\mathbb E\log$ |
| KL 방향 | MLE: $KL(P_{data}\Vert P_\theta)$ / VAE: $KL(q_\phi(z\mid x)\Vert p(z))$ |
| linear attention의 $\phi$ | 판서 "ELU(x)"지만 식은 $\mathrm{ELU}+1$ |
| LN 이름 | CNN의 LN(이미지 전체)과 Transformer의 LN(토큰 하나)은 축이 다름 |
| $\phi$ | 11/4 feature map, 11/11 encoder 파라미터 |
| unsupervised 목적식 | $\sum\log p_\theta(x)$ (슬라이드는 $\log$ 빠짐) |
