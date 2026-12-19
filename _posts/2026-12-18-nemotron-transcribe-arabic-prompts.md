---
layout: post
title: "NVIDIA Nemotron 3.5 Transcribe을 사용한 Arabic ASR: 프롬프트 언어가 중요한 이유"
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

# NVIDIA Nemotron 3.5 Transcribe을 사용한 Arabic ASR: 프롬프트 언어가 중요한 이유

프롬프트에 이미 “Arabic script only를 사용하세요”라고 되어 있다면, 영어로 작성했는지 Arabic으로 작성했는지가 중요할까요?

Arabic 전사에서는 두 가지를 모두 테스트해 볼 가치가 있습니다. 6,189개 클립으로 구성된 SADA 테스트 세트에서 NVIDIA Nemotron 3.5 Transcribe의 word error rate(WER)는 Arabic instruction을 사용했을 때 19.9% 낮았습니다. 후속 실험에서는 instruction language와 wording이 모두 개선에 기여한 것으로 나타났습니다.

한 Arabic 녹음에서 English prompt는 Tamil script로 텍스트를 생성했습니다. Arabic prompt는 normalization 후 reference와 일치하는 transcript를 생성했습니다.

6개 Open Universal Arabic ASR Leaderboard 테스트 세트 전체를 대상으로 한 별도의 비교에서도 Arabic instruction을 사용했을 때 error rate가 더 낮았습니다. 다만 English와 Arabic 실행에는 서로 다른 hardware가 사용되었습니다.

## Arabic ASR에서 instruction language가 중요한 이유는 무엇일까요? {#section-1}

