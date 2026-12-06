# 02 RNN과 Attention — RNN · LSTM · Transformer · ViT · Swin

> **수업** [10.28](../수업정리/10.28%20수업정리.md) · [11.02](../수업정리/11.02%20수업정리.md) · [11.04](../수업정리/11.04%20수업정리.md) · [11.09 1 - Swin Transformer](../수업정리/11.09%20수업정리%201%20-%20Swin%20Transformer.md) · 시험 공부 시작점: [00 기말고사 가이드](00%20기말고사%20가이드.md)
> 표시: 🔴 판서 증명 (백지에서 쓸 수 있어야 함) · 🧮 계산 예제 · 📋 교수님 언급 · ⚠️ 주의 · (보충) 수업에 없던 설명

## 한눈에

- RNN은 같은 $W$ 를 반복 → 기울기 = Jacobian 곱 $\prod(1-h_t^2)W$ → exploding (clipping) / vanishing (LSTM의 $\mathrm{diag}(f_t)$ )
- attention = softmax로 가중평균. $\mathrm{Var}[q^\top k]=d_k$ 라서 $\sqrt{d_k}$ 로 나눈다
- self-attention은 permutation equivariant → positional encoding, decoder는 masking
- linear attention: sim을 $\phi(q)^\top\phi(k)$ 로 → 곱하는 순서를 바꿔 $O(N)$
- LN은 토큰(샘플) 하나로 정규화 → train/test 구분 없음. ViT = 패치 + Transformer, Swin = window 안에서만 attention

---

## 2.1 RNN · BPTT · LSTM (10/28) 🔴🧮

$$h_t=\tanh(Wh_{t-1}+Ux_t+b),\qquad Y_t=Vh_t+c\qquad(\text{모든 시점이 같은 }W,U,V\text{ 공유})$$

**🔴 2-step BPTT** $L=\frac12\sum_{t=1}^2(Y_t-Z_t)^2$ , $r_t=Y_t-Z_t$ , $\frac{\partial h_t}{\partial(\text{pre})}=1-h_t^2$ :

$$\frac{\partial L}{\partial V}=r_1h_1+r_2h_2,\qquad\frac{\partial L}{\partial c}=r_1+r_2$$

$$\frac{\partial L}{\partial U}=r_1V(1-h_1^2)x_1+r_2V(1-h_2^2)\big[x_2+W(1-h_1^2)x_1\big]$$

- $W$ , $b$ 도 같은 구조: $L_2$ 는 $h_2$ 에 **직접**, 그리고 $\frac{\partial h_2}{\partial h_1}=(1-h_2^2)W$ 를 거쳐 $h_1$ 쪽으로도 의존. ( $W$ 는 $x_t$ 자리에 $h_{t-1}$ , $b$ 는 1.)
- 🧮 $h_0=0$ , $W=0.5$ , $U=1$ , $V=2$ , $b=c=0$ , $x=(1,0.5)$ , $Z=(1,1)$ : $h_1=0.7616$ , $h_2=0.7068$ → $\partial L/\partial V\approx0.691$ , $c$ : 0.937, $W$ : 0.315, $U$ : 0.733, $b$ : 0.940.

**exploding / vanishing** $\frac{\partial h_T}{\partial h_1}=\prod_{t=2}^T(1-h_t^2)W$ — Jacobian의 긴 곱. 크기가 대부분 $\gt1$ 이면 폭발, $\lt1$ 이면 소멸 (스칼라면 $\le\lvert W\rvert^{T-1}$ ).
- **gradient clipping** $g\leftarrow\min\big(1,\frac v{\lVert g\rVert}\big)g$ : 방향은 그대로, 크기만 $v$ 이하. 🧮 $v=1$ , $(3,4)\to(0.6,0.8)$ . ⚠️ 슬라이드의 $\max$ 는 $\min$ .

**LSTM** 게이트 $i$ (input), $f$ (forget), $o$ (output) $=\sigma(\cdots)$ , $g=\tanh(\cdots)$ :

$$C_t=f_t\odot C_{t-1}+i_t\odot g_t,\qquad h_t=o_t\odot\tanh(C_t),\qquad\frac{\partial C_t}{\partial C_{t-1}}=\mathrm{diag}(f_t)$$

