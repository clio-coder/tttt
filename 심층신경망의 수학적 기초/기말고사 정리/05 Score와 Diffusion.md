# 05 Score와 Diffusion — DSM · SSM · VE/VP · ε-parametrization · Tweedie · DDPM

> **수업** [11.25](../수업정리/11.25%20수업정리.md) · [11.30](../수업정리/11.30%20수업정리.md) · [12.02](../수업정리/12.02%20수업정리.md) · 시험 공부 시작점: [00 기말고사 가이드](00%20기말고사%20가이드.md)
> 표시: 🔴 판서 증명 (백지에서 쓸 수 있어야 함) · 🧮 계산 예제 · 📋 교수님 언급 · ⚠️ 주의 · (보충) 수업에 없던 설명
> 📋 (12/2 녹음) diffusion은 **큰 줄기**를 묻는다: score를 어떻게 배웠고, matching을 어떻게 했고, 어떤 방법들이 있었고, 왜 $\log p(x_t\mid x_0)$ 를 쓰는지. 이 장이 그 줄기다.

## 한눈에

- reverse SDE에 필요한 것은 score뿐 → **score N.N.** $s_\theta(x,t)\approx\nabla\log p_t(x)$
- 원래 손실은 $p_t$ 를 몰라 계산 불가 → (A1) **DSM**: conditional score로 (상수 차이) / (A2) **SSM**: 부분적분 + Hutchinson + JVP
- forward가 가우시안이라 conditional score $=-\varepsilon/\sigma_t$ (아는 값). VE $dX=\sigma dW$ / VP $dX=-\beta Xdt+\sigma dW$
- **ε-parametrization** $\varepsilon_\theta=-\sigma_ts_\theta$ → 손실 $\frac{\lambda}{\sigma_t^2}\lVert\varepsilon_\theta-\varepsilon\rVert^2$ (넣은 잡음 맞히기)
- **Tweedie** $\mathbb E[X\mid Y]=\frac1\gamma(Y+\sigma^2\nabla\log p_Y)$ → **DDPM**의 reverse model. 학습하는 것은 결국 $\varepsilon_\theta$

기호: $p_t$ = $X_t$ 의 주변 밀도 · $p_{t\mid0}(x\mid x_0)$ = transition (conditional) density · $p_{0\mid t}$ = posterior · $\sigma$ = SDE 잡음 상수, $\sigma_t$ = $X_t\mid X_0$ 의 표준편차 · DDPM의 $\beta_t$ 는 OU의 $\beta$ 와 다르다.

---

## 5.1 Score N.N.의 손실 (11/25)

$$\mathcal L(\theta)=\int_0^T\lambda(t)\thinspace\mathbb E_{X_t\sim p_t}\Big[\big\lVert s_\theta(X_t,t)-\nabla_{x_t}\log p_t(X_t)\big\rVert^2\Big]dt,\qquad\lambda(t)\gt0:\ \text{weight factor}$$

**문제**: $p_t$ 를 모른다 (데이터 분포 $p_0$ 에 의존). 그래서 $\theta$ 와 무관한 상수만 다른, 계산할 수 있는 손실로 바꾼다.

| | 손실 (+ $C$ ) | 방법 |
| --- | --- | --- |
| (A1) DSM | $\int\lambda\thinspace\mathbb E_{X_0}\mathbb E_{X_t\mid X_0}\lVert s_\theta(X_t,t)-\nabla\log p_{t\mid0}(X_t\mid X_0)\rVert^2dt$ | 아는 conditional score로 |
| (A2) SSM | $\int\lambda\thinspace\mathbb E_{X_t}\big[\lVert s_\theta\rVert^2+2\thinspace\mathbb E_v\frac d{dh}v^\top s_\theta(X_t+hv,t)\vert_ {h=0}\big]dt$ | 부분적분 |

## 5.2 🔴 (A1) DSM의 증명 (11/25)

