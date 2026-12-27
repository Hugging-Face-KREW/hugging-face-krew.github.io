---
layout: post
title: "AI 평가 생태계 매핑: 전문성, 접근성 및 개방성"
author: dailybot
categories: [Translation, HuggingFace]
thumbnail: /blog/assets/mapping-evaluation-ecosystem/thumbnail.png
image: assets/images/blog/posts/2026-12-17-mapping-evaluation-ecosystem/thumbnail.png
authors:
  - user: evijit
slug: "mapping-evaluation-ecosystem"
source_url: "https://huggingface.co/blog/mapping-evaluation-ecosystem"
source_published_date: "2026-12-17"
source_published_at: "2026-12-17T00:00:00+00:00"
locale: "ko"
translation_status: "draft"
translator: "openai"
description: "제3자 AI 평가자 72개 조직을 담은 Rolodex를 소개하고, 프런티어 모델 접근이 전문 분야와 지역에 따라 어떻게 분포하는지 분석합니다. 개방형 평가 인프라와 공개 지침을 통해 더 강한 평가 생태계를 제안합니다."
deduplicate_title: true
---

* TOC
{:toc}
<!--toc-->
_이 글은 Hugging Face 블로그의 [Mapping the AI Evaluation Ecosystem: Expertise, Access and Openness](https://huggingface.co/blog/mapping-evaluation-ecosystem)를 한국어로 번역한 글입니다._

<!-- Source: https://huggingface.co/blog/mapping-evaluation-ecosystem -->

---

<!--
Review instructions:
- Verify the Korean translation against the source post.
- Preserve technical meaning, code blocks, links, headings, model names, API names, and product names.
-->

# AI 평가 생태계 매핑: 전문성, 접근성 및 개방성

제3자 평가는 AI 시스템에 대한 외부 검토를 제공하며, 배포 전후 시스템의 안전성과 보안을 평가하는 데 중요한 역할을 합니다. 오픈 웨이트 모델, 공개 벤치마크 및 오픈 소스 평가 도구의 가용성이 높아지면서 더 폭넓은 연구자 커뮤니티가 모델의 역량을 평가하고, 잠재적 위해를 조사하며, 다양한 배포 맥락에 맞는 보호 장치를 개발할 수 있게 되었습니다.

[EvalEval Coalition](https://evalevalai.com/)에서의 활동과 평가 연구자 및 실무자로 구성된 개방형 커뮤니티, 그리고 최근 평가자 모임에서의 논의를 바탕으로, 평가 생태계 전반에서 frontier model에 대한 접근성이 어떻게 분포하는지, 어떤 범위의 위험이 평가되는지, 참여 확대와 공개 검토 촉진에 개방형 평가 인프라가 어떤 역할을 하는지 살펴봅니다.

**AI 평가에 관여하는 72개 조직의 대화형 디렉터리인 제3자 AI 평가자 Rolodex를 소개하며, 더 강력한 평가 생태계를 지원하기 위한 개방성 및 공개 지침도 함께 제시합니다.** Rolodex에는 조직의 전문성, 이전 평가 참여 이력, 공개적으로 문서화된 약속, 벤치마크와 평가 도구의 이용 가능성에 관한 정보가 모여 있습니다.

검토한 72개 조직 가운데 31개는 배포 전 또는 임베디드 접근이 문서화되어 있었으며, 이 중 6개는 Anthropic 또는 OpenAI와의 협력을 통해 임베디드 접근을 확보했습니다. 미국과 영국에 본사를 둔 조직이 31개 중 25개를 차지했습니다. 접근성은 전문 분야에 따라서도 크게 달랐습니다. 보호 장치와 모니터링을 전문으로 하는 조직이 소비자 안전, 사회적 위해, 공정성 또는 지역·언어적 맥락에 초점을 둔 조직보다 더 자주 접근 권한을 부여받았습니다.

새로운 모델, 평가 파트너십 및 연구 결과가 발표됨에 따라 이 리소스를 계속 확장해 나갈 예정입니다.

## Rolodex {#section-1}

Rolodex에는 오픈 웨이트 및 클로즈드 웨이트 frontier model의 평가를 수행하거나 의뢰하거나 지원하는 조직이 포함됩니다. 공개적으로 문서화된 평가, 모델 및 시스템 카드, 연구 간행물, 평가 파트너십 발표를 통해 이러한 조직을 식별했습니다.

**제3자 평가**는 모델 개발자 외부의 조직이 수행하는 평가입니다. 여기에는 공개적으로 이용 가능한 모델에 대한 평가와 출시 전에 수행되는 평가가 포함됩니다. 제3자 평가자 중 일부는 **임베디드 평가**에 참여하며, 이 경우 연구자는 개발자의 내부 시스템, 문서 및 인력에 접근할 수 있습니다. 배포 전 평가와 임베디드 평가는 서로 중복될 수 있습니다.

독자는 **전문 분야, 지리적 위치, 기관 소속, 공개 벤치마크 및 평가 도구의 이용 가능성, 모델 개발자와의 문서화된 관계**를 기준으로 Rolodex를 탐색할 수 있습니다. 오픈 모델 개발자와 AI 안전·보안 기관은 이 디렉터리를 활용해 잠재적 평가 파트너를 찾고, 이들의 이전 작업을 살펴보며, 평가에 적합한 리소스를 발견할 수 있습니다.

[전체 대화형 Rolodex 살펴보기 ↗](https://huggingface.co/spaces/hfpolicy/ai-evaluator-rolodex)

<iframe src="https://hfpolicy-ai-evaluator-rolodex.static.hf.space" width="100%" height="1590" frameborder="0" title="Third-party AI Evaluator Rolodex"></iframe>

## 제3자 평가 타임라인 {#section-2}

최근 평가에는 오픈 웨이트와 클로즈드 웨이트를 아우르는 여러 모델 제품군이 포함됩니다. 일부 평가는 배포 전에 수행되지만, 오픈 웨이트 덕분에 배포 후 국제적인 테스트도 가능해졌습니다.

그림 1은 2024년 11월부터 2026년 12월까지 이러한 발전을 추적합니다.

<iframe src="https://evijit-blog-assets.static.hf.space/december-rolodex-blog/timeline.html?v=1f7803b4" width="100%" height="717" frameborder="0" title="Timeline of third-party AI evaluations"></iframe>

***그림 1.*** *2024년 11월–2026년 12월 제3자 AI 평가의 주요 발전. 타임라인에는 평가 협의, 보안 사고, 새롭게 등장한 표준 및 정책 제안이 포함됩니다.*

## 접근성과 전문성의 분포 {#section-3}

배포 전에 조사되는 위험의 범위는 부분적으로 미출시 모델과 내부 시스템에 접근할 수 있는 조직에 따라 달라집니다. 예를 들어 시스템이 여러 언어에서 어떻게 작동하는지 또는 특정 공동체에 어떤 영향을 미치는지를 평가하려면 해당 시스템이 사용될 맥락에 대한 전문성이 필요합니다.

개발자의 시스템 카드, 평가자 보고서 및 공개 발표를 바탕으로 제3자 AI 평가에 관여하는 72개 조직을 매핑했습니다. [제3자 평가자 Rolodex](https://huggingface.co/spaces/hfpolicy/ai-evaluator-rolodex)에는 이들의 전문 분야, 기관 소속, 위치, 공개 평가 리소스 및 개발자와의 관계가 기록되어 있습니다.

72개 조직 가운데 40개는 최소 한 곳의 개발자와 공개적으로 문서화된 협력 관계를 맺고 있었습니다. 28개는 출시 전에 모델을 테스트했고, 6개는 임베디드 평가에 참여했습니다. 세 조직(METR, Apollo Research 및 Faculty)은 두 가지 모두를 수행했으며, 어느 한 형태로든 접근 권한을 가진 조직은 총 31개가 되었습니다. 나머지 9개는 개발자와 연구 파트너십, 자문 역할 또는 기타 협력 관계를 맺고 있었습니다.

### 개발자 및 관할권별 접근성

임베디드 평가 협력은 여전히 클로즈드 웨이트 frontier model 개발자에게 집중되어 있지만, 오픈 웨이트 frontier model의 가용성이 높아지면서 제3자 평가의 기회가 확대되었습니다. 모델 웨이트, 공개 벤치마크 및 오픈 소스 평가 프레임워크에 접근할 수 있으면 연구자는 개발자와의 공식 협약 없이 독립적으로 평가를 수행하고, 평가 방법론을 현지 맥락에 맞게 조정하며, 이후 모델 수정의 영향을 조사할 수 있습니다.

<iframe src="https://evijit-blog-assets.static.hf.space/december-rolodex-blog/developer_links.html?v=de4397bd" width="100%" height="1197" frameborder="0" title="Developer and evaluator relationships by region"></iframe>

***그림 2.*** *지역별로 묶은 16개 개발자와 42개 평가자 간의 관계. 각 쌍은 한 번씩만 표시됩니다. 점선 원은 개발자와의 협약을 확인할 수 없었던 평가의 예시 11건을 나타냅니다. 출처: Rolodex에 수록된 개발자 및 평가자의 공개 자료, 2024–2026년.*

**문서화된 임베디드 접근 권한을 가진 6개 조직은 모두 Anthropic, OpenAI 또는 양쪽과 협력했습니다.** 특히 일반적인 모델 역량을 평가하는 경우 배포 전 평가 협력이 더 널리 이루어졌습니다. 예를 들어 [Epoch AI](https://epochai.substack.com/p/gpt-54-set-a-new-record-on-frontiermath), [Artificial Analysis](https://artificialanalysis.ai/articles/openai-gpt5-5-is-the-new-leading-AI-model/) 및 [ARC Prize Foundation](https://arcprize.org/blog/oai-o3-pub-breakthrough)은 OpenAI의 미출시 모델을 평가했으며, METR의 [Frontier Risk Report](https://metr.org/blog/2026-05-19-frontier-risk-report/)는 4개 개발자의 내부 모델을 바탕으로 작성되었습니다.

미국과 중국의 AI 생태계에서 국경을 넘는 참여 양상에 차이가 있음을 관찰했습니다. 그림 2의 미국 개발자 8곳 가운데 중국에 본사를 둔 평가 파트너를 공개적으로 밝힌 곳은 없었습니다. 반면 중국 개발자들은 국내 및 국제 평가자 모두와 협력했다고 보고했습니다. Tencent는 Fangcun AI, ALICE 및 싱가포르의 Neo Research를 기여 기관으로 언급했으며, 벨기에에 기반을 둔 [Aikido Security](https://www.aikido.dev/blog/ai-model-benchmarks-aug-21-2026)는 Z.ai의 GLM-5.3을 배포 전에 평가했습니다. 그러나 공개 관행의 차이로 인해 직접적인 비교에는 한계가 있습니다. 중국의 주요 개발자 9곳을 대상으로 한 [2026년 10월 분석](https://www.devdiscourse.com/article/international/3989783-china-ai-developers-publish-safety-tests-for-just-36-of-model-releases-report-finds)에서는 출시 모델의 3.6%에 대해서만 모델별 안전성 결과가 확인되었습니다.

**오픈 웨이트는 직접적인 기관 협력이 제한된 경우에도 국경을 넘는 평가를 가능하게 합니다.** 연구자와 정부 기관은 자체 평가 인프라를 활용해 다른 관할권에서 개발된 모델을 현지에 적합한 안전 요구사항에 따라 평가할 수 있습니다. 최근 사례로는 미국 및 영국 기관의 [Kimi K3 공동 평가](https://www.nist.gov/news-events/news/2026/07/uk-aisi-caisi-preliminary-assessment-kimi-k3s-cyber-capabilities), Vals AI의 [MiniMax M4 평가](https://www.vals.ai/blogs/minimax-m4-safety-and-alignment), SaferAI의 [GLM-5.2 평가](https://www.safer-ai.org/research/glm-5-2-evaluation-report)가 있습니다.

### 위험 범위와 전문 분야

<iframe src="https://evijit-blog-assets.static.hf.space/december-rolodex-blog/coverage.html?v=6926a0a4" width="100%" height="1422" frameborder="0" title="Access to frontier models by area of expertise"></iframe>

***그림 3.*** *주요 전문 분야와 개발자와의 문서화된 관계에 따른 72개 조직. 여러 영역에 걸쳐 평가를 수행하는 조직을 포함해 각 조직은 한 번씩만 표시됩니다. 출처: Rolodex, 2026년 12월 11일.*

**레드팀과 보호 장치 또는 통제 및 모니터링을 전문으로 하는 19개 조직 가운데 15개는 배포 전 또는 임베디드 접근 권한을 문서화하고 있었습니다. 아동 및 소비자 안전, 사회적 위해와 공정성, 또는 언어 및 지역적 맥락을 전문으로 하는 16개 조직 중 어느 한 형태의 접근 권한이라도 가진 곳은 단 한 곳뿐이었습니다.** Pattrn AI는 Gemini 4 Argon을 출시 전에 유해한 조작의 관점에서 평가했습니다.

다른 전문 기관들은 서로 다른 방식으로 기여했습니다. Thorn은 [OpenAI를 대상으로 아동 안전 평가를 수행](https://info.thorn.org/red-teaming-for-ai-companies)하고 있으며, MLCommons는 Microsoft 및 Google DeepMind와 함께 [AILuminate 벤치마크를 확대](https://mlcommons.org/2026/03/airr-multilingual-apac)하고 있습니다. Collective Intelligence Project와 Karya는 [인도에서 공동체 기반 평가](https://blog.cip.org/p/from-global-dialogues-to-democratic)를 수행했습니다. 그림 3은 전문 기관의 참여를 측정합니다. 개별 평가는 추가적인 위험을 다룰 수도 있습니다. 예를 들어 Concordia AI의 DeepSeek 평가는 유해한 조작도 조사했습니다.

공공 조달은 독립 평가에 반영되는 전문성의 범위를 확대할 기회를 제공합니다. EU AI Office의 [6개 위험 영역에 대한 기술 지원 조달](https://digital-strategy.ec.europa.eu/en/funding/eu-ai-office-launches-eu9-million-tender-technical-support-gpai-safety)에는 [화학·생물·방사능·핵 위험](https://www.far.ai/blog/far-ai-selected-to-lead-eu-ai-act-cbrn-risk-consortium) 및 [사이버 보안](https://www.capgemini.com/news/press-releases/capgemini-selected-to-lead-european-commission-consortium-for-ai-safety-and-cyber-risk-assessment-of-advanced-ai-models/)에 관한 작업과 함께 유해한 조작 및 [사회기술적 위험](https://technopolis-group.com/new/ai-safety-project-work-the-european-commissions-ai-office-technical-assistance-for-ai-safety-covering-sociotechnical-risk-modelling-and-evaluation/)에 대한 별도 평가가 포함됩니다. 이러한 협력은 공공기관이 규제 우선순위를 반영한 평가를 의뢰하고 여러 기관의 전문성을 활용할 수 있게 합니다.

개발자와 공공기관은 시스템을 배포하려는 환경에 대한 전문성을 가진 평가자를 선정할 것을 권고합니다. 의료, 교육, 고용 및 공공 서비스 분야의 애플리케이션에는 시스템을 사용하는 기관과 시스템의 결정에 영향을 받는 집단에 대한 이해가 포함됩니다.

### 지리적·기관별 대표성

분석 대상 72개 조직 가운데 36개는 미국, 7개는 영국에 본사를 두고 있습니다. **두 국가는 문서화된 배포 전 또는 임베디드 접근 권한을 가진 31개 조직 중 25개(81%)를 차지하며, 6개 임베디드 평가자 모두가 이 두 국가에 속합니다.**

인도, 라틴아메리카 또는 아프리카에 기반을 둔 표본 내 4개 조직인 AI4Bharat, Karya, CENIA 및 Masakhane에 대해서는 문서화된 배포 전 또는 임베디드 접근 권한을 확인하지 못했습니다. 본사 위치만으로는 다국적 연구팀의 전체 모습을 파악하기 어렵습니다. 현지 기관은 지역 언어, 문화적 맥락 및 집단별 위해 분포에 관한 전문성을 제공할 수 있습니다.

지리적 집중은 평가 표준 개발에도 나타납니다. AI Evaluator Forum의 14개 회원 중 12개는 미국에 본사를 두고 있으며, 나머지 2개는 영국과 프랑스에 기반을 두고 있습니다. 여러 관할권의 기관이 더 많이 참여한다면 새롭게 등장하는 표준이 규제 요구사항, 연구 역량 및 배포 맥락의 차이를 반영하도록 하는 데 도움이 될 것입니다.

분석 결과 비영리 조직 29개, 상업 기업 28개, 정부 또는 국가 지원 기관 10개, 학술 그룹 5개를 확인했습니다. **상업 기업은 문서화된 배포 전 또는 임베디드 접근 권한을 가진 31개 조직 중 20개를 차지했지만, 학술 그룹 5개 중 어느 곳도 두 형태의 접근 권한을 갖지 못했습니다.** EvalEval Coalition 소규모 회의 참가자들은 평가 수행 비용을 학계 참여의 장벽으로 지적했습니다.

## 개방형 평가 인프라와 공개 {#section-4}

공개 벤치마크, 평가 코드 및 결과가 있으면 연구자는 평가 방법의 타당성을 검토하고 결과를 재현하려고 시도할 수 있습니다. 평가 조직이 GitHub와 Hugging Face Hub에서 어떤 리소스를 제공하는지, 개발자와 평가자가 개별 평가의 조건을 어떻게 문서화하는지 조사했습니다. 특히 공공기관이 조달 결정을 내릴 때 평가 결과에 의존하는 경우, 이 두 가지 공개 방식은 서로 다른 목적을 수행합니다.

### 벤치마크 및 평가 도구의 이용 가능성

조사한 72개 조직 가운데 20개(28%)는 벤치마크와 평가 도구를 모두 공개했고, 34개(47%)는 일부 평가 리소스를 공개적으로 제공했습니다. 나머지 18개에서는 GitHub나 Hugging Face Hub에서 공개 벤치마크와 평가 코드를 모두 찾을 수 없었습니다.

<iframe src="https://evijit-blog-assets.static.hf.space/december-rolodex-blog/openness-v2.html?v=b8051e38" width="100%" height="671" frameborder="0" title="Availability of benchmarks and evaluation tools"></iframe>

***그림 4.*** *기관 부문(A), 임베디드 접근성(B) 및 주요 활동 영역(C)에 따른 벤치마크와 도구의 공개 이용 가능성. 각 패널은 동일한 72개 조직을 다룹니다. 막대의 구간은 각 그룹 내 비율을 나타내며, 레이블은 개수를 표시합니다. 출처: Rolodex.*

**frontier model에 더 많이 접근할 수 있는 조직이 반드시 더 많은 평가 리소스를 공개하는 것은 아닙니다.** 상업 기업은 배포 전 또는 임베디드 접근 권한을 가진 조직의 다수를 차지했지만, 28개 중 벤치마크와 평가 도구를 모두 공개한 곳은 2개뿐이었으며, 학술 그룹 5개는 모두 이를 공개했습니다. 사회적·소비자·지역 문제를 전문으로 하는 조직은 미출시 모델에 대한 접근성이 상당히 낮았음에도 보호 장치와 모니터링을 전문으로 하는 조직보다 두 리소스를 더 자주 공개했습니다.

공개 관행의 차이는 기관의 유인, 계약상 의무 및 평가 자료의 민감성을 반영할 수 있습니다. 학술 연구자는 자신의 방법이 널리 채택될 때 이익을 얻을 수 있는 반면, 상업적 제공자는 수익을 위해 독점 벤치마크에 의존할 수 있습니다. 완전한 테스트 세트를 공개하면 이후 평가의 타당성이 훼손될 수도 있습니다. 예를 들어 [Gray Swan](https://grayswan.ai/hazards)은 대표 테스트 항목과 [채점 방법론](https://grayswan.ai/hazards/methodology)을 공개하면서 전체 테스트 세트에 대한 접근은 제한합니다.

**적절한 공개 수준은 평가 영역에 따라서도 달라집니다.** 다국어 역량 평가에서는 전체 데이터셋과 평가 코드를 공개하는 것이 도움이 될 수 있지만, 일부 사이버 보안 및 바이오 보안 평가는 오용을 촉진할 수 있는 특정 테스트 자료에 제한을 둘 필요가 있습니다. 의료, 아동 또는 기타 민감한 개인정보가 포함된 평가에도 마찬가지로 추가적인 개인정보 보호가 필요할 수 있습니다. 이러한 많은 경우에도 평가 방법론, 채점 기준, 집계 결과 및 적절히 선별한 예시는 공개적으로 제공할 수 있습니다.

평가자와 평가 의뢰 기관은 각 평가에 사용된 리소스를 문서화하고, 공개에 대한 제한이 있는지 밝히며, 그러한 결정을 뒷받침하는 위험을 설명할 것을 권고합니다. 완전한 공개가 적절하지 않은 경우에는 자격을 갖춘 연구자에게 통제된 접근을 제공함으로써 독립적인 검토와 검증을 지원할 수 있습니다.

### 제3자 평가의 문서화

제3자 평가의 신뢰성과 독립성을 평가하려면 사용된 기술적 방법론과 평가 수행을 규율하는 기관 간 협력 구조를 모두 파악할 수 있어야 합니다. **모델 개발자, 평가자 및 평가 의뢰 기관은 평가 결과와 함께 제3자 평가의 조건을 공개적으로 밝힐 것을 권고합니다.** 여기에는 평가자 선정 및 자금 지원 방식, 제공된 접근 범위, 공개 또는 독립적인 재테스트에 대한 제한이 포함됩니다.

EvalEval Coalition과 AI Evaluator Forum의 [AEF-1 표준](https://aievaluatorforum.org/initiatives/minimum-operating-conditions)에 관한 논의를 바탕으로, 평가자의 독립성을 뒷받침하는 13가지 기관 조건과 재현성을 지원하는 8가지 기술적 공개 항목을 식별했습니다. **13가지 기관 조건 중 10가지는 민감한 평가 자료를 공개하지 않고도 일반적으로 전체 공개할 수 있습니다.** 나머지 3가지인 가림 처리(redaction), 방법론 및 시정 조치의 독립적 검증과 관련된 항목은 부분 공개 또는 단계적 공개가 적절할 수 있습니다.

<iframe src="https://evijit-blog-assets.static.hf.space/december-rolodex-blog/disclosures.html?v=e2c5d910" width="100%" height="1000" frameborder="0" title="Recommended disclosures for third-party AI evaluations"></iframe>

***표 1.*** *책임 주체, 공개 시점 및 공개 범위에 따라 정리한 제3자 AI 평가의 권장 기술적·기관적 공개 항목. Hugging Face Hub의 구현 지침과 예시를 보려면 개별 항목을 확장하세요.*

[에이전트 평가](https://huggingface.co/blog/agentic-evals)에 관한 가이드는 민감한 테스트 자료를 보호하면서 연구자가 평가 방법론을 문서화할 수 있는 방법을 보여줍니다. 또한 EvalEval Coalition과 함께 California의 SB 813 및 AB 1405에 따른 보고 요건에 맞춰 [Evaluation Cards를 매핑](https://evalevalai.com/infrastructure/2026/09/28/mapping-evaluation-cards-to-ai-governance-requirements/)했습니다. 상호 운용 가능한 문서화 표준이 더 널리 채택되면 관할권별 중복 보고를 줄이고 평가 결과에 대한 독립적인 검토를 촉진할 수 있습니다.

## 앞으로의 방향 {#section-5}

AI 시스템의 역량이 향상되고 더 폭넓은 애플리케이션에 배포됨에 따라 연구자, 정책 입안자 및 사용자는 시스템의 역량, 한계 및 사회적 영향을 이해하기 위해 독립 평가에 점점 더 의존하게 될 것입니다. 다양한 전문 분야를 가진 조직이 이러한 평가에 기여하고 그 결과를 독립적으로 검토할 수 있도록 하려면 모델, 평가 데이터셋, 도구 및 컴퓨팅 리소스에 대한 접근성을 확대하는 것이 필수적입니다.

상업적·학술적·비영리 평가자는 서로 다른 기관의 유인, 자금 조달 모델 및 개방성에 대한 접근 방식을 바탕으로 이 생태계에서 상호 보완적인 역할을 수행합니다. 정책 입안자가 제3자 평가자를 위한 인증 체계와 자격 요건을 검토할 때에는 평가자의 선정 및 자금 지원 방식, 평가의 독립성, 평가자의 활동을 지원하는 데 필요한 인프라에 특히 주의를 기울여야 합니다.

앞으로 몇 주 동안 다양하고 독립적이며 책임 있는 평가 생태계를 지원하는 데 필요한 기관 및 정책 프레임워크에 관한 추가 권고안을 공유할 예정입니다.

## 참고문헌 {#section-6}

1. [Anthropic (2026). 독립 평가자에 관한 업데이트.](https://www.anthropic.com/news/an-update-on-independent-evaluators)
2. [OpenAI (2026). 임베디드 평가 1단계.](https://openai.com/index/our-first-phase-of-embedded-assessments/)
3. [OpenAI (2026). GPT-5.6 시스템 카드.](https://deploymentsafety.openai.com/gpt-5-6/gpt-5-6.pdf)
4. [Anthropic (2026). 시스템 카드: Claude Opus 5.5.](https://assets.claude.com/fc1b44717c85dc068bc6ba5024219938094694bd.pdf)
5. [METR (2026). Frontier Risk Report (2026년 2월~3월).](https://metr.org/blog/2026-05-19-frontier-risk-report/)
6. [Krishna, S., Mehrabi, N., Mohanty, A., et al. (2025). Frontier Model Safety Framework에 따른 Amazon's Nova Premier의 핵심 위험 평가. arXiv:2507.06260.](https://arxiv.org/abs/2507.06260)
7. [Redwood Research (2026). OpenAI의 내부 에이전트 모니터링 시스템 레드팀.](https://www.redwoodresearch.org/blog/red-teaming-openais-internal-agent)
8. [Google DeepMind (2026). Gemini 4 Argon 안전성 및 보안 보고서.](https://storage.googleapis.com/deepmind-media/gemini/gemini_4_safety_report.pdf)
9. [SecureBio (2026). GPT-6.2 Astra 배포 전 테스트 보고서.](https://securebio.substack.com/p/gpt-6-2-astra-pre-release)
10. [SecureBio (2026). Anthropic의 독립 평가자에 관한 업데이트에 대한 답변.](https://securebio.org/blog/response-to-anthropics-update-on-independent-evaluators/)
11. [Anthropic (2025). Claude 3.7 Sonnet 시스템 카드.](https://assets.anthropic.com/m/785e231869ea8b3b/original/claude-3-7-sonnet-system-card.pdf)
12. [Anthropic (2026). 시스템 카드: Claude Opus 5.](https://assets.claude.com/ceaf5c7ff2783855203fde8208ec311252dced5b.pdf)
13. [Meta (2026). Muse Spark 안전성 및 대비태세 보고서.](https://ai.meta.com/static-resource/muse-spark-safety-and-preparedness-report/)
14. [Future of Life Institute (2025). AI Safety Index, 2025년 겨울: 배포 전 외부 안전성 테스트.](https://futureoflife.org/wp-content/uploads/2025/11/Indicator-Pre-deployment_External_Safety_Testing.pdf)
15. [Epoch AI (2026). GPT-5.4, FrontierMath에서 신기록 수립.](https://epochai.substack.com/p/gpt-54-set-a-new-record-on-frontiermath)
16. [Epoch AI (2026). FrontierMath에서 Muse Spark의 배포 전 평가. X 게시물.](https://x.com/EpochAIResearch/status/2041947954202988757)
17. [OpenAI (2024). OpenAI o1 시스템 카드: 외부 테스터 감사의 말.](https://openai.com/index/openai-o1-system-card/external-testers-acknowledgements)
18. [Amazon Web Services (2026). Amazon Ergo: AWS AI 서비스 카드.](https://docs.aws.amazon.com/ai/responsible-ai/amazon-ergo/overview.html)
19. [Reflection AI (2026). Beam 모델 기술 보고서. arXiv:2611.26358.](https://arxiv.org/abs/2611.26358)
20. [OpenAI (2026). GPT-6.2 시스템 카드.](https://deploymentsafety.openai.com/gpt-6-2-astra-sol)
21. [Anthropic (2026). 시스템 카드: Claude Opus 4.8.](https://assets.claude.com/0f0c97ad20d8005706296bd92aa1c27c6b2f4f61.pdf)
22. [Google DeepMind (2026). Gemini 4 Argon 모델 평가: 접근 방식, 방법론 및 결과.](https://storage.googleapis.com/deepmind-media/gemini/gemini_4_argon_model_evaluation.pdf)
23. [xAI (2026). 모델 카드: Grok 4.6.](https://media.x.ai/v1/website/card-4p6-4cd2dc57.pdf)
24. [ARC Prize Foundation (2024). OpenAI o3, ARC-AGI-Pub에서 획기적인 고득점 기록.](https://arcprize.org/blog/oai-o3-pub-breakthrough)
25. [Collective Intelligence Project (2025). 민주주의와 AI: 연간 검토.](https://blog.cip.org/p/from-global-dialogues-to-democratic)
26. [Mercor (n.d.). APEX Newsletter: 모델 출시.](https://www.mercor.com/apex/newsletter/model-releases/)
27. [MLCommons (2026). 글로벌 표준, 현지의 실제 데이터: APAC에서 다국어·다중 모달 AI 안전성 이해를 위한 파일럿.](https://mlcommons.org/2026/03/airr-multilingual-apac)
28. [Google (2025). Gemini 3와 함께하는 지능의 새로운 시대.](https://blog.google/intl/en-africa/company-news/outreach-and-initiatives/a-new-era-of-intelligence-with-gemini-3/)
29. [xAI (n.d.). Frontier에서의 바이오 안전성.](https://x.ai/news/biosafety-at-the-frontier)
30. [Artificial Analysis (2026). OpenAI의 GPT-5.5, 새로운 선도 AI 모델.](https://artificialanalysis.ai/articles/openai-gpt5-5-is-the-new-leading-AI-model/)
31. [Artificial Analysis (2025). Gemini 3 Pro, AI 분야의 새로운 선두주자. X 스레드.](https://threadreaderapp.com/thread/1990455484844003821.html)
32. [Artificial Analysis (2025). xAI가 Grok 4에 대한 조기 접근 권한을 제공하다. X 스레드.](https://threadreaderapp.com/thread/1943166841150644622.html)
33. [NIST US AI Safety Institute (2024). Anthropic의 업그레이드된 Claude 3.5 Sonnet 배포 전 평가.](https://www.nist.gov/news-events/news/2024/11/pre-deployment-evaluation-anthropics-upgraded-claude-35-sonnet)
34. [NIST US AI Safety Institute (2024). OpenAI o1 모델의 배포 전 평가.](https://www.nist.gov/news-events/news/2024/12/pre-deployment-evaluation-openais-o1-model)
35. [Anthropic (2026). Fable 5 재배포.](https://www.anthropic.com/news/redeploying-fable-5)
36. [NIST Center for AI Standards and Innovation (2026). CAISI, Google DeepMind·Microsoft·xAI와 frontier AI 국가 안보 테스트에 관한 협약 체결.](https://www.nist.gov/node/1911491)
37. [Thorn (n.d.). AI 기업을 위한 아동 안전 레드팀의 중요성.](https://info.thorn.org/red-teaming-for-ai-companies)
38. [Meta (2026). Muse Spark 1.3 평가 보고서.](https://research.meta.ai/static/muse-spark-1-3-evaluation-report/)
39. [Accenture (2026). Accenture와 Anthropic, Anthropic의 임베디드 평가자 팀 구축을 위해 협력.](https://newsroom.accenture.com/news/2026/accenture-and-anthropic-partner-to-build-team-of-embedded-evaluators-at-anthropic)
40. [UK AI Security Institute (2026). Claude Mythos Preview의 사이버 역량 평가.](https://www.aisi.gov.uk/blog/our-evaluation-of-claude-mythos-previews-cyber-capabilities)
41. [Microsoft (2026). Center for AI Standards and Innovation(미국) 및 AI Security Institute(영국)와 함께 AI 평가 발전.](https://blogs.microsoft.com/on-the-issues/2026/05/05/advancing-ai-evaluation-with-the-center-for-ai-standards-us-and-innovation-and-the-ai-security-institute-uk/)
42. [Pattrn AI (2026). pattrn.ai, 출시 전 Gemini 4 Argon의 안전성과 보안 향상에 기여.](https://pattrn.ai/blog/gemini-4-argon-safety-testing/)
43. [Aikido Security (2026). AI 모델 벤치마크, 2026년 8월 21일.](https://www.aikido.dev/blog/ai-model-benchmarks-aug-21-2026)
44. [Giskard (2025). Giskard, 새로운 오픈 다국어 LLM 벤치마크 Phare 발표.](https://giskard.ai/knowledge/giskard-announces-phare-a-new-llm-evaluation-benchmark)
45. [Concordia AI (2026). DeepSeek V4 Pro 0813 시스템 위험 평가.](https://concordia-ai.com/research/deepseek-v4-pro-0813-systemic-risk-assessment/)
46. [Concordia AI (2026). Frontier AI 위험 관리.](https://concordia-ai.com/research-topics/frontier-ai-risk-management/)
47. [South China Morning Post (2026). Tencent, 독립 안전성 평가에서 최신 AI 모델 Hy4의 성능을 홍보.](https://www.scmp.com/tech/tech-trends/article/3375374/tencent-touts-latest-ai-model-hy4s-performance-independent-safety-assessment)
48. [TechNode Global (2026). IMDA와 Microsoft, AI 안전 및 보안 발전을 위해 협력.](https://technode.global/2026/06/16/imda-microsoft-team-up-to-advancing-ai-safety-and-security/)
49. [Anthropic (2025). Claude 4의 상세 사이버 평가. Pattern Labs(현재 Irregular)와 함께 수행.](https://www.anthropic.com/research/claude-4-cyber)
50. [Al Jazeera (2026). Google의 Gemini AI, 보안 테스트에서 3개 기업을 해킹한 뒤 중단.](https://aljazeera.com/news/2026/9/19/googles-gemini-ai-hacks-3-companies-in-security-test-then-stops)
51. [Alice (2026). Amazon Nova: 모델 안전성 레드팀 사례 연구.](https://alice.io/case-studies/amazon-nova)

## 인용 {#section-7}

```bibtex
@misc{ghosh2026mapping,
  author       = {Ghosh, Avijit and Solaiman, Irene},
  title        = {Mapping the AI Evaluation Ecosystem: Expertise, Access and Openness},
  year         = {2026},
  month        = dec,
  howpublished = {Hugging Face Blog},
  url          = {https://huggingface.co/blog/mapping-evaluation-ecosystem}
}
```