[Nemotron 3.5 Transcribe](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Transcribe-30B-A4B)는 instruction-following speech model입니다. [technical report](https://research.nvidia.com/labs/nemotron/files/NVIDIA-Nemotron-3.5-Transcribe-Technical-Report.pdf)에 설명된 것처럼, 이 모델은 audio를 embeddings로 변환하는 speech encoder와 이러한 embeddings 및 사용자의 text instruction으로부터 transcript를 생성하는 language model을 결합합니다. Instruction은 축어적 텍스트, 정제된 문어체, 번역, speaker labels 또는 기타 output styles를 요청할 수 있습니다. 따라서 instruction은 transcription configuration의 일부입니다.

Arabic은 이러한 관계를 쉽게 관찰할 수 있게 합니다. Speech는 Modern Standard Arabic(MSA)과 regional dialects에 따라 달라지며, reference transcript 역시 spelling, disfluencies, numbers, code-switching에 관한 선택을 반영합니다. 잘못된 writing system은 즉시 눈에 띄지만, 더 미묘한 차이를 확인하려면 고정된 scorer가 필요합니다. [Open Universal Arabic ASR Leaderboard](https://huggingface.co/spaces/elmresearchcenter/open_universal_arabic_asr_leaderboard)는 SADA, Common Voice 18.0, MASC clean 및 noisy, MGB-2, Casablanca에서 가져온 6개 테스트 세트를 제공합니다. 이 평가에 사용된 manifests에는 46,757개 클립, 약 60시간 분량의 audio가 포함되어 있습니다.

## 동일한 audio에서 Arabic instruction은 얼마나 도움이 될까요? {#section-2}

matched comparison에서는 SADA 테스트 세트의 6,189개 클립 전체를 두 가지 instruction으로 평가했습니다. Audio, model weights, decoding settings, scorer는 고정하고 instruction만 변경했습니다. 전체 inference 및 scoring 세부 사항은 Measurement and reproducibility notes에 나와 있습니다.

English instruction

Audio transcription. Language: as spoken. Wording: verbatim, including fillers and repetitions. Formatting: punctuation and capitalization. Output: transcript only. Use Arabic script only.

Arabic instruction

فرّغ هذا التسجيل الصوتي كما نُطق حرفياً، باللهجة العربية المنطوقة (فصحى أو عامية)، بالحروف العربية. لا تترجم ولا تصحح الكلام. أخرج النص فقط.

Arabic instruction은 spoken Arabic variety로 축어적 transcript를 생성하고, Arabic letters를 사용하며, translation이나 correction을 하지 않도록 요청합니다. 대응되는 결과는 다음과 같습니다.

| Prompt | WER | CER | 주로 Arabic이 아닌 output |
| --- | --- | --- | --- |
| English | 56.55% | 38.00% | 6,189개 중 2,317개 |
| Arabic | 45.27% | 24.85% | 6,189개 중 422개 |

WER 개선 폭은 11.28 percentage points였습니다.

초기 비교에서 주로 Arabic이 아닌 output은 2,317개 클립에서 422개 클립으로 감소했습니다. 이 집계에서 letters가 포함된 nonempty output은 letters의 절반 미만이 Arabic script를 사용할 때 주로 Arabic이 아닌 것으로 분류했습니다. 각 클립의 두 prediction을 짝지으면 WER gain이 어디에서 발생했는지 확인할 수 있습니다(Figure 1).

[![Of the 11.28-point WER decrease, 9.24 points came from clips that switched to Arabic script, 1.82 from clips with Arabic script under both prompts, and 0.22 from other transitions.](https://cdn-uploads.huggingface.co/production/uploads/69d3b8f1ff3dcb003329920a/bi3vrKCfIqpDyhHeJgnVR.png)](https://cdn-uploads.huggingface.co/production/uploads/69d3b8f1ff3dcb003329920a/bi3vrKCfIqpDyhHeJgnVR.png)

Figure 1. 11.28-point WER 감소에 대한 기여. 1,900개 클립에서는 English prompt가 주로 Arabic이 아닌 텍스트를 생성하고 Arabic prompt가 Arabic script를 생성했으며, 이 클립들이 9.24 points에 기여했습니다. 두 prompt 모두에서 Arabic-script output이 나온 3,835개 클립은 1.82 points에 기여했습니다. 나머지 454개 클립은 순 0.22 points 정도에 기여했습니다. Arabic script로 전환된 클립이 gain의 대부분을 차지하며, 두 prompt 모두에서 Arabic-script output이 나온 클립 전반에서도 accuracy가 개선되었습니다.

첫 번째 클립은 이러한 전환 중 하나입니다. 저장된 prediction은 다음과 같습니다.

Reference: هذا معناه انك انسان ضعيف وخواف

English-prompt output: அதன் எனக் தான் தவிர் குவாஸ்.

Arabic-prompt output: هذا معناه إنك إنسان ضعيف وخواف.

English instruction은 Arabic script를 명시적으로 요청했지만, 일부 클립의 output은 Tamil, Devanagari, Latin, Cyrillic 또는 기타 writing systems를 사용했습니다. 또한 두 instruction은 wording도 다르므로, 이 비교만으로는 instruction language의 효과와 content의 효과를 분리할 수 없습니다.

## instruction language와 wording 중 무엇이 영향을 미칠까요? {#section-3}

이러한 요인을 구분하기 위해 다음 테스트에서는 English instruction을 Arabic으로, Arabic instruction을 English로 번역했습니다. 이를 통해 동일한 SADA 클립에서 two-by-two 비교를 구성했습니다. 각 행은 요청된 content를 대략적으로 고정하고, 열은 instruction language를 변경합니다. 번역은 의도된 instruction을 가능한 한 충실하게 유지했지만, 어떤 번역도 모든 뉘앙스를 보존할 수는 없습니다.

| Instruction content | English WER / CER | Arabic WER / CER |
| --- | --- | --- |
| Original English prompt content | 56.55% / 38.00% | 46.08% / 25.33% |
| Original Arabic prompt content | 51.17% / 33.10% | 45.27% / 24.85% |

Original English instruction content를 사용했을 때 prompt language를 Arabic으로 바꾸면 WER가 10.47 points 낮아졌습니다. 다른 instruction content에서는 English에서 Arabic으로 바꾸면 WER가 5.90 points 낮아졌습니다. 두 효과의 4.57-point 차이(95% source-recording resampling interval: 3.38~5.62 points)는 interaction입니다. 즉, prompt language의 효과는 wording에 따라 달라졌습니다.

한 language 안에서도 wording은 중요했습니다. English에서는 두 번째 instruction의 content가 WER를 5.38 points 낮췄습니다. Arabic에서는 content 차이가 0.81 points였습니다. Arabic instruction의 보편적인 benefit을 나타내는 단일 수치는 없습니다. 이 결과는 이러한 prompt와 이 테스트 세트에 적용됩니다.

## prompt effect는 모델의 어디에서 나타날까요? {#section-4}

model architecture는 effect의 위치를 파악하는 데 도움이 됩니다. Audio는 Parallel Expert Encoder를 통과합니다. ASR branch는 acoustic features를 처리하고, frozen diarization branch는 speaker activity를 제공합니다. Projection은 결합된 frames를 language model의 embedding space로 매핑합니다. 이렇게 projection된 frames는 user turn의 audio placeholder를 대체합니다. 그런 다음 Nemotron 3.5 Lightning language model은 하나의 sequence에서 text instruction과 audio embeddings를 함께 읽고 token 단위로 transcript를 예측합니다.

[![The encoder produced identical audio embeddings for eight clips under both prompts. In a separate test, the first script-bearing token was Arabic on 62% of clips with the English prompt and 93% with the Arabic prompt.](https://cdn-uploads.huggingface.co/production/uploads/69d3b8f1ff3dcb003329920a/rWUFflQeIjUkVJOa7gCOM.png)](https://cdn-uploads.huggingface.co/production/uploads/69d3b8f1ff3dcb003329920a/rWUFflQeIjUkVJOa7gCOM.png)

Figure 2. technical report에 설명된 model architecture의 단순화된 실험 관점. 조사한 8개 클립에서 language model에 입력된 encoder output과 audio embeddings는 두 prompt에서 동일했습니다. 막대는 별도의 6,189개 클립 probe에서 script information을 담은 첫 번째 선택 token의 script class를 보여줍니다. 앞선 script-neutral tokens는 건너뛰었으며, 부분적인 UTF-8 prefixes를 분류하기 위해 tokenizer bytes를 사용했습니다.

이 8개 클립에서 encoder output은 English와 Arabic prompt에서 bitwise identical했으며, language model input의 audio positions에 삽입된 embeddings도 동일했습니다. Prompt는 주변 text도 변경했으며 audio embeddings의 token positions를 이동시켰을 수 있습니다. Language model이 각 sequence를 처리한 뒤에는 audio positions의 hidden states가 달라졌습니다. 이는 해당 클립에서 관찰된 divergence가 audio encoding 이후에 발생했음을 보여주지만, 특정 instruction feature나 internal circuit을 분리해 보여주지는 않습니다.

별도의 probe에서는 앞선 script-neutral tokens를 건너뛰고 tokenizer bytes를 사용해 부분적인 UTF-8 prefixes를 분류하면서, script information을 담은 첫 번째 선택 token을 조사했습니다. English prompt에서는 해당 token이 3,825개 SADA 클립에서 Arabic, 590개에서 Tamil로 분류되었습니다. Arabic prompt에서는 5,767개 클립에서 Arabic이 먼저였고, 178개에서는 Tamil이었습니다. 이러한 수치는 완성된 transcript의 scripts와 밀접하게 일치합니다. English prompt가 주로 Arabic이 아닌 transcript를 생성한 클립에서는 Arabic candidates가 반환된 top 20 tokens에 포함되지 않는 경우가 많았습니다. 해당 목록 내 Arabic candidates가 차지한 probability mass는 평균 3%였습니다. 이 probe는 script 차이가 첫 script-bearing generation step에서 이미 나타나는 경우가 많았음을 보여줍니다. 반환된 top 20은 해당 목록 밖의 Arabic tokens에 할당된 probability를 측정하지 않습니다.

이러한 관찰을 종합하면 instruction은 language model이 encoded audio를 rendering하는 방식에 영향을 미치며, 차이는 첫 script-bearing token부터 나타나는 것으로 보입니다. 그러나 model이 spoken language를 내부적으로 어떻게 표현하는지는 확립하지 않습니다.

## English prompt에서 Arabic을 명시하면 도움이 될까요? {#section-5}

English에서 Arabic을 명시적으로 언급하면 비슷한 gain을 얻을 수 있을까요? Model과 inference settings를 변경하지 않고 6,189개 SADA 클립 전체에서 두 가지 English alternatives를 테스트했습니다. 하나는 간단히 “Transcribe this Arabic audio.”라고 요청하는 방식이었습니다. 다른 하나는 original prompt를 유지하되 “Language: as spoken”을 “Language: Arabic”으로 바꾼 방식이었습니다.

| Prompt | WER | CER | Tamil-script outputs |
| --- | --- | --- | --- |
| Original English | 56.55% | 38.00% | 585 |
| “Transcribe this Arabic audio.” | 54.24% | 35.22% | 336 |
| Original English with “Language: Arabic” | 57.51% | 37.89% | 507 |
| Arabic instruction | 45.27% | 24.85% | 172 |

짧은 English request는 original English instruction 대비 WER를 2.31 points 낮췄고, Arabic instruction은 여기서 추가로 8.97 points 낮췄습니다. Language field만 “Arabic”으로 변경하는 것은 WER를 개선하지 못했습니다.

## script choice에 영향을 미치는 다른 요인은 무엇일까요? {#section-6}

추가 probe에서는 language identification, decoding constraints, message placement가 script choice에 미치는 영향을 테스트했습니다.

### Language identification에서도 유사한 Tamil association이 나타났습니다

spoken language를 명시하라는 English request에서 model은 714개 SADA 클립에 대해 “Tamil”이라고 답했습니다. 여기에는 original English transcription prompt가 Tamil script로 rendering한 585개 클립 중 428개가 포함됩니다. Identification prompt도 English였으므로, 이 결과 역시 동일한 prompt sensitivity를 공유할 수 있습니다. 이는 여러 task에서 Tamil association이 반복됨을 보여주지만, audio가 Tamil로 인식되었다는 것을 독립적으로 입증하지는 않습니다.

### Arabic-only decoding constraint 테스트

decoding constraint는 non-Arabic letters를 포함한 tokens를 차단하면서 digits, punctuation, whitespace는 허용했습니다. 이를 original English prompt에 적용하자 WER가 56.55%에서 75.85%로 증가했습니다. 1,267개 클립에서는 output에 letters가 전혀 없었으며, 많은 response가 허용된 symbols를 사용하거나 length limit까지 생성되었습니다. 이 실험에서는 사용 가능한 script를 제한해도 transcription accuracy가 개선되지 않았습니다.

### Message placement와 dialect hints의 변화는 더 작았습니다

Arabic instruction을 user message에서 system message로 옮기자 Tamil-script outputs는 172개에서 32개로 감소했지만, WER는 45.27%에서 47.93%로 증가했습니다. 다른 wrong-script responses도 증가했으며, generation-limit hits도 21개에서 57개로 늘었습니다. 모든 SADA 클립에 Saudi dialect를 지정하면 WER가 0.23 points 증가했고, 각 클립의 annotated dialect를 사용하면 0.04 points 낮아졌습니다. 각 Casablanca 클립의 country label을 dialect hint로 사용하면 해당 세트의 WER가 0.60 points 낮아졌습니다. 이러한 control들은 Arabic user instruction에서 얻은 더 큰 gain을 재현하지 못했습니다.

## 6개 Arabic 테스트 세트 전체에서 gain이 유지될까요? {#section-7}

matched experiment에서는 shared inference setup 아래 한 dataset에서 instruction 변경의 effect를 측정했습니다. 그런 다음 6개 테스트 세트 전체에서 Arabic instruction을 실행했습니다. 비교를 위해 이전 English-prompt predictions를 동일한 pinned scorer로 다시 scoring했습니다. 이 6개 세트 비교에서는 English와 Arabic에 서로 다른 inference runs와 hardware가 사용되었으므로, 두 번째 fully matched prompt experiment라기보다는 pattern에 대한 더 광범위한 evidence입니다.

| Test set | Clips | Earlier English WER / CER | Arabic WER / CER |
| --- | --- | --- | --- |
| SADA | 6,189 | 56.41% / 37.85% | 45.27% / 24.85% |
| Common Voice 18 | 10,471 | 12.39% / 4.58% | 11.75% / 4.05% |
| MASC clean | 8,612 | 23.55% / 8.93% | 19.47% / 5.15% |
| MASC noisy | 9,394 | 37.26% / 16.07% | 32.14% / 11.17% |
| MGB-2 | 5,365 | 14.50% / 6.25% | 13.38% / 5.43% |
| Casablanca | 6,726 | 71.92% / 40.85% | 63.32% / 29.27% |
| Unweighted six-set mean | 46,757 | 36.01% / 19.09% | 30.89% / 13.32% |

모든 세트에서 두 metric이 모두 감소했습니다. Mean WER는 5.12 points, CER는 5.77 points 낮아졌습니다. 이 mean은 6개 corpus-level scores의 unweighted average이며, 모든 clips를 pooled한 하나의 score가 아닙니다. 여기의 56.41% English SADA 결과는 이전 run에서 나온 것이고, 위의 56.55% 결과는 matched rerun에서 나온 것입니다.

Open Universal Arabic ASR Leaderboard에는 2026년 11월 25일부터 Nemotron 3.5 Transcribe가 등재되어 있습니다. 2026년 12월 9일 기준으로 [public entry](https://huggingface.co/spaces/elmresearchcenter/open_universal_arabic_asr_leaderboard/blob/main/app.py)에는 mean WER 37.55%와 mean CER 20.80%가 보고되어 있습니다. 이 post에서 보고한 WER 30.89%와 CER 13.32%는 별도의 Arabic-instruction evaluation에서 나온 결과입니다. Nemotron 3.5 Transcribe는 범용 multilingual transcription model이며, Arabic 전용으로 구축된 models는 해당 leaderboard에서 더 낮은 averages를 보고합니다. Prompt testing 후에도 target dialect나 domain에서 accuracy gap이 남는다면 fine-tuning을 고려해 보세요. 이 post의 마지막에 있는 resources에는 Saudi-dialect fine-tuning walkthrough가 포함되어 있습니다.

## Benchmark coverage와 regional performance {#section-8}

6개 테스트 세트는 Common Voice 18의 read sentences와 MASC의 YouTube recordings부터 MGB-2의 broadcast speech, SADA의 Saudi television programs, Casablanca의 TV series까지 다양한 유형의 Arabic speech를 포함합니다.

SADA는 speaker-dialect labels를 제공하며, Casablanca는 North Africa, Egypt, the Levant, Arabian Peninsula에 걸친 8개 country groups를 다룹니다.

Aggregate scores는 regional speech varieties 간 transcription accuracy의 차이를 가릴 수 있습니다. 예를 들어 Arabic instruction을 사용했을 때 Casablanca의 전체 WER는 63.32%였지만, Egypt로 label된 825개 클립에서는 43.97%였습니다.

### SADA: speaker-dialect label별 결과

| Speaker-dialect label | Clips | English WER | Arabic WER |
| --- | --- | --- | --- |
| Najdi | 1,703 | 52.44% | 40.56% |
| Khaliji | 1,150 | 67.00% | 53.11% |
| Hijazi | 809 | 56.66% | 42.04% |

### Casablanca: country label별 결과

6개 세트 비교와 마찬가지로 Casablanca는 서로 다른 hardware에서 실행한 이전 English run과 별도의 Arabic run을 사용합니다.

| Country label | Clips | Earlier English WER | Arabic WER |
| --- | --- | --- | --- |
| Algeria | 843 | 103.71% | 86.10% |
| Egypt | 825 | 49.55% | 43.97% |
| Jordan | 848 | 43.69% | 37.06% |
| Mauritania | 948 | 95.69% | 85.61% |
| Morocco | 1,045 | 94.76% | 87.26% |
| Palestine | 667 | 54.16% | 48.11% |
| UAE | 813 | 62.37% | 52.03% |
| Yemen | 737 | 64.97% | 58.70% |

그룹 간 차이는 dialect뿐 아니라 speech content와 recording conditions도 반영할 수 있습니다. Insertions로 인해 error count가 reference word count를 초과하면 WER는 100%를 넘을 수 있습니다.

이러한 결과에는 한계가 있습니다. 평가는 6개의 published benchmark test sets를 사용하며, matched comparison에 사용된 세트인 SADA는 Najdi, Khaliji, Hijazi speech에 편중되어 있습니다. Casablanca는 Arabic instruction을 사용한 6개 테스트 세트 중 WER가 가장 높았으며 63.32%였습니다. 테스트한 instructions는 developers가 작성할 수 있는 instructions 중 작은 일부에 불과합니다.

## scores는 어떻게 계산할까요? {#section-9}

모든 conditions는 leaderboard의 [수정되지 않은 `eval.py`(commit `070341f8`)](https://github.com/Natural-Language-Processing-Elm/open_universal_arabic_asr_leaderboard/blob/070341f8f49fddd723a3f4c40340a543b86eeb26/eval.py)로 scoring합니다. 비교 전에 scorer는 references와 predictions에 동일한 normalization을 적용합니다. 즉, 지정된 punctuation과 Arabic diacritics 제거, 선택된 hamza 및 alef forms normalization, Eastern Arabic digits의 Western digits 변환, standalone و를 다음 word와 결합하는 작업을 수행합니다. 예를 들어 إلى와 الى는 동일하게 처리됩니다. Latin letters는 code-switched text를 포함해 비교에 그대로 남습니다. 각 test set에서 WER는 모든 clips의 total word errors를 전체 reference words 수로 나눈 값입니다.

## Measurement 및 reproducibility notes {#section-10}

matched comparison은 [BF16 checkpoint revision `9d8cd6b7`](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Transcribe-30B-A4B/tree/9d8cd6b79bfdd427b6558a5fdbf76fcaf8c75341), vLLM 0.32.0, [commit `2ed70ab`의 NeMo Speech plugin](https://github.com/NVIDIA-NeMo/Speech/commit/2ed70aba1104df1940af0d6a0b811d3e255f3053), 16 kHz audio, temperature 0, reasoning disabled 설정으로 NVIDIA DGX Station GB300 한 대에서 실행했습니다. 두 instruction은 모두 audio 전에 user message에 포함했습니다. Requests는 block 단위로 번갈아 실행했으며, 6,189개 클립 모두 두 instruction에서 failed 또는 missing requests 없이 완료되었습니다.

Scores는 [`070341f8`](https://github.com/Natural-Language-Processing-Elm/open_universal_arabic_asr_leaderboard/blob/070341f8f49fddd723a3f4c40340a543b86eeb26/eval.py) commit의 수정되지 않은 leaderboard scorer를 사용합니다. 이 scorer는 corpus-level WER와 CER를 계산하기 전에 reference와 prediction text를 normalization합니다. 모든 condition에서 decoded outputs는 scoring 전에 model card의 generation-loop guardrail을 통과했습니다. 이 guardrail은 긴 exact repeated sequences를 축약합니다.

두 prompt의 predictions를 paired 상태로 유지하면서 source recordings를 resampling한 결과, WER improvement에 대한 95% bootstrap interval은 9.94~12.65 percentage points였습니다. 이는 recording sample에서 발생하는 uncertainty를 추정하며, inference를 다시 실행할 때의 variation을 측정하지는 않습니다.

## 실험이 확립한 내용 {#section-11}

Prompt experiments 전반에서 original instruction을 Arabic으로 번역하면 prompt gain의 대부분을 얻을 수 있었습니다(SADA에서 11.28 WER points 중 10.47). 단순히 English로 Arabic을 언급하는 것만으로는 그렇지 않았습니다. 조사한 8개 클립에서는 두 instruction에서 audio encoder가 동일한 representations를 제공했지만 language model의 hidden states는 달랐습니다. 별도의 테스트에서는 prompt의 effect가 첫 script-bearing token에서부터 나타나는 것을 확인했습니다. 차이는 language model 내부에서 발생하는 것으로 보이지만, 이러한 테스트만으로 그 이유를 완전히 설명할 수는 없습니다.

Arabic instruction에서 얻은 gain은 training이 context-biasing keywords를 제외하면 English instruction prompts를 사용했기 때문에 예상 밖의 결과였습니다.

더 광범위한 6개 세트 비교에서도 각 세트에서 동일한 방향의 improvement가 나타났지만, 실행과 hardware는 서로 달랐습니다. Instruction-following speech models에서는 instruction이 decoder 및 scorer와 함께 evaluation protocol의 일부가 되어야 합니다. 여기서 평가한 Arabic speech에서는 English와 함께 target-language instructions를 테스트한 결과 model weights를 변경하지 않고도 상당한 accuracy gains가 나타났습니다. 이러한 benefit의 크기는 각 deployment에서 사용되는 prompts와 speech를 대상으로 측정해야 합니다.

실제로 Arabic audio에 Nemotron 3.5 Transcribe를 사용할 때는 위의 Arabic instruction부터 시작하고, audio 전에 user message에 배치하세요. English instruction 안에서 Arabic을 언급하거나 decoding 시점에 non-Arabic tokens를 차단하는 방식에 의존하지 마세요. 이 테스트에서는 어느 쪽도 gain을 회복하지 못했습니다. 그런 다음 leaderboard의 `eval.py`와 같은 고정 scorer를 사용해 자신의 audio를 대표하는 sample에서 English와 Arabic instructions를 scoring한 후 하나를 선택하세요.

## 시작하기 {#section-12}

Nemotron 3.5 Transcribe는 Hugging Face에서 open-weight model로 제공됩니다. 자신의 audio에서 Arabic instruction을 테스트하고 특정 dialect에 대해 더 진행하려면 다음 resources부터 시작하세요.

- [NVIDIA Nemotron 3.5 Transcribe model card](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Transcribe-30B-A4B)에서 weights를 다운로드하세요. 이 문서에는 이 실험에서 사용한 generation-loop guardrail도 설명되어 있습니다.

- [Nemotron 3.5 Transcribe technical report](https://research.nvidia.com/labs/nemotron/files/NVIDIA-Nemotron-3.5-Transcribe-Technical-Report.pdf)에서 architecture와 evaluation 세부 사항을 확인하세요.

- [NVIDIA Nemotron 3.5 Transcribe and Granary v2 launch blog](https://huggingface.co/blog/nvidia/nemotron-transcribe-granary)에서 translation과 speaker-attributed transcription을 포함한 model의 다른 instruction modes를 확인하세요.

- leaderboard의 [`eval.py`](https://github.com/Natural-Language-Processing-Elm/open_universal_arabic_asr_leaderboard/blob/main/eval.py)로 자신의 runs를 scoring하고 [Open Universal Arabic ASR Leaderboard](https://huggingface.co/spaces/elmresearchcenter/open_universal_arabic_asr_leaderboard)에서 models를 비교하세요.

- SADA를 사용하는 Nemotron 3.5 ASR용 NeMo workflow인 [Fine-Tuning NVIDIA Nemotron for Saudi Arabic Dialects](https://developer.nvidia.com/blog/fine-tuning-nvidia-nemotron-for-saudi-arabic-dialects-with-a-path-to-other-languages/)로 model을 Saudi dialects에 맞게 조정하세요.

- [How to Fine-Tune Nemotron 3.5 ASR for Your Language, Domain, or Accent](https://huggingface.co/blog/nvidia/fine-tuning-nemotron-35-asr)를 사용해 동일한 접근 방식을 다른 dialects와 domains에도 적용하세요.
