# 04 SDE — ODE·flow · Brownian motion · Fokker–Planck · OU process · reverse SDE

> **수업** [11.16-11.18](../수업정리/11.16-11.18%20수업정리.md) §3–7 · [11.23](../수업정리/11.23%20수업정리.md) · [11.25](../수업정리/11.25%20수업정리.md) §1–2 · 시험 공부 시작점: [00 기말고사 가이드](00%20기말고사%20가이드.md)
> 표시: 🔴 판서 증명 (백지에서 쓸 수 있어야 함) · 🧮 계산 예제 · 📋 교수님 언급 · ⚠️ 주의 · (보충) 수업에 없던 설명

## 한눈에

- ODE $\frac d{dt}X_t=u_t(X_t)$ 의 해를 이어 붙인 것이 flow $\psi_t$ . flow model은 $X_0\sim p_{init}$ 을 ODE로 $p_{data}$ 까지 보낸다
- ODE에 Brownian motion 증분을 더하면 SDE $dX_t=f\thinspace dt+g\thinspace dW_t$ , 시뮬레이션은 Euler–Maruyama ( $\sqrt{\Delta t}$ !)
- 표본 하나는 SDE, 밀도는 **Fokker–Planck** $\partial_tp=-\partial_x(fp)+\frac{g^2}2\partial_x^2p$
- **OU** $dX=-\beta Xdt+\sigma dW$ : $X_t\mid X_0\sim N\big(e^{-\beta t}X_0,\frac{\sigma^2}{2\beta}(1-e^{-2\beta t})\big)$ , $t\to\infty$ 이면 $N(0,\frac{\sigma^2}{2\beta})$ — 데이터를 잡음으로 만든다
- **reverse SDE** $d\bar X=(f-g^2\nabla\log p_t)dt+gd\bar W$ — score만 있으면 잡음에서 데이터로

⚠️ **시간 방향**: 11/16–18은 $t=0$ 이 단순한 분포, $t=1$ 이 데이터. 11/23부터는 $t=0$ 이 데이터, $t=T$ 가 잡음. ⚠️ 11/16–18의 OU 상수는 $\theta$ , 11/23부터 $\beta$ .

---

## 4.1 ODE · flow · flow model (11/16–18)

- **trajectory** $X:[0,1]\to\mathbb R^d$ , **vector field** $u:\mathbb R^d\times[0,1]\to\mathbb R^d$ , ODE $\frac d{dt}X_t=u_t(X_t)$ , $X_0=x_0$ .
- **flow** $\psi_t(x_0)$ = $x_0$ 에서 출발한 해의 시각 $t$ 값: $\psi_0(x_0)=x_0$ , $\frac d{dt}\psi_t(x_0)=u_t(\psi_t(x_0))$ . $u$ 가 연속 미분 가능하고 도함수가 유계면 해가 유일하게 존재 (Picard–Lindelöf).
- 예: $u_t(x)=-\theta x$ → $\psi_t(x_0)=e^{-\theta t}x_0$ (확인: $\psi_0=x_0$ , $\frac d{dt}\psi_t=-\theta\psi_t=u_t(\psi_t)$ ).
- **Euler** $X_{t+h}=X_t+hu_t(X_t)$ / **Heun**: 예측 $X'=X_t+hu_t(X_t)$ 후 $X_{t+h}=X_t+\frac h2\big(u_t(X_t)+u_{t+h}(X')\big)$ . 🧮 $u=-x$ , $X_0=1$ , $h=0.5$ → Euler 0.5, Heun 0.625 (참값 $e^{-0.5}=0.607$ ).
- **flow model**: $X_0\sim p_{init}$ (예: $N(0,I)$ ), $\frac d{dt}X_t=u_t^\theta(X_t)$ ( $u^\theta$ = NN), 목표 $X_1=\psi_1^\theta(X_0)\sim p_{data}$ . 밀도를 직접 쓰면 정규화 상수 때문에 어려우니 **점을 옮기는 방향을 배운다** (→ flow matching). 무작위성은 출발점에만 있다.

## 4.2 Brownian motion과 SDE (11/16–18) 🔴

**Brownian motion** $W_t$ : $W_0=0$ , 경로가 연속, $W_t-W_s\sim N(0,(t-s)I)$ ( $s\lt t$ ), 겹치지 않는 구간의 증분은 독립. 시뮬레이션 $W_{t+h}=W_t+\sqrt h\thinspace\varepsilon$ — 분산이 $h$ 라서 $\sqrt h$ .

