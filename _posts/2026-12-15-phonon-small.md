---
layout: post
title: "Phonon이 더 작아졌습니다: 12MB에서 22MB에 이르는 Text-to-Speech 모델 3종 오픈 소스 공개"
author: dailybot
categories: [Translation, HuggingFace]
thumbnail: /blog/assets/phonon-small/thumbnail.png
image: assets/images/blog/posts/2026-12-15-phonon-small/thumbnail.png
authors:
  - user: olesiagradium
slug: "phonon-small"
source_url: "https://huggingface.co/blog/phonon-small"
source_published_date: "2026-12-15"
source_published_at: "2026-12-15T00:00:00+00:00"
locale: "ko"
translation_status: "draft"
translator: "openai"
description: "서버와 네트워크 없이 실행되는 오픈 소스 TTS Phonon의 소형 모델 3종(4.5M·6.8M·13M)을 공개합니다. 코덱까지 포함해 11.5MB부터 시작하며, 13M 모델은 기존 31M보다 단어 오류율이 낮고 더 자연스럽게 들립니다."
deduplicate_title: true
---

* TOC
{:toc}
<!--toc-->
_이 글은 Hugging Face 블로그의 [Phonon gets smaller: open-sourcing three Text-to-Speech models from 12 MB to 22 MB](https://huggingface.co/blog/phonon-small)를 한국어로 번역한 글입니다._

<!-- Source: https://huggingface.co/blog/phonon-small -->

---

<!--
Review instructions:
- Verify the Korean translation against the source post.
- Preserve technical meaning, code blocks, links, headings, model names, API names, and product names.
-->

# Phonon이 더 작아졌습니다: 12MB에서 22MB에 이르는 Text-to-Speech 모델 3종 오픈 소스 공개

<iframe src="https://gradium-phonon-blog-figures.static.hf.space/small-elo-size.html" width="100%" height="480" frameborder="0" scrolling="no" title="Naturalness Elo against model size"></iframe>

10월 20일, 서버와 네트워크 없이 실행되는 오픈 소스 text-to-speech인 Gradium Phonon을 출시했습니다. 많은 분들이 [31M 파라미터](https://huggingface.co/gradium/phonon-31m-en)도 마이크로컨트롤러, 웨어러블, 장난감, 자동차, 브라우저 및 구형 휴대폰에는 여전히 너무 크다고 말씀해 주셨습니다. 오늘은 훨씬 더 작은 영어 모델 3종을 오픈 소스로 공개합니다. 다운로드 크기는 11.5MB까지 줄어들어 5배 이상 작아졌습니다.

- [**Phonon 4.5M**](https://huggingface.co/gradium/phonon-4.5m-en-9voices): 가중치에 내장된 9개의 기본 음성 제공.
- [**Phonon 6.8M**](https://huggingface.co/gradium/phonon-6.8m-en): 원하는 맞춤형 복제 및 생성 음성 사용 가능.
- [**Phonon 13M**](https://huggingface.co/gradium/phonon-13m-en): 원하는 맞춤형 복제 및 생성 음성 사용 가능.

[Gradium Studio](https://studio.gradium.ai/)에서 텍스트 설명으로 맞춤형 음성을 설계하거나 짧은 녹음으로 음성을 복제한 다음, Phonon용으로 다운로드할 수 있습니다. **이 정도로 작은 다른 모델 중 이만큼 유연하게 원하는 음성을 선택할 수 있는 모델은 없습니다**(저희가 아는 한).

더 작고, 더 뛰어납니다. [어려운 문장](https://huggingface.co/datasets/gradium/tts-hard-sentences-202610)(숫자, 날짜, 통화, 이름)에서 Phonon 13M은 10월에 출시된 Phonon 31M보다 오류가 적으며(단어 오류율 1.83% 대 2.08%), 더 자연스럽게 들립니다. 또한 blind listening test에서 청취자들은 152회의 일대일 비교 중 89회에서 31M 모델보다 Phonon 13M을 선호했습니다(Elo 1563 대 1512).

**훨씬 더 작은 codec.** 각 모델은 주 네트워크로 음성을 생성한 다음, codec decoder가 그 출력을 여러분이 듣는 오디오로 변환합니다. 모델명에는 주 네트워크만 포함됩니다. codec도 10월 출시 당시의 10.3M 파라미터에서 오늘날 2.7M으로 줄어들어 거의 4배 작아졌으며, 세 모델 모두 이 크기의 decoder를 사용합니다(Phonon 6.8M과 13M은 [이 decoder](https://huggingface.co/gradium/phonon-mimi-77f27d6a)를 공유합니다). 이것이 다운로드 크기가 매우 작은 주요 이유입니다. codec을 포함한 전체 Phonon 4.5M은 7.2M 파라미터입니다.

모든 모델은 open-weight이며 [Hugging Face Hub](https://huggingface.co/collections/gradium/phonon)에서 사용할 수 있습니다.

<video controls playsinline preload="metadata" width="100%" src="https://huggingface.co/datasets/gradium/phonon-blog-assets/resolve/main/phonon-small/phonon-small-hero.mp4"></video>

| 모델 | 언어 | 음성 | codec 포함 모델 크기(MB) |
| --- | --- | --- | --- |
| [Phonon 4.5M 9 voices](https://huggingface.co/gradium/phonon-4.5m-en-9voices) | 영어 | 기본 음성 9개 | 11.5 (q8), 21.9 (full precision) |
| [Phonon 6.8M](https://huggingface.co/gradium/phonon-6.8m-en) | 영어 | 기본 음성 또는 Gradium Studio에서 설계하거나 복제한 모든 음성(Phonon용 다운로드) | 14.6 (q8), 26.2 (full precision) |
| [Phonon 13M](https://huggingface.co/gradium/phonon-13m-en) | 영어 | Phonon 6.8M과 동일 | 22.1 (q8), 39.3 (full precision) |

<iframe
  src="https://andito-phonon-webgpu.static.hf.space/?embed=1"
  title="Try Phonon text to speech"
  width="100%" height="390"
  style="border:0" loading="lazy" allow="autoplay">
</iframe>

## 소형 모델 비교 {#section-1}

**자연스러움**

<iframe src="https://gradium-phonon-blog-figures.static.hf.space/small-elo.html" width="100%" height="440" frameborder="0" scrolling="no" title="Elo from the blind listening test, with 95% intervals"></iframe>

*방법: 2026년 12월에 진행한 blind pairwise listening test로, 모든 모델이 서로 한 번씩 비교되었습니다. 비교 대상은 신규 모델 3종, Phonon 31M(출시됨), [Kokoro](https://huggingface.co/hexgrad/Kokoro-82M)(82M), [Magpie](https://huggingface.co/nvidia/magpie_tts_multilingual_357m)(357M)입니다. 총 2,851표로, 각 쌍당 60~160표, 영어 문장 20개를 사용했습니다. Phonon 모델은 9개 음성으로, Kokoro와 Magpie는 성별을 맞춘 자체 음성으로 평가했습니다. Elo: Bradley-Terry 적합, 1500 = 평균.*

**정확도**

<iframe src="https://gradium-phonon-blog-figures.static.hf.space/small-accuracy.html" width="100%" height="400" frameborder="0" scrolling="no" title="LLM-judged word error rate, hard sentences and Seed-TTS"></iframe>

*LLM이 평가한 단어 오류율이며, 낮을수록 좋습니다. 어려운 문장: Hugging Face에 [gradium/tts-hard-sentences-202610](https://huggingface.co/datasets/gradium/tts-hard-sentences-202610)으로 공개된 숫자, 날짜, 통화, 약어 및 이름 문장입니다. [Seed-TTS](https://github.com/BytedanceSpeech/seed-tts-eval): 영어 테스트 세트입니다. 각 모델은 기본 음성으로 읽습니다. 2026년 12월 측정.*

## 오디오 샘플 {#section-2}

<table>
  <tr><th>Phonon</th><th>Kokoro</th></tr>
  <tr><td colspan="2"><strong>Phonon 4.5M 9 voices vs Kokoro</strong>: "Could you tell me where the nearest pharmacy is, please?" (voice Russell)</td></tr>
  <tr><td><audio controls style="width:100%" preload="none" src="https://huggingface.co/datasets/gradium/phonon-blog-assets/resolve/main/phonon-small/phonon-4.5m-vs-kokoro-final_phonon.mp3"></audio></td><td><audio controls style="width:100%" preload="none" src="https://huggingface.co/datasets/gradium/phonon-blog-assets/resolve/main/phonon-small/phonon-4.5m-vs-kokoro-final_kokoro.mp3"></audio></td></tr>
  <tr><td colspan="2"><strong>Phonon 6.8M vs Kokoro</strong>: "You're right to be annoyed, that's the third window we've missed. No vague estimate this time." (voice Toby)</td></tr>
  <tr><td><audio controls style="width:100%" preload="none" src="https://huggingface.co/datasets/gradium/phonon-blog-assets/resolve/main/phonon-small/phonon-6.8m-vs-kokoro-final_phonon.mp3"></audio></td><td><audio controls style="width:100%" preload="none" src="https://huggingface.co/datasets/gradium/phonon-blog-assets/resolve/main/phonon-small/phonon-6.8m-vs-kokoro-final_kokoro.mp3"></audio></td></tr>
  <tr><td colspan="2"><strong>Phonon 13M vs Kokoro</strong>: "I'm sorry, the claim was denied. Let me take a look at it myself before you do anything." (voice Reuben)</td></tr>
  <tr><td><audio controls style="width:100%" preload="none" src="https://huggingface.co/datasets/gradium/phonon-blog-assets/resolve/main/phonon-small/phonon-13m-vs-kokoro-final_phonon.mp3"></audio></td><td><audio controls style="width:100%" preload="none" src="https://huggingface.co/datasets/gradium/phonon-blog-assets/resolve/main/phonon-small/phonon-13m-vs-kokoro-final_kokoro.mp3"></audio></td></tr>
</table>

**Phonon 4.5M 9 voices의 기본 음성 9개**: 음성마다 하나의 샘플을 제공하며, 각 샘플은 blind listening test에서 가장 뚜렷한 우위를 보인 문장입니다.

| 음성 | 텍스트 | 듣기 |
| --- | --- | --- |
| Harper | "조심하세요. 바닥이 아직 젖어 있어요!" | <audio controls preload="none" src="https://huggingface.co/datasets/gradium/phonon-blog-assets/resolve/main/phonon-small/phonon-4.5m-voice-harper.mp3"></audio> |
| Brooklyn | "취직했어요! 월요일부터 일을 시작하는데, 웃음이 멈추질 않아요." | <audio controls preload="none" src="https://huggingface.co/datasets/gradium/phonon-blog-assets/resolve/main/phonon-small/phonon-4.5m-voice-brooklyn.mp3"></audio> |
| Tilly | "월말이 되기 전에 구독을 취소하시겠어요?" | <audio controls preload="none" src="https://huggingface.co/datasets/gradium/phonon-blog-assets/resolve/main/phonon-small/phonon-4.5m-voice-tilly.mp3"></audio> |
| Marlowe | "숨을 한번 고르세요. 제가 바로 여기 있어요. 제가 직접 승인할 테니 오늘 가져가실 수 있어요." | <audio controls preload="none" src="https://huggingface.co/datasets/gradium/phonon-blog-assets/resolve/main/phonon-small/phonon-4.5m-voice-marlowe.mp3"></audio> |
| Freya | "그녀는 저녁 내내 창가에서 기다렸지만, 그는 끝내 집에 돌아오지 않았다." | <audio controls preload="none" src="https://huggingface.co/datasets/gradium/phonon-blog-assets/resolve/main/phonon-small/phonon-4.5m-voice-freya.mp3"></audio> |
| Sterling | "나는 그의 편지를 수년간 간직했지만, 다시 읽을 용기는 끝내 내지 못했다." | <audio controls preload="none" src="https://huggingface.co/datasets/gradium/phonon-blog-assets/resolve/main/phonon-small/phonon-4.5m-voice-sterling.mp3"></audio> |
| Reuben | "안녕하세요. 저는 가상 상담원입니다. 오늘 어떻게 도와드릴까요?" | <audio controls preload="none" src="https://huggingface.co/datasets/gradium/phonon-blog-assets/resolve/main/phonon-small/phonon-4.5m-voice-reuben.mp3"></audio> |
| Russell | "짜증 날 만해요. 놓친 창구가 벌써 세 번째예요. 이번에는 애매한 예상 시간은 말하지 않을게요." | <audio controls preload="none" src="https://huggingface.co/datasets/gradium/phonon-blog-assets/resolve/main/phonon-small/phonon-4.5m-voice-russell.mp3"></audio> |
| Toby | "네, 환불금은 오늘 아침에 지급됐어요. 사흘 정도 후면 확인하실 수 있을 거예요." | <audio controls preload="none" src="https://huggingface.co/datasets/gradium/phonon-blog-assets/resolve/main/phonon-small/phonon-4.5m-voice-toby.mp3"></audio> |

## 선택된 장치에서의 성능 {#section-3}

여기서 RTF는 모델이 실시간보다 몇 배 빠르게 오디오를 생성하는지를 나타냅니다. 높을수록 좋으며, 175x는 1초의 연산으로 175초 분량의 음성을 생성한다는 뜻입니다. TTFA(time to first audio)는 첫 소리가 재생되기까지 걸리는 시간입니다.

각 셀: 실시간 대비 속도 x / TTFA.

| 장치 | Phonon 4.5M | Phonon 6.8M | Phonon 13M |
| --- | --- | --- | --- |
| Mac M5 Pro, CPU 1 core + KleidiAI | 93.5x / 1 ms | 88.5x / 1 ms | 82.0x / 2 ms |
| Mac M5 Pro, WebGPU | 288x / 2 ms | 267x / 2 ms | 238x / 2 ms |
| iPhone 16 Pro, Core ML (ANE) | 86.2x / 4 ms | 81.5x / 4 ms | 77.3x / 6 ms |
| L4, CUDA | 127x / 4 ms | 120x / 4 ms | 114x / 4 ms |
| VENTUNO Q, NPU | 35.6x / 6 ms | 34.8x / 6 ms | 30.5x / 7 ms |
| Pi 5, CPU 1 core | 9.6x / 12 ms | 9.2x / 16 ms | 8.5x / 24 ms |

작다고 해서 품질이 낮은 것은 아닙니다. Hugging Face [Open TTS Leaderboard](https://huggingface.co/spaces/hf-audio/open_tts_leaderboard)에서 신규 모델들은 특히 voice cloning 부문에서 여전히 상위 10개 모델에 포함되면서도, 크기에 맞게 최적화되어 있습니다. 즉, 주변 모델 크기의 일부에 불과합니다.

## 소형 모델의 작동 방식 {#section-4}

Phonon은 Kyutai의 이전 [Continuous Audio Language Models](https://huggingface.co/papers/2509.06926) 연구를 기반으로 합니다. 이 연구는 [Pocket TTS](https://huggingface.co/kyutai/pocket-tts) 개발로 이어졌으며, 최신 연구 성과를 포함해 소비자용 CPU에서 실시간 고품질 음성 합성을 구현하고 소형화를 한층 더 진전시켰습니다 [[Orsini, 2026](https://kyutai.org/blog/2026-10-20-pocket-tts-small/)]. 새로운 모델 3종은 이 연구를 이어갑니다. Gradium에서는 이 연구를 정확하고 제어 가능한 온디바이스 음성 합성으로 확장해, 마이크로컨트롤러와 브라우저에도 충분히 작으면서 실제 애플리케이션에 사용할 수 있도록 하고 있습니다.

더 큰 Phonon 모델과 마찬가지로 소형 모델은 SentencePiece 토크나이저를 통해 원시 텍스트를 읽고, 80ms 프레임마다 latent vector를 생성하며, flow-matching head와 더 작은 형태의 [Mimi](https://huggingface.co/kyutai/mimi) decoder를 사용해 이를 오디오로 변환하는 causal transformer backbone을 사용합니다. 두 가지 변경으로 모델을 이렇게 작게 만들었습니다. 하나는 더 큰 Phonon teacher에서 distill한, 더 적고 폭이 좁은 backbone layer이고, 다른 하나는 10.3M 대신 2.7M 파라미터를 사용하는 새로운 codec decoder입니다. Phonon 4.5M 9 voices에서는 9개 음성이 가중치에 내장되어 있습니다.

## 시작하기 {#section-5}

### 모델 다운로드

세 모델 모두 Hugging Face에서 CC BY-NC 4.0 라이선스로 제공됩니다. 연구 및 비상업적 용도로 무료로 사용할 수 있습니다. 각 모델에는 `config.json`, `model.safetensors`, `model.q8.gguf` 및 `tokenizer.json`이 포함되어 있으며, Phonon 6.8M과 13M에는 기본 음성(`default-voice.safetensors`)도 포함되어 있습니다.

| 모델 | Repo |
| --- | --- |
| Phonon 4.5M 9 voices | [gradium/phonon-4.5m-en-9voices](https://huggingface.co/gradium/phonon-4.5m-en-9voices) |
| Phonon 6.8M | [gradium/phonon-6.8m-en](https://huggingface.co/gradium/phonon-6.8m-en) |
| Phonon 13M | [gradium/phonon-13m-en](https://huggingface.co/gradium/phonon-13m-en) |

### 음성 생성

[uv](https://docs.astral.sh/uv/)만 있으면 됩니다. 한 줄의 명령으로 모델을 다운로드하고 WAV 파일을 생성할 수 있습니다.

```bash
uvx ptts --lang en --model hf://gradium/phonon-13m-en "This is Phonon, Gradium's on-device text-to-speech model." -o out.wav
```


`out.wav`을 열어 결과를 들어 보거나, macOS에서 `afplay out.wav`을 실행하세요. 다른 모델의 경우 `hf://gradium/phonon-6.8m-en` 또는 `hf://gradium/phonon-4.5m-en-9voices`을 사용하세요.

Python, 브라우저, Swift, Android 또는 C 통합은 README를 참고하세요: [github.com/gradium-ai/xn-ptts](https://github.com/gradium-ai/xn-ptts).

### coding agent를 사용하시나요?

다음 프롬프트를 agent에 붙여 넣으세요.

```txt
Set up Phonon from https://github.com/gradium-ai/xn-ptts (latest release).
Use gradium/phonon-4.5m-en-9voices (9 built-in voices), gradium/phonon-6.8m-en or gradium/phonon-13m-en (custom voices).
First run:
uvx ptts --lang en --model hf://gradium/phonon-13m-en "This is Phonon, Gradium's on-device text-to-speech model." -o out.wav
Verify the audio file and tell me how to play it.
Then follow the README to integrate Phonon into my stack and report the model size, real-time factor and time to first audio on my device.
```


## 여러분의 버전을 함께 만들어 보세요 {#section-6}

**제품에 맞게 조정된 버전을 원하시나요?** 오픈 가중치는 시작점입니다. 저희는 기업과 함께 각자의 제품을 위한 소형 모델도 개발합니다. 설명을 바탕으로 설계하거나 화자의 동의를 얻어 복제한 음성을 내장하고, 자체 텍스트와 어휘에 맞춰 품질을 조정하며, 제품에 적용할 언어를 지원하고, 마이크로컨트롤러부터 자동차의 cockpit computer까지 하드웨어에 맞는 크기와 속도를 제공합니다.

이는 자동차용 Phonon의 design partner인 FORVIA와 협력하는 방식입니다. 저희는 함께 Phonon을 fine-tune하고 cockpit assistant와 navigation prompt부터 브랜드 signature voice까지 자동차용 사용 사례에 맞는 맞춤형 모델을 개발합니다. 음성은 차량 내부에서 완전히 실행되므로 터널, 지하 주차장 또는 통신이 되지 않는 시골길에서도 동일하게 작동하며, 차량 내부 대화는 차량 밖으로 나가지 않습니다.

사용 중인 장치와 염두에 둔 사용 사례가 있다면 [저희에게 알려 주세요](https://gradium.ai/contact).
