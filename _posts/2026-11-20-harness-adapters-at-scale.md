---
layout: post
title: "harness adapter 소개: 선호하는 모델을 harness에 맞춰 성능과 비용 개선하기"
author: dailybot
categories: [Translation, HuggingFace]
thumbnail: /blog/assets/harness-adapters-at-scale/thumbnail.png
image: assets/images/blog/posts/2026-11-20-harness-adapters-at-scale/thumbnail.png
authors:
  - user: ybelkada
  - user: burtenshaw
  - user: SaylorTwift
  - user: lysandre
  - user: aminediroHF
  - user: AdithyaSK
  - user: evalstate
  - user: sergiopaniego
  - user: joelniklaus
  - user: lewtun
slug: "harness-adapters-at-scale"
source_url: "https://huggingface.co/blog/harness-adapters-at-scale"
source_published_date: "2026-11-20"
source_published_at: "2026-11-20T00:00:00+00:00"
locale: "ko"
translation_status: "draft"
translator: "openai"
description: "사용하는 agent harness 안에서 RL로 LoRA harness adapter를 학습하면 Qwen3.8-27B의 성능과 효율을 함께 높일 수 있습니다. pi·OpenCode·Hermes Agent별 adapter와 이를 병합한 super-adapter, 재사용 가능한 학습 레시피를 공개합니다."
deduplicate_title: true
---