**🔴 ODE → SDE**
1. ODE를 미분 없이: $\frac1h(X_{t+h}-X_t)=u_t(X_t)+R_t(h)$ , $R_t(h)\to0$ .
2. 무작위 항을 더한다: $X_{t+h}=X_t+hu_t(X_t)+\sigma_t(W_{t+h}-W_t)+hR_t(h)$ ( $\sigma_t\ge0$ : diffusion coefficient).
3. $h\to0$ 의 기호로 $dX_t=u_t(X_t)dt+\sigma_tdW_t$ . ( $\frac d{dt}$ 로 못 쓰는 이유: $\Delta W/h\sim1/\sqrt h\to\infty$ , B.M.은 미분 불가.)

- $\sigma_t=0$ 이면 ODE → flow model은 diffusion model의 특수한 경우. 해의 존재·유일: $u$ 의 도함수가 유계, $\sigma$ 연속 (Oksendal).
- **Euler–Maruyama** $X_{t+h}=X_t+hu_t(X_t)+\sqrt h\thinspace\sigma_t\varepsilon_t$ . 🧮 OU $\theta=\sigma=1$ , $h=0.1$ , $X=2$ , $\varepsilon=0.5$ → $2-0.2+0.158=1.958$ .
- **적분 꼴** $X_t=X_0+\int_0^tf(X_s,s)ds+\int_0^tg(X_s,s)dW_s$ . **Ito integral** $\int_0^tg\thinspace dW=\lim\sum g(X_{t_k},t_k)(W_{t_{k+1}}-W_{t_k})$ — 구간의 **왼쪽 끝**에서 본다 → 각 항이 그 뒤 잡음과 독립 → **기댓값 0**. (오른쪽 끝을 쓰면 결과가 달라진다: $\int_0^1W\thinspace dW$ 의 평균 0 vs 1.)
- SDE의 해는 확률분포다: $X_t\sim p_t$ → $p_t$ 가 따르는 식이 Fokker–Planck.

## 4.3 🔴 Fokker–Planck equation (11/23)

**정리** $dX_t=f(X_t,t)dt+g(t)dW_t$ ( $g$ 는 $x$ 와 무관), $X_t\sim p_t$ 이면

$$\partial_tp_t(x)=-\partial_x\big(f(x,t)\thinspace p_t(x)\big)+\frac{g^2(t)}2\partial_x^2p_t(x)\qquad\Big(\text{다차원}:\ -\nabla\cdot(fp_t)+\frac{g^2}2\Delta p_t\Big)$$

**핵심 아이디어** test function $\varphi\in C_c^\infty$ 의 기댓값 변화를 두 가지로 쓰고 비교한다.

**증명**
1. Euler–Maruyama 한 스텝 $X_{t+h}=X_t+hf+g\sqrt hZ$ , $Z\sim N(0,1)$ 독립. Taylor 2차:

$$\varphi(X_{t+h})=\varphi(X_t)+\varphi'(X_t)\big(hf+g\sqrt hZ\big)+\frac12\varphi''(X_t)\big(hf+g\sqrt hZ\big)^2+o(h)$$

2. 기댓값: $\mathbb E[Z]=0$ , $\mathbb E[Z^2]=1$ , $(\cdots)^2=g^2hZ^2+O(h^{3/2})$ . $h$ 로 나누고 $h\to0$ :