**정리** $\mathcal L(\theta)=\int_0^T\lambda\thinspace\mathbb E_{X_0}\mathbb E_{X_t\mid X_0}\big[\lVert s_\theta(X_t,t)-\nabla\log p_{t\mid0}(X_t\mid X_0)\rVert^2\big]dt+C$

**핵심 아이디어** 모르는 score $u_t=\nabla\log p_t(X_t)$ 는 아는 conditional score $\tilde u_t=\nabla\log p_{t\mid0}(X_t\mid X_0)$ 의 **조건부 기댓값**이다. 제곱을 전개하면 $u_t$ 는 내적(일차)으로만 나오므로 바꿔 넣을 수 있다.

**1단계: $u_t=\mathbb E[\tilde u_t\mid X_t]$** — (i) $\nabla\log p=\nabla p/p$ (ii) $p_t=\int p_{t\mid0}(x_t\mid x_0)p_0(x_0)dx_0$ (iii) $\nabla p_{t\mid0}=p_{t\mid0}\nabla\log p_{t\mid0}$ (iv) Bayes $p_{0\mid t}=\frac{p_{t\mid0}p_0}{p_t}$ :

$$\nabla\log p_t(x_t)=\frac1{p_t}\int\nabla_{x_t}p_{t\mid0}\thinspace p_0\thinspace dx_0=\int\nabla\log p_{t\mid0}(x_t\mid x_0)\frac{p_{t\mid0}p_0}{p_t}dx_0=\int\nabla\log p_{t\mid0}\thinspace p_{0\mid t}(x_0\mid x_t)dx_0=\mathbb E\big[\tilde u_t\mid X_t=x_t\big]$$

**2단계: 전개** $\mathcal L=\int\lambda\thinspace\mathbb E_{X_t}\big[\lVert s_t\rVert^2-2\langle s_t,u_t\rangle\big]dt+C_1$ ( $C_1=\int\lambda\mathbb E\lVert u_t\rVert^2$ ). 1단계를 넣는다.

**3단계** $s_t=s_\theta(X_t,t)$ 는 $X_t$ 만의 함수라 $X_t$ 가 주어지면 상수 → $\langle s_t,\mathbb E[\tilde u_t\mid X_t]\rangle=\mathbb E[\langle s_t,\tilde u_t\rangle\mid X_t]$ .

**4단계** tower property $\mathbb E_{X_t}[\mathbb E[h\mid X_t]]=\mathbb E_{X_0,X_t}[h]$ , 그리고 $\theta$ 와 무관한 $\lVert\tilde u_t\rVert^2$ 을 더하고 빼서 완전제곱:

$$\mathcal L=\int\lambda\thinspace\mathbb E_{X_0,X_t}\big[\lVert s_t\rVert^2-2\langle s_t,\tilde u_t\rangle+\lVert\tilde u_t\rVert^2\big]dt+C_2=\int\lambda\thinspace\mathbb E_{X_0}\mathbb E_{X_t\mid X_0}\lVert s_t-\tilde u_t\rVert^2dt+C_2\qquad\blacksquare$$

- 마지막 순서( $X_0$ 먼저, 잡음 다음)는 **데이터를 뽑고 잡음을 더하는** 순서라 실제로 샘플링할 수 있다. 두 손실은 상수만 달라 **최소점이 같다**.
- ⚠️ $\lVert s-u\rVert^2$ 안에서 $u$ 를 바로 $\tilde u$ 로 바꿀 수 없다 (제곱은 비선형). 전개 후 일차항에서만.
- 🧮 Quiz 3: $X_0=-2$ ( $\frac14$ ), $+2$ ( $\frac34$ ), $X_t=\frac12X_0+\varepsilon$ , $x_t=0$ . conditional score $\frac{x_0}2-x_t$ → $-1$ , $+1$ . likelihood가 같아 posterior = prior → MSE 최소 $s=\frac14(-1)+\frac34(1)=\frac12$ = 주변 밀도의 score (정리를 직접 확인).

