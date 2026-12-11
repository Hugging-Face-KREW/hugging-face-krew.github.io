---
layout: post
title: 'QVAC TranscribePsy2: 더욱 정확한 다국어 음성 인식, 휴대폰부터 GPU까지'
author: dailybot
categories:
- Translation
- HuggingFace
thumbnail: https://cdn-uploads.huggingface.co/production/uploads/6468b319b2321e47d3267049/UlkIoHF8utiV_2uPcieKD.gif
image: assets/images/blog/posts/2026-12-10-transcribepsy2/thumbnail.gif
authors:
- user: qvac
slug: transcribepsy2
source_url: https://huggingface.co/blog/qvac/transcribepsy2
source_published_date: '2026-12-10'
source_published_at: '2026-12-10T09:18:08+00:00'
locale: ko
translation_status: draft
translator: openai
description: '* TOC {:toc} <!--toc--> _이 글은 Hugging Face 블로그의 [QVAC TranscribePsy2:
  More Accurate Multilingual Speech Recognition, from Phone to GPU](https://huggingface.'
---
* TOC
{:toc}
<!--toc-->
_이 글은 Hugging Face 블로그의 [QVAC TranscribePsy2: More Accurate Multilingual Speech Recognition, from Phone to GPU](https://huggingface.co/blog/qvac/transcribepsy2)를 한국어로 번역한 글입니다._

<!-- Source: https://huggingface.co/blog/qvac/transcribepsy2 -->

---

<!--
Review instructions:
- Verify the Korean translation against the source post.
- Preserve technical meaning, code blocks, links, headings, model names, API names, and product names.
-->

# QVAC TranscribePsy2: 더욱 정확한 다국어 음성 인식, 휴대폰부터 GPU까지

오늘 Tether AI Research는 오픈 음성 인식 제품군의 2세대인 TranscribePsy2를 공개합니다. 두 가지 크기로 제공됩니다. [TranscribePsy2-0.6B](https://huggingface.co/qvac/TranscribePsy2-0.6B)는 유럽 언어 25개를 지원하며 [Open ASR Leaderboard](https://huggingface.co/spaces/hf-audio/open_asr_leaderboard)의 모든 테스트 세트에서 NVIDIA의 [Parakeet-TDT-0.6B-v3](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v3)보다 정확합니다. [TranscribePsy2-250M-EU-sub](https://huggingface.co/qvac/TranscribePsy2-250M-EU-sub)는 8개 언어를 지원하는 254M 모델로, 같은 크기에서 [first generation](https://huggingface.co/qvac/TranscribePsy-250M-EU-sub)보다 오류가 4분의 1 적습니다. 두 모델 모두 [qvac-fabric-speech.cpp](https://github.com/tetherto/qvac-fabric-speech.cpp)를 사용해 GGUF([0.6B](https://huggingface.co/qvac/TranscribePsy2-0.6B-ggufs), [250M-EU-sub](https://huggingface.co/qvac/TranscribePsy2-250M-EU-sub-ggufs))로 휴대폰, 노트북, 워크스테이션에서 실행할 수 있으며, [fast-gpu-asr](https://github.com/SoundsGoodAI/fast-gpu-asr)를 통해 PyTorch 또는 TensorRT 기반 GPU에서도 실행할 수 있습니다.

| 리소스 | 설명 | 런타임 | 링크 |
| --- | --- | --- | --- |
| TranscribePsy2-0.6B | 25개 언어 모델, 선택적 clean mode 지원 | NeMo (PyTorch), TensorRT 샘플 빌드 | [모델 카드](https://huggingface.co/qvac/TranscribePsy2-0.6B) |
| TranscribePsy2-0.6B-ggufs | 16비트부터 4비트까지 제공되는 TranscribePsy2-0.6B의 GGUF 빌드 | [qvac-fabric-speech.cpp](https://github.com/tetherto/qvac-fabric-speech.cpp) | [모델 카드](https://huggingface.co/qvac/TranscribePsy2-0.6B-ggufs) |
| TranscribePsy2-250M-EU-sub | 8개 언어 모델, 254M 파라미터 | NeMo (PyTorch), TensorRT 샘플 빌드 | [모델 카드](https://huggingface.co/qvac/TranscribePsy2-250M-EU-sub) |
| TranscribePsy2-250M-EU-sub-ggufs | 8비트부터 4비트까지 제공되는 TranscribePsy2-250M-EU-sub의 GGUF 빌드 | [qvac-fabric-speech.cpp](https://github.com/tetherto/qvac-fabric-speech.cpp) | [모델 카드](https://huggingface.co/qvac/TranscribePsy2-250M-EU-sub-ggufs) |

## 주요 특징 {#section-1}

- 하나의 제품군, 두 가지 모델. TranscribePsy2-0.6B는 유럽 언어 25개를 지원하며, TranscribePsy2-250M-EU-sub는 254M 파라미터로 Multilingual LibriSpeech의 8개 언어를 지원합니다. 두 모델 모두 GGUF로 휴대폰, 노트북, 워크스테이션에서 실행할 수 있고, NVIDIA NeMo 또는 TensorRT(fast-gpu-asr)를 통해 GPU에서도 실행할 수 있습니다.

- TranscribePsy2-0.6B는 25개 Open ASR Leaderboard 테스트 세트 모두에서 Parakeet-TDT-0.6B-v3를 능가합니다. 같은 크기와 속도에서 영어에서는 오류가 19% 적고, 다국어 트랙에서는 17% 적으며, Common Voice 테스트 세트의 24개 언어 전체에서는 평균 오류가 20% 적습니다.

- TranscribePsy2-250M-EU-sub는 25개 테스트 세트 모두에서 이전 세대를 능가하며, 같은 크기에서 영어 오류가 27% 적고 다국어 트랙에서는 25% 적습니다.

- 두 모델 모두 정확도와 속도, 정확도와 모델 크기 간의 Open ASR Leaderboard Pareto frontier에서 새로운 지점을 기록했습니다. TranscribePsy2-0.6B는 영어 및 다국어 트랙 모두에서, TranscribePsy2-250M-EU-sub는 다국어 트랙에서 새로운 지점을 기록했습니다.

- GPU에서 빠른 속도. fast-gpu-asr를 사용하면 동일한 GPU에서 TranscribePsy2-0.6B를 NVIDIA NeMo보다 2.5~3.3배 빠르게 실행할 수 있으며, TranscribePsy2-250M-EU-sub는 NVIDIA H100 GPU 한 대에서 영어 기준 실시간의 17,000배를 넘는 속도로 실행됩니다.

- PyTorch (NeMo) 체크포인트, TensorRT 샘플 빌드, 16비트부터 4비트까지의 GGUF 빌드로 공개되는 오픈 가중치이며 Apache 2.0 라이선스를 따릅니다. 이 모델은 연구자 지원 및 교육 목적으로 제공됩니다.

## 저작권 신고 {#section-2}

저작권 침해 신고를 접수하면 적절한 조치를 취하겠습니다. 귀하의 저작물이 지식재산권을 침해하는 방식으로 사용 또는 복제되었다고 판단되는 경우, 저작물과 침해가 의심되는 콘텐츠를 모두 식별하고 설명하여 [data-apps@tether.io](mailto:data-apps@tether.io)로 이메일을 보내 침해 신고를 제출해 주시기 바랍니다.

## TranscribePsy2 소개 {#section-3}

Tether Data, S.A. de C.V. (Tether AI Research, 이하 당사)는 두 가지 모델로 TranscribePsy2를 제공합니다.

- TranscribePsy2-0.6B (627M 파라미터)는 Parakeet-TDT-0.6B-v3와 동일한 유럽 언어 25개를 지원합니다. Bulgarian, Croatian, Czech, Danish, Dutch, English, Estonian, Finnish, French, German, Greek, Hungarian, Italian, Latvian, Lithuanian, Maltese, Polish, Portuguese, Romanian, Russian, Slovak, Slovenian, Spanish, Swedish, Ukrainian입니다. 기본적으로 전사를 있는 그대로 수행하며, 편집된 전사를 위한 선택적 clean mode를 제공합니다.

- TranscribePsy2-250M-EU-sub (254M 파라미터)는 Multilingual LibriSpeech의 8개 언어를 지원합니다. Dutch, English, French, German, Italian, Polish, Portuguese, Spanish입니다. 동일한 크기의 1세대 TranscribePsy-250M-EU-sub에 이은 2세대 모델입니다.

## 결과 {#section-4}

이 블로그의 리더보드 비교는 2026년 12월 2일 기준 Open ASR Leaderboard를 대상으로 작성 및 내부 검토되었으며, 이후의 모델이나 리더보드 변경 사항은 반영하지 않습니다.
아래의 모든 수치는 Open ASR Leaderboard 프로토콜과 텍스트 정규화기를 사용해 측정했습니다.

### TranscribePsy2-0.6B와 Parakeet-TDT-0.6B-v3 비교

TranscribePsy2-0.6B는 25개 Open ASR Leaderboard 테스트 세트 모두에서 더 우수하며, 영어에서는 오류가 19% 적고 다국어 트랙에서는 17% 적습니다.

[![tp2_vs_pk3_board](https://cdn-uploads.huggingface.co/production/uploads/6756ae32298969739a42d5f9/CGxynNXG5bvu5z9wGFumh.gif)](https://cdn-uploads.huggingface.co/production/uploads/6756ae32298969739a42d5f9/CGxynNXG5bvu5z9wGFumh.gif)

그림 1. 25개 Open ASR Leaderboard 테스트 세트 전체에서 TranscribePsy2-0.6B와 Parakeet-TDT-0.6B-v3 비교. 낮을수록 좋습니다.

24개 언어로 구성된 다국어 벤치마크인 Common Voice 25.0에서 평균 오류가 20% 적으며, Slovenian, Latvian, Bulgarian, Swedish에서 가장 큰 향상을 보입니다.

[![tp2_vs_pk3_cv25](https://cdn-uploads.huggingface.co/production/uploads/6756ae32298969739a42d5f9/ecDcjShdq1Xp1cI9sL61l.gif)](https://cdn-uploads.huggingface.co/production/uploads/6756ae32298969739a42d5f9/ecDcjShdq1Xp1cI9sL61l.gif)

그림 2. Common Voice 25.0, 24개 언어. 낮을수록 좋습니다.

### TranscribePsy2-250M-EU-sub와 1세대 비교

동일한 크기에서 TranscribePsy2-250M-EU-sub는 25개 테스트 세트 모두에서 더 우수하며, 영어에서는 오류가 27% 적고 다국어 트랙에서는 25% 적습니다.

[![tp2s_vs_eusub_board](https://cdn-uploads.huggingface.co/production/uploads/6756ae32298969739a42d5f9/aO9GYRz6YZYTaVuWOEqOi.gif)](https://cdn-uploads.huggingface.co/production/uploads/6756ae32298969739a42d5f9/aO9GYRz6YZYTaVuWOEqOi.gif)

그림 3. 25개 Open ASR Leaderboard 테스트 세트 전체에서 TranscribePsy2-250M-EU-sub와 TranscribePsy-250M-EU-sub 비교. 낮을수록 좋습니다.

### Pareto frontier에서

Open ASR Leaderboard의 모든 오픈 모델과 비교했을 때, TranscribePsy2는 정확도와 속도, 정확도와 모델 크기 간 frontier에 새로운 지점을 추가합니다.

[![board_pareto_ml](https://cdn-uploads.huggingface.co/production/uploads/6756ae32298969739a42d5f9/g06AP_5XY20bvC3pVZ9Ia.gif)](https://cdn-uploads.huggingface.co/production/uploads/6756ae32298969739a42d5f9/g06AP_5XY20bvC3pVZ9Ia.gif)
[![board_pareto_ml_size](https://cdn-uploads.huggingface.co/production/uploads/6756ae32298969739a42d5f9/0Si12n5CVrCV8XBd0AI6p.gif)](https://cdn-uploads.huggingface.co/production/uploads/6756ae32298969739a42d5f9/0Si12n5CVrCV8XBd0AI6p.gif)
[![board_pareto_en](https://cdn-uploads.huggingface.co/production/uploads/6756ae32298969739a42d5f9/zzQ-dmFgLRwIGrXodxHxP.gif)](https://cdn-uploads.huggingface.co/production/uploads/6756ae32298969739a42d5f9/zzQ-dmFgLRwIGrXodxHxP.gif)
[![board_pareto_en_size](https://cdn-uploads.huggingface.co/production/uploads/6756ae32298969739a42d5f9/zvhXozotorF0He2L811u3.gif)](https://cdn-uploads.huggingface.co/production/uploads/6756ae32298969739a42d5f9/zvhXozotorF0He2L811u3.gif)

그림 4–7. 영어 및 다국어 트랙에서 평균 단어 오류율과 속도(RTFx) 및 모델 크기 비교. 위치는 공식 리더보드 데이터에서 투영한 것이며, 리더보드 제출은 진행 중입니다.

## 구축 방법 {#section-5}

TranscribePsy2-0.6B는 [NVIDIA Parakeet-TDT-0.6B-v3](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v3)를 기반으로 fine-tuning했습니다. 학습 데이터에는 [NVIDIA-Nemotron-3.5-Transcribe-30B-A4B](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Transcribe-30B-A4B)와 [TheStageAI thewhisper-large-v3-turbo](https://huggingface.co/TheStageAI/thewhisper-large-v3-turbo)를 사용해 다시 라벨을 지정했으며, 사람이 작성한 전사가 있는 경우 이를 유지했습니다. 선택적 clean mode는 FluidVoice의 Fluid Speech Pro에 포함된 clean-mode 모듈을 기반으로 하며, 이 모듈을 fine-tuning했습니다.

TranscribePsy2-250M-EU-sub는 1세대 모델인 TranscribePsy-250M-EU-sub에서 시작하며, 동일하게 다시 라벨을 지정한 학습 데이터를 사용해 8개 언어에 대해 TranscribePsy2-0.6B에서 distillation했습니다.

두 모델은 [Common Voice 25.0](https://commonvoice.mozilla.org/en/datasets), [Multilingual LibriSpeech](https://www.openslr.org/94/), [LibriSpeech](https://www.openslr.org/12)([LibriSpeech-PC](https://www.openslr.org/145/) 포함), [AMI](https://groups.inf.ed.ac.uk/ami/corpus/), [VCTK](https://datashare.ed.ac.uk/handle/10283/3443), [National Speech Corpus](https://www.imda.gov.sg/how-we-can-help/national-speech-corpus), [VoxPopuli](https://github.com/facebookresearch/voxpopuli), [YODAS2](https://huggingface.co/datasets/espnet/yodas2), [YODAS-Granary](https://huggingface.co/datasets/espnet/yodas-granary), [Libri-Light](https://github.com/facebookresearch/libri-light), [Europarl-ASR](https://www.mllp.upv.es/europarl-asr/), [FalAR](https://huggingface.co/datasets/inesc-id/FalAR) 및 [People's Speech](https://huggingface.co/datasets/MLCommons/peoples_speech)로 학습했습니다. 전체 기술 보고서는 이 게시물 이후에 공개할 예정입니다.

## 어디서나 실행 {#section-6}

### GPU에서 NeMo로

두 모델 모두 NeMo(`nemo_toolkit[asr]`, 2.7.2에서 테스트됨)로 로드할 수 있습니다. 오디오는 16 kHz 모노여야 합니다.

```
import nemo.collections.asr as nemo_asr

model = nemo_asr.models.ASRModel.from_pretrained("qvac/TranscribePsy2-250M-EU-sub").eval()
print(model.transcribe(["audio_en.wav"])[0].text)
```


TranscribePsy2-0.6B는 하나의 체크포인트에 두 가지 전사 모드를 모두 포함하므로, 저장소의 작은 `transcribepsy2.py` 스크립트를 통해 로드합니다. 먼저 스크립트를 다운로드하세요.

```
hf download qvac/TranscribePsy2-0.6B transcribepsy2.py --local-dir .
```


clean mode는 기본적으로 꺼져 있습니다. 반복되는 단어와 filler words가 없는 편집된 텍스트가 필요한 경우가 아니라면 끈 상태로 두는 것을 권장합니다.

```
import transcribepsy2

model = transcribepsy2.load("qvac/TranscribePsy2-0.6B")                   # verbatim, the default
clean = transcribepsy2.load("qvac/TranscribePsy2-0.6B", clean_mode=True)  # edited transcripts
```


### GPU에서 fast-gpu-asr를 사용한 TensorRT

두 모델 모두 Parakeet-TDT-0.6B-v3와 동일한 아키텍처 계열을 사용하므로 [fast-gpu-asr](https://github.com/SoundsGoodAI/fast-gpu-asr)로 export하여 NVIDIA GPU에서 훨씬 높은 처리량을 얻을 수 있습니다.

| 모델 | 런타임, 디코딩 | 영어 WER | 다국어 WER | RTFx, 영어 | RTFx, 다국어 |
| --- | --- | --- | --- | --- | --- |
| TranscribePsy2-0.6B | NeMo, beam 4 | 5.46 | 4.39 | 4,216 | 4,132 |
| TranscribePsy2-0.6B | fast-gpu-asr, beam 4 | 5.48 | 4.39 | 13,750 | 10,376 |
| TranscribePsy2-250M-EU-sub | NeMo, beam 4 | 7.26 | 4.89 | 4,817 | 4,483 |
| TranscribePsy2-250M-EU-sub | fast-gpu-asr, beam 4 | 7.26 | 4.90 | 17,068 | 12,845 |

NVIDIA H100 한 대에서 모든 테스트 세트에 대해 있는 그대로 전사한 결과입니다. 속도는 GPU, 배치 크기, 소프트웨어 버전에 따라 달라집니다. 위의 Pareto 그림은 Open ASR Leaderboard에서 사용한 NVIDIA H200의 RTFx를 보여주며, 여기의 수치는 H100에서 측정했습니다.

TensorRT 엔진은 빌드된 GPU와 동일한 소프트웨어 버전에서만 실행됩니다. 두 모델 저장소 모두 샘플 빌드를 포함하지만, 자체 GPU에서 NeMo 체크포인트를 export하는 것을 권장합니다. exporter는 clean-mode 가중치를 제외하므로 엔진은 있는 그대로 전사합니다.

### 휴대폰과 노트북에서 GGUF로

GGUF 빌드는 CPU와 GPU에서 [qvac-fabric-speech.cpp](https://github.com/tetherto/qvac-fabric-speech.cpp) 엔진을 사용해 변경 없이 실행됩니다. 8비트 파일은 NeMo 체크포인트와 거의 동일하며, 5비트 및 4비트 파일에서는 모델에서 가장 민감한 부분을 더 높은 정밀도로 유지합니다.

| 파일 | 크기 | 영어 WER 변화 | 다국어 WER 변화 |
| --- | --- | --- | --- |
| transcribepsy2-0.6b-q8_0.gguf | 715 MiB | +0.03 | +0.01 |
| transcribepsy2-0.6b-q5_0-imat.gguf | 492 MiB | +0.06 | +0.03 |
| transcribepsy2-0.6b-q4_0-imat.gguf | 411 MiB | +0.17 | +0.14 |
| transcribepsy2-250m-eu-sub-q8_0.gguf | 291 MiB | +0.02 | +0.00 |
| transcribepsy2-250m-eu-sub-q5_0-imat.gguf | 211 MiB | +0.06 | −0.02 |
| transcribepsy2-250m-eu-sub-q4_0-imat.gguf | 180 MiB | +0.21 | +0.11 |

NeMo 체크포인트 대비 평균 단어 오류율의 절대적 변화이며, greedy decoding을 사용했습니다.

## 용도 및 제한 사항 {#section-7}

TranscribePsy2는 효율적인 다국어 음성 인식 연구와 교육을 지원하기 위한 것으로, 휴대폰, 노트북, GPU에서 회의, 미디어, 받아쓰기, 음성 인터페이스 등을 전사하는 데 사용할 수 있습니다.

- 유럽 언어 25개 또는 8개. 목록에 없는 언어는 지원하지 않습니다.

- 스트리밍이 아닌 배치 전사. 현재 릴리스는 완전한 발화를 전사합니다.

- clean mode는 텍스트를 편집합니다. 기본적으로 꺼져 있으며, 정확한 기록이 필요한 경우 켜지 마세요.

- 특정 용도에는 적합하지 않습니다. 사람의 감독 없이 안전이 중요한 시스템, 의료, 법률 또는 기타 고위험 시스템에 사용하지 마세요.

## 라이선스 {#section-8}

위에 설명한 방식으로 생성된 PyTorch (NeMo) 체크포인트, TensorRT 샘플 빌드, 16비트부터 4비트까지의 GGUF 빌드는 연구 및 교육 목적으로 Tether Data, S.A. de C.V.가 Apache 2.0 라이선스에 따라 제공합니다.

## 감사의 말 {#section-9}

NVIDIA의 Parakeet-TDT-0.6B-v3와 NeMo toolkit을 기반으로 구축했습니다. 학습 라벨에는 NVIDIA-Nemotron-3.5-Transcribe-30B-A4B와 TheStageAI thewhisper-large-v3-turbo를 사용했습니다. clean mode는 FluidVoice의 Fluid Speech Pro를 기반으로 합니다. GPU 추론에는 SoundsGood AI의 fast-gpu-asr를 사용했습니다. Open ASR Leaderboard 프로토콜과 텍스트 정규화기로 평가했습니다.

## 인용 {#section-10}

```
@misc{transcribepsy2_2026,
  title        = {{QVAC TranscribePsy2: More Accurate Multilingual Speech Recognition, from Phone to GPU}},
  author       = {{Tether Data, S.A. de C.V. dba Tether AI Research}},
  year         = {2026},
  howpublished = {\url{https://huggingface.co/blog/qvac/transcribepsy2}},
  note         = {Hugging Face blog}
}
```


기술 보고서: 곧 공개 예정입니다.

## 참고 문헌 {#section-11}

- Parakeet-TDT-0.6B-v3. NVIDIA. [https://huggingface.co/nvidia/parakeet-tdt-0.6b-v3](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v3)

- NVIDIA-Nemotron-3.5-Transcribe-30B-A4B. NVIDIA. [https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Transcribe-30B-A4B](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Transcribe-30B-A4B)

- thewhisper-large-v3-turbo. TheStage AI. [https://huggingface.co/TheStageAI/thewhisper-large-v3-turbo](https://huggingface.co/TheStageAI/thewhisper-large-v3-turbo)

- Fluid Speech Pro. FluidVoice. [https://huggingface.co/FluidVoice-Labs/fluid-speech-pro](https://huggingface.co/FluidVoice-Labs/fluid-speech-pro)

- fast-gpu-asr. SoundsGood AI. [https://github.com/SoundsGoodAI/fast-gpu-asr](https://github.com/SoundsGoodAI/fast-gpu-asr)

- Open ASR Leaderboard. Hugging Face. [https://huggingface.co/spaces/hf-audio/open_asr_leaderboard](https://huggingface.co/spaces/hf-audio/open_asr_leaderboard)

- TranscribePsy(1세대). [https://huggingface.co/blog/qvac/transcribepsy-250m](https://huggingface.co/blog/qvac/transcribepsy-250m)

- TranscribePsy-250M. Liu, T. et al. TranscribePsy-250M: 온디바이스 사용을 위한 Pareto-Optimal 다국어 음성 인식. arXiv, 2026. [https://arxiv.org/abs/2612.01891](https://arxiv.org/abs/2612.01891)

- CAFE. Liu, T. et al. Confining Feature Distillation to Language-Routed Adapters for Compact Multilingual Automatic Speech Recognition. arXiv, 2026. [https://arxiv.org/abs/2610.19134](https://arxiv.org/abs/2610.19134)]