- RNN은 매 스텝 $W$ 를 곱하지만 LSTM cell 경로는 **forget gate 값만** 곱한다. $f_t\approx1$ 이면 "uninterrupted gradient flow" → vanishing 완화. 🧮 $0.5^{10}\approx0.001$ vs $0.95^{10}\approx0.60$ .

## 2.2 Attention · Transformer (11/2) 🔴

**scaled dot-product attention** 입력 $X\in\mathbb R^{n\times d}$ (행 = 토큰), $Q=XW_q$ , $K=XW_k$ , $V=XW_v$ :

$$\mathrm{Attention}(Q,K,V)=\mathrm{softmax}\Big(\frac{QK^\top}{\sqrt{d_k}}\Big)V\qquad(\text{softmax는 행마다, 출력 }i\text{ = }V_j\text{ 의 가중평균})$$

**🔴 왜 $\sqrt{d_k}$ 로 나누나** $q,k$ 성분이 i.i.d. $N(0,1)$ 이면 $z=q^\top k=\sum_mq_mk_m$ 에서 $\mathbb E[q_mk_m]=0$ , $\mathrm{Var}(q_mk_m)=\mathbb E[q_m^2]\mathbb E[k_m^2]=1$ , 항끼리 독립 → $\mathrm{Var}(z)=d_k$ . 차원이 크면 로짓이 커져 softmax가 한 곳에 몰리고 (거의 one-hot) 기울기가 사라진다 → $\sqrt{d_k}$ 로 나눠 분산 1. 🧮 $d_k=64$ → 표준편차 8.

- **cross-attention**: query는 한 시퀀스, key·value는 다른 시퀀스 (번역의 decoder → encoder). **self-attention**: 셋 다 같은 $X$ .
- **permutation**: self-attention은 $\mathrm{SA}(PX)=P\thinspace\mathrm{SA}(X)$ (equivariant), single-query attention은 invariant → 순서 정보가 없다 ("man bites dog" = "dog bites man") → **positional encoding** $p(t)=(\sin\omega_1t,\cos\omega_1t,\dots)$ 를 더한다. 🧮 $\omega=(1,0.01)$ : $p(0)=(0,1,0,1)$ , $p(1)\approx(0.841,0.540,0.01,1)$ .
- **masking**: decoder self-attention은 미래 토큰을 못 보게 $j\gt i$ 성분을 $-\infty$ (softmax 후 0).
- **multi-head**: 여러 $(W_q,W_k,W_v)$ 로 병렬 attention 후 이어 붙여 선형 변환.
- inductive bias: 모델이 가정하는 구조 (CNN의 지역성·이동, RNN의 순차성). Transformer는 약하다 → 데이터가 많이 필요.

## 2.3 Linear attention · LN · ViT · Swin (11/4, 11/9) 🔴🧮

**🔴 linear attention** softmax attention의 출력 $i$ 는 $\frac{\sum_j\mathrm{sim}(q_i,k_j)v_j}{\sum_j\mathrm{sim}(q_i,k_j)}$ , $\mathrm{sim}=\exp(q^\top k/\sqrt d)$ . sim을 kernel $\phi(q)^\top\phi(k)$ 로 바꾸면 $\phi(q_i)$ 를 합 밖으로 뺄 수 있다:

$$\text{out}_ i=\frac{\phi(q_i)^\top\sum_j\phi(k_j)v_j^\top}{\phi(q_i)^\top\sum_j\phi(k_j)}=\frac{\phi(q_i)^\top S}{\phi(q_i)^\top z}$$

- $S$ , $z$ 를 **한 번** 계산해 모든 $i$ 에 재사용 → $O(N^2d)$ 가 $O(Nd^2)$ ( $N$ 에 선형). 결합법칙 $(QK^\top)V=Q(K^\top V)$ 와 같은 아이디어. softmax는 성분별 비선형이라 이 순서 바꾸기가 안 된다. 🧮 $N=4096$ , $d=64$ → 64배.

