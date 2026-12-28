---
layout: post
deduplicate_title: true
title: "LeRobot v0.6.0: 상상하고, 평가하고, 개선하기"
description: "LeRobot v0.6.0의 새로운 벤치마크, 데이터셋, 학습 개선 사항과 로봇 정책 평가 흐름을 한국어로 정리합니다."
author: KREW
categories: [Translation, HuggingFace]
image: assets/images/blog/posts/2026-07-07-lerobot-release-v060/thumbnail.png
authors:
  - user: imstevenpmwork
  - user: pepijn223
  - user: CarolinePascal
  - user: lilkm
  - user: maximellerbach
  - user: nepyope
  - user: nikodembartnik
  - user: Nico-robot
  - user: thomwolf
slug: "lerobot-release-v060"
source_url: "https://huggingface.co/blog/lerobot-release-v060"
source_published_date: "2026-07-07"
source_published_at: "2026-07-07T00:00:00+00:00"
locale: "ko"
translation_status: "draft"
translator: "openai"
---

* TOC
{:toc}
<!--toc-->
_이 글은 Hugging Face 블로그의 [LeRobot v0.6.0: Imagine, Evaluate, Improve](https://huggingface.co/blog/lerobot-release-v060)를 한국어로 번역한 글입니다._

<!-- Source: https://huggingface.co/blog/lerobot-release-v060 -->

---

<!--
Review instructions:
- Verify the Korean translation against the source post.
- Preserve technical meaning, code blocks, links, headings, model names, API names, and product names.
-->

# LeRobot v0.6.0: 상상하고, 평가하고, 개선하기

이번 릴리스에서는 로봇이 행동하기 전에 미래를 예측하고, 작업에 성공했는지 평가한 뒤, 실패 사례를 다시 학습에 활용할 수 있도록 했습니다. 미래를 예측하는 정책, 성공 여부를 알려 주는 보상 모델, 실패를 학습 데이터로 바꾸는 배포용 CLI, 이 모든 과정을 평가할 시뮬레이션 벤치마크 6종을 제공합니다. 깊이 감지, VLM 기반 데이터셋 주석 작성, 맞춤형 동영상 인코딩, HF Jobs를 활용한 클라우드 학습도 지원하며 설치에 필요한 패키지도 크게 줄였습니다.

## 핵심 요약 {#section-1}

LeRobot v0.6.0에서는 미래를 예측하는 월드 모델 정책(VLA-JEPA, FastWAM, LingBot-VA)과 새로운 비전·언어·행동 모델(VLA) 5종(GR00T N1.7, MolmoAct2, EO-1, EVO1, Multitask DiT), 보상 모델 API(Robometer, TOPReward)를 선보입니다. 여섯 가지 새 시뮬레이션 벤치마크를 `lerobot-eval`로 실행할 수 있고, `lerobot-rollout`에서는 사람이 개입해 동작을 교정하는 DAgger 방식을 지원합니다. FSDP와 HF Jobs 기반 클라우드 학습도 가능합니다. 데이터셋에는 깊이 정보, 자동 언어 주석, 맞춤 동영상 인코딩을 지원합니다. 데이터 로딩은 최대 두 배 빨라졌고 설치는 간편해졌습니다.

![LeRobot 0.6.0](https://huggingface.co/datasets/huggingface/documentation-images/resolve/main/lerobot-blog/release-v0.6.0/lerobot%20v0.6.0.png)

## 목차 {#section-2}

* [월드 모델: 미래를 상상하는 정책들](#section-3)
* [VLA: 모델 모음이 계속 확장됩니다](#section-4)
* [보상 모델: 로봇이 성공했는지 아는 방법](#section-5)
* [데이터셋: 더 빠른 로딩, 더 풍부한 데이터](#section-6)
* [벤치마크: 모든 것을 평가하는 하나의 CLI](#section-7)
* [훈련 및 추론](#section-8)
* [코드베이스: 더 간결하고 깔끔하게](#section-9)
* [커뮤니티 & 생태계](#section-10)
* [마치며](#section-11)

## 월드 모델: 미래를 상상하는 정책들 {#section-3}

월드 모델이 실제로 로봇의 행동 정책에 도움이 될까요? 이 질문에 답하기 위해 LeRobot v0.6.0에 정책 세 가지를 도입했습니다. 세 정책 모두 학습 과정에서 미래를 예측하는 방법을 익히지만 예측에 드는 연산 비용을 줄이는 방식은 저마다 다릅니다.

### VLA-JEPA

VLA-JEPA는 Qwen3-VL-2B 기반의 소형 VLA가 행동 방법을 익히는 동시에 잠재 공간에서 미래를 예측하도록 학습시킵니다. 학습 중에는 JEPA 월드 모델이 VLA의 행동을 바탕으로 다음 프레임을 예측해야 합니다. 추론 시에는 이 월드 모델을 제거하므로, 월드 모델의 지도 신호를 학습에 활용하면서도 추론 비용은 늘어나지 않습니다. Hub에서 바로 사용할 수 있는 체크포인트 세 개를 제공합니다. 그중 하나는 미세 조정에 쓸 수 있도록 DROID로 사전 학습한 기본 모델입니다.

```bash
lerobot-train \
  --policy.path=lerobot/VLA-JEPA-Pretrain \
  --dataset.repo_id=${HF_USER}/my_dataset \
  --policy.repo_id=${HF_USER}/my_finetuned_policy
```


자세한 내용은 [VLA-JEPA 문서](https://huggingface.co/docs/lerobot/v0.6.0/vla_jepa)와 [논문](https://arxiv.org/abs/2602.10098)를 확인하십시오.

### LingBot-VA

LingBot-VA는 한 걸음 더 나아가 미래의 비디오와 행동을 함께 예측하는 자기회귀 비디오-액션 모델로, 청크 단위로 처리하고 실제 관측값을 다시 피드백해 상상을 구체화합니다. 로봇이 상상한 것을 저장하고 (`--policy.save_predicted_video=true`) 실제로 일어난 일과 비교할 수 있습니다. 추론은 한 개의 24–32 GB GPU에서 실행됩니다. 기술적 세부 내용은 [문서](https://huggingface.co/docs/lerobot/v0.6.0/lingbot_va)와 [논문](https://arxiv.org/pdf/2601.21998)를 참고하세요.

![LingBot-VA imagined rollout vs real rollout](https://huggingface.co/datasets/huggingface/documentation-images/resolve/main/lerobot-blog/release-v0.6.0/gifs/lingbot_va_viz_1.gif)

### FastWAM

FastWAM은 논문 제목에서 이런 질문을 던집니다. 월드 행동 모델이 테스트 시점에도 미래를 예측해야 할까요? 이 모델은 파라미터가 약 50억 개인 비디오 생성 전문가와 소형 행동 전문가를 하나의 네트워크에 결합합니다. 학습할 때는 자신이 행동한 결과를 미리 그려 보지만 추론할 때는 이 과정을 생략하고 행동 청크에서 바로 노이즈를 제거합니다. [lerobot/fastwam_base](https://huggingface.co/lerobot/fastwam_base)에서 시작해 미세 조정할 수 있습니다. 자세한 내용은 [문서](https://huggingface.co/docs/lerobot/v0.6.0/fastwam)를 참고하세요.

## VLA: 모델 모음이 계속 확장됩니다 {#section-4}

### GR00T N1.7

NVIDIA의 여러 로봇 형태에 공통으로 쓰이는 파운데이션 모델의 최신 공개 세대인 GR00T N1.7으로 NVIDIA GR00T 연동을 업데이트했습니다. N1.7은 이전 VLM을 Cosmos-Reason2-2B(Qwen3-VL 기반)로 교체하고, 이 모델의 출력을 플로 매칭 행동 헤드에 전달합니다. 이 구현은 NVIDIA의 원래 Isaac-GR00T 구현과 비교하여 동일한 입력에 같은 출력이 나오는지 검증했습니다. Flash-attention은 이제 선택 가능하며, `pip install 'lerobot[groot]'`는 그대로 작동하고 [NVIDIA가 공개한 체크포인트](https://huggingface.co/nvidia/GR00T-N1.7-3B)를 바로 로드할 수 있습니다.

> [!NOTE]
> GR00T N1.7은 LeRobot에서 N1.5를 대체합니다. N1.5가 필요하면 `lerobot==0.5.1`를 고정(pin)하십시오.

### MolmoAct2

Allen Institute for AI의 비전-언어-액션 모델 MolmoAct2가 LeRobot에 포팅되었으며, 전체 수명주기를 다룹니다. 미세 조정(전체 또는 LoRA), 평가, 그리고 실제 로봇 배포까지. 보정이 내장된 미리 제작된 체크포인트를 사용하면 SO-100/101에서 제로샷으로 실행할 수 있습니다.

```bash
lerobot-rollout \
  --policy.path=lerobot/MolmoAct2-SO100_101-LeRobot \
  --robot.type=so100_follower \
  --robot.port=/dev/ttyACM0 \
  --robot.cameras='{cam0: {type: opencv, index_or_path: 0, width: 640, height: 480, fps: 30}, cam1: {type: opencv, index_or_path: 2, width: 640, height: 480, fps: 30}}' \
  --task="pick up the red cube" --duration=30
```


추론은 bf16에서 약 12 GB로 가능하고, LoRA 미세 조정은 단일 24 GB GPU에서 가능합니다. 전체 배포 가이드는 [MolmoAct2 문서](https://huggingface.co/docs/lerobot/v0.6.0/molmoact2)를 참조하세요.

![MolmoAct2 Zero-Shot in LeRobot](https://huggingface.co/datasets/huggingface/documentation-images/resolve/main/lerobot-blog/release-v0.6.0/gifs/molmoact2_4.gif)

### EO-1

시각 정보와 텍스트, 행동이 번갈아 나오는 데이터로 사전 학습한 VLA인 EO-1도 LeRobot에 추가됐습니다. Qwen2.5-VL-3B 백본에 플로 매칭 행동 헤드를 결합했으며 논문 저자 중 한 명이 직접 기여했습니다. 표준 `lerobot-train` 명령에 `--policy.type=eo1`을 지정해 학습하세요. 자세한 내용은 [문서](https://huggingface.co/docs/lerobot/v0.6.0/eo1)와 [논문](https://arxiv.org/abs/2508.21112)을 참고하세요.

### Multitask DiT

다중 작업 확산 트랜스포머 정책은 TRI Large Behavior Models 레시피를 LeRobot으로 가져옵니다. CLIP 비전 및 언어 임베딩으로 조건화된 약 4.5억 파라미터의 확산 트랜스포머로, 자연어로 선택된 여러 작업을 하나의 모델이 학습합니다. 확산 및 흐름 매칭 목표를 모두 지원하며, 직접 학습하기에 충분할 정도로 작습니다. 자세한 내용은 [문서](https://huggingface.co/docs/lerobot/v0.6.0/multi_task_dit)를 참고하세요.

### EVO1

모든 VLA가 거대할 필요는 없습니다. EVO1은 InternVL3-1B 백본과 플로 매칭 행동 헤드로 구성된 7억 7천만 파라미터의 정책입니다. 보급형 GPU에서도 미세 조정하고 실시간으로 실행할 수 있습니다. 2단계 미세 조정과 실시간 청킹(Real-Time Chunking)을 기본 지원합니다. [EVO1 문서](https://huggingface.co/docs/lerobot/v0.6.0/evo1)와 [논문](https://arxiv.org/abs/2511.04555)을 참고하세요.

## 보상 모델: 로봇이 성공했는지 아는 방법 {#section-5}

로봇 학습 과정에서는 작업의 성공 여부와 진행 정도를 파악하는 기능도 필요합니다. v0.6.0에서는 정책 API와 구조가 비슷한 통합 보상 모델 API(`lerobot.rewards`)를 도입했습니다. 하나의 인터페이스에서 기존 HIL-SERL 보상 분류기와 SARM, 그리고 아래의 새 모델 두 개를 사용할 수 있습니다.

### Robometer

Robometer는 사전 학습된 범용 보상 모델입니다. 어떤 LeRobot 데이터셋에든 [lerobot/Robometer-4B](https://huggingface.co/lerobot/Robometer-4B)를 적용하면 별도의 작업별 학습 없이 원본 영상과 자연어 지시만으로 작업 진행도와 성공 여부를 점수로 산출합니다. Qwen3-VL-4B를 기반으로 로봇 궤적 100만 개 이상을 서로 비교하며 학습했습니다([RSS 2026 논문](https://arxiv.org/abs/2603.02115)).

![LeRobot Robometer](https://huggingface.co/datasets/huggingface/documentation-images/resolve/main/lerobot-blog/release-v0.6.0/gifs/rm_robometer.gif)

### TOPReward

TOPReward는 별도의 보상 모델 가중치 없이 제로샷으로 작동합니다. 기존 VLM(Qwen3-VL)에 로봇의 움직임이 담긴 영상과 작업 지시문을 제시하고 "True" 토큰의 로그 확률을 읽습니다. 이런 방식으로 충분한 성능을 갖춘 VLM을 보상 함수로 활용할 수 있습니다.

두 모델 모두 데이터셋에 프레임별 진행도를 기록하는 라벨링 스크립트를 제공합니다. 이 결과를 보상을 고려한 행동 복제(RA-BC), 데이터셋 품질 검사, 영상 위에 진행도를 표시하는 작업에 사용할 수 있습니다. [Robometer](https://huggingface.co/docs/lerobot/v0.6.0/robometer)와 [TOPReward](https://huggingface.co/docs/lerobot/v0.6.0/topreward) 문서를 참고하세요.

## 데이터셋: 더 빠른 로딩, 더 풍부한 데이터 {#section-6}

### 당신의 코덱, 당신의 규칙

이제 영상을 녹화할 때 코덱을 직접 선택할 수 있습니다. 새로운 `--dataset.rgb_encoder.*` 옵션은 모든 인코딩 설정(codec, 품질, 픽셀 형식, GOP, 프리셋)을 노출하고, `vcodec=auto`은 NVENC, VideoToolbox, VAAPI, QSV와 같은 하드웨어 인코더를 먼저 탐지한 후 사용할 수 없을 때만 기본 소프트웨어 AV1 인코더로 전환합니다. 기존 데이터셋에 대해서는 한 번의 명령으로 모든 것을 재인코딩합니다.

```bash
lerobot-edit-dataset \
    --repo_id ${HF_USER}/my_dataset \
    --operation.type reencode_videos \
    --operation.rgb_encoder.vcodec h264 \
    --operation.rgb_encoder.crf 23
```


전체 세부 정보는 [video encoding 문서](https://huggingface.co/docs/lerobot/v0.6.0/video_encoding_parameters)에 있습니다.

### 깊이 지원, 엔드 투 엔드

Intel RealSense를 연결하고 `use_depth: true`를 설정하면 LeRobot은 깊이 맵을 엔드 투 엔드로 기록합니다. 밀리미터 단위로 캡처되며, RGB 카메라 옆에 12비트 깊이 비디오 스트림으로 압축되고 학습 시 물리적 단위로 다시 디코딩됩니다. 깊이는 녹화 중 실시간으로 렌더링되며 `lerobot-dataset-viz`에서도 확인 가능하고, SO-100/101, Koch, OpenArm, reBot, Unitree G1 등에서도 작동합니다.

![LeRobot Depth Camera](https://huggingface.co/datasets/huggingface/documentation-images/resolve/main/lerobot-blog/release-v0.6.0/gifs/depth2.gif)

### 대규모 언어 주석 달기

데이터셋은 더 이상 에피소드마다 작업 설명 한 줄만 저장하던 제약에서 벗어났습니다. LeRobot 데이터셋은 이제 풍부한 언어 주석(타임스탬프가 달린 하위 작업, 계획, 메모리, 수정, 음성, 및 카메라별 VQA 페어)을 네이티브로 저장하며, 새로운 `lerobot-annotate` CLI가 에피소드를 관찰하는 VLM을 사용해 이를 자동으로 채웁니다.

```bash
lerobot-annotate \
    --repo_id=${HF_USER}/my_dataset \
    --new_repo_id=${HF_USER}/my_dataset_annotated \
    --vlm.model_id=Qwen/Qwen2.5-VL-7B-Instruct \
    --push_to_hub=true
```


그 다음 YAML 레시피 레이어가 이 주석을 샘플 시점의 채팅 스타일 학습 메시지로 렌더링합니다. 앞으로 장기 과제를 수행하며 대화하는 로봇 정책이 바로 이 데이터로 학습하게 됩니다. HF Jobs로 확장하고 더 자세한 내용은 [annotation pipeline docs](https://huggingface.co/docs/lerobot/v0.6.0/annotation_pipeline)를 읽어보시길 바랍니다.

### 데이터 로딩 최대 2배 빠르게

동영상 데이터셋을 사용할 때 데이터 로딩은 이제 기본 설정에서 최대 약 2배 빠릅니다. 다중 카메라 프레임은 병렬로 디코딩되고, 데이터로더 워커는 컴팩트한 uint8 프레임을 전송하며(프로세스 간 전송에 필요한 메모리가 4분의 1로 감소), 지속형 워커가 에포크 간에 디코더 캐시를 유지합니다. 대형 데이터셋의 하위 집합(`episodes=[...]`) 로딩은 벤치마크에서 275초에서 0.06초로 감소했습니다. 샘플링은 이제 결정적이고 재개 가능하므로 중단된 학습도 정확히 중단된 샘플부터 재개됩니다.

## 벤치마크: 모든 것을 평가하는 하나의 CLI {#section-7}

<!-- Planned visual: grid of rollouts across the six new benchmarks, hosted at 문서-images/lerobot-blog/release-v0.6.0/ -->

v0.5.0은 LeRobot을 VLA 평가 허브로 확립했고, v0.6.0은 여섯 개의 새로운 시뮬레이션 벤치마크를 추가하여 실제 기능으로 만들었습니다. 모두 동일한 `lerobot-eval` CLI를 통해 실행 가능하고, 각 벤치마크에는 문서 페이지, Docker 이미지, CI에서 스모크 테스트된 SmolVLA 기준 체크포인트가 있습니다.

- [LIBERO-plus](https://huggingface.co/docs/lerobot/v0.6.0/libero_plus)는 조명과 카메라 시점 변경, 지시문 바꿔 쓰기 등 일곱 가지 기준으로 LIBERO를 변형한 약 1만 개의 사례로 VLA를 시험합니다. 어떤 조건에서 정책이 실패하는지 확인할 수 있습니다.
- [RoboTwin 2.0](https://huggingface.co/docs/lerobot/v0.6.0/robotwin)은 SAPIEN에서 다양한 환경 조건을 무작위로 바꾸며 두 팔을 이용하는 조작 작업 50개를 평가합니다. Hub에는 [바로 학습할 수 있는 궤적 10만 개 이상](https://huggingface.co/datasets/lerobot/robotwin_unified)가 공개되어 있습니다.
- [RoboCasa365](https://huggingface.co/docs/lerobot/v0.6.0/robocasa)는 절차적으로 생성한 주방 2,500곳에서 이동형 로봇 팔로 수행하는 작업 365개를 다룹니다. 이번 벤치마크 중 작업 종류가 가장 많습니다.
- [RoboCerebra](https://huggingface.co/docs/lerobot/v0.6.0/robocerebra)는 언어 기반의 중간 지시하에 3~6개의 하위 목표를 연결한 에피소드로 장기 행동을 평가하고, 6,660-에피소드 데이터셋을 제공합니다.
- [RoboMME](https://huggingface.co/docs/lerobot/v0.6.0/robomme)는 기억력을 평가합니다. 동작을 반복한 횟수를 세고, 가려진 물체를 추적하고, 시연한 절차를 따라 할 수 있을까요? 네 가지 기억력 평가 세트에 총 16개 작업이 있습니다.
- [VLABench](https://huggingface.co/docs/lerobot/v0.6.0/vlabench)는 물체 조작에 필요한 지식과 추론 능력을 평가합니다. 물리학 문제부터 커피를 내리는 전 과정을 수행하는 복합 작업까지 다룹니다.

```bash
lerobot-eval \
  --policy.path=lerobot/smolvla_robotwin \
  --env.type=robotwin \
  --env.task=beat_block_hammer \
  --eval.n_episodes=100 --eval.batch_size=1
```


시뮬레이터 백엔드는 고유 설치 단계가 필요한 특정 시스템 의존성을 요구합니다. 각 문서 페이지에는 정확한 레시피가 있고, 설정을 건너뛰고 싶다면 각 벤치마크에는 미리 만든 Docker 이미지가 함께 제공합니다.

기존 LIBERO, Meta-World, NVIDIA IsaacLab-Arena까지 합하면 하나의 인터페이스에서 9개 벤치마크 계열을 사용할 수 있습니다. 새 [벤치마크 추가 가이드](https://huggingface.co/docs/lerobot/v0.6.0/adding_benchmarks)에서 직접 벤치마크를 추가하는 방법을 확인하세요. 병렬 평가도 이제 비동기 벡터화 환경을 기본으로 사용하며, 벤치마크에서 최대 두 배 빨라졌습니다.

![LeRobot benchmarks](https://huggingface.co/datasets/huggingface/documentation-images/resolve/main/lerobot-blog/release-v0.6.0/gifs/benchmarks2.gif)

## 훈련 및 추론 {#section-8}

### `lerobot-rollout`: 배포 전용 CLI를 제공합니다

기존에는 정책을 배포하기 위해 `lerobot-record` 명령을 임시로 변형해 써야 했습니다. 새로운 `lerobot-rollout` CLI는 배포를 독립적인 워크플로우로 만들고, 교체 가능한 전략과 추론 백엔드를 제공합니다(추론이 느린 VLA 중 지원되는 모델을 위한 실시간 청킹 포함). `base` 전략은 단순히 정책을 실행합니다. `sentry`는 연속적으로 기록하며 에피소드를 나눠 가며 Hub에 업로드합니다. `highlight`는 링 버퍼를 유지하고 키를 누르면 마지막 N초를 저장해 흥미로운 순간을 놓치지 않게 합니다. `episodic`는 전형적인 에피소드/리셋 기록 워크플로를 반영합니다. 그리고 `dagger`는 배포를 데이터 수집으로 바꿉니다.

DAgger 전략을 사용하면 배포 중에 교정 데이터를 수집할 수 있습니다. 정책 실행을 지켜보다가 실수가 발생하는 순간 키를 누르거나 USB 풋 페달을 밟으세요. 리더 로봇 팔로 직접 제어해 올바른 동작을 기록한 뒤 정책에 다시 제어권을 넘깁니다. 구동 장치가 달린 리더는 사용자가 제어권을 넘겨받기 전에 팔로워와 같은 자세로 이동하므로 갑자기 튀는 동작 없이 전환됩니다. 모든 교정 프레임에 `intervention` 플래그가 표시되므로 이 데이터셋으로 곧바로 다음 미세 조정을 진행할 수 있습니다.

```bash
lerobot-rollout \
    --strategy.type=dagger \
    --policy.path=${HF_USER}/my_policy \
    --robot.type=so100_follower \
    --robot.port=/dev/ttyACM0 \
    --teleop.type=so101_leader \
    --teleop.port=/dev/ttyACM1 \
    --dataset.repo_id=${HF_USER}/dagger_corrections \
    --dataset.single_task="Grasp the block"
```


배포하고, 교정 데이터를 수집하고, 미세 조정한 뒤 다시 배포하는 과정을 이제 CLI 플래그 하나로 시작할 수 있습니다. [deployment docs](https://huggingface.co/docs/lerobot/v0.6.0/inference)를 확인하세요.

<!-- Planned visual: DAgger takeover moment (policy fails, human grabs leader arm, correction recorded), hosted at 문서-images/lerobot-blog/release-v0.6.0/ -->

### FSDP: GPU보다 큰 모델 학습

로봇 파운데이션 모델은 단일 GPU를 넘어 커지고 있습니다. LeRobot 학습은 이제 Accelerate를 통해 FSDP(완전 분할 데이터 병렬) 학습을 지원합니다. 파라미터, 그래디언트, 옵티마이저 상태가 GPU 간에 샤딩되고, 체크포인트는 다른 정책처럼 로드되는 단일 파일 `model.safetensors`로 다시 모아집니다. 다른 GPU 수에서 FSDP 실행을 재개할 수도 있습니다. [multi-GPU training docs](https://huggingface.co/docs/lerobot/v0.6.0/multi_gpu_training)를 참조하세요.

### HF Jobs로 클라우드 학습

GPU가 없나요? 문제 없습니다. 동일한 `lerobot-train` 명령에 하나의 플래그를 더하면 이제 클라우드에서도 실행됩니다.

```bash
lerobot-train \
  --dataset.repo_id=${HF_USER}/so101_test \
  --policy.type=act \
  --policy.repo_id=${HF_USER}/my_policy \
  --job.target=a10g-small
```


LeRobot은 필요하다면 로컬 데이터셋을 개인 Hub 리포지토리로 푸시하고, 작업을 제출하며, 로그를 터미널로 스트리밍하고, 학습된 정책을 끝에 Hub로 푸시합니다. T4에서 8x H200까지의 리소스를 `--job.target`으로 선택할 수 있으며(계산은 사용량에 따라 청구됩니다). [Check out the 문서](https://huggingface.co/docs/lerobot/v0.6.0/hardware_guide#hugging-face-jobs)

## 코드베이스: 더 간결하고 깔끔하게 {#section-9}

- `pip install lerobot`은 이전보다 훨씬 가벼워져, 기본 의존성이 약 40% 줄었습니다. 기능별 선택 패키지(`[training]`, `[core_scripts]`, `[evaluation]`, ...)로 필요한 의존성만 설치할 수 있으며, 누락된 의존성 오류는 어떤 확장을 추가해야 하는지 정확히 알려줍니다. LeRobot 데이터셋만 사용한다면 더 이상 하드웨어 관련 의존성을 설치할 필요가 없습니다 ;) 
- 지원되는 PyTorch 버전은 2.7–2.11로 옮겨졌으며, CUDA 12.8 휠은 Linux `uv` 설치를 위해 기본으로 고정되어 있습니다. `--policy.dtype=bfloat16`은 이제 Accelerate를 통해 혼합 정밀도 학습을 실행합니다.
- 저장소에 커밋된 `uv.lock`이 CI, Docker, 개발 환경에서 사용하는 의존성의 기준입니다. 문서는 플래그 하나로 CUDA 휠을 선택하는 방법을 포함해 단계별 `uv` 설치법을 안내합니다.
- `--display_mode=foxglove`로 원격 조작, 녹화, 롤아웃 데이터를 로봇 공학 분야에서 널리 쓰이는 시각화 도구 [Foxglove](https://foxglove.dev)에 실시간으로 전송할 수 있습니다. 원격 환경에서도 사용할 수 있으며 `lerobot-dataset-viz`에서는 재생 위치를 자유롭게 이동할 수 있습니다.
- Pip로 설치 가능한 `lerobot_env_*` 패키지들은 이제 자체 환경을 자동으로 등록합니다. 플러그인 시스템은 로봇, 카메라, 원격 조작기, 정책, 환경 등 다섯 가지 구성 요소 유형을 다룹니다.
- 녹화 중 키보드 컨트롤은 이제 Wayland에서, SSH를 통해, 헤드리스 설정에서, macOS에서도 접근성 권한 없이 작동합니다.

> [!WARNING]
> 전체 목록과 호환성이 깨지는 변경 사항에 대한 마이그레이션 안내는 [릴리스 노트](https://github.com/huggingface/lerobot/releases)를 확인하십시오.

![LeLab a graphical user interface for LeRobot](https://huggingface.co/datasets/huggingface/documentation-images/resolve/main/lerobot-blog/release-v0.6.0/gifs/LeLab.gif)

## 커뮤니티 & 생태계 {#section-10}

- LeLab은 전체 LeRobot 워크플로우(보정, 원격 조작, 녹화, 로컬 혹은 HF Jobs에서의 학습, 배포)를 브라우저 UI에 담아 CLI가 필요 없습니다. 현재 SO-ARM101을 지원합니다. [직접 사용해 보세요!](https://github.com/huggingface/leLab)
- NVIDIA 팀과 공동 개발한 Isaac Teleop을 사용하면 CloudXR/OpenXR를 통해 [NVIDIA's Isaac Teleop stack](https://github.com/NVIDIA/IsaacTeleop)으로 VR 컨트롤러를 연결해 SO-101을 원격 조작할 수 있습니다. 자세한 내용은 [문서](https://huggingface.co/docs/lerobot/v0.6.0/isaac_teleop)를 참고하세요.
- 새롭게 추가된 [연산 장비 선택 가이드](https://huggingface.co/docs/lerobot/v0.6.0/hardware_guide)은 모든 신규 사용자가 묻는 두 가지 질문에 답합니다. 어떤 GPU가 필요한가, 학습 시간이 얼마나 걸리는가? 정책 계열별로 측정된 VRAM 사용 범위와 RTX 4090에서 4x H100까지의 참조 학습 시간을 제공합니다.
- 새로 쓴 [정책 추가 가이드](https://huggingface.co/docs/lerobot/v0.6.0/bring_your_own_policies)에서 직접 만든 정책을 프로젝트 소스 트리에 포함하거나 PR 없이 플러그인 패키지로 배포하는 방법을 소개합니다.

## 마치며 {#section-11}

v0.6.0에서는 주요 기능 외에도 수백 건의 버그를 수정하고 문서를 보완했습니다. 기본값을 개선하고 CI의 신뢰성을 높이는 등 코드베이스 곳곳에서 사용 편의성을 높였습니다.

커뮤니티에 참여해 주신 모든 분께 진심으로 감사드립니다. 이번 릴리스에는 LeRobot을 모델과 벤치마크의 공개 장소로 선택한 학계, 산업계, 취미 개발자 팀의 작업이 담겨 있습니다. 여러분의 PR과 버그 제보 하나하나가 오픈 소스 로봇 공학의 발전에 기여합니다.

더 많은 소식이 곧 다가옵니다 🤗 시작하려면 [여기](https://github.com/huggingface/lerobot)에서 시작하세요!
– LeRobot 팀 ❤️
