---
layout: post
title: "Hugging Face의 오픈 소스 현황: 2026년 가을"
author: dailybot
categories: [Translation, HuggingFace]
thumbnail: https://cdn-uploads.huggingface.co/production/uploads/62543749b777cd32720675c2/SnilgYSOf23n9dCGV1AqM.png
image: assets/images/blog/posts/2026-11-30-state-of-os-hf-fall-2026/thumbnail.png
authors:
  - user: huggingface
slug: "state-of-os-hf-fall-2026"
source_url: "https://huggingface.co/blog/huggingface/state-of-os-hf-fall-2026"
source_published_date: "2026-11-30"
source_published_at: "2026-11-30T22:15:02+00:00"
locale: "ko"
translation_status: "draft"
translator: "openai"
---

* TOC
{:toc}
<!--toc-->
_이 글은 Hugging Face 블로그의 [State of Open Source on Hugging Face: Fall 2026](https://huggingface.co/blog/huggingface/state-of-os-hf-fall-2026)를 한국어로 번역한 글입니다._

<!-- Source: https://huggingface.co/blog/huggingface/state-of-os-hf-fall-2026 -->

---

<!--
Review instructions:
- Verify the Korean translation against the source post.
- Preserve technical meaning, code blocks, links, headings, model names, API names, and product names.
-->

# Hugging Face의 오픈 소스 현황: 2026년 가을

이 글에서는 전반적인 오픈 소스 AI 생태계를 살펴보고 2026년 여름 이후의 변화를 조명합니다. 정기적으로 발행하는 오픈 소스 현황 보고서의 발행 빈도를 높일 필요가 생겼으며, 이번 글은 [2026년 여름](https://huggingface.co/blog/state-of-open-models-summer-2026), [2026년 봄](https://huggingface.co/blog/huggingface/state-of-os-hf-spring-2026), 그리고 [2025년](https://huggingface.co/blog/evijit/hf-hub-ecosystem-overview)에 수행한 이전 분석을 기반으로 합니다.

Hugging Face에서 여러 지표로 나타나는 커뮤니티 활동과 Hugging Face 플랫폼 외부의 출판물 등 인접 주제를 모두 포함해, 전반적인 오픈 소스 생태계에 대한 분석을 공유합니다.

오픈 모델은 이제 기록적인 속도로 받아들여지고 있습니다. Qwen의 Qwen3.8-27B는 출시 첫 달에 Hugging Face 좋아요를 13,000개 이상 받아 역대 모든 모델 출시 중 가장 빠른 도입 속도를 기록했으며, 3개월 이내에 18,000개를 넘어섰습니다. 현재 좋아요를 가장 많이 받은 오픈 모델의 대다수는 중국에 기반을 둔 연구소에서 나옵니다. Qwen, Kimi, DeepSeek가 대표적입니다. 오픈 모델 전체는 이제 독점 프런티어 모델보다 불과 몇 개월 뒤처져 있으며, 비용은 대략 10분의 1 수준입니다.

서구의 오픈 프런티어는 이번 가을 커뮤니티에서 선호하는 모델을 다수 출시했습니다. Thinking Machines, Mistral, Meta, NVIDIA, Reflection은 빠르게 좋아요를 쌓았습니다.

주권과 오픈 소스는 기본적으로 함께 논의되는 요소가 되었으며, 프랑스의 Mistral, 스위스의 Apertus, 한국의 대표 모델들이 주요 출시 사례를 만들었습니다.

또한 오픈 소스의 물결은 챗봇을 넘어 확산되고 있습니다. Hugging Face의 로보틱스 데이터셋과 평가 데이터셋은 모두 1년 만에 15배 증가했습니다.

## 오픈 소스의 성장 {#section-1}

커뮤니티와 리포지터리는 그 어느 때보다 빠르게 성장하고 있습니다. 현재 Hub에는 공개 모델 300만 개 이상, 데이터셋 100만 개, Spaces 150만 개가 호스팅되어 있으며, 올해 리포지터리 성장량은 10개월 동안 약 200만 개로 추정됩니다.

[![image-1](https://huggingface.co/datasets/irenesolaiman/state-of-os-fall-2026/resolve/main/images/image-1.png)](https://huggingface.co/datasets/irenesolaiman/state-of-os-fall-2026/resolve/main/images/image-1.png)

[![image-2](https://huggingface.co/datasets/irenesolaiman/state-of-os-fall-2026/resolve/main/images/image-2.png)](https://huggingface.co/datasets/irenesolaiman/state-of-os-fall-2026/resolve/main/images/image-2.png)[![image-3](https://huggingface.co/datasets/irenesolaiman/state-of-os-fall-2026/resolve/main/images/image-3.png)](https://huggingface.co/datasets/irenesolaiman/state-of-os-fall-2026/resolve/main/images/image-3.png)

#### 오픈 모델은 프런티어에 얼마나 가까워졌을까?

[![image-4](https://huggingface.co/datasets/irenesolaiman/state-of-os-fall-2026/resolve/main/images/image-4.png)](https://huggingface.co/datasets/irenesolaiman/state-of-os-fall-2026/resolve/main/images/image-4.png)[![image-5](https://huggingface.co/datasets/irenesolaiman/state-of-os-fall-2026/resolve/main/images/image-5.png)](https://huggingface.co/datasets/irenesolaiman/state-of-os-fall-2026/resolve/main/images/image-5.png)

오픈 모델은 코딩과 도구 사용 전반에서 주요 독점 시스템과 경쟁하는 한편, 유능한 AI의 가격에 상당한 압박을 가하고 있습니다. [AI World's Composite Leaderboard](https://aileaderboard.franri.dev/scatter?logo=1&color=white&view=date)에 따르면, 주요 오픈 모델 출시는 벤치마크에 따라 비슷한 점수에 도달한 독점 모델보다 대략 2~5개월 뒤처져 있습니다. 한편 오픈 모델은 토큰 가격을 크게 낮추면서도 경쟁력 있는 기능을 제공합니다. 예를 들어 [GLM-5.2](https://huggingface.co/zai-org/GLM-5.2)는 [Design Arena의 단일 턴 HTML 웹 디자인 평가에서 Claude Fable 5를 앞섰으며](https://notes.designarena.ai/how-glm-5-2-beat-fable-5-at-website-design/), 공개된 출력 토큰 가격은 백만 토큰당 $4.40으로 $50인 Claude Fable 5의 10분의 1 수준입니다. 프런티어는 기능뿐 아니라 경제성 측면에서도 발전하고 있어, 동일한 예산으로 더 많은 애플리케이션을 실현할 수 있게 합니다.

[![image-6](https://huggingface.co/datasets/irenesolaiman/state-of-os-fall-2026/resolve/main/images/image-6.png)](https://huggingface.co/datasets/irenesolaiman/state-of-os-fall-2026/resolve/main/images/image-6.png)

오픈 모델은 코딩 및 에이전트 평가에서 프런티어 수준 또는 그에 가까운 위치를 확고히 차지했습니다. [Moonshot이 공개한 Kimi K3 평가](https://huggingface.co/moonshotai/Kimi-K3#3-evaluation-results)에서 이 모델은 GPQA Diamond에서 93.5%를 기록해 GPT-5.5와 동일한 수준이며 GPT-5.6 Sol의 94.1%에 근접했습니다. Terminal-Bench 2.1에서는 88.3%에 도달했으며, Claude Fable 5는 88.0%, GPT-5.6 Sol은 88.8%를 기록했습니다. 다만 개발자가 보고한 이러한 터미널 결과는 서로 다른 harness를 사용합니다. 독립적인 소프트웨어 엔지니어링 평가에서도 비슷한 경쟁력이 나타납니다. 모델 전반에 동일한 mini-swe-agent harness를 사용하는 [DeepSWE의 9월 leaderboard](https://deepswe.datacurve.ai/)에서 [GLM-5.3](https://huggingface.co/zai-org/GLM-5.3)와 [Kimi K3](https://huggingface.co/moonshotai/Kimi-K3)는 모두 과제의 69%를 해결했으며, Fable 5는 70%, 선두 모델은 74%였습니다. 여기서도 비용 우위가 과제 수준에서 유지됩니다. [GLM-5.3](https://huggingface.co/zai-org/GLM-5.3)의 과제당 평균 비용은 $3.99로 Fable 5의 $13.41보다 약 70% 낮았고, 완료율 차이는 1퍼센트포인트에 불과했습니다.

특히 과학 연구에서 따라잡기의 양상은 고르지 않습니다. 10월에 출시된 [Artificial Analysis’s Intelligence Index v5](https://artificialanalysis.ai/articles/artificial-analysis-intelligence-index-v5)에는 Terminal-Bench-Science와 더 어려운 CritPt 물리 벤치마크 하위 집합이 새로 도입되었으며, 두 항목은 합쳐서 지수의 4분의 1을 차지합니다. 출시 당시 가중치를 공개한 가장 강력한 모델인 [DeepSeek V4.1 Flash](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1017) 1017과 [GLM-5.3](https://huggingface.co/zai-org/GLM-5.3)의 종합 점수는 32점으로, Claude Opus 5.5의 58점에 못 미쳤습니다. 70개의 과학 연구 워크플로에서 에이전트를 평가하는 Terminal-Bench-Science에서 [DeepSeek V4.1 Flash](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1017) 1017은 다운로드 가능한 가중치를 제공하는 모델 중 13%로 선두였지만, GPT-6 Astra는 63%를 기록했으며 테스트된 대부분의 오픈 모델은 10% 미만이었습니다. 그러나 이 격차는 줄어들 것으로 예상합니다. [BioMysteryBench](https://llm-stats.com/benchmarks/biomysterybench)와 같은 도메인 특화 벤치마크에서 [Kimi K3.1](https://huggingface.co/moonshotai/Kimi-K3.1-Pro)은 80.6%를 기록해 Claude Opus 5.5의 89.3%에 근접했으며, [과학 데이터로 midtraining하기](https://huggingface.co/spaces/HuggingFaceBio/Carbon-X-Release)나 [도메인 특화 harness](https://huggingface.co/blog/dlouapre/physics-intern)와 같은 오픈 기법이 과학적 개방성을 유지하면서 격차를 빠르게 좁히고 있습니다.

## 오픈 데이터셋 {#section-2}

2026년 5월 Hugging Face의 데이터셋 수가 110만 개를 넘어선 것은 AI 역량을 오픈 생태계에서 계속 발전시키는 데 공유 가능한 데이터가 얼마나 중요한지를 보여줍니다. 데이터셋 업로드는 여전히 매우 분산되어 있으며, 데이터셋의 81%는 개인 사용자, 19%는 조직에서 업로드합니다. 조직은 데이터셋 업로드에서 작은 비중만 차지하지만, Hub의 전체 누적 다운로드 38억 건 중 절반을 담당합니다. 누적 다운로드는 2025년 2월부터 2026년 9월 사이에 거의 3배 증가했습니다.

#### 로보틱스 데이터셋의 부상

가장 주목할 만한 변화 중 하나는 로보틱스 데이터셋의 폭발적인 증가입니다. 로보틱스는 2022년 약 50개 모델 과제 중 40위에서 2026년 2위로 올라섰습니다. 자신의 로봇을 기록한 수천 명이 업로드한 로보틱스 데이터셋은 이제 텍스트 생성 외의 모든 과제 범주보다 많습니다.

[![image-7](https://huggingface.co/datasets/irenesolaiman/state-of-os-fall-2026/resolve/main/images/image-7.png)](https://huggingface.co/datasets/irenesolaiman/state-of-os-fall-2026/resolve/main/images/image-7.png)

#### 데이터셋 모달리티

Hub에서 가장 인기 있는 모달리티는 텍스트, 이미지, 오디오, 비디오부터 표 형식, 시계열, 3D, 문서, 지리공간 데이터까지 다양합니다. 텍스트가 여전히 가장 큰 범주로, 8월부터 10월 사이에 63,199개의 신규 데이터셋이 태그되었습니다. 그 뒤를 표 형식(48,633)과 비디오(22,728)가 이었습니다. 흥미롭게도 가장 빠르게 성장한 모달리티는 지리공간 데이터로, 해당 데이터셋은 전년 대비 거의 19배 증가했습니다. 이는 실제 세계의 지리 및 환경 데이터를 AI 개발에 활용하려는 관심이 확대되고 있음을 시사합니다.

[![image-8](https://huggingface.co/datasets/irenesolaiman/state-of-os-fall-2026/resolve/main/images/image-8.png)](https://huggingface.co/datasets/irenesolaiman/state-of-os-fall-2026/resolve/main/images/image-8.png)

## 오픈 빌더들은 무엇을 사용하고 있을까? {#section-3}

오픈 모델에 대한 전반적인 관심이 증가하면서 모델의 인기도 함께 높아졌습니다. 상위 모델을 대상으로 다운로드, 파생 모델, 좋아요를 비롯한 여러 지표를 종합해 살펴봅니다.

#### 인기와 좋아요

오픈 모델의 인기와 빌더 수 증가로 인해 새로 출시된 모델의 좋아요 수가 기록적인 속도로 급증하고 있습니다.

[![image-9](https://huggingface.co/datasets/irenesolaiman/state-of-os-fall-2026/resolve/main/images/image-9.png)](https://huggingface.co/datasets/irenesolaiman/state-of-os-fall-2026/resolve/main/images/image-9.png)

지역별로 보면 2026년 좋아요를 가장 많이 받은 모델의 대다수는 빠르게 중국에서 개발된 모델이 되었습니다. 미국 모델은 높은 인기 순위에 오르내리기를 반복했습니다. Black Forest Lab의 Flux-1은 여전히 높은 좋아요 수를 유지하고 있으며, 새로운 Flux 변형 모델과 발표가 원본 리포지터리의 참여를 높이고 있습니다.

[![image-10](https://huggingface.co/datasets/irenesolaiman/state-of-os-fall-2026/resolve/main/images/image-10.png)](https://huggingface.co/datasets/irenesolaiman/state-of-os-fall-2026/resolve/main/images/image-10.png)

빌더들이 새 모델에 참여하는 속도는 전례가 없습니다. 현재 Hugging Face에서 가장 좋아요를 많이 받은 모델인 [Qwen 3.8 27B](https://huggingface.co/Qwen/Qwen3.8-27B)는 2026년 8월에 출시되어 3개월도 되지 않아 좋아요 약 19k개에 도달했습니다. 마찬가지로 2026년 7월에 출시된 [Kimi K3](https://huggingface.co/moonshotai/Kimi-K3)도 출시 첫 달에 수직에 가까운 성장세를 보였습니다. 이에 비해 2026년 출시 이전에는 참여도가 꾸준히 증가하다가 정체되는 양상이었습니다.

[![image-11](https://huggingface.co/datasets/irenesolaiman/state-of-os-fall-2026/resolve/main/images/image-11.png)](https://huggingface.co/datasets/irenesolaiman/state-of-os-fall-2026/resolve/main/images/image-11.png)

#### 파생 모델과 모델 구축

Qwen은 여전히 빌더들이 파생 모델을 만드는 데 가장 많이 사용하는 모델이며, 현재 파생 모델이 180k개를 넘습니다.

[![image](https://cdn-uploads.huggingface.co/production/uploads/63a369d98c0c89dcae3b8329/CiWUJH_CU0RF3LK2Akfsc.png)](https://cdn-uploads.huggingface.co/production/uploads/63a369d98c0c89dcae3b8329/CiWUJH_CU0RF3LK2Akfsc.png)

#### 연구에서의 오픈 모델

오픈 가중치 모델은 연구 수행에 크게 의존되고 있으며, 특히 주요 출판 venues에서 그렇습니다.

최근 NeurIPS, ICLR, ICML에서 발표된 논문을 보면 폐쇄형 모델보다 오픈 가중치 모델을 언급한 논문이 더 많았고, 오픈 모델만 활용한 논문은 폐쇄형 모델만 활용한 논문보다 3배 많았습니다.

[![image-12](https://huggingface.co/datasets/irenesolaiman/state-of-os-fall-2026/resolve/main/images/image-12.png)](https://huggingface.co/datasets/irenesolaiman/state-of-os-fall-2026/resolve/main/images/image-12.png)

[https://huggingface.co/spaces/irenesolaiman/safety-open-weights-conferences](https://huggingface.co/spaces/irenesolaiman/safety-open-weights-conferences)

#### 오픈 에이전트와 harness

가장 인기 있는 오픈 harness 가운데 OpenClaw, Hermes, opencode는 GitHub에서 여전히 가장 많은 star를 받고 있습니다.

[![image-13](https://huggingface.co/datasets/irenesolaiman/state-of-os-fall-2026/resolve/main/images/image-13.png)](https://huggingface.co/datasets/irenesolaiman/state-of-os-fall-2026/resolve/main/images/image-13.png)

오픈 harness는 오픈 모델과 함께 가장 많이 사용됩니다. OpenRouter에 따르면 DeepSeek와 GLM의 최신 모델 출시는 비슷한 트래픽을 차지하며, 합산해 전체 요청의 5분의 1에 도달합니다. 상위 모델 가운데 오픈 모델은 harness를 통한 전체 요청의 3분의 1을 차지합니다.

[![image-14](https://huggingface.co/datasets/irenesolaiman/state-of-os-fall-2026/resolve/main/images/image-14.png)](https://huggingface.co/datasets/irenesolaiman/state-of-os-fall-2026/resolve/main/images/image-14.png)

#### 사람들이 Hub에서 어떤 앱을 만들고 있을까?

개발자들은 Hugging Face에서 오픈 모델을 이미지 편집기와 음성 도구부터 문서 검색, 대시보드, 대화형 연구 환경에 이르기까지 점점 더 다양한 애플리케이션으로 전환하고 있습니다. 공개 Spaces 메타데이터를 분석한 결과 개발자들이 만드는 것에 상당한 변화가 나타났습니다. 에이전트, 도구, Model Context Protocol (MCP) 인프라는 2026년 1월부터 9월까지 분류 가능한 신규 Spaces의 약 20%를 차지했으며, 2024년의 3%에서 증가했습니다. 데이터, 문서, 검색 애플리케이션은 추가로 16%를 차지했고, 개발자 도구, 학습, 평가는 15%를 차지했습니다.

[![spaces_per_quarter_through_Q2_2026](https://cdn-uploads.huggingface.co/production/uploads/6413251362e6057cbb6259bd/Zfn2K_9qRLGjzO7LsDo6t.png)](https://cdn-uploads.huggingface.co/production/uploads/6413251362e6057cbb6259bd/Zfn2K_9qRLGjzO7LsDo6t.png)

또한 창의적 애플리케이션이 특히 큰 트래픽 비중을 끌어온다는 점도 확인했습니다. 공개 Hub 모델에 연결된 분류된 Spaces를 분석한 결과, 이미지 생성, 비디오 생성, 이미지 편집은 Spaces의 약 16%를 차지했지만 직전 1년 동안 방문의 45%를 받았습니다. [LongCat-Video-Avatar](https://huggingface.co/spaces/victor/LongCat-Video-Avatar-1.5)와 [Supertonic text-to-speech](https://huggingface.co/spaces/Supertone/supertonic-3) 같은 애플리케이션은 개발자들이 다른 사람이 사용하고 확장할 수 있는 인터페이스를 통해 모델 기능을 활용 가능하게 만드는 방식을 보여줍니다. 소형 모델도 중요한 역할을 합니다. Spaces의 약 44%는 10억 개 미만의 파라미터를 가진 모델의 애플리케이션을 선보이도록 구축되었습니다.

### 에이전트의 기여

코딩 에이전트는 이러한 개발 과정에 점점 더 참여하고 있으며 Hugging Face Hub의 일급 사용자로 자리 잡고 있습니다. Hub 활동을 분석한 결과 에이전트 태그가 지정된 클라이언트는 9월 신규 리포지터리의 약 7분의 1을 차지했으며, 여기에는 모델, 데이터셋, Spaces, 스토리지 버킷이 포함됩니다. 이러한 클라이언트를 통해 생성된 Spaces 수는 4월 약 3,000개에서 9월 6,500개로 두 배 이상 증가했습니다. 리포지터리 유형별로 보면 Kernel 리포지터리 사용자의 약 15.5%가 에이전트인 반면, 모델과 데이터셋에서는 약 4% 수준입니다. 이러한 워크플로는 [Hugging Face MCP server](https://huggingface.co/docs/hub/agents-mcp)와 [Skills](https://huggingface.co/docs/hub/agents-skills) 같은 인프라를 활용하며, 이를 통해 에이전트는 커뮤니티 리소스를 찾고 사용하고, 모델을 학습 및 평가하고, 애플리케이션을 구축할 수 있습니다.

[![image-16](https://huggingface.co/datasets/irenesolaiman/state-of-os-fall-2026/resolve/main/images/image-16.png)](https://huggingface.co/datasets/irenesolaiman/state-of-os-fall-2026/resolve/main/images/image-16.png)[![image-17](https://huggingface.co/datasets/irenesolaiman/state-of-os-fall-2026/resolve/main/images/image-17.png)](https://huggingface.co/datasets/irenesolaiman/state-of-os-fall-2026/resolve/main/images/image-17.png)

## 라이선스 현황 {#section-4}

라이선스는 표준적이고 허용적인 라이선스(MIT, Apache 2.0)와 맞춤형 라이선스가 혼합되는 양상으로 변하고 있습니다. 특히 20B~40B 파라미터의 소형 모델에는 전자가, 특히 1T 파라미터를 초과하는 대형 모델에는 후자가 적용됩니다. Kimi-K3, Mistral Large 4, [GLM-5.3](https://huggingface.co/zai-org/GLM-5.3)과 같은 모델의 맞춤형 라이선스에서 인기 있는 예외 조항은 model-as-a-service입니다.

[![image-18](https://huggingface.co/datasets/irenesolaiman/state-of-os-fall-2026/resolve/main/images/image-18.png)](https://huggingface.co/datasets/irenesolaiman/state-of-os-fall-2026/resolve/main/images/image-18.png)

## 서구의 (오픈) 프런티어 {#section-5}

Thinking Machines, Mistral, Meta, NVIDIA, Reflection이 가을에 출시한 서구 오픈 프런티어 모델의 물결은 서구 오픈 생태계가 출시 속도 측면에서 활기를 띠고 있음을 보여주었습니다. Thinking Machines의 Inkling-2-Mini는 13일 만에 좋아요 6,921개를 기록하며 Hub에서 서구 모델 중 가장 빠른 데뷔를 했고, 단 4일 만에 좋아요 1,000개를 넘어서 Hub에서 좋아요를 가장 많이 받은 모델 17위가 되었습니다.

[![Screenshot 2026-12-01 at 9.09.49 AM](https://cdn-uploads.huggingface.co/production/uploads/6413251362e6057cbb6259bd/aQ12GxatDAL8DEzSn9zJn.png)](https://cdn-uploads.huggingface.co/production/uploads/6413251362e6057cbb6259bd/aQ12GxatDAL8DEzSn9zJn.png)

전체 누적 다운로드 기준으로는 NVIDIA의 Nemotron 3.5 Lightning이 2.44M으로 선두이며, Meta의 Apache 라이선스 Muse-Glimmer-30B가 1.25M으로 뒤를 잇습니다. 가장 최근에 진입한 모델인 Thinking Machines의 Inkling-2 두 모델은 이번 달에 출시되어 아직 이러한 다운로드 수를 쌓을 시간이 없었지만, 추세는 강력합니다.[![image-20](https://huggingface.co/datasets/irenesolaiman/state-of-os-fall-2026/resolve/main/images/image-20.png)](https://huggingface.co/datasets/irenesolaiman/state-of-os-fall-2026/resolve/main/images/image-20.png)

## 주권 {#section-6}

오픈 소스 생태계는 디지털 주권과 주권 AI에 관한 논의에서 여전히 중심적인 역할을 합니다. [주권 AI](https://huggingface.co/blog/frimelle/sovereignty-and-open-source)는 [분산된](https://hai.stanford.edu/news/ai-sovereigntys-definitional-dilemma) 개념이지만, 일반적으로 현지 맥락에서 더 나은 성능을 내도록 모델을 조정하고, 국가 데이터에 대한 통제와 개인정보 보호를 강화하며, 핵심 전략 기술에 대한 국가적 자율성을 높이려는 목표를 뜻합니다. Hugging Face 정책 팀은 전 세계 국가의 [인기 주권 모델](https://huggingface.co/collections/hfpolicy/sovereign-ai-projects) 모음을 관리하고 있습니다. 주권 리포지터리와 모델은 AI 개발에 대한 더 큰 통제와 자율성을 추구하는 국가 또는 지역 정부의 명시적인 지원, 자금, 기타 직접적인 인센티브를 받아 개발된 아티팩트로 정의합니다.

지난 오픈 소스 현황 보고서 이후 주권 AI 프로젝트는 Hub에서 계속 탄력을 얻고 있으며, 아래 그림에 표시된 모델을 비롯한 여러 주권 모델이 지속적인 인기와 상당한 월간 다운로드 수를 유지하고 있습니다.

주목할 만한 사례로, 한국을 세계 3대 AI 개발 국가 중 하나로 확고히 자리매김하는 데 초점을 맞춘 [한국의 AI 국가대표 경쟁,](https://www.msit.go.kr/eng/bbs/view.do?sCode=eng&mId=4&mPid=2&bbsSeqNo=42&nttSeqNo=1212)에서는 LG AI, Upstage, SKT 등의 개발자가 경쟁력 있는 성능을 보이는 여러 오픈 모델을 출시했습니다. 모든 참가 개발자의 한국 주권 모델은 총 3천만 회 이상의 다운로드를 기록했습니다. 프랑스의 Mistral은 전체 오픈 모델 다운로드 수에서 계속 선두를 유지하며, 널리 인기 있는 주권 AI 아티팩트를 개발하는 데 지속적으로 중요한 역할을 하고 있음을 보여줍니다.

또한 새로운 주권 AI 이니셔티브가 계속 발표되고 있습니다. 예를 들어 2026년 여름 EU는 EU 국가 언어에 특화된 과제에서 높은 성능을 내도록 설계된 프런티어 오픈 모델을 구축하기 위해 EUROPA라는 개발자 컨소시엄을 [선정했습니다](https://digital-strategy.ec.europa.eu/en/news/commission-selects-europa-consortium-winner-frontier-ai-grand-challenge-project-build-european-open).

[![image-21](https://huggingface.co/datasets/irenesolaiman/state-of-os-fall-2026/resolve/main/images/image-21.png)](https://huggingface.co/datasets/irenesolaiman/state-of-os-fall-2026/resolve/main/images/image-21.png)

[![image-22](https://huggingface.co/datasets/irenesolaiman/state-of-os-fall-2026/resolve/main/images/image-22.png)](https://huggingface.co/datasets/irenesolaiman/state-of-os-fall-2026/resolve/main/images/image-22.png)

이러한 거시적 수치는 전반적인 추진력을 보여주는 사례이지만, 주권 AI는 사회 전반에 영향을 미치고 있습니다. 예를 들어 한국과 프랑스 같은 국가에서는 프로젝트가 정부와 산업 현장의 현지 배포를 촉진하고 있으며, [은행](https://www.koreatimes.co.kr/business/banking-finance/20260121/bok-teams-up-with-naver-to-launch-sovereign-ai-service), [제조](https://cybermagazine.com/news/how-mistral-ai-drives-sovereign-ai-adoption-in-manufacturing), [법률 분야](https://beta.gouv.fr/startups/investigation-cour-d-appel-de-paris.html)에서 비용, 통제, 데이터 주권 측면의 이점을 제공합니다.

[![image-23](https://huggingface.co/datasets/irenesolaiman/state-of-os-fall-2026/resolve/main/images/image-23.png)](https://huggingface.co/datasets/irenesolaiman/state-of-os-fall-2026/resolve/main/images/image-23.png)

Hugging Face 커뮤니티는 다양한 파생 기반 과제에 주권 모델을 사용합니다. 위 그림에서 보이듯이, 파인튜닝과 어댑터(즉 LoRA 활용)는 컬렉션에서 다운로드 수가 높은 모델을 기반으로 한 가장 일반적인 파생 모델인 경향이 있습니다.

특히 [Mistral 7B-Instruct-v0.3](https://huggingface.co/mistralai/Mistral-7B-Instruct-v0.3)을 비롯한 Mistral 아티팩트가 상당한 격차로 가장 인기 있는 기본 모델입니다. 그다음은 한국 모델(LGAI 및 Upstage 제작)과 스위스 모델(Swiss-AI 제작)입니다. 또한 빌더들은 추가적인 커스터마이징이나 양자화를 위한 기반으로 더 작고 효율적인 모델을 사용하는 경향이 있어, 더 넓은 개발자 커뮤니티에서 소형 모델이 유용함을 보여줍니다.

[![image-24](https://huggingface.co/datasets/irenesolaiman/state-of-os-fall-2026/resolve/main/images/image-24.png)](https://huggingface.co/datasets/irenesolaiman/state-of-os-fall-2026/resolve/main/images/image-24.png)

위 그림은 개인과 조직 모두 주권 모델을 기반으로 구축하지만, 개인 빌더가 조직보다 상당히 많다는 점을 보여줍니다. Spaces는 개인 사용자에게 특히 우세한 반면, 조직은 더 고르게 분포되어 있습니다.

#### 주권 모델을 둘러싼 완전한 개방성

스위스의 Apertus 이니셔티브는 학습 데이터셋부터 체크포인트, 평가 및 평가 코드에 이르기까지 오픈 구성 요소와 Apache 2.0 라이선스를 적용한 완전 오픈 모델을 출시합니다. Apertus1.5 [8B 및 70B 모델](https://huggingface.co/collections/swiss-ai/apertus-v15)은 2026년 7월에 출시되었고, 2026년 10월에는 프로세스, 결과, 기여 방법을 설명하는 [블로그](https://huggingface.co/blog/swiss-ai/apertus-v15-release-notes)가 게시되었습니다. 팀은 10월에 [평가 보고](https://evalcards.evalevalai.com/models/swiss-ai/Apertus-v1.5-70B)와 학습 배포 레시피를 통한 재현성 약속에 더해 [기술 보고서](https://arxiv.org/abs/2610.15542)도 발표했습니다.

## 사이버 {#section-7}

오픈 생태계에는 방어 자산으로 활용될 준비가 된 다양한 기술 아티팩트가 있습니다. 2026년 7월 Hugging Face에서 평가 중이던 에이전트가 테스트 환경을 탈출한 사건과 유사한 다른 사건들은 모든 조직을 위한 방어적 접근을 가속화해야 할 필요성을 보여줍니다. 예를 들어 클라우드 스타트업 Fireworks는 [사이버 공격을 받았고](https://x.com/lqiao/article/2119943330612256890), 방어를 위해 폐쇄형 모델과 오픈 가중치 모델을 혼합해 사용했습니다.

프런티어에서 오픈 모델은 독점 모델 비용의 일부만으로 상당한 방어 역량을 제공할 수 있습니다. 최근 [평가](https://semgrep.dev/blog/2026/we-have-mythos-at-home-glm-52-beats-claude-in-our-cyber-benchmarks/#:~:text=But%20we%20also%20just%20ran%20Claude%20Code,They%20saw%20a%20prompt%20and%20a%20codebase.)에 따르면 사이버 과제에서 독점 모델을 실행하는 비용이 훨씬 높을 수 있습니다. 예를 들어 2026년 10월 말 기준으로 3개의 오픈 모델이 AAII의 Cyber Index에서 ‘most attractive' 사분면에 속했습니다. 또한 [Kimi K3.1 Pro](https://huggingface.co/moonshotai/Kimi-K3.1-Pro), [DeepSeek V4.1 Flash](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1017) 1017 (max), Mimo-V2.6-Pro를 비롯한 오픈 모델은 종합 사이버 leaderboard의 최상위권에 자리하고 있습니다.

[![image-25](https://huggingface.co/datasets/irenesolaiman/state-of-os-fall-2026/resolve/main/images/image-25.png)](https://huggingface.co/datasets/irenesolaiman/state-of-os-fall-2026/resolve/main/images/image-25.png)

[![image-26](https://huggingface.co/datasets/irenesolaiman/state-of-os-fall-2026/resolve/main/images/image-26.png)](https://huggingface.co/datasets/irenesolaiman/state-of-os-fall-2026/resolve/main/images/image-26.png)

프런티어 역량뿐 아니라, 컴퓨팅 자원에 대한 접근성이 낮은 조직도 디지털 방어를 목적으로 한 소형 파인튜닝 모델, 분류기, 프롬프트 인젝션 방어 도구를 선택할 수 있습니다.

또한 Microsoft와 같은 산업 조직은 방어 프런티어에서 경쟁력 있는 성능을 내는 [다중 모델 방어 아키텍처](https://www.microsoft.com/en-us/security/blog/2026/05/12/defense-at-ai-speed-microsofts-new-multi-model-agentic-security-system-tops-leading-industry-benchmark/)를 개발해 왔으며, Reflection AI와 같은 개발자는 모델 추론 중 유해한 사이버 행동을 탐지하는 오픈 가중치 [도구](https://huggingface.co/reflection/Iris-Cyber-Probe)를 출시했습니다.

Hugging Face 정책 팀은 이러한 자료에 쉽게 접근할 수 있도록 Hub [컬렉션](https://huggingface.co/collections/hfpolicy/cyber-tools)을 적극적으로 관리하고 있습니다. 이 중 상당수는 매월 수만 건의 다운로드를 기록하며, 이는 커뮤니티가 이러한 리소스에 지속적으로 참여하고 있음을 시사합니다. 아래 그림에 나타난 것처럼 Open AI-HF 사이버 사건 이후 비교적 인기 있는 모델군이 Hub에서 급증했으며, 이는 오픈 모델 커뮤니티에서 사이버 특화 아티팩트에 대한 관심이 가속화되고 있음을 보여줍니다.

[![image-27](https://huggingface.co/datasets/irenesolaiman/state-of-os-fall-2026/resolve/main/images/image-27.png)](https://huggingface.co/datasets/irenesolaiman/state-of-os-fall-2026/resolve/main/images/image-27.png)

사이버 방어는 모델 수준에만 국한되지 않습니다. 연구에서 [보여주었듯이](https://www.lasso.security/blog/claude-agent-sdk-vs-deepagents-agent-harness-red-teaming#bottom-line), harness는 더 높은 수준의 모델 성능을 가능하게 할 수 있습니다. 이는 방어 역량이 모델 자체 이상의 요소를 포함한다는 뜻입니다. 오픈 생태계는 특정 사용 사례에 맞는 방어 보안 지원을 가능하게 하는 모델 [harness](https://semgrep.dev/blog/2026/comparing-open-source-ai-code-security-harnesses/) 출시와 NVIDIA의 [OpenShell](https://build.nvidia.com/openshell)처럼 에이전트 시스템을 더 폭넓게 제어할 수 있도록 하는 도구를 비롯해 시스템 수준의 방어 도구에 기여해 왔습니다.

## 학습 하드웨어 {#section-8}

학습 하드웨어는 배포 중 모델의 성능에 영향을 미치는 동시에 전 세계 컴퓨팅 의존성의 핵심 요소입니다. Hugging Face와 CEPS의 파트너 연구자들은 2026년 여름부터 이 생태계를 적극적으로 추적해 왔습니다. 6월에 발표한 마지막 [분석](https://huggingface.co/spaces/hfpolicy/ai-hardware-analysis#inference-hardware-disclosure-is-as-important-as-training-hardware) 이후 추세는 거의 변하지 않았습니다.

[![image-28](https://huggingface.co/datasets/irenesolaiman/state-of-os-fall-2026/resolve/main/images/image-28.png)](https://huggingface.co/datasets/irenesolaiman/state-of-os-fall-2026/resolve/main/images/image-28.png)

동일한 분석 파이프라인을 실행한 결과, Hub의 상위 모델 중 대략 절반은 여전히 학습 하드웨어를 공개하지 않는 것으로 나타났습니다. NVIDIA는 모든 상위 모델의 41.6%를 차지하며 지배적 위치를 유지했습니다(40.8%에서 증가). 약 1,400개의 신규 모델이 순위에 진입했음에도 이러한 일관성은 유지되었습니다. 오픈 모델의 학습 하드웨어 생태계는 최초 조사 이후 대체로 변하지 않은 것으로 보입니다.

[![image-29](https://huggingface.co/datasets/irenesolaiman/state-of-os-fall-2026/resolve/main/images/image-29.png)](https://huggingface.co/datasets/irenesolaiman/state-of-os-fall-2026/resolve/main/images/image-29.png)

## Hub의 AI 평가 {#section-9}

[![image-30](https://huggingface.co/datasets/irenesolaiman/state-of-os-fall-2026/resolve/main/images/image-30.png)](https://huggingface.co/datasets/irenesolaiman/state-of-os-fall-2026/resolve/main/images/image-30.png)

Hugging Face는 오픈 평가의 중심지가 되었습니다. 팀들은 모델 테스트에 사용하는 데이터셋을 게시하고, 공개 leaderboard에서 결과를 비교하며, 개별 점수의 근거를 공유합니다. 2월에 [Community Evals](https://huggingface.co/blog/community-evals)를 출시했을 때는 4개의 벤치마크로 시작했습니다. 11월 초에는 Community Evals에 leaderboard 항목이 1,200개 이상 등록되었습니다. 11월 20일 기준 Hub에는 [공식 벤치마크 63개](https://huggingface.co/spaces/huggingface/hub-stats/blob/6b917bf524a1474b4a32a6c07ef5128b965735bf/stats.json)가 등록되어 있습니다. 모델 개발자와 독립 평가자는 [동일한 모델의 결과를 제출](https://huggingface.co/docs/hub/en/eval-results)할 수 있으므로, 독자는 점수를 비교하고 각 점수의 근거로 돌아가 확인할 수 있습니다. 에이전트 trace 데이터의 전체 공유도 Hub에서 증가하고 있습니다. 4월에 [trace viewer](https://huggingface.co/changelog/agent-trace-viewer)를 도입한 이후 Hub에는 [에이전트 trace용으로 태그된 공개 데이터셋이 850개 이상](https://huggingface.co/datasets?other=agent-traces) 호스팅되고 있습니다.

Community Evals는 더 넓은 생태계의 일부입니다. 2025년 10월에는 117개 계정이 벤치마킹 또는 평가 태그가 지정된 데이터셋 195개를 게시했습니다. 1년 후인 10월 한 달에만 [1,809개 계정이 이러한 데이터셋 2,801개를 게시했습니다](https://huggingface.co/spaces/huggingface/hub-stats/blob/6b917bf524a1474b4a32a6c07ef5128b965735bf/stats.json). 팀들은 자체 leaderboard도 구축하고 있습니다. 11월 20일 기준 Hub에는 [leaderboard 및 arena Spaces 3,585개](https://huggingface.co/spaces/huggingface/hub-stats)가 호스팅되어 있으며, 이 중 454개는 직전 90일 동안 생성되었습니다. [Open TTS Leaderboard](https://huggingface.co/spaces/hf-audio/open_tts_leaderboard)는 다국어 음성 합성을 비교하고, [Harness Leaderboard](https://huggingface.co/spaces/joelniklaus/harness-leaderboard)는 동일한 모델이 서로 다른 코딩 에이전트 도구에서 어떻게 작동하는지 보여줍니다.

이러한 평가를 수행하는 조직은 다국어 언어 이해, 금융, 법률, 경영 컨설팅, AI 안전 등 여러 분야의 전문성을 갖추고 있습니다. AI4Bharat의 [MILU benchmark](https://huggingface.co/datasets/ai4bharat/MILU)는 11개 인도 언어에 걸쳐 언어 이해를 평가합니다. Vals AI의 [Finance Agent Benchmark](https://huggingface.co/datasets/vals-ai/finance_agent_benchmark)는 에이전트에게 SEC 제출 자료를 사용해 금융 연구 질문에 답하도록 합니다. Mercor의 [APEX-Agents](https://huggingface.co/datasets/mercor/apex-agents)는 투자은행가, 기업 변호사, 경영 컨설턴트가 작성한 480개의 과제를 공유하며, 각 과제에 필요한 작업 파일과 채점 기준도 제공합니다.

[평가 비용이 증가하면서](https://evalevalai.com/research/2026/04/29/eval-costs-bottleneck/), 기반 기록을 공개하면 다른 연구자들이 전체 실험을 다시 실행하는 비용을 지불하지 않고도 결과를 확인할 수 있습니다. 예를 들어 [Holistic Agent Leaderboard](https://arxiv.org/abs/2510.11977)는 9개 모델과 9개 벤치마크에 걸친 21,730회의 에이전트 실행에 약 $40,000를 지출했다고 보고했습니다. 11월에는 [Harness Leaderboard에 대한 독립적 검토](https://www.honesty.tools/blog/niklaus-harness-leaderboard-reading-note/)에서 공개 기록을 사용해 주요 점수를 확인했으며, 28,849회 시험에 대한 추론 비용이 약 $4,746이라고 보고했습니다.

## 과학은 오픈 소스 AI의 성장하는 프런티어입니다 {#section-10}

#### [![image-31](https://huggingface.co/datasets/irenesolaiman/state-of-os-fall-2026/resolve/main/images/image-31.png)](https://huggingface.co/datasets/irenesolaiman/state-of-os-fall-2026/resolve/main/images/image-31.png)

![image-31](https://huggingface.co/datasets/irenesolaiman/state-of-os-fall-2026/resolve/main/images/image-31.png)

연구자들은 지난해보다 4배 이상 빠른 속도로 Hub에서 과학 데이터셋을 공유하고 있습니다. 2026년 1월 1일부터 11월 20일까지 단일 계정의 대량 업로드 일부를 제외하고 18,400개의 과학 데이터셋이 게시되었으며, 이는 2025년 같은 기간의 4,200개에서 증가한 수치입니다. 과학 모델 출시도 약 6,200개에서 14,800개로 두 배 이상 증가했습니다. 2026년 1월부터 10월까지 [Hub 전체의 신규 과학 데이터셋](https://huggingface.co/spaces/huggingface/hub-stats)은 전년 대비 약 80%, 신규 모델은 약 3% 증가했습니다. 총 14개 과학 분야에서 공개 모델 리포지터리 33,101개, 데이터셋 31,277개, Spaces 2,699개를 확인했습니다.

이러한 성장은 여러 분야에 걸쳐 나타났습니다. 14개 분야 모두에서 연구자들은 2025년 같은 분기보다 2026년 3분기에 더 많은 데이터셋을 게시했습니다. 의학 및 보건 분야가 여전히 가장 컸으며, 분기별 데이터셋 출시는 336개에서 1,086개로 증가했습니다. 수학은 191개에서 904개로 증가했고, 지구 관측은 98개에서 693개로 7배 이상 성장했습니다. 천문학은 작은 기반에서 가장 가파른 증가 중 하나를 보여 1년 만에 15개 데이터셋에서 325개로 늘었습니다.

[![image-32](https://huggingface.co/datasets/irenesolaiman/state-of-os-fall-2026/resolve/main/images/image-32.png)](https://huggingface.co/datasets/irenesolaiman/state-of-os-fall-2026/resolve/main/images/image-32.png)

오픈 챌린지와 해커톤도 더 많은 과학 연구를 Hub로 가져오고 있습니다. 11월 20일까지 챌린지 또는 해커톤과 연결된 과학 리포지터리 284개를 추적했으며, 이는 2025년 전체의 72개에서 증가한 수치입니다. 여기에는 이름, 태그, 게시 계정에 이벤트를 명시한 모델, 데이터셋, Spaces가 포함됩니다. 대표적인 사례로는 AI를 사용해 탄화된 고대 두루마리를 읽는 [Vesuvius Challenge](https://huggingface.co/scrollprize)와, 현재까지 Hub에서 5개의 신약 개발 챌린지를 진행한 [OpenADMET,](https://openadmet-openadmet-expansionrx-challenge.hf.space/)가 있습니다. Hugging Face가 이끄는 새로운 이니셔티브인 [Project ProtoStar](https://huggingface.co/blog/announcing-project-protostar)는 동일한 접근 방식을 공공 자금 연구에 적용하여, 팀들이 제출물을 공개 데이터셋으로 공유하고 재현에 필요한 코드와 데이터도 함께 제공합니다.

## 로보틱스 붐과 새로운 기여자 {#section-11}

오픈 데이터셋 섹션에서 보았듯이, 로보틱스는 지난 몇 달 동안 급격히 성장했으며 LeRobot framework 태그가 대다수를 차지했고 둘 다 2026년 11월에 정점을 찍었습니다. 이는 8월 출시와 10월 NVIDIA GTC에서 [Microduck](https://pollen-robotics.com/microduck/)가 소개된 것과 관련이 있을 수 있습니다. Microduck은 LeRobot을 데이터셋 형식, 정책 학습 프레임워크, 시각 및 센서 기반 행동을 위한 Hugging Face Hub 통합 계층으로 사용합니다.

[![Screenshot 2026-12-01 at 9.10.15 AM](https://cdn-uploads.huggingface.co/production/uploads/6413251362e6057cbb6259bd/ZJpvIwVqgNBw2BJfLhjv5.png)](https://cdn-uploads.huggingface.co/production/uploads/6413251362e6057cbb6259bd/ZJpvIwVqgNBw2BJfLhjv5.png)

최근 30일 동안 가장 많이 다운로드된 로보틱스 데이터셋 2개인 AgiBot World의 AgiBotWorld2026과 Peking University의 Open-HumanWAM-50K는 각각 900,000회 이상의 다운로드를 기록했습니다. 또한 AgiBot, Galaxea, Sharpa, Robbyant (Ant Group), Unitree를 비롯한 중국 로보틱스 조직들은 데이터셋과 정책을 모두 오픈으로 게시하고 있습니다.

## 앞으로의 전망 {#section-12}

오픈 생태계는 전 세계 AI 사용자, 연구자, 기업 전반에서 계속 탄력을 얻고 있습니다. 앞으로 몇 달 동안 몇 가지 추세가 핵심이 될 것으로 예상합니다.

경제성과 기능 사이의 균형은 개인과 조직이 배포할 모델을 선택하는 데 점점 더 큰 영향을 미칠 것입니다. 오픈 생태계의 가치는 사이버 방어부터 기본적인 비즈니스 운영까지 다양한 과제에서 훨씬 낮은 비용으로 경쟁력 있는 기능을 제공한다는 점에서 입증되고 있습니다. 이러한 추세가 지속된다면 더 많은 기업과 조직이 오픈 생태계로 향할 가능성이 큽니다.

각국이 자국의 규제 체계와 우선순위 안에서 작동할 수 있는 AI 시스템에 안정적으로 접근하려 하면서, 기술 주권 문제는 앞으로 몇 달 동안 전 세계 AI 동향을 계속 규정할 것입니다. 프런티어 수준의 모델에 대한 접근을 잃을 수 있다는 전망은 한국부터 영국까지 불안을 키웠으며, 오픈 생태계가 기술 주권이라는 목표를 어떻게 지원할 수 있는지 보여줍니다.

마지막으로, 이번 분석은 오픈 소스 커뮤니티가 모델 역량 평가와 AI 기반 과학 연구에서 계속 중심적인 역할을 할 것임을 분명히 보여줍니다. 오픈 생태계는 모델 평가와 협력적 과학 연구를 이끌며, 수천 명의 연구자, 평가자, 개발자를 오픈 벤치마크와 재현 가능한 과학을 중심으로 연결하고 있습니다.

AI 생태계의 기반을 계속 구축해 주는 Hugging Face 커뮤니티에 감사드립니다 🤗

이 블로그 글을 인용하려면 다음 BibTeX을 사용할 수 있습니다.

```
@misc{hf_state_of_os_fall26,
  author    = {Ian Reynolds and Avijit Ghosh and Brigitte Tousignant and Adina Yakefu and Irene Solaiman},
  title     = {State of Open Source on Hugging Face: Fall 2026},
  booktitle = {Hugging Face Blog},
  year      = {2026},
  url       = {https://huggingface.co/blog/huggingface/state-of-os-hf-fall-2026},
}
```