$$\partial_t\mathbb E[\varphi(X_t)]=\mathbb E\Big[\varphi'(X_t)f(X_t,t)+\frac12\varphi''(X_t)g^2(t)\Big]$$

   ⚠️ 2차 항이 남는 이유: 잡음이 $h$ 가 아니라 $\sqrt h$ 크기라 $(\Delta X)^2\approx g^2h$ .
3. 좌변 $=\int\varphi\thinspace\partial_tp_t\thinspace dx$ . 우변을 부분적분 (경계항은 $\varphi$ 가 compact support라 0): $\int\varphi'fp=-\int\varphi\thinspace\partial_x(fp)$ , $\int\varphi''p=\int\varphi\thinspace\partial_x^2p$ .
4. $\int\varphi\big(\partial_tp+\partial_x(fp)-\frac{g^2}2\partial_x^2p\big)dx=0$ 이 **모든** $\varphi$ 에 대해 성립 → 괄호 $=0$ ∎

- 뜻: 첫 항 = drift에 실려 **이동**, 둘째 항 = 잡음으로 **퍼짐**. ⚠️ $g$ 가 $x$ 에 의존하면 둘째 항은 $\frac12\partial_x^2(g^2p)$ .

## 4.4 🔴 OU process (11/23)

$$dX_t=-\beta X_tdt+\sigma dW_t\qquad(\beta\gt0:\ 0\text{ 쪽으로 미는 drift},\ \sigma:\text{ 잡음})$$

**정리** $X_t\mid X_0\sim N\Big(e^{-\beta t}X_0,\ \sigma_t^2\Big)$ , $\sigma_t^2=\frac{\sigma^2}{2\beta}\big(1-e^{-2\beta t}\big)$

**증명**
1. **Ito formula**로 $Y_t=e^{\beta t}X_t$ : $dY_t=\beta e^{\beta t}X_tdt+e^{\beta t}dX_t=\sigma e^{\beta t}dW_t$ ( $x$ 에 대해 선형이라 2차 항 없음). 적분하면

$$X_t=e^{-\beta t}X_0+\sigma\int_0^te^{-\beta(t-s)}dW_s$$

2. **평균**: Ito 적분의 기댓값은 0 → $\mathbb E[X_t\mid X_0]=e^{-\beta t}X_0$ .
3. **분산**: **Ito isometry** $\mathbb E\big[(\int_0^tH_sdW_s)^2\big]=\int_0^t\mathbb E[H_s^2]ds$ 로

$$\mathrm{Var}(X_t\mid X_0)=\sigma^2e^{-2\beta t}\int_0^te^{2\beta s}ds=\sigma^2e^{-2\beta t}\frac{e^{2\beta t}-1}{2\beta}=\frac{\sigma^2}{2\beta}\big(1-e^{-2\beta t}\big)$$

4. 결정론적 함수를 $dW$ 로 적분한 것은 가우시안 → 정규분포 ∎

- $t\to\infty$ : $N(0,\frac{\sigma^2}{2\beta})$ — **데이터를 잊고 순수 잡음**. ⚠️ $N(0,\sigma^2)$ 가 아니다 ( $\beta=\frac12$ 일 때만 같다).
- 🧮 $\beta=1$ , $\sigma=\sqrt2$ , $t=\ln2$ , $X_0=2$ → $e^{-\beta t}=\frac12$ , $\sigma_t^2=1-\frac14=0.75$ → $N(1,0.75)$ .
- **★ 정상 밀도가 FP를 만족** (check by yourself): $p\propto e^{-\beta x^2/\sigma^2}$ 이면 $p'=-\frac{2\beta}{\sigma^2}xp$ , 즉 $\frac{\sigma^2}2p'=-\beta xp=fp$ . FP 우변 $=\partial_x\big(\beta xp+\frac{\sigma^2}2p'\big)=\partial_x(0)=0=\partial_tp$ ✓.

## 4.5 🔴 Reverse SDE (11/23, 11/25)

**문제** forward $dX=fdt+gdW$ 를 거꾸로 돌리고 싶다. 부호만 바꾼 $X_{k-1}=X_k-\Delta tf-g\sqrt{\Delta t}Z_k$ 는 **do not work** — 잡음이 또 더해져 퍼지기만 한다.

**정리 (Anderson)** forward에 대응하는 reverse SDE ( $t$ : $T\to0$ )

$$d\bar X_t=\Big(f(\bar X_t,t)-g^2(t)\underbrace{\nabla_x\log p_t(\bar X_t)}_ {\text{score function}}\Big)dt+g(t)\thinspace d\bar W_t,\qquad\bar X_T\sim p_T$$

- **앞으로 흐르게 쓰기** $Y_t:=\bar X_{T-t}$ : $s=T-t$ , $ds=-dt$ 라 **drift만 부호가 바뀐다**

$$dY_t=-\big[f(Y_t,T-t)-g^2\nabla\log p_{T-t}(Y_t)\big]dt+g(T-t)\thinspace dW_t,\qquad Y_0\sim p_T$$

  잡음은 $\bar W_s:=W_T-W_{T-s}$ 로 두면 증분이 $W_t-W_{t-h}\sim N(0,h)$ 라 $d\bar W_{T-t}\overset{D}{=}dW_t$ (부호도 $dW\overset{D}{=}-dW$ ).
- (보충) 왜 맞나: $Y$ 의 FP에 $q=p_{T-t}$ 를 넣으면 score 항이 $-g^2\Delta p$ 를 만들어 잡음의 $+\frac{g^2}2\Delta p$ 를 이기고, 합 $-\frac{g^2}2\Delta p$ 가 forward FP를 정확히 거꾸로 돌린다. score는 **밀도가 높은 쪽**을 가리켜 퍼진 점들을 모은다.
- (보충) 직관: 한 스텝 Bayes $p(x_t\mid x_{t+h})\propto p(x_{t+h}\mid x_t)p_t(x_t)$ 에서 $\log p_t$ 를 1차 근사하면 평균 $x_{t+h}-h(f-g^2\nabla\log p_t)$ , 분산 $g^2h$ 가 나온다.

**샘플 생성 (11/25)** forward로 $X_T\sim p_T$ → $T$ 가 크면 OU에서 $p_T\approx N(0,\sigma_T^2I)$ , $\sigma_T^2=\frac{\sigma^2}{2\beta}(1-e^{-2\beta T})$ → 이것을 뽑아 reverse를 이산화:

```
X̄_{k_f} ~ N(0, σ_T² I),   k_f = ⌊T/Δt⌋
for k = k_f, …, 1:
    X̄_{k−1} = X̄_k − Δt( −β X̄_k − σ² ∇log p_{kΔt}(X̄_k) ) + σ √Δt Z_k,   Z_k ~ N(0, I)
→ X̄_0 ≈ p_0 (데이터)
```

- 🧮 $\beta=1$ , $\sigma=\sqrt2$ , $\Delta t=0.1$ , $\bar X_k=1.5$ , score $-0.6$ , $Z=0.5$ → $1.5-0.1(-1.5+1.2)+\sqrt{0.2}(0.5)\approx1.754$ .
- **남은 질문: score $\nabla\log p_t$ 를 어떻게 아나?** → NN으로 배운다 ([05장](05%20Score와%20Diffusion.md)).

---

## 자주 틀리는 것

- ⚠️ Euler–Maruyama의 잡음은 $\sqrt{\Delta t}$ (분산이 $\Delta t$ ). $\Delta t$ 로 쓰면 틀린다.
- ⚠️ FP의 1/2은 Taylor 2차 항의 $\frac12$ , $g^2$ 은 $(\sqrt hgZ)^2$ 의 기댓값에서.
- ⚠️ OU 극한 분산은 $\frac{\sigma^2}{2\beta}$ . 11/16–18 필기의 $N(0,\sigma^2)$ 는 오기.
- ⚠️ OU 분산 유도의 도구는 **Ito isometry** (평균은 Ito 적분 기댓값 0). 적분 $\int_0^te^{2\beta s}ds=\frac{e^{2\beta t}-1}{2\beta}$ .
- ⚠️ reverse SDE의 score는 **주변 밀도** $p_t$ 의 것. $Y_t$ 로 바꾸면 drift만 부호가 바뀐다.
- ⚠️ reverse 샘플링은 $k$ 를 **줄이며** 간다: $X_{k-1}=X_k-\Delta t(\text{drift})+\cdots$ .

## 셀프 체크

<details><summary>Q1. Brownian motion의 정의 네 가지는?</summary>W₀ = 0, 연속, W<sub>t</sub> − W<sub>s</sub> ∼ N(0, (t−s)I), 겹치지 않는 증분은 독립</details>
<details><summary>Q2. FP 유도에서 2차 항이 살아남는 이유는?</summary>잡음 크기가 √h라서 (ΔX)² ≈ g²hZ²가 h 차수로 남는다</details>
<details><summary>Q3. OU의 해를 적분 꼴로 쓰면? 분산의 도구는?</summary>X<sub>t</sub> = e<sup>−βt</sup>X₀ + σ∫₀ᵗ e<sup>−β(t−s)</sup>dW<sub>s</sub>. Ito isometry</details>
<details><summary>Q4. 부호만 바꾼 reverse가 안 되는 이유와 reverse SDE는?</summary>잡음이 계속 더해져 퍼진다. dX̄ = (f − g²∇log p<sub>t</sub>)dt + g dW̄</details>
<details><summary>Q5. OU 생성 알고리즘의 시작 분포는?</summary>N(0, σ<sub>T</sub>²I), σ<sub>T</sub>² = σ²/(2β)(1 − e<sup>−2βT</sup>) (T가 크면 e<sup>−βT</sup>X₀ ≈ 0)</details>
