# 03 생성 모델과 VAE — MLE ⇔ KL · ELBO · Gaussian KL · Reparameterization

> **수업** [11.09 2 - 생성 모델 입문](../수업정리/11.09%20수업정리%202%20-%20생성%20모델%20입문.md) · [11.11](../수업정리/11.11%20수업정리.md) · [11.16-11.18](../수업정리/11.16-11.18%20수업정리.md) · 시험 공부 시작점: [00 기말고사 가이드](00%20기말고사%20가이드.md)
> 표시: 🔴 판서 증명 (백지에서 쓸 수 있어야 함) · 🧮 계산 예제 · 📋 교수님 언급 · ⚠️ 주의 · (보충) 수업에 없던 설명

## 한눈에

- MLE = cross entropy 최소화 = $D_{KL}(p_{data}\Vert p_\theta)$ 최소화 (엔트로피는 상수)
- VAE: encoder $q_\phi(z\mid x)$ , decoder $p_\theta(x\mid z)$ , prior $N(0,I)$ . $\log p_\theta(x)\ge$ ELBO (Jensen)
- ELBO = 재구성 $\mathbb E_q\log p_\theta(x\mid z)$ − KL( $q\Vert p$ ). Gaussian decoder면 재구성 = $\frac1{2\tau^2}$ 제곱오차
- Gaussian KL $=\frac12(\mathrm{tr}\Sigma+\lVert\mu\rVert^2-d-\log\det\Sigma)$
- reparameterization $z=\mu+\sigma\odot\varepsilon$ 로 encoder까지 역전파

---

## 3.1 생성 모델과 MLE ⇔ KL (11/9) 🔴

생성 모델: $p_{model}\approx p_{data}$ 를 배우고 샘플링. explicit (밀도를 씀: autoregressive, VAE) vs implicit (샘플만: GAN).

**🔴 MLE ⇔ KL 최소화**

$$\arg\max_\theta\prod_i p_\theta(x_i)=\arg\max_\theta\frac1n\sum_i\log p_\theta(x_i)\xrightarrow{n\to\infty}\arg\max_\theta\mathbb E_{p_{data}}[\log p_\theta]=\arg\min_\theta H(p_{data},p_\theta)$$

$$H(p_{data},p_\theta)=D_{KL}(p_{data}\Vert p_\theta)+H(p_{data})\quad\Longrightarrow\quad\arg\min_\theta D_{KL}(p_{data}\Vert p_\theta)\qquad(H(p_{data})\text{ 는 }\theta\text{ 와 무관})$$

- 대수의 법칙으로 표본평균 → 기댓값. 🧮 $p_{data}=N(2,4)$ , $p_\theta=N(\theta,1)$ : $\mathbb E[-\log p_\theta]=\frac12\log2\pi+\frac12(4+(\theta-2)^2)$ , 최소 $\theta=2$ .

## 3.2 Latent variable model · Autoencoder · VAE (11/11) 🔴

- latent variable model: $z\sim p(z)$ , $x\sim p_\theta(x\mid z)$ , $p_\theta(x)=\int p_\theta(x\mid z)p(z)dz$ — 적분을 계산할 수 없다.
- autoencoder: encoder $x\to z$ , decoder $z\to\hat x$ , 재구성 손실. 문제: $z$ 공간이 흩어져 어디서 $z$ 를 뽑을지 모름 → **encoder 출력이 prior $p(z)=N(0,I)$ 를 따르도록 제약** (KL) = VAE.
- VAE: encoder $q_\phi(z\mid x)=N(\mu_\phi(x),\Sigma_\phi(x))$ , decoder $p_\theta(x\mid z)=N(f_\theta(z),\tau^2I)$ .

**🔴 ELBO**

$$\log p_\theta(x)=\log\int p_\theta(x\mid z)p(z)dz=\log\mathbb E_{q_\phi(z\mid x)}\Big[\frac{p_\theta(x\mid z)p(z)}{q_\phi(z\mid x)}\Big]\ \ge\ \mathbb E_{q_\phi}\Big[\log\frac{p_\theta(x\mid z)p(z)}{q_\phi(z\mid x)}\Big]$$

$$=\underbrace{\mathbb E_{q_\phi(z\mid x)}[\log p_\theta(x\mid z)]}_ {\text{reconstruction}}-\underbrace{D_{KL}\big(q_\phi(\cdot\mid x)\Vert p\big)}_ {\text{prior로 제약}}=:\mathrm{ELBO}$$

- 부등호: $\log$ 는 오목 → Jensen $\log\mathbb E\ge\mathbb E\log$ . (보충) 차이는 $D_{KL}(q_\phi(\cdot\mid x)\Vert p_\theta(\cdot\mid x))\ge0$ .
- 학습: $\max_{\theta,\phi}\sum_i\mathrm{ELBO}(x_i)$ . KL 항은 $\theta$ 와 무관 (encoder만). ⚠️ 표기 $q_\phi(\cdot\mid x)$ 의 점 = $z$ 자리 (KL은 분포끼리).
- **Gaussian decoder** $-\log p_\theta(x\mid z)=\frac1{2\tau^2}\lVert x-f_\theta(z)\rVert^2+\frac D2\log(2\pi\tau^2)$ → 재구성 = 제곱오차. $\tau^2$ 이 작을수록 재구성을 중시. ⚠️ $\frac1{2\tau^2}$ 은 재구성항에만.
- 두 항의 줄다리기: 재구성은 $x$ 마다 $z$ 를 뚜렷이 (σ 작게), KL은 모두 $N(0,I)$ 로 모음.

## 3.3 🔴 Gaussian KL 닫힌 꼴 (11/16)

**정리** $q=N(\mu,\Sigma)$ , $p=N(0,I)$ , $d$ 차원이면