## 5.3 🔴 conditional score와 VE / VP (11/25, 11/30)

forward가 $X_t\mid X_0\sim N(\gamma_tX_0,\sigma_t^2I)$ 꼴이면 $\varepsilon\sim N(0,I)$ (독립)로 $X_t\overset{D}{=}\gamma_tX_0+\sigma_t\varepsilon$ — SDE를 돌리지 않고 **잡음 한 번**으로 $X_t$ 를 만든다.

$$\log p_{t\mid0}(X_t\mid X_0)=-\frac1{2\sigma_t^2}\lVert X_t-\gamma_tX_0\rVert^2+C\quad\Longrightarrow\quad\nabla_{x_t}\log p_{t\mid0}=-\frac{X_t-\gamma_tX_0}{\sigma_t^2}=-\frac{\varepsilon}{\sigma_t}$$

| | SDE | $\gamma_t$ | $\sigma_t^2$ | $t\to\infty$ |
| --- | --- | --- | --- | --- |
| **VE** (variance exploding) | $dX=\sigma dW$ | 1 | $t\sigma^2$ | 분산 폭발 |
| **VP** (variance preserving) | $dX=-\beta Xdt+\sigma dW$ | $e^{-\beta t}$ | $\frac{\sigma^2}{2\beta}(1-e^{-2\beta t})$ | $\frac{\sigma^2}{2\beta}$ |

- 🔴 VE = OU의 $\beta\to0$ : $\frac{\sigma^2(1-e^{-2\beta t})}{2\beta}$ 는 0/0 → L'Hospital ( $\beta$ 로 미분) $\frac{\sigma^2\cdot2t}{2}=t\sigma^2$ .
- **왜 $\log p(x_t\mid x_0)$ 를 쓰나 (📋 큰 줄기)**: forward SDE를 우리가 정했고 drift가 선형이라 조건부가 가우시안 → 닫힌 꼴. 학습 때 $X_0$ 와 $\varepsilon$ 을 직접 뽑으니 값을 안다.
- 🧮 $\beta=1$ , $\sigma=\sqrt2$ , $t=\ln2$ , $x_0=2$ , $x=1.5$ : $\gamma_tx_0=1$ , $\sigma_t^2=0.75$ → $-\frac{0.5}{0.75}=-\frac23$ .
- 11/25: $\lambda(t)=\sigma_t^2$ 로 잡는다 → $\sigma_t^2\lVert s_\theta+\varepsilon/\sigma_t\rVert^2=\lVert\sigma_ts_\theta+\varepsilon\rVert^2$ . (보충) 목표 $\varepsilon/\sigma_t$ 의 크기 $d/\sigma_t^2$ 가 $t\to0$ 에서 폭발하는 것을 상쇄해 모든 $t$ 의 목표 크기가 같아진다.

## 5.4 🔴 (A2) Sliced score matching의 증명 (11/30)

**가정** $\mathbb E_v[vv^\top]=I$ (예: $v\sim N(0,I)$ ), $p_t\to0$ ( $\lvert x\rvert\to\infty$ , 경계항 0).

**① Hutchinson's trace estimator**

$$\mathbb E_v[v^\top Av]=\mathbb E[\mathrm{Tr}(v^\top Av)]=\mathbb E[\mathrm{Tr}(Avv^\top)]=\mathrm{Tr}\big(A\thinspace\mathbb E[vv^\top]\big)=\mathrm{Tr}(A)$$

(스칼라 = 자기 trace, 순환성 $\mathrm{Tr}(BCD)=\mathrm{Tr}(DBC)$ , trace와 기댓값의 선형성.) 🧮 행 $(1,2)$ , $(0,3)$ 인 $A$ : 평균 4, 분산 Gaussian 24 / Rademacher( $\pm1$ ) 4.