* TOC
{:toc}
<!--toc-->
_이 글은 Hugging Face 블로그의 [Introducing 하네스 어댑터: adapt your favorite model to your harness to improve performance and cost](https://huggingface.co/blog/harness-adapters-at-scale)를 한국어로 번역한 글입니다._

<!-- Source: https://huggingface.co/blog/harness-adapters-at-scale -->

---

<!--
Review instructions:
- Verify the Korean translation against the source post.
- Preserve technical meaning, code blocks, links, headings, model names, API names, and product names.
-->

# 하네스 어댑터 소개: 선호하는 모델을 하네스에 맞춰 성능과 비용 개선하기

사용자가 선호하는 에이전트 하네스에서 사용자 지정 과제 분포에 대한 RL을 결합하면, 해당 하네스와 과제 분포에 맞춰 더 정확하고 효율적인 모델을 얻을 수 있습니다.

모델은 모든 하네스와 사용자가 수행하는 모든 과제에 완전히 최적화되어 있지 않습니다. 대신 일반적인 성능을 목표로 합니다. 따라서 모델과 하네스를 결합하면 실제로 수행하는 작업에서 성능과 효율성을 충분히 활용하지 못하게 됩니다. RL을 사용하면 사용자 지정 하네스 어댑터를 학습하여, 특정 하네스와 과제 조합에서 모델의 성능을 최대한 끌어낼 수 있습니다.

Qwen3.8-27B를 예로 들어 보겠습니다. pi 하네스에서 Terminal-Bench 2.1 점수는 39%이며 과제당 평균 2.9K 토큰을 사용합니다. 이 가중치를 고정하고 사용자 지정 RL 학습 LoRA 어댑터를 추가하면 평균 토큰 사용량 1.5K로 55% pass@1을 달성할 수 있습니다. 이는 대부분 모델이 추론을 덜 하고, 도구 호출을 줄이며, 첫 시도에 더 잘 수행하기 때문입니다.

이전 작업([multi-harness RL](https://huggingface.co/spaces/FineEnvs/multi-harness-rl), [하네스 어댑터](https://huggingface.co/blog/harness-hub/harness-adapters))에서는 자체 과제 분포에서 자체 하네스 내부에 RL을 적용하면 더 정확하고 효율적인 모델을 얻을 수 있음을 보였습니다. 해당 실험은 데이터 분석 및 코드 구축 과제를 대상으로 했습니다. 여기서는 이 결과가 27B 모델에서도, 더 어려운 실제 소프트웨어 엔지니어링 과제에서도, 그리고 Pi, OpenCode, Hermes Agent라는 세 하네스 전반에서도 유지되는지 살펴보며 한 단계 더 나아가고자 했습니다. 무엇보다도 누구나 자신의 과제, 하네스, 모델 조합에서 재현할 수 있도록 완전히 재사용 가능한 레시피를 공유하고자 했습니다.

## TL;DR {#section-1}

- 에이전트 하네스(pi, Hermes Agent, OpenCode)별로 Qwen3.8-27B용 LoRA 어댑터를 하나씩 학습했으며, 하네스 자체에서 RL을 수행했습니다.
- Datasets, 학습 및 에이전트 롤아웃은 모두 TRL의 `AsyncGRPOTrainer`, OpenEnv, harbor를 사용하는 Jobs를 통해 Hub에서 수행됩니다.
- 각 하네스 어댑터는 두 벤치마크 모두에서 자체 하네스를 사용하는 기본 모델을 성능과 효율성 측면에서 모두 능가합니다.
- 세 LoRA를 하나의 통합 어댑터로 병합했으며, 이 어댑터는 pi, Hermes Agent, OpenCode에서 변경 없이 실행됩니다.
- 모든 산출물(어댑터, GGUF, RL 과제, safeagents 플러그인)는 이 [Hugging Face 컬렉션](https://huggingface.co/collections/harness-hub/qwen38-27b-harness-adapters)에서 확인할 수 있습니다.

## 목차 {#section-2}

* [에이전트 하네스 내부에서 학습하기](#section-3)
* [Hugging Face에서 사용자 지정 RL 과제 생성하기](#section-4)
* [짧은 학습 실행으로 필터 테스트하기](#section-5)
* [더 효율적인 GRPO 학습을 위한 `AsyncGRPOTrainer`](#section-6)
* [학습 설정](#section-7)
* [통합 어댑터: 모든 어댑터를 하나로 병합하기](#section-8)
* [최종 결과](#section-9)
* [미해결 질문: 모델은 실제로 무엇을 학습했는가?](#section-10)
* [맺음말과 향후 방향](#section-11)

## 에이전트 하네스 내부에서 학습하기 {#section-3}

최종 학습에 사용할 하네스 내부에서 모델을 학습하기 위해 [OpenEnv의 Harbor 통합 기능](https://huggingface.co/docs/openenv/environments/harbor)과 [TRL의 OpenEnv](https://huggingface.co/docs/trl/openenv) 가이드를 활용했습니다. 모든 RL 과제에 대해 대상 하네스가 내부에 사전 설치된 즉시 사용 가능한 Docker 이미지를 구축했습니다. 최종 Docker 이미지에는 Pi `1.5.2`, OpenCode `2.2.7`, Hermes Agent `v0.22.6`를 사용합니다. 앞서 언급한 블로그 글의 아래 다이어그램은 전체 절차를 잘 설명합니다.

<iframe src="https://harness-hub-harness-adapters-figures.static.hf.space/loop.html" width="100%" height="520" frameborder="0" sandbox="allow-scripts" referrerpolicy="same-origin"></iframe>

대부분의 RL 프레임워크는 에이전트 루프를 재구현한 것을 학습합니다. 즉 에이전트는 프레임워크 자체의 인터페이스에 맞춰 작성됩니다. 예를 들면 [verl의 AgentLoop](https://verl.readthedocs.io/en/latest/advance/agent_loop.html), [SkyRL-Gym](https://github.com/NovaSky-AI/SkyRL) 환경, [rLLM](https://github.com/rllm-org/rllm)의 에이전트 및 환경 클래스, [slime](https://github.com/THUDM/slime)의 사용자 지정 롤아웃 함수, 또는 자체 Python 에이전트 내부의 [ART](https://github.com/OpenPipe/ART) 클라이언트가 있습니다. 여기서는 하네스가 배포되는 그대로 실행되며, 학습기는 하네스와 vLLM 사이의 프록시가 기록한, 하네스가 실제로 생성한 토큰을 사용해 학습합니다. 최근 작업도 같은 방향으로 나아가고 있습니다. [Agent Lightning v1.0](https://huggingface.co/papers/2608.17528)은 프록시를 통해 배포 시점의 하네스를 루프 안에 유지하며("harnessed agentic RL"), [SkyRL의 Harbor 통합 기능](https://novasky-ai.notion.site/skyrl-harbor)은 Harbor 실행을 대상으로 학습하고 해당 대화 기록을 학습기용 토큰으로 변환합니다.

## Hugging Face에서 사용자 지정 RL 과제 생성하기 {#section-4}

이 레시피를 위해 Hub, OpenEnv, [Repo2RLEnv](https://github.com/huggingface/Repo2RLEnv)를 사용해 에이전트 코딩용 사용자 지정 데이터셋을 만들었습니다. 기존 RL 환경에서 과제를 가져오고, Repo2RLEnv로 과제를 생성하며, OpenEnv로 과제를 검증하고, 표본 추출하는 과정을 하나의 데이터 파이프라인으로 결합했습니다. 이를 통해 Qwen3.8-27B를 에이전트 코딩에 맞게 개선할 수 있는, 검증되고 관련성 높은 최고 품질의 과제 집합을 얻었습니다. 이 절에서는 이를 구축한 방법을 설명하므로, 여러분의 분야에서도 직접 시도해 볼 수 있습니다.

RL 학습에는 에이전트가 시도할 수 있는 과제, 각 시도를 평가하는 검증기, 그리고 검증기가 올바르다는 근거가 필요합니다. 잘못된 답을 받아들이는 검증기는 잘못된 행동을 학습시킵니다. 이미 해결 가능한 과제는 모델에 아무것도 가르치지 못합니다.

이 절에서는 세 가지 출처에서 과제 집합을 구축한 방법을 설명합니다. 두 출처는 Hugging Face Hub에 있고, 세 번째는 Repo2RLEnv의 파이프라인인 Tasksmith로 생성했습니다. 모든 과제는 `openenv validate`를 사용한 적격성 검사와 Qwen3.8-27B 기본 모델을 대상으로 한 동일한 난이도 검사를 통과합니다.

<p align="center">
    <img src="https://huggingface.co/buckets/huggingface/harness-adapters-blog-assets/resolve/images/task-pipeline.png" alt="Task pipeline: Tasksmith, SWE-smith and SWE-Gym sources pass through an eligibility screen, Harbor packaging, openenv validate on Hugging Face Jobs, and a difficulty check with Qwen3.8-27B" width="80%">
</p>

### 세 가지 출처

각 과제는 Terminal-Bench 2.1에서도 사용하는 Harbor 형식을 따릅니다. Hub에서 Harbor 환경을 광범위하게 검색한 결과 약 59,000개의 과제가 나왔지만, 중복 과제, 평가 세트, 학습에 사용하지 말라고 표시된 과제가 포함되어 있었습니다. 이를 학습용으로 구축된 두 Hub 출처로만 줄이고, 세 번째 집합은 직접 생성했습니다.

- SWE-smith([Python](https://huggingface.co/datasets/SWE-bench/SWE-smith-py), [Go](https://huggingface.co/datasets/SWE-bench/SWE-smith-go))는 실제 Python 및 Go 저장소에 버그를 주입합니다. LLM을 이용한 코드 재작성을 사용하거나 연산자를 뒤집는 등의 변형을 적용합니다. 각 버그를 발견하는 테스트가 과제의 테스트가 됩니다. 데이터 규모를 늘려 줍니다.
- [TaskTrove](https://huggingface.co/datasets/open-thoughts/TaskTrove)에서 Harbor 과제로 패키징된 SWE-Gym은 실제 GitHub 이슈와 병합된 수정 사항을 과제로 변환합니다. 실제 환경의 버그를 추가합니다.
- [Tasksmith](https://huggingface.github.io/Repo2RLEnv/pipelines/tasksmith/)는 병합된 풀 리퀘스트에서 과제를 생성합니다. LLM 에이전트가 지시문과 테스트를 작성하고, Tasksmith가 결과를 확인합니다. 기준 해법과 유효한 대안은 통과해야 하며, 수정되지 않은 코드와 오답으로 확인된 풀이는 실패해야 합니다.

대상의 공백을 채우기 위해 Tasksmith를 사용했습니다. 대상 벤치마크(Terminal-Bench 2.1, SWE-bench Pro의 고난도 하위 집합, DeepSWE)가 테스트하는 기술을 매핑한 뒤, HTTP 스트리밍, 파일 시스템 연산, 직렬화와 같은 기술을 실행하는 풀 리퀘스트를 선택했습니다. 병합된 풀 리퀘스트 30개에서 Tasksmith는 10개의 Python 저장소에 대해 검사를 통과한 과제 24개를 생성했으며, 그중 17개는 두 번째 실행에서 통과했습니다. 이 검사는 우리의 검사를 대체하지 않으므로, 해당 과제도 나머지 과제와 동일한 파이프라인을 거칩니다.

### `openenv validate`를 사용한 검증

먼저 메타데이터 검사를 실행합니다. 허용 범위가 넓은 라이선스가 적용된 학습용 분할의 과제만 남깁니다. 중복 과제, 학습에 사용하지 말라고 표시된 과제, 대상 벤치마크에 포함된 253개 과제, 그리고 해당 벤치마크가 사용하는 저장소의 모든 과제를 제거합니다. 그런 다음 모든 과제를 새 실행에서 `openenv validate`의 의미 검증으로 실행했습니다.

- 기준 해법은 최대 보상을 획득합니다(`semantic.oracle_max`).
- 아무것도 하지 않는 경우의 점수는 명확히 더 낮습니다(`semantic.floor_gap`).
- 어떤 검사용 오답도 아무것도 하지 않는 경우보다 높은 점수를 내지 않습니다(`semantic.canary_floor`).
- 기준 해법을 다시 실행하면 동일한 보상을 얻습니다(`runtime.episode_determinism`).

각 실행은 별도의 Hugging Face Job으로 실행했기 때문에 수십 개의 과제를 동시에 검증할 수 있었습니다. `openenv validate`는 모든 Harbor 과제에 대해 동일한 옵션을 제공합니다.

```bash
openenv validate path/to/task --sandbox hf-sandbox
```


Hub 후보 1,127개 중 858개가 통과했습니다. 오답을 이용한 대조 실험를 통해 결함을 발견했으며, 여기에는 불완전한 구현을 받아들인 Tasksmith 과제와 알려진 오답을 받아들인 Terminal-Bench 2.1 검증기(regex-log)가 포함됩니다. 대부분의 실패는 이미지가 시작되지 않는 것과 같은 인프라 문제였습니다. 실패한 과제는 실패한 검사를 기록한 채 탈락 데이터 분할에 남겨 둡니다.

### 기본 모델을 사용한 난이도 확인

유효한 과제라도 아무것도 가르치지 못할 수 있습니다. GRPO(그룹 상대 정책 최적화)는 동일한 과제에 대한 다른 시도와 비교해 각 시도를 평가하므로, 모든 시도가 통과하거나 모두 실패하는 과제는 학습 신호를 제공하지 않습니다. 학습 전에 Qwen3.8-27B가 각 과제를 4번 시도했으며, 저장소별로 과제 6개씩 층화 추출한 표본에 대해서는 8번 시도했습니다.

점수가 산출된 과제 442개 중 Qwen3.8-27B는 151개를 매번 해결했고 120개는 한 번도 해결하지 못했습니다. 때때로만 해결한 171개 과제가 학습 적합 집합을 구성합니다. 아래 그림은 점수가 양쪽 끝에 몰리는 양상과 출처별 차이를 보여 줍니다. 모델은 대부분의 Go 과제를 매번 해결하고, SWE-smith Python 과제의 3분의 1 이상에서는 모든 시도에 실패하며, SWE-Gym 과제의 73%에서는 중간 영역에 해당하는 결과를 냅니다.

<p align="center">
    <img src="https://huggingface.co/buckets/huggingface/harness-adapters-blog-assets/resolve/images/difficulty-check.png" alt="Qwen3.8-27B results on 442 scored tasks, split by attempts solved and by source" width="90%">
</p>

*점수가 산출된 과제 442개에 대한 Qwen3.8-27B 결과. 녹색은 학습 적합 과제, 즉 모델이 일부 시도에서는 해결하지만 모든 시도에서 해결하지는 못하는 과제를 나타냅니다.*

이 예에서는 1,127개 과제를 필터하고 검증하여 최종 데이터셋에 직접 포함한 278개로 줄인 과정을 보여 줍니다. 그런 다음 파이프라인은 남은 탈락한 과제 522개를 Tasksmith로 수정하고 복잡하게 만든 뒤 검증을 반복했습니다.

## 짧은 학습 실행으로 필터 테스트하기 {#section-5}

파이프라인은 두 가지 필터를 적용합니다. 검증은 손상된 과제를 제거하고, 난이도 검사는 기본 모델이 때때로만 해결하는 과제를 남깁니다. 이 절에서는 이러한 필터가 모델이 학습하는 내용을 바꾸는지 테스트합니다. 파이프라인의 서로 다른 단계에 해당하는 과제로 최대 50단계까지 네 번의 짧은 실행을 학습하고, 이를 Terminal-Bench 2.1에서 기본 모델과 비교했습니다.

각 실행은 TRL의 `AsyncGRPOTrainer`를 사용해 32개 과제에서 LoRA와 GRPO로 Qwen3.8-27B를 학습합니다. 네 실행 모두 동일한 에이전트 하네스(OpenCode, 최대 48회의 모델 호출), 동일한 설정, 하나의 8×H200 Hugging Face Job을 사용하며, 보상은 검증기의 통과 또는 실패입니다. 과제 집합은 적용된 필터에 따라 다릅니다.

- **검증 미적용(Unvalidated)**: 통과한 과제 24개와 검증에 실패한 과제 8개.
- **검증 완료(Validated)**: 난이도와 관계없이 선택한 통과 과제 32개.
- **학습 부적합(Unqualified)**: 기본 모델이 항상 해결하거나 한 번도 해결하지 못하는 통과 과제 32개.
- **학습 적합(Qualified)**: 기본 모델이 일부 시도에서 해결하는 통과 과제 32개.

아래 그림은 과제가 모델 학습에 어떤 영향을 미쳤는지 보여 줍니다. 표에는 각 실행의 단계와 평가에 사용하는 체크포인트가 나와 있습니다. 차트는 검증 상태가 서로 다른 과제 하위 집합에서 학습 보상이 어떻게 변하는지 추적합니다.

<iframe src="https://harness-hub-tb21-lift-status.static.hf.space" title="TB2.1 lift experiment status" width="100%" height="760" style="border:0;max-width:880px" loading="lazy"></iframe>

### 데이터셋

`harness-hub/agentic-coding-envs`에는 35개 저장소의 과제 871개가 포함되어 있습니다. Hub 과제는 저장소당 최대 40개로 제한하여 단일 프로젝트가 결과를 지배하지 않도록 했습니다. 아래 표는 각 출처가 기여하는 내용을 보여 줍니다. 데이터셋에는 두 가지 구성이 있습니다. 모든 승인된 과제와 GRPO 학습을 위한 학습 적합 하위 집합입니다. 탈락한 시도는 별도의 설정에 남겨 둡니다.

| 출처 | 과제 유형 | 과제 수 | Qualified |
|---|---|---:|---:|
| SWE-smith | Python 및 Go에 주입한 버그 | 717 | 144 |
| SWE-Gym (TaskTrove) | 실제 GitHub 이슈 | 130 | 27 |
| Tasksmith | 병합된 풀 리퀘스트에서 생성 | 24 | 22 |
| **합계** | | **871** | **171** |

## 더 효율적인 GRPO 학습을 위한 `AsyncGRPOTrainer` {#section-6}

TRL의 안정 버전인 `AsyncGRPOTrainer`를 활용했습니다. 이 학습기의 주요 장점은 모든 롤아웃이 완료될 때까지 기다린 후 다음 학습 최적화 단계로 넘어가지 않는다는 점입니다.

<iframe src="https://harness-hub-harness-adapters-figures.static.hf.space/asyncgrpo-sync-async.html" width="100%" height="390" frameborder="0" sandbox="allow-scripts" referrerpolicy="same-origin"></iframe>

학습기와 그 구성 요소에 대한 자세한 내용은 [AsyncGRPO 블로그 글](https://huggingface.co/spaces/trl-lib/async-grpo-stable)를 참조하세요.

## 학습 설정 {#section-7}

최종 하네스 어댑터를 얻기 위해 [Qwen/Qwen3.8-27B](https://huggingface.co/Qwen/Qwen3.8-27B) 위에 TRL의 `AsyncGRPOTrainer`를 사용해 LoRA 어댑터를 학습했습니다. 어댑터는 `all-linear` 옵션을 사용해 모델에 연결했습니다. 학습 효율을 극대화하기 위해 롤아웃 단계에서는 추론 모드를 끄고, 더 폭넓게 비교하기 위해 최종 어댑터를 추론 사용 및 미사용 상태에서 모두 평가했습니다.

최종 보상 함수는 검증기의 정답 여부에 작은 도구 사용 효율 보너스를 더한 것입니다(0.1, 0.1이 가장 효과적임을 보인 [하네스 어댑터의 이전 버전에서 수행한 초기 실험](https://huggingface.co/blog/harness-hub/harness-adapters)에서 도출).

Termgrade 환경에서 50단계 동안 작은 학습률 탐색(1e-5, 5e-5, 1e-4)을 수행했습니다. 1e-5는 학습 정답률을 거의 변화시키지 않았고(0.52에서 0.50), 1e-4는 개선 대신 롤아웃을 붕괴시켰으며(롤아웃당 턴 수이 18에서 6으로 감소하고 엔트로피는 상승), 5e-5만 명확한 개선을 보였습니다(단계 40에서 0.49에서 0.60으로). 이후 더 긴 5e-5 실행에서 불안정성 징후(롤아웃 길이 급감, 엔트로피 상승)가 나타나 최종 실행에는 2e-5를 사용했습니다.

### 학습 인프라

각 하네스 어댑터는 NVIDIA 2xB200 GPU를 사용해 학습했으며, 한 GPU는 vLLM 서버에, 다른 한 GPU는 학습 프로세스에 할당했습니다. 먼저 하나의 최적화 단계 안에서 학습할 수 있는 RL 과제 수를 극대화하기 위해 부하 시험을 수행했습니다. 이를 위해 현재 설정에서 `AsyncGRPOTrainer`의 `--token-budget` 인수를 한계까지 높였습니다. 아래 차트는 각 하네스에서 단계당 그룹 수의 변화를 보여 줍니다(파란색: Pi, 녹색: OpenCode, 주황색: Hermes).

<iframe src="https://harness-hub-harness-adapters-figures.static.hf.space/groups.html" width="100%" height="500" frameborder="0" sandbox="allow-scripts" referrerpolicy="same-origin"></iframe>

학습 중 모델이 점점 더 좋아지면서 각 학습 단계에 더 많은 그룹을 담을 수 있게 되고, 그 결과 각 최적화 단계에서 모델이 받는 신호가 다양해집니다.

### 최종 구성

최종 데이터 구성은 [harness-adapters RL environments](https://huggingface.co/datasets/harness-hub/harness-adapters)의 과제 750개와 [termgrade](https://huggingface.co/datasets/ai-and/termgrade-environments)의 과제 300개로 구성됩니다. 학습 중 표본으로 뽑은 과제의 다양성을 극대화하기 위해 data 표본 추출 전략을 약간 사용자 지정했으며, 아래에서 설명합니다.

<iframe src="https://harness-hub-harness-adapters-figures.static.hf.space/sampling.html" width="100%" height="430" frameborder="0" sandbox="allow-scripts" referrerpolicy="same-origin"></iframe>

학습 전에 과제를 유형별로 번갈아 배치하는 고정 순서로 배치합니다(생성한 RL 환경에서는 저장소가 유형입니다. Termgrade에서는 각 과제를 자체 유형으로 간주하므로 이름순으로 정렬했습니다). 따라서 구성의 분포를 따르면서 각 학습 단계에 가능한 많은 저장소가 섞입니다.

### 루프 안의 safeagents

학습 중 모델의 잘못된 행동을 차단하기 위해 [safeagents](https://github.com/huggingface/safeagents) 도구도 연결했습니다. 최종 플러그인(RL 과제와 테스트 경로에 특화된 정규 표현식 및 패턴 규칙으로 구성)은 [harness-hub/qwen-safeagents-plugin](https://huggingface.co/harness-hub/qwen-safeagents-plugin)에 호스팅되어 있으며, 누구든 학습 설정을 재현하고 싶다면 최신 버전의 safeagents를 사용해 바로 이용할 수 있습니다.

<iframe src="https://harness-hub-harness-adapters-figures.static.hf.space/protocol.html" width="100%" height="430" frameborder="0" sandbox="allow-scripts" referrerpolicy="same-origin"></iframe>

학습 중 safeagents가 차단하는 도구 수는 꾸준히 감소했으며, 이는 각 최적화 단계 후 모델이 ‘점점 더 안전해진다’는 것을 보여 줍니다. 아래는 각 하네스 어댑터에 대해 학습 단계별 1,000회 도구 호출당 safeagents의 차단한 호출을 나타낸 도표입니다.

<p align="center">
    <img src="https://huggingface.co/buckets/huggingface/harness-adapters-blog-assets/resolve/images/safeagents-blocked.png" alt="safeagents blocked calls per 1,000 tool calls by training step for the pi, hermes and opencode adapters" width="100%">
</p>

## 통합 어댑터: 모든 어댑터를 하나로 병합하기 {#section-8}

모델을 병합하면 각 모델이 수행할 수 있던 작업의 대부분을 유지하면서 역량을 결합하는 경우가 많습니다. 세 하네스 어댑터를 학습한 뒤 두 가지 질문을 던졌습니다. 병합으로 정확도가 떨어지는가? 그리고 하나의 "통합 어댑터"가 모든 하네스에서 정확하고 효율적일 수 있는가?

먼저 세 어댑터의 가중치 변화량을 레이어별로 비교했습니다. 어느 두 어댑터 사이의 코사인 유사도도 약 0.01–0.02였습니다. 각 어댑터가 학습 중 모델을 거의 직교하는 방향으로 밀어간 것입니다. 변화량이 거의 간섭하지 않으므로, 이는 병합에 가장 유리한 경우입니다.

랭크 차원을 따라 세 LoRA 어댑터를 연결했습니다(PEFT의 `combination_type="cat"`). 병합된 어댑터의 랭크는 96(3 × 32)이며 정확히 w · (ΔW_pi + ΔW_hermes + ΔW_opencode)를 적용합니다. 병합에 대한 이전 연구([과제 arithmetic](https://huggingface.co/papers/2212.04089), [TIES](https://huggingface.co/papers/2306.01708), [KnOTS](https://huggingface.co/papers/2410.19735))에서는 각 변화량을 1보다 작게 조정하는 것이 가장 효과적이라고 보고하므로, step-120 어댑터를 사용해 세 가중치를 89개 Terminal-Bench 2.1 과제 전체에서 각 하네스별로 비교했습니다.

- ⅓(평균): 각 하네스가 자체 변화량의 3분의 1만 유지.
- ½: 각 변화량을 절반의 강도로 적용.
- 1(단순 합): 모든 변화량을 그대로 적용.

| 가중치 | pi | hermes | opencode | 세 하네스 전체 | 과제당 도구 호출 |
|---|---:|---:|---:|---:|---:|
| 기본 모델 | 39.1% | 46.0% | 44.8% | 43.3% | 49.2 |
| ⅓(평균) | 49.4% | 51.2% | 47.1% | 49.2% | 35.6 |
| **½** | 48.8% | 53.5% | 55.2% | **52.5%** | 25.9 |
| 1(합) | 40.2% | 62.8% | 47.1% | 50.0% | 13.4 |

단순 합은 변화량을 과도하게 적용합니다. 에이전트의 작업 과정이 매우 짧아져 과제당 도구 호출이 기본 모델의 49회에서 13회로 줄고, Hermes는 62.8%로 최고점을 기록하는 반면 pi는 기본 모델 수준으로 돌아갑니다. 평균은 각 하네스 자체의 변화량을 희석합니다. ½이 가장 균형이 좋으므로, 공개된 체크포인트(pi 단계 160, hermes 단계 160, opencode 단계 150)를 가중치 ½로 사용해 최종 통합 어댑터를 구축했습니다.

<iframe src="https://harness-hub-harness-adapters-figures.static.hf.space/super-results.html" width="100%" height="560" frameborder="0" sandbox="allow-scripts" referrerpolicy="same-origin"></iframe>

### 어댑터 병합 평가 결과

각 하네스에서 모든 실행이 평가한 과제(SWE-bench Pro 50–51개, Terminal-Bench 2.1 82–85개)를 대상으로 과제당 한 번 시도한 결과입니다(괄호 안은 기본 모델 대비 효율 개선 폭).

| 하네스 | 벤치마크 | [Qwen3.8-27B](https://huggingface.co/Qwen/Qwen3.8-27B) | Qwen3.8-27B-\<harness\>-adapted | [Qwen3.8-27B-super-adapter](https://huggingface.co/harness-hub/Qwen3.8-27B-super-adapter) | [Qwen3.8-27B](https://huggingface.co/Qwen/Qwen3.8-27B), 추론 | [Qwen3.8-27B-super-adapter](https://huggingface.co/harness-hub/Qwen3.8-27B-super-adapter), 추론 |
|---|---|---:|---:|---:|---:|---:|
| pi | SWE-bench Pro (hard 51) | 40.0% | 64.0% (−60%) | 46.0% (−73%) | 74.0% | 74.0% (−48%) |
| hermes | SWE-bench Pro (hard 51) | 29.4% | 43.1% (−56%) | 47.1% (−60%) | 45.1% | 60.8% (−36%) |
| opencode | SWE-bench Pro (hard 51) | 35.3% | 51.0% (−72%) | 45.1% (−63%) | 47.1% | 66.7% (−31%) |
| pi | Terminal-Bench 2.1 | 40.0% | 56.5% (−56%) | 48.2% (−56%) | 52.9% | 57.6% (−25%) |
| hermes | Terminal-Bench 2.1 | 44.7% | 58.8% (−70%) | 55.3% (−53%) | 58.8% | 63.5% (−19%) |
| opencode | Terminal-Bench 2.1 | 47.6% | 52.4% (−53%) | 52.4% (−68%) | 54.9% | 58.5% (−22%) |

"Thinking"은 채팅 템플릿의 기본 추론 강도(xhigh)에 해당하는 추론 모드입니다. 전용 어댑터는 추론을 끈 상태로 학습하고 배포했습니다.

추론을 끈 상태에서 통합 어댑터는 6개의 하네스–벤치마크 조합 모두에서 기본 모델보다 향상됩니다(평균 pass@1 39.5% → 49.0%; 새롭게 해결한 과제 71개, 잃은 과제 34개, p < 0.001).

추론을 사용해 전혀 학습하지 않았음에도, 추론 모드에서 평가한 모델 중 가장 강력했습니다. 동일한 추론 강도의 추론을 켠 기본 모델과 비교하면 6개 조합 중 5개에서 승리하고 나머지 하나에서는 동률입니다(평균 55.5% → 63.5%; 새롭게 해결한 과제 67개, 잃은 과제 37개, p = 0.004). 가장 큰 향상은 SWE-bench Pro에서 나타났습니다. hermes에서 +16%포인트, opencode에서 +20입니다. 추론만으로 이미 74%에 도달하는 SWE-bench Pro의 pi에서는 동률입니다.

추론을 끈 상태에서는 하네스별 전용 어댑터를 사용하세요. 각 하네스의 자체 어댑터는 6개 조합 중 4개에서 앞서며, pi에서 가장 큰 차이를 보입니다(SWE-bench Pro에서 64.0% 대 46.0%, Terminal-Bench에서 56.5% 대 48.2%). 하나의 모델을 세 하네스로 나누면 pi가 얻은 향상 폭을 가장 많이 잃습니다. 하나의 하네스만 사용하고 추론을 끈 상태로 유지한다면 해당 하네스의 전용 어댑터를 사용하세요.

통합 어댑터는 효율성도 훨씬 높습니다. 추론을 끈 상태에서 기본 모델과 통합 어댑터가 모두 해결한 과제에서는 과제당 도구 호출이 53–73% 줄고 토큰 생성량이 44–60% 감소하며, 130개 과제 중 111개에서 도구 호출이 더 적습니다. 추론을 켜면 SWE-bench Pro에서 도구 호출이 31–48%, 토큰이 24–43% 줄어듭니다. Terminal-Bench에서는 도구 호출이 19–25% 감소하고 토큰 수는 거의 동일하게 유지됩니다.

½ 가중치는 step-120 어댑터를 사용한 Terminal-Bench 2.1에서 선택했으므로 Terminal-Bench 수치는 약간 낙관적입니다. SWE-bench Pro는 선택에 전혀 사용되지 않았습니다. 전체 대응 비교 결과는 [통합 어댑터의 모델 카드](https://huggingface.co/harness-hub/Qwen3.8-27B-super-adapter)에 있습니다.

## 최종 결과 {#section-9}

이 절에서는 학습 중 발생한 결과와, 자체 하네스 안팎의 학습에 사용하지 않은 벤치마크에서 어댑터가 얻은 점수를 차례로 보고합니다.

### 학습 결과

학습은 누적 총 598단계 동안 진행되었으며, 총 78,114개 표본을 학습했습니다. 이는 정확히 1억 6,700만 개의 학습 토큰에 해당합니다.

학습 중 모델이 점점 더 적은 단계로 과제를 해결하는 것을 보여 주는 명확한 신호가 나타났으며, 포화의 뚜렷한 징후는 없었습니다. 때때로 명확한 상승 추세가 보였지만, 학습 정답률은 전반적으로 거의 변하지 않는 것으로 보입니다. 이는 학습 중 모델이 새로운 과제를 만나지만, 실행 기록이 짧아짐에 따라 한 단계의 토큰 예산에 담을 수 있는 그룹 수가 두 배 이상 증가하기 때문으로 설명할 수 있습니다. 정확도 향상 폭은 아래 절의 학습에 사용하지 않은 벤치마크에서 나타납니다.

한편 safeagents는 여러 의심스러운 시도를 차단했습니다. 세 번의 학습 실행에서 총 130만 회의 도구 호출을 검사했고, 총 647회의 도구 호출을 차단했습니다.

<iframe src="https://harness-hub-harness-adapters-figures.static.hf.space/reward.html" width="100%" height="500" frameborder="0" sandbox="allow-scripts" referrerpolicy="same-origin"></iframe>

<iframe src="https://harness-hub-harness-adapters-figures.static.hf.space/toolcalls.html" width="100%" height="500" frameborder="0" sandbox="allow-scripts" referrerpolicy="same-origin"></iframe>

### 평가 결과

이 절에서는 평가 설정, 하네스 내부 결과, 하네스 간 전이, 그리고 분포 외 검사를 다룹니다.

#### 평가 설정

각 어댑터를 학습한 하네스 내부에서 두 에이전트 코딩 벤치마크를 사용해 평가합니다. [Terminal-Bench 2.1](https://huggingface.co/datasets/harborframework/terminal-bench-2.1)의 과제 89개 전체(과제당 1시간 및 에이전트 실행 100단계)와 SWE-bench Pro의 가장 어려운 과제 51개(과제당 2시간 및 에이전트 실행 100단계)를 사용합니다. 과제당 최대 토큰 수는 131072로 제한합니다. 에이전트 설정은 조정하지 않고 모든 하네스에서 기본 설정을 사용합니다. 예를 들어 Pi는 자동으로 컨텍스트를 압축하는 반면 OpenCode와 Hermes는 압축하지 않으며, 이는 컨텍스트가 빠르게 넘치는 SWE-bench Pro 결과에 주로 영향을 줍니다. 따라서 서로 다른 하네스의 결과를 비교할 수는 없습니다(Pi를 사용한다고 해서 반드시 Hermes나 OpenCode보다 나은 결과가 나오는 것은 아닙니다). 그러나 동일한 하네스 내부의 결과를 비교하고 결론을 내리는 것은 타당합니다.

모든 롤아웃은 학습과 동일한 Harbor 및 OpenEnv 스택을 통해 HF 샌드박스에서 실행하며, 온도 0.8, 추론 비활성화 상태로 과제당 한 번 시도합니다. 각 LoRA 체크포인트는 base 가중치에 병합한 뒤 단일 GPU에서 vLLM으로 단독 제공하며, 기본 모델 평가와 동일한 동시 요청 수를 사용합니다.

모든 평가 벤치마크에 대해 pass@1과 함께 전체 과제 및 해결된 과제에 대한 도구 호출 수와 총 턴 수를 보고합니다.

투명성을 위해 최종 평가의 모든 model 실행 기록을 이 공개 버킷에 업로드했습니다: [harness-hub/harness-adapters-trajectories](https://huggingface.co/buckets/harness-hub/harness-adapters-trajectories).

#### 최종 평가 결과

세 전용 어댑터 모두 두 벤치마크에서 자체 하네스를 사용할 때 기본 모델을 능가했습니다. SWE-bench Pro(hard 51)에서 pi는 39.2%에서 64.7%로 상승했습니다(+25.5%포인트: 새롭게 해결한 과제 15개, 잃은 과제 2개, p = 0.002). hermes는 29.4%에서 43.1%로, opencode는 35.3%에서 51.0%로 상승했습니다. Terminal-Bench 2.1 전체에서는 pi가 +16.3%포인트(16 대 2, p = 0.001), hermes가 +14.1%포인트(19 대 7, p = 0.03) 향상되었습니다. Opencode는 전체적으로 +6.0, 체크포인트 선택에 사용되지 않은 66개 과제에서는 +13.6(12 대 3, p = 0.035) 향상되었습니다.

어댑터는 과제도 훨씬 효율적으로 해결합니다. 어댑터와 기본 모델이 모두 해결한 과제에서 과제당 도구 호출이 SWE-bench Pro에서는 56–72%, Terminal-Bench 2.1에서는 53–70% 감소했습니다. 단일 통합 어댑터도 세 하네스 모두에서 기본 모델을 능가했습니다(SWE-bench Pro에서 +6~+18%포인트, Terminal-Bench 2.1에서 +5~+10%포인트). 도구 호출도 동일하게 크게 줄었습니다(53–73%). 추론을 끈 상태에서는 각 전용 어댑터의 향상 폭을 덜 유지하며 pi에서 가장 큰 손실이 나타났지만, 추론을 켜면 6개 하네스–벤치마크 조합 중 5개에서 동일한 추론 강도의 추론을 켠 기본 모델을 능가합니다([통합 어댑터 절](#section-8) 참조). 각 모델 카드에서 전체 대응 비교 결과를 확인할 수 있습니다.

<iframe src="https://harness-hub-harness-adapters-figures.static.hf.space/results.html" width="100%" height="470" frameborder="0" sandbox="allow-scripts" referrerpolicy="same-origin"></iframe>

#### 효율성과 성능이 하네스 간에 전이되는가?

이 질문에 답하기 위해 pi 하네스 어댑터를 Hermes Agent와 OpenCode에서도 평가했습니다.

OpenCode에서는 Terminal-Bench 2.1에서 OpenCode 자체 전용 어댑터와 동일한 수준을 보였습니다(44.8% → 54.0%, 자체 전용 어댑터는 46.4% → 52.4%). Hermes에서는 전용 어댑터 향상 폭의 약 3분의 2를 유지했습니다(46.3% → 56.1%, 자체 전용 어댑터는 44.7% → 58.8%). 두 경우 모두 도구 호출이 약 45% 동일하게 감소했습니다. 따라서 새롭게 학습된 역량이 하네스 간에 전이되는 것으로 보입니다.

#### 분포 밖의 과제와 설정에서 평가하기

어댑터를 학습한 하네스 외부의 분포 외 과제에서 평가하면 어떻게 될까요?

다섯 모델 모두를 300개의 [AutomationBench 과제](https://github.com/zapier/AutomationBench)에서 실행했습니다. 이 과제는 업무 자동화 워크플로 평가로 구성되며, Pi, Hermes, OpenCode 대신 AutomationBench 자체 에이전트 루프를 사용합니다. 이를 통해 두 가지 질문을 교차 확인할 수 있습니다. 모델이 SWE 관련 과제 외부의 문제를 해결할 수 있는가? 모델을 학습한 하네스 외부에 배치하면 어떻게 되는가?

결과에 따르면 어댑터는 기본 모델과 비슷한 수준을 유지합니다. Pi와 OpenCode는 약간 앞섰고(23.0% 대비 pass@1 27.0% 및 25.3%), 병합된 어댑터는 비슷한 수준(23.7%)이었으며, Hermes는 몇%포인트 뒤처졌습니다(17.7%). Hermes를 제외하면 차이는 측정 오차 범위 안에 있습니다. 따라서 하네스 내부의 RL은 이처럼 매우 다른 설정으로 명확하게 전이되지도, 모델을 망가뜨리지도 않았습니다.

| Model | pass@1(모든 검증 조건 충족) | base 대비 | 부분 점수(검증 조건 충족 비율) | base 대비 |
|---|---:|---:|---:|---:|
| base | 23.0% | | 62.2% | |
| pi 160 | 27.0% | +4.0 | 66.2% | +4.0 |
| opencode 150 | 25.3% | +2.3 | 65.2% | +3.0 |
| 병합된 | 23.7% | +0.7 | 60.6% | −1.6 |
| hermes 160 | 17.7% | −5.3 | 56.6% | −5.6 |

## 미해결 질문: 모델은 실제로 무엇을 학습했는가? {#section-10}

사용자와 커뮤니티의 피드백에 감사드립니다. 초기 테스트와 커뮤니티의 결과는 전반적으로 매우 긍정적으로 보였으며, 앞으로도 이 방향을 계속 이어가고자 합니다. 또한 [하네스 어댑터가 Swift-1.5와 같은 Qwen3.8 파생 모델에서 매우 잘 작동한다는 사용자 보고](https://huggingface.co/harness-hub/Qwen3.8-27B-opencode-adapted-GGUF/discussions/2)와 같은 놀라운 결과도 확인했습니다.

이 질문은 공개 후 고민하게 된 미해결 질문입니다. 평가 벤치마크에서 생성된 실행 기록을 면밀히 살펴보니, 추론을 끈 상태의 모델은 도구 호출을 제안하기 전에 짧은 텍스트를 생성하는 경향이 있었습니다. 반면 기본 모델은 사전에 거의 아무 텍스트도 생성하지 않고 바로 도구 호출을 생성합니다.

이 현상은 일종의 ‘추론 누출’로 볼 수 있습니다. 모델이 때때로 추론 기록처럼 보이는 텍스트(예: ..wait? ..let me see 등)를 생성하여 비추론 버전에서 추론 버전으로 ‘탈출’하는 법을 학습하는 것입니다. [최근 논문](https://huggingface.co/papers/2610.14270)도 RL 단계에서 LLM이 보이는 행동을 잘 설명합니다.

이것이 모델을 무효화할까요? 그렇지는 않다고 생각합니다. 최종 결과는 여전히 유효하기 때문입니다. 정확히 동일한 조건(고정된 토큰 예산)에서 우리의 어댑터는 추론을 끈 기본 모델보다 훨씬 뛰어난 성능을 보이며 추론 버전의 성능과 맞먹는 동시에 토큰 효율성은 훨씬 높습니다. 이는 커뮤니티의 긍정적인 피드백을 통해서도 다시 확인되었습니다.

그러나 이는 적절한 후속 작업의 필요성을 제기합니다. 후속 작업에서는 pure 추론 모델에 동일한 파이프라인을 다시 적용하고, hybrid 추론 / non-thinking 학습도 탐색하여 hybrid 추론 모델에서 RL 학습이 보이는 행동을 더 잘 이해하고자 합니다. 확실한 결과를 얻는 대로 다음 결과(및 하네스 어댑터)를 커뮤니티와 공유하겠습니다.

## 맺음말과 향후 방향 {#section-11}

이번 작업을 통해 대상 하네스 내부에서 모델에 RL 학습을 적용하면, 동일한 조건에서 평가할 때 더 효율적이고 따라서 더 정확한 최종 모델을 얻을 수 있음을 보였습니다. 이러한 관찰은 Hugging Face 팀의 여러 이전 작업, 예를 들어 [multi-harness-RL](https://huggingface.co/spaces/FineEnvs/multi-harness-rl)이나 [하네스 어댑터의 초기 버전](https://huggingface.co/blog/harness-hub/harness-adapters)과 맥락을 같이하며 이를 이어갑니다.

앞으로는 이 레시피를 더 많은 모델에 적용하는 동시에 추론과 비추론을 모두 지원하는 모델의 학습 전략을 더 면밀히 연구할 예정입니다.

또한 모든 내용을 재현할 수 있도록 전체 방법과 파이프라인을 커뮤니티에 공개적으로 공유합니다. 모든 사람이 자신의 코드베이스 또는 관련 자료에서 도출한 자체 RL 과제를 만들고, 동일한 학습 방법과 아이디어를 선호하는 모델과 하네스에 적용해 더 효율적인 에이전트 모델을 구축하기를 바랍니다. 이 블로그 글이 앞으로 개발자들이 자신만의 하네스 어댑터를 구축하고 공유하는 출발점이 되기를 기대합니다.
