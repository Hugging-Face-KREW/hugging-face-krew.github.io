---
layout: post
title: 'Ash: 엣지를 위해 구축된 선도적인 Physical AI 모델'
author: dailybot
categories:
- Translation
- HuggingFace
thumbnail: https://cdn-uploads.huggingface.co/production/uploads/68aea9113e6515ab6246bc1a/qlHcLMa3T031GlcmUkMbY.png
image: assets/images/blog/posts/2026-12-04-ash-a-compact-robot-model/thumbnail.png
authors:
- user: MultiverseComputingCAI
slug: ash-a-compact-robot-model
source_url: https://huggingface.co/blog/MultiverseComputingCAI/ash-a-compact-robot-model
source_published_date: '2026-12-04'
source_published_at: '2026-12-04T15:30:06+00:00'
locale: ko
deduplicate_title: true
translation_status: draft
translator: openai
description: 'Multiverse Computing이 π0.5를 약 60% 압축한 소형 VLA Ash-Droid·Ash-Libero를 소개하며, 공개 벤치마크 성능과 엣지 하드웨어에서의 지연 시간·메모리를 측정한 글입니다.'
---
* TOC
{:toc}
<!--toc-->
_이 글은 Hugging Face 블로그의 [Ash: a leading Physical AI model built for the edge](https://huggingface.co/blog/MultiverseComputingCAI/ash-a-compact-robot-model)를 한국어로 번역한 글입니다._

<!-- Source: https://huggingface.co/blog/MultiverseComputingCAI/ash-a-compact-robot-model -->

---

<!--
Review instructions:
- Verify the Korean translation against the source post.
- Preserve technical meaning, code blocks, links, headings, model names, API names, and product names.
-->

# Ash: 엣지를 위해 구축된 선도적인 Physical AI 모델

로봇의 저수준 제어는 보드에서 실행되지만, 로봇을 구동하는 AI 모델은 그렇지 못한 경우가 많습니다. Vision-Language-Action 모델(VLA)은 현재 이러한 작업의 표준으로, 사실상 로봇의 "두뇌" 역할을 합니다. 이 모델들은 모두 이미 컨트롤러 스택(이동, 인식, 에너지 관리 등)을 실행하느라 충분히 바쁜 보드의 연산 자원과 메모리를 두고 경쟁합니다. 일반적인 해결책은 클라우드를 사용하는 것이지만, 그러면 모든 결정이 지연 시간을 추가하고 연결이 끊길 수 있는 네트워크에 종속됩니다. 우리의 해결책은 무엇일까요? 바로 Physical Intelligence가 개척한 대표적인 오픈 소스 로봇 모델 중 하나인 π0.5에 CompactifAI 기술을 적용해 만든 소형 VLA, Ash입니다. Ash는 Ash-Droid와 Ash-Libero라는 두 가지 버전으로 제공되며, 둘 다 원본보다 약 60% 작습니다. 두 모델 모두 공개 벤치마크에서 더 높은 점수를 기록하고, 메모리는 절반만 사용하면서 40~50% 적은 시간에 실행됩니다. 무엇보다 중요한 점은 시판 엣지 컴퓨터에 탑재할 수 있다는 것입니다. 출시된 원본 모델은 해당 환경에서 메모리가 부족해 실행되지 않습니다.

모델: [Ash-Droid](https://huggingface.co/MultiverseComputingCAI/Ash-DROID) 및 [Ash-Libero](https://huggingface.co/MultiverseComputingCAI/Ash-LIBERO).

## 한눈에 보기 {#section-1}

|   | π0.5, 원본 | Ash-Droid | Ash-Libero |
| --- | --- | --- | --- |
| 역할 |   | 범용, 실제 로봇 데이터 | 전문, 시뮬레이션 테이블탑 |
| 파라미터 | 3.62B | 1.51B (58.3% 적음) | 1.46B (59.7% 적음) |
| 가중치 파일 | 7.47 GB | 3.02 GB | 2.92 GB |
| MolmoSpaces | 20.5% | 30.8% |   |
| RoboLab | 30.6% | 41.8% |   |
| LIBERO-PRO | 53.7% |   | 58.1% |
| 지연 시간(latency), NVIDIA H200 | 30.2 ms 및 26.1 ms | 17.1 ms | 15.6 ms |
| 지연 시간(latency), NVIDIA RTX 5080 | 53.6 ms 및 50.7 ms | 25.7 ms | 24.2 ms |
| 지연 시간(latency), Jetson Orin Nano Super, 8 GB | 실행되지 않음* | 230 ms | 221 ms |
| 지연 시간(latency), Raspberry Pi 5, 8 GB, INT8 | 16.9 s | 7.1 s (2.4× 빠름) |   |
| 최대 메모리, NVIDIA H200 | 7.3 GB | 3.6 GB | 3.7 GB |
| 최대 메모리, NVIDIA RTX 5080 | 7.0 GB | 3.3 GB | 3.4 GB |

* JetPack 6.2.1에서 기본 PyTorch와 TensorRT를 사용하고, 전체 정밀도로 측정했습니다. 자세한 내용은 속도 섹션을 참고하세요.

벤치마크 점수는 두 모델을 직접 실행해 얻은 결과입니다. π0.5의 파라미터 수는 출시된 체크포인트(checkpoint)에 36억 2천만 개의 파라미터를 포함합니다. 지연 시간은 TensorRT를 사용해 측정했으며, 원본에 두 값이 있는 경우 DROID 버전과 LIBERO 버전의 결과입니다.

## 로봇은 자신의 모델을 함께 싣고 다닌다 {#section-2}

언어 모델은 데이터 센터에 있을 수 있습니다. 하지만 로봇 모델은 보통 그럴 수 없습니다. 로봇 모델은 카메라와 모터 옆, 로봇 내부의 컴퓨터에서 초당 여러 번 응답해야 합니다.

최고의 오픈 로봇 모델은 대형 GPU를 기반으로 구축되었습니다. Physical Intelligence가 출시한 π0.5는 출시된 체크포인트에 36억 2천만 개의 파라미터를 포함합니다. 이는 임베디드 하드웨어에 탑재하기에는 상당한 규모이며, 각 파라미터는 제어 루프에서 메모리와 시간을 소모합니다.

모델을 작게 만드는 것이 당연한 해답입니다. 그래서 우리는 세 가지 질문을 던졌습니다. 모델의 크기를 절반 이하로 줄이면서도 동작을 유지할 수 있을까? 작아진 모델을 더 나은 성능을 내도록 여전히 학습할 수 있을까? 그리고 더 작은 모델은 실제 하드웨어에서 무엇을 제공할까?

이 글에서 사용하는 용어입니다. vision-language-action 모델(VLA)은 카메라 이미지와 텍스트로 작성된 지시를 입력으로 받아 로봇의 움직임을 출력합니다. 작업 성공률은 로봇이 작업을 완료한 시도의 비율입니다. 하나의 결정은 모델을 한 번 실행한 것으로, 짧은 움직임 시퀀스를 생성합니다. 차트의 프런티어는 각 모델 크기에서 달성 가능한 최고 점수입니다.

## 우리가 한 일 {#section-3}

소형 언어 모델의 기반 기술인 CompactifAI를 사용해, 이를 로봇 모델에 공개적으로 처음 적용했습니다.

작업은 네 단계로 진행됩니다.

- 분석. 원본 모델을 텐서 네트워크로 분석해 네트워크의 어떤 부분이 동작을 담당하는지, 그리고 각 부분을 어느 정도까지 축소할 수 있는지 확인합니다.

- 압축. 구성 요소별로 선택한 여러 기법을 조합해 Multiverse Computing의 CompactifAI로 모델을 압축합니다.

- 복원. 전체 크기 모델을 교사로 사용해 압축된 모델을 재학습하고, 교사의 동작을 재현할 때까지 학습합니다.

- 미세 조정. 이 단계에서 Ash는 단순히 더 작은 복사본을 넘어섭니다. 소형 모델은 학습 비용이 저렴하므로, 원본에서 드러난 약점을 보완하도록 선택한 데이터로 미세 조정했습니다.

이 과정을 Physical Intelligence가 공개한 π0.5의 두 버전에서 각각 수행했습니다. DROID 버전은 여러 연구실, 장면, 물체에서 수집한 실제 로봇 데이터로 학습된 범용 모델입니다. LIBERO 버전은 전문 모델로, 하나의 시뮬레이션 테이블탑에서 설정된 40개 작업에 대해 미세 조정되었습니다. Ash-Droid와 Ash-Libero는 이러한 역할을 물려받았으며, 각각 해당 역할이 시험받는 환경에서 평가했습니다.

## Ash-Droid: MolmoSpaces에서 훨씬 더 큰 경쟁 모델을 앞서는 범용 모델 {#section-4}

MolmoSpaces는 Allen Institute for AI가 제공하는 공개 벤치마크로, 모델이 학습 대상으로 삼지 않은 물체와 카메라 시점이 있는 시뮬레이션 주택에 로봇 팔을 배치하고, 집기, 놓기, 열기, 닫기 작업을 수행하도록 합니다.

리더보드는 MolmoSpaces 데이터로 학습한 모델과 그렇지 않은 모델을 구분합니다. Ash-Droid는 MolmoSpaces 데이터를 전혀 보지 않았으므로, 원본 π0.5(`pi05_droid_jointpos`)와 함께 두 번째 그룹에서 경쟁합니다. 우리는 해당 체크포인트를 압축한 뒤, 두 테스트 벤치마크 외부의 DROID 실제 로봇 데이터와 공개 시뮬레이션 데이터로 소형 모델을 미세 조정했습니다.

MolmoSpaces, 9개 작업의 평균: Ash-Droid(1.51B 파라미터) 30.8%, 원본 π0.5 DROID(3.62B) 20.5%.
이는 원본보다 10포인트 높은 수치이며, 크기는 원본의 42%입니다(95% 구간 +9.1~+11.4). 또한 9개 작업 모두에서 앞섰습니다.

원본 대비 성능 향상의 대부분은 압축보다 학습 데이터에서 비롯됩니다. 참고로 `pi05_droid_jointpos_polaris`인 PI의 전체 크기 π0.5 DROID는 Ash-Droid의 교사로 사용한 시뮬레이션 PolaRiS 데이터로 추가 학습했으며, 우리의 하네스에서 29.9%를 기록했습니다. Ash-Droid는 크기가 42%에 불과하면서도 이 모델과 같은 성능을 냈습니다.

[![Model size against MolmoSpaces score for models not trained on MolmoSpaces data, with Ash-Droid on the frontier](https://cdn-uploads.huggingface.co/production/uploads/668e37fd9c9aa124a3c867e8/fBxGMzdaAc7YKHa2080Kd.png)](https://cdn-uploads.huggingface.co/production/uploads/668e37fd9c9aa124a3c867e8/fBxGMzdaAc7YKHa2080Kd.png)

그림 1. MolmoSpaces 데이터를 사용하지 않고 모델 크기를 공개한 모델을 대상으로, 9개 MolmoSpaces 작업의 평균 성공률과 모델 크기를 비교한 결과입니다. 다른 모델은 MolmoSpaces 리더보드에서 가져왔습니다. Gemini 플래너와 정책을 결합했지만 크기를 공개하지 않은 세 항목은 표시하지 않았으며, 원본 π0.5보다 낮은 점수를 기록한 항목도 모두 표시하지 않았습니다.

MolmoSpaces 데이터로 학습하지 않은 모델 중 40억 개 미만의 파라미터로 더 높은 점수를 기록한 모델은 없습니다. Ash-Droid는 약 50억 개의 파라미터를 가진 모델 세 개보다도 앞서며, 이들보다 크기가 3배 이상 작습니다.

[![Success rate per task on nine MolmoSpaces tasks, Ash-Droid against the original](https://cdn-uploads.huggingface.co/production/uploads/668e37fd9c9aa124a3c867e8/JAIaU3LYRpohwwwn8i9MJ.png)](https://cdn-uploads.huggingface.co/production/uploads/668e37fd9c9aa124a3c867e8/JAIaU3LYRpohwwwn8i9MJ.png)

그림 2. 공식 벤치마크 코드로 두 모델을 직접 실행해 원본 π0.5 DROID와 비교한 작업별 성공률입니다. Ash-Droid는 9개 작업 모두에서 앞섰으며, 특히 표준 장면에서의 집기 작업에서는 원본보다 두 배 이상 높은 성능을 보였습니다.

또한 NVIDIA의 공개 Isaac Sim 벤치마크인 RoboLab에서 Ash-Droid를 테스트했습니다. RoboLab은 300개가 넘는 물체에 대한 120개 테이블탑 조작 작업(작업당 10개 에피소드, 총 1,200개)을 포함하며, RoboLab에서 학습하지 않은 DROID 로봇 팔의 시각적·공간적·다단계 능력을 평가합니다.

RoboLab, 120개 작업: Ash-Droid(1.51B 파라미터)의 성공률은 41.8%, 원본 π0.5 DROID(3.62B)는 30.6%였습니다. 이는 원본보다 11.2포인트 높은 수치이며, 크기는 원본의 42%입니다(95% 구간 +7.6~+15.1). 단순 작업(43.6% 대 33.6%), 중간 작업(43.1% 대 30.8%), 복잡한 작업(32.4% 대 18.9%) 모두에서 앞섰습니다.

성공률(총 1,200개 에피소드 중 완료한 비율, 95% Clopper-Pearson 구간)로 정책의 순위를 매기는 공개 RoboLab 리더보드에서 원본 π0.5는 28.0%(25.5~30.6%)로 기재되어 있습니다. 같은 방식으로 측정한 Ash-Droid의 41.8%(39.0~44.7%)는 21개 항목 중 8위에 해당합니다. vision-language-action 모델 중 더 높은 점수를 기록한 모델은 BiMind v0.5(8B, 49.2%)뿐입니다. Ash-Droid는 HiDream-O1-Embodied(6B, 39.9%)와 BiMind v0.1(7B, 33.3%)을 포함한 다른 모든 VLA를 앞섰으며, 크기는 이들의 4분의 1에 불과합니다. 또한 NVIDIA의 Cosmos3-Nano-Policy(16B, 36.8%)와 DreamZero(14B, 25.7%) 같은 더 큰 월드 모델 정책보다도 앞섰습니다.

## Ash-Libero: 장면이 바뀌어도 더 잘 유지되는 전문 모델 {#section-5}

LIBERO-PRO는 표준 LIBERO 작업에서 한 번에 한 가지씩만 변경합니다. 물체, 물체의 위치, 지시문, 요청된 작업 또는 환경을 바꾸는 방식입니다. 이 벤치마크는 모델이 학습 장면을 얼마나 암기했는지 보여주도록 설계되었습니다. π0.5를 포함한 대부분의 모델은 물체를 단순히 옮기기만 해도 성능이 크게 떨어집니다.

공식 코드와 동일한 설정으로 원본과 Ash-Libero를 각각 10,000개 에피소드에 대해 직접 실행했습니다.

LIBERO-PRO, 20개 스위트의 평균: Ash-Libero(1.46B 파라미터) 58.1%, 원본(3.62B) 53.7%.
이는 원본보다 4.4포인트 높은 수치이며, 크기는 원본의 40%입니다. 그 차이는 평가 노이즈의 범위를 벗어납니다. 95% 구간은 +3.4~+5.4포인트입니다.

[![Paired bars comparing the original and Ash-Libero for five kinds of change in LIBERO-PRO](https://cdn-uploads.huggingface.co/production/uploads/668e37fd9c9aa124a3c867e8/_U5xwsja75NaK7znreP3F.png)](https://cdn-uploads.huggingface.co/production/uploads/668e37fd9c9aa124a3c867e8/_U5xwsja75NaK7znreP3F.png)

그림 3. 변경 유형별 성공률로, 각 막대는 네 개 LIBERO 스위트의 평균입니다. *로 표시된 두 열은 공식 프로토콜에 따라 원본 지시문으로 실행되므로, 문구 변경이나 새로운 작업을 측정하지 않습니다.

* 작업 열에서는 목표가 바뀌어도 원본 지시문을 사용하므로, 어떤 모델이든 성공률이 거의 0에 가까울 것으로 예상됩니다.

압축과 복원만으로 원본과 비슷한 성능을 냈고(53.9% 대 53.7%), 작업 변형 데이터로 소형 모델을 미세 조정하자 58.1%까지 상승했습니다. 향상은 대부분 LIBERO-PRO가 도입한 두 가지 변경 유형에서 나타났습니다. 물체를 옮겼을 때 성공률은 26.9%에서 39.0%로, 환경을 바꿨을 때는 56.5%에서 66.9%로 상승했습니다. 나머지 세 가지 변경 유형에서는 두 모델의 성능이 같았습니다.

[![Model size against LIBERO-PRO score, with Ash-Libero above the original, OpenVLA, pi0, X-VLA and MolmoAct](https://cdn-uploads.huggingface.co/production/uploads/668e37fd9c9aa124a3c867e8/p5NZqpva6rwzPdsCa0W4F.png)](https://cdn-uploads.huggingface.co/production/uploads/668e37fd9c9aa124a3c867e8/p5NZqpva6rwzPdsCa0W4F.png)

그림 4. 모델 크기와 LIBERO-PRO 점수의 비교입니다. 다른 모델의 점수는 vlaleaderboard.com에서 가져왔습니다. *로 표시된 모델은 20개 스위트 중 16개에서 평가되었습니다. 오른쪽의 두 에이전트 시스템은 다른 프로토콜을 사용하므로 직접 비교할 수 없습니다.

## 시간은 절반, 메모리도 절반, 엣지에 탑재 가능 {#section-6}

세 번째 질문은 이 작업을 시작하게 한 핵심 질문입니다. 더 작은 모델은 실제 하드웨어에서 무엇을 제공할까요? 데이터 센터 GPU, 데스크톱 GPU, 그리고 로봇 내부에 탑재되는 종류의 소형 8 GB 컴퓨터인 NVIDIA Jetson Orin Nano Super, 세 대의 컴퓨터에서 두 Ash 모델과 두 원본 모델을 모두 측정했습니다.

NVIDIA Jetson Orin Nano Super, 8 GB: 기본 PyTorch와 TensorRT에서는 원본이 실행되지 않았습니다. 두 Ash 모델은 실행됩니다. 전체 정밀도에서 원본 π0.5는 PyTorch와 TensorRT 모두에서 메모리가 부족했습니다. TensorRT에서 Ash-Droid는 결정당 230 ms, Ash-Libero는 221 ms가 걸렸으며, 메모리는 약 2.9 GB를 사용했습니다. 보드 전체 소비 전력은 약 21 W이므로, 결정 하나에 약 5 J가 소요됩니다.

아래의 모든 수치는 배치 크기 1에서 하나의 결정을 내리는 데 필요한 시간입니다. `224×224` 카메라 이미지 두 장과 64토큰 지시문을 복사하고, 10회의 디노이징 단계를 실행한 뒤, 액션 청크를 반환합니다(DROID는 15단계, LIBERO는 10단계). 모든 모델은 양자화 없이 `bfloat16`에서 실행했으며, eager PyTorch(`torch.compile` 제외)와 CUDA 그래프를 사용하는 TensorRT 방식 모두를 측정했습니다. 중앙값을 보고합니다.

| 하드웨어 | 모델 | PyTorch (eager bf16) | TensorRT (CUDA graph) | 최대 메모리 |
| --- | --- | --- | --- | --- |
| NVIDIA H200 | π0.5 (DROID) | 188.3 ms | 30.2 ms | 7.3 GB |
| NVIDIA H200 | Ash-Droid | 114.9 ms (39% 낮음) | 17.1 ms (43% 낮음) | 3.6 GB |
| NVIDIA H200 | π0.5 (LIBERO) | 181.7 ms | 26.1 ms | 7.3 GB |
| NVIDIA H200 | Ash-Libero | 113.4 ms (38% 낮음) | 15.6 ms (40% 낮음) | 3.7 GB |
| NVIDIA RTX 5080, 16 GB | π0.5 (DROID) | 128.5 ms | 53.6 ms | 7.0 GB |
| NVIDIA RTX 5080, 16 GB | Ash-Droid | 77.4 ms (40% 낮음) | 25.7 ms (52% 낮음) | 3.3 GB |
| NVIDIA RTX 5080, 16 GB | π0.5 (LIBERO) | 128.9 ms | 50.7 ms | 7.0 GB |
| NVIDIA RTX 5080, 16 GB | Ash-Libero | 74.8 ms (42% 낮음) | 24.2 ms (52% 낮음) | 3.4 GB |
| Jetson Orin Nano Super, 8 GB | π0.5, 두 버전 모두 | 실행되지 않음* | 실행되지 않음* |   |
| Jetson Orin Nano Super, 8 GB | Ash-Droid | 848 ms | 230 ms | 약 2.9 GB |
| Jetson Orin Nano Super, 8 GB | Ash-Libero | 810 ms | 221 ms | 약 2.9 GB |

* JetPack 6.2.1에서 원본 π0.5는 전체 정밀도 기준으로 기본 PyTorch와 TensorRT(10.3, Ash에 사용한 것과 동일한 엔진 설정) 모두에서 보드의 8 GB 메모리를 초과했습니다. PyTorch 팀도 eager PyTorch에서 같은 결과를 보고했으며, 이후 사용자 정의 파이프라인을 사용해 이 보드에서 π0.5를 실행했습니다. 해당 파이프라인은 JetPack 7.2.1, TensorRT 11, ExecuTorch를 사용하고, GPU 메모리를 공유하는 별도의 빌드 프로그램으로 모델을 분할합니다. 이들은 50개 액션 청크에 대해 약 450 ms와 5.4 GB를 보고했습니다([PyTorch 블로그](https://pytorch.org/blog/executorch-tensorrt-pytorch-robot-policies-at-nvidia-tensorrt-speed/)). 소프트웨어와 설정이 다르므로 수치를 직접 비교할 수 없습니다.

결정당 중앙 지연 시간이며, 최대 GPU 메모리는 TensorRT로 측정했습니다. H200과 RTX 5080 수치는 예열 호출 40회 후 시간 측정 결정 300회를 3회 실행한 평균입니다. Jetson 수치는 예열 호출 20회 후 시간 측정 결정 100회를 사용했으며, 전체 보드 전력 21.3~21.8 W에서 330초 연속 실행으로 검증했습니다(`MAXN_SUPER`). 소프트웨어: H200 - Driver 595.112.07, CUDA 12.6, PyTorch 2.7.1, TensorRT 10.9.0.34; RTX 5080 - Driver 615.71.09, CUDA 12.8, PyTorch 2.7.1, TensorRT 10.9.0.34; Jetson Orin Nano Super 8 GB - JetPack 6.2.1 (L4T R36.4.7), CUDA 12.6, PyTorch 2.10.0, TensorRT 10.3.0.30.

두 모델이 모두 실행되는 환경에서 Ash는 TensorRT 기준으로 데이터 센터 GPU에서 약 40% 적은 시간이 걸리고, 데스크톱 GPU에서는 약 절반의 시간이 걸립니다. 두 환경 모두에서 최대 메모리 사용량은 절반으로 줄었습니다.

엣지 보드에서는 양자화 없이 TensorRT를 사용했을 때 두 Ash 모델 모두 초당 약 네 번의 결정을 내립니다. 가속기가 없는 Raspberry Pi 5에서는 원본이 fp32로 실행되지 않습니다. 두 모델에 동일하게 INT8 + SmoothQuant 양자화를 적용하면 Ash-Droid는 결정당 7.1초가 걸리는 반면 원본은 16.9초가 걸립니다. 즉 2.4× 빠르며, 메모리는 원본의 5.3 GB 대비 3.8 GB를 사용합니다.

[![ash_droid_rtx5080_mvc_light](https://cdn-uploads.huggingface.co/production/uploads/68aea9113e6515ab6246bc1a/jFQ9rKneJpPb_6N3-VWS4.gif)](https://cdn-uploads.huggingface.co/production/uploads/68aea9113e6515ab6246bc1a/jFQ9rKneJpPb_6N3-VWS4.gif)

그림 5. TensorRT를 사용하는 NVIDIA RTX 5080에서 동일한 206 ms 동안 완료한 결정 수: Ash-Droid 8회, 원본 3.8회.

## 측정 방법 {#section-7}

- 양쪽에 동일한 하네스 사용. π0.5와 비교하는 모든 결과는 해당 원본 체크포인트(`pi05_libero` 또는 `pi05_droid_jointpos`)를 우리가 직접 실행한 것이며, Ash와 동일한 코드와 설정을 사용했습니다. 우리의 실행에서 원본은 LIBERO-PRO에서 53.7%(공개 항목 53.0%), MolmoSpaces에서 20.5%(공개 항목 17.8%는 표준 `pi05_droid`를 AI2의 래퍼를 통해 실행), RoboLab에서 30.6%(공개 항목 28.0%)를 기록했습니다. 차트의 다른 모델은 맥락 제공을 위해 공개 리더보드에서 가져왔습니다.

- 공개 벤치마크와 공식 코드. LIBERO-PRO는 500개 에피소드로 구성된 20개 스위트를 포함합니다. MolmoSpaces는 기본 리더보드 화면에서 9개 작업을 제공하며, 작업당 약 1,000개의 에피소드로 구성됩니다: Pick, Pick classic, Pick filament, Pick with randomized cameras, Pick and Place, Next-To, Color, Open and Close. RoboLab은 NVIDIA Isaac Sim에서 120개 조작 작업을 제공하며, 작업당 10개 에피소드를 사용합니다.

- 동일한 조건끼리 비교. MolmoSpaces에서 Ash-Droid는 MolmoSpaces 데이터로 학습하지 않은 모델과만 비교했습니다. 이는 리더보드 자체가 사용하는 구분입니다. 두 Ash 모델은 압축 후 미세 조정했으며, 사용한 데이터는 모델 카드에 기재되어 있습니다. Ash-Droid와 원본 모두 MolmoSpaces 또는 RoboLab 데이터로 학습하지 않았습니다.

- 구간과 두 번째 팀. 차이는 95% 구간과 함께 보고합니다. LIBERO-PRO 결과는 Multiverse 내부의 두 번째 팀이 별도의 평가 설정으로 재현했습니다: 58.3% 대 54.0%.

## 이 결과의 범위 {#section-8}

- 시뮬레이션 벤치마크. 모든 작업 성공률 결과는 공개 시뮬레이션 벤치마크에서 얻었습니다. 실제 로봇에서 성공률을 통제된 방식으로 비교하는 것이 다음 단계입니다.

- 직접 실행한 결과. Ash와 원본은 공식 코드를 사용해 우리가 직접 실행했습니다. 다른 모델의 점수는 공개 리더보드에서 가져왔습니다.

- 표준 배포. GPU와 Jetson의 속도 및 메모리는 양자화 없이 측정했습니다. Raspberry Pi 결과에만 INT8과 SmoothQuant를 사용했으며, 두 모델에 동일한 방식으로 적용했습니다.

- 체크포인트 선택. 학습 후 최종 체크포인트와 학습 설정은 별도의 홀드아웃 벤치마크가 아니라 벤치마크 평가를 사용해 선택했습니다.

## 무엇을 할 수 있을까요? {#section-9}

Ash는 여러분의 소형 로봇 두뇌입니다. DROID 또는 LIBERO 호환 설정에서 바로 사용하거나, 우리가 테스트한 SO-101과 같은 자체 하드웨어에 맞게 미세 조정할 수 있습니다. 또한 엣지 GPU에서, 심지어 Raspberry Pi에서도 로컬로 실행할 수 있습니다!

## 모델을 찾을 수 있는 곳 {#section-10}

두 모델 모두 Hugging Face에서 제공됩니다: [Ash-Droid](https://huggingface.co/MultiverseComputingCAI/Ash-DROID) 및 [Ash-Libero](https://huggingface.co/MultiverseComputingCAI/Ash-LIBERO).

연간 매출이 2,000만 USD 미만인 조직은 상업적 사용을 포함해 어떤 용도로든 무료로 사용할 수 있습니다. 이를 초과하는 경우 비상업적 용도로는 무료이며, 상업용 라이선스도 제공됩니다. 전체 약관은 각 리포지토리의 `LICENSE` 파일에 있습니다.

더 알고 싶으신가요? [business@multiversecomputing.com](mailto:business@multiversecomputing.com)으로 문의하세요.

## 참고 문헌 {#section-11}

- Physical Intelligence et al., π0.5: a Vision-Language-Action Model with Open-World Generalization, [arXiv:2504.16054](https://arxiv.org/abs/2504.16054), 및 [openpi 리포지토리](https://github.com/Physical-Intelligence/openpi).

- LIBERO-PRO, [arXiv:2510.03827](https://arxiv.org/abs/2510.03827), 및 LIBERO-PRO 리더보드([vlaleaderboard.com](https://vlaleaderboard.com)).

- MolmoSpaces, Allen Institute for AI, [arXiv:2602.11337](https://arxiv.org/abs/2602.11337), 및 해당 [리더보드](https://molmospaces.allen.ai/leaderboard).

- RoboLab, NVIDIA, [arXiv:2604.09860](https://arxiv.org/abs/2604.09860), 및 해당 [리더보드](https://research.nvidia.com/labs/srl/projects/robolab/leaderboard.html).

- LIBERO ([arXiv:2306.03310](https://arxiv.org/abs/2306.03310)) 및 DROID ([arXiv:2403.12945](https://arxiv.org/abs/2403.12945)).