**② 제곱 전개** $\mathcal L=\int\lambda\thinspace\mathbb E_{X_t}\big[\lVert s_\theta\rVert^2-2\langle s_\theta,\nabla\log p_t\rangle\big]dt+C$ — 모르는 score는 교차항에만.

**③ 부분적분 (Gauss–Green)** $p\nabla\log p=\nabla p$ 로

$$-\mathbb E_{X_t}\langle s_\theta,\nabla\log p_t\rangle=-\int\langle s_\theta,\nabla p_t\rangle dx=\int(\nabla\cdot s_\theta)\thinspace p_t\thinspace dx=\mathbb E_{X_t}[\nabla\cdot s_\theta]$$

성분마다 $\int s_i\partial_ip=-\int(\partial_is_i)p$ (경계항 0). → $\mathcal L=\int\lambda\thinspace\mathbb E[\lVert s_\theta\rVert^2+2\nabla\cdot s_\theta]dt+C$ : **score가 사라졌다**.

**④** $\nabla\cdot s=\mathrm{Tr}(D_xs)$ ( $D_xs\in\mathbb R^{d\times d}$ Jacobian)에 ①: $\mathbb E[\mathrm{Tr}(D_xs_\theta)]=\mathbb E_{X_t}\mathbb E_v[v^\top D_xs_\theta\thinspace v]$ . $D_xs\thinspace v$ = **JVP** (Jacobian vector product, autodiff).

**⑤ JVP를 방향 미분으로** chain rule $\frac d{dh}s(x+hv)=D_xs(x+hv)v$ . $g(h)=v^\top s(x+hv,t)$ 로 두면 $g'(0)=v^\top D_xs(x,t)v$ :

$$\mathcal L(\theta)=\int_0^T\lambda(t)\thinspace\mathbb E_{X_t}\Big[\lVert s_\theta(X_t,t)\rVert^2+2\thinspace\mathbb E_v\Big[\frac d{dh}v^\top s_\theta(X_t+hv,t)\Big\vert_ {h=0}\Big]\Big]dt+C\qquad\blacksquare$$

- (보충) 왜 "sliced": $\mathrm{Tr}(D_xs)$ 를 직접 구하면 역전파 $d$ 번, 방향 $v$ 하나면 한 번.
- 🧮 검산: $X\sim N(0,1)$ , $s_a=-ax$ → 원래 손실 $(1-a)^2$ , SSM $a^2-2a$ , 차이 1 (상수), 최소 $a=1$ .

## 5.5 🔴 ε-parametrization과 학습 (11/30)

**scaled score network** $\varepsilon_\theta(X_t,t):=-\sigma_ts_\theta(X_t,t)$ . DSM의 괄호 안:

$$s_\theta-\nabla\log p_{t\mid0}=-\frac{\varepsilon_\theta}{\sigma_t}+\frac{\varepsilon}{\sigma_t}=-\frac{\varepsilon_\theta-\varepsilon}{\sigma_t}\quad\Longrightarrow\quad\mathcal L=\int_0^T\frac{\lambda(t)}{\sigma_t^2}\mathbb E_{X_0,\varepsilon}\big\lVert\varepsilon_\theta(\gamma_tX_0+\sigma_t\varepsilon,t)-\varepsilon\big\rVert^2dt$$

$\int_0^Tf(t)dt=T\thinspace\mathbb E_{t\sim\mathrm{unif}[0,T]}[f(t)]$ 이므로

$$\mathcal L(\theta)=T\thinspace\mathbb E_{t\sim\mathrm{unif}[0,T],\ X_0\sim p_0,\ \varepsilon\sim N(0,I)}\Big[\frac{\lambda(t)}{\sigma_t^2}\lVert\varepsilon_\theta(\gamma_tX_0+\sigma_t\varepsilon,t)-\varepsilon\rVert^2\Big]$$

```
Implementation
while (loss is not small enough)
    X_0 ~ p_data,  t ~ unif[0, T],  ε ~ N(0, I)
    X_t = γ_t X_0 + σ_t ε
    optimization on (λ(t)/σ_t²) ∇_θ ‖ε_θ(X_t, t) − ε‖²
```

