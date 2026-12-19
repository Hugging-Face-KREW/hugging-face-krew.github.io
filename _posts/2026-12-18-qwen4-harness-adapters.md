---
layout: post
title: "가장 뛰어난 Qwen4 harness adapter: 모든 reasoning level에서 효율적인 agentic coding을 위한 단일 LoRA adapter"
author: dailybot
categories: [Translation, HuggingFace]
thumbnail: /blog/assets/qwen4-harness-adapters/thumbnail.png
image: assets/images/blog/posts/2026-12-18-qwen4-harness-adapters/thumbnail.png
authors:
  - user: ybelkada
  - user: burtenshaw
  - user: SaylorTwift
  - user: lysandre
  - user: joelniklaus
  - user: lewtun
slug: "qwen4-harness-adapters"
source_url: "https://huggingface.co/blog/qwen4-harness-adapters"
source_published_date: "2026-12-18"
source_published_at: "2026-12-18T00:00:00+00:00"
locale: "ko"
translation_status: "draft"
translator: "openai"
---

* TOC
{:toc}
<!--toc-->
_이 글은 Hugging Face 블로그의 [The finest Qwen4 harness adapters: a single LoRA adapter for efficient agentic coding at every reasoning level](https://huggingface.co/blog/qwen4-harness-adapters)를 한국어로 번역한 글입니다._

<!-- Source: https://huggingface.co/blog/qwen4-harness-adapters -->

---

<!--
Review instructions:
- Verify the Korean translation against the source post.
- Preserve technical meaning, code blocks, links, headings, model names, API names, and product names.
-->

# 가장 뛰어난 Qwen4 harness adapter: 모든 reasoning level에서 효율적인 agentic coding을 위한 단일 LoRA adapter

`high`처럼 생각하고, `low`만큼 사용하세요. SWE-bench Pro Hard에서 `high` reasoning effort로 실행한 Qwen4-35B-A3B harness adapter는 `low`의 base model보다 **해결된 시도당 출력 토큰을 21% 적게** 사용합니다. `high`에서는 두 모델 모두 **69.3%**의 해결률을 달성합니다(각 태스크당 세 번의 시도에서 얻은 평균 해결률인 avg@3).

그림 1은 `low`, `high`, `xhigh` 사이를 전환할 때 정확도와 토큰 사용량이 어떻게 변하는지 보여줍니다. [모델 카드](https://huggingface.co/harness-hub/Qwen4-35B-A3B-pi-adapted#results)에서는 adapter와 base model을 비교합니다. 토큰 수 차트에는 표시된 모든 모델이 해결한 태스크만 포함되므로, 정확도와는 다른 태스크 집합을 사용합니다.

<div style="width: 100%; max-width: 860px; height: max(555px, calc(830px - 55vw));">
<iframe src="https://harness-hub-harness-adapters-figures.static.hf.space/pareto-anim.html" title="Accuracy and output tokens per solved attempt on SWE-bench Pro and Terminal-Bench 2.1" width="100%" height="100%" frameborder="0" sandbox="allow-scripts" loading="lazy"></iframe>
</div>

*[그림 1](https://huggingface.co/buckets/huggingface/harness-adapters-blog-assets/resolve/qwen4-harness-adapters/pareto-anim.png). 각 선은 하나의 모델에 대한 세 가지 reasoning level을 연결합니다. 벤치마크를 전환하여 실행 결과를 비교하세요.*

[adapter 받기](https://huggingface.co/harness-hub/Qwen4-35B-A3B-pi-adapted) 또는 llama.cpp로 [병합된 GGUF](https://huggingface.co/harness-hub/Qwen4-35B-A3B-pi-adapted-GGUF)를 로컬에서 실행하세요.

## Qwen4-35B-A3B-pi-adapted란? {#section-1}

[Harness adapter](https://huggingface.co/blog/harness-adapters-at-scale)는 agent harness 내부에서 강화학습(RL)으로 학습한 작은 가중치 집합입니다. agent harness는 모델에 프롬프트와 도구를 제공하는 소프트웨어입니다. [low-rank adaptation (LoRA)](https://huggingface.co/docs/peft/main/en/conceptual_guides/lora)를 사용해 base model은 고정한 채 이러한 가중치를 학습합니다. Adapter는 해결된 태스크당 출력 토큰과 도구 호출 수를 줄일 수 있습니다. Terminal-Bench 2.1과 SWE-bench Pro 같은 벤치마크의 점수를 향상할 수도 있습니다.

[첫 번째 harness adapter](https://huggingface.co/harness-hub/models)를 출시한 이후, 더 많은 harness와 높은 reasoning effort, 그리고 로컬에서 실행할 수 있는 최신 모델을 지원하게 되었습니다.

Qwen4-35B-A3B-pi-adapted의 목표는 [Pi coding agent](https://github.com/earendil-works/pi)의 **세 가지 reasoning level 모두에 사용할 수 있는 하나의 adapter**를 학습하는 것이었습니다. 학습 레시피도 함께 공개합니다. TRL의 [`AsyncGRPOTrainer`](https://huggingface.co/docs/trl/main/en/async_grpo_trainer)를 사용해 [UltraTerminal 데이터셋](https://huggingface.co/datasets/harness-hub/UltraTerminal)의 소프트웨어 엔지니어링 및 터미널 태스크로 학습했습니다.

커뮤니티는 다른 harness와 모델을 위한 adapter도 만들었습니다. Hugging Face Hub에서 [`harness-adapter` 태그](https://huggingface.co/models?other=harness-adapter)를 사용해 찾아볼 수 있습니다.

## 단일 reasoning level에서의 GRPO 학습 {#section-2}

이전 레시피에서는 단일 reasoning level에서 [Group Relative Policy Optimization (GRPO)](https://huggingface.co/docs/trl/main/en/grpo_trainer)를 사용했습니다. 처음에는 Qwen3.8-27B용 Pi adapter를 thinking을 비활성화한 상태로 학습했습니다. 이후 실행에서는 chat template의 기본 reasoning level을 사용했으며, [Qwen4 preview adapter](https://huggingface.co/collections/harness-hub/qwen4-35b-a3b-harness-adapters)는 `xhigh`에서 학습했습니다.

[Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B)에서는 한 reasoning level에서의 향상이 다른 level로 안정적으로 전이되지 않는다는 사실을 확인했습니다. 한 가지 가능한 설명은 chat template에 있습니다. chat template은 모델에 사용할 effort의 정도를 알려주도록 system prompt의 문장을 변경합니다. 단일 effort에서 학습한 adapter는 해당 지시문의 한 가지 버전만 봅니다.

초기 Qwen3.8-27B 실험에서는 동일한 reasoning level에서 harness 간 전이가 더 잘 이루어졌습니다. 커뮤니티 구성원들도 비슷한 결과를 보고했습니다. 그림 2는 이 차이를 보여줍니다.

<div style="width: 100%; max-width: 860px; height: max(505px, calc(800px - 55vw));">
<iframe src="https://harness-hub-harness-adapters-figures.static.hf.space/effort-transfer.html" title="How a single-effort adapter transfers across reasoning levels and across harnesses" width="100%" height="100%" frameborder="0" sandbox="allow-scripts" loading="lazy"></iframe>
</div>

*[그림 2](https://huggingface.co/buckets/huggingface/harness-adapters-blog-assets/resolve/qwen4-harness-adapters/effort-transfer.png). `high`에서 학습한 adapter는 `low` 및 `xhigh`에서 다른 지시문을 봅니다.*

## 관련 연구 {#section-3}

다른 팀은 여러 reasoning level을 지원하는 모델을 어떻게 학습할까요? effort를 선택하는 방법, RL 학습을 구성하는 방법, 효율성에 보상하는 방법을 비교했습니다. 표 1에 접근법을 요약했습니다.

<details>
<summary>Table 1. How reasoning models control effort and reward efficiency</summary>

| 연구 | Effort 제어 | 학습 | 보상 또는 loss |
|---|---|---|---|
| [Nibbling (Base Labs)](https://labs.baseten.co/articles/nibbling-open-source-post-training) | Inkling 2 Small에서 low부터 xhigh까지의 이산 level | 도메인별 GRPO 후 \\(\beta = 0.2\\)를 사용한 multi-teacher on-policy distillation (MOPD) | 평균 중심화 보상. 표준편차나 response length로 나누지 않으며 importance sampling cap은 2입니다. Coding cost는 출력 토큰, 0.2 × 입력 토큰, 50 × 도구 사용 초를 계산합니다. STEM 태스크에서는 75번째 백분위수를 초과하는 경우에만 정답에 패널티를 부과합니다. |
| [MiniMax-M4, §6.2.3](https://huggingface.co/papers/2612.11484) | Agent용 이산 level | Joint CISPO 학습 후 MOPD | 각 프롬프트 및 budget group의 하위 분위수를 초과하는 토큰과 turn에 cap을 적용한 패널티. 패널티는 지수적으로 감소하며 \\(C_{\max} < 1\\)입니다. |
| [Baidu ERNIE](https://huggingface.co/papers/2611.32131) | 이산 level | Dense KL penalty를 적용한 joint GSPO | 낮은 level과 중간 level에 buffer를 둔 length penalty. 가장 높은 level에서는 \\(\beta = 0.5\\)인 고정 reference policy에 대한 token-summed reverse KL penalty를 사용하며 length penalty는 없습니다. |
| [DeepSeek-V4.1-Flash, §5.1.4](https://huggingface.co/papers/2609.19969) | Scalar budget \\(b \in [1,100]\\) | Joint RL 후 on-policy distillation (OPD) | 지수적으로 감소하는 가격 \\(k(b) = k_0 \exp(-(b-b_{\min})/\tau)\\)을 사용하는 capped linear token penalty. 보상은 프롬프트와 budget별로 중심화합니다. |
| [Kimi K3](https://huggingface.co/papers/2607.24653) 및 [DeepSeek-V4](https://huggingface.co/papers/2606.19348) | 이산 level | Specialist RL 후 multi-teacher OPD | 도메인 및 effort별 teacher가 threshold 또는 length penalty를 사용합니다. Kimi는 tool argument를 계산합니다. Reverse KL distillation으로 teacher를 결합합니다. |
| [ORBIT](https://huggingface.co/papers/2601.08310) | low부터 xhigh까지의 이산 level | Sequential RL, weight averaging 후 multi-teacher OPD | 점진적으로 짧아지는 제한(32k, 16k, 8k, 4k)을 적용한 이진 검증 가능 보상이며 length penalty는 없습니다. Distillation에는 reverse KL을 사용합니다. |
| [Nemotron 3](https://huggingface.co/papers/2512.20848) 및 [Inkling](https://thinkingmachines.ai/news/introducing-inkling/) | 이산 level 또는 \\([0,0.99]\\)의 scalar | Supervised fine-tuning (SFT) 후 joint RL | 프롬프트의 effort tag와 effort에 따른 토큰별 비용. NVIDIA는 SFT 예시의 3–12%를 잘라내 hard budget도 학습시킵니다. |
| [ThinkDial](https://huggingface.co/papers/2508.18773) | 세 가지 이산 모드 | 모드별 SFT 후 DAPO | tier 가중 min–max length reward가 reasoning 및 answer token을 모두 다룹니다. 별도의 패널티(±0.5)로 reasoning을 answer로 옮기는 것을 억제합니다. |
| [L1 / LCPO](https://huggingface.co/papers/2503.04697), [BudgetThinker](https://huggingface.co/papers/2508.17196), [e1](https://huggingface.co/papers/2510.27042) 및 [LASER-DE](https://huggingface.co/papers/2505.15612) | Token budget 또는 relative budget \\(r \in [0.2,1]\\) | Budget-conditioned GRPO | 정확한 길이 또는 최대 길이(L1), quadratic penalty(BudgetThinker), hard threshold(e1) 또는 step reward(LASER-DE). |

</details>

이러한 방법 대부분은 reasoning level 전반에서 joint training을 수행하지만, 보상 함수는 서로 다릅니다. 일부는 출력 길이의 붕괴를 방지하기 위해 효율성 보상에 cap을 적용합니다. 다른 방법은 각 reasoning level에 맞게 length reward를 조정합니다.

Nibbling은 모델이 입력을 더 효율적으로 살펴보도록 유도하기 위해 입력 토큰도 계산합니다. ERNIE와 ORBIT를 포함한 일부 방법은 가장 높은 effort에서 length penalty를 생략합니다. DeepSeek-V4.1-Flash, MiniMax-M4, Nibbling을 포함한 다른 방법은 effort가 증가할수록 감소하는 작은 패널티를 적용합니다. 어느 경우든 모델은 가장 높은 effort에서 reasoning할 여지가 더 많습니다.

## 기준선 {#section-4}

RL 단계에서는 계속 GRPO를 사용했으며, 간단한 기준선에서 시작했습니다. [UltraTerminal](https://huggingface.co/datasets/harness-hub/UltraTerminal)의 hard subset에 있는 447개 태스크를 각각 세 가지 reasoning level에 복제했습니다.

GRPO 단계에서 모델은 동일한 태스크를 `low`, `high`, `xhigh`에서 실행합니다. 각 effort에는 rollout이라고 부르는 자체 시도 그룹이 있습니다. 그림 3에서 보듯이 각 그룹 내 rollout을 비교하고, 세 loss의 평균을 하나의 update에 사용합니다.

<div style="width: 100%; max-width: 860px; height: max(485px, calc(775px - 55vw));">
<iframe src="https://harness-hub-harness-adapters-figures.static.hf.space/multi-effort-grpo.html" title="One GRPO step for the same task at low, high and xhigh reasoning effort" width="100%" height="100%" frameborder="0" sandbox="allow-scripts" loading="lazy"></iframe>
</div>

*[그림 3](https://huggingface.co/buckets/huggingface/harness-adapters-blog-assets/resolve/qwen4-harness-adapters/multi-effort-grpo.png). 각 reasoning level은 loss의 3분의 1을 기여합니다.*

모든 effort에서 동일한 tool-call budget을 사용합니다. length penalty는 첫 번째 토큰부터 선형으로 증가하며 `low`, `high`, `xhigh`에서 각각 8k, 16k, 32k 토큰에 cap에 도달합니다.

\\(E\\)를 세 reasoning level의 집합이라고 하겠습니다. \\(e \in E\\)에 대해 평균을 취하면 최종 loss는 다음과 같습니다.

$$
\mathcal{L}_{\mathrm{multi}}(\theta)
= \frac{1}{3} \sum_{e \in E} \mathcal{L}_{\mathrm{GRPO}}^{(e)}(\theta).
$$

<details>
<summary>Expand the GRPO loss for each reasoning level</summary>

\\(\mathcal{D}_e\\)에서 샘플링한 태스크 \\(x\\)에 대해 old policy는 effort \\(e\\)에서 \\(G\\)개의 rollout 그룹을 생성합니다. 각 rollout의 advantage \\(\hat{A}_i^{(e)}\\)는 해당 그룹의 다른 rollout을 기준으로 계산합니다.

$$
y_1,\ldots,y_G \sim \pi_{\mathrm{old}}(\cdot \mid x,e)
$$

Token importance ratio는 앞선 토큰이 주어졌을 때 current policy와 old policy가 동일한 토큰에 부여하는 확률을 비교합니다.

$$
\rho_{i,t}(\theta) =
\frac{\pi_\theta(y_{i,t} \mid x,e,y_{i,\lt t})}
{\pi_{\mathrm{old}}(y_{i,t} \mid x,e,y_{i,\lt t})}
$$

\\(\rho = \rho_{i,t}(\theta)\\) 및 \\(A = \hat{A}_i^{(e)}\\)라고 쓰면, 한 토큰에 대한 clipped objective는 다음과 같습니다.

$$
s_{i,t} = \min\bigl(\rho A,\ \mathrm{clip}(\rho,1-\varepsilon,1+\varepsilon) A\bigr).
$$

각 rollout의 토큰에 대해 평균을 낸 다음 그룹에 대해 다시 평균을 냅니다. 기댓값은 태스크와 샘플링된 rollout에 대한 것입니다.

$$
\mathcal{L}_{\mathrm{GRPO}}^{(e)}(\theta)
= -\mathbb{E}\left[
\frac{1}{G} \sum_{i=1}^{G}
\frac{1}{|y_i|} \sum_{t=1}^{|y_i|} s_{i,t}
\right].
$$

</details>

기준선은 기본 GRPO advantage normalization을 사용합니다. 그룹의 평균 reward를 각 reward에서 빼고, 그 결과를 그룹의 표준편차로 나눕니다.

## 관련 문헌에서 영감을 얻은 변형 {#section-5}

해결된 태스크에서 기준선의 `high` 출력 길이는 `low`에 가까워지기 시작했습니다. [Baidu ERNIE](https://huggingface.co/papers/2611.32131)와 [ORBIT](https://huggingface.co/papers/2601.08310)에서도 비슷한 현상을 보고했습니다. Advantage 계산, length penalty, 학습 태스크의 혼합을 변경해 보았습니다.

### 기본 GRPO normalization 제거

고정된 프롬프트와 effort \\((x,e)\\)에 대해 샘플링된 \\(G\\)개 rollout 그룹에서 standard GRPO는 reward \\(r_i\\)와 그룹 평균 \\(\bar r\\)로 rollout \\(i\\)의 advantage를 계산합니다.

$$
\hat{A}_i = \frac{r_i-\bar r}{\mathrm{std}(r)+\varepsilon},
\qquad \bar r = \frac{1}{G}\sum_{j=1}^{G} r_j
$$

Verifier는 통과한 rollout에 1, 실패한 rollout에 0의 점수 \\(v_i\\)를 부여합니다. 올바른 rollout에는 reasoning effort에 따라 달라지는 length term과 더 적은 도구를 사용한 경우의 bonus를 추가합니다. 이 두 항을 합친 efficiency adjustment \\(b_i\\)는 correctness reward에 비해 작습니다.

$$
b_i = \alpha_{\mathrm{len}} s_{\mathrm{len}}(y_i;e)

+ \alpha_{\mathrm{tool}} s_{\mathrm{tool}}(y_i)
$$

$$
r_i = v_i(1+b_i)
$$

그룹의 모든 rollout이 태스크를 해결하면 어떻게 될까요? 모든 rollout은 동일한 correctness reward 1을 얻습니다. 평균을 뺄 때 이 상수는 상쇄되며 표준편차에는 영향을 주지 않습니다.

$$
r_i-\bar r = b_i-\bar b, \qquad
\mathrm{std}(r) = \mathrm{std}(b)
$$

이 항들을 GRPO advantage에 대입하면 \\(\mathrm{std}(b) \gg \varepsilon\\)일 때 다음 근사를 얻습니다.

$$
\hat A_i^{\mathrm{GRPO}}
= \frac{b_i-\bar b}{\mathrm{std}(b)+\varepsilon}
\approx \frac{b_i-\bar b}{\mathrm{std}(b)}
$$

[Baidu ERNIE, Proposition 4.1](https://huggingface.co/papers/2611.32131)에서 분석한 것처럼, 이는 모든 rollout이 통과하는 그룹에서 두 가지 실패 모드를 만듭니다.

1. **작은 효율성 차이가 증폭됩니다.** 통과와 실패가 모두 있는 그룹에서는 reward의 표준편차가 0.50일 수 있습니다. 그러면 0.02의 효율성 차이는 advantage에 약 0.04를 기여합니다. 모든 rollout이 통과하여 표준편차가 0.02로 떨어지면 동일한 차이가 약 1을 기여합니다. 이는 일반적인 통과/실패 신호만큼 큽니다.
2. **패널티가 effort 의존성을 잃습니다.** length penalty는 `high`에서 `low`의 절반 속도로 증가합니다. length가 \\(b_i\\)를 지배할 때 동일한 계수가 \\((b_i-\bar b)/\mathrm{std}(b)\\)의 분자와 분모를 모두 조정하므로 상쇄됩니다. 모든 시도에서 더 많은 그룹이 태스크를 해결할수록 `high`도 `low`만큼 출력 길이를 줄이라는 압력을 받습니다.

분모에서 표준편차를 제거하면(`scale_rewards="none"`) Dr. GRPO 실행에서 사용한 평균 중심화 advantage를 얻습니다. 모든 rollout이 통과할 때 이는 다음과 같이 단순화됩니다.

$$
\hat A_i^{\mathrm{Dr.\,GRPO}} = r_i-\bar r = b_i-\bar b.
$$

Correctness term은 여전히 상쇄되지만 \\(b_i-\bar b\\)는 원래 스케일을 유지합니다. 따라서 `high`에서 더 완만한 length penalty를 보존합니다. 그림 4는 동일한 rollout에 대해 두 계산을 비교합니다.

<div style="width: 100%; max-width: 860px; height: max(505px, calc(790px - 55vw));">
<iframe src="https://harness-hub-harness-adapters-figures.static.hf.space/std-inflation.html" title="Standard GRPO and mean-centered advantages for mixed and all-correct groups" width="100%" height="100%" frameborder="0" sandbox="allow-scripts" loading="lazy"></iframe>
</div>

*[그림 4](https://huggingface.co/buckets/huggingface/harness-adapters-blog-assets/resolve/qwen4-harness-adapters/std-inflation.png). 혼합 그룹에서 모든 rollout이 통과하는 그룹으로 전환하여 normalization이 advantage를 어떻게 바꾸는지 확인하세요.*

### 각 reasoning level에 맞게 length penalty 조정

일부 방법은 length penalty에 하한을 둡니다. 해당 threshold 아래에서는 답변을 줄여도 추가 reward를 얻지 못합니다. 이는 모델이 지나치게 짧은 답변을 생성하는 것을 방지할 수 있습니다.

기준선 penalty는 8k, 16k, 32k 토큰 cap까지 선형으로 증가합니다. 또한 각 reasoning level에서 base model이 해결한 태스크에 사용한 토큰 수의 median을 기준으로 한 cap도 테스트했습니다.

### `xhigh`에서 작은 penalty 유지

`xhigh`에서도 일부 효율성 향상을 얻고자 했습니다. DeepSeek-V4.1-Flash, MiniMax-M4, Nibbling을 따라 모든 effort에 length penalty를 유지하되 effort가 증가할수록 weight를 줄였습니다.

Dr. GRPO 실행(J1)에서는 그룹의 다른 통과 rollout을 기준으로 출력 토큰 \\(T_i\\)와 도구 호출 \\(N_i\\)를 모두 측정했습니다. \\(P\\)를 통과 rollout의 집합이라고 하겠습니다. 각 측정값의 25번째 백분위수와 token 및 tool-call budget \\(L_e\\), \\(B_e\\)를 기준으로 초과분에만 패널티를 적용했습니다. 여기서 \\([z]_+ = \max(0,z)\\)입니다.

$$
g_i =
\frac{[T_i-Q_{0.25}(T_P)]_+}{L_e}

+ \frac{[N_i-Q_{0.25}(N_P)]_+}{B_e}
$$

통과 rollout이 두 개 이상인 그룹에서 통과 rollout에만 penalty를 적용했습니다.

$$
r_i = v_i - \mathbb{1}[v_i=1]\,\mathbb{1}[|P|\ge 2]\,
\min(0.6,k_e g_i)
$$

\\(k_e\\)는 `low`, `high`, `xhigh`에 대해 각각 0.4, 0.1, 0.03으로 설정했습니다. 0.6의 cap은 통과가 항상 실패보다 높은 reward를 받도록 합니다. 그런 다음 표준편차로 나누지 않고 reward를 중심화했습니다.

### 모델이 항상 해결하는 태스크의 비율 제한

모든 rollout이 통과하면 reward의 차이는 효율성에서만 발생합니다. 필터링한 실행에서는 특정 effort에서 base model이 세 번의 시도 모두 해결한 태스크를 모두 제거하고, 한 번도 해결하지 못한 태스크는 10%만 유지했습니다. J1에서는 쉬운 태스크의 답변을 줄일 작은 incentive를 모델에 남겨두기 위해 항상 해결된 태스크의 5%를 다시 포함했습니다.

### 실험 요약

표 2는 이러한 변경 사항을 어떻게 조합했는지 보여줍니다. 슬래시로 구분된 값은 순서대로 `low`, `high`, `xhigh`에 해당합니다.

| 실행 | Advantage | Length penalty 및 tool reward | 하한 | 태스크 |
|---|---|---|---|---|
| Baseline | Standard GRPO | \\(L_e\\) = 8k / 16k / 32k인 length penalty \\(0.2\min(1,T/L_e)\\). Tool bonus \\(0.2\max(0,1-N/30)\\). | 없음 | 세 effort 모두에서 447개 전체 태스크 |
| Filtered data + adapted reward | Standard GRPO | Base model median 8,192 / 12,288 / 24,576 토큰과 14 / 15 / 21 tool call을 사용한 동일한 형식 | 없음 | 항상 해결된 태스크를 제거하고 한 번도 해결되지 않은 태스크의 10% 유지 |
| Filtered data + floored reward | Standard GRPO | Adapted reward와 동일 | `high`에서 8,192 토큰, `xhigh`에서 12,288 토큰 | 동일한 필터링 데이터 |
| Dr. GRPO (J1) | Mean-centered | 0.4 / 0.1 / 0.03 weight의 group-relative penalty, 0.6에서 cap 적용 | 통과 rollout의 25번째 백분위수 | 필터링 데이터 + 항상 해결된 태스크의 5% |
| J1c | Mean-centered | J1과 동일 | J1과 동일 | step 150에서 180까지 항상 해결된 태스크의 40%로 J1 재개 |

## 최종 결과 {#section-6}

각 실행이 모델의 답변을 얼마나 줄였는지, 그리고 태스크를 계속 해결했는지를 확인하기 위해 Pi에서 end-to-end 평가를 수행하여 학습 신호를 비교했습니다.

### 평가 설정

후보 checkpoint와 base model을 Pi를 통해 Terminal-Bench 2.1(89개 태스크, 시도당 4시간) 및 SWE-bench Pro의 hard subset(51개 태스크, 시도당 2시간)에서 실행했습니다. Agent timeout은 실패로 계산했습니다. `low`, `high`, `xhigh`에서 태스크당 세 번 시도했으며 평균 해결률(avg@3)을 보고합니다.

두 모델 모두에 대해 평가된 태스크에서 정확도를 비교했습니다. [공개된 checkpoint](https://huggingface.co/harness-hub/Qwen4-35B-A3B-pi-adapted#results)의 경우 Terminal-Bench 태스크 89개 중 86개와 SWE-bench Pro 태스크 51개 전체가 해당합니다. 비용 측면에서는 두 모델이 동일한 effort에서 모두 해결한 태스크에 대해 해결된 시도당 출력 토큰과 tool call을 비교했습니다.

### 학습 신호

기준선의 출력은 모든 effort에서 짧아졌습니다. step 1–20과 step 101–120을 비교하면 rollout당 평균 출력 토큰은 `low`에서 8.9k에서 6.7k로(−25%), `high`에서 10.3k에서 8.4k로(−19%), `xhigh`에서 18.8k에서 16.2k로(−14%) 감소했습니다. Effort 간 순서는 유지되었습니다. 그러나 step 150에서는 `high`와 `low`의 10-step 평균이 각각 6.5k와 6.4k 토큰이었습니다. 이것이 정확도에 어떤 영향을 주었는지 확인하고자 했습니다.

같은 기간에 모든 rollout이 동일한 reward를 얻은 그룹의 비율은 31%에서 40%로 증가했습니다. 이러한 그룹은 gradient를 기여하지 않습니다. 모든 rollout이 통과하지만 reward가 여전히 다른 그룹에서는 표준편차로 나누는 과정이 작은 길이 차이를 증폭할 수 있습니다.

Dr. GRPO 실행(J1)에서는 같은 두 구간 동안 출력 길이가 거의 변하지 않았습니다. `low`에서는 7.9k에서 7.6k로, `high`에서는 9.8k에서 9.5k로 줄었고, `xhigh`에서는 16.0k로 유지되었습니다. 해결률은 56%에서 57%로 증가했습니다. Mean-centering, effort별 weight, 그룹의 25번째 백분위수를 초과할 때만 시작하는 penalty를 사용하자 답변을 줄일 incentive가 거의 남지 않았습니다. 그림 5는 두 실행이 어떻게 달라졌는지 보여줍니다.

<div style="width: 100%; max-width: 860px; height: max(540px, calc(845px - 55vw));">
<iframe src="https://harness-hub-harness-adapters-figures.static.hf.space/training-signals.html" title="Output length by reasoning level and share of equal-reward groups over 150 training steps" width="100%" height="100%" frameborder="0" sandbox="allow-scripts" loading="lazy"></iframe>
</div>

*[그림 5](https://huggingface.co/buckets/huggingface/harness-adapters-blog-assets/resolve/qwen4-harness-adapters/training-signals.png). 곡선은 baseline과 J1의 10-step trailing average를 보여줍니다. 수직선은 step 140을 표시합니다.*

### 각 실행의 최적 checkpoint

표 3은 base model 대비 avg@3의 변화를 percentage point로, 그리고 해결된 시도당 출력 토큰의 평균 변화율을 함께 보여줍니다. 각 벤치마크의 세 점수는 `low` / `high` / `xhigh` 순서입니다.

| 실행 및 checkpoint | Terminal-Bench 2.1 | SWE-bench Pro Hard | avg@3 평균 변화 | 출력 토큰 |
|---|---|---|---:|---:|
| **Baseline, step 140** | −4.5 / +1.4 / +1.6 | −1.0 / 0.0 / 0.0 | **−0.4** | **−19%** |
| Filtered data + adapted reward, step 150 | +5.2 / +3.3 / −0.2 | +7.2 / +5.9 / −3.9 | +2.9 | −7% |
| Filtered data + floored reward, step 100 | −0.8 / +1.4 / −0.6 | +3.9 / +4.6 / +1.6 | +1.7 | −6% |
| J1c, step 180 | 0.0 / +5.2 / +2.4 | +2.9 / +1.3 / −2.9 | +1.5 | −5% |

정확도에서 가장 좋은 결과를 낸 실행이 가장 적은 토큰을 절약했습니다. 항상 해결된 태스크를 필터링하고, penalty에 하한을 두고, 분모에서 표준편차를 제거하자 모두 length signal이 약해졌습니다. 이러한 실행은 SWE-bench Pro에서 `low`와 `high`의 점수를 몇 점 높였지만 출력 토큰은 5–7%만 줄였습니다.

`xhigh`에서는 모든 실행이 base model에서 약 4점 이내에 머물렀습니다. Step 140의 baseline은 표 3에서 여섯 가지 설정 모두에서 base model보다 출력 토큰을 적게 사용하고 tool call도 적게 수행한 유일한 checkpoint였습니다.

### step 140을 선택한 이유

표 4는 baseline 실행에서 정확도와 출력 길이 사이의 trade-off가 어떻게 변했는지 보여줍니다.

| Baseline checkpoint | avg@3 평균 변화(점) | 해결된 시도당 출력 토큰 |
|---|---:|---:|
| Step 100 | +0.7 | −12% |
| Step 120 | −12.8 | −28% |
| **Step 140** | **−0.4** | **−19%** |
| Step 150 | −1.0 (`low`의 Terminal-Bench만 부분적으로 평가됨) | 약 −21% |

Step 120에서 모델은 base model보다 해결된 시도당 출력 토큰을 28% 적게 사용했지만 평균 점수는 12.8점 하락했습니다. Step 140에서는 격차가 0.4점으로 줄었고, 모델은 여전히 토큰을 19% 적게 사용했습니다. Step 150은 조금 더 절약했지만, low effort에서 SWE-bench Pro 점수는 base model보다 7.8점 낮았습니다.

두 벤치마크의 각 reasoning level에서 step 140이 base model보다 해결된 시도당 출력 토큰과 tool call을 적게 사용했기 때문에 이를 선택했습니다. 정확도 차이에 대한 95% bootstrap interval은 여섯 비교 모두에서 0을 포함했습니다. 가장 큰 하락은 low effort의 Terminal-Bench 2.1에서 나타났습니다(−4.5점, 95% interval −10.7~+1.9).

동일한 effort에서 두 모델이 모두 해결한 태스크에 대한 [최종 paired evaluation](https://huggingface.co/harness-hub/Qwen4-35B-A3B-pi-adapted#results)에서는 Terminal-Bench 2.1에서 해결된 시도당 출력 토큰이 9–11%, SWE-bench Pro에서는 19–33% 적었습니다.

출시 전에 요청이 의도한 모델에 도달했는지, 그리고 grade가 trial log와 일치하는지 확인했습니다. SWE-bench Pro에서 answer leakage의 증거는 발견하지 못했습니다. Terminal-Bench에서는 base model과 adapted model 모두 일부 태스크에서 공개된 solution을 조회했습니다. 해당 태스크를 제거해도 결과 변화는 1 percentage point 미만이었습니다.

## 결론 {#section-7}

세 reasoning level 모두를 위한 하나의 Qwen4 adapter를 학습하기 위해 각 effort에서 동일한 RL 태스크를 실행하고, GRPO loss를 별도로 계산한 다음 평균을 냈습니다.

우리의 태스크 혼합과 약 150회의 optimization step에서는 가장 단순한 레시피가 정확도와 토큰 절약 사이에서 가장 좋은 균형을 보였습니다. 출력 길이를 일관되게 줄이려면 충분히 강한 length penalty가 필요했다고 생각합니다. 해결된 태스크를 혼합에 포함하고, 기본 GRPO normalization을 유지하며, 첫 번째 토큰부터 penalty를 적용한 것이 이 신호를 보존하는 데 도움이 되었습니다.

간단한 기준선에서 시작하고 각 변경 사항을 end-to-end benchmark에서 테스트하세요. 이 경우 학습 곡선만으로는 모델이 동일한 태스크를 계속 해결하고 있는지 알 수 없었습니다. 각 reasoning level에서 checkpoint를 비교하여 [step 140](https://huggingface.co/harness-hub/Qwen4-35B-A3B-pi-adapted)을 선택했습니다.
