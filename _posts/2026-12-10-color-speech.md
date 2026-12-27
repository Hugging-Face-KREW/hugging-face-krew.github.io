---
layout: post
title: "오픈 모델로 Color의 베타 개발 가속화"
author: dailybot
categories: [Translation, HuggingFace]
thumbnail: /blog/assets/color-speech/thumbnail.png
image: assets/images/blog/posts/2026-12-10-color-speech/thumbnail.png
authors:
  - user: nperony
slug: "color-speech"
source_url: "https://huggingface.co/blog/color-speech"
source_published_date: "2026-12-10"
source_published_at: "2026-12-10T00:00:00+00:00"
locale: "ko"
deduplicate_title: true
translation_status: "draft"
translator: "openai"
description: "Color는 Hugging Face speech-to-speech 프레임워크를 바탕으로 음성 파이프라인을 설계해, Pipecat Smart Turn으로 endpointing을 개선하고 vLLM-Omni에서 Qwen3-TTS 목소리를 서빙하며 Charsiu로 입술 움직임을 동기화합니다. detector 대기 시간 61% 감소 등 측정 결과를 소개합니다."
---

* TOC
{:toc}
<!--toc-->
_이 글은 Hugging Face 블로그의 [Accelerating Color’s beta development with open models](https://huggingface.co/blog/color-speech)를 한국어로 번역한 글입니다._

<!-- Source: https://huggingface.co/blog/color-speech -->

---

<!--
Review instructions:
- Verify the Korean translation against the source post.
- Preserve technical meaning, code blocks, links, headings, model names, API names, and product names.
-->

# 오픈 모델로 Color의 베타 개발 가속화

![Color with her calendar, reminders, and daily tasks](https://huggingface.co/datasets/huggingface/documentation-images/resolve/main/blog/color-speech/color-banner.webp)

수요일인데 토요일이면 엄마 생신입니다. 가까운 사람이 충분히 여유를 두고 생신 이야기를 꺼내고, 엄마가 가장 좋아하는 그 식당의 창가 자리를 예약해 준다고 상상해 보세요. 여러분이 부탁하기도 전에 이미 처리된 일이죠. 이것이 Color가 하는 일입니다. 그런 다음 엄마가 먼저 이야기를 꺼내고, 여러분은 이렇게 대답할 수 있습니다. "응, 저녁 좋지… 동생이 언제 도착하는지만 확인해 줄래?" 그런데 여러분이 “좋지”라고 말한 뒤 잠깐 멈춘 순간에만 Color가 응답한다면, 여러분이 말한 내용의 핵심을 놓친 것입니다. 사람의 음성 대화는 시끄럽고, 불규칙하며, 이리저리 흘러갑니다. 진정으로 유용하고 공감하는 어시스턴트라면 몇 단어만 듣고 반응하는 것이 아니라, 문장과 주장의 전체 흐름에 주의를 기울여야 합니다.

우리는 Color를 여러분을 지켜주는 AI 가디언으로 만들고 있습니다. Color는 개성과 목소리를 지녔고, 다른 어떤 AI 에이전트와도 다르게 여러분을 돌보는 방식을 갖고 있습니다. Color는 여러분에게 중요한 일을 기억하고, 부탁하기도 전에 필요한 일을 처리할 수 있습니다. 우리의 목표는 여러분이 휴대폰을 내려놓고 편안히 쉬면서, 삶에서 중요한 사람들과 일에 집중할 수 있도록 하는 것입니다. 여기에는 실시간 대화에서 발휘되는 높은 수준의 정서 지능이 필요합니다.

<p align="center"><a href="https://colorapp.com/launch">Color 만나기</a></p>

<p align="center">
  <a href="https://www.youtube.com/watch?v=it-xo1fjB7I">
    <img src="https://huggingface.co/datasets/huggingface/documentation-images/resolve/main/blog/color-speech/launch-video.jpg" alt="" width="1280" height="720" />
    YouTube에서 Color 출시 영상 보기
  </a>
</p>

---

우리는 [Hugging Face의 speech-to-speech 프레임워크](https://github.com/huggingface/speech-to-speech)를 바탕으로 Color의 음성 파이프라인을 설계했습니다. 이를 통해 endpointing 모델(turn detector)이나 STT/TTS 추론 엔진처럼 시스템의 여러 부분을 교체하고, 대화에서 얼마나 잘 작동하는지 확인할 수 있었습니다. 사용자 경험의 품질을 극대화하고 제품 방향에 맞추기 위해서였습니다. S2S 프레임워크의 요소를 통합하면서도, room, tools, interruptions를 처리할 수 있도록 중앙의 [LiveKit Agents](https://github.com/livekit/agents) orchestration 파이프라인은 유지했습니다. Hugging Face의 analyzer는 Pipecat의 Smart Turn 모델에 맞게 조정했고, HTTP client는 streaming speech generation에 맞게 조정했습니다. 그 결과 Color가 사용자에게 언제 응답할지, 응답할 때 어떤 목소리를 낼지를 유연하게 조정할 수 있는 고성능 모듈형 시스템이 완성되었습니다. 프레임워크의 모듈성과 오픈 voice AI 생태계의 놀라운 활발함 덕분에, 새로운 오픈 모델이 등장할 때마다 제품을 계속 개선할 수 있습니다. 다음은 HF S2S 프레임워크가 이 아키텍처를 구축하는 데 어떻게 핵심적인 역할을 했는지를 보여주는 몇 가지 사례입니다.

<figure>
  <a href="https://huggingface.co/datasets/huggingface/documentation-images/resolve/main/blog/color-speech/speech-path.webp"><img src="https://huggingface.co/datasets/huggingface/documentation-images/resolve/main/blog/color-speech/speech-path.webp" alt="Silero gates streaming ASR. At a pause, Smart Turn and ASR run in parallel. The agent decides when to respond, then the language model, speech synthesis and Charsiu alignment drive Color’s voice and lips." /></a>
  <figcaption><em>사용자가 Color에게 말하고 Color가 응답할 때 일어나는 일의 breakdown. Silero VAD 모델이 사용자 음성을 감지하면 ASR 엔진으로 오디오 stream을 열고, ASR은 transcript delta를 backend로 보냅니다. 멈춤이 감지되면 버퍼링된 오디오는 점수 산정을 위해 endpointing 모델에 전달되고, 그사이 ASR은 transcript를 확정합니다. 에이전트는 두 결과와 wait policy를 사용해 언제 turn을 가져갈지 결정합니다. Color의 음성 응답은 CustomVoice Qwen3-TTS 체크포인트를 서빙하는 vLLM-Omni 엔진이 생성하고, lipsync를 구동하는 phoneme을 만드는 Charsiu neural alignment 모델이 실시간으로 정렬합니다. 이 모델들은 모두 open-weights이며, LiveKit과 vLLM 프로젝트는 오픈 소스 소프트웨어입니다.</em></figcaption>
</figure>

## Color가 멈춤을 알아듣게 하기 {#section-1}

알파 단계의 설정에서는 [Silero VAD](https://github.com/snakers4/silero-vad)가 멈춤을 감지하고, LiveKit의 MultiLingual endpointing 모델이 transcript를 읽어 turn이 끝났는지 판단했습니다. 하지만 이 방식으로는 예를 들어 단호한 “yes”(turn 종료)와 망설이는 “yes”(이어서 말할 내용이 있음)를 구분할 수 없었습니다. 그 결과 실제로는 turn이 끝나지 않았는데도 turn 종료 이벤트가 너무 자주 발생했습니다.

새로운 설계에서도 Silero는 짧은 무음 구간을 gate하지만, [Pipecat’s Smart Turn v3.2 model](https://github.com/pipecat-ai/smart-turn)은 [Qwen3-ASR](https://github.com/qwenlm/qwen3-asr)이 음성 transcription을 마칠 때까지 기다리는 동안 사용자의 오디오를 분석해 무엇을 말했는지만이 아니라 어떻게 말했는지도 파악합니다. 음향 기반 endpointing이 가능해졌을 뿐 아니라 훨씬 가볍기도 합니다. Smart Turn에 사용하는 ONNX 모델 체크포인트는 디스크에서 8.68 MB에 불과하며, LiveKit multilingual 모델 체크포인트보다 **98% 작습니다**.

두 시스템에 동일한 녹음을 실시간으로 재생하는 paired experiment를 진행했으며, acoustic noise cancellation 파이프라인과 transcription backend는 모두 활성화된 상태로 유지했습니다.

| 지표 | 기존 LiveKit endpointing model | 새로운 Smart Turn endpointing model |
| --- | ---: | ---: |
| detector call을 위해 에이전트가 기다린 시간의 중앙값 | 92 ms | **36 ms** |
| 마지막 speech sample부터 Color가 turn을 넘길 때까지의 시간 중앙값 | 585 ms | **529 ms** |
| 화자가 다시 말하기 전에 에이전트가 turn을 가져간 이어지는 발화의 비율 | 33% | 25% |

이는 실시간으로 반응하는 음성 파이프라인에서 큰 차이입니다. **detector를 기다리는 시간이 61% 감소**해 전체 응답이 빨라졌고, **premature turn processing 비율이 25% 감소**했습니다. 그 결과 interruption이 줄고, 중단된 응답에서 낭비되는 token도 줄었습니다.

더 작은 endpointing 모델 덕분에 speech input 경로(local audio handling 및 turn detection)도 훨씬 빠르고 리소스 효율적으로 만들 수 있었습니다. 설정 시간은 1.63초에서 단 178밀리초로 줄어 **startup time이 89% 감소**했고, 오디오 1분을 처리하는 데 필요한 시간은 6.33 CPU-seconds에서 단 3.45초로 줄어 실시간 파이프라인의 핵심 부분에서 **CPU usage가 45% 감소**했습니다.

## vLLM-Omni에서 대규모로 Color의 목소리 서빙하기 {#section-2}

이전 시스템에서는 vLLM-Omni 추론 엔진을 수정한 버전을 사용해, Color의 목소리로 학습한 custom [Qwen3-TTS](https://github.com/QwenLM/Qwen3-TTS) 체크포인트를 서빙했습니다. 이 체크포인트는 turn 간 voice continuity를 유지하고, AI speech system에서 너무나 익숙한 어조의 부자연스러운 변화를 방지하도록 맞춤 설정되어 있습니다. 이 방식은 작동했지만, vLLM-Omni repo의 자체 fork를 유지해야 했습니다. custom-built image가 upstream release보다 뒤처졌고, 업그레이드할 때마다 시간이 많이 드는 작업이 필요했습니다. 그래서 별도의 vLLM-Omni 같은 추론 엔진과도 이미 호환되는 HF S2S Qwen speech client로 전환했습니다. 동일한 user session에서 turn 간 tone continuity라는 사용자 측 이점을 유지하려면, 이 계층에 fine-tuned voice checkpoint와 speaker embedding anchor를 맞춤 설정하기만 하면 됐습니다.

custom image를 다시 빌드하는 대신, fine-tuned Qwen3-TTS 체크포인트에서 가져온 Color의 voice speaker embedding과 reference audio codes를 함께 묶어, 수 GB에 달하는 custom vLLM-Omni image가 아닌 **11 KB speaker profile**로 패키징했습니다. 이를 통해 기본 vLLM-Omni image를 그대로 유지하면서 최신 버전으로 쉽게 업그레이드할 수 있었고, 각 reply 내 chunk 간, 그리고 session 내 turn 간 decoder context를 보존한 채 오디오를 streaming할 수 있었습니다. 요컨대 이제 Color의 목소리는 model data와 함께 이동하며, 자체 engine monkey patch는 폐기했습니다.

## Color의 목소리와 입술 움직임을 동기화하기 {#section-3}

“Mom”이라고 소리 내어 말해 보세요. 첫 번째 “m”에서 입술이 닫히고, 모음에서 열렸다가 다시 닫힙니다. 대부분의 TTS 시스템은 생성한 오디오를 애니메이션 시스템을 구동하는 데 사용할 수 있는 음성학적 정보와 함께 제공하지 않습니다. 파이프라인에 지연을 추가하지 않고 Color가 말할 때 입술을 움직이게 하기 위해, TTS service 옆의 GPU container에서 wav2vec2 기반 neural alignment model인 [Charsiu](https://github.com/lingjzhu/charsiu)를 실행합니다. 이 모델은 오디오에서 각 sound가 발생하는 시점을 추정하고, 그 sound를 viseme(입 모양)에 매핑합니다. 이를 alignment라고 합니다. 첫 번째 구현에서는 speech를 40 ms 생성할 때마다 forward pass를 실행했습니다. 즉 speaker당 초당 25회의 GPU call이 발생했고, 각각의 call은 모델이 다음에 무엇이 올지 듣기도 전에 입 모양을 예측하려 했습니다. 이는 지나치게 공격적인 방식이었고, lipsync quality도 저하시켰습니다. 이후 40 ms resolution은 유지하면서 serving pipeline을 최적화했습니다. 오디오 200 ms(5 frames)마다 GPU pass를 한 번 실행하고, 최근 오디오를 최대 3.2초까지, lookahead audio를 최대 200 ms까지 사용하도록 했습니다. 이를 통해 입술이 과거와 미래의 음성을 모두 “들을” 수 있습니다. 그런 다음 각 audio frame을 자체 viseme과 함께 client로 전송합니다. TTS system을 호스팅하는 동일한 H100 GPU에서 8개의 request를 동시에 실행했을 때, 완전히 aligned된 reply를 전달하는 시간의 중앙값은 23초에서 7.6초로 줄어 **67% 감소**했습니다. 추가 context도 도움이 되었습니다. Color의 voice recording으로 구성된 test set에서 real-time alignment와 post-hoc alignment의 일치율은 모든 speech frame에 걸쳐 **33%에서 93%로 상승**했습니다.

---

[Andi Marafioti](https://huggingface.co/andito)와 Hugging Face 팀이 풍부한 오픈 voice tool 및 model 생태계를 구축하기 위해 기울인 노력과 세심한 배려, 그리고 우리가 Color를 만들어 가는 동안 이러한 문제를 함께 고민해 준 데 대해 감사드립니다. 우리가 삶에 바라는 AI는 토요일이 중요하다는 사실을 기억하고, 여러분이 생각을 끝맺을 수 있도록 잠시 기다리며, 저녁 식사 예약과 그 밖에 삶이 던져 주는 모든 일을 처리해 줍니다. 여러분이 Color를 만나게 될 날을 기대하고 있습니다.
