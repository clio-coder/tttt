# 심층신경망의 수학적 기초 — 수업정리 목차

→ **중간고사 공부는 [중간고사 정리](../중간고사%20정리/00%20중간고사%20가이드.md)** — 이 폴더의 날짜별 노트를 주제별 7장으로 다시 묶은 읽기 쉬운 버전이다. 여기 날짜별 노트에는 판서 쪽수, 판독, 슬라이드 오류 목록 같은 원본 정보가 있다.

→ **기말고사 공부는 [00 기말고사 가이드](../기말고사%20정리/00%20기말고사%20가이드.md)에서 시작한다** — 출제 예상 순위, 공부 순서, 큰 줄기 스크립트, 체크리스트, 공식 한 장 + 주제별 5장 (이론 / RNN·Attention / VAE / SDE / Score·Diffusion).

→ **기말 연습문제는 [기말고사 대비문제](../문제풀이/기말고사%20대비문제.md)** — Quiz 3·기출(2022·2024 final) 분석 + 9문제 100점, [풀이](../문제풀이/기말고사%20대비문제%20풀이.md). 📋 12/2 녹음: 6문제 정도, 최소 2문제는 필기 위주, diffusion은 큰 줄기.

→ **11/30 퀴즈(Quiz 3, 끝남) 공부는 [Quiz 11.30 총정리](../퀴즈%20정리/Quiz%2011.30%20총정리.md)** — 11/4–11/25 수업 7번. 답안은 `퀴즈 정리/Quiz3_Answer_Key.pdf`.

→ **Quiz 2 (11/04, 끝남) 공부는 [Quiz 2 총정리](../퀴즈%20정리/Quiz%202%20총정리.md)** — 10/14·10/21·10/26·10/28·11/2 다섯 수업, 출제 예상 순위·공식 한 장·증명 체크리스트·예상 문제 10개.

→ **[00 학습노트](00%20학습노트.md)** — 전체를 한 흐름으로 잇는 노트 (큰 그림, 단계별 흐름, 연결 고리, 증명 체크리스트, 수치 예제, 기호표). 시험 공부는 여기서 시작한다.

→ **문제풀이** — [Problem Set 1 풀이](../문제풀이/Problem%20Set%201%20풀이.md) (문제별 근거 수업·풀이 레시피·채점 포인트) · [연습문제 1](../문제풀이/연습문제%201.md) (PS1 스타일 10문제) · [연습문제 1 풀이](../문제풀이/연습문제%201%20풀이.md) · [연습문제 2](../문제풀이/연습문제%202.md) (최적화·BN·CNN 10문제) · [연습문제 2 풀이](../문제풀이/연습문제%202%20풀이.md) · [중간고사 대비문제](../문제풀이/중간고사%20대비문제.md) (기출 유형 반영 8문제, 100점) · [중간고사 대비문제 풀이](../문제풀이/중간고사%20대비문제%20풀이.md) · [기말고사 대비문제](../문제풀이/기말고사%20대비문제.md) (Quiz 3·기출 반영 9문제 100점 + 10/14–10/28 추가 2문제) · [기말고사 대비문제 풀이](../문제풀이/기말고사%20대비문제%20풀이.md)

각 회차 파일 맨 위에 **수업 범위(PDF 쪽수)**와 **짚은 포인트(시험 가능성 순)**가 있다. 녹음이 없어서 중요도는 필기 밀도로 정했다 (12/2만 녹음이 있다).
범례: 📋 교수님 시험 언급 · 📝 Problem Set 출제 · 🔴 노트 페이지 증명 · 🟠 슬라이드 위 유도·박스 · 🟡 밑줄·동그라미 · ⚪ 필기 없음 · ★ D.I.Y. / 다음 시간으로 넘어감

