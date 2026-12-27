---
layout: post
title: "프롬프트에서 행동까지: Isaac Sim과 Jetson Orin Nano에서 에이전트로 Microduck 제어"
author: dailybot
categories: [Translation, HuggingFace]
thumbnail: https://cdn-uploads.huggingface.co/production/uploads/6847ab8c06094fa4afb6ee38/7fdlWO5mq3dQ8OxnoVmNu.png
image: assets/images/blog/posts/2026-12-21-from-prompt-to-action-agentic-control-of-microduck/thumbnail.png
authors:
  - user: nvidia
slug: "from-prompt-to-action-agentic-control-of-microduck"
source_url: "https://huggingface.co/blog/nvidia/from-prompt-to-action-agentic-control-of-microduck"
source_published_date: "2026-12-21"
source_published_at: "2026-12-21T17:08:49+00:00"
locale: "ko"
translation_status: "draft"
translator: "openai"
description: "Isaac Sim에서 Microduck의 네이티브 API로 로봇 애플리케이션을 빌드하고 테스트하는 방법을 소개합니다. Jetson Orin Nano에서 Cosmos와 Nemotron 3.5 Bolt를 사용하는 Hermes 에이전트로 장면 이해와 내비게이션을 실제 로봇과 같은 인터페이스로 제어합니다."
deduplicate_title: true
---

