---
layout: post
title: "SmolSwarm: 자기 증류를 통한 협업 학습"
author: dailybot
categories: [Translation, HuggingFace]
thumbnail: /blog/assets/smolswarm/thumbnail.png
image: assets/images/blog/posts/2026-12-17-smolswarm/thumbnail.png
authors:
  - user: loubnabnl
  - user: lewtun
  - user: edbeeching
  - user: cmpatino
  - user: aminediroHF
  - user: lvwerra
slug: "smolswarm"
source_url: "https://huggingface.co/blog/smolswarm"
source_published_date: "2026-12-17"
source_published_at: "2026-12-17T00:00:00+00:00"
locale: "ko"
translation_status: "draft"
translator: "openai"
---

* TOC
{:toc}
<!--toc-->
_이 글은 Hugging Face 블로그의 [SmolSwarm: learning to collaborate through self-distillation](https://huggingface.co/blog/smolswarm)를 한국어로 번역한 글입니다._

<!-- Source: https://huggingface.co/blog/smolswarm -->

---

<!--
Review instructions:
- Verify the Korean translation against the source post.
- Preserve technical meaning, code blocks, links, headings, model names, API names, and product names.
-->

# SmolSwarm: 자기 증류를 통한 협업 학습

> *간단한 학습 레시피만으로 오픈 모델을 효과적인 팀원으로 만들 수 있으며, 더 큰 스웜과 비슷한 성능을 훨씬 적은 토큰으로 달성할 수 있음을 보입니다.*

에이전트 스웜에서는 여러 에이전트가 공통의 목표를 향해 병렬로 작업하며, 서로 다른 접근법을 탐색하고 서로의 발견을 발전시킵니다. 이를 통해 스웜은 복잡한 문제를 더 빠르게 해결할 수 있지만, 소비되는 토큰 수는 빠르게 늘어날 수 있습니다. 예를 들어 [PyBot](https://huggingface.co/spaces/HuggingFaceSwarms/scaling-swarms)을 구축하는 데 에이전트 1,000개가 거의 5,000억 개의 토큰을 사용했습니다. PyBot은 순수 Python 챗봇으로, 일상적인 대화에서 SmolLM-360M에 필적하는 성능을 보였습니다. 정말 많은 토큰입니다! 이 규모에서는 토큰 효율성이 중요한 문제로 떠오릅니다. **에이전트 수를 늘려 달성하는 성과 중 얼마나 많은 부분을 에이전트가 더 효과적으로 협업하도록 학습시켜 달성할 수 있을까요?**

이 질문을 조사하기 위해 메시지 보드를 통해 에이전트가 협업하도록 학습하는 간단한 오픈 레시피인 **SmolSwarm**을 개발했습니다. Qwen3.5-9B를 자체적으로 성공한 협업 사례에 대해 미세 조정했습니다. 이는 자기 증류의 간단한 형태이며, 이렇게 얻은 모델을 최대 16개 에이전트로 구성된 스웜에서 두 가지 수학 벤치마크를 사용해 평가했습니다.

<iframe src="https://huggingfaceswarms-smol-swarm-figures.static.hf.space/hero-scaling-curves-static.html" title="AoPS Bench accuracy by swarm size and derived latency" width="100%" height="312" frameborder="0" sandbox="allow-scripts" referrerpolicy="same-origin" loading="lazy"></iframe>

### 핵심 결과

- **자기 증류는 더 작은 스웜의 토큰 효율성을 높입니다.** 후학습된 에이전트 4개로 구성된 팀은 기본 모델 에이전트 16개로 구성된 팀과 비슷한 accuracy를 달성하면서도 훨씬 적은 토큰을 소비합니다.
- **작게 학습하고 크게 스웜을 구성할 수 있습니다.** 4개 에이전트 팀만으로 학습했음에도 자기 증류의 이점은 에이전트 16개로 확장할 때까지 유지됩니다. 가장 어려운 AoPS 문제에서는 학습된 모델과 기본 모델 사이의 격차가 11.2 percentage points까지 커집니다.
- **협업은 accuracy–latency 절충 관계를 개선합니다.** 협업하는 에이전트 4개는 동일한 token budget이 주어졌을 때 단일 에이전트보다 높은 성능을 보이며, 두 벤치마크 모두에서 derived latency를 2.4× 이상 단축합니다.
- **더 뛰어난 문제 해결자가 반드시 더 뛰어난 팀원인 것은 아닙니다.** 개별 해답으로 미세 조정하면 solo accuracy는 향상되지만 팀 성능은 저하됩니다. 협업 trajectory로 학습하면 두 성능이 모두 향상됩니다.

다른 사람들이 자신의 스웜을 쉽게 학습할 수 있도록 SmolSwarm의 전체 레시피를 오픈 소스로 공개합니다. 여기에는 다음이 포함됩니다.

- [**SmolSwarm-9B**](https://huggingface.co/HuggingFaceSwarms/SmolSwarm-9B): 멀티 에이전트 협업에 최적화한 Qwen3.5-9B의 자기 증류 버전입니다.
- [**Training datasets**](https://huggingface.co/collections/HuggingFaceSwarms/smolswarm): 성공적인 스웜 협업에서 수집한 선별된 trajectory를 포함합니다.
- [**Training and evaluation code**](https://github.com/huggingface/smol-swarm): 데이터 생성과 필터링부터 후학습 및 평가까지 전체 레시피를 다룹니다.
- [**Pi Swarm**](https://github.com/huggingface/pi-swarm): 터미널에서 직접 자신의 에이전트 스웜을 실행할 수 있는 Pi 확장입니다.

이 레시피를 수학에 적용해 테스트했지만, 본질적으로 수학에만 해당하는 것은 아닙니다. 원칙적으로 에이전트가 협업할 수 있고 해답을 검증할 수 있는 모든 작업에 적용할 수 있습니다. **그렇다면 자신만의 스웜은 어떻게 학습시킬 수 있을까요?**

## 개별 추론에서 집단 추론으로 {#section-1}

어려운 문제에 직면했을 때 추가 inference compute를 사용하는 방법은 여러 가지입니다. 단일 에이전트가 더 오래 생각하게 하거나, 여러 개의 독립적인 해답을 샘플링해 다수결을 취하거나, 여러 에이전트가 함께 작업하며 발견한 내용을 공유하도록 할 수 있습니다.

마지막 접근법은 에이전트가 병렬로 작업하면서 서로의 발견으로부터 이점을 얻을 수 있다는 점에서 특히 매력적입니다. 하지만 새로운 과제도 생깁니다. 에이전트는 무엇을, 언제, 어떻게 전달할지 결정해야 하며 팀원의 정보를 어떻게 반영할지도 판단해야 합니다.

이를 실제로 어떻게 구현하는지 살펴보기 위해 Qwen3.5-9B 에이전트 4개로 구성된 팀이 수학 문제를 해결하는 과정을 따라가 보겠습니다. 스웜은 PyBot을 위해 개발한 동일한 오픈 소스 프레임워크인 [Legion](https://github.com/huggingface/legion)을 사용해 실행합니다. 각 에이전트는 동일한 문제, 자체 격리된 Python 환경, 공유 메시지 보드에 대한 접근 권한을 받습니다. **계층 구조나 미리 정해진 역할 분담은 없습니다.** 에이전트는 문제에 접근하는 방법, 팀원에게 공유할 내용, 학습한 내용을 바탕으로 답을 수정할지 여부를 스스로 결정합니다.

<iframe src="https://huggingfaceswarms-smol-swarm-figures.static.hf.space/clean-replay.html" title="A team of four Qwen3.5-9B agents collaborating on competition math problems" width="100%" height="610" frameborder="0" sandbox="allow-scripts" referrerpolicy="same-origin" loading="lazy"></iframe>

하지만 오늘날의 오픈 모델은 대부분 solo agent로 학습됩니다. 이런 협업은 별도의 설정 없이 얼마나 자주 나타날까요? 또한 단일 에이전트가 더 오래 생각하도록 하는 것보다 inference compute를 더 잘 활용하는 방법인지 어떻게 알 수 있을까요? [Avalon-M1](https://www.gr.inc/releases/avalon-m1)과 [s³](https://scalingswarms.com/) 같은 최근 연구는 에이전트가 집단 보상을 활용한 강화 학습을 통해 조정하는 방법을 학습할 수 있음을 보여주었습니다. 우리는 훨씬 더 간단한 접근법으로 얼마나 나아갈 수 있을지 궁금했습니다. 바로 **모델 자체의 성공적인 협업에서 학습하는 것**입니다.

학습 레시피를 살펴보기 전에, 먼저 협업이 실제로 이점을 제공하는지 측정하는 방법을 정립해 보겠습니다.

## 협업 평가 {#section-2}

스웜을 평가할 때의 과제는 단순히 더 많은 inference compute를 사용하는 데서 오는 이점과 협업의 이점을 분리하는 것입니다. 결국 에이전트 4개가 독립적으로 작업하면 단 한 번도 메시지를 주고받지 않더라도 문제를 해결할 기회가 4번 주어집니다.

[Recursive Collective Intelligence](https://arxiv.org/abs/2611.32606)와 [Avalon-M1](https://www.gr.inc/releases/avalon-m1)을 따라, inference budget을 사용하는 세 가지 전략(확장된 추론, 독립 샘플링, 협업 추론)을 세 가지 측면에서 비교합니다. accuracy, token efficiency, latency입니다.

| Group | Metric | Budget | 측정 대상 |
| --- | --- | --- | --- |
| Single agent | **Solo** | 1 agent | 혼자 작업하는 에이전트 1개의 평균 accuracy |
| Single agent | **Serial solo** | Full team (sequential) | 한 번의 실행에서 팀 전체의 결합 token budget을 부여받은 단일 에이전트 |
| k independent agents | **Vote@k** | Full team (parallel) | 서로 통신하지 않는 k회 실행에 대한 다수결 |
| Swarm (k teammates) | **Team@k** | Full team (parallel) | 공유 보드에서 협업하는 k개 에이전트의 평균 accuracy |

주요 metric은 **Team@k**로, 크기 *k*인 팀에서 개별 에이전트들의 평균 accuracy입니다. 각 에이전트는 다수결이나 외부 선택기 없이 자신의 최종 답을 제출합니다. 이를 통해 팀원과의 상호작용을 통해 에이전트가 더 나은 문제 해결자가 되는지 측정할 수 있습니다.

### Token efficiency와 latency

두 전략이 동일한 수의 토큰을 소비하더라도 답에 도달하는 데 걸리는 시간은 크게 다를 수 있습니다. 예를 들어 에이전트 4개가 각각 10,000개의 토큰을 병렬로 생성하면, 원칙적으로 40,000개의 토큰을 순차적으로 생성하는 단일 에이전트보다 4배 빠르게 완료할 수 있습니다.

<iframe src="https://huggingfaceswarms-smol-swarm-figures.static.hf.space/derived-latency.html" title="derived latency" width="100%" height="310" frameborder="0" sandbox="allow-scripts" referrerpolicy="same-origin" loading="lazy"></iframe>

위의 예에서 볼 수 있듯이 병렬화로 인한 speedup은 작업 중 얼마나 많은 부분을 독립적으로 수행할 수 있는지에 따라 달라집니다. 팀원의 결과를 기다려야 하는 에이전트는 순차적 의존성을 만들어 잠재적인 speedup을 줄입니다. 따라서 inference efficiency를 나타내는 상호 보완적인 두 가지 측정값을 추적합니다.

- **Total output tokens.** 작업 전체에서 모든 에이전트가 생성한 토큰을 합산하며, 통신에 사용된 토큰도 포함합니다. token-matched baseline에서는 단일 에이전트 또는 여러 독립 에이전트에 동일한 aggregate output token budget을 할당합니다.

- **Derived latency.** [Avalon-M1](https://arxiv.org/html/2611.32539v1#A3.SS2)을 따라 각 스웜의 실행을 prefill 초당 15,000토큰, decode 초당 50토큰이라는 고정 inference speed로 재생하며, tool call의 측정된 실행 시간은 그대로 유지합니다. 각 에이전트는 자체 clock을 가지며, 팀원으로부터 메시지를 받을 때까지 독립적으로 진행됩니다. 스웜의 latency는 모든 에이전트에서 의존적인 작업이 이어지는 가장 긴 chain으로 정의합니다.

이를 통해 serving load와 request queueing의 변동과 무관하게 inference 전략을 비교할 수 있습니다.

### 협업 dynamics

accuracy만으로는 에이전트가 어떻게 협업하는지 거의 알 수 없습니다. 스웜이 정답에 도달한 이유가 구성원들이 서로의 발견을 발전시켰기 때문일 수도 있고, 아무 말 없이 독립적으로 같은 문제를 해결했기 때문일 수도 있습니다.

협업이 학습 중 어떻게 나타나고 발전하는지 더 잘 이해하기 위해 공유 메시지 보드에서 다음과 같은 여러 행동을 추적합니다.

- **Messages per team.** 에이전트는 얼마나 자주 소통하는가?
- **Silent agents.** 메시지를 한 번도 게시하지 않는 에이전트의 비율은 얼마인가?
- **Silent teams.** 어떤 에이전트도 메시지를 게시하지 않고 작업을 완료하는 팀의 비율은 얼마인가?
- **Reply rate.** 팀원이 자신을 언급했을 때 에이전트는 얼마나 자주 응답하는가?
- **Coordination share.** 전체 tool call 중 팀원과 소통하는 데 사용되는 비율은 얼마인가?

이러한 metric을 통해 전체 accuracy가 비슷하게 유지되는 경우에도 prompting과 training이 스웜의 행동을 어떻게 변화시키는지 연구할 수 있습니다.

### 벤치마크

문제가 어렵고 답을 쉽게 검증할 수 있으며 training trajectory를 생성하는 비용이 비교적 낮은 경시 수학에 초점을 맞춥니다. 두 가지 벤치마크에서 평가합니다.

- **AoPS Bench.** Nemotron-SFT-Math-v4의 Art of Problem Solving subset에서 가져온 보류된 경시 수학 문제 400개입니다.
- **SmallMath.** MathArena에서 가져온 6개 난이도 수준의 문제 600개로, training distribution을 넘어선 일반화를 측정하는 데 사용합니다.

## smol 모델에 협업을 prompting하기 {#section-3}

스웜을 구축하려던 첫 시도는 다소 허무하게 끝났습니다. Qwen3.5-9B 사본 4개에 공유 메시지 보드를 제공하고 함께 문제를 풀도록 요청한 뒤 기다렸습니다. 실행의 절반 이상에서 어떤 에이전트도 메시지를 단 하나도 게시하지 않았습니다.

instruction tuning 이전 언어 모델 초기와 마찬가지로, 신중한 prompting만으로도 원하는 행동을 상당 부분 끌어낼 수 있으리라 생각했습니다. 그래서 training을 시작하기 전에 더 간단한 질문에 답하고자 했습니다. **prompting만으로 얼마나 나아갈 수 있을까요?**

### solo agent에서 study group으로

먼저 스웜을 study group으로 설정하고, 에이전트가 중간 결과를 공유하고 서로의 작업을 교차 검증하며 답을 제출하기 전에 의견 차이를 해결하도록 장려했습니다.

이 간단한 변경으로 소통이 크게 증가했고 팀 accuracy가 독립적인 다수결보다 훨씬 높아졌습니다. 그러나 여전히 에이전트의 약 절반은 침묵을 지켰고, 다른 에이전트들은 독립적으로 주장을 검증하지 않은 채 팀원의 의견에 너무 쉽게 동의했습니다.

### 독립적인 검증 장려

이러한 실패 양상에 대응하기 위해 에이전트 instructions의 두 구성 요소를 개선했습니다. 공유 팀 prompt(`team.md`)와 에이전트가 작업을 끝내기 전에 멈췄을 때 받는 wake-up prompt(`loop.prompt`)입니다.

다음 세 가지 행동에 집중했습니다.

- **일찍 공유하기.** 긴 계산에 들어가기 전에 초기 접근법을 전달합니다.
- **독립적으로 검증하기.** 동의하기 전에 다른 방법으로 팀원의 주장을 확인합니다.
- **맹목적으로 동의하지 않기.** 팀원이 구체적인 오류를 지적하지 않는 한 자신의 답을 유지합니다.

팀 prompt의 발전 과정은 아래에 나와 있습니다.

<iframe src="https://huggingfaceswarms-smol-swarm-figures.static.hf.space/prompt-compare.html" title="Prompt progression: Minimal, Stage 1, and Stage 2 (final)" width="100%" height="1055" frameborder="0" sandbox="allow-scripts" referrerpolicy="same-origin" loading="lazy"></iframe>

이 두 번의 iteration 동안 silent agent의 비율은 84%에서 37%로 감소했고, 답변을 받은 mention의 비율은 3배 증가했습니다. AoPS Bench의 Team@4 accuracy는 12.6 percentage points 향상되어 독립적인 다수결과 token-matched serial reasoning을 모두 넘어섰습니다.

<iframe src="https://huggingfaceswarms-smol-swarm-figures.static.hf.space/prompt-steering-plots.html" title="Three-stage prompt steering on AoPS benchmark and board collaboration diagnostics" width="100%" height="756" frameborder="0" sandbox="allow-scripts" referrerpolicy="same-origin" loading="lazy"></iframe>

이 최종 prompt를 base model을 사용한 실험을 포함한 이후의 모든 스웜 실험에 사용합니다.

### prompting에서 training으로

Prompt engineering은 특히 유용한 방법을 제공했습니다. 바로 개선하려는 모델 자체를 사용해 성공적인 협업 사례를 생성하는 방법입니다. **이러한 행동을 다시 모델 자체에 증류할 수 있을까요?**

## 성공적인 협업에서 학습하기 {#section-4}

협업을 안정적으로 유도하는 prompt를 확보했으므로 간단한 자기 증류 레시피에 필요한 요소가 모두 갖춰졌습니다. 모델을 팀 단위로 실행하고, 그 결과로 나온 trajectory를 수집한 다음 성공적인 협업 사례에 대해 미세 조정합니다.

<iframe src="https://huggingfaceswarms-smol-swarm-figures.static.hf.space/smolswarm-recipe.html" title="A recipe for training a swarm through self-distillation" width="100%" height="397" frameborder="0" sandbox="allow-scripts" referrerpolicy="same-origin" loading="lazy"></iframe>

어려운 부분은 어떤 trajectory를 유지할지 결정하는 것입니다. 에이전트는 팀원과 전혀 상호작용하지 않고 정답에 도달할 수도 있고, 메시지 보드에서 정답을 단순히 복사할 수도 있습니다. 어느 행동도 모델에게 협업을 가르치는 데 특별히 유용하지 않습니다.

### 스웜 trajectory 생성

NVIDIA의 Nemotron-SFT-Math-v4 dataset에 포함된 Art of Problem Solving(AoPS) subset에서 경시 수학 문제를 가져오는 것으로 시작합니다. 중복, 누락된 그림이나 모호한 문구가 있는 문제를 제거하고 평가 세트를 따로 분리한 뒤 4,703개의 training problem을 확보했습니다.

각 문제에 대해 이전 섹션에서 개발한 prompt를 사용해 Qwen3.5-9B 에이전트 4개로 구성된 스웜을 실행합니다. 각 스웜은 에이전트별 관점에서 하나씩 최대 4개의 training trajectory를 생성하며, 총 18,098개의 trajectory를 얻습니다.

### 좋은 팀원을 만드는 요소

이 trajectory를 세 가지 축으로 필터링합니다.

- **Correctness.** 개별 에이전트와 팀 모두 정답에 도달해야 합니다.
- **Trajectory quality.** 손상된 tool call, 반복적인 loop, 내용 없는 동의, 검증되지 않은 답 변경이 포함된 trajectory와 모델의 context window를 초과하는 trajectory를 버립니다.
- **Collaboration.** 에이전트는 메시지 보드에 답을 공유해야 하며, 스웜에는 직접 답변, mention, 보드를 읽은 후의 답 수정과 같은 팀원 간 상호작용이 최소 한 번 나타나야 합니다.

흥미롭게도 에이전트가 답을 공유하도록 요구하는 것만으로도 정답 trajectory의 약 3분의 1이 제거됩니다. prompt를 개선한 뒤에도 많은 에이전트는 여전히 조용히 문제를 해결하는 것을 선호합니다.

<iframe src="https://huggingfaceswarms-smol-swarm-figures.static.hf.space/filter-demo.html" title="SFT trace filtering animation" width="100%" height="433" frameborder="0" sandbox="allow-scripts" referrerpolicy="same-origin" loading="lazy"></iframe>

그 결과 **FineSwarms-Math**를 얻었습니다. 이는 1,953개의 고유 문제와 102.4 million tokens를 포괄하는 4,119개의 trajectory dataset입니다.

### 자기 증류

그런 다음 [TRL](https://github.com/huggingface/trl)을 사용해 이 trajectory에 대해 Qwen3.5-9B를 미세 조정합니다. 각 training example은 단일 에이전트의 관점에서 상호작용을 담습니다. 해당 에이전트 자신의 응답에 대해서만 loss를 계산하고 tool output과 팀원의 메시지는 masking합니다.

이 구분은 중요합니다. 모델이 팀원이 공유한 정보에 응답하는 방법을 학습하되, 팀원의 기여는 환경의 일부로 취급하기를 원합니다. 주요 hyperparameter는 다음과 같습니다.

| Training parameter | Value |
| --- | --- |
| Base model | Qwen3.5-9B |
| Training method | Full-parameter SFT |
| Training trajectories | 4,119 |
| Total tokens | 102.4M |
| Tokens contributing to the loss | 52.6M |
| Learning rate | 1 × 10⁻⁵ |
| Learning rate schedule | Cosine |
| Effective batch size | 32 |
| Epochs | 3 |
| Context length | 131,072 |
| Hardware | 1 × NVIDIA B300 |
| Training time | ~13 hours |

## 결과 {#section-5}

자체 생성한 4,119개의 trajectory에 대해 training하면 얼마나 달라질까요? 두 가지 경시 수학 벤치마크에서 SmolSwarm-9B와 base model인 Qwen3.5-9B를 평가했으며, 에이전트 수와 inference budget 사용 방식 모두를 달리했습니다.

### 자기 증류로 스웜의 효율성 향상

이 글의 시작 부분에서 제기한 질문으로 돌아가 보겠습니다. 에이전트 수를 늘려 달성하는 성과 중 얼마나 많은 부분을 에이전트가 더 효과적으로 협업하도록 training함으로써 달성할 수 있을까요?

AoPS Bench에서 SmolSwarm-9B 에이전트 4개는 문제당 평균 75,600개의 output token을 사용해 76.0% accuracy를 달성했습니다. 이는 약 360,000개의 output token을 소비하는 base-model 에이전트 16개의 74.6%를 넘어서는 수치이며, output token이 4.8× 감소한 것입니다(도입부의 figure 참조).

자기 증류의 이점은 training distribution을 넘어 확장됩니다. AoPS 문제만 사용해 학습했음에도 SmolSwarm-9B의 SmallMath Team@4 accuracy는 80.5%에서 85.2%로 향상되었으며, derived latency는 사실상 변하지 않았습니다.

<iframe src="https://huggingfaceswarms-smol-swarm-figures.static.hf.space/sft-vs-base-results.html" title="Qwen3.5-9B vs SmolSwarm-9B Team@4 results" width="100%" height="402" frameborder="0" sandbox="allow-scripts" referrerpolicy="same-origin" loading="lazy"></iframe>

### 작게 학습하고 크게 스웜 구성하기

모든 training trajectory는 에이전트 4개로 구성된 팀에서 생성되었습니다. inference time에 스웜의 크기를 늘리면 어떻게 될까요?

고무적으로도 자기 증류의 이점은 에이전트 8개와 16개로 팀을 확장할 때까지 유지됩니다. AoPS Bench에서 SmolSwarm-9B는 team size가 커질수록 계속 향상되며 에이전트 16개에서 82% 이상의 accuracy에 도달합니다.

하지만 이러한 aggregate score는 흥미로운 패턴을 가립니다. 성능 향상이 어디에서 비롯되는지 확인하기 위해 문제 난이도별로 성능을 나누어 살펴봅니다.

<iframe src="https://huggingfaceswarms-smol-swarm-figures.static.hf.space/aops-difficulty-scaling.html" title="AoPS Bench accuracy by difficulty" width="100%" height="322" frameborder="0" sandbox="allow-scripts" referrerpolicy="same-origin" loading="lazy"></iframe>

쉬운 문제에서는 두 모델 모두 빠르게 완벽한 accuracy에 가까워집니다. 그러나 어려운 문제에서는 에이전트를 더 추가할수록 두 모델 간 격차가 커집니다. 에이전트 4개일 때 SmolSwarm-9B는 base model보다 7.8 percentage points 높은 성능을 보입니다. 에이전트 16개에서는 이 격차가 **11.2 percentage points**까지 커집니다.

AoPS 문제만 사용해 학습했음에도 SmallMath에서도 비슷한 패턴을 관찰합니다. 두 모델 모두 가장 쉬운 세 수준에서 거의 완벽한 accuracy를 달성하지만, 자기 증류를 적용하면 가장 어려운 세 수준에서 에이전트 8개 스웜의 accuracy가 7–13 percentage points 향상됩니다.

<iframe src="https://huggingfaceswarms-smol-swarm-figures.static.hf.space/smallmath-difficulty-scaling.html" title="SmallMath accuracy by difficulty" width="100%" height="516" frameborder="0" sandbox="allow-scripts" referrerpolicy="same-origin" loading="lazy"></iframe>

이 결과를 종합하면 **에이전트가 협업하도록 학습하면 inference-time scaling의 수익을 높일 수 있으며**, 특히 어려운 문제에서 그 효과가 두드러진다는 점을 시사합니다.

### 협업은 언제 이점을 제공할까요?

지금까지는 서로 다른 크기의 스웜을 비교했습니다. 하지만 동일한 token budget이 주어진다면 단일 에이전트가 더 오래 생각하게 하는 것과 여러 독립적인 해답을 샘플링하는 것 중 어느 쪽이 더 나을까요?

두 벤치마크 모두에서 소통하는 팀은 독립적인 시도 4회에 대한 다수결보다 일관되게 높은 성능을 보입니다. 또한 팀 전체의 token budget을 부여받은 단일 에이전트보다 높은 성능을 보이면서 답에 도달하는 데 걸리는 시간은 절반 미만입니다.

AoPS Bench에서 협업하는 SmolSwarm-9B 에이전트 4개는 token-matched serial reasoning의 65%와 비교해 76% accuracy를 달성합니다. SmallMath에서는 각각 85.2%와 80.3%입니다.

즉, 협업을 통해 accuracy를 높이면서 동시에 latency를 줄일 수 있습니다.

### 더 나은 문제 해결자가 반드시 더 나은 팀원은 아니다

이 결과에 대한 가능한 대안적 설명이 있습니다. 수천 개의 성공적인 수학 trajectory에 대해 미세 조정함으로써 단순히 더 나은 수학 모델을 학습시킨 것일 수 있습니다. 개별 에이전트가 생성한 해답으로 학습했다면 스웜 성능에서도 비슷한 향상을 볼 수 있었을까요?

이를 확인하기 위해 SmolSwarm-9B와 동일한 training recipe와 문제 pool을 사용해 두 번째 모델인 **Solo-SFT**를 학습했습니다. 이번에는 문제당 4개의 독립적인 해답을 생성하고 동일한 correctness 및 quality filter를 적용했습니다.

그 결과 dataset에는 8,059개의 trajectory와 66 million supervised token이 포함되었으며, Solo-SFT는 SmolSwarm-9B보다 약 25% 더 많은 training token을 사용했습니다.

<iframe src="https://huggingfaceswarms-smol-swarm-figures.static.hf.space/solo-sft-ablation.html" title="Solo SFT ablation on AoPS Bench: accuracy across Solo, Serial solo, and Team@4 alongside Team@4 board communication diagnostics" width="100%" height="384" frameborder="0" sandbox="allow-scripts" referrerpolicy="same-origin" loading="lazy"></iframe>

결과는 놀라웠습니다. Solo-SFT는 개별 accuracy를 50.5%에서 54.2%로 향상시켰지만, 에이전트 4개 팀에서의 성능은 **69.8%에서 60.6%로 하락했습니다**.

메시지 보드를 살펴보면 그 이유를 짐작할 수 있습니다. Solo-SFT 에이전트의 거의 80%는 메시지를 한 번도 게시하지 않았고, 전체 팀의 절반 이상은 단 한 번의 메시지도 주고받지 않은 채 작업을 완료했습니다.

|  | Qwen3.5-9B | Solo-SFT | SmolSwarm-9B |
| --- | --- | --- | --- |
| Solo accuracy | 50.5% | 54.2% | **58.0%** |
| Team@4 accuracy | 69.8% | 60.6% | **76.0%** |
| Silent agents ↓ | 37.2% | 79.1% | **14.8%** |
| Silent teams ↓ | 11.0% | 57.6% | **5.3%** |
| Messages per team | 6.2 | 1.6 | **8.8** |

개별 해답에 대해 미세 조정하면 에이전트가 고립되어 작업하려는 경향이 강화되는 것으로 보입니다. 반면 협업 trajectory로 학습하면 개별 성능과 집단 성능이 모두 향상됩니다.

## 다음 단계는 무엇일까요? {#section-6}

지금까지는 성공적인 팀워크 사례를 보여 주어 에이전트에게 협업을 가르쳤습니다. 팀의 성과에 대해 직접 보상한다면 얼마나 더 발전시킬 수 있을까요?

강화 학습(RL)을 사용해 이 질문을 탐구하기 시작했습니다. [s³](https://scalingswarms.com/)을 따라 SmolSwarm-9B로 policy를 초기화하고, GRPO를 사용해 에이전트 4개로 구성된 팀을 학습합니다. 각 에이전트는 팀의 평균 accuracy에 기반한 동일한 reward를 받습니다. 이를 통해 에이전트는 자신이 이미 문제를 해결했더라도 팀원이 성공하도록 도울 incentive를 얻습니다.

<iframe src="https://huggingfaceswarms-smol-swarm-figures.static.hf.space/rl-reward-curve.html" title="Multi-agent RL reward curve" width="100%" height="444" frameborder="0" sandbox="allow-scripts" referrerpolicy="same-origin" loading="lazy"></iframe>

처음 20 step 동안 평균 reward가 증가한 뒤 training curve는 상당히 평평해졌고 progress가 정체되었습니다. 그러나 초기 checkpoint를 downstream benchmark에서 평가하자 더 흥미로운 모습이 나타났습니다.

<iframe src="https://huggingfaceswarms-smol-swarm-figures.static.hf.space/rl-vs-sft.html" title="Base vs SFT vs RL Team@4 comparison" width="100%" height="404" frameborder="0" sandbox="allow-scripts" referrerpolicy="same-origin" loading="lazy"></iframe>

두 벤치마크 모두에서 team accuracy가 향상되었으며, silent agent는 감소하고 메시지 보드 참여는 증가했습니다.

이는 예비 결과이며, 멀티 에이전트 RL을 효과적으로 확장하는 방법을 계속 탐구하고 있습니다. 계속 지켜봐 주세요!

---