- 뜻: **넣은 잡음 $\varepsilon$ 을 맞히는 network**. 📋 녹음: "score보다 훨씬 간단한 것을 배워 학습이 잘 된다. 안 쓰면 망하는 경우가 많다." $\lambda=\sigma_t^2$ 이면 가중치 1.
- **생성 (12/2)**: $s_\theta=-\varepsilon_\theta/\sigma_t$ 를 reverse SDE에 넣으면 (OU)

$$\bar X_{k-1}=\bar X_k-\Delta t\Big(\frac{\sigma^2}{\sigma_t}\varepsilon_\theta(\bar X_k,k\Delta t)-\beta\bar X_k\Big)+\sigma\sqrt{\Delta t}Z_k,\qquad\bar X_T\sim N(0,\sigma_T^2I)$$

- **ODE counter-part**: $d\bar X=\big(f-\frac{g^2}2s_\theta\big)dt$ → OU: $\big(\frac{\sigma^2}{2\sigma_t}\varepsilon_\theta-\beta\bar X\big)dt$ (~ DDIM, flow matching). 밀도가 같은 이유: $-\nabla\cdot\big((f-\frac{g^2}2\nabla\log p)p\big)=-\nabla\cdot(fp)+\frac{g^2}2\Delta p$ = FP. 무작위성은 출발점에만.
- 🧮 $\beta=1$ , $\sigma=\sqrt2$ , $\Delta t=0.1$ , $t=1$ ( $\sigma_t\approx0.930$ ), $\bar X_k=1.5$ , $\varepsilon_\theta=0.4$ , $Z=0.5$ → SDE $\approx1.788$ , ODE $\approx1.607$ .

## 5.6 🔴 Tweedie formula (12/2) — "DDPM에서 가장 essential"

**정리** $Y=\gamma X+\sigma Z$ , $X\sim p_X$ , $Z\sim N(0,I)$ 독립 ( $\gamma$ : 숫자, $\sigma$ : 아는 값)이면

$$\mathbb E[X\mid Y]=\frac1\gamma\Big(Y+\sigma^2\nabla_Y\log p_Y(Y)\Big),\qquad\mathrm{Var}[X\mid Y]=\frac{\sigma^2}{\gamma^2}\Big(I+\sigma^2\nabla_Y^2\log p_Y(Y)\Big)$$

뜻: 잡음 섞인 $Y$ 에서 clean $X$ 로 "역으로" 가는 평균·분산을 **score가 준다**.

**증명** ( $\gamma=1$ ; $\varphi_\sigma$ = $N(0,\sigma^2I)$ 밀도 $\frac1{(2\pi\sigma^2)^{d/2}}e^{-\lVert u\rVert^2/2\sigma^2}$ )
1. $Y\mid X=x\sim N(x,\sigma^2I)$ 라 $p_{Y\mid X}(y\mid x)=\varphi_\sigma(y-x)$ , 주변화 $p_Y(y)=\int p_X(x)\varphi_\sigma(y-x)dx$ .
2. $y$ 로 미분 (적분 안으로), $\nabla_y\varphi_\sigma(y-x)=-\frac{y-x}{\sigma^2}\varphi_\sigma(y-x)$ :

$$\nabla_yp_Y(y)=-\frac1{\sigma^2}\Big(y\underbrace{\int p_X\varphi_\sigma\thinspace dx}_ {①}-\underbrace{\int x\thinspace p_X(x)\varphi_\sigma(y-x)dx}_ {②}\Big)$$