$$D_{KL}(q\Vert p)=\frac12\big(\mathrm{tr}\Sigma+\lVert\mu\rVert^2-d-\log\det\Sigma\big)$$

**증명** 로그밀도 차:

$$\log q(z)-\log p(z)=-\frac12\log\det\Sigma-\frac12(z-\mu)^\top\Sigma^{-1}(z-\mu)+\frac12z^\top z$$

$q$ 로 평균. $u^\top Au=\mathrm{tr}(Auu^\top)$ 와 $\mathbb E_q[(z-\mu)(z-\mu)^\top]=\Sigma$ 로 $\mathbb E_q[(z-\mu)^\top\Sigma^{-1}(z-\mu)]=\mathrm{tr}(\Sigma^{-1}\Sigma)=d$ . $\mathbb E_q[z^\top z]=\mathrm{tr}\Sigma+\lVert\mu\rVert^2$ . 대입하면 결론 ∎

- 대각 $\Sigma=\mathrm{diag}(\sigma_k^2)$ : $\frac12\sum_k(\sigma_k^2+\mu_k^2-1-\log\sigma_k^2)$ . 1차원 $N(\mu,1)$ → $\mu^2/2$ .
- 🧮 $\mu=(1,0)$ , $\Sigma=\mathrm{diag}(1,4)$ → $\frac12(5+1-2-\log4)\approx1.307$ / $\mu=(1,-1)$ , $\sigma^2=(0.5,2)$ → 1.25.
- prior가 $N(0,\lambda^2I)$ 여도 $KL(N(\mu,\Sigma)\Vert N(0,\lambda^2I))=KL(N(\mu/\lambda,\Sigma/\lambda^2)\Vert N(0,I))$ 라 스케일은 network가 흡수 (기출 2022 #5).

## 3.4 🔴 Reparameterization trick (11/11, 11/16)

$z\sim q_\phi$ 를 그냥 뽑으면 $\frac{\partial R}{\partial\phi}=\frac{\partial R}{\partial z}\frac{\partial z}{\partial\phi}$ 의 $\frac{\partial z}{\partial\phi}$ 가 없다 (샘플링은 미분 경로가 없음). 무작위성을 밖으로 뺀다:

$$z=\mu_\phi(x)+\sigma_\phi(x)\odot\varepsilon,\quad\varepsilon\sim N(0,I)\qquad\Longrightarrow\qquad\frac{\partial z}{\partial\mu}=I,\quad\frac{\partial z}{\partial\sigma}=\mathrm{diag}(\varepsilon)$$

- 분포는 그대로 ( $\mathbb Ez=\mu$ , $\mathrm{Var}z=\sigma^2$ ). 학습 손실 (기댓값 없이, 표본 하나):

$$\ell=\frac1{2\tau^2}\lVert x-f_\theta(\mu_\phi+\sigma_\phi\odot\varepsilon)\rVert^2+\frac12\sum_k(\sigma_k^2+\mu_k^2-1-\log\sigma_k^2)$$

- 🧮 $\mu=1$ , $\sigma=2$ , $\varepsilon=0.5$ , $R=\frac12(z-3)^2$ → $z=2$ , $\partial R/\partial\mu=-1$ , $\partial R/\partial\sigma=-0.5$ .
- 🧮 Quiz 3: $q=N(3,1)$ , $R=0.5$ → $L=0.5+4.5=5$ / $q=N(1,1)$ , $R=1.5$ → $L=2$ . 표본 $f=1,4$ , $x=2$ : $\hat R=\frac12(\frac12+2)=\frac54$ , $\hat L=\frac54+\frac12=\frac74$ ( $\tau=1$ , 버린 상수 $\frac12\log2\pi$ ).
- Bernoulli decoder (데이터가 0/1)면 재구성항이 binary cross entropy $-\sum_j[x_j\log f_j+(1-x_j)\log(1-f_j)]$ (기출 2022 #4).

---

## 자주 틀리는 것

- ⚠️ ELBO는 **최대화**, 손실은 −ELBO. "reconstruction loss"는 재구성항의 음수.
- ⚠️ $\frac1{2\tau^2}$ 은 재구성항에만 붙는다. KL은 $\theta$ 와 무관 (encoder만 학습).
- ⚠️ KL 방향은 $D_{KL}(q_\phi(\cdot\mid x)\Vert p)$ , 점(·)은 $z$ 자리.
- ⚠️ Quiz 3의 "버린 상수"는 $\frac12\log(2\pi)$ ( $\tau=1$ , 1차원).
- ⚠️ Jensen 방향: $\log$ 는 오목 → $\log\mathbb E\ge\mathbb E\log$ .

## 셀프 체크

<details><summary>Q1. ELBO 유도의 네 줄은?</summary>주변화 → q로 곱하고 나눠 기댓값 → Jensen → 로그를 나눠 재구성 − KL</details>
<details><summary>Q2. N(μ, 1)과 N(0, 1)의 KL은?</summary>μ²/2</details>
<details><summary>Q3. Gaussian KL 증명에서 E[(z−μ)ᵀΣ⁻¹(z−μ)] = d인 이유는?</summary>uᵀAu = tr(Auuᵀ)이고 E[(z−μ)(z−μ)ᵀ] = Σ라 tr(Σ⁻¹Σ) = tr(I) = d</details>
<details><summary>Q4. reparameterization이 필요한 이유는?</summary>z를 샘플링하면 ∂z/∂φ가 없어 encoder로 역전파가 안 된다. z = μ + σε로 무작위성을 ε으로 뺀다</details>
<details><summary>Q5. Quiz 3: q = N(3,1), R = 0.5 vs q = N(1,1), R = 1.5의 손실은?</summary>5 vs 2 → 두 번째 모델</details>
