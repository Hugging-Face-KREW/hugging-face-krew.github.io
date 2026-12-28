---
layout: post
title: "가장 뛰어난 Qwen4 하네스 어댑터: 모든 추론 수준에서 효율적인 agentic coding을 위한 단일 LoRA adapter"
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
description: "Qwen4-35B-A3B의 세 추론 수준(low·high·xhigh) 모두에서 동작하는 단일 LoRA 하네스 어댑터를 GRPO로 학습했습니다. high에서 베이스 모델 low보다 성공한 시도 한 번당 출력 토큰을 21% 적게 쓰면서 같은 69.3% 해결률을 달성합니다."
deduplicate_title: true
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

# 가장 뛰어난 Qwen4 하네스 어댑터: 모든 추론 수준에서 효율적인 에이전트 코딩을 위한 단일 LoRA 어댑터

`high`처럼 생각하고, `low`만큼만 토큰을 쓰세요. SWE-bench Pro Hard에서 `high` 추론 수준으로 실행한 Qwen4-35B-A3B 하네스 어댑터는 `low`의 베이스 모델보다 **성공한 시도 한 번당 출력 토큰을 21% 적게** 사용합니다. `high`에서는 두 모델 모두 **69.3%**의 해결률을 달성합니다(각 과제당 세 번의 시도에서 얻은 평균 해결률인 avg@3).