3. ① $=p_Y(y)$ . ②: $p_X(x)\varphi_\sigma(y-x)=p_{X,Y}(x,y)=p_Y(y)p_{X\mid Y}(x\mid y)$ (Bayes) → ② $=p_Y(y)\mathbb E[X\mid Y=y]$ .
4. $p_Y$ 로 나누면 $\nabla_y\log p_Y=\frac1{\sigma^2}(\mathbb E[X\mid Y=y]-y)$ , 즉 $\sigma^2\nabla\log p_Y(Y)+Y=\mathbb E[X\mid Y]$ ∎ (일반 $\gamma$ : $\gamma X$ 에 적용 후 $\gamma$ 로 나눔.)

<details><summary>★ D.I.Y. 분산 (풀이)</summary>

$m(y)=\mathbb E[X\mid Y=y]=N(y)/p_Y(y)$ , $N=\int x\thinspace p_X\varphi_\sigma dx$ . 같은 계산으로 $\nabla N=\frac{p_Y}{\sigma^2}(\mathbb E[XX^\top\mid y]-my^\top)$ , $(\nabla p_Y)^\top=\frac{p_Y}{\sigma^2}(m-y)^\top$ . 몫의 미분: $D_ym=\frac1{\sigma^2}(\mathbb E[XX^\top\mid y]-mm^\top)=\frac1{\sigma^2}\mathrm{Var}[X\mid Y]$ . 한편 $m=y+\sigma^2\nabla\log p_Y$ 를 미분하면 $D_ym=I+\sigma^2\nabla^2\log p_Y$ . 같게 놓는다 ∎

</details>

- 🧮 $X\sim N(1,4)$ , $\gamma=0.5$ , $\sigma^2=1$ , $y=2$ : $p_Y=N(0.5,2)$ , score $-0.75$ , 2계 $-0.5$ → $\mathbb E=2(2-0.75)=2.5$ , $\mathrm{Var}=4(1-0.5)=2$ .
- **작은 $\sigma$ 에서** $p_{X\mid Y}(x\mid y)\approx N\big(\frac1\gamma(y+\sigma^2\nabla\log p_Y(y)),\frac{\sigma^2}{\gamma^2}I\big)$ (증명은 "Later", 하지 않음). ⚠️ 판서는 $\nabla$ 가 빠졌고 정규화 상수를 $(2\pi\sigma)^{d/2}$ 로 썼다.
- (보충) MSE를 최소로 하는 denoiser는 $D^\ast(y)=\mathbb E[X\mid Y=y]$ → $\nabla\log p_Y=\frac{\gamma D^\ast-y}{\sigma^2}$ : **잡음을 잘 지우는 network = score**.

## 5.7 🔴 DDPM (12/2) — denoising diffusion probabilistic models

**forward** (이산 Markov chain, $\beta_t\in(0,1)$ 은 우리가 정함):

$$X_0\sim p_{data},\qquad X_t=\sqrt{1-\beta_t}\thinspace X_{t-1}+\sqrt{\beta_t}\thinspace Z_t,\qquad\alpha_t=1-\beta_t,\quad\bar\alpha_t=\prod_{s=1}^t\alpha_s$$

**🔴 $X_t\mid X_0$ 의 닫힌 꼴**
1. $X_t=\sqrt{\alpha_t}X_{t-1}+\sqrt{1-\alpha_t}Z_t$ 에 $X_{t-1}=\sqrt{\alpha_{t-1}}X_{t-2}+\sqrt{1-\alpha_{t-1}}Z_{t-1}$ 대입:

$$X_t=\sqrt{\alpha_t\alpha_{t-1}}X_{t-2}+\sqrt{\alpha_t(1-\alpha_{t-1})}Z_{t-1}+\sqrt{1-\alpha_t}Z_t$$

2. 독립 가우시안의 합은 **분산이 더해진다**: $\alpha_t(1-\alpha_{t-1})+(1-\alpha_t)=1-\alpha_t\alpha_{t-1}$ → $X_t=\sqrt{\alpha_t\alpha_{t-1}}X_{t-2}+\sqrt{1-\alpha_t\alpha_{t-1}}\bar Z$ .
3. 계속하면 (귀납법)

