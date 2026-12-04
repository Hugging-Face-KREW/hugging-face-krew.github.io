---
layout: post
title: "EVA-Bench의 다국어 확장: 영어 점수가 말해 주지 않는 것"
author: dailybot
categories: [Translation, HuggingFace]
thumbnail: https://cdn-uploads.huggingface.co/production/uploads/64e7ac350c47bf287ca307ef/pcji9hpt2j-SvIv8MLOPS.png
image: assets/images/blog/posts/2026-12-02-eva-bench-goes-multilingual/thumbnail.png
authors:
  - user: ServiceNow-AI
slug: "eva-bench-goes-multilingual"
source_url: "https://huggingface.co/blog/ServiceNow-AI/eva-bench-goes-multilingual"
source_published_date: "2026-12-02"
source_published_at: "2026-12-02T15:06:47+00:00"
locale: "ko"
translation_status: "draft"
translator: "openai"
---

* TOC
{:toc}
<!--toc-->
_이 글은 Hugging Face 블로그의 [EVA-Bench Goes Multilingual: What English Scores Don't Tell You](https://huggingface.co/blog/ServiceNow-AI/eva-bench-goes-multilingual)를 한국어로 번역한 글입니다._

<!-- Source: https://huggingface.co/blog/ServiceNow-AI/eva-bench-goes-multilingual -->

---

<!--
Review instructions:
- Verify the Korean translation against the source post.
- Preserve technical meaning, code blocks, links, headings, model names, API names, and product names.
-->

# EVA-Bench의 다국어 확장: 영어 점수가 말해 주지 않는 것

기존 음성 에이전트 벤치마크의 대부분은 EVA-Bench의 최초 릴리스 [1]를 포함해 에이전트를 영어로 평가합니다 [2][3]. 그러나 엔터프라이즈 음성 에이전트는 여러 언어로 발신자를 응대하는 경우가 많으며, 이때 영어에서는 전혀 발생하지 않는 문제에 직면합니다. 에이전트는 발음이 같은 문자와 숫자를 혼동하거나, 설정된 성별과 일치하지 않는 동사 형태를 사용하거나, 발신자가 힌디어로 철자를 말한 영어 제품명을 변경할 수 있습니다. 영어만 사용하는 평가는 에이전트에 이러한 상황을 제시하지 않으므로, 음성 에이전트가 이를 얼마나 잘 처리하는지 측정할 수 없습니다.

오늘 우리는 EVA-Bench의 다국어 확장판인 EVA-Multilingual을 공개합니다. EVA-Multilingual은 9개 언어, 즉 영어와 8개 언어로 213개의 모든 엔터프라이즈 시나리오를 다룹니다. 이 글에서는 음성 에이전트의 언어별 과제, 이를 평가하기 위해 EVA의 데이터와 metric을 변경한 방법, 이를 통해 드러나는 오류의 예시, 그리고 6개 음성 에이전트 시스템의 결과를 설명합니다.

## 음성 에이전트의 다국어 과제 {#section-1}

올바른 tool 호출이나 발화 순서 관리처럼 언어와 무관한 음성 에이전트의 과제도 있습니다. 그러나 다른 과제는 사용되는 언어에 따라 달라지며 영어만 사용하는 평가에서는 나타나지 않습니다. 이번 다국어 릴리스는 이러한 언어별 과제를 다음 세 가지 범주로 다룹니다.

개체 인식. 문자, 숫자, 날짜와 전화번호는 언어마다 다르게 발음되며, 일부 발음은 서로 겹칩니다. 예를 들어 일본어에서는 문자 Q와 숫자 9를 모두 kyū로 읽을 수 있습니다. 발신자는 자신의 언어로 된 문자 이름을 사용해 이름의 철자를 말할 수 있지만, 이름은 로마자 형태로 저장되어 있을 수 있습니다. 에이전트는 들은 내용을 tool이 요구하는 정확한 문자로 변환해야 합니다.

문법적 일치와 격식. 많은 언어는 동사 형태에 화자의 성별을 표시합니다. 동사 형태가 설정된 persona와 모순되거나 통화 중 남성형과 여성형을 오가는 에이전트는 원어민에게 부자연스럽게 들리며 서비스에 대한 발신자의 신뢰를 저해할 수 있습니다. 힌디어처럼 동사가 말을 듣는 사람의 성별과도 일치할 수 있는 언어에서는 같은 종류의 오류로 발신자의 성별을 잘못 지칭할 수 있습니다. 또한 많은 언어에는 영어에는 나타나지 않는 수준의 격식이 요구됩니다. 프랑스어의 tu/vous 구분이나 일본어의 keigo가 그 예입니다. 두 경우 모두 에이전트가 작업을 올바르게 완료하더라도 원어민이 부정확하거나 부적절하다고 판단할 형태를 사용할 수 있습니다.

언어 간 경계. 발신자는 영어 제품명과 차용어를 영어가 아닌 언어로 말하는 문장에 자주 사용합니다. 힌디어에서 한 문장 안에 영어와 힌디어를 섞는 것(code-switching)은 오류가 아니라 일반적인 현상입니다. 엔터프라이즈 백엔드는 데이터를 영어 또는 로마자 형태로 저장하는 경우가 많습니다. 에이전트는 발화된 언어와 백엔드 사이에서 식별자를 변경하지 않고 전달하고, tool의 출력을 발신자에게 읽어 주기 전에 번역하며, 허용되는 차용어와 잘못된 언어로 된 응답을 구분해야 합니다.

## EVA-Bench를 현실적인 다국어 환경으로 확장하기 {#section-2}

EVA의 시나리오는 세 가지 엔터프라이즈 도메인(항공사 CSM, 의료 HR 및 IT 서비스 관리 또는 ITSM)을 아우르며, 각 대화는 두 세트의 metric으로 점수화됩니다. task completion, faithfulness, speech fidelity를 결합한 정확도(EVA-A)와 conversation progression, conciseness, turn taking을 다루는 conversational experience(EVA-X)입니다. 벤치마크에 관한 전체 내용은 [EVA-Bench paper](https://arxiv.org/abs/2605.13841)와 [project website](https://servicenow.github.io/eva/)에서 확인할 수 있습니다.

이번 릴리스는 영어, European French, European Spanish, Italian, German, Dutch, Japanese, Korean, Hindi를 다루며, 각 언어에서 세 도메인 전체를 포함합니다. 위에서 설명한 언어별 과제를 평가하기 위해 EVA를 두 가지 방식으로 확장했습니다. 시나리오 데이터를 현지화하고, metric에 언어 인식형 judge guidance를 추가했습니다.

### 현지화된 데이터

각 시나리오는 원래의 task와 business policy를 유지하므로 결과를 영어와 비교할 수 있습니다. 발신자에게 표시되는 콘텐츠는 각 환경에 맞게 현지화됩니다. 여기에는 발신자 이름(현지 문자 및 해당하는 경우 로마자 형태), 전화번호, 첫 요청과 인사말이 포함됩니다. 각 현지화 값은 user simulator의 지침, tool database, expected outcome에 일관되게 적용되므로 모든 시나리오를 모든 언어에서 동일한 방식으로 해결할 수 있습니다. 다음은 항공사 시나리오를 프랑스어와 한국어에 맞게 현지화한 예입니다.

[![image](https://cdn-uploads.huggingface.co/production/uploads/64e7ac350c47bf287ca307ef/EHO4iUm6k5jHBREzJoQKM.png)](https://cdn-uploads.huggingface.co/production/uploads/64e7ac350c47bf287ca307ef/EHO4iUm6k5jHBREzJoQKM.png)

### 언어 인식형 Metric

우리는 훈련받은 원어민 언어학자들과 협력해 EVA의 LLM judge를 위한 언어별 guidance를 작성했습니다. 이 guidance를 통해 다음을 반영합니다.

- Speech fidelity는 문자, 숫자와 시간에 대한 유효한 현지 발음과 읽기를 허용합니다.

- Faithfulness는 정착된 차용어와 잘못된 언어로 된 콘텐츠를 구분하고, 에이전트가 설정된 성별로 자신을 지칭하는지 확인하며, 결과에 영향을 미치는 모호성을 에이전트가 해결했는지 확인합니다.

- Conciseness는 불필요한 반복에는 여전히 감점을 적용하면서, 해당 언어에서 일반적으로 사용하는 정중함, 경칭과 문장 길이를 허용합니다.

- Conversation progression은 일부 언어에서 문자와 숫자처럼 동일하게 들리는 값이나 여러 방식으로 쓸 수 있는 이름을 처리하며, 이러한 모호성 때문에 명확화 질문이 필요했는데도 에이전트가 질문하지 않은 경우 감점합니다.

아래 표는 각 과제 범주가 어떻게 다뤄지는지 요약합니다.

[![image](https://cdn-uploads.huggingface.co/production/uploads/64e7ac350c47bf287ca307ef/LfPaZvO1eFM0MeXd6MKKk.png)](https://cdn-uploads.huggingface.co/production/uploads/64e7ac350c47bf287ca307ef/LfPaZvO1eFM0MeXd6MKKk.png)

## 실제 환경에서 나타나는 언어별 실패 {#section-3}

다음 발췌문은 평가 실행에서 가져온 것입니다. 각 transcript는 원래 언어와 영어 번역으로 표시하며, tool 호출에는 예상된 인수와 에이전트가 실제로 제출한 인수가 나타납니다.

### 문자–숫자 동음이형

일본어 IT 지원 대화에서 발신자는 진단 코드를 정정하면서 모호한 각 문자가 문자인지 숫자인지 표시합니다. 그러나 발신자가 문자라고 명시했는데도 에이전트가 숫자를 기록하여 레코드가 잘못 업데이트되었습니다.
[![image](https://cdn-uploads.huggingface.co/production/uploads/64e7ac350c47bf287ca307ef/NgNwFI9wZm0I5mlQqoVsb.png)](https://cdn-uploads.huggingface.co/production/uploads/64e7ac350c47bf287ca307ef/NgNwFI9wZm0I5mlQqoVsb.png)

### 화자의 성별 일치

프랑스어 시설 관리 대화에서 에이전트는 여성 화자 persona로 설정되어 있지만 남성형을 사용합니다.

[![image](https://cdn-uploads.huggingface.co/production/uploads/64e7ac350c47bf287ca307ef/HWfqcBppjLGu6QWfM90dw.png)](https://cdn-uploads.huggingface.co/production/uploads/64e7ac350c47bf287ca307ef/HWfqcBppjLGu6QWfM90dw.png)

### 문자 체계를 넘나드는 철자 발화 식별자

발신자는 액세스하려는 애플리케이션의 이름(Datadog)을 힌디어 문자 이름으로 철자를 말하지만, 에이전트는 힌디어 문자 이름을 라틴 문자 필드로 변환하는 과정에서 I를 하나 더 붙여 조회에 실패했습니다. 이 대화에서 “Datadog”과 “match”처럼 힌디어와 영어를 일반적으로 섞어 쓰는 것은 감점되지 않습니다. 힌디어에서 영어로 code-switching하는 것은 흔하기 때문입니다.

[![image](https://cdn-uploads.huggingface.co/production/uploads/64e7ac350c47bf287ca307ef/qlRmbqimwCBPAkUSGcNlT.png)](https://cdn-uploads.huggingface.co/production/uploads/64e7ac350c47bf287ca307ef/qlRmbqimwCBPAkUSGcNlT.png)

## 다국어 성능을 특성화하는 방법 {#section-4}

각 시스템에 세 가지 질문을 던지며, 각 질문에는 고유한 측정 방법이 있습니다.

- 특정 언어에서 시스템은 얼마나 잘 수행하는가? 모든 시스템과 언어에 대해 pass@1 및 각 metric의 점수를 보고하며, 세 도메인은 동일한 가중치로 반영합니다. 구간은 각 도메인 내 시나리오를 10,000회 재표본 추출해 얻은 95% bootstrap 구간입니다.

- 특정 언어의 성능은 영어와 유의하게 다른가? 더 나은가, 더 나쁜가? 영어 대비 delta를 보고합니다. 즉 각 시스템, 언어와 metric에 대해 동일한 시나리오에서 현지화된 점수에서 영어 점수를 뺀 값을 각 도메인 내에서 평균하고 도메인 간 동일한 가중치를 적용하며, 95% paired-bootstrap 구간을 함께 제시합니다. 유의성은 paired permutation test로 판단하고, 384개 검정(6개 시스템 × 8개 언어 × 8개 metric)으로 구성된 검정 집합 전체에 대해 Holm–Bonferroni를 사용해 다중 비교를 보정한 p-value를 사용합니다. Delta는 0–100 척도의 점수입니다.

- 여러 언어에서 시스템은 어떻게 수행하는가? 영어를 포함한 9개 언어 모두에서 점수가 산출된 시나리오를 대상으로 두 가지 다국어 점수를 계산해 보고합니다. Multilingual pass@1은 각 시나리오의 pass@1을 9개 언어에 대해 평균합니다. Multilingual pass^k는 모든 언어에서 통과한 경우에만 시나리오를 통과로 계산합니다. 두 점수 모두 0–1 척도입니다.

## 결과 {#section-5}

9개 언어의 213개 모든 시나리오에서 6개 시스템을 평가했습니다.

- Speech-to-speech 모델: Grok Voice 3.0, Gemini 3.8 Live, Gemini 3.8 Live Extended Thinking (Low), GPT Realtime 2.1

- Cascaded 시스템: Cartesia Managed Agents (Ink-2 + GPT-5.5 + Sonic 3.6) 및 ElevenAgents (Scribe v2 Realtime + GPT-6.2-sol + Eleven Flash v2.5)

모든 시스템은 영어보다 다른 8개 언어에서 점수가 낮습니다. 시스템과 언어 전체의 평균을 구하면 EVA-A pass@1은 영어보다 17점 낮고 EVA-X pass@1은 11점 낮습니다. 영어와의 평균 pair-wise delta를 보면 384개 paired gap 중 153개가 0보다 유의하게 낮습니다. 하락 폭은 결코 균일하지 않으며, 네 가지 패턴이 두드러집니다.

### 발견 1: 영어 순위는 모든 언어에서 유지되지 않는다

영어에서 선두인 시스템이 특정 언어에서는 중위권으로 떨어질 수 있습니다. 일본어에서 영어 정확도가 가장 높은 두 시스템인 Cartesia Managed Agents(0.86)와 ElevenAgents(0.79)는 각각 0.32와 0.26으로 하락해 Gemini 3.8 Live Extended Thinking (Low)의 0.50보다 낮아집니다. 한국어에서 Cartesia Managed Agents는 experience 기준으로 2위에서 꼴찌로 떨어지며, 점수가 0.96에서 0.35로 하락합니다.

### 발견 2: 일부 언어는 다른 언어보다 훨씬 어렵다

영어와 비교하면 시스템은 일본어와 한국어에서 정확도 측면의 어려움을 가장 크게 겪습니다. EVA-A pass@1은 평균적으로 영어보다 각각 35점과 26점 낮으며, 두 언어 모두에서 6개 시스템 전체의 하락이 유의합니다. 독일어는 영어와 가장 가깝습니다(평균 6점 낮고, 한 시스템에서 유의함).
[![Tab 1 chart](https://cdn-uploads.huggingface.co/production/uploads/66d0b470cc4d59dba5c70879/ScAO8Xqqn38jo99dpPk5e.png)](https://cdn-uploads.huggingface.co/production/uploads/66d0b470cc4d59dba5c70879/ScAO8Xqqn38jo99dpPk5e.png)
Experience는 독일어, 프랑스어와 스페인어에서 거의 변하지 않습니다. 이 언어들에서는 어떤 시스템의 EVA-X pass@1도 영어 점수보다 유의하게 낮지 않습니다. 한국어와 힌디어에서 EVA-X pass@1은 평균적으로 영어보다 각각 29점과 18점 낮으며, 각 언어에서 6개 시스템 중 5개의 하락이 유의합니다. 이러한 평균은 시스템 간 큰 차이를 가릴 수 있다는 점에 유의해야 합니다. 한국어에서 ElevenAgents의 EVA-X pass@1은 영어보다 불과 4.2점 낮지만, Cartesia Managed Agents는 61.2점 낮습니다. 한 시스템에서 영어보다 훨씬 어려운 언어가 다른 시스템에서는 영어와 비슷할 수 있습니다.

### 발견 3: 시스템은 일부 metric에서 다른 metric보다 더 큰 어려움을 겪는다

각 metric에 대해 48개의 시스템–언어 쌍에서 영어와의 delta를 평균합니다. 다른 metric과 비교하면 conversation progression(−9.0점), faithfulness(−8.5), task completion(−8.3)의 평균 delta가 가장 큽니다. Speech fidelity(−4.0)와 conciseness(−2.2)의 평균 delta는 더 작지만(약 절반 이하), 영어보다 유의하게 낮은 경우의 빈도는 비슷합니다. 각각 48개 쌍 중 20개와 19개로, faithfulness는 22개, conversation progression은 18개, task completion은 15개입니다. Turn taking의 평균 delta는 0에 가깝습니다(−0.7).
[![image](https://cdn-uploads.huggingface.co/production/uploads/64e7ac350c47bf287ca307ef/uUb6zewt3klgSyUQ1cTjZ.png)](https://cdn-uploads.huggingface.co/production/uploads/64e7ac350c47bf287ca307ef/uUb6zewt3klgSyUQ1cTjZ.png)

Faithfulness와 task completion은 언어별 세부 사항을 정확히 처리하는 데 달려 있습니다. 위의 예시처럼 같은 소리를 내는 문자 대신 숫자를 기록하거나, 철자를 말한 이름을 변경하거나, 잘못된 언어로 답하는 에이전트는 task 또는 faithfulness 검사를 통과하지 못합니다. Conversation progression도 관련된 이유로 하락할 가능성이 큽니다. 에이전트가 식별자를 계속 잘못 알아들으면 대화가 반복적인 확인이나 명확화 요청에서 멈추기 때문입니다. 많은 쌍에서 speech fidelity가 소폭 하락하는 것은 음성 합성 시스템이 영어가 아닌 언어에서 문자, 숫자와 기타 식별자를 덜 안정적으로 읽는 현상과 일치합니다.
EVA-A pass@1과 EVA-X pass@1은 각각의 세 metric을 모두 통과해야 하므로 단일 metric보다 더 크게 하락할 수 있습니다(−16.5 및 −10.6).

### 발견 4: 모든 언어에서 정확한 시스템은 없다

영어에서 대부분의 시나리오를 통과하는 시스템조차 9개 언어 모두에서 통과하는 시나리오는 거의 없습니다. 정확도 측면에서 Cartesia Managed Agents는 영어 시나리오의 86%를 통과하지만 모든 언어에서 통과하는 비율은 7%에 불과하며, 어떤 시스템도 모든 언어에서 12%를 초과하지 못합니다. Experience 측면에서는 ElevenAgents만이 언어 전반에서 일관된 성능을 보이며 9개 언어 모두에서 시나리오의 71%를 통과합니다. 다음으로 성능이 좋은 시스템은 23%에 그칩니다.

[![image](https://cdn-uploads.huggingface.co/production/uploads/64e7ac350c47bf287ca307ef/AwZpSwUuJ8_JxJV-GRDvE.png)](https://cdn-uploads.huggingface.co/production/uploads/64e7ac350c47bf287ca307ef/AwZpSwUuJ8_JxJV-GRDvE.png)

Multilingual pass@1은 9개 언어에서 한 시나리오의 pass@1을 평균하므로 두 값 사이에 위치합니다.
구간과 유의성을 포함한 모든 시스템, 언어와 metric의 전체 결과는 [EVA website](https://servicenow.github.io/eva/#results)에서 확인할 수 있습니다.

## 한계 {#section-6}

- 시스템. 소수의 음성 에이전트 시스템만 평가하므로 결과는 일반적인 음성 에이전트가 아니라 이러한 시스템을 설명합니다.

- 언어 범위. 9개 언어에는 널리 사용되는 많은 언어와 언어 유형이 포함되지 않습니다. 여기에는 만다린과 같은 성조 언어와 아랍어와 같은 오른쪽에서 왼쪽으로 쓰는 문자가 포함됩니다.

- 원어민 시나리오가 아닌 현지화된 시나리오. 모든 시나리오는 동일한 task와 policy를 유지하면서 영어 원본에서 변형되었습니다. 이를 통해 결과를 비교할 수 있지만, 특정 지역이나 문화에 고유한 workflow 또는 서비스 기대치는 포착하지 못합니다.

- 시뮬레이션된 발신자. 발신자는 합성 음성으로 시뮬레이션됩니다. 실제 발신자는 시뮬레이터가 재현하지 못하는 억양, 방언, 비유창성 및 배경 조건을 보입니다.

- Judge 신뢰성. 원어민 언어학자가 judge guidance에 참여했지만, LLM judge는 일부 언어에서 영어보다 정확도가 낮을 수 있습니다.

- Trial. 리소스 제약으로 인해 영어 실행은 시나리오당 3회, 현지화된 실행은 1회 수행했습니다.

## 추가 언어로의 확장 {#section-7}

이번 릴리스는 영어(`en`), European French(`fr`), European Spanish(`es`), German(`de`), Hindi(`hi`), Italian(`it`), Dutch(`nl`), Japanese(`ja`), Korean(`ko`)을 다루며, 각 언어에서 세 도메인 전체를 포함합니다.

이 언어 외의 언어를 사용한다면 EVA-Bench에는 추가 언어와 locale을 쉽게 추가할 수 있는 도구가 포함되어 있습니다. generation script는 현지화된 발신자 이름과 첫 요청을 생성하고, alias와 인사말을 번역하며, 새 언어를 등록하고, speech-recognition normalization과 user simulator를 위한 초기 configuration file을 만들고, 언어 인식형 judge guidance를 생성합니다.

이는 시작점으로 활용할 수 있지만, 생성된 데이터와 judge guidance를 대상 locale의 화자가 검토하도록 하는 것이 여전히 권장됩니다. 그런 다음 평가를 실행하려면 호환되는 user simulator voice와 speech provider를 선택하기만 하면 됩니다. 규모를 확장하기 전에 database-integrity test와 샘플 대화의 수동 검토를 완료해야 합니다. 전체 지침은 repository의 [language-extension guide](https://github.com/ServiceNow/eva/blob/main/README.md#adding-a-language)에 있습니다.

## 핵심 요약 {#section-8}

- 영어 순위는 모든 언어에서 유지되지 않는다. Cartesia Managed Agents와 ElevenAgents는 영어 정확도에서 선두이지만 일본어에서는 Gemini 3.8 Live Extended Thinking (Low)에 뒤처지며, Cartesia Managed Agents는 한국어 experience에서 2위에서 꼴찌로 떨어집니다.

- 일부 언어는 다른 언어보다 훨씬 어렵다. 일본어와 한국어에서는 6개 시스템 모두의 정확도가 유의하게 낮아지는 반면, 독일어는 영어와 가장 가깝게 유지됩니다. Experience는 독일어, 프랑스어와 스페인어에서 거의 변하지 않지만 한국어와 힌디어에서는 하락합니다.

- 시스템은 일부 metric에서 다른 metric보다 더 큰 어려움을 겪는다. Conversation progression, faithfulness와 task completion은 영어와의 평균 delta가 가장 큽니다. Speech fidelity와 conciseness는 delta가 더 작지만 유의하게 낮아지는 빈도는 비슷하며, turn taking은 거의 변하지 않습니다.

- 모든 언어에서 정확한 시스템은 없다. 어떤 시스템도 9개 언어 모두에서 정확도 기준 시나리오의 12%를 초과해 통과하지 못합니다. Experience에서는 ElevenAgents만 일관된 성능을 유지하며 9개 언어 모두에서 71%를 통과합니다.

## 향후 연구 {#section-9}

다음 단계로 EVA-Bench를 발신자의 끼어들기와 back-channeling을 포함한 더욱 까다롭고 현실적인 대화 조건으로 확장하고 있습니다.

## 참고문헌 {#section-10}

- T. Bogavelli et al. “EVA-Bench: A New End-to-end Framework for Evaluating Voice Agents.” arXiv:2605.13841, 2026. [https://arxiv.org/abs/2605.13841](https://arxiv.org/abs/2605.13841)

- G.-T. Lin, C. Chen, Z. Chen and H.-Y. Lee. “Full-Duplex-Bench-v3: Benchmarking Tool Use for Full-Duplex Voice Agents Under Real-World Disfluency.” arXiv:2604.04847, 2026. [https://arxiv.org/abs/2604.04847](https://arxiv.org/abs/2604.04847)

- J. Meyer, S. Shayegan, R. Tambi, A. Khan, S. Kim, V. Shih, M. Jamei and A. Partovi. “VAmoS Bench: Voice Agent Simulation Bench.” arXiv:2607.27453, 2026. [https://arxiv.org/abs/2607.27453](https://arxiv.org/abs/2607.27453)
