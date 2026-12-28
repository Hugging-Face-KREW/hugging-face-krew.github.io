---
layout: post
title: "NVIDIA Nemotron 3.5 Transcribe를 사용한 아랍어 ASR: 프롬프트 언어가 중요한 이유"
author: dailybot
categories: [Translation, HuggingFace]
thumbnail: https://cdn-uploads.huggingface.co/production/uploads/69d3b8f1ff3dcb003329920a/b7s-be0ljn8ThuMAeMc-f.jpeg
image: assets/images/blog/posts/2026-12-18-nemotron-transcribe-arabic-prompts/thumbnail.jpeg
authors:
  - user: nvidia
slug: "nemotron-transcribe-arabic-prompts"
source_url: "https://huggingface.co/blog/nvidia/nemotron-transcribe-arabic-prompts"
source_published_date: "2026-12-18"
source_published_at: "2026-12-18T05:00:13+00:00"
locale: "ko"
translation_status: "draft"
translator: "openai"
description: "프롬프트를 영어가 아닌 아랍어로 작성하면 Nemotron 3.5 Transcribe의 아랍어 전사 오류율이 얼마나 낮아지는지 실험했습니다. SADA 6,189개 클립에서 WER이 56.55%에서 45.27%로 낮아졌고, 여섯 개 테스트 세트 모두에서 개선됐습니다."
deduplicate_title: true
---