그림 1은 `low`, `high`, `xhigh` 사이를 전환할 때 정확도와 토큰 사용량이 어떻게 변하는지 보여줍니다. [모델 카드](https://huggingface.co/harness-hub/Qwen4-35B-A3B-pi-adapted#results)에서는 어댑터와 베이스 모델을 비교합니다. 토큰 수 차트에는 표시된 모든 모델이 해결한 과제만 포함되므로, 정확도와는 다른 과제 집합을 사용합니다.

<div style="width: 100%; max-width: 860px; height: max(555px, calc(830px - 55vw));">
<iframe src="https://harness-hub-harness-adapters-figures.static.hf.space/pareto-anim.html" title="Accuracy and output tokens per solved attempt on SWE-bench Pro and Terminal-Bench 2.1" width="100%" height="100%" frameborder="0" sandbox="allow-scripts" loading="lazy"></iframe>
</div>

*[그림 1](https://huggingface.co/buckets/huggingface/harness-adapters-blog-assets/resolve/qwen4-harness-adapters/pareto-anim.png). 각 선은 하나의 모델에 대한 세 가지 추론 수준을 연결합니다. 벤치마크를 전환하여 실행 결과를 비교하세요.*

[어댑터 받기](https://huggingface.co/harness-hub/Qwen4-35B-A3B-pi-adapted) 또는 llama.cpp로 [병합된 GGUF](https://huggingface.co/harness-hub/Qwen4-35B-A3B-pi-adapted-GGUF)를 로컬에서 실행하세요.

## Qwen4-35B-A3B-pi-adapted란? {#section-1}

[하네스 어댑터](https://huggingface.co/blog/harness-adapters-at-scale)는 에이전트 하네스 내부에서 강화학습(RL)으로 학습한 작은 가중치 집합입니다. 에이전트 하네스는 모델에 프롬프트와 도구를 제공하는 소프트웨어입니다. [low-rank adaptation (LoRA)](https://huggingface.co/docs/peft/main/en/conceptual_guides/lora)를 사용해 베이스 모델은 고정한 채 이러한 가중치를 학습합니다. 어댑터는 해결된 과제당 출력 토큰과 도구 호출 수를 줄일 수 있습니다. Terminal-Bench 2.1과 SWE-bench Pro 같은 벤치마크의 점수를 향상할 수도 있습니다.

[첫 번째 하네스 어댑터](https://huggingface.co/harness-hub/models)를 출시한 이후, 더 많은 하네스와 높은 추론 수준, 그리고 로컬에서 실행할 수 있는 최신 모델을 지원하게 되었습니다.

Qwen4-35B-A3B-pi-adapted의 목표는 [Pi 코딩 에이전트](https://github.com/earendil-works/pi)의 **세 가지 추론 수준 모두에 사용할 수 있는 하나의 어댑터**를 학습하는 것이었습니다. 학습 레시피도 함께 공개합니다. TRL의 [`AsyncGRPOTrainer`](https://huggingface.co/docs/trl/main/en/async_grpo_trainer)를 사용해 [UltraTerminal 데이터셋](https://huggingface.co/datasets/harness-hub/UltraTerminal)의 소프트웨어 엔지니어링 및 터미널 과제로 학습했습니다.

커뮤니티는 다른 하네스와 모델을 위한 어댑터도 만들었습니다. Hugging Face Hub에서 [`harness-adapter` 태그](https://huggingface.co/models?other=harness-adapter)를 사용해 찾아볼 수 있습니다.

## 한 가지 추론 수준에서의 GRPO 학습 {#section-2}

이전 레시피에서는 한 가지 추론 수준에서 [Group Relative Policy Optimization (GRPO)](https://huggingface.co/docs/trl/main/en/grpo_trainer)를 사용했습니다. 처음에는 Qwen3.8-27B용 Pi 어댑터를 추론 모드을 비활성화한 상태로 학습했습니다. 이후 실행에서는 채팅 템플릿의 기본 추론 수준을 사용했으며, [Qwen4 프리뷰 어댑터](https://huggingface.co/collections/harness-hub/qwen4-35b-a3b-harness-adapters)는 `xhigh`에서 학습했습니다.

[Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B)에서는 한 추론 수준에서의 향상이 다른 수준로 안정적으로 전이되지 않는다는 사실을 확인했습니다. 한 가지 가능한 설명은 채팅 템플릿에 있습니다. 채팅 템플릿은 모델에 사용할 추론 수준의 정도를 알려주도록 시스템 프롬프트의 문장을 변경합니다. 한 가지 추론 수준에서 학습한 어댑터는 해당 지시문의 한 가지 버전만 봅니다.

초기 Qwen3.8-27B 실험에서는 동일한 추론 수준에서 하네스 간 전이가 더 잘 이루어졌습니다. 커뮤니티 구성원들도 비슷한 결과를 보고했습니다. 그림 2는 이 차이를 보여줍니다.

<div style="width: 100%; max-width: 860px; height: max(505px, calc(800px - 55vw));">
<iframe src="https://harness-hub-harness-adapters-figures.static.hf.space/effort-transfer.html" title="How a single-effort adapter transfers across reasoning levels and across harnesses" width="100%" height="100%" frameborder="0" sandbox="allow-scripts" loading="lazy"></iframe>
</div>

*[그림 2](https://huggingface.co/buckets/huggingface/harness-adapters-blog-assets/resolve/qwen4-harness-adapters/effort-transfer.png). `high`에서 학습한 어댑터는 `low` 및 `xhigh`에서 다른 지시문을 봅니다.*

## 관련 연구 {#section-3}

다른 팀은 여러 추론 수준을 지원하는 모델을 어떻게 학습할까요? 추론 수준을 선택하는 방법, RL 학습을 구성하는 방법, 효율성에 보상하는 방법을 비교했습니다. 표 1에 접근법을 요약했습니다.

<details>
<summary>표 1. 추론 모델이 추론 수준을 제어하고 효율성에 보상하는 방법</summary>

| 연구 | 추론 수준 제어 | 학습 | 보상 또는 손실 |
|---|---|---|---|
| [Nibbling (Base Labs)](https://labs.baseten.co/articles/nibbling-open-source-post-training) | Inkling 2 Small에서 low부터 xhigh까지의 불연속 단계 | 도메인별 GRPO 후 \\(\beta = 0.2\\)를 사용한 다중 교사 온폴리시 증류 (MOPD) | 평균 중심화 보상. 표준편차나 응답 길이로 나누지 않으며 중요도 샘플링 상한은 2입니다. 코딩 비용는 출력 토큰, 0.2 × 입력 토큰, 50 × 도구 사용 초를 계산합니다. STEM 과제에서는 75번째 백분위수를 초과하는 경우에만 정답에 페널티를 부과합니다. |
| [MiniMax-M4, §6.2.3](https://huggingface.co/papers/2612.11484) | 에이전트용 불연속 단계 | 공동 CISPO 학습 후 MOPD | 각 프롬프트 및 예산 그룹의 하위 분위수를 초과하는 토큰과 턴에 상한을 적용한 페널티. 페널티는 지수적으로 감소하며 \\(C_{\max} < 1\\)입니다. |
| [Baidu ERNIE](https://huggingface.co/papers/2611.32131) | 불연속 단계 | 각 토큰에 부과하는 KL 페널티를 적용한 공동 GSPO | 낮은 수준과 중간 수준에 완충 구간을 둔 길이 페널티. 가장 높은 수준에서는 \\(\beta = 0.5\\)인 고정 참조 정책에 대한 토큰별 역방향 KL 페널티의 합를 사용하며 길이 페널티는 없습니다. |
| [DeepSeek-V4.1-Flash, §5.1.4](https://huggingface.co/papers/2609.19969) | 스칼라 예산 \\(b \in [1,100]\\) | 공동 RL 후 온폴리시 증류 (OPD) | 지수적으로 감소하는 단가 \\(k(b) = k_0 \exp(-(b-b_{\min})/\tau)\\)을 사용하는 상한이 있는 선형 토큰 페널티. 보상은 프롬프트와 예산별로 중심화합니다. |
| [Kimi K3](https://huggingface.co/papers/2607.24653) 및 [DeepSeek-V4](https://huggingface.co/papers/2606.19348) | 불연속 단계 | 분야별 강화 학습 후 다중 교사 OPD | 도메인 및 추론 수준별 교사 모델이 임계값 또는 길이 페널티를 사용합니다. Kimi는 도구 인자를 계산합니다. 역방향 KL 증류으로 교사 모델을 결합합니다. |
| [ORBIT](https://huggingface.co/papers/2601.08310) | low부터 xhigh까지의 불연속 단계 | 순차 강화 학습, 가중치 평균 후 다중 교사 OPD | 점진적으로 짧아지는 제한(32k, 16k, 8k, 4k)을 적용한 이진 검증 가능 보상이며 길이 페널티는 없습니다. 증류에는 역방향 KL을 사용합니다. |
| [Nemotron 3](https://huggingface.co/papers/2512.20848) 및 [Inkling](https://thinkingmachines.ai/news/introducing-inkling/) | 불연속 단계 또는 \\([0,0.99]\\)의 스칼라 | 지도 미세 조정 (SFT) 후 공동 RL | 프롬프트의 추론 수준 태그와 추론 수준에 따른 토큰별 비용. NVIDIA는 SFT 예시의 3–12%를 잘라내 엄격한 예산 제한도 학습시킵니다. |
| [ThinkDial](https://huggingface.co/papers/2508.18773) | 세 가지 이산 모드 | 모드별 SFT 후 DAPO | 수준별 가중치를 적용한 최소·최대 길이 보상이 추론 토큰과 답변 토큰을 모두 다룹니다. 별도의 페널티(±0.5)로 추론을 답변으로 옮기는 것을 억제합니다. |
| [L1 / LCPO](https://huggingface.co/papers/2503.04697), [BudgetThinker](https://huggingface.co/papers/2508.17196), [e1](https://huggingface.co/papers/2510.27042) 및 [LASER-DE](https://huggingface.co/papers/2505.15612) | 토큰 예산 또는 상대 예산 \\(r \in [0.2,1]\\) | 예산을 조건으로 한 GRPO | 정확한 길이 또는 최대 길이(L1), 이차 페널티(BudgetThinker), hard 임계값(e1) 또는 단계별 보상(LASER-DE). |

</details>

이러한 방법 대부분은 추론 수준 전반에서 공동 학습을 수행하지만, 보상 함수는 서로 다릅니다. 일부는 출력이 지나치게 짧아지는 현상를 방지하기 위해 효율성 보상에 상한을 적용합니다. 다른 방법은 각 추론 수준에 맞게 길이 보상을 조정합니다.

Nibbling은 모델이 입력을 더 효율적으로 살펴보도록 유도하기 위해 입력 토큰도 계산합니다. ERNIE와 ORBIT를 포함한 일부 방법은 가장 높은 추론 수준에서 길이 페널티를 생략합니다. DeepSeek-V4.1-Flash, MiniMax-M4, Nibbling을 포함한 다른 방법은 추론 수준이 증가할수록 감소하는 작은 페널티를 적용합니다. 어느 경우든 모델은 가장 높은 추론 수준에서 추론할 여지가 더 많습니다.

## 기준선 {#section-4}

RL 단계에서는 계속 GRPO를 사용했으며, 간단한 기준선에서 시작했습니다. [UltraTerminal](https://huggingface.co/datasets/harness-hub/UltraTerminal)의 고난도 하위 집합에 있는 447개 과제를 각각 세 가지 추론 수준에 복제했습니다.

GRPO 단계에서 모델은 동일한 과제를 `low`, `high`, `xhigh`에서 실행합니다. 각 추론 수준에는 롤아웃이라고 부르는 자체 시도 그룹이 있습니다. 그림 3에서 보듯이 각 그룹 내 롤아웃을 비교하고, 세 손실값의 평균을 하나의 업데이트에 사용합니다.

<div style="width: 100%; max-width: 860px; height: max(485px, calc(775px - 55vw));">
<iframe src="https://harness-hub-harness-adapters-figures.static.hf.space/multi-effort-grpo.html" title="One GRPO 학습 단계 for the same task at low, high and xhigh reasoning effort" width="100%" height="100%" frameborder="0" sandbox="allow-scripts" loading="lazy"></iframe>
</div>

*[그림 3](https://huggingface.co/buckets/huggingface/harness-adapters-blog-assets/resolve/qwen4-harness-adapters/multi-effort-grpo.png). 각 추론 수준은 손실의 3분의 1을 기여합니다.*

모든 추론 수준에서 동일한 도구 호출 예산을 사용합니다. 길이 페널티는 첫 번째 토큰부터 선형으로 증가하며 `low`, `high`, `xhigh`에서 각각 8k, 16k, 32k 토큰에서 상한에 도달합니다.

\\(E\\)를 세 추론 수준의 집합이라고 하겠습니다. \\(e \in E\\)에 대해 평균을 취하면 최종 손실은 다음과 같습니다.

$$
\mathcal{L}_{\mathrm{multi}}(\theta)
= \frac{1}{3} \sum_{e \in E} \mathcal{L}_{\mathrm{GRPO}}^{(e)}(\theta).
$$

<details>
<summary>추론 수준별 GRPO 손실 펼치기</summary>

\\(\mathcal{D}_e\\)에서 샘플링한 과제 \\(x\\)에 대해 이전 정책은 추론 수준 \\(e\\)에서 \\(G\\)개의 롤아웃으로 구성된 그룹 하나를 생성합니다. 각 롤아웃의 어드밴티지 \\(\hat{A}_i^{(e)}\\)는 해당 그룹의 다른 롤아웃을 기준으로 계산합니다.

$$
y_1,\ldots,y_G \sim \pi_{\mathrm{old}}(\cdot \mid x,e)
$$

토큰 중요도 비율는 앞선 토큰이 주어졌을 때 현재 정책과 이전 정책이 동일한 토큰에 부여하는 확률을 비교합니다.

$$
\rho_{i,t}(\theta) =
\frac{\pi_\theta(y_{i,t} \mid x,e,y_{i,\lt t})}
{\pi_{\mathrm{old}}(y_{i,t} \mid x,e,y_{i,\lt t})}
$$

\\(\rho = \rho_{i,t}(\theta)\\) 및 \\(A = \hat{A}_i^{(e)}\\)라고 쓰면, 한 토큰에 대한 클리핑된 목적 함수는 다음과 같습니다.

$$
s_{i,t} = \min\bigl(\rho A,\ \mathrm{clip}(\rho,1-\varepsilon,1+\varepsilon) A\bigr).
$$

각 롤아웃의 토큰에 대해 평균을 낸 다음 그룹에 대해 다시 평균을 냅니다. 기댓값은 과제와 샘플링된 롤아웃에 대한 것입니다.

$$
\mathcal{L}_{\mathrm{GRPO}}^{(e)}(\theta)
= -\mathbb{E}\left[
\frac{1}{G} \sum_{i=1}^{G}
\frac{1}{|y_i|} \sum_{t=1}^{|y_i|} s_{i,t}
\right].
$$

</details>

기준선은 기본 GRPO 어드밴티지 정규화를 사용합니다. 그룹의 평균 보상을 각 보상에서 빼고, 그 결과를 그룹의 표준편차로 나눕니다.

## 관련 문헌에서 영감을 얻은 변형 {#section-5}

해결된 과제에서 기준선의 `high` 출력 길이는 `low`에 가까워지기 시작했습니다. [Baidu ERNIE](https://huggingface.co/papers/2611.32131)와 [ORBIT](https://huggingface.co/papers/2601.08310)에서도 비슷한 현상을 보고했습니다. 어드밴티지 계산, 길이 페널티, 학습 과제의 혼합을 변경해 보았습니다.

### 기본 GRPO 정규화 제거

고정된 프롬프트와 추론 수준 \\((x,e)\\)에 대해 샘플링된 \\(G\\)개로 구성된 롤아웃 그룹에서 표준 GRPO는 보상 \\(r_i\\)와 그룹 평균 \\(\bar r\\)로 롤아웃 \\(i\\)의 어드밴티지를 계산합니다.

$$
\hat{A}_i = \frac{r_i-\bar r}{\mathrm{std}(r)+\varepsilon},
\qquad \bar r = \frac{1}{G}\sum_{j=1}^{G} r_j
$$

검증기는 통과한 롤아웃에 1, 실패한 롤아웃에 0의 점수 \\(v_i\\)를 부여합니다. 올바른 롤아웃에는 추론 수준에 따라 달라지는 길이 항과 더 적은 도구를 사용한 경우의 추가 보상을 추가합니다. 이 두 항을 합친 효율 조정항 \\(b_i\\)는 정답 보상에 비해 작습니다.

$$
b_i = \alpha_{\mathrm{len}} s_{\mathrm{len}}(y_i;e)

+ \alpha_{\mathrm{tool}} s_{\mathrm{tool}}(y_i)
$$

$$
r_i = v_i(1+b_i)
$$

그룹의 모든 롤아웃이 과제를 해결하면 어떻게 될까요? 모든 롤아웃은 동일한 정답 보상 1을 얻습니다. 평균을 뺄 때 이 상수는 상쇄되며 표준편차에는 영향을 주지 않습니다.

$$
r_i-\bar r = b_i-\bar b, \qquad
\mathrm{std}(r) = \mathrm{std}(b)
$$

이 항들을 GRPO 어드밴티지에 대입하면 \\(\mathrm{std}(b) \gg \varepsilon\\)일 때 다음 근사를 얻습니다.

$$
\hat A_i^{\mathrm{GRPO}}
= \frac{b_i-\bar b}{\mathrm{std}(b)+\varepsilon}
\approx \frac{b_i-\bar b}{\mathrm{std}(b)}
$$

[Baidu ERNIE, Proposition 4.1](https://huggingface.co/papers/2611.32131)에서 분석한 것처럼, 이는 모든 롤아웃이 통과하는 그룹에서 두 가지 실패 모드를 만듭니다.

1. **작은 효율성 차이가 증폭됩니다.** 통과와 실패가 모두 있는 그룹에서는 보상의 표준편차가 0.50일 수 있습니다. 그러면 0.02의 효율성 차이는 어드밴티지에 약 0.04만큼 반영됩니다. 모든 롤아웃이 통과하여 표준편차가 0.02로 떨어지면 같은 차이가 약 1로 증폭됩니다. 이는 일반적인 통과/실패 신호만큼 큽니다.
2. **페널티가 추론 수준 의존성을 잃습니다.** 길이 페널티는 `high`에서 `low`의 절반 속도로 증가합니다. 길이가 \\(b_i\\)를 지배할 때 동일한 계수가 \\((b_i-\bar b)/\mathrm{std}(b)\\)의 분자와 분모를 모두 조정하므로 상쇄됩니다. 모든 시도에서 과제를 해결하는 그룹이 늘어날수록 `high`도 `low`만큼 출력 길이를 줄이라는 압력을 받습니다.

분모에서 표준편차를 제거하면(`scale_rewards="none"`) Dr. GRPO 실행에서 사용한 평균 중심화 어드밴티지를 얻습니다. 모든 롤아웃이 통과할 때 이는 다음과 같이 단순화됩니다.

$$
\hat A_i^{\mathrm{Dr.\,GRPO}} = r_i-\bar r = b_i-\bar b.
$$

정답 보상 항은 여전히 상쇄되지만 \\(b_i-\bar b\\)는 원래 스케일을 유지합니다. 따라서 `high`에서 더 완만한 길이 페널티를 보존합니다. 그림 4는 동일한 롤아웃에 대해 두 계산을 비교합니다.

<div style="width: 100%; max-width: 860px; height: max(505px, calc(790px - 55vw));">
<iframe src="https://harness-hub-harness-adapters-figures.static.hf.space/std-inflation.html" title="Standard GRPO and mean-centered advantages for mixed and all-correct groups" width="100%" height="100%" frameborder="0" sandbox="allow-scripts" loading="lazy"></iframe>
</div>

*[그림 4](https://huggingface.co/buckets/huggingface/harness-adapters-blog-assets/resolve/qwen4-harness-adapters/std-inflation.png). 혼합 그룹에서 모든 롤아웃이 통과하는 그룹으로 전환하여 정규화가 어드밴티지를 어떻게 바꾸는지 확인하세요.*

### 각 추론 수준에 맞게 길이 페널티 조정

일부 방법은 길이 페널티에 하한을 둡니다. 해당 임계값 아래에서는 답변을 줄여도 추가 보상을 얻지 못합니다. 이는 모델이 지나치게 짧은 답변을 생성하는 것을 방지할 수 있습니다.

기준선 페널티는 8k, 16k, 32k 토큰 상한까지 선형으로 증가합니다. 또한 각 추론 수준에서 베이스 모델이 해결한 과제에 사용한 토큰 수의 중앙값을 기준으로 한 상한도 테스트했습니다.

### `xhigh`에서 작은 페널티 유지

`xhigh`에서도 일부 효율성 향상을 얻고자 했습니다. DeepSeek-V4.1-Flash, MiniMax-M4, Nibbling을 따라 모든 추론 수준에 길이 페널티를 유지하되 추론 수준이 증가할수록 가중치를 줄였습니다.

Dr. GRPO 실행(J1)에서는 그룹의 다른 통과 롤아웃을 기준으로 출력 토큰 \\(T_i\\)와 도구 호출 \\(N_i\\)를 모두 측정했습니다. \\(P\\)를 통과 롤아웃의 집합이라고 하겠습니다. 각 측정값의 25번째 백분위수와 토큰 및 도구 호출 예산 \\(L_e\\), \\(B_e\\)를 기준으로 초과분에만 페널티를 적용했습니다. 여기서 \\([z]_+ = \max(0,z)\\)입니다.

$$
g_i =
\frac{[T_i-Q_{0.25}(T_P)]_+}{L_e}

+ \frac{[N_i-Q_{0.25}(N_P)]_+}{B_e}
$$

통과 롤아웃이 두 개 이상인 그룹에서 통과 롤아웃에만 페널티를 적용했습니다.

$$
r_i = v_i - \mathbb{1}[v_i=1]\,\mathbb{1}[|P|\ge 2]\,
\min(0.6,k_e g_i)
$$

\\(k_e\\)는 `low`, `high`, `xhigh`에 대해 각각 0.4, 0.1, 0.03으로 설정했습니다. 0.6의 상한은 통과가 항상 실패보다 높은 보상을 받도록 합니다. 그런 다음 표준편차로 나누지 않고 보상을 중심화했습니다.

### 모델이 항상 해결하는 과제의 비율 제한

모든 롤아웃이 통과하면 보상의 차이는 효율성에서만 발생합니다. 필터링한 실행에서는 특정 추론 수준에서 베이스 모델이 세 번 모두 성공한 과제를 모두 제거하고, 한 번도 해결하지 못한 과제는 10%만 유지했습니다. J1에서는 쉬운 과제의 답변을 줄일 작은 동기를 모델에 남겨두기 위해 항상 해결된 과제의 5%를 다시 포함했습니다.

### 실험 요약

표 2는 이러한 변경 사항을 어떻게 조합했는지 보여줍니다. 슬래시로 구분된 값은 순서대로 `low`, `high`, `xhigh`에 해당합니다.

| 실행 | 어드밴티지 | 길이 페널티 및 도구 사용 보상 | 하한 | 과제 |
|---|---|---|---|---|
| 기준선 | 표준 GRPO | \\(L_e\\) = 8k / 16k / 32k인 길이 페널티 \\(0.2\min(1,T/L_e)\\). Tool 추가 보상 \\(0.2\max(0,1-N/30)\\). | 없음 | 세 추론 수준 모두에서 447개 전체 과제 |
| 필터링한 데이터 + 조정한 보상 | 표준 GRPO | 베이스 모델 중앙값 8,192 / 12,288 / 24,576 토큰과 14 / 15 / 21 도구 호출을 사용한 동일한 형식 | 없음 | 항상 해결된 과제를 제거하고 한 번도 해결되지 않은 과제의 10% 유지 |
| 필터링한 데이터 + 하한이 있는 보상 | 표준 GRPO | 조정한 보상와 동일 | `high`에서 8,192 토큰, `xhigh`에서 12,288 토큰 | 동일한 필터링 데이터 |
| Dr. GRPO (J1) | 평균 중심화 | 0.4 / 0.1 / 0.03 가중치의 group-relative 페널티, 0.6에서 상한 적용 | 통과 롤아웃의 25번째 백분위수 | 필터링 데이터 + 항상 해결된 과제의 5% |
| J1c | 평균 중심화 | J1과 동일 | J1과 동일 | 학습 단계 150에서 180까지 항상 해결된 과제의 40%로 J1 재개 |

## 최종 결과 {#section-6}

각 실행이 모델의 답변을 얼마나 줄였는지, 그리고 과제를 계속 해결했는지를 확인하기 위해 Pi에서 종단 간 평가를 수행하여 학습 신호를 비교했습니다.

### 평가 설정

후보 체크포인트와 베이스 모델을 Pi를 통해 Terminal-Bench 2.1(89개 과제, 시도당 4시간) 및 SWE-bench Pro의 고난도 하위 집합(51개 과제, 시도당 2시간)에서 실행했습니다. 에이전트 시간 초과은 실패로 계산했습니다. `low`, `high`, `xhigh`에서 과제당 세 번 시도했으며 평균 해결률(avg@3)을 보고합니다.

두 모델 모두에 대해 평가된 과제에서 정확도를 비교했습니다. [공개된 체크포인트](https://huggingface.co/harness-hub/Qwen4-35B-A3B-pi-adapted#results)의 경우 Terminal-Bench 과제 89개 중 86개와 SWE-bench Pro 과제 51개 전체가 해당합니다. 비용 측면에서는 두 모델이 동일한 추론 수준에서 모두 해결한 과제에 대해 성공한 시도 한 번당 출력 토큰과 도구 호출을 비교했습니다.

### 학습 신호

기준선의 출력은 모든 추론 수준에서 짧아졌습니다. 학습 단계 1–20과 학습 단계 101–120을 비교하면 롤아웃당 평균 출력 토큰은 `low`에서 8.9k에서 6.7k로(−25%), `high`에서 10.3k에서 8.4k로(−19%), `xhigh`에서 18.8k에서 16.2k로(−14%) 감소했습니다. 추론 수준 간 순서는 유지되었습니다. 그러나 학습 단계 150에서는 `high`와 `low`의 10단계 평균이 각각 6.5k와 6.4k 토큰이었습니다. 이것이 정확도에 어떤 영향을 주었는지 확인하고자 했습니다.

같은 기간에 모든 롤아웃이 동일한 보상을 얻은 그룹의 비율은 31%에서 40%로 증가했습니다. 이러한 그룹은 기울기에 기여하지 않습니다. 모든 롤아웃이 통과하지만 보상이 여전히 다른 그룹에서는 표준편차로 나누는 과정이 작은 길이 차이를 증폭할 수 있습니다.

Dr. GRPO 실행(J1)에서는 같은 두 구간 동안 출력 길이가 거의 변하지 않았습니다. `low`에서는 7.9k에서 7.6k로, `high`에서는 9.8k에서 9.5k로 줄었고, `xhigh`에서는 16.0k로 유지되었습니다. 해결률은 56%에서 57%로 증가했습니다. 평균 중심화, 추론 수준별 가중치, 그룹의 제25백분위수를 초과할 때만 시작하는 페널티를 사용하자 답변을 줄일 동기가 거의 남지 않았습니다. 그림 5는 두 실행이 어떻게 달라졌는지 보여줍니다.

<div style="width: 100%; max-width: 860px; height: max(540px, calc(845px - 55vw));">
<iframe src="https://harness-hub-harness-adapters-figures.static.hf.space/training-signals.html" title="Output length by reasoning level and share of equal-reward groups over 150 training steps" width="100%" height="100%" frameborder="0" sandbox="allow-scripts" loading="lazy"></iframe>
</div>

*[그림 5](https://huggingface.co/buckets/huggingface/harness-adapters-blog-assets/resolve/qwen4-harness-adapters/training-signals.png). 곡선은 기준선과 J1의 10단계 이동 평균을 보여줍니다. 수직선은 학습 단계 140을 표시합니다.*

### 각 실행의 최적 체크포인트

표 3은 베이스 모델 대비 avg@3의 변화를 퍼센트포인트로, 그리고 성공한 시도 한 번당 출력 토큰의 평균 변화율을 함께 보여줍니다. 각 벤치마크의 세 점수는 `low` / `high` / `xhigh` 순서입니다.

| 실행 및 체크포인트 | Terminal-Bench 2.1 | SWE-bench Pro Hard | avg@3 평균 변화 | 출력 토큰 |
|---|---|---|---:|---:|
| **기준선, 학습 단계 140** | −4.5 / +1.4 / +1.6 | −1.0 / 0.0 / 0.0 | **−0.4** | **−19%** |
| 필터링한 데이터 + 조정한 보상, 학습 단계 150 | +5.2 / +3.3 / −0.2 | +7.2 / +5.9 / −3.9 | +2.9 | −7% |
| 필터링한 데이터 + 하한이 있는 보상, 학습 단계 100 | −0.8 / +1.4 / −0.6 | +3.9 / +4.6 / +1.6 | +1.7 | −6% |
| J1c, 학습 단계 180 | 0.0 / +5.2 / +2.4 | +2.9 / +1.3 / −2.9 | +1.5 | −5% |

정확도에서 가장 좋은 결과를 낸 실행이 가장 적은 토큰을 절약했습니다. 항상 해결된 과제를 필터링하고, 페널티 적용에 하한을 두고, 분모에서 표준편차를 제거하자 모두 길이를 줄이도록 유도하는 신호가 약해졌습니다. 이러한 실행은 SWE-bench Pro에서 `low`와 `high`의 점수를 몇 점 높였지만 출력 토큰은 5–7%만 줄였습니다.

`xhigh`에서는 모든 실행이 베이스 모델에서 약 4점 이내에 머물렀습니다. 학습 단계 140의 기준선은 표 3에서 여섯 가지 설정 모두에서 베이스 모델보다 출력 토큰을 적게 사용하고 도구 호출도 적게 수행한 유일한 체크포인트였습니다.

### 학습 단계 140을 선택한 이유

표 4는 기준선 실행에서 정확도와 출력 길이의 관계가 어떻게 변했는지 보여줍니다.

| 기준선 체크포인트 | avg@3 평균 변화(점) | 성공한 시도 한 번당 출력 토큰 |
|---|---:|---:|
| 학습 단계 100 | +0.7 | −12% |
| 학습 단계 120 | −12.8 | −28% |
| **학습 단계 140** | **−0.4** | **−19%** |
| 학습 단계 150 | −1.0 (`low`의 Terminal-Bench만 부분적으로 평가됨) | 약 −21% |

학습 단계 120에서 모델은 베이스 모델보다 성공한 시도 한 번당 출력 토큰을 28% 적게 사용했지만 평균 점수는 12.8점 하락했습니다. 학습 단계 140에서는 격차가 0.4점으로 줄었고, 모델은 여전히 토큰을 19% 적게 사용했습니다. 학습 단계 150은 조금 더 절약했지만, 낮은 추론 수준에서 SWE-bench Pro 점수는 베이스 모델보다 7.8점 낮았습니다.

두 벤치마크의 각 추론 수준에서 학습 단계 140이 베이스 모델보다 성공한 시도 한 번당 출력 토큰 수와 도구 호출 횟수가 모두 적었기 때문에 이를 선택했습니다. 정확도 차이에 대한 95% 부트스트랩 신뢰 구간은 여섯 비교 모두에서 0을 포함했습니다. 가장 큰 하락은 낮은 추론 수준의 Terminal-Bench 2.1에서 나타났습니다(−4.5점, 95% 신뢰 구간 −10.7~+1.9).

동일한 추론 수준에서 두 모델이 모두 해결한 과제에 대한 [최종 쌍별 평가](https://huggingface.co/harness-hub/Qwen4-35B-A3B-pi-adapted#results)에서는 Terminal-Bench 2.1에서 성공한 시도 한 번당 출력 토큰이 9–11%, SWE-bench Pro에서는 19–33% 적었습니다.

출시 전에 요청이 의도한 모델에 도달했는지, 그리고 채점 결과가 시도 기록과 일치하는지 확인했습니다. SWE-bench Pro에서 정답 유출의 증거는 발견하지 못했습니다. Terminal-Bench에서는 베이스 모델과 어댑터 적용 모델 모두 일부 과제에서 공개된 풀이를 조회했습니다. 해당 과제를 제거해도 결과 변화는 1 퍼센트포인트 미만이었습니다.

## 결론 {#section-7}

세 추론 수준 모두를 위한 하나의 Qwen4 어댑터를 학습하기 위해 각 추론 수준에서 동일한 RL 과제를 실행하고, GRPO 손실을 별도로 계산한 다음 평균을 냈습니다.

우리의 과제 혼합과 약 150회의 최적화 단계에서는 가장 단순한 레시피가 정확도와 토큰 절약 사이에서 가장 좋은 균형을 보였습니다. 출력 길이를 일관되게 줄이려면 충분히 강한 길이 페널티가 필요했다고 생각합니다. 해결된 과제를 혼합에 포함하고, 기본 GRPO 정규화를 유지하며, 첫 번째 토큰부터 페널티를 적용한 것이 이 신호를 보존하는 데 도움이 되었습니다.

간단한 기준선에서 시작하고 각 변경 사항을 종단 간 벤치마크에서 테스트하세요. 이 경우 학습 곡선만으로는 모델이 동일한 과제를 계속 해결하고 있는지 알 수 없었습니다. 각 추론 수준에서 체크포인트를 비교하여 [학습 단계 140](https://huggingface.co/harness-hub/Qwen4-35B-A3B-pi-adapted)을 선택했습니다.