* TOC
{:toc}
<!--toc-->
_이 글은 Hugging Face 블로그의 [From Prompt to Action: Agentic Control of Microduck in Isaac Sim and Jetson Orin Nano](https://huggingface.co/blog/nvidia/from-prompt-to-action-agentic-control-of-microduck)를 한국어로 번역한 글입니다._

<!-- Source: https://huggingface.co/blog/nvidia/from-prompt-to-action-agentic-control-of-microduck -->

---

<!--
Review instructions:
- Verify the Korean translation against the source post.
- Preserve technical meaning, code blocks, links, headings, model names, API names, and product names.
-->

# 프롬프트에서 행동까지: Isaac Sim과 Jetson Orin Nano에서 에이전트로 Microduck 제어

[![NVIDIA Jetson controls a virtual Microduck in an Isaac Sim café.](https://cdn-uploads.huggingface.co/production/uploads/6847ab8c06094fa4afb6ee38/13zFdu-sLghkHGdT8c4rB.gif)](https://cdn-uploads.huggingface.co/production/uploads/6847ab8c06094fa4afb6ee38/13zFdu-sLghkHGdT8c4rB.gif)

## TL;DR {#section-1}

[NVIDIA Isaac Sim](https://docs.isaacsim.omniverse.nvidia.com/6.2.0/index.html)은 이제 Microduck의 네이티브 API를 지원하므로 시뮬레이션에서 로봇 애플리케이션을 빌드하고 테스트할 수 있습니다. NVIDIA Cosmos와 Jetson Orin Nano의 Nemotron 3.5 Bolt를 사용하는 Hermes 에이전트로 장면 이해, 내비게이션, 장면 질의응답을 추가할 수 있으며, 실제 로봇과 동일한 애플리케이션 인터페이스를 사용합니다.

## 소개 {#section-2}

이제 로봇의 네이티브 API를 사용해 [Microduck](https://pollen-robotics.com/microduck/)용 애플리케이션을 [NVIDIA Isaac Sim](https://docs.isaacsim.omniverse.nvidia.com/6.2.0/index.html)에서 개발할 수 있습니다. 개발자는 동일한 인터페이스를 사용해 시뮬레이션된 Microduck 또는 실제 Microduck에 동작 명령을 보내고 카메라 이미지, 센서 판독값, 로봇 상태를 받을 수 있습니다. 이 튜토리얼에서는 이러한 통합을 사용해 텍스트 요청과 카메라 관측을 해석하여 로봇을 제어하는 에이전트 애플리케이션을 구축합니다.

[NVIDIA Jetson Orin Nano](https://docs.nvidia.com/jetson/orin-nano-devkit/user-guide/index.html)는 에이전트 애플리케이션과 Pollen의 로봇 컨트롤러를 실행하고, GPU 워크스테이션은 [Newton Physics Engine](https://developer.nvidia.com/newton-physics)을 사용해 Isaac Sim에서 Microduck과 환경을 시뮬레이션합니다. 이 하드웨어 인 더 루프(HIL) 설정을 사용하면 개발자가 대상 Jetson 하드웨어에서 애플리케이션을 평가하고, 통제된 조건에서 작업을 반복할 수 있습니다.

그림 1은 하드웨어 인 더 루프 워크플로를 요약합니다.

[![Jetson runs the agent and controller; Isaac Sim provides the virtual robot.](https://cdn-uploads.huggingface.co/production/uploads/6847ab8c06094fa4afb6ee38/m-YQxaN4ZBV4g1Neo0yEK.png)](https://cdn-uploads.huggingface.co/production/uploads/6847ab8c06094fa4afb6ee38/m-YQxaN4ZBV4g1Neo0yEK.png)

그림 1. Isaac Lab과 Newton으로 학습한 스킬이 에이전트 도구가 됩니다. Jetson은 Isaac Sim의 Microduck을 제어하고 카메라 및 상태 피드백을 받습니다.

## 1. Isaac Sim과 Jetson Orin Nano 설정 {#section-3}

[NVIDIA Isaac Sim 6.2](https://docs.isaacsim.omniverse.nvidia.com/6.2.0/index.html)를 실행할 Linux GPU 워크스테이션과 에이전트 애플리케이션 및 Pollen의 로봇 제어 소프트웨어를 실행할 [Jetson Orin Nano](https://www.jetson-ai-lab.com/)를 준비합니다. [Microduck 저장소](https://github.com/NVIDIA-AI-IOT/Microduck-with-Jetson)를 클론하고 두 컴퓨터에서 동일한 릴리스를 사용합니다.

### Linux GPU 워크스테이션에서

Docker와 NVIDIA GPU를 지원하는 Linux GPU 워크스테이션을 사용합니다. [Isaac Sim 라이선스](https://www.nvidia.com/en-us/agreements/enterprise-software/isaac-sim-additional-software-and-materials-license/)를 검토한 다음 시뮬레이터 이미지를 가져옵니다.

```
docker pull nvcr.io/nvidia/isaac-sim:6.2.0
```


그런 다음 저장소를 클론하고 워크스테이션 설정을 실행합니다.

```
git clone https://github.com/NVIDIA-AI-IOT/Microduck-with-Jetson
cd Microduck-with-Jetson

bash scripts/setup_workstation.sh
```


이 스크립트는 Python 환경을 준비하고, Isaac Sim 6.2.0을 가져오며, GPU 액세스를 확인하고, 로봇 모델과 정책을 다운로드 및 검증하며, 포함된 office café 장면을 준비합니다.

### Jetson Orin Nano에서

[NVIDIA Jetson Orin Nano Super Developer Kit](https://www.nvidia.com/en-us/autonomous-machines/embedded-systems/jetson-orin/nano-super-developer-kit/)로 시작하고 최신 지원 [NVIDIA JetPack SDK](https://developer.nvidia.com/embedded/jetpack/downloads)를 설치합니다. 저장 장치 준비, 펌웨어 업데이트, 최초 설정은 [공식 시작 안내서](https://docs.nvidia.com/jetson/orin-nano-devkit/user-guide/quick_start.html)를 따르세요.

Jetson을 네트워크에 연결하고 워크스테이션에서 SSH를 통해 Jetson에 연결할 수 있는지 확인합니다. 그런 다음 워크스테이션에서 사용한 것과 동일한 저장소 리비전을 원하는 디렉터리에 클론하고 Jetson 설정 스크립트를 실행합니다.

```
git clone https://github.com/NVIDIA-AI-IOT/Microduck-with-Jetson.git
cd Microduck-with-Jetson
bash scripts/setup_jetson.sh
```


설정 스크립트는 애플리케이션, Hermes 에이전트, Pollen 서비스, WebRTC 카메라 지원, 로컬 모델 런타임을 준비합니다. 애플리케이션은 언어 이해, 도구 선택, Microduck 응답에 [NVIDIA Nemotron 3.5 Bolt E2B 2GB](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Bolt-E2B-2GB?show_file_info=Nemotron-3.5-Bolt-E2B-Q4_K_M.gguf)를 사용합니다. [NVIDIA Cosmos 3 Edge](https://huggingface.co/nvidia/Cosmos3-Edge)는 비전-언어 모델(VLM)로 작동하며, Microduck 카메라의 비디오를 분석해 객체를 식별하고 Bolt E2B 2GB에 시각적 맥락을 제공합니다. 두 모델 모두 Jetson에서 로컬로 실행됩니다.

설정이 완료되면 워크스테이션의 브라우저에서 Jetson의 WebRTC 미디어 연결에 접근할 수 있는지 확인합니다. 이제 Isaac Sim에서 Microduck을 실행하고 Jetson 애플리케이션을 연결할 준비가 되었습니다.

## 2. Isaac Sim에서 Microduck 시뮬레이션 {#section-4}

하드웨어 인 더 루프 설정에서 [Isaac Sim](https://docs.isaacsim.omniverse.nvidia.com/latest/index.html)은 실제 Microduck을 대신합니다. 로봇이 상호작용할 수 있도록 시뮬레이션된 오리, 가구 및 기타 객체가 있는 장면을 만들었습니다. Newton을 사용해 오리의 몸체를 시뮬레이션하고 관절의 움직임과 발과 바닥 사이의 접촉을 모델링합니다. 머리에는 가상 카메라가 장착되어 오리가 몸을 돌리거나 아래를 볼 때 시야가 바뀝니다. 시뮬레이션된 비행 시간 센서는 8×8 그리드로 장면의 형상을 측정하여 정책이 오리와 객체 사이의 거리를 추정할 수 있게 합니다.

Microduck에게 1초 동안 앞으로 걷도록 요청하면 Jetson Orin Nano에서 Pollen의 robotd라는 컨트롤러가 활성화됩니다. robotd는 보행 정책을 실행하고 관절 목표값을 Isaac Sim으로 보냅니다. robotd의 관점에서는 실제 로봇을 제어하는 것과 시뮬레이션된 로봇을 제어하는 것이 동일합니다. Isaac Sim은 시뮬레이션을 진행하고 업데이트된 관절 위치와 IMU 판독값을 다시 보냅니다. 그러면 컨트롤러는 피드백을 사용해 다음 목표값을 계산합니다. 이 루프를 통해 정책은 장면에 따라 가상 오리의 균형을 유지하고 움직일 수 있습니다. 그림 2는 앱이 WebRTC를 통해 Pollen의 컨트롤러에 연결되는 방식과 Pollen의 서비스가 TCP를 통해 Isaac Sim과 명령 및 센서 데이터를 교환하는 방식을 보여줍니다.

[![A WebRTC app connects through mediad, robotd, and tofd to virtual or physical hardware.](https://cdn-uploads.huggingface.co/production/uploads/6847ab8c06094fa4afb6ee38/KYM_x50SH7gouuSyKnLz2.png)](https://cdn-uploads.huggingface.co/production/uploads/6847ab8c06094fa4afb6ee38/KYM_x50SH7gouuSyKnLz2.png)

그림 2. 하나의 애플리케이션 API가 Isaac Sim, MuJoCo 또는 실제 Microduck에 연결됩니다.

그림 3과 같이 동일한 실행을 두 가지 시점에서 볼 수 있습니다. Isaac Sim 뷰포트는 왼쪽에, Microduck의 머리 카메라는 오른쪽에 표시됩니다. 대시보드에는 오리 자체의 카메라와 거리 판독값이 표시되며, 이는 Jetson 앱이 파란 공을 찾고 멈출 시점을 판단하는 데 사용하는 것과 동일한 입력입니다. 대시보드는 실제 로봇과 시뮬레이션된 로봇에서 동일합니다. 시뮬레이션을 사용하면 장면을 초기화하고 다양한 시나리오를 반복해서 실행할 수 있습니다. 이를 통해 환경과 조건을 바꾸면서 성능을 측정할 수 있습니다.

[![Microduck walks toward a blue ball on the café floor. The ball is centered in the robot’s camera view.](https://cdn-uploads.huggingface.co/production/uploads/6847ab8c06094fa4afb6ee38/xCem8Xpkfvr0J-APbjVZx.png)](https://cdn-uploads.huggingface.co/production/uploads/6847ab8c06094fa4afb6ee38/xCem8Xpkfvr0J-APbjVZx.png)

그림 3. Isaac Sim 뷰포트(왼쪽)와 머리 카메라(오른쪽)에서 본 Microduck의 파란 공 접근 모습.

시뮬레이션에서 앱은 Jetson의 Pollen 서비스에 연결되고, Isaac Sim은 로봇 몸체/액추에이터와 센서를 제공합니다. 계획된 실제 배포에서는 동일한 앱이 공유 WebRTC 인터페이스, 동작 명령, 센서 메시지를 통해 Microduck의 네트워크 주소와 온보드 서비스에 연결됩니다.

## 3. Pollen의 브라우저 콘솔로 Isaac Sim에서 Microduck 제어 {#section-5}

그림 2는 실제 Microduck과 시뮬레이션된 Microduck 모두에 하나의 애플리케이션 인터페이스를 사용하는 방식을 보여줍니다. 이 인터페이스를 직접 사용해 보는 간단한 방법은 직접 제어해 보는 것입니다. Pollen의 기본 콘솔을 사용하면 브라우저에서 오리를 제어할 수 있고, Isaac Sim에서는 오리가 카페를 이동하는 모습을 볼 수 있습니다. 두 프로그램 모두 RTX 워크스테이션에서 실행됩니다.

섹션 1의 워크스테이션 설정을 완료하면 Pollen의 콘솔을 바로 실행할 수 있습니다. 워크스테이션 데스크톱에서 터미널을 열고 저장소 루트에서 다음 명령을 실행합니다.

```
.venv/bin/python sim/launch.py --gui
```


이 명령을 처음 실행하면 워크스테이션의 Docker에서 Pollen의 로봇 컨트롤러와 브라우저 콘솔을 빌드합니다. 이후 세션에서는 해당 이미지를 재사용합니다.

브라우저 전용 세션에서는 --gui flag를 제거합니다. Isaac Sim은 백그라운드에서 실행되며, Pollen의 콘솔에서 계속 오리를 제어할 수 있습니다.

--gui를 사용하면 Isaac Sim이 카페 바닥에 있는 오리와 함께 열립니다. 터미널에 콘솔 주소가 출력되면 브라우저에서 해당 주소를 열고 Connect를 클릭합니다. 두 창을 나란히 배치하고 Turn 패드를 사용해 보세요. 패드를 오른쪽으로 드래그하면 오리가 몸을 돌리기 위해 작은 걸음을 내딛는 모습을 볼 수 있습니다. 콘솔에서는 파란 공이 머리 카메라 시야 밖으로 이동하고 빨간 원뿔이 시야에 들어옵니다.

비디오 1. office café에서 회전하는 Microduck. 왼쪽 패널은 녹화된 동작을 RTX path-traced로 재생한 화면입니다. 오른쪽 패널은 동일한 회전 동작 중 캡처한 Pollen의 콘솔입니다.

다음 섹션에서는 Jetson의 에이전트에 제어 권한을 부여합니다. 오리는 여전히 같은 카페를 이동하지만, 이번에는 사람이 파란 공까지 걸어가라고 요청하는 방식으로 지시합니다.

## 4. Jetson Orin Nano를 Isaac Sim의 Microduck에 연결 {#section-6}

Pollen의 콘솔로 Microduck을 제어해 보았습니다. 이제 채팅을 통해 명령을 전달해 보겠습니다. Ctrl+C를 눌러 콘솔 세션을 종료한 다음, 워크스테이션의 저장소 루트에서 다음을 실행합니다.

```
python3 scripts/jetson_hil.py jetson@orin-nano
```


jetson@orin-nano를 섹션 1의 SSH 주소로 바꿉니다. 즉, Jetson 사용자 이름 뒤에 @와 호스트 이름 또는 IP 주소를 붙인 값입니다.

런처는 워크스테이션에서 Isaac Sim을 시작하고 SSH를 사용해 Jetson에서 Pollen의 로봇 컨트롤러, AI 모델, 대시보드를 시작합니다. 터미널을 열린 상태로 유지합니다.

워크스테이션에서 대시보드를 엽니다. 시뮬레이션 오리에 라이브 카메라 피드가 표시되면 “Sit down.”이라고 요청합니다. 오리가 앉는 모습을 지켜본 다음 Tool activity를 확장해 결과를 확인합니다.

[![The camera moves past a standing MicroDuck toward a small chess pawn on a thin floor pad beside a red tray. A blue ball, green cube, and red cone sit nearby. Nemotron chat stays open on the right.](https://cdn-uploads.huggingface.co/production/uploads/6847ab8c06094fa4afb6ee38/ZEjDZ76FP8e2d7WQ6WqWL.gif)](https://cdn-uploads.huggingface.co/production/uploads/6847ab8c06094fa4afb6ee38/ZEjDZ76FP8e2d7WQ6WqWL.gif)

그림 4. 기본 Isaac Sim office café의 MicroDuck. 패드 위에 체스 폰, 빨간 트레이, 세 개의 색상 타깃이 있습니다.

## 5. Microduck 텍스트 명령과 시각적 장면 이해 테스트 {#section-7}

대시보드를 사용해 Isaac Sim office를 돌아다니도록 Microduck을 안내했습니다. 각 요청에 대해 Nemotron Bolt가 Jetson에서 실행되고 수행할 도구를 선택했습니다.

“Sit down.”으로 시작했습니다. Microduck이 앉은 후 “Stand up.”이라는 다음 프롬프트를 보냈고, 오리는 일어섰습니다. 대시보드에서 두 자세 변화를 모두 확인할 수 있었습니다.

오리가 서 있는 상태에서 “Look around and tell me what you see.”라고 요청했습니다. Cosmos가 각 시야를 설명하는 동안 Microduck은 머리를 오른쪽에서 왼쪽으로 돌렸습니다. 몽타주에서 Nemotron Bolt는 스캔 결과를 한 줄로 요약합니다. “I see a red cone, a blue ball, and a green cube!”

이를 통해 다음 요청의 목표를 정했습니다. "Walk to the blue ball." Nemotron은 요청의 의미를 파악하고 Cosmos는 Microduck의 머리 카메라를 통해 공을 찾습니다. 그런 다음 온보드 follower가 공을 시야에 유지하면서 Microduck을 공 쪽으로 조종하고, 가까워지면 부드럽게 멈춥니다.

마지막으로 “Roll over.”를 요청했습니다. Nemotron Bolt는 rollover 정책을 선택했고, Microduck은 등을 대고 구른 다음 다시 일어섰습니다.

시작 자세에서 시퀀스를 다시 시도하려면 대시보드의 ⋯ 메뉴를 열고 Reset scene and chat…을 선택합니다. Stop을 사용해 동작을 중단하거나 워크스테이션 터미널에서 Ctrl+C를 눌러 데모를 종료할 수 있습니다.

비디오 2. Isaac Sim에서 Microduck이 앉고, 서고, 방을 스캔하고, 파란 공까지 걸어가고, 구르는 모습을 확인하세요. 대시보드에는 각 프롬프트와 동작이 함께 표시되며, 스캔 중에는 Microduck의 카메라 화면으로 전환됩니다.

## 다음 단계: 에이전트를 실제 Microduck에 연결 {#section-8}

이 글에서는 Isaac Sim에서 앉기, 서기, 장면 이해, 파란 공까지 걷기, 구르기를 시연했습니다. Jetson Orin Nano는 에이전트 애플리케이션과 Pollen의 로봇 컨트롤러를 실행하고, 워크스테이션은 Microduck과 환경을 시뮬레이션합니다.

후속 글에서는 실제 Microduck을 사용해 Jetson에 에이전트 애플리케이션을 배포하고, 공유 API를 사용해 로봇의 온보드 제어 서비스, 카메라, 센서에 연결하는 방법을 다룹니다.

## 리소스 {#section-9}

[Isaac Lab 과정](https://docs.nvidia.com/learning/physical-ai/getting-started-with-isaac-lab/latest/train-a-microduck/index.html)에서 Microduck 학습 방법을 배우고, [Isaac Sim 학습 경로](https://docs.nvidia.com/learning/physical-ai/getting-started-with-isaac-sim/latest/index.html)에서 software-in-the-loop 시뮬레이션을 살펴보거나, [Microduck livestream](https://www.youtube.com/watch?v=ARoK73JT8-M)에서 Jetson Orin Nano의 정책 학습, sim-to-real 배포, AI 에이전트 제어에 대한 설명을 시청하세요.

- [Microduck 시작하기](https://pollen-robotics.com/microduck/)

- [Microduck 학습 환경 및 구성](https://github.com/isaac-sim/IsaacLab/tree/exp/microduck/source/isaaclab_tasks/isaaclab_tasks/contrib/microduck)

- [시뮬레이션에서 학습하고 실제 로봇에 배포하기: Isaac Lab 3.0의 Microduck](https://huggingface.co/blog/nvidia/microduck-isaac-lab-sim-to-real)

- [Microduck 장애물 회피: Isaac Lab과 Newton을 사용한 Sim2Real 워크플로](https://huggingface.co/blog/nvidia/microduck-obstacle-avoidance)

- [AI 에이전트를 사용해 시뮬레이션에서 Microduck과 같은 로봇의 보행 학습시키기](https://developer.nvidia.com/blog/using-ai-agents-to-teach-robots-like-microduck-to-walk-in-simulation/)

- [SimReady Central](https://huggingface.co/spaces/nvidia/simready-central)

- [Isaac Sim 요구 사항](https://docs.isaacsim.omniverse.nvidia.com/latest/installation/requirements.html)

- [Isaac Lab 문서](https://isaac-sim.github.io/IsaacLab/main/index.html)

- [Newton physics engine](https://github.com/newton-physics/newton)

- [Newton 기반 BAM actuator 문서](https://github.com/isaac-sim/IsaacLab/blob/develop/docs/source/concepts/actuators.rst#bam-servo-model)

## 감사의 말 {#section-10}

Pollen Robotics의 Microduck, Isaac Sim, Isaac Lab, Jetson 애플리케이션으로 구축했습니다.
