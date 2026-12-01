---
layout: post
title: 'Granite Docling V2: 엔드투엔드 문서 변환을 위한 컴팩트 비전-언어 모델'
author: dailybot
categories:
- Translation
- HuggingFace
thumbnail: https://cdn-uploads.huggingface.co/production/uploads/63c64fdd77caf00391006211/w26nJ_bJx4XwNsIpoSSLJ.png
image: assets/images/blog/posts/2026-11-30-granite-docling-v2-compact-vision-language-models/thumbnail.png
authors:
- user: ibm-granite
slug: granite-docling-v2-compact-vision-language-models
source_url: https://huggingface.co/blog/ibm-granite/granite-docling-v2-compact-vision-language-models
source_published_date: '2026-11-30'
source_published_at: '2026-11-30T15:10:01+00:00'
locale: ko
translation_status: draft
translator: openai
description: '* TOC {:toc} <!--toc--> _이 글은 Hugging Face 블로그의 [Granite Docling V2:
  Compact Vision-Language Models for End-to-End Document Conversion](https://huggingface.'
---
* TOC
{:toc}
<!--toc-->
_이 글은 Hugging Face 블로그의 [Granite Docling V2: Compact Vision-Language Models for End-to-End Document Conversion](https://huggingface.co/blog/ibm-granite/granite-docling-v2-compact-vision-language-models)를 한국어로 번역한 글입니다._

<!-- Source: https://huggingface.co/blog/ibm-granite/granite-docling-v2-compact-vision-language-models -->

---

<!--
Review instructions:
- Verify the Korean translation against the source post.
- Preserve technical meaning, code blocks, links, headings, model names, API names, and product names.
-->

# Granite Docling V2: 엔드투엔드 문서 변환을 위한 컴팩트 비전-언어 모델

[![01_carved_landscape (1)](https://cdn-uploads.huggingface.co/production/uploads/63c64fdd77caf00391006211/ovpGAmfIvfg_7za3z1pD-.png)](https://cdn-uploads.huggingface.co/production/uploads/63c64fdd77caf00391006211/ovpGAmfIvfg_7za3z1pD-.png)

문서는 단순한 텍스트 그 이상입니다. 표, 수식, 코드, 목록, 그림, 그리고 문서를 읽는 순서에도 모두 의미가 담겨 있지만, 대부분의 변환 도구는 변환 과정에서 그 의미의 일부를 잃습니다. 오늘 IBM의 [Docling](https://docling.ai) 팀은 Granite Docling V2를 출시합니다. Granite Docling V2는 모든 페이지를 각 요소가 제자리에 배치된 완전하고 구조화된 문서로 단일 단계에서 변환하는 두 가지 컴팩트 오픈 모델입니다.

Granite Docling V2는 [SmolDocling](https://huggingface.co/ds4sd/SmolDocling-256M-preview)과 [Granite Docling 258M](https://huggingface.co/ibm-granite/granite-docling-258M)의 다음 단계입니다. 전체 페이지를 읽는 하나의 소형 모델이라는 두 모델의 유용한 특성을 유지하면서 정확도를 크게 향상했으며, 새로운 500M 모델은 Granite Docling 258M보다 빠르기도 합니다.

- [Granite Docling V2 2B](https://huggingface.co/ibm-granite/granite-docling-v2-2b): 가장 정확한 모델로, 10개의 벤치마크 전체에서 가장 높은 정확도와 최고의 페이지 레이아웃 성능을 제공합니다. 밀도 높은 페이지, 작은 글씨, 복잡한 표와 수식을 읽을 수 있으며, 과학 논문과 재무 보고서부터 양식, 신문, 슬라이드까지 폭넓은 문서를 처리합니다.

- [Granite Docling V2 500M](https://huggingface.co/ibm-granite/granite-docling-v2-500m): H100 한 대에서 초당 18.49페이지를 처리하며 정확도 면에서 근소하게 뒤처집니다. 밀도 높은 페이지나 작은 글씨처럼 더 면밀한 처리가 필요한 페이지만 자세히 살펴보므로, 그 외의 문서에서는 빠른 속도를 유지합니다. 대규모 문서 모음 변환을 위해 설계되었습니다.

[![teaser](https://cdn-uploads.huggingface.co/production/uploads/63c64fdd77caf00391006211/ZN5wDWawhDn5YbCg0wqtB.png)](https://cdn-uploads.huggingface.co/production/uploads/63c64fdd77caf00391006211/ZN5wDWawhDn5YbCg0wqtB.png)
Granite Docling V2는 10개의 문서 변환 벤치마크 전체에서 정확도와 속도의 프런티어를 제시합니다. 2B 모델은 가장 정확하며, 500M 모델은 훨씬 더 높은 속도로 이에 근접한 정확도를 제공합니다.

두 모델 모두 IBM, NVIDIA, Red Hat, ABBYY, HumanSignal이 LF AI & Data 산하에서 설립한 워킹 그룹이 개발한 문서용 오픈 형식인 [DocLang](https://doclang.ai)을 사용합니다. 모든 제목, 문단, 표, 수식, 그림은 유형과 페이지 내 위치, 읽기 순서상의 위치를 유지하므로 일반 텍스트로 평탄화되지 않습니다. 하나의 출력 결과를 Docling을 사용해 Markdown, HTML 또는 JSON으로 쉽게 변환할 수 있으며, 검색, RAG, 에이전트에 바로 사용할 수 있습니다. 페이지의 일부만 필요하신가요? 표, 수식 또는 텍스트만 요청하면 됩니다.

더 빠른 속도가 필요하신가요? Granite Docling V2 2B Flash와 500M Flash는 Docling for IBM watsonx 및 Docling for IBM watsonx Software에서 동일한 정확도를 더 빠르게 제공합니다.

두 모델 모두 Apache 2.0 라이선스로 공개되며, [Hugging Face Transformers](https://github.com/huggingface/transformers), 빠른 서빙을 위한 [vLLM](https://github.com/vllm-project/vllm), Apple silicon에서의 [MLX-VLM](https://github.com/Blaizzy/mlx-vlm), [Docling](https://github.com/docling-project/docling)과 함께 실행할 수 있습니다.

시작하기: [Granite Docling V2 Playground](https://huggingface.co/spaces/ibm-granite/granite-docling-v2-playground)에서 사용해 보고, [Docling Benchmark Explorer](https://docling.ai/benchmarks/)에서 두 모델의 성능을 비교해 보며, [기술 보고서](https://arxiv.org/pdf/2611.37727)를 읽고 어떻게 구축되었는지 알아보세요. 자세한 내용은 [docling.ai](https://docling.ai)에서 확인할 수 있습니다.
