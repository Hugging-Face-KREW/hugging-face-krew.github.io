---
layout: post
title: "스웜, 솔로, 메시지보드, 아티팩토리: 스웜이 대화하도록 하면 언제 도움이 될까?"
author: dailybot
categories: [Translation, HuggingFace]
thumbnail: /blog/assets/training-swarms-part-2/thumbnail.png
image: assets/images/blog/posts/2026-12-11-training-swarms-part-2/thumbnail.png
authors:
  - user: burtenshaw
  - user: kashif
slug: "training-swarms-part-2"
source_url: "https://huggingface.co/blog/training-swarms-part-2"
source_published_date: "2026-12-11"
source_published_at: "2026-12-11T00:00:00+00:00"
locale: "ko"
deduplicate_title: true
translation_status: "draft"
translator: "openai"
description: "동일한 토큰 예산에서 에이전트 팀의 소통이 독립 시도 투표와 pass@n을 이기는지 평가 사다리로 측정하고, HiddenBench와 노트북 실습(60개 질문)에서 facts-only 메시지 보드의 효과를 검증합니다. 분할된 단서와 공유된 단서 모두에서 보드가 independent vote를 앞섰습니다."
---

* TOC
{:toc}
<!--toc-->
_이 글은 Hugging Face 블로그의 [Swarms, Solos, Messageboards, and Artifactory: When does it help to let a swarm talk?](https://huggingface.co/blog/training-swarms-part-2)를 한국어로 번역한 글입니다._

<!-- Source: https://huggingface.co/blog/training-swarms-part-2 -->

---

<!--
Review instructions:
- Verify the Korean translation against the source post.
- Preserve technical meaning, code blocks, links, headings, model names, API names, and product names.
-->

# 스웜, 솔로, 메시지보드, 아티팩토리: 스웜이 대화하도록 하면 언제 도움이 될까?

*스크래치부터 Agent Swarms를 구축하는 방법을 다루는 블로그 시리즈의 2부입니다. [1부 읽기](https://huggingface.co/blog/training-swarms#our-first-experiment-four-agents-ordering-numbers).*

이 시리즈에서는 멀티 에이전트 시스템에서 협력하도록 에이전트를 학습시키고자 합니다. 로컬에서, 저렴하게 진행해 재미있게 해보려 합니다! 1부에서는 네 개의 소형 에이전트가 각각 숫자 하나를 받고, 학습을 통해 숫자를 공유한 뒤 정렬된 목록을 반환하도록 했습니다. 이는 소형 모델도 의사소통을 학습할 수 있음을 보여주지만, 과제 자체는 다소 인위적입니다. 어떤 단일 에이전트도 네 숫자를 모두 볼 수 없었으므로 팀과 비교할 단일 에이전트 기준선이 없었습니다. 이에 이 시리즈가 계속 던지는 질문이 남습니다. 에이전트가 소통하면 도움이 될까요, 아니면 연산만 더 사용한 것일까요?

1부에서는 각 에이전트가 다른 에이전트에게 필요한 정보를 가지고 있었습니다. 여기서는 소통에 토큰을 쓰는 것이 언제 가치가 있는지 묻습니다. 동일한 생성 예산에서 정보를 공유하면 더 나은 답을 얻을 수 있을까요? 동일한 답변 품질을 달성할 때는 더 빠르게 도달할 수 있을까요? 먼저 노트북에서 첫 번째 질문을 살펴봅니다. 단서를 에이전트 간에 나눈 경우와 모든 에이전트가 모든 단서를 볼 수 있는 경우에 동일한 질문을 실행합니다.

## 멀티 에이전트 시스템에는 무엇을 기대해야 할까? {#section-1}

에이전트들이 함께 더 어려운 과제를 풀거나, 같은 과제를 더 빠르게 풀기를 바랍니다. 이 도식은 모든 설정에서 동일한 모델을 사용할 때 어떤 모습이 될 수 있는지를 보여줍니다. 위쪽일수록 해결한 과제가 많다는 뜻입니다. 왼쪽일수록 답변까지 걸리는 시간이 짧다는 뜻입니다.

<iframe src="https://huggingface-training-swarms-part-2-figures.static.hf.space/quality-latency.html" title="Illustrative comparison of answer quality and time" width="100%" height="560" frameborder="0" sandbox="allow-scripts" referrerpolicy="same-origin" loading="lazy"></iframe>

이 도식에서 팀은 유용한 단서를 공유하면서 위로 이동하고, 작업을 병렬로 수행하면서 왼쪽으로 이동합니다. 실제로는 절약한 시간이 조정에 든 시간을 넘어야 합니다. 과제를 수행하는 **solo** 에이전트, 더 느린 **serial solo**, 향상되지만 더 느린 **independent vote of 4 agents**, 그리고 더 향상되고 더 빠른 **communicating team**이 있습니다.

소통이 더하는 가치를 측정하려면 동일한 토큰 예산에서 팀과 독립 에이전트를 비교합니다. 속도를 측정하려면 각 설정이 동일한 solve rate에 도달하는 데 걸리는 시간을 비교합니다.

## 스웜의 기준선은 무엇일까? {#section-2}

*[Recursive Collective Intelligence: Emergence on an Equal-Budget Ladder in Multi-Agent LLM Systems](https://huggingface.co/papers/2611.32606)*의 평가 사다리를 사용하겠습니다. 이 사다리는 동일한 비용에서 소통하는 에이전트가 독립적인 시도보다 나은 성능을 내는 시점을 테스트합니다.

같은 질문에 동일한 토큰 예산을 사용하는 세 가지 방법을 비교합니다. **Serial solo**는 한 에이전트에 전체 예산을 제공합니다. **independent vote**는 예산을 네 에이전트에 나누고 가장 많이 나온 답을 선택합니다. **communicating team**은 투표 전에 메시지 보드를 추가합니다. 질문당 4,096개의 생성 토큰을 사용하면 다음과 같습니다.

| **시스템** | **4,096개 토큰으로 얻는 것** |
| --- | --- |
| Serial solo (Solo) | 한 솔버에게 전체 할당량을 주어 문제를 풀고 답을 제출하게 합니다. |
| Independent vote (maj@4) | 네 개의 복사본에 각각 최대 1,024토큰을 제공합니다. 각자의 작업은 비공개로 유지하고, 사전에 정한 동점 규칙에 따라 가장 빈번한 최종 답을 선택합니다. |
| Communicating Team (Team@4) | 동일한 네 개의 복사본에 같은 총 할당량을 제공합니다. 이들은 일부 예산을 메시지 작성에 사용하고, 다른 에이전트가 보낸 내용을 읽은 다음, 동일한 투표 규칙에 따라 답을 제출할 수 있습니다. |

네 에이전트가 어떤 질문에 독립적으로 답해 **B, A, A, A**를 제시했는데 정답이 B라고 해봅시다. 한 에이전트는 혼자서 정답을 맞혔지만, 다수결은 A를 선택합니다. 에이전트들이 대화할 수 있다면 B를 선택한 에이전트가 자신의 답을 뒷받침하는 근거를 공유할 수 있습니다. 다른 두 에이전트가 B로 바꾸면 팀은 정답을 맞힙니다. 우리는 **근거를 공유하는 것이 독립적인 시도에 투표하는 것보다 더 나은 답으로 이어지는 빈도**를 측정하고자 합니다.

| **지표** | **읽는 방법** |
| --- | --- |
| **Solo accuracy (pass@1)** | 독립적인 한 번의 시도가 맞힌 질문의 비율입니다. |
| **Majority vote (Maj@n)** | 가장 많이 나온 독립 답변이 맞힌 질문의 비율입니다. |
| **pass@n** | n번의 독립적인 시도 중 하나 이상이 정답인 질문의 비율입니다. 네 번 중 단 한 번만 정답이어도 pass@4에서는 해당 질문을 성공으로 계산합니다. |
| **Matched budget** | 스웜이 생성한 토큰으로 구매할 수 있는 독립적인 시도의 수입니다. 이 수가 vote 및 pass@n 기준선을 정합니다. |
| **Margin** | 일치하는 예산에서의 스웜 정확도에서 pass@n을 뺀 값입니다. 양수 마진은 스웜이 더 많은 질문을 해결했다는 뜻입니다. |

평가 사다리는 각 단계에서 기준을 높입니다. **level 1**에서는 스웜이 일반적인 독립 시도 하나를 능가합니다. **level 2**에서는 토큰으로 구매할 수 있는 만큼의 독립 시도에서 나온 투표를 능가합니다. **level 3**에서는 동일한 비용의 **pass@n**을 능가합니다. Pass@n은 독립 그룹의 답 중 *하나라도* 정답이면 해당 그룹을 성공으로 인정합니다. 정답 키를 사용하면 사후에 이를 계산할 수 있습니다. 이 기준을 넘는 팀은 독립 답변 중에서 잘 고르는 것 이상의 일을 할 수 있습니다.

<figure class="image text-center">
  <img class="mx-auto" src="https://huggingface.co/buckets/huggingface/training-swarms-blog-assets/resolve/part-2/evaluation-ladder.png" alt="Three levels of collective intelligence, from beating a single independent attempt to beating the vote and pass@n at the matched budget" width="100%">
  <figcaption>동일 예산 평가 사다리. <a href="https://huggingface.co/papers/2611.32606">He et al., Figure 2</a>.</figcaption>
</figure>

예를 들어 일반적인 solo 시도 여섯 번과 같은 수의 토큰을 생성하는 팀은 maj@6 및 pass@6과 맞서게 됩니다. 아래의 실용 예제에서는 Serial solo가 한 번의 시도로 전체 팀 생성 상한을 사용합니다. 네 개의 독립 답변에서 pass@4를 계산하여 정답이 얼마나 자주 존재했는지 확인합니다.

Select@4는 네 번의 독립 시도를 사용하는 또 다른 방법입니다. 별도의 모델 호출이 네 답변을 읽고 하나를 선택합니다. Pass@4는 동일한 답변들에서 완벽한 선택기가 성공할 수 있는 빈도를 알려줍니다. 노트북 실험에서는 independent vote를 사용합니다. 특히 답변이 너무 달라 투표할 수 없는 경우 Select@4는 향후 실행을 위한 유용한 기준선입니다.

## 에이전트는 어떻게 소통할 수 있을까? {#section-3}

네 에이전트가 어떻게 결정을 내리는지 살펴보기 위해 HiddenBench를 사용합니다. 네 에이전트 모두 그럴듯하지만 틀린 답을 가리키는 단서를 받고, 각자 서로 다른 비공개 증거에서 시작합니다. 한 대피 장소 문제에서 shared-context 프로토콜은 에이전트가 댓글로 사실을 공유하도록 합니다. 한 에이전트는 세 에이전트가 독립적으로 Lunar Base를 선택했다고 보고합니다. 모든 사실을 가진 에이전트조차 그 흐름을 따르고, 네 에이전트 모두 오답을 냅니다. fact forwarding을 추가하면 한 에이전트가 정리된 착륙 패드에 관한 단서를 전달하고, 해당 실행에서는 네 에이전트 모두 정답을 냅니다. [He et al., Figure 6(b)](https://huggingface.co/papers/2611.32606)

아래 그림은 각 소통 프로토콜의 정확도 마진을 보여줍니다. 각 프로토콜은 서로 다른 수의 completion token을 사용하므로 각자 고유한 pass@n 기준값을 적용받습니다.

<figure class="image text-center">
  <img class="mx-auto" src="https://huggingface.co/buckets/huggingface/training-swarms-blog-assets/resolve/part-2/hiddenbench-protocols.png" alt="HiddenBench accuracy margins over token-matched pass@n for debate and evidence-sharing protocols, with 95% intervals" width="75%">
  <figcaption>HiddenBench 소통 프로토콜. <a href="https://huggingface.co/papers/2611.32606">He et al., Figure 5(b)</a>.</figcaption>
</figure>

이러한 결정 전반에서 에이전트가 메시지를 보내는 일반적인 블랙보드는 **36.9%**를 기록했습니다. 이는 independent vote를 능가하기에 충분했습니다. 여러 에이전트가 같은 미끼 답을 선택하면 예상보다 훨씬 쉬운 상대가 됩니다. fact-forwarding 프로토콜에서는 사실이 나뉘어 있다고 알려주고 각자 자신의 근거를 전달하도록 했습니다. 이들은 **95.9%**를 기록했으며, 독립적인 pass@n보다 약 31 percentage points 높았고, 독립 시도 6.2회의 equivalent를 사용했습니다. 일반 보드는 8.6을 사용했습니다. 또 다른 비교 기준으로, 동일한 예산에서 *모든* 사실을 제공받은 단일 에이전트는 94.2%를 기록했습니다.

[Table 2](https://huggingface.co/papers/2611.32606). 소통 프로토콜별 HiddenBench 결과

| 프로토콜 | 정확도 | n<sub>B</sub> | 마진 | 레벨 |
| --- | ---: | ---: | ---: | ---: |
| *토론: 구성원이 답변과 근거를 교환* |  |  |  |  |
| Blackboard | 0.369 | 8.6 | −0.331 | 2 |
| Debate, 2 rounds | 0.688 | 8.8 | −0.015 | 2 |
| Debate, 3 rounds + hint | 0.841 | 11.1 | +0.109 | 3 |
| *근거: 구성원이 자신의 사실을 전달* |  |  |  |  |
| Shared context | 0.881 | 7.9 | +0.190 | 3 |
| Fact forwarding | 0.959 | 6.2 | +0.310 | 3 |
| Shared context + forwarding | **0.972** | 6.0 | **+0.328** | 3 |
| *전체 정보를 가진 에이전트, 동일 예산* | *0.942* |  |  |  |

**facts-only blackboard**는 소프트웨어에서 이 규칙을 강제합니다. 에이전트는 근거 한 줄을 공유 보드에 복사할 수 있습니다. 추천을 추가하면 호스트가 게시물을 거부합니다. 에이전트는 여전히 비공개로 Lunar Base를 주장하는 데 토큰을 사용할 수 있습니다. 보드는 그 주장이 다른 세 에이전트의 컨텍스트에 들어가지 않도록 하며, 각 에이전트가 같은 잘못된 단서를 따라 더 많은 토큰을 쓰는 일을 막습니다.

## 한 에이전트가 문제를 풀 수 있을 때 무엇이 달라질까? {#section-4}

여러 에이전트에게 같은 어려운 과학 질문을 주면 동일한 단서는 덜 유용해집니다. He et al.이 에이전트 모두에게 같은 정보를 제공한 여섯 개 벤치마크에서 테스트한 결과, debate, shared blackboard, coordinator agent는 모두 Qwen3.5-9B의 token-matched vote 이하의 점수를 기록했습니다.

DocSweep에서는 모든 에이전트가 같은 문서를 열 수 있었지만, 답에 필요한 사실이 한 에이전트가 제한 시간 안에 읽을 수 있는 것보다 많은 문서에 분산되어 있었습니다. 팀은 서로 다른 독자에게 서로 다른 문서를 할당한 다음, 조사 결과를 하나의 답으로 결합했습니다. 일치하는 생성 예산에서 pass@n을 능가했습니다. 다시 말해 독립 실행 중 하나라도 정답을 만들었을 때 정답 키로 이를 선택한다고 해도, 독립 실행이 다룰 수 있는 것보다 팀이 더 많은 질문에 정답으로 답했습니다. [DocSweep results and setup, Section 5.2](https://huggingface.co/papers/2611.32606)

He et al.은 자체 그룹 대화의 턴으로 9B 모델도 학습시켰습니다. 한 번 생성한 뒤에는 solo 에이전트가 동일한 점수를 기록했습니다. 그러나 두 생성 방식 모두 혼자서 풀 수 있었던 질문에서는 사실이 분할되었을 때 학습된 팀이 17.7 percentage points 향상되었습니다. 다른 에이전트를 활용하는 능력이 좋아진 것입니다.

답을 기다리는 상황에서는 정확도만으로 결정할 수 없습니다. General Reasoning의 예비 Avalon-M1 보고서에서는 AIME 2026을 푸는 한 에이전트가 최대 8명의 채용 인력을 둔 조직만큼 많은 output token으로 사고할 수 있었습니다. 두 방식 모두 **96.7%**에 도달했습니다. [General Reasoning](https://www.gr.inc/releases/avalon-m1)은 가장 긴 종속 작업 체인의 토큰과 도구 사용 시간을 반영해 실행을 재생함으로써 latency를 추정합니다.

<figure class="image text-center">
  <img class="mx-auto" src="https://huggingface.co/buckets/huggingface/training-swarms-blog-assets/resolve/part-2/avalon-aime.png" alt="AIME 2026 accuracy versus derived latency for a single agent, extended thinking, and an organisation with up to eight hires" width="75%">
  <figcaption>예비 Avalon-M1 릴리스의 AIME 2026. <a href="https://www.gr.inc/avalonm1.pdf#page=21">General Reasoning, Figure 6</a>.</figcaption>
</figure>

일반적인 Solo 실행은 약 5분 만에 끝났지만 점수는 더 낮았습니다. Serial solo는 조직의 토큰 예산을 사용해 약 32분이 걸렸습니다. 조직은 약 10분 만에 동일한 점수에 도달했습니다. 이 속도 향상 중 소통에서 비롯된 부분을 확인하려면 병렬로 실행되는 독립 에이전트와 결과를 선택하는 데 필요한 시간도 함께 비교해야 합니다.

같은 스웜에 대해 두 가지 질문을 할 수 있습니다. 각 설정에 같은 생성 예산을 주고 어느 쪽이 더 나은 답을 내는지 봅니다. 그런 다음 각 설정에 동일한 제한 시간을 주고 어느 정도의 품질에 도달하는지 확인합니다. 두 번째 비교는 척도로 평가하는 과제에도 적용할 수 있습니다. 코드가 통과한 테스트의 비율로 평가된다면 Serial solo, Select@4, Team@4가 동일한 점수에 도달하는 데 각각 얼마나 걸리는지 비교할 수 있습니다. 파생 latency를 계산할 때는 최종 선택 단계를 포함해 가장 긴 종속 작업 체인을 셉니다.

모든 에이전트가 같은 정보에서 시작하더라도 작업하면서 서로 다른 것을 발견할 수 있습니다. 한 에이전트가 변경을 시도해 개선을 측정하면 다른 에이전트가 자신의 해법에서 이를 테스트할 수 있습니다. 실패한 실험은 팀원이 같은 실험을 반복하지 않도록 해줍니다. 각 제출물을 자동으로 평가할 수 있는 과제에서는 동일한 에이전트 수와 동일한 제한 시간을 사용해 독립 에이전트의 최선 결과와 여러 소규모 팀의 최선 결과를 비교할 수 있습니다. 요컨대 이는 같은 시간 동안 공유가 결과를 개선하는지 보여줍니다.

## 실습: 노트북에서 스웜 실행 {#section-5}

이를 제대로 이해하기 위해 노트북에서 작은 스웜을 실행하고 평가해봅시다. 하나의 로컬 모델을 사용해 Serial solo, independent vote, 그리고 투표 전에 단서를 공유하는 Team@4를 비교합니다. 먼저 질문 하나를 실행한 다음, 에이전트가 게시한 단서를 확인하고 이를 읽은 것이 팀의 답을 바꾸었는지 살펴봅니다.

### 1. 설정하고 질문 하나 실행

먼저 uv와 llama.cpp를 설치합니다. macOS에서는 Homebrew를 사용하세요.

```bash
brew install uv llama.cpp
```


Linux에서는 [uv 설치 가이드](https://docs.astral.sh/uv/getting-started/installation/)와 [llama.cpp 설치 가이드](https://github.com/ggml-org/llama.cpp/blob/master/docs/install.md)를 따르세요. Windows에서는 uv 가이드를 따르고 Winget으로 llama.cpp를 설치하세요. [llama.cpp Windows 설치 가이드](https://github.com/ggml-org/llama.cpp/blob/master/docs/install.md#winget-windows)를 참조하세요. 새 터미널을 열고 `uv` 및 `llama-server`가 PATH에 있는지 확인합니다. 이 실습에서는 로컬 모델을 시작하기 위해 `llama-server`를 직접 호출합니다.

```powershell
winget install llama.cpp
```


Hugging Face CLI를 설치한 다음 [public Hugging Face bucket](https://huggingface.co/buckets/burtenshaw/training-swarms)에서 스크립트와 기록된 결과를 가져옵니다. 로그인하지 않고도 다운로드할 수 있습니다. 이 명령은 macOS, Linux 또는 Windows PowerShell의 터미널에서 작동합니다.

```bash
uv tool install --upgrade huggingface_hub
hf buckets sync hf://buckets/burtenshaw/training-swarms/part-02 ./swarm-evaluation
cd swarm-evaluation
```


빠른 확인을 실행합니다. 처음 사용할 때 고정된 2.50 GB 모델과 벤치마크를 다운로드합니다. 스크립트는 로컬 모델 서버를 시작하고 실행이 끝나면 종료합니다.

```bash
uv run exercise.py --quick
```


스크립트는 개발 질문 하나를 64-token cap에서 두 번 실행합니다. 한 번은 단서를 분할하고, 한 번은 단서를 공유합니다. 터미널에 결과가 출력됩니다. 점수는 `swarm-results/dev/summary.json`, 단서와 답변은 `swarm-results/dev/records.jsonl`를 확인하세요.

### 2. 에이전트가 공유한 내용 확인

실습 폴더에서 `messageboard.py`를 실행하면 두 경우의 공유 단서, 개별 답변, 최종 투표를 출력합니다.

```bash
uv run messageboard.py
```


independent vote부터 시작합니다. 잘못된 답을 골랐지만 네 에이전트 중 하나가 정답을 맞혔다면 `pass@4`는 `True`입니다. 그런 다음 `swarm`와 `hidden_board`를 비교합니다. 둘 다 게시할 단서를 선택하는 데 토큰을 사용하지만, 투표 전에 보드를 읽는 것은 `swarm`뿐입니다. 보드를 읽은 것이 답을 바꾸었나요?

### 3. 전체 60개 질문 실행

보유한 60개 질문 전체에서 두 예산을 모두 실행하려면 플래그를 생략합니다. 초기 다운로드를 제외하면 64 GB M3 Max에서 약 40분이 걸렸습니다.

```bash
uv run exercise.py
```


모델을 로드하지 않고 저장된 응답을 살펴보려면 bucket에서 가져온 복사본을 다시 평가합니다.

```bash
python3 summarize.py results/heldout --output replay.json
```


### 4. 그림 재현

실습 폴더에서 [figure script](https://huggingface.co/buckets/burtenshaw/training-swarms/resolve/part-02/generate_figures.py)를 실행하면 저장된 결과를 바탕으로 score heatmap과 paired-interval plot을 그립니다. 두 PNG는 `figures/`에 기록됩니다.

```bash
uv run generate_figures.py
```


직접 실행한 결과를 그리려면 `uv run generate_figures.py --summary swarm-results/heldout/summary.json`를 사용합니다.

### 비교 방식

하나의 4-bit [Qwen3-4B-Instruct-2507](https://huggingface.co/unsloth/Qwen3-4B-Instruct-2507-GGUF/tree/a06e946bb6b655725eafa393f4a9745d460374c9) 모델을 사용했습니다. 각 에이전트는 고유한 컨텍스트를 가졌습니다. HiddenBench 질문 1–5는 개발용으로 남겨두고 나머지 60개를 paired test로 사용했습니다. 모든 시스템은 같은 질문에서 동일하게 섞인 선택지를 보았습니다. 호스트는 채점을 위해 정답 키를 보관했습니다.

Serial solo는 전체 token cap을 사용하는 에이전트 하나로 구성됩니다. 증거가 분할된 경우에는 공유 단서와 한 좌석에 할당된 비공개 단서를 보았으며, 질문마다 좌석을 바꿨습니다. 네 에이전트 설정에서는 각 구성원이 자신의 좌석에 해당하는 단서를 보았습니다. 증거가 공유된 경우에는 Serial solo도 네 에이전트 각각과 마찬가지로 모든 단서를 한 번에 보았습니다. 두 버전을 64- 및 128-token cap에서 실행했습니다. 네 에이전트 설정에서는 cap을 동일하게 나눴습니다.

각 솔버는 문자를 선택하기 전에 비공개로 사고할 수 있었습니다. communicating team에서는 에이전트가 어떤 사실을 전달할지 결정해야 했습니다. 각 에이전트는 볼 수 있는 단서의 이름을 말하거나 pass하기 위해 최대 네 개의 generated token을 사용할 수 있었습니다. 호스트는 원문을 보드에 복사하고, 중복을 제거했으며, 해당 에이전트의 packet에 없는 내용은 거부했습니다. 그런 다음 각 에이전트는 남은 할당량을 사용해 사고하고 투표했습니다. seeded tie rule은 모든 팀에서 동일했습니다.

**hidden-board control**도 실행했습니다. 동일한 forwarding 결정을 사용하고 그 토큰을 비용으로 계산한 다음, 각 에이전트가 자신이 보내려 했던 내용을 기억하도록 했습니다. 전달된 보드는 숨긴 채 비공개 추론을 다시 실행하고 재투표했습니다. 이 두 팀을 비교하면 팀원이 메시지를 *읽음*으로써 얻은 것이 무엇인지 테스트할 수 있습니다. 보드가 보이는 경우와 independent vote를 비교하면 전체 교환이 비용만큼 가치 있었는지 테스트할 수 있습니다.

### 소통은 무엇을 달성했을까?

각 항목은 동일한 60개 질문 중 해결한 질문의 수입니다. 차트에서는 Serial solo를 Solo로 표시합니다. Pass@4는 구성원 중 누구라도 정답을 선택하면 independent team을 성공으로 인정합니다. 7,200개의 모든 model call이 완료되었고, 3,120개의 모든 최종 답변은 유효한 선택지였습니다.

<iframe src="https://huggingface-training-swarms-part-2-figures.static.hf.space/heldout-scores.html" title="Held-out HiddenBench scores by system, token cap, and evidence setting" width="100%" height="500" frameborder="0" sandbox="allow-scripts" referrerpolicy="same-origin" loading="lazy"></iframe>

**split evidence**에서는 더 큰 cap에서 보드가 vote를 10개 질문 차이로 앞섰습니다. vote가 놓친 15개를 되찾았고, vote가 맞힌 5개는 놓쳤습니다. 이는 16.7 percentage points의 향상이며, paired 95% interval은 +3.3에서 +30.0이었습니다. 에이전트가 올바른 정보를 반영하고 오해를 유도하는 단서를 무시할 가능성이 더 높았음을 보여줍니다.

**shared evidence**에서는 모든 보드가 새로운 사실을 하나도 전달하지 않았습니다. 그럼에도 팀은 어느 cap에서든 29개 질문을 해결했으며, 이는 independent vote보다 11개 많습니다. 128-token cap에서 Serial solo는 모든 단서를 보고 24개 질문을 해결했습니다. independent vote 대비 보드의 향상은 18.3 points였고, paired 95% interval은 +6.7에서 +30.0이었습니다. 보드를 숨기자 점수가 29에서 17로 감소했습니다. 이는 에이전트가 사실을 바탕으로 자신의 컨텍스트를 업데이트했을 가능성도 높았음을 보여줍니다.

<iframe src="https://huggingface-training-swarms-part-2-figures.static.hf.space/paired-intervals.html" title="Paired accuracy differences with 95% intervals" width="100%" height="790" frameborder="0" sandbox="allow-scripts" referrerpolicy="same-origin" loading="lazy"></iframe>

보드가 보이는 경우 더 큰 cap에서 split facts의 independent pass@4와 동률을 이뤘고(각각 22개), shared facts에서는 이를 넘어섰습니다(29 대 21). 분할된 단서에서는 forwarding이 에이전트에 새로운 정보를 제공할 수 있었습니다. 공유된 단서에서는 에이전트가 이미 알고 있던 사실에 다시 주의를 기울이게 할 수 있었습니다.

노트북 실행에서는 처음부터 끝까지 같은 model weights를 사용했습니다. 팀이 협력을 학습할 수 있는지 테스트하려면 자체 대화의 성공 trace로 fine-tuning하기 전과 후에 Team@4를 실행할 수 있습니다. 그런 다음 동일한 과제의 solo trace로 학습한 checkpoint와 비교합니다. 이를 통해 팀 경험에 대한 학습이 에이전트의 협업 방식을 개선하는지 확인할 수 있습니다.

## 결론 {#section-6}

HiddenBench에서 facts-only board는 모두가 같은 단서에서 시작했을 때도 네 에이전트가 동일한 generation cap에서 independent voting을 능가하도록 도왔습니다. 공유는 빠진 사실을 가져오거나 간과한 단서를 다시 주목하게 할 수 있습니다. 다음으로는 성공적인 팀 대화에 대한 학습이 새로운 과제에서 협력을 개선하는지 테스트할 예정입니다.
