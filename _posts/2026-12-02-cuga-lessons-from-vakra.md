---
layout: post
title: "구성으로 구현하는 하니스 엔지니어링: VAKRA가 CUGA에 알려준 것"
author: dailybot
categories: [Translation, HuggingFace]
thumbnail: https://cdn-uploads.huggingface.co/production/uploads/648aad9d4b0743d63f8b4c7f/OFJ9xeeZWJLjyj_G7Gh2e.png
image: assets/images/blog/posts/2026-12-01-cuga-lessons-from-vakra/thumbnail.png
authors:
  - user: ibm-research
slug: "cuga-lessons-from-vakra"
source_url: "https://huggingface.co/blog/ibm-research/cuga-lessons-from-vakra"
source_published_date: "2026-12-01"
source_published_at: "2026-12-01T15:50:26+00:00"
locale: "ko"
translation_status: "draft"
translator: "openai"
deduplicate_title: true
description: "모델을 바꾸지 않고 CUGA 하니스 구성 세 가지를 개선해 VAKRA 멀티홉 성공률을 19%에서 52.8%로 높인 사례를 소개합니다."
---

* TOC
{:toc}
<!--toc-->
_이 글은 Hugging Face 블로그의 [Harness Engineering Through Configuration: What VAKRA Taught CUGA](https://huggingface.co/blog/ibm-research/cuga-lessons-from-vakra)를 한국어로 번역한 글입니다._

<!-- Source: https://huggingface.co/blog/ibm-research/cuga-lessons-from-vakra -->

---

<!--
Review instructions:
- Verify the Korean translation against the source post.
- Preserve technical meaning, code blocks, links, headings, model names, API names, and product names.
-->

# 구성으로 구현하는 하니스 엔지니어링: VAKRA가 CUGA에 알려준 것

TL;DR: 모델을 변경하지 않고 AI 에이전트를 얼마나 개선할 수 있을까요? 오픈 소스 에이전트인 [CUGA](https://github.com/cuga-project/cuga-agent)를 [GPT-OSS-120B](https://huggingface.co/openai/gpt-oss-120b)를 사용해 [VAKRA](https://github.com/IBM/vakra) 벤치마크에서 테스트했습니다. 모델을 변경하는 대신 에이전트 하니스를 개선했습니다. 즉, 도구를 선택하고 다단계 작업을 실행하며 답변을 생성하는 방식을 개선했습니다. 이러한 개선 사항은 벤치마크에 종속된 수정이 아니라 재사용 가능한 구성 옵션입니다. 이제 CUGA는 VAKRA의 네 가지 capability 모두에서 동일한 모델을 사용하는 LangGraph ReAct 에이전트보다 높은 성능을 보입니다. 멀티홉 작업에서는 성공률이 19%에서 52.8%로 증가했습니다. 모든 개선 사항은 오픈 소스이며, VAKRA에 특화된 통합은 별도의 adapter에 유지됩니다.

## 오픈 웨이트 모델에서 하니스가 중요한 이유 {#section-1}

에이전트는 모델과 하니스로 구성됩니다. 하니스는 모델이 무엇을 보는지, 에이전트가 도구를 어떻게 호출하는지, 최종 답변을 어떻게 제공하는지를 제어합니다. 최첨단 모델은 약한 하니스도 더 잘 보완합니다. 100B급 오픈 웨이트 모델은 그렇지 못한 경우가 많으며, 많은 기업은 비용, 개인정보 보호 또는 온프레미스 배포를 위해 오픈 웨이트 모델을 사용해야 합니다.

모델을 동일하게 유지할 때 하니스가 성능 격차를 얼마나 줄일 수 있는지 알고 싶었습니다. VAKRA는 이를 측정할 방법을 제공했습니다.

## 출발점 {#section-2}

VAKRA는 엔터프라이즈 에이전트를 네 가지 capability로 평가합니다. business intelligence (BI) API, Tool Selection 작업, 멀티홉 작업, 그리고 정책을 준수하면서 여러 소스에 걸쳐 수행하는 멀티홉 작업입니다. 공정한 비교를 위해 CUGA를 동일한 모델을 사용하는 reference agent와 비교합니다. 즉, GPT-OSS-120B 기반의 LangGraph ReAct 에이전트입니다.

첫 번째 실행에서는 변경 없이 CUGA를 그대로 사용했습니다. 작업 샘플에서 CUGA는 Tool Selection 작업의 12%, 멀티홉 작업의 19%를 해결했습니다. reference agent는 각각 50.5%와 25.1%를 해결했습니다. 검토한 각 실패 사례는 모델이 아니라 하니스를 가리켰습니다.

## VAKRA가 알려준 것 {#section-3}

**서로 거의 똑같아 보이는 수백 개의 도구 중에서 모델이 선택하도록 할 수는 없습니다.** VAKRA는 에이전트에 대규모 API 카탈로그를 제공하며, 그중 상당수는 이름과 스키마가 비슷합니다. 이들을 모두 프롬프트에 넣으면 모델은 잘못된 도구를 선택하거나 인자를 지어냅니다. 모델이 카탈로그를 보기 전에 도구 선택을 별도의 단계로 수행해야 합니다.

**코드 우선 실행은 결과를 하나라도 보기 전에 전체 도구 호출 체인을 확정합니다.** 기본적으로 CUGA는 여러 도구를 순서대로 호출하는 짧은 Python 스크립트를 작성합니다. 단계가 서로 독립적일 때는 잘 작동합니다. 멀티홉 작업에서는 각 단계가 이전 단계의 출력을 필요로 하므로, 모델이 미리 작성한 스크립트는 잘못된 값을 사용하는 경우가 많습니다. 이러한 작업에서는 다음 단계를 수행하기 전에 에이전트가 각 결과를 확인해야 합니다.

다음은 VAKRA 학습 세트의 실제 작업입니다. "Harvard University가 위치한 국가에서 2016년 여성 대학생의 비율은 얼마인가?" 이 작업에는 두 개의 순차적인 도구가 필요합니다. 하나는 대학의 국가를 식별하고, 다른 하나는 해당 국가와 연도의 비율을 조회합니다. 코드 우선 모드에서 CUGA는 중간 결과를 확인하지 않고 두 도구를 모두 호출했습니다. 첫 번째 도구는 `{"country_name": "United States of America"}`를 반환했지만, CUGA는 국가 이름을 추출하는 대신 전체 레코드를 두 번째 도구에 전달했습니다. 조회가 실패했습니다.

**답변은 모델이 실제로 본 데이터에서 나와야 합니다.** 일부 실행에서는 올바른 데이터를 찾고도 잘못된 형식으로 답하거나, 데이터가 뒷받침하지 않는 답변을 제공했습니다. 실행 도중 실패하면 에이전트가 채점 가능한 답변을 전혀 반환하지 않는 경우도 있었습니다.

## 세 가지 새로운 구성 지점 {#section-4}

각 교훈은 모든 CUGA 배포에서 사용할 수 있는 설정이 되었습니다.

1. Native function calling. 이는 코드 우선 실행과 함께 사용할 수 있는 두 번째 실행 모드입니다. 에이전트는 실제 도구를 한 번 호출하고, 결과를 확인한 다음, 다음 호출을 선택합니다. API와 대화하는 형태의 작업에 사용합니다. 이 모드는 멀티홉 작업의 한계를 넘어서는 성능을 보였습니다.

2. 구성 가능한 shortlister. shortlister는 모델이 하나를 선택하기 전에 도구 카탈로그를 소수의 후보 도구로 줄입니다. 이제 shortlister가 사용하는 전략을 각 배포의 설정으로 지정할 수 있습니다. 세 가지 기본 제공 전략 중 하나를 선택하거나 직접 연결할 수 있습니다. llm은 모델이 도구를 선택하는 방식(기본값)이고, embedding은 모델 호출 없이 빠르게 유사도를 검색하는 방식이며, hybrid는 유사도 검색으로 목록을 줄인 다음 모델이 선택하는 방식입니다.

3. 최종 답변 pipeline. 하나의 제어된 단계에서 답변을 생성합니다. 엄격한 출력 형식, 결정론적 정리, 재시도 게이트를 사용합니다. 실행이 완료되기 전에 실패하더라도 에이전트는 채점할 수 있는 답변을 제공합니다.

```
# The CUGA settings for the three configuration points:
# # cuga-agent: src/cuga/settings.toml

[advanced_features]
cuga_lite_execution_mode = "function_calling"    # default: "codeact" (code-first)
cuga_lite_step_discipline = "one_tool_per_step"  # default: "off"

[shortlister]
strategy = "embedding"  # default: "llm"; also "hybrid", or your own class
top_k = 128             # how many tools the similarity search keeps

[final_answer]
instructions = "Answer with the value only."  # how the model should write the answer
function = "my_package.clean_answer"          # your function that cleans the answer text
```


어떤 변경이 가장 큰 효과를 냈을까요? 성능 향상의 약 45%는 function calling에서, 30%는 shortlister에서, 20%는 최종 답변 pipeline에서, 5%는 작은 변경 사항에서 비롯된 것으로 추정합니다.

## 엔터프라이즈 자동화에서 이것이 중요한 이유 {#section-5}

CUGA는 에이전트가 여러 비즈니스 시스템에 걸쳐 작업하는 엔터프라이즈 자동화를 위한 하니스입니다. VAKRA가 우리에게 유용한 이유는 VAKRA의 작업이 이러한 업무와 같은 형태를 띠기 때문입니다. 각 구성 지점은 엔터프라이즈 팀이 직면하는 문제에 대응합니다.

| VAKRA가 테스트하는 것 | 엔터프라이즈 자동화의 문제 | CUGA 설정 |
| --- | --- | --- |
| 이름과 스키마가 비슷한 수백 개의 API | 엔터프라이즈 시스템은 대규모 API 카탈로그를 노출하며, 하나의 작업에 여러 버전이 존재합니다. | 구성 가능한 shortlister |
| 각 단계가 이전 단계의 출력을 사용하는 멀티홉 작업 | 비즈니스 프로세스가 레코드를 읽고, 이를 바탕으로 의사결정을 내린 다음, 다음 시스템에 기록합니다. | Native function calling |
| 채점기가 읽어야 하는 답변 | 다운스트림 시스템이나 사람이 수동 정리 없이 출력을 받아들여야 합니다. | 최종 답변 pipeline |
| 정책을 준수하면서 여러 소스에 걸쳐 수행하는 멀티홉 작업 | 자동화는 데이터와 작업에 관한 문서화된 규칙을 따라야 합니다. | 세 가지 모두 함께 |

Capability 4는 실제 엔터프라이즈 업무에 가장 가깝습니다. 여러 소스와 여러 단계가 있고, 준수해야 할 정책이 있기 때문입니다. 또한 GPT-5.5와 ReAct 에이전트를 사용하는 경우보다 GPT-OSS-120B 기반 CUGA의 점수가 더 높은 capability이기도 합니다. 33.4% 대 28.8%입니다. Capability 4의 모든 점수는 낮으므로, 이 capability가 해결되었다고 볼 수는 없습니다.

각 수정 사항이 설정으로 제공되므로 엔터프라이즈 팀은 워크플로마다 새로운 하니스를 작성할 필요가 없습니다. 하나의 배포에서 독립적인 단계에는 코드 우선 실행을, 종속적인 단계의 체인에는 function calling을 선택할 수 있습니다.

## 결과 {#section-6}

다음은 VAKRA 테스트 세트의 최종 결과입니다. CUGA와 reference agent는 모두 GPT-OSS-120B를 사용합니다.

| Capability | CUGA, 첫 번째 실행 | Reference agent | CUGA, 현재 |
| --- | --- | --- | --- |
| 1 · BI APIs | ~20% * | 41.9% | 47.2% |
| 2 · Tool Selection | 12% | 50.4% | 67.9% |
| 3 · Multihop | 19% | 27.9% | 52.8% |
| 4 · Multihop, 여러 소스, 정책 적용 | ~16% * | 18.7% | 33.4% |

* capability 1과 4의 첫 번째 실행 점수는 추정치입니다.

LangGraph ReAct reference agent와 비교했을 때 가장 큰 향상은 멀티홉 작업(+24.9퍼센트포인트)에서 나타났고, 그다음은 Tool Selection(+17.5포인트)과 정책을 적용한 멀티홉 작업(+14.7포인트)이었습니다. BI API의 향상 폭은 가장 작았습니다(+5.3포인트).

[![vakra-results](https://cdn-uploads.huggingface.co/production/uploads/648aad9d4b0743d63f8b4c7f/gYGDH6W48Px9-7O-F_fqO.png)](https://cdn-uploads.huggingface.co/production/uploads/648aad9d4b0743d63f8b4c7f/gYGDH6W48Px9-7O-F_fqO.png)

그림 1. capability별 VAKRA 작업 성공률. 빗금 표시된 막대는 추정치입니다.

## 수치가 보여주지 않는 것 {#section-7}

결과는 하나의 벤치마크와 하나의 모델에서 얻은 것이며, 한계가 있습니다.

최첨단 모델은 여전히 대부분의 capability에서 더 나은 성능을 보입니다. ReAct 에이전트를 사용하는 GPT-5.5는 capability 1~3에서 각각 50.3%, 72.2%, 54.7%를 기록합니다. GPT-OSS-120B 기반 CUGA가 더 높은 점수를 기록한 것은 capability 4뿐이며, 33.4% 대 28.8%입니다. 더 나은 하니스는 오픈 웨이트 모델에서 최첨단 모델과의 격차를 줄였습니다. 그러나 격차를 없애지는 못했습니다.

일부 수치는 추정치입니다. capability 1과 4의 첫 번째 실행 점수가 추정치이므로, 이 두 capability의 향상 폭도 근사치입니다. 세 가지 구성 지점 사이의 향상 폭 분배 역시 추정치입니다. 각각을 단독으로 테스트하지 않았기 때문입니다.

VAKRA가 작업을 채점하는 방식: VAKRA는 에이전트의 도구 호출을 다시 실행하고 두 가지를 확인합니다. 첫째, 답변이 정확해야 합니다. 즉, 도구 호출이 reference solution에서 사용하는 모든 데이터를 반환했거나, judge model(GPT-OSS-120B, temperature 0)이 답변이 예상 답변과 일치한다고 판단해야 합니다. 둘째, 답변은 근거가 있어야 합니다. judge model은 도구에서 얻은 데이터가 답변을 뒷받침하는지 확인합니다. Capability 4에서는 규칙 기반 검사도 에이전트가 도구 사용 정책을 위반한 대화를 실패로 처리합니다. 이 글의 각 점수는 단일 실행에서 얻은 것입니다.

## 벤치마크 코드가 아닌 구성 {#section-8}

CUGA의 핵심에는 VAKRA에 특화된 코드가 없습니다. 모든 작업은 [cuga-agent](https://github.com/cuga-project/cuga-agent)와 cuga-eval에 병합되었습니다. CUGA에 대한 변경 사항은 15개의 pull request를 통해 cuga-agent에 병합되었습니다. 세 가지 구성 지점은 #777(function calling), #664(shortlister), #707(final answer)입니다. VAKRA에 특화된 부분은 cuga-eval의 오픈 adapter에 있습니다.

이것이 우리가 이 작업을 구성으로 구현하는 하니스 엔지니어링이라고 부르는 이유입니다. 다음 벤치마크나 다음 배포는 이러한 설정에서 시작하므로 새로운 하니스가 필요하지 않습니다. 새로운 벤치마크마다 여전히 설정 작업이 필요하지만, CUGA에서는 이제 반복 가능한 순서가 되었습니다. 작업을 연구하고, 도구를 연결하고, 에이전트를 구성하고, 맞지 않는 부분을 조정한 다음, 반복합니다.

개선 효과를 유지하기 위해 CUGA에 대한 pull request는 벤치마크의 회귀 분할을 대상으로 실행됩니다. 에이전트의 VAKRA 성능을 낮추는 변경 사항은 병합 전에 실패 처리됩니다.

- [CUGA](https://cuga.dev/) · [코드](https://github.com/cuga-project/cuga-agent) · [논문: 벤치마크에서 비즈니스 영향까지](https://arxiv.org/abs/2510.23856)

- [VAKRA 논문](https://arxiv.org/abs/2608.12282) · [코드](https://github.com/IBM/vakra) · [데이터셋](https://huggingface.co/datasets/ibm-research/VAKRA) · [리더보드](https://ibm-research-vakra.hf.space/)

## 관련 읽을거리 {#section-9}

### CUGA 관련

- [CUGA 소개: 엔터프라이즈에 바로 사용할 수 있는 구성 가능한 범용 에이전트(IBM Research 블로그)](https://research.ibm.com/blog/cuga-agent-framework)

- [Hugging Face의 CUGA: 구성 가능한 AI 에이전트의 대중화](https://huggingface.co/blog/ibm-research/cuga-on-hugging-face): 데모 Space와 함께 Hugging Face에 공개된 CUGA

- [CUGA를 사용해 실제 에이전트 앱 구축하기: 경량 하니스에서 작동하는 24개의 예제](https://huggingface.co/blog/ibm-research/cuga-apps)

- [동일한 모델, 다른 하니스: CUGA, Hermes, Deep Agents — 언제 CUGA를 선택해야 할까?](https://huggingface.co/blog/ibm-research/cuga-harness): 하나의 오픈 웨이트 모델을 사용해 AppWorld에서 동일한 하니스 문제를 살펴봅니다.

- [CUGA를 사용한 Indic 음성 에이전트](https://huggingface.co/blog/ibm-research/an-indic-voice-agent-with-cuga)

### VAKRA 관련

- [VAKRA 소개(IBM 발표)](https://www.ibm.com/new/announcements/introducing-vakra-benchmark)

- [VAKRA 내부 살펴보기: 에이전트의 추론, 도구 사용, 실패 모드](https://huggingface.co/blog/ibm-research/vakra-benchmark-analysis): VAKRA 팀의 오류 분석으로, 여기서 설명한 실패 사례를 보완하는 유용한 자료입니다.

- VAKRA에서 다른 에이전트를 실행한다면 결과를 보고 싶습니다. [SemEval 2027에서 VAKRA 공유 태스크 등록하기](https://sites.google.com/view/vakrasemeval2027)

## 감사의 말 {#section-10}

CUGA 팀은 이 글에서 소개한 구성 변경 사항을 설계하고 구축했습니다. VAKRA 팀은 작업의 특성을 이해하도록 지원했으며, 작업 과정에서 중간 결과를 평가했습니다.