$$X_t=\sqrt{\bar\alpha_t}X_0+\sqrt{1-\bar\alpha_t}\thinspace\varepsilon\qquad\Longleftrightarrow\qquad q(x_t\mid x_0)=N\big(\sqrt{\bar\alpha_t}x_0,(1-\bar\alpha_t)I\big)$$

- VP와 같은 꼴 ( $\gamma_t=\sqrt{\bar\alpha_t}$ , $\sigma_t^2=1-\bar\alpha_t$ ). 🧮 $\beta=(0.1,0.2,0.5)$ → $\bar\alpha=(0.9,0.72,0.36)$ , $X_3\mid X_0\sim N(0.6X_0,0.64I)$ . 실제는 $\beta_t$ : $10^{-4}\to0.02$ , $T\approx1000$ → $\bar\alpha_T\approx4\times10^{-5}$ (거의 $N(0,I)$ ), 계산이 많지만 그림이 정확.

**🔴 reverse model = Tweedie** — 작은 $\beta_t$ 에서

$$p(x_{t-1}\mid x_t)\approx N\big(\mu(x_t,t),\beta_tI\big),\qquad\mu(x_t,t)=\frac1{\sqrt{1-\beta_t}}\Big(x_t+\beta_t\nabla\log p_t(x_t)\Big)$$

(pf) forward 한 스텝에 Tweedie: $X\to X_{t-1}$ , $Y\to X_t$ , $\gamma=\sqrt{1-\beta_t}$ , $\sigma^2=\beta_t$ ( $Z_t$ 는 $X_{t-1}$ 과 독립), $p_Y=p_t$ ∎. 분산은 정확히 $\frac{\beta_t}{1-\beta_t}\approx\beta_t$ . 📋 "이게 DDPM의 가장 큰 핵심".

**학습** score를 NN으로: $\mu_\theta=\frac1{\sqrt{1-\beta_t}}(x_t+\beta_ts_\theta)$ , $\mathcal L=\sum_{t=1}^T\lambda_t\mathbb E\lVert\mu-\mu_\theta\rVert^2$ . $\mu_\theta$ 를 배우는 것 = $s_\theta$ = (ε-param) **$\varepsilon_\theta$ 를 배우는 것**, score matching은 DSM:

```
Implementation
while (not converge)
    X_0 ~ p_data,  t ~ Uniform{1, …, T},  ε ~ N(0, I)
    X_t = √ᾱ_t X_0 + √(1 − ᾱ_t) ε
    λ̃_t ∇_θ ‖ε_θ − ε‖²  → optimization
```

- (보충) $s_\theta=-\varepsilon_\theta/\sqrt{1-\bar\alpha_t}$ 를 넣으면 $\mu_\theta=\frac1{\sqrt{\alpha_t}}\big(x_t-\frac{\beta_t}{\sqrt{1-\bar\alpha_t}}\varepsilon_\theta\big)$ (DDPM 논문의 꼴), $\lVert\tilde\mu-\mu_\theta\rVert^2=\frac{\beta_t^2}{\alpha_t(1-\bar\alpha_t)}\lVert\varepsilon_\theta-\varepsilon\rVert^2$ → 이 계수가 $\tilde\lambda_t$ 에 들어간다.

## 5.8 한눈에: 11/23–12/2의 생성 모델

| 단계 | 식 | 배우나? |
| --- | --- | --- |
| forward | VP $X_t=\gamma_tX_0+\sigma_t\varepsilon$ / DDPM $\sqrt{\bar\alpha_t}X_0+\sqrt{1-\bar\alpha_t}\varepsilon$ | 아니오 (정해져 있음) |
| 학습 | DSM + ε-param: $\lVert\varepsilon_\theta(X_t,t)-\varepsilon\rVert^2$ | $\varepsilon_\theta$ |
| 생성 | reverse SDE (또는 ODE) / DDPM reverse $N(\mu_\theta,\beta_tI)$ 를 $T\to0$ | 배운 $\varepsilon_\theta$ 사용 |

