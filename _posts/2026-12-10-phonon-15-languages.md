---
layout: post
title: "Phonon TTS, 이제 15개 언어로 말합니다"
author: dailybot
categories: [Translation, HuggingFace]
thumbnail: /blog/assets/phonon-15-languages/thumbnail.png
image: assets/images/blog/posts/2026-12-10-phonon-15-languages/thumbnail.png
authors:
  - user: olesiagradium
slug: "phonon-15-languages"
source_url: "https://huggingface.co/blog/phonon-15-languages"
source_published_date: "2026-12-10"
source_published_at: "2026-12-10T00:00:00+00:00"
locale: "ko"
deduplicate_title: true
translation_status: "draft"
translator: "openai"
description: "온디바이스 TTS 모델 Phonon에 아랍어·네덜란드어·핀란드어·힌디어·이탈리아어·일본어·한국어·노르웨이어·폴란드어·스웨덴어 10개 언어가 추가되어 총 15개 언어를 지원합니다. 원어민 블라인드 테스트와 Open TTS 리더보드 결과, Transformers와 ptts에서의 사용법을 소개합니다."
---

* TOC
{:toc}
<!--toc-->
_이 글은 Hugging Face 블로그의 [Phonon TTS now speaks 15 languages](https://huggingface.co/blog/phonon-15-languages)를 한국어로 번역한 글입니다._

<!-- Source: https://huggingface.co/blog/phonon-15-languages -->

---

<!--
Review instructions:
- Verify the Korean translation against the source post.
- Preserve technical meaning, code blocks, links, headings, model names, API names, and product names.
-->

# Phonon TTS, 이제 15개 언어로 말합니다

<video src="https://huggingface.co/datasets/gradium/phonon-blog-assets/resolve/main/phonon-15-languages/hero.mp4" controls autoplay muted loop playsinline width="100%"></video>

올해 10월, [Phonon을 출시했습니다](https://huggingface.co/blog/phonon-tts). Phonon은 자체 기기에서 실행되는 소형 텍스트 음성 변환(TTS) 모델입니다. 그 후 [Phonon 모델](https://huggingface.co/collections/gradium/phonon)은 Hugging Face에서 100만 회 이상의 다운로드를 기록했습니다.

<iframe src="https://eustlb-phonon-on-the-hub.static.hf.space" width="100%" height="320" frameborder="0" scrolling="no"></iframe>

커뮤니티의 반응은 매우 긍정적이었으며, 오늘 Phonon이 지원하는 언어를 **10개 더 추가**하게 되어 기쁩니다. 새로 추가된 언어는 **🇸🇦 [아랍어](https://huggingface.co/gradium/phonon-40m-ar), 🇳🇱 [네덜란드어](https://huggingface.co/gradium/phonon-40m-nl), 🇫🇮 [핀란드어](https://huggingface.co/gradium/phonon-40m-fi), 🇮🇳 [힌디어](https://huggingface.co/gradium/phonon-40m-hi), 🇮🇹 [이탈리아어](https://huggingface.co/gradium/phonon-40m-it), 🇯🇵 [일본어](https://huggingface.co/gradium/phonon-40m-ja), 🇰🇷 [한국어](https://huggingface.co/gradium/phonon-40m-ko), 🇳🇴 [노르웨이어](https://huggingface.co/gradium/phonon-40m-no), 🇵🇱 [폴란드어](https://huggingface.co/gradium/phonon-40m-pl) 및 🇸🇪 [스웨덴어](https://huggingface.co/gradium/phonon-40m-sv)**입니다. 영어, 프랑스어, 독일어, 스페인어, 포르투갈어와 합치면 총 15개 언어입니다.

블라인드 테스트에서 원어민 청취자들은 테스트할 수 있었던 모든 언어에서 Phonon을 비교 대상으로 삼은 오픈 소스 온디바이스 모델보다 선호했습니다.

<iframe src="https://gradium-phonon-blog-figures.static.hf.space/prefs.html" width="100%" height="390" frameborder="0" scrolling="no" title="Native listener preference per language"></iframe>

## 더 자연스럽고 풍부한 표현 {#section-1}

자연스러움과 표현력을 평가하기 위해 각 언어의 선도적인 온디바이스 모델과 Phonon을 비교했습니다. 힌디어와 이탈리아어에서는 [Kokoro](https://huggingface.co/hexgrad/Kokoro-82M), 아랍어와 힌디어에서는 tiny-voca 모델, 아랍어·네덜란드어·핀란드어·일본어·한국어·폴란드어·스웨덴어에서는 [Supertonic 3](https://huggingface.co/Supertone/supertonic-3), 노르웨이어에서는 OmniVoice를 사용했습니다. 명료도는 Open TTS 리더보드의 모든 모델과 비교했습니다. 표현력이 필요한 문장으로 진행한 블라인드 테스트에서 원어민 청취자들은 10개 언어 중 9개 언어에서 78~97%의 득표율로 Phonon을 선택했습니다. OmniVoice와 비교한 노르웨이어에서는 Phonon보다 약 15배 큰 모델을 상대로 61%의 득표율을 얻었습니다. 첫 출시 때와 마찬가지로 새 모델은 비교 대상 모델보다 더 자연스럽고 표현력이 풍부하게 들립니다.

각 모델과 그 음성을 소개합니다.

| 언어 | 모델 | 들어 보기 |
| --- | --- | --- |
| 🇸🇦 아랍어 | [gradium/phonon-40m-ar](https://huggingface.co/gradium/phonon-40m-ar) | حسنًا، دعنا نحل المشكلة معًا. هل ما زال الضوء الصغير على جهاز الراوتر يومض؟ <audio controls preload="none" src="https://huggingface.co/datasets/gradium/phonon-blog-assets/resolve/main/phonon-15-languages/sample-ar.mp3"></audio> |
| 🇳🇱 네덜란드어 | [gradium/phonon-40m-nl](https://huggingface.co/gradium/phonon-40m-nl) | Haal even diep adem, ik ben er voor je. Ik keur het zelf goed, dan kun je het vandaag nog ophalen. <audio controls preload="none" src="https://huggingface.co/datasets/gradium/phonon-blog-assets/resolve/main/phonon-15-languages/sample-nl.mp3"></audio> |
| 🇫🇮 핀란드어 | [gradium/phonon-40m-fi](https://huggingface.co/gradium/phonon-40m-fi) | Sain sen työpaikan! Aloitan maanantaina, enkä voi lakata hymyilemästä. <audio controls preload="none" src="https://huggingface.co/datasets/gradium/phonon-blog-assets/resolve/main/phonon-15-languages/sample-fi.mp3"></audio> |
| 🇮🇳 힌디어 | [gradium/phonon-40m-hi](https://huggingface.co/gradium/phonon-40m-hi) | ठीक है, चलिए साथ मिलकर इसे सुलझाते हैं। क्या राउटर की छोटी लाइट अभी भी ब्लिंक कर रही है? <audio controls preload="none" src="https://huggingface.co/datasets/gradium/phonon-blog-assets/resolve/main/phonon-15-languages/sample-hi.mp3"></audio> |
| 🇮🇹 이탈리아어 | [gradium/phonon-40m-it](https://huggingface.co/gradium/phonon-40m-it) | Non sarà disponibile fino al 12. So che non è quello che sperava di sentirsi dire. <audio controls preload="none" src="https://huggingface.co/datasets/gradium/phonon-blog-assets/resolve/main/phonon-15-languages/sample-it.mp3"></audio> |
| 🇯🇵 일본어 | [gradium/phonon-40m-ja](https://huggingface.co/gradium/phonon-40m-ja) | 採用されました！月曜日から働き始めます。もう笑顔が止まりません。 <audio controls preload="none" src="https://huggingface.co/datasets/gradium/phonon-blog-assets/resolve/main/phonon-15-languages/sample-ja.mp3"></audio> |
| 🇰🇷 한국어 | [gradium/phonon-40m-ko](https://huggingface.co/gradium/phonon-40m-ko) | 네, 환불은 오늘 아침에 처리됐어요. 사흘 정도 후에 확인하실 수 있을 거예요. <audio controls preload="none" src="https://huggingface.co/datasets/gradium/phonon-blog-assets/resolve/main/phonon-15-languages/sample-ko.mp3"></audio> |
| 🇳🇴 노르웨이어 | [gradium/phonon-40m-no](https://huggingface.co/gradium/phonon-40m-no) | Vi skal ha barn, og vi ville at du skulle være den første som fikk vite det! <audio controls preload="none" src="https://huggingface.co/datasets/gradium/phonon-blog-assets/resolve/main/phonon-15-languages/sample-no.mp3"></audio> |
| 🇵🇱 폴란드어 | [gradium/phonon-40m-pl](https://huggingface.co/gradium/phonon-40m-pl) | Szczerze mówiąc, chyba powinniśmy po prostu zamówić pizzę i dać sobie na dziś spokój. <audio controls preload="none" src="https://huggingface.co/datasets/gradium/phonon-blog-assets/resolve/main/phonon-15-languages/sample-pl.mp3"></audio> |
| 🇸🇪 스웨덴어 | [gradium/phonon-40m-sv](https://huggingface.co/gradium/phonon-40m-sv) | Andas lugnt, jag finns här. Jag godkänner det själv så att du kan hämta det i dag. <audio controls preload="none" src="https://huggingface.co/datasets/gradium/phonon-blog-assets/resolve/main/phonon-15-languages/sample-sv.mp3"></audio> |

## Open TTS 리더보드의 정확도 {#section-2}

[Open TTS 리더보드](https://huggingface.co/spaces/hf-audio/open_tts_leaderboard)는 이제 35개 언어를 다룹니다. 이 리더보드는 명료도를 기준으로 모델의 순위를 매깁니다. 각 모델이 말한 내용을 전사하고 단어 오류율을 계산하는 방식입니다. 따라서 아래 순위는 각 모델이 얼마나 명확하게 말하는지를 측정하며, 위의 청취 테스트는 자연스러움을 평가합니다. 고정 음성에 대한 표와 음성 복제에 대한 표가 각각 하나씩 있습니다. 음성 복제에서는 모델이 참조 클립의 음성을 모사해야 합니다.

10개 언어 중 9개 언어에서 Phonon은 고정 음성과 음성 복제 모두 1위를 차지했습니다. 전반적으로 다음으로 우수한 모델은 대개 10~100배 더 큽니다(OmniVoice 0.6B, Ming-3.0 0.5B, IndexTTS-2.5 0.8B, Qwen3-TTS 1.7B, VoxCPM2 2B, higgs-tts-3 4B). Phonon이 2위를 기록한 순위는 고정 음성을 사용한 이탈리아어 한 가지뿐입니다. 이 경우 Phonon보다 약 7배 큰 Reverb-TTS가 아주 근소한 차이로 앞섰습니다.

<iframe src="https://gradium-phonon-blog-figures.static.hf.space/ranks.html" width="100%" height="560" frameborder="0" scrolling="no" title="Phonon's rank on the Open TTS Leaderboard per language"></iframe>

## 어디서나 실행할 수 있을 만큼 작습니다 {#section-3}

각 언어에는 약 4,000만 개의 파라미터로 구성된 전용 모델이 있으므로, 첫 출시 때와 마찬가지로 CPU에서 휴대폰, 노트북 또는 브라우저 탭으로 실행할 수 있습니다. 사용자의 언어로 오프라인에서 작동하고 음성 내용을 비공개로 유지하는 음성 기능을 만들 수 있습니다. 예를 들면 휴대폰의 독서 앱, 스마트 홈 어시스턴트, 터널 안에서도 계속 말하는 자동차, 네트워크 없이 말해야 하는 모든 기기에 활용할 수 있습니다. 단일 MacBook Pro 코어(Apple M5 Pro)에서 실시간보다 약 35배 빠르게 음성을 생성하며, 첫 오디오는 약 5ms 후에 출력됩니다. 모든 모델에는 해당 언어의 기본 음성이 포함되어 있으며, [gradium/phonon-voices](https://huggingface.co/gradium/phonon-voices)에서 더 많은 음성을 사용할 수 있습니다. 첫 출시 때와 마찬가지로 짧은 녹음에서 음성을 복제하거나 [Gradium Studio에서 디자인한 음성](https://studio.gradium.ai)을 사용할 수도 있습니다.

10개 모델 모두 Phonon 40M과 마찬가지로 CC BY-NC 4.0 라이선스로 공개됩니다. 연구 및 비상업적 용도로 무료로 사용할 수 있습니다.

## 🤗 Transformers에서 사용하는 Phonon {#section-4}

물론 새 체크포인트는 첫날부터 Transformers에서 작동합니다. `model_id`를 사용하려는 언어의 모델로 지정하고 해당 언어의 텍스트를 입력하면 됩니다.

```bash
pip install -U "transformers>=5.21"
```


```py
from huggingface_hub import hf_hub_download
from safetensors.torch import load_file
from transformers import AutoModelForTextToWaveform, AutoProcessor

model_id = "gradium/phonon-40m-sv"
processor = AutoProcessor.from_pretrained(model_id)
model = AutoModelForTextToWaveform.from_pretrained(model_id)

voice_path = hf_hub_download(model_id, "default-voice.safetensors")
voice = load_file(voice_path)["speaker_wavs"][0].T.float()

conversation = [
    {
        "role": "user",
        "content": [
            {"type": "audio"},
            {"type": "text", "text": "Hej, jag heter Phonon och nu talar jag svenska också."},
        ],
    }
]

inputs = processor.apply_chat_template(
    conversation,
    tokenize=True,
    return_dict=True,
    add_generation_prompt=True,
    processor_kwargs={"audio_prompt_latents": [voice]},
).to(model.device)

outputs = model.generate(**inputs)

audio = processor.decode(outputs.audio_latents, outputs.audio_latents_mask)
processor.save_audio(audio, "hej.wav")
```


## 사용해 보기 {#section-5}

[Phonon Space](https://huggingface.co/spaces/gradium/phonon)에서 새 언어가 여러분의 브라우저에서 직접 실행되는 모습을 들어 볼 수 있습니다.

자체 머신에서 다양한 런타임으로 Phonon을 실행하려면, Phonon을 위해 개발한 오픈 소스 추론 엔진 [ptts](https://github.com/gradium-ai/xn-ptts)를 사용하세요. Rust로 작성되었으며 PyTorch가 필요하지 않습니다. 동일한 모델이 CPU(x86, Arm 및 브라우저의 WebAssembly), CUDA·Metal·Vulkan·WebGPU를 통한 GPU, 그리고 NPU에서 실행됩니다. NPU의 경우 Apple의 Neural Engine은 Core ML을 통해, Snapdragon은 QNN을 통해 지원됩니다.

[uv](https://docs.astral.sh/uv/)가 설치된 터미널에서 다음을 실행합니다.

```bash
uvx ptts --lang it --model hf://gradium/phonon-40m-it \
  "Ciao, sono Phonon e adesso parlo anche italiano." -o ciao.wav
```


다른 언어를 사용하려면 `--lang`(ar, nl, fi, hi, it, ja, ko, no, pl, sv)와 `--model`을 변경하세요.

Python에서는 `pip install ptts` 후 다음을 실행합니다.

```py
import ptts

tts = ptts.TTS("hf://gradium/phonon-40m-ko", lang="ko")
tts.save("annyeong.wav", "안녕하세요, 저는 포논이에요. 이제 한국어로도 말할 수 있어요.")
```


`ptts`에는 웹 앱용 패키지(npm의 `phonon-tts`), iPhone 및 Mac 앱용 패키지(Swift), Android, Rust 및 C용 패키지, OpenAI 호환 API가 포함된 Docker 이미지, 음성 어시스턴트에 로컬 음성을 제공하는 Home Assistant 앱도 있습니다. [README](https://github.com/gradium-ai/xn-ptts)에서 각각의 빠른 시작 방법을 확인할 수 있습니다.

첫 번째 Phonon 모델 세트에 대한 반응과 커뮤니티 프로젝트를 지켜볼 수 있어 정말 놀라웠습니다. 이제 여러분이 다음에 무엇을 만들지 기대됩니다 🚀