| 날짜 | 파일 | PDF 범위 | 주제 | 🔴 증명·유도 |
| --- | --- | --- | --- | --- |
| 9/2(수) | [09.02 수업정리](09.02%20수업정리.md) | `Week1_Wed` p1–21 | 선형회귀, 정규방정식, GD, 확률 기초 | 정규방정식, 벡터 미분 공식, 베이즈 공식 해석 |
| 9/7(월) | [09.07 수업정리](09.07%20수업정리.md) | `Week2_Mon` p1–38 | MLE, 베이즈 모델, MAP, 엔트로피, KL | 베르누이 MLE, MAP = loss + reg, Beta 사후분포, KL ≥ 0, 수치 예제 3개 |
| 9/9(수) | [09.09 수업정리](09.09%20수업정리.md) | `Week2_Wed` p1–35 | 상호정보량, cross entropy, MLE = LSE, 정규화, ridge, kernel ridge | kernel ridge (두 방법), 수치 예제 |
| 9/14(월) | [09.14 수업정리](09.14%20수업정리.md) | `Week3_Mon_수업후` p1–40 | 로지스틱 회귀, softmax, 선형 SVM | 로지스틱 볼록성, 점–초평면 거리, 마진 → QP, penalty, softmax 예제 |
| 9/16(수) | [09.16 수업정리](09.16%20수업정리.md) | `Week3_Wed` p1–48 | 신경망 기초 (**녹화강의**, 필기 없음) | – |
| 9/21(월) | [09.21 수업정리](09.21%20수업정리.md) | `Week4_Mon_1_note` p1–41, `Week4_Mon_2_note` p1–27 | MLP, 역전파, SGD·mini-batch, 활성화 함수, 초기화 | Xavier 유도 |
| 9/23(수) | [09.23 수업정리](09.23%20수업정리.md) | `Week4_Wed1_note` p1–25, `Week4_Wed2_note` p1–10 | He 초기화, LR, Batch Norm, Descent Lemma | ★ He (D.I.Y. 2개), ★ Descent Lemma (D.I.Y. 1개, ③은 9/28), covariate shift·ICS |
| 9/28(월) | [09.28 수업정리 1 - 최적화](09.28%20수업정리%201%20-%20최적화.md) | `Week5_Mon1_note` p1–17, `Week5_Mon2_note` p1–16 | Descent Lemma 마무리, SGD 수렴, momentum·Nesterov, AdaGrad·RMSProp·Adam | ★ Descent Lemma ③ (D.I.Y. 1개), SGD lemma와 수렴 ( $1/\sqrt T$ ), 조건수 예제, momentum 풀어 쓰기, Nesterov 예제, AdaGrad 예제 |
| 9/28(월) | [09.28 수업정리 2 - CNN 기초](09.28%20수업정리%202%20-%20CNN%20기초.md) | `week5_Mon3` p1–71 | 합성곱 층, 출력 크기, pooling, equivariance (**필기 없음**) | – (계산 예제: 출력 크기, 파라미터 수, 합성곱 손계산) |
| 9/30(수) | – | `0930 수업용 코드` 폴더 | 코드 실습 (**시험 안 나옴**, 노트 없음) | – |
| 10/7(수) | [10.07 수업정리](10.07%20수업정리.md) | `week6_Wed` p1–55 | AlexNet, ZFNet·VGG, GoogLeNet(inception), ResNet, saliency map (**필기 없음**) | – (계산 예제: AlexNet 크기, inception 파라미터) |
| 10/14(수) | [10.14 수업정리](10.14%20수업정리.md) | 필기본 p1–3 + `심수기 1014 강의 요약` (AI 요약) | 오차 분해 (approximation / estimation), 일반화와 PAC, 차원의 저주, hinge loss (📋 손실 설계 기말 출제 예정) | 🔴 estimation error ≤ 2 sup + ε<sub>opt</sub>, Chebyshev, Lipschitz 상계, hinge 반례 |
| 10/21(수) | [10.21 수업정리](10.21%20수업정리.md) | `Week8_Wed` p1–9 (판서 노트만) | Universal Approximation Theorem (Cybenko), Barron class | 🔴 Lemma 4 (Hahn–Banach + Riesz), 🔴 Lemma 5·UAT (귀류법), Barron 정리 진술 |
| 10/26(월) | [10.26 수업정리](10.26%20수업정리.md) | `week9_Mon` p1–9 (판서 노트만) | Barron 정리의 증명 (Maurey 보조정리), Rademacher complexity | 🔴 Maurey (확률적 방법), Barron 증명 흐름, 일반화 상계 |
| 10/28(수) | [10.28 수업정리](10.28%20수업정리.md) | `week9_Wed_note` p1–27, `week9_Wed2_note` p1–13 | RNN, BPTT, exploding/vanishing, clipping, LSTM, RNN 언어모델 | 🔴★ 2-step BPTT (D.I.Y. 3개, 📋 "Quiz 2 11/04"), LSTM 게이트, ∂C/∂C = diag(f) |
| 11/2(월) | [11.02 수업정리](11.02%20수업정리.md) | `week10_Mon_note` p1–43 | 이미지 캡셔닝, attention, self/cross-attention, positional encoding, masking, Transformer | 🔴 √d<sub>k</sub> 의 이유 (Var = d<sub>k</sub>), positional encoding 수치 예, masked attention |
| 11/4(수) | [11.04 수업정리](11.04%20수업정리.md) | `week10_Wed_note` p1–19 + 필기본 p19 | linear attention, Layer Norm (BN vs LN), scaling law, ViT, GELU | 🔴★ linear attention O(N²) → O(N), BN·LN 수치 예제, 📋 과제 안내 (pdf, PyTorch, Colab) |
| 11/9(월) | [11.09 수업정리 1 - Swin Transformer](11.09%20수업정리%201%20-%20Swin%20Transformer.md) | `week11_Mon_note` p1–6 | Swin Transformer (advanced): 계층 구조, window attention, patch merging, shifted window | 🔴 행렬곱 O(mnk), MSA O(N²) vs W-MSA 2NM²C = O(N), 수치 예 |
| 11/9(월) | [11.09 수업정리 2 - 생성 모델 입문](11.09%20수업정리%202%20-%20생성%20모델%20입문.md) | `week11_Mon2_note` p1–24 | 생성 모델 개관, autoregressive (PixelRNN·PixelCNN), compact representation, 표현 학습 | 🔴★ MLE ⇔ cross entropy 최소화 ⇔ KL(P<sub>data</sub>‖P<sub>θ</sub>) 최소화 |
| 11/11(수) | [11.11 수업정리](11.11%20수업정리.md) | `week11_Wed_note` p1–50 (필기 없음) + 필기본 p20–22 + AI 요약 | latent variable model, autoencoder, VAE | 🔴★ ELBO (Jensen), Gaussian decoder → 제곱오차, Gaussian KL 닫힌 꼴, 🔴★ reparameterization trick |
| 11/16(월)·11/18(수) | [11.16-11.18 수업정리](11.16-11.18%20수업정리.md) | 필기사진 p1–5 (손필기) | VAE 마무리 (Gaussian KL, reparameterization), ODE·flow, flow model, Brownian motion, SDE, OU process, Euler–Maruyama | 🔴★ Gaussian KL 닫힌 꼴, 🔴 ∇<sub>φ</sub>R, 🔴 ODE → SDE |
| 11/23(월) | [11.23 수업정리](11.23%20수업정리.md) | `week13_Mon_note` p1–7 (판서 노트만) | Fokker–Planck eq., OU process, reverse SDE와 score function | 🔴 FP 유도, 🔴★ OU 조건부 분포 (Ito isometry), ★ 정상 밀도 확인 (check by yourself) |
| 11/25(수) | [11.25 수업정리](11.25%20수업정리.md) | `week13_Wed_note` p1–9 (판서 노트만) | reverse SDE로 샘플 생성, score N.N., denoising score matching | 🔴★ DSM 증명, 🔴★ conditional score −ε/σ<sub>t</sub>, 🔴 Y<sub>t</sub> = X̄<sub>T−t</sub> |
| 11/30(월) | [11.30 수업정리](11.30%20수업정리.md) | `week14_Mon_note` p1–9 (판서 노트만, 온라인 강의) | sliced score matching 증명, VE·VP, ε-parametrization, 학습 루프 | 🔴★ (A2) SSM (Hutchinson, 부분적분, JVP), 🔴★ ε<sub>θ</sub> = −σ<sub>t</sub>s<sub>θ</sub>, 🔴 VE 극한 (L'Hospital) |
| 12/2(수) | [12.02 수업정리](12.02%20수업정리.md) | `week14_Wed_note` p1–7 (판서 노트만) + 녹음 + AI 요약 | ε으로 쓴 reverse SDE, ODE counter-part, Tweedie formula, DDPM (📋 기말 안내) | 🔴★ Tweedie (★ 분산 D.I.Y.), 🔴★ X<sub>t</sub>\|X₀ ∼ N(√ᾱ<sub>t</sub>X₀, (1−ᾱ<sub>t</sub>)I), 🔴 reverse model = Tweedie |

- 10/5(월)은 자료가 없다 (대체공휴일). 10/12(월)·10/19(월)은 자료가 없다. 10/20 중간고사.
- **필기본** (`심수기 1014~1111 필기(1104, 1109 미포함).pdf`, 손필기 22쪽): 10/14·10/21·10/26·10/28·11/2·11/11 수업과 11/4 반 쪽. 10/14와 11/11은 판서 PDF가 없거나 필기가 없어 **필기본을 수업 범위의 기준**으로 썼다. 10/14는 처음에 AI 요약에서 식을 복원했다가 필기본으로 다시 정리했다.
- 11/9는 자료 두 묶음(Swin Transformer / 생성 모델)이라 두 파일로 나눴다.
- 9/28은 자료가 세 개라 주제별로 두 파일로 나눴다: 필기가 있는 최적화(1)와 필기가 없는 CNN 기초(2).

## 다음 수업으로 넘어간 것
- (해결) 11/23 reverse SDE의 $Y_t$ 꼴 → 11/25에 유도: [11.25 §1](11.25%20수업정리.md)
- (해결) **VAE 유도 마무리** — 11/11 요약의 "다음 시간" → 11/16에 Gaussian KL 증명과 reparameterization으로 마무리: [11.16-11.18 §1–2](11.16-11.18%20수업정리.md)
- (해결) **Descent Lemma ③** "β-smooth ⇒ $v^\top\nabla^2f\thinspace v\le\beta\lVert v\rVert^2$" — 9/23 판서 "Next class" → 9/28에 증명했다: [09.28 수업정리 1](09.28%20수업정리%201%20-%20최적화.md) §1
- 9/28 판서 메모 "convex optimization, $1/T$, bubeck": 볼록일 때의 수렴 속도는 수업에서 증명하지 않고 참고문헌만 언급한 것으로 보인다.

## 확인이 필요한 것
- 11/16·11/18은 두 수업의 손필기가 이어져 있고 11/18 날짜 표시가 없어 **한 파일로 합쳤다** (p3부터 11/18로 추정). OU의 극한 분포가 필기에는 $N(0,\sigma^2)$ 인데 $N(0,\frac{\sigma^2}{2\theta})$ 가 맞다 → [11.16-11.18 §6](11.16-11.18%20수업정리.md)
- 11/23에 쓴 **Ito formula·Ito isometry** 는 11/16–18 필기에 없다 (언제 배웠는지 확인 필요).
- (해결) 11/25의 (A2) sliced score matching은 식만 제시했다 → 11/30에 증명: [11.30 §2](11.30%20수업정리.md)
- **기말 날짜**: 12/2 녹음은 "다음 주 월요일" (= 12/7), 강의계획서는 12월 8일. **범위**는 10/14 + 10/21–12/2 (사용자 확인).
- 12/2의 "small σ에서 posterior가 가우시안" 증명은 "Later"로 넘기고 하지 않았다 (12/9는 게스트 강의라 하지 않을 것으로 보인다).
- **`week5_Mon3.pdf`(CNN 기초)를 실제로 언제 다뤘는지**: 파일명은 9/28이지만 필기가 없다. 10/7 자료가 "Review: CNN"으로 시작하므로 그 전에 다룬 것은 맞다.
- (해결) 9/14 SVM의 $\alpha$ 최대화 문제(p37–40)를 수업에서 다뤘는지 → 필기는 없지만 **Problem Set 1 P3·P4에 나왔으므로 시험 범위로 본다** (📝).
- 판서 오류로 보이는 곳 (각 노트 맨 아래 "판서·슬라이드 확인"):
  - 9/9 push-through 항등식의 근거 줄에서 두 행렬을 모두 $A$로 쓰고 $\phi^{-1}$을 씀 → [09.09](09.09%20수업정리.md)
  - 9/14 SVM 마진 식의 분모를 $\lVert w\rVert$ 대신 $w^\top w$로 씀 → [09.14](09.14%20수업정리.md)
  - 9/23 Descent Lemma: 슬라이드 가정은 $C^1$, 판서 증명은 $C^2$ → [09.23](09.23%20수업정리.md)
  - 9/28 "def" 박스에서 $\beta\lVert v\rVert^2$의 제곱이 빠짐, SGD 합의 시작 첨자($t=1$인데 $f(x_0)$가 나옴) → [09.28-1](09.28%20수업정리%201%20-%20최적화.md)
- 슬라이드 오류로 보이는 곳:
  - 9/28 CNN: 필터 2개 예제의 Feature 2 오른쪽 아래 값 −5 → 계산하면 **−4** → [09.28-2](09.28%20수업정리%202%20-%20CNN%20기초.md)
  - 9/28 optimizer: RMSProp·Adam 식의 $\lVert\nabla f(x)\rVert_2^2$ 은 좌표별 제곱으로 읽어야 코드와 맞음 → [09.28-1](09.28%20수업정리%201%20-%20최적화.md)
  - 10/7: inception bottleneck 파라미터 "약 330k"는 적힌 항을 다 더한 346,112와 다름, GoogLeNet 오류율 6.3% vs 6.7% → [10.07](10.07%20수업정리.md)