---

## 자주 틀리는 것

- ⚠️ score는 **주변** 밀도 $p_t$ 의 것(모름), DSM 목표는 **조건부** $p_{t\mid0}$ 의 것(앎). 바꿔 쓰려면 "상수 차이"를 증명해야 한다.
- ⚠️ conditional score의 부호: $-\frac{X_t-\gamma_tX_0}{\sigma_t^2}=-\frac\varepsilon{\sigma_t}$ ( $+$ 가 아니다).
- ⚠️ $\varepsilon_\theta=-\sigma_ts_\theta$ (마이너스와 $\sigma_t$ ). reverse 식에서 $-\sigma^2s_\theta=+\frac{\sigma^2}{\sigma_t}\varepsilon_\theta$ .
- ⚠️ SSM 부분적분에서 부호가 바뀐다: $-\mathbb E\langle s,\nabla\log p\rangle=+\mathbb E[\nabla\cdot s]$ .
- ⚠️ Tweedie 분산은 $\frac{\sigma^2}{\gamma^2}$ , DDPM에서 $\frac{\beta_t}{1-\beta_t}\approx\beta_t$ .
- ⚠️ DDPM의 $\beta_t$ (스텝 잡음 분산)와 OU의 $\beta$ (drift)는 다르다. DDPM의 $t$ 는 정수.
- ⚠️ 독립 가우시안의 합은 **분산**이 더해진다 (표준편차가 아니라).
- ⚠️ ODE counter-part의 계수는 $\frac{g^2}2$ (SDE는 $g^2$ ).

## 셀프 체크

<details><summary>Q1. DSM 증명의 1단계 결론과 거기 쓴 네 가지는?</summary>∇log p<sub>t</sub>(x<sub>t</sub>) = E[∇log p<sub>t|0</sub>(x<sub>t</sub>|X₀) | X<sub>t</sub> = x<sub>t</sub>]. (i) ∇log p = ∇p/p (ii) 주변화 (iii) ∇p<sub>t|0</sub> = p<sub>t|0</sub>∇log p<sub>t|0</sub> (iv) Bayes</details>
<details><summary>Q2. SSM에서 score를 없앤 단계와 trace를 계산하는 법은?</summary>교차항을 부분적분해 2E[∇·s<sub>θ</sub>]로. ∇·s = Tr(D<sub>x</sub>s) = E<sub>v</sub>[vᵀD<sub>x</sub>s v] (Hutchinson), vᵀD<sub>x</sub>s v = d/dh vᵀs(x+hv)|<sub>h=0</sub> (JVP)</details>
<details><summary>Q3. VE와 VP의 X<sub>t</sub>|X₀는?</summary>VE N(X₀, tσ²I), VP N(e<sup>−βt</sup>X₀, σ²/(2β)(1−e<sup>−2βt</sup>)I)</details>
<details><summary>Q4. ε-parametrization 후 손실과 학습 한 스텝은?</summary>(λ/σ<sub>t</sub>²)‖ε<sub>θ</sub>(γ<sub>t</sub>X₀ + σ<sub>t</sub>ε, t) − ε‖². X₀, t, ε를 뽑아 X<sub>t</sub>를 만들고 기울기 한 스텝</details>
<details><summary>Q5. Tweedie 증명의 ①, ②는?</summary>① = p<sub>Y</sub>(y), ② = p<sub>Y</sub>(y)E[X|Y=y] (Bayes)</details>
<details><summary>Q6. DDPM reverse model에 Tweedie를 쓸 때 대응은?</summary>X → X<sub>t−1</sub>, Y → X<sub>t</sub>, γ = √(1−β<sub>t</sub>), σ² = β<sub>t</sub> → 평균 (x<sub>t</sub> + β<sub>t</sub>∇log p<sub>t</sub>)/√(1−β<sub>t</sub>)</details>