**🔴 BN vs LN** — 어느 축으로 평균·분산을 내나 (분산은 $\frac1m$ 모분산).

| 방식 | 묶는 것 | 🧮 이미지1 = [[1,3],[5,7]], 이미지2 = [[9,11],[13,15]] (행 = 채널) |
| --- | --- | --- |
| BN | 채널 하나의 batch 전체 | 채널 1 = {1,3,9,11}: 평균 6, 분산 17 → 1은 −1.21 |
| LN (CNN) | 이미지 한 장의 모든 채널·위치 | 이미지 1 = {1,3,5,7}: 평균 4, 분산 5 → 1은 −1.34 |
| LN (Transformer) | 토큰 하나의 특징 | 토큰 (1,5): 평균 3, 분산 4 → (−1, 1) |

- LN은 샘플 하나로 계산 → train/test 구분이 필요 없다 (BN은 running mean·var를 저장해 test에 씀).

**ViT** 이미지를 겹치지 않는 패치로 → linear projection + positional encoding + [class] 토큰 → Transformer encoder (블록마다 **LN이 앞**, residual이 뒤, MLP 2층 + **GELU** $=x\Phi(x)$ ) → class 토큰으로 분류. 🧮 224×224×3, 패치 16 → 토큰 196 (+1), 패치 벡터 768. CNN보다 inductive bias가 약해 큰 데이터에서 강하다.

**Swin** 행렬곱 비용 $O(mnk)$ 로 세면 $hw$ 개 토큰, 채널 $C$ , window $M\times M$ :

$$\Omega(\mathrm{MSA})=4hwC^2+2(hw)^2C,\qquad\Omega(\text{W-MSA})=4hwC^2+2M^2hwC$$

- $4hwC^2$ = $Q,K,V$ 와 출력 projection. W-MSA는 window 하나 $2M^4C$ × window $hw/M^2$ 개. shifted window로 window 사이 정보를 섞는다. 🧮 $56\times56$ , $M=7$ → window 64개, attention 부분 64배 감소.

---

## 자주 틀리는 것

- ⚠️ BPTT에서 $L_2$ 는 $h_2$ 를 통해 직접, 그리고 $h_1$ 을 통해서도 $W,U,b$ 에 의존한다 — 경로 두 개.
- ⚠️ clipping은 $\min(1,v/\lVert g\rVert)$ (슬라이드의 $\max$ 는 오기). 방향 유지, exploding에만.
- ⚠️ LN(CNN)은 이미지 한 장 전체, LN(Transformer)은 토큰 하나. 분산은 모분산 ( $\frac1m$ ).
- ⚠️ self-attention은 equivariant ( $\mathrm{SA}(PX)=P\mathrm{SA}(X)$ ), single-query는 invariant.
- ⚠️ Swin의 $4hwC^2$ 는 두 방식에 공통, 차이는 $(hw)^2$ vs $M^2hw$ 항.

## 셀프 체크

<details><summary>Q1. 2-step BPTT에서 ∂L/∂U의 두 번째 항은?</summary>r₂V(1−h₂²)[x₂ + W(1−h₁²)x₁]</details>
<details><summary>Q2. LSTM이 vanishing을 줄이는 이유는?</summary>∂C<sub>t</sub>/∂C<sub>t−1</sub> = diag(f<sub>t</sub>) — W를 반복해 곱하지 않고 forget gate만 곱한다</details>
<details><summary>Q3. Var[qᵀk] = d<sub>k</sub>의 증명 핵심은?</summary>E[q<sub>m</sub>k<sub>m</sub>] = 0, Var(q<sub>m</sub>k<sub>m</sub>) = 1, 항끼리 독립이라 분산이 더해진다</details>
<details><summary>Q4. linear attention이 O(N)이 되는 이유는?</summary>φ(q<sub>i</sub>)를 합 밖으로 빼서 S = Σφ(k<sub>j</sub>)v<sub>j</sub>ᵀ, z = Σφ(k<sub>j</sub>)를 한 번만 계산</details>
<details><summary>Q5. 토큰 (1, 5)의 LN 출력은?</summary>평균 3, 분산 4 → (−1, 1)</details>