* TOC
{:toc}
<!--toc-->
_이 글은 Hugging Face 블로그의 [Arabic ASR with NVIDIA Nemotron 3.5 Transcribe: Why the Prompt Language Matters](https://huggingface.co/blog/nvidia/nemotron-transcribe-arabic-prompts)를 한국어로 번역한 글입니다._

<!-- Source: https://huggingface.co/blog/nvidia/nemotron-transcribe-arabic-prompts -->

---

<!--
Review instructions:
- Verify the Korean translation against the source post.
- Preserve technical meaning, code blocks, links, headings, model names, API names, and product names.
-->

# NVIDIA Nemotron 3.5 Transcribe를 사용한 아랍어 ASR: 프롬프트 언어가 중요한 이유

이미 “아랍 문자만 사용하세요”라는 지시가 들어 있다면, 이 지시를 영어로 쓰는지 아랍어로 쓰는지가 중요할까요?

아랍어 전사에서는 두 가지를 모두 테스트해 볼 가치가 있습니다. 6,189개 클립으로 구성된 SADA 테스트 세트에서 NVIDIA Nemotron 3.5 Transcribe의 단어 오류율(WER)은 아랍어 지시문을 사용했을 때 19.9% 낮았습니다. 후속 실험에서는 지시문 언어와 표현이 모두 개선에 기여한 것으로 나타났습니다.

한 아랍어 녹음에서 영어 프롬프트는 타밀어 문자로 텍스트를 생성했습니다. 아랍어 프롬프트는 정규화 후 기준 전사문과 일치하는 전사문을 생성했습니다.

6개 Open Universal Arabic ASR Leaderboard 테스트 세트 전체를 대상으로 한 별도의 비교에서도 아랍어 지시문을 사용했을 때 오류율이 더 낮았습니다. 다만 영어와 아랍어 실행에는 서로 다른 하드웨어가 사용되었습니다.

## 아랍어 ASR에서 지시문 언어가 중요한 이유는 무엇일까요? {#section-1}

[Nemotron 3.5 Transcribe](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Transcribe-30B-A4B)는 지시를 따르는 음성 모델입니다. [기술 보고서](https://research.nvidia.com/labs/nemotron/files/NVIDIA-Nemotron-3.5-Transcribe-Technical-Report.pdf)에 설명된 대로, 음성 인코더가 오디오를 임베딩으로 바꾸고 언어 모델은 이 임베딩과 사용자의 텍스트 지시문을 바탕으로 전사문을 생성합니다. 말한 내용을 그대로 받아쓰거나 문어체로 다듬도록 요청할 수 있고, 번역이나 화자 표시 등 다른 출력 형식도 지정할 수 있습니다. 따라서 지시문도 전사 설정의 일부입니다.

아랍어를 예로 들면 이 관계를 쉽게 확인할 수 있습니다. 현대 표준 아랍어(MSA)와 지역 방언은 말소리가 다릅니다. 기준 전사문도 철자, 말더듬이나 머뭇거림, 숫자, 여러 언어를 섞어 쓰는 발화를 어떻게 표기하느냐에 따라 달라집니다. 문자 체계가 잘못되면 바로 눈에 띄지만, 미묘한 차이를 비교하려면 같은 채점기를 일관되게 사용해야 합니다. [Open Universal Arabic ASR Leaderboard](https://huggingface.co/spaces/elmresearchcenter/open_universal_arabic_asr_leaderboard)는 SADA, Common Voice 18.0, MASC clean 및 noisy, MGB-2, Casablanca에서 가져온 6개 테스트 세트를 제공합니다. 이 평가에 사용된 데이터 목록에는 46,757개 클립, 약 60시간 분량의 오디오가 포함되어 있습니다.

## 동일한 오디오에서 아랍어 지시문은 얼마나 도움이 될까요? {#section-2}

다른 조건을 고정한 비교에서는 SADA 테스트 세트의 6,189개 클립 전체를 두 지시문으로 평가했습니다. 오디오, 모델 가중치, 디코딩 설정, 채점기는 고정하고 지시문만 변경했습니다. 전체 추론과 채점 세부 사항은 측정 및 재현성 노트에 나와 있습니다.

영어 지시문

Audio transcription. Language: as spoken. Wording: verbatim, including fillers and repetitions. Formatting: punctuation and capitalization. Output: transcript only. Use Arabic script only.

아랍어 지시문

فرّغ هذا التسجيل الصوتي كما نُطق حرفياً، باللهجة العربية المنطوقة (فصحى أو عامية)، بالحروف العربية. لا تترجم ولا تصحح الكلام. أخرج النص فقط.

아랍어 지시문은 녹음에 사용된 표준어나 방언을 그대로 아랍 문자로 받아쓰고, 번역하거나 교정하지 말라는 요청입니다.

| 프롬프트 | WER | CER | 비아랍 문자가 주를 이루는 출력 |
| --- | --- | --- | --- |
| 영어 | 56.55% | 38.00% | 6,189개 중 2,317개 |
| 아랍어 | 45.27% | 24.85% | 6,189개 중 422개 |

WER 개선 폭은 11.28 퍼센트포인트였습니다.

초기 비교에서 아랍 문자의 비중이 절반 미만인 출력은 2,317개에서 422개로 줄었습니다. 이때는 출력에 글자가 하나 이상 있는 경우만 집계하고, 전체 글자 중 아랍 문자가 절반 미만이면 비아랍 문자가 주를 이루는 출력으로 분류했습니다.

[![Of the 11.28-point WER decrease, 9.24 points came from clips that switched to Arabic script, 1.82 from clips with Arabic script under both prompts, and 0.22 from other transitions.](https://cdn-uploads.huggingface.co/production/uploads/69d3b8f1ff3dcb003329920a/bi3vrKCfIqpDyhHeJgnVR.png)](https://cdn-uploads.huggingface.co/production/uploads/69d3b8f1ff3dcb003329920a/bi3vrKCfIqpDyhHeJgnVR.png)

그림 1. 단어 오류율(WER)이 11.28%포인트 낮아진 원인입니다. 영어 지시문에서 주로 비아랍 문자가 나오다가 아랍어 지시문에서 아랍 문자가 나온 클립 1,900개가 9.24%포인트를 차지했습니다. 두 지시문 모두에서 아랍 문자가 나온 클립 3,835개는 1.82%포인트, 나머지 454개는 합산해 약 0.22%포인트를 차지했습니다. 문자 체계가 바뀐 클립에서 개선 폭이 가장 컸고, 두 조건 모두 아랍 문자가 나온 클립에서도 전반적으로 정확도가 높아졌습니다.

첫 번째 클립은 이러한 전환 중 하나입니다. 저장된 예측 결과는 다음과 같습니다.

Reference: هذا معناه انك انسان ضعيف وخواف

영어 프롬프트 출력: அதன் எனக் தான் தவிர் குவாஸ்.

아랍어 프롬프트 출력: هذا معناه إنك إنسان ضعيف وخواف.

영어 지시문은 아랍어 문자를 명시적으로 요청했지만, 일부 클립의 출력은 타밀어, 데바나가리 문자, 라틴 문자, 키릴 문자 또는 기타 문자 체계를 사용했습니다. 또한 두 지시문은 표현도 다르므로, 이 비교만으로는 지시문 언어의 효과와 내용의 효과를 분리할 수 없습니다.

## 지시문 언어와 표현 중 무엇이 영향을 미칠까요? {#section-3}

이러한 요인을 구분하기 위해 다음 테스트에서는 영어 지시문을 아랍어로, 아랍어 지시문을 영어로 번역했습니다. 이를 통해 동일한 SADA 클립에서 2×2 비교를 구성했습니다. 각 행은 요청된 내용을 대략적으로 고정하고, 열은 지시문 언어를 변경합니다. 번역은 의도된 지시문을 가능한 한 충실하게 유지했지만, 어떤 번역도 모든 뉘앙스를 보존할 수는 없습니다.

| 지시문 내용 | 영어 WER / CER | 아랍어 WER / CER |
| --- | --- | --- |
| 원래 영어 지시문 내용 | 56.55% / 38.00% | 46.08% / 25.33% |
| 원래 아랍어 지시문 내용 | 51.17% / 33.10% | 45.27% / 24.85% |

원래 영어 지시문의 내용을 유지한 채 언어를 아랍어로 바꾸자 WER이 10.47%포인트 낮아졌습니다. 원래 아랍어 지시문의 내용으로 같은 비교를 하면 5.90%포인트 낮아졌습니다. 두 효과 사이의 4.57%포인트 차이(원본 녹음 단위 재표집에 따른 95% 구간은 3.38~5.62%포인트)는 상호작용을 보여 줍니다. 즉, 프롬프트 언어의 효과는 표현에 따라 달라졌습니다.

같은 언어에서도 표현에 따라 결과가 달랐습니다. 영어에서는 두 번째 지시문의 내용으로 바꾸자 WER이 5.38%포인트 낮아졌습니다. 아랍어에서는 차이가 0.81%포인트였습니다. 이 결과는 이번 지시문과 테스트 세트에서 얻은 것으로, 아랍어 지시문의 효과를 하나의 수치로 일반화할 수는 없습니다.

## 프롬프트 효과는 모델의 어디에서 나타날까요? {#section-4}

이 효과가 어디서 나타나는지 모델 구조를 통해 살펴볼 수 있습니다. 오디오는 병렬 전문가 인코더(Parallel Expert Encoder)를 통과합니다. 음성 인식 경로는 음향 특징을 처리하고, 가중치가 고정된 화자 분리 경로는 화자의 발화 활동 정보를 제공합니다. 두 경로의 프레임을 결합해 언어 모델의 임베딩 공간으로 투영한 뒤 사용자 메시지의 오디오 자리표시자에 넣습니다. Nemotron 3.5 Lightning 언어 모델은 텍스트 지시문과 오디오 임베딩을 하나의 시퀀스로 읽고 토큰 단위로 전사문을 예측합니다.

[![The encoder produced identical audio embeddings for eight clips under both prompts. In a separate test, the first script-bearing token was Arabic on 62% of clips with the English prompt and 93% with the Arabic prompt.](https://cdn-uploads.huggingface.co/production/uploads/69d3b8f1ff3dcb003329920a/rWUFflQeIjUkVJOa7gCOM.png)](https://cdn-uploads.huggingface.co/production/uploads/69d3b8f1ff3dcb003329920a/rWUFflQeIjUkVJOa7gCOM.png)

그림 2. 기술 보고서의 모델 구조를 실험에 맞게 단순화한 그림입니다. 조사한 클립 8개에서는 두 프롬프트 모두 인코더 출력과 언어 모델에 입력되는 오디오 임베딩이 같았습니다. 막대는 별도의 클립 6,189개에서 문자 체계를 식별할 수 있는 첫 번째 토큰을 분류한 결과입니다. 그보다 앞서 나온 문자 체계와 무관한 토큰은 건너뛰었으며, 불완전한 UTF-8 접두부는 토크나이저의 바이트를 기준으로 분류했습니다.

이 8개 클립에서는 두 프롬프트로 얻은 인코더 출력이 비트 단위까지 같았으며, 언어 모델 입력의 오디오 위치에 삽입된 임베딩도 마찬가지였습니다. 프롬프트가 달라지면서 주변 텍스트가 바뀌었고 오디오 임베딩의 토큰 위치도 달라졌을 수 있습니다. 언어 모델이 각 시퀀스를 처리한 뒤에는 오디오 위치의 은닉 상태가 달랐습니다. 이 클립에서 차이가 발생한 시점은 오디오 인코딩 이후로 좁혀지지만 특정 지시문의 특징이나 내부 회로까지 구분해 낸 것은 아닙니다.

별도 분석에서는 문자 체계와 무관한 토큰을 건너뛰고 문자 체계를 식별할 수 있는 첫 토큰을 조사했습니다. 부분적인 UTF-8 접두부는 토크나이저 바이트로 분류했습니다. 영어 프롬프트에서는 SADA 클립 3,825개에서 아랍 문자, 590개에서 타밀 문자가 먼저 나왔습니다. 아랍어 프롬프트에서는 각각 5,767개와 178개였습니다. 이 수치는 완성된 전사문에 사용된 문자와도 잘 맞습니다. 영어 프롬프트에서 주로 비아랍 문자가 출력된 클립을 보면, 반환된 상위 20개 토큰에 아랍 문자 후보가 없는 경우가 많았습니다. 이 목록에서 아랍 문자 후보의 확률을 합한 값은 평균 3%였습니다. 문자 체계의 차이가 첫 유의미한 문자 토큰 생성 단계에서부터 드러나는 경우가 많았다는 뜻입니다. 상위 20개 밖의 아랍 문자 토큰에 할당된 확률은 이 결과로 알 수 없습니다.

종합하면, 지시문은 언어 모델이 인코딩된 음성을 문자로 옮기는 방식에 영향을 미치며, 문자 체계를 식별할 수 있는 첫 토큰부터 차이가 나타납니다. 이 결과만으로는 모델이 음성의 언어를 내부적으로 어떻게 표현하는지 알 수 없습니다.

## 영어 프롬프트에서 아랍어를 명시하면 도움이 될까요? {#section-5}

영어에서 아랍어를 명시적으로 언급하면 비슷한 개선을 얻을 수 있을까요? 모델과 추론 설정을 변경하지 않고 6,189개 SADA 클립 전체에서 두 가지 영어 대안을 테스트했습니다. 하나는 간단히 “Transcribe this Arabic audio.”라고 요청하는 방식이었습니다. 다른 하나는 기존 프롬프트를 유지하되 “Language: as spoken”을 “Language: Arabic”으로 바꾼 방식이었습니다.

| 프롬프트 | WER | CER | 타밀 문자 출력 수 |
| --- | --- | --- | --- |
| 기존 영어 지시문 | 56.55% | 38.00% | 585 |
| “Transcribe this Arabic audio.” | 54.24% | 35.22% | 336 |
| 기존 영어 지시문에 다음을 지정한 경우: “Language: Arabic” | 57.51% | 37.89% | 507 |
| 아랍어 지시문 | 45.27% | 24.85% | 172 |

짧은 영어 요청은 원래 영어 지시문보다 WER을 2.31%포인트 낮췄습니다. 아랍어 지시문을 사용하면 여기서 8.97%포인트 더 낮아졌습니다. 언어 필드만 “Arabic”으로 바꾸었을 때는 WER이 개선되지 않았습니다.

## 문자 선택에 영향을 미치는 다른 요인은 무엇일까요? {#section-6}

추가 실험에서는 언어 식별, 디코딩 제약, 메시지 위치에 따라 어떤 문자 체계가 선택되는지 조사했습니다.

### 언어 식별 실험에서도 나타난 타밀어와의 연관성

녹음에서 사용한 언어가 무엇인지 영어로 묻자 모델은 SADA 클립 714개에 대해 “Tamil”이라고 답했습니다. 원래 영어 전사 프롬프트에서 타밀 문자로 출력된 585개 중 428개가 여기에 포함됩니다. 언어 식별 질문도 영어로 했으므로 같은 방식으로 프롬프트의 영향을 받았을 수 있습니다. 서로 다른 과제에서 타밀어와의 연관성이 반복되지만, 모델이 음성을 타밀어로 인식했다는 독립적인 증거는 아닙니다.

### 아랍어 전용 decoding constraint 테스트

아랍 문자 이외의 글자가 포함된 토큰을 차단하되 숫자, 문장 부호, 공백은 허용했습니다. 이 제약을 원래 영어 프롬프트에 적용하자 WER이 56.55%에서 75.85%로 높아졌습니다. 클립 1,267개에서는 글자가 전혀 나오지 않았습니다. 허용된 기호만 사용하거나 생성 길이 한도까지 출력을 이어 가는 경우가 많았습니다. 이 실험에서 사용 가능한 문자 체계를 제한해도 전사 정확도는 개선되지 않았습니다.

### 메시지 위치와 방언 힌트의 영향은 더 작았습니다

아랍어 지시문을 사용자 메시지에서 시스템 메시지로 옮기자 타밀 문자 출력은 172개에서 32개로 줄었지만 WER은 45.27%에서 47.93%로 높아졌습니다. 그 밖의 잘못된 문자 체계로 응답한 사례도 늘었고, 생성 한도에 도달한 횟수도 21회에서 57회로 늘었습니다. 모든 SADA 클립에 사우디아라비아 방언을 지정하자 WER이 0.23%포인트 높아졌고, 각 클립에 표시된 방언을 사용하자 0.04%포인트 낮아졌습니다. Casablanca에서는 각 클립의 국가 정보를 방언 힌트로 활용하자 WER이 0.60%포인트 낮아졌습니다. 어느 조건에서도 아랍어 사용자 지시문을 사용했을 때만큼 큰 개선은 나타나지 않았습니다.

## 6개 아랍어 테스트 세트 전체에서 개선이 유지될까요? {#section-7}

앞선 실험에서는 한 데이터셋에서 동일한 추론 설정으로 지시문만 바꿔 효과를 측정했습니다. 이어서 여섯 테스트 세트 전체에 아랍어 지시문을 적용하고 이전 영어 프롬프트의 예측 결과도 같은 버전의 채점기로 다시 평가했습니다. 이 비교에서는 영어와 아랍어의 추론 실행 시점과 하드웨어가 다릅니다. 따라서 조건을 완전히 통제한 두 번째 실험으로 해석하기보다는 더 넓은 범위에서 같은 경향을 보인다는 근거로 해석해야 합니다.

| 테스트 세트 | 클립 수 | 이전 영어 WER / CER | 아랍어 WER / CER |
| --- | --- | --- | --- |
| SADA | 6,189 | 56.41% / 37.85% | 45.27% / 24.85% |
| Common Voice 18 | 10,471 | 12.39% / 4.58% | 11.75% / 4.05% |
| MASC clean | 8,612 | 23.55% / 8.93% | 19.47% / 5.15% |
| MASC noisy | 9,394 | 37.26% / 16.07% | 32.14% / 11.17% |
| MGB-2 | 5,365 | 14.50% / 6.25% | 13.38% / 5.43% |
| Casablanca | 6,726 | 71.92% / 40.85% | 63.32% / 29.27% |
| 6개 세트 단순 평균 | 46,757 | 36.01% / 19.09% | 30.89% / 13.32% |

모든 세트에서 두 지표가 모두 낮아졌습니다. 평균 WER은 5.12%포인트, 평균 CER은 5.77%포인트 하락했습니다. 여기서 평균은 여섯 말뭉치별 점수에 같은 가중치를 준 산술 평균입니다. 모든 클립을 한데 모아 계산한 값과는 다릅니다. 이 표의 SADA 영어 결과 56.41%는 이전 실행에서, 앞서 제시한 56.55%는 조건을 통제해 다시 실행한 실험에서 얻었습니다.

Open Universal Arabic ASR Leaderboard에는 2026년 11월 25일부터 Nemotron 3.5 Transcribe가 등재되어 있습니다. 2026년 12월 9일 기준으로 [공개 기록](https://huggingface.co/spaces/elmresearchcenter/open_universal_arabic_asr_leaderboard/blob/main/app.py)에는 평균 WER 37.55%와 평균 CER 20.80%가 보고되어 있습니다. 이 글에서 보고한 WER 30.89%와 CER 13.32%는 별도의 아랍어 지시문 평가에서 나온 결과입니다. Nemotron 3.5 Transcribe는 범용 다국어 전사 모델이며, 아랍어 전용으로 구축된 모델들은 해당 리더보드에서 더 낮은 평균 오류율을 보고합니다. 프롬프트 테스트 후에도 대상 방언이나 분야에서 정확도 격차이 남는다면 미세 조정을 고려해 보세요. 이 글의 마지막에 있는 자료에는 사우디아라비아 방언 미세 조정 안내서가 포함되어 있습니다.

## 벤치마크 범위와 지역별 성능 {#section-8}

여섯 테스트 세트는 다양한 형태의 아랍어 발화를 담고 있습니다. Common Voice 18은 낭독 문장, MASC는 YouTube 녹음, MGB-2는 방송 음성, SADA는 사우디아라비아의 TV 프로그램, Casablanca는 드라마 대사로 구성됩니다.

SADA는 화자별 방언 정보를 제공하고, Casablanca는 북아프리카와 이집트, 레반트, 아라비아반도에 걸친 8개 국가별 집단을 다룹니다.

종합 점수는 지역별 전사 정확도의 차이를 가릴 수 있습니다. 예를 들어 아랍어 지시문을 사용했을 때 Casablanca의 전체 WER은 63.32%였지만 이집트로 분류된 클립 825개에서는 43.97%였습니다.

### SADA: 화자 방언별 결과

| 화자 방언 | 클립 수 | 영어 WER | 아랍어 WER |
| --- | --- | --- | --- |
| Najdi | 1,703 | 52.44% | 40.56% |
| Khaliji | 1,150 | 67.00% | 53.11% |
| Hijazi | 809 | 56.66% | 42.04% |

### Casablanca: 국가별 결과

여섯 세트를 비교할 때와 마찬가지로, Casablanca에서도 서로 다른 하드웨어에서 얻은 이전 영어 실행 결과와 별도 아랍어 실행 결과를 비교했습니다.

| 국가 | 클립 수 | 이전 영어 WER | 아랍어 WER |
| --- | --- | --- | --- |
| Algeria | 843 | 103.71% | 86.10% |
| Egypt | 825 | 49.55% | 43.97% |
| Jordan | 848 | 43.69% | 37.06% |
| Mauritania | 948 | 95.69% | 85.61% |
| Morocco | 1,045 | 94.76% | 87.26% |
| Palestine | 667 | 54.16% | 48.11% |
| UAE | 813 | 62.37% | 52.03% |
| Yemen | 737 | 64.97% | 58.70% |

집단별 차이에는 방언뿐 아니라 발화 내용과 녹음 조건도 영향을 미칠 수 있습니다. 단어 삽입 오류로 전체 오류 수가 기준 전사문의 단어 수를 넘어서면 WER이 100%를 초과할 수 있습니다.

결과를 해석할 때는 몇 가지 한계도 고려해야 합니다. 공개된 벤치마크 테스트 세트 6개를 사용했으며, 조건을 통제한 비교에 사용한 SADA는 나지드·걸프·히자즈 방언에 치우쳐 있습니다. 아랍어 지시문을 사용한 여섯 세트 중 Casablanca의 WER이 63.32%로 가장 높았습니다. 실험에서 사용한 지시문은 개발자가 작성할 수 있는 수많은 지시문 중 극히 일부입니다.

## 점수는 어떻게 계산할까요? {#section-9}

모든 조건에서 리더보드의 [수정되지 않은 `eval.py`(커밋 `070341f8`)](https://github.com/Natural-Language-Processing-Elm/open_universal_arabic_asr_leaderboard/blob/070341f8f49fddd723a3f4c40340a543b86eeb26/eval.py)를 그대로 사용해 채점합니다. 비교하기 전에 기준 전사문과 예측문에 같은 정규화 규칙을 적용합니다. 지정된 문장 부호와 아랍어 발음 구별 기호를 제거하고, 함자와 알리프의 일부 표기를 통일합니다. 동부 아라비아 숫자는 서구식 숫자로 바꾸고, 단독으로 쓰인 و는 뒤에 오는 단어에 붙입니다. 예를 들어 إلى와 الى는 같은 것으로 처리합니다. 다른 언어가 섞여 있는 구절을 포함해 라틴 문자는 그대로 비교합니다. 각 테스트 세트의 WER은 전체 클립의 단어 오류 수를 기준 전사문의 전체 단어 수로 나눈 값입니다.

## 측정 및 재현성 노트 {#section-10}

조건을 통제한 비교 실험은 NVIDIA DGX Station GB300 한 대에서 [BF16 체크포인트 리비전 `9d8cd6b7`](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Transcribe-30B-A4B/tree/9d8cd6b79bfdd427b6558a5fdbf76fcaf8c75341), vLLM 0.32.0, [커밋 `2ed70ab`의 NeMo Speech 플러그인](https://github.com/NVIDIA-NeMo/Speech/commit/2ed70aba1104df1940af0d6a0b811d3e255f3053)을 사용해 진행했습니다. 오디오는 16 kHz, 온도는 0으로 설정하고 추론 모드를 껐습니다. 두 지시문 모두 사용자 메시지에서 오디오 앞에 놓았습니다. 두 조건의 요청을 블록 단위로 번갈아 실행했으며 두 조건 모두 클립 6,189개를 실패나 누락 없이 처리했습니다.

리더보드의 [`070341f8`](https://github.com/Natural-Language-Processing-Elm/open_universal_arabic_asr_leaderboard/blob/070341f8f49fddd723a3f4c40340a543b86eeb26/eval.py) 커밋에 있는 채점기를 수정 없이 사용했습니다. 이 채점기는 말뭉치 단위로 WER과 CER을 계산하기 전에 기준 전사문과 예측문을 정규화합니다. 모든 조건에서 채점에 앞서 디코딩 결과에 모델 카드의 반복 생성 방지 규칙을 적용했습니다. 이 규칙은 긴 구절이 똑같이 반복되면 한 번만 남깁니다.

녹음별로 두 프롬프트의 예측을 쌍으로 유지한 채 원본 녹음을 재표집한 결과, WER 개선 폭의 95% 부트스트랩 구간은 9.94~12.65%포인트였습니다. 이는 녹음 표본에서 비롯된 불확실성을 추정한 값입니다. 추론을 다시 실행했을 때의 변동은 측정하지 않았습니다.

## 실험이 확립한 내용 {#section-11}

프롬프트 실험에서 원래 지시문을 아랍어로 번역하는 것만으로도 개선 폭의 대부분을 얻었습니다(SADA의 WER 감소 폭 11.28%포인트 중 10.47%포인트). 영어로 아랍어라는 언어명만 지정했을 때는 이런 효과가 없었습니다. 조사한 클립 8개에서는 두 조건에서 음성 인코더가 같은 표현을 제공했지만 언어 모델의 은닉 상태는 달랐습니다. 별도 실험에서는 문자 체계가 드러나는 첫 토큰부터 프롬프트의 영향을 확인할 수 있었습니다. 언어 모델 내부에서 차이가 나타나는 것으로 보이지만 그 이유를 완전히 설명할 수는 없습니다.

문맥에 따라 인식을 유도하는 키워드를 제외하면 학습 때 영어 지시문을 사용했기 때문에 아랍어 지시문으로 얻은 개선은 예상 밖이었습니다. 여섯 세트를 비교했을 때도 실행 조건과 하드웨어는 달랐지만 모든 세트에서 같은 방향으로 개선되었습니다.

지시를 따르는 음성 모델의 평가 절차에는 디코더와 채점기뿐 아니라 지시문도 포함해야 합니다. 이번 아랍어 음성 평가에서 영어 지시문과 대상 언어 지시문을 함께 시험한 결과, 모델 가중치를 바꾸지 않고도 정확도를 크게 높일 수 있었습니다. 실제 배포 환경마다 그곳에서 사용하는 지시문과 음성으로 개선 폭을 측정해야 합니다.

실제로 Nemotron 3.5 Transcribe로 아랍어 음성을 전사할 때는 위 아랍어 지시문을 사용자 메시지에서 오디오 앞에 배치하는 것부터 시작하세요. 영어 지시문에 아랍어라고 명시하거나 디코딩할 때 아랍 문자 이외의 글자가 들어간 토큰을 차단하는 방법으로는 이번 실험에서 같은 효과를 얻지 못했습니다. 사용할 음성을 대표하는 표본을 뽑아 리더보드의 `eval.py`처럼 버전을 고정한 채점기로 영어와 아랍어 지시문을 각각 평가한 뒤 선택하세요.

## 시작하기 {#section-12}

Nemotron 3.5 Transcribe는 Hugging Face에서 가중치가 공개된 모델입니다. 직접 녹음한 음성으로 아랍어 지시문을 시험하거나 특정 방언에 맞춰 모델을 조정하려면 다음 자료를 참고하세요.

- [NVIDIA Nemotron 3.5 Transcribe 모델 카드](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Transcribe-30B-A4B)에서 가중치를 다운로드하세요. 이 모델 카드에는 실험에 사용한 반복 생성 방지 규칙도 설명되어 있습니다.

- 모델 구조와 평가에 대한 자세한 내용은 [Nemotron 3.5 Transcribe 기술 보고서](https://research.nvidia.com/labs/nemotron/files/NVIDIA-Nemotron-3.5-Transcribe-Technical-Report.pdf)에서 확인하세요.

- 번역과 화자별 전사를 비롯한 다른 지시 방식은 [NVIDIA Nemotron 3.5 Transcribe and Granary v2 출시 글](https://huggingface.co/blog/nvidia/nemotron-transcribe-granary)에서 확인하세요.

- 리더보드의 [`eval.py`](https://github.com/Natural-Language-Processing-Elm/open_universal_arabic_asr_leaderboard/blob/main/eval.py)로 직접 실행한 결과를 채점하고 [Open Universal Arabic ASR Leaderboard](https://huggingface.co/spaces/elmresearchcenter/open_universal_arabic_asr_leaderboard)에서 모델별 결과를 비교하세요.

- [Fine-Tuning NVIDIA Nemotron for Saudi Arabic Dialects](https://developer.nvidia.com/blog/fine-tuning-nvidia-nemotron-for-saudi-arabic-dialects-with-a-path-to-other-languages/)에서는 SADA를 활용하는 Nemotron 3.5 ASR용 NeMo 워크플로로 모델을 사우디아라비아 방언에 맞게 조정하는 방법을 소개합니다.

- 다른 방언과 분야에도 같은 방법을 적용하려면 [How to Fine-Tune Nemotron 3.5 ASR for Your Language, Domain, or Accent](https://huggingface.co/blog/nvidia/fine-tuning-nemotron-35-asr)를 참고하세요.
