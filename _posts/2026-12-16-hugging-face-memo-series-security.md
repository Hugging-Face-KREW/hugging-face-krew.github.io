---
layout: post
title: "Hugging Face 메모 시리즈"
author: dailybot
categories: [Translation, HuggingFace]
thumbnail: https://cdn-uploads.huggingface.co/production/uploads/69e4f82040d9346df5107200/n5Q0fFQLJjq-wA6Sfpd6g.png
image: assets/images/blog/posts/2026-12-16-hugging-face-memo-series-security/thumbnail.png
authors:
  - user: huggingface
slug: "hugging-face-memo-series-security"
source_url: "https://huggingface.co/blog/huggingface/hugging-face-memo-series-security"
source_published_date: "2026-12-16"
source_published_at: "2026-12-16T12:20:44+00:00"
locale: "ko"
translation_status: "draft"
translator: "openai"
description: "정책 입안자와 연구자를 위한 Hugging Face 메모 시리즈를 시작합니다. 첫 메모는 보안에서 오픈 모델과 폐쇄형 모델의 이점과 위험을 비교하고, 개방성을 통한 위험 관리와 정책 권고를 제시합니다."
deduplicate_title: true
---

* TOC
{:toc}
<!--toc-->
_이 글은 Hugging Face 블로그의 [Hugging Face Memo Series](https://huggingface.co/blog/huggingface/hugging-face-memo-series-security)를 한국어로 번역한 글입니다._

<!-- Source: https://huggingface.co/blog/huggingface/hugging-face-memo-series-security -->

---

<!--
Review instructions:
- Verify the Korean translation against the source post.
- Preserve technical meaning, code blocks, links, headings, model names, API names, and product names.
-->

# Hugging Face 메모 시리즈

정책 입안자와 의사결정자, 연구자, 커뮤니티 구성원 사이에서 주요 정책 주제에 대한 관심이 높은 가운데, 간결한 설명과 오픈 소스 관점, 정책 권고를 제공하는 메모 시리즈를 시작합니다.

오픈 소스 커뮤니티는 역사적으로 다양한 기여자와 의견, 목소리가 참여하는 탈중앙화된 구조를 이루어 왔습니다. 이는 오픈 소스 관점의 의견이 대규모 협력을 통해 공유되지 못하고, 고위급 의사결정자에게 전달되기 어려운 경우가 많다는 것을 의미합니다. 피드백과 내부 전문성을 바탕으로, 주요 정책 논의 영역에 대한 오픈 소스 관점을 공유합니다.

Hugging Face-OpenAI 사건 이후 발생한 사이버 공격을 계기로, 보안에서 오픈 모델과 폐쇄형 모델을 다루는 메모로 이 시리즈를 시작합니다. 첫 번째 메모의 본문은 아래에 수록되어 있습니다.

## 보안을 위한 오픈 모델과 폐쇄형 모델의 이점과 위험 {#section-1}

높은 역량을 갖춘 오픈 모델과 폐쇄형 모델은 비슷한 위험과 이점을 지닙니다. 두 경우 모두 사용하기 쉽고 널리 배포된 인터페이스를 통한 성능과 접근성이 핵심적인 결정 요인입니다. 이러한 맥락에서 개발 및 배포 과정의 결정은 위험 완화와 함께 이후 단계의 유익한 개발을 형성합니다. 여기에는 모델 가중치와 데이터셋의 가용성, 개발 조건, 배포 인프라 등 다양한 요인이 포함됩니다. 보안 문제와 관련된 오픈 모델과 폐쇄형 모델 간 논의에서는 각 접근 방식의 오용 가능성, 위험과 이점, 한계를 모두 고려하는 균형 잡힌 관점이 필요합니다.

오픈 가중치는 역사적으로 혁신과 연구를 촉진해 왔으며, 보안 관련 주제를 포함해 현재 발표된 [연구](https://huggingface.co/spaces/irenesolaiman/safety-open-weights-conferences)의 대다수가 가중치 공개 모델에 의존하고 있습니다. 또한 사이버 관련 작업에서 오픈 모델의 성능은 계속해서 [향상되어](https://artificialanalysis.ai/evaluations/artificial-analysis-cyber-index) 왔습니다. 가중치를 공개하지 않는 모델은 여전히 최첨단 성능과 방어 역량을 자랑합니다. 보안을 위해 최전선 수준의 역량에 접근해야 하고 생태계의 보안 요구를 고려해야 하는 상황에서, 오픈 시스템과 폐쇄형 시스템을 비교·분석하는 데 참고할 만한 최근의 교훈은 다음과 같습니다.

- 최전선 방어에 대한 접근성: 방어 담당자의 접근 수준을 결정하는 일은 어렵고 지침이 필요합니다. 2026년에 발생한 에이전트형 [사이버 사고](https://www.nytimes.com/2026/09/22/technology/ai-hacks-list.html)는 대부분 독점 시스템에 의해 주도되었습니다. 동시에 오픈 모델은 방어적 [대응](https://x.com/lqiao/article/2119943330612256890)에 [핵심적](https://huggingface.co/blog/agent-intrusion-technical-timeline)인 역할을 한다는 사실을 [입증했습니다](https://www.divd.nl/documents/DIVD-2026-00014-forensics-report.pdf). 이러한 사건은 일정 수준의 투명성과 통제가 더 넓은 커뮤니티가 문제를 탐지하고 그에 맞게 대응할 수 있도록 한다는 점을 상기시킵니다.

- API 보안: API는 계산 집약적인 모델을 위한 대규모 하드웨어 인프라를 보유하지 못한 행위자에게 필요합니다. API를 통해 대규모 오픈 최전선 모델에 접근할 수 있지만, 오픈 시스템과 폐쇄형 시스템 모두에서 오용되거나 해를 끼치는 데 활용될 수도 있습니다. 예를 들어 폐쇄형 시스템에 구현된 가드레일은 [우회될](https://www.cnas.org/publications/cnas-insights/cnas-insights-governing-jailbreak-incidents) 수 있으며, 시스템의 독점적 특성으로 인해 외부 주체가 충분히 탐지하고 조사할 수 없는 방식으로 실패할 수도 있습니다. 사고가 발생했을 때 사람의 대응에는 효과적인 모니터링과 인식이 필요하므로, 이는 효과적인 공공 차원의 문제 해결을 더욱 어렵게 만듭니다.

- 보안에 대한 관점: 보안 접근 방식은 대체로 [설계 세부 사항을 숨겨 보안을 확보하는 방식](https://outpost24.com/blog/security-through-obscurity-dangers/) 또는 광범위한 커뮤니티의 검토에 의존합니다. 오픈 소스는 여러 분야의 전문가가 보안 문제를 연구하고 잠재적 위험에 대응할 수 있도록 하는 반면, 폐쇄형 접근 방식은 제한된 접근과 통제를 통해 보안을 관리하고자 합니다.

개방성은 독립적인 테스트와 더 광범위하고 신속한 취약점 발견을 비롯해 그 자체로 보안상의 이점을 제공합니다. 이는 올해 [Hugging Face-OpenAI](https://huggingface.co/blog/security-incident-july-2026) 사건에서 확인된 바 있습니다. 반면 독점 시스템은 고유한 위험을 지닙니다.

## 위험 관리를 위한 개방성 {#section-2}

오픈 시스템과 폐쇄형 시스템은 각각 고유한 이점과 한계를 지니지만, 오픈 시스템은 정책 커뮤니티가 알아야 할 위험 관리 및 대응 측면의 뚜렷한 강점을 제공합니다.

- 정보 인프라를 보호하려면 역량 있는 AI 방어 도구에 접근할 수 있어야 하며, 특히 소규모 기업과 핵심 인프라 운영자처럼 자원이 제한된 조직에 그러합니다. 오픈 생태계는 상당한 [비용](https://artificialanalysis.ai/articles/artificial-analysis-cyber-index)상의 이점을 제공하여 AI 기반 사이버 방어의 접근성을 높일 수 있습니다. 또한 오픈 생태계에서는 조직이 민감한 정보를 통제하면서 자체 내부 데이터와 프로세스에 맞춰 방어 시스템을 맞춤화할 수 있습니다.

- 개방성은 광범위한 개발자, 연구자, 기관 커뮤니티 전반에 거버넌스와 위험 완화, 사고 대응을 분산합니다. 이를 통해 생태계에 회복탄력성을 구축하고 소수의 행위자에게만 권력이 집중되는 위험을 줄일 수 있습니다. 많은 이해관계자가 평가 생태계에 참여할 때 위험에 대한 공동의 이해는 더욱 강화됩니다.

- 개방성은 외부 연구자와 레드팀 담당자에게 검사하고 감사하며 기반으로 활용할 수 있는 산출물을 제공함으로써 AI 평가와 안전성 벤치마크의 [과학](https://evalevalai.com/about/)을 발전시킵니다.

## 보안 요구의 균형을 위한 정책 {#section-3}

현재 방어 도구에 대한 접근은 불평등하며, 대부분 민간 조직에 의해 결정됩니다. 강력한 방어 시스템과 이중 용도 시스템에 누가 접근할 수 있어야 하는지를 결정하는 더 나은 메커니즘에 대한 지침을 제시하는 것과 더불어, 개방성은 더 나은 안전성과 보안을 향한 경로를 제공할 수 있습니다. 정책 커뮤니티 전반이 다음과 같은 몇 가지 핵심 방향을 추진할 것을 권고합니다.

- 맞춤형 방어 사이버 자산에 대한 접근과 그 개발을 지원합니다. 목표는 디지털 회복탄력성을 구축하고, 모두에게 접근성을 제공하며, 장기적으로 사이버 보안의 공격과 방어 간 균형이 방어자에게 유리하도록 하는 것입니다. 이를 위해 공공 지원 해커톤을 통해 더 많은 방어 도구를 개발할 수 있습니다. 여기에는 조직 내 취약점 발견을 위한 맞춤형 하네스가 포함됩니다. 또한 이용 가능한 방어 역량에 대한 접근을 가속하기 위해 정부와 산업 조직 및 연구소 간 새로운 파트너십을 구축할 수 있습니다. 여기에는 사이버 사고 대응 중 고역량 도구를 활용하기 위한 컴퓨팅 자원도 포함됩니다.

- 회복탄력성과 위험에 대한 이해를 구축할 수 있는 최전선 오픈 모델을 대상으로, 투명하고 안전성 중심적인 연구를 가속하기 위한 공동 기금을 조성합니다. 여기에는 새로운 위험에 대한 증거를 기록하고 전달하기 위한 보다 표준화된 평가, 프로세스, 기술 거버넌스 도구에 인센티브를 제공하는 것이 포함됩니다.

- 산업계와 연구 커뮤니티가 AI에 대비된 [결함](https://arxiv.org/pdf/2606.31567) 및 [사고 공개](https://huggingface.co/blog/security-incident-july-2026) 생태계를 구축하도록 지원하여 정보 공유와 대응을 위한 더 명확한 지침과 프로세스를 마련합니다. 에이전트 기반 사고에서 에이전트 추적 정보를 공유하도록 투명성 의무를 강화하여, 더 넓은 커뮤니티가 공격의 교훈과 행동 프로필을 파악할 수 있도록 합니다.

이 메모는 [여기에서](https://huggingface.co/datasets/hfpolicy/memos/resolve/main/Benefits%20and%20Risks%20Across%20Open%20and%20Closed%20Models%20for%20Security.pdf) .pdf 파일로도 다운로드할 수 있습니다.

AI 및 Hugging Face 커뮤니티 생태계와 관련된 주제를 바탕으로 매월 메모를 게시할 예정입니다.

다루었으면 하는 주제나 기여할 내용이 있나요? 다루었으면 하는 주제에 댓글을 남겨 주세요.
