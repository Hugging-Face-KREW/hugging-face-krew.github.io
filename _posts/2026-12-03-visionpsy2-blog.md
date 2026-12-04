---
layout: post
title: "VisionPsy2: 온디바이스 VLM을 위한 Sub-1B 프런티어 개척"
author: dailybot
categories: [Translation, HuggingFace]
thumbnail: https://cdn-uploads.huggingface.co/production/uploads/651ed3351719ac0cec1e8991/SVoG1rAQtaQMihUK_P5RG.gif
image: assets/images/blog/posts/2026-12-03-visionpsy2-blog/thumbnail.gif
authors:
  - user: qvac
slug: "visionpsy2-blog"
source_url: "https://huggingface.co/blog/qvac/visionpsy2-blog"
source_published_date: "2026-12-03"
source_published_at: "2026-12-03T05:01:31+00:00"
locale: "ko"
translation_status: "draft"
translator: "openai"
---

* TOC
{:toc}
<!--toc-->
_이 글은 Hugging Face 블로그의 [VisionPsy2: Pushing the Sub-1B Frontier for On-Device VLMs](https://huggingface.co/blog/qvac/visionpsy2-blog)를 한국어로 번역한 글입니다._

<!-- Source: https://huggingface.co/blog/qvac/visionpsy2-blog -->

---

<!--
Review instructions:
- Verify the Korean translation against the source post.
- Preserve technical meaning, code blocks, links, headings, model names, API names, and product names.
-->

# VisionPsy2: 온디바이스 VLM을 위한 Sub-1B 프런티어 개척

오늘 Tether AI Research는 경량 온디바이스 멀티모달 모델 제품군의 차세대 모델인 VisionPsy2를 발표하게 되어 기쁘게 생각합니다.

지금까지 엣지 디바이스에서 비전-언어 모델을 실행하려면 낮은 품질과 낮은 성능 중 하나를 선택해야 했습니다. 소형 모델은 기본적인 작업에서도 어려움을 겪고, 2B–4B parameter 모델조차 모바일 칩을 과열시키고 배터리를 소모하며 수 초에 이르는 허용하기 어려운 응답 지연을 유발합니다. VisionPsy2는 이러한 문제를 해결합니다.

VisionPsy2는 엣지 실행을 위해 특별히 설계된 두 가지 state-of-the-art 모델을 선보입니다. 플래그십 모델인 VisionPsy2-850M과 새롭게 압축된 초소형 모델 VisionPsy2-490M입니다. 광범위하게 개선된 사후 학습 및 실패 분석 파이프라인에 원칙에 기반한 기하학적 depth 및 vocabulary pruning을 결합한 이 모델들은 parameter당 지능에 대한 새로운 기준을 제시합니다.

| Resource | What it is | Link |
| --- | --- | --- |
| 🏆 VisionPsy2-850M | 품질 중심의 약 850M 플래그십 모델. 평가한 4B 미만 모든 VLM에서 종합 #1 rank | [모델 카드 열기](https://huggingface.co/qvac/VisionPsy2-850M) |
| ⚡ VisionPsy2-490M | 2-Sign Test depth pruning, MLP width pruning, vocabulary surgery로 제작된 초소형 약 490M 모델. sub-0.5B cohort에서 #1 | [모델 카드 열기](https://huggingface.co/qvac/VisionPsy2-490M) |
| 📦 GGUF weights | llama.cpp 및 QVAC SDK에서 온디바이스 배포를 지원하는 Quantized (Q4, Q8) 빌드 | [VisionPsy2-850M-GGUF](https://huggingface.co/qvac/VisionPsy2-850M-GGUF) · [VisionPsy2-490M-GGUF](https://huggingface.co/qvac/VisionPsy2-490M-GGUF) |
| 🐙 GitHub Repository | Transformers, vLLM, llama.cpp 및 QVAC sdk 전반의 배포 스크립트와 런타임 | [tether-ai-research/qvac-visionpsy2](https://github.com/tether-ai-research/qvac-visionpsy2) |

## 핵심 하이라이트 {#section-1}

- VisionPsy2-850M은 체급을 훨씬 뛰어넘는 성능을 보입니다. 플래그십 모델 VisionPsy2-850M은 26개 멀티모달 벤치마크¹에서 평균 69.30을 기록했으며, 이는 평가한 4B parameter 미만 VLM 중 가장 높은 score입니다. Qwen3.5-2B (2.4x), LFM3-VL-2B (2.3x), LFM2.5-VL-3B (3.7x), Ministral-3-3B (4.5x), Gemma4-E4B (5.3×)를 포함해 자신보다 최대 5.3× 큰 모델을 능가하며, parameter 수가 5.6× 더 적은 InternVL3.5-4B와 동등한 성능을 보입니다.

- 휴대폰에서 실행할 수 있는 가장 뛰어난 VLM: VisionPsy2-850M은 Galaxy S26+²에서 1.2 GB 메모리를 사용해 4초 이내에 응답합니다. 비슷한 정확도의 모든 모델은 1.8–3.9x 더 느리고 1.5–3.9x 더 많은 메모리를 필요로 합니다. VisionPsy2-490M은 성능의 88%를 유지하면서 36% 적은 메모리(0.8 GB)로 23% 더 빠르게(2.9 s) 응답합니다.

- 490M으로 pruning했지만 여전히 0.8B source 모델을 앞섭니다. depth, MLP width 및 vocabulary pruning 후 distillation 기반 복구를 적용해 [Qwen3.5-0.8B](https://huggingface.co/Qwen/Qwen3.5-0.8B)의 parameter를 44% 줄였으며, 그 결과인 VisionPsy2-490M은 원본보다 높은 score를 기록합니다(60.98 대 59.70). 평가한 최대 1.1B의 모든 경쟁 VLM과 자신보다 최대 7배 큰 모델을 능가합니다.

- 두 모델 모두 각 weight class를 큰 격차로 선도합니다. VisionPsy2-850M과 VisionPsy2-490M은 각각 비슷한 크기의 차선 VLM보다 9점 이상 높은 score를 기록합니다.

- 세대적 도약, 이제 multi-image 및 multi-turn 지원: 이전 모델 VisionPsy-Nano-460M과 비슷한 크기인 VisionPsy2-490M은 평균 9점 높은 score를 기록하며, VisionPsy2-850M은 그 격차를 17점 이상으로 확대합니다. 두 모델 모두 여러 이미지에 걸친 reasoning과 정렬된 multi-turn 대화 기능을 VisionPsy family에 새롭게 도입했으며, VisionPsy2-850M은 자신보다 5.5배 큰 모델인 Qwen3.5-4B보다 높은 alignment score를 기록합니다³.

- 실제 온디바이스 작업을 위해 설계: VisionPsy2-850M은 2B 모델과 동등한 수준으로 문서, 차트 및 이미지 속 텍스트를 읽고(DocVQA 95.6, ChartQA 81.2), 최대 4B의 대부분 모델보다 세부 지시를 더 잘 따르며(MM-IFEval 58.4), 존재하지 않는 객체를 지어내는 경우도 드뭅니다(POPE 88.1).

- 공개되어 휴대폰부터 서버까지 어디서나 실행: 두 모델 모두 연구 및 교육 목적으로 safetensors와 GGUF의 open weights를 Apache 2.0으로 공개합니다. 서버에서는 Transformers와 vLLM에서, 디바이스에서는 llama.cpp와 QVAC SDK에서 별도 설정 없이 실행할 수 있습니다.

## 저작권 신고 {#section-2}

저작권 침해 신고에 대응해 적절한 조치를 취하겠습니다. 귀하의 저작물이 지식재산권을 침해하는 방식으로 사용되거나 복제되었다고 생각하는 경우, 저작권이 있는 저작물과 침해가 의심되는 콘텐츠를 모두 식별하고 설명하여 침해 신고를 제출할 수 있도록 [data-apps@tether.io](mailto:data-apps@tether.io)로 이메일을 보내 주시기 바랍니다.

## 더 넓은 비전 {#section-3}

VisionPsy2를 기반으로 Tether Data, S.A. de C.V.(“Tether AI Research”, “당사”)는 다음과 같은 기본 원칙을 향해 나아가고 있습니다. 시각 지능은 이미지가 존재하는 곳, 즉 사용자의 디바이스 안에 있어야 합니다.

카메라 피드, 스크린샷, 문서 및 신분증은 가장 민감한 데이터에 해당합니다. VisionPsy2는 sub-1B 모델이 단 한 장의 이미지도 클라우드로 전송하지 않고 이 정보를 로컬에서 처리할 수 있음을 보여 줍니다. 당사는 VisionPsy를 로컬 AI의 perception layer로 보고 있습니다.

- Physical Hardware: 개인정보 보호, 지연 시간 및 낮은 전력 소비가 타협할 수 없는 조건인 환경에서 휴대폰, 웨어러블 및 로봇이 실시간으로 세계를 해석할 수 있도록 지원합니다.

- Autonomous Agents: 로컬 agent가 화면을 읽고, 사용자 인터페이스를 탐색하며, 사용자를 대신해 작업을 수행할 수 있도록 합니다.

[![image5](https://cdn-uploads.huggingface.co/production/uploads/6a512bc901d52eda49267fb8/vGU3H2a5ByPAPd_kUlT1E.png)](https://cdn-uploads.huggingface.co/production/uploads/6a512bc901d52eda49267fb8/vGU3H2a5ByPAPd_kUlT1E.png)

Figure 1: 26개 vision-language 벤치마크에서의 모델 크기와 종합 score. VisionPsy2는 공격적인 새로운 Pareto frontier를 구축하여, 기존 architecture의 최대 4B 구간을 나타내던 녹색 음영 envelope를 확장합니다.

[![image6](https://cdn-uploads.huggingface.co/production/uploads/6a512bc901d52eda49267fb8/QoEYf7fnmy3zUq2HuEonR.png)](https://cdn-uploads.huggingface.co/production/uploads/6a512bc901d52eda49267fb8/QoEYf7fnmy3zUq2HuEonR.png)

Figure 2: 26개 멀티모달 벤치마크의 평균 score. 표시된 더 큰 모든 모델은 VisionPsy2-850M보다 낮은 score를 기록합니다.

# VisionPsy2가 앞서는 분야: 핵심 역량 영역

실제 멀티모달 역량을 세밀하고 엄격하게 평가하기 위해, 확장된 평가 suite를 26개 표준화 벤치마크에 걸친 네 가지 핵심 domain으로 구성했습니다. (1) Document Understanding & OCR, (2) Visual Perception, (3) Reasoning & Knowledge, (4) Instruction Following & Reliability입니다. 모든 벤치마크는 통합 VLMEvalKit pipeline을 사용해 동일하게 평가했으며, open-ended question의 judge로 Qwen3.6-27B를 사용했습니다.

| Capability Area | Evaluated Benchmarks | VisionPsy2-850M | VisionPsy2-490M | Qwen3.5-2B | Qwen3.5-0.8B |
| --- | --- | --- | --- | --- | --- |
| Document Understanding & OCR | TextVQA, DocVQA, InfoVQA, ChartQA, OCRBench, OCRBench_v2, OmniDoc, CCOCR | 77.8 | 68.1 | 77.3 | 70.1 |
| Visual Perception | MMBench v1.1, MME-P, SEEDBench, RealWorldQA, BLINK, MME-RealWorld, MUIRBench, MMIU | 67.5 | 61.5 | 66.3 | 57.8 |
| Reasoning & Knowledge | MMStar, MME-C, MMMU, AI2D, ScienceQA, MathVista, MMVet, BabyVision | 63.6 | 51.9 | 64.3 | 51.0 |
| Instruction Following & Reliability | MM-IFEval, POPE (F1) | 73.2 | 67.6 | 70.4 | 62.7 |
| Overall Normalized Average | 26개 평가 벤치마크 전체의 평균 | 69.30 | 60.98 | 69.25 | 59.70 |

Table 1: 핵심 domain 전반의 normalized capability score(0–100 scale). VisionPsy2-850M은 사후 학습에 사용한 base model family의 더 큰 2B tier인 Qwen3.5-2B보다 Document Understanding & OCR, Visual Perception, Instruction Following & Reliability에서 모두 높은 성능을 보입니다. 전체 평균 계산 시 MME Perception과 MME Cognition은 하나의 MME score로 평균화됩니다.

26개 public benchmark 전체에 대한 exhaustive benchmark별 분석은 [qvac/VisionPsy2-850M](https://huggingface.co/qvac/VisionPsy2-850M) 및 [qvac/VisionPsy2-490M](https://huggingface.co/qvac/VisionPsy2-490M)의 모델 카드를 참조하세요.

[![image4](https://cdn-uploads.huggingface.co/production/uploads/6a512bc901d52eda49267fb8/UM-M7Fy_HxXHGmdEo-j4F.png)](https://cdn-uploads.huggingface.co/production/uploads/6a512bc901d52eda49267fb8/UM-M7Fy_HxXHGmdEo-j4F.png)

Figure 3: 약 0.45B–0.5B 엣지 cohort를 대상으로 한 초소형 VisionPsy2-490M의 성능 분석.

# 심층 강점 분석

26개 벤치마크 평가 suite를 엄격하게 분석한 결과, VisionPsy2가 parameter 규모에 비해 이처럼 효과적으로 작동하는 이유를 설명하는 몇 가지 뚜렷한 기술적 이점을 확인했습니다.

## 1. Document Understanding & Dense OCR: 온디바이스에서의 클라우드 수준 충실도 {#section-4}

소형 모델은 역사적으로 밀도 높은 문서 스캔, 복잡한 영수증, 기술 차트 및 임의의 인포그래픽을 입력받으면 크게 무너졌습니다. VisionPsy2-850M은 Document Understanding & OCR에서 77.78의 놀라운 capability average를 기록하며, 4B parameter 미만의 모든 모델을 앞섭니다. 주요 결과는 다음과 같습니다.

· DocVQA (95.55%): DocVQA에서 95.55% accuracy를 기록해 Qwen3.5-2B (95.83%)에 거의 근접했으며 InternVL3.5-2B (91.94%)를 능가합니다.

· ChartQA (81.20%): ChartQA에서 81.20%를 기록해 Qwen3.5-2B (79.84%), MiniCPM-V-4.7 (75.88%), InternVL3.5-1B (79.00%)를 앞섭니다.

· OmniDocBench (70.80%): 전체 페이지 layout 및 table extraction을 수행하는 혹독한 테스트인 OmniDocBench에서 VisionPsy2-850M은 70.80%를 기록해 Qwen3.5-2B (66.20%), InternVL3.5-4B (67.50%), AndesVL-4B (62.00%)를 능가합니다.

· OCRBench (87.50%): OCRBench에서 87.50%(OCRBench_v2에서는 49.43%)를 기록하여 저대비, 회전 및 기울어진 텍스트를 안정적으로 읽을 수 있음을 보여 줍니다.

## 2. Scientific Reasoning & Knowledge Grounding {#section-5}

시각적 reasoning에는 외부 world knowledge와 정밀한 공간 및 diagrammatic grounding을 통합하는 능력이 필요합니다. VisionPsy2-850M은 Reasoning & Knowledge에서 전례 없는 63.55 capability score를 기록해 0.8B–1B peer 모델을 크게 앞섭니다.

· ScienceQA (88.89%): ScienceQA에서 88.89%를 기록해 Qwen3.5-0.8B (73.38%), InternVL3.5-1B (83.74%), FastVLM-0.5B (84.68%)를 크게 능가합니다.

· MathVista (68.70%): MathVista에서 68.70%를 기록해 LFM2.5-VL-3B (67.50%), InternVL3.5-2B (63.20%), Ministral-3-3B (62.10%)를 포함한 2B+ 모델을 앞섭니다.

· AI2D Diagram Reasoning (79.27%): AI2D science diagram reasoning에서 79.27%를 기록해 Qwen3.5-0.8B (66.71%)보다 +12.56 points 높습니다.

## 3. Visual Perception & Fine-Grained Object Grounding {#section-6}

Compact VLM은 객체의 존재를 환각하거나 미묘한 공간 관계를 잘못 식별하는 경우가 많습니다. Visual Perception(67.49 average)에서 VisionPsy2-850M은 Qwen3.5-2B (66.33), MiniCPM-V-4.7-1B (65.03), InternVL3.5-1B (55.8)을 앞섭니다.

· MME Benchmark: MME Perception에서 79.69, MME Cognition에서 89.20을 기록해 두 차원 모두에서 Qwen3.5-2B (77.99 / 67.59), Qwen3.5-0.8B (66.91 / 60.09), InternVL3.5-1B (68.61 / 64.87)를 능가합니다.

· RealWorldQA (70.98%): RealWorldQA에서 70.98%를 기록해 동적인 실제 환경에서 견고한 scene understanding을 확인했습니다.

· POPE (88.07 F1): 높은 POPE score(88.07 F1)는 적대적 시각 query에서 객체 hallucination에 대한 극도의 내성을 보여 줍니다.

## 4. Instruction Following & Output Reliability {#section-7}

다중 부분, 부정형 및 구조화된 formatting 제약(예: 'reply in JSON only', 'limit response to exactly two sentences', 'start with word X')의 준수 여부를 엄격하게 평가하는 MM-IFEval에서 VisionPsy2-850M은 58.35%를 기록합니다. 이는 Qwen3.5-2B (52.10%), InternVL3.5-2B (44.73%), AndesVL-2B (34.29%)를 포함한 더 큰 모델보다 확실히 높습니다. 이 모델은 출력 장황화, JSON truncation, 반복적인 doom-loop와 같은 흔한 엣지 실패 모드를 피합니다.

# Standard SFT를 넘어: VisionPsy2의 사후 학습 pipeline

VisionPsy2-850M과 VisionPsy2-490M은 모두 Qwen3.5-0.8B foundation을 기반으로 하며, 동일한 image preprocessing, visual-token budget 및 chat template을 사용하는 non-thinking mode로 실행됩니다. 26개 벤치마크 suite에서 +9.6-point jump를 달성해 VisionPsy2-850M을 69.30으로 끌어올리고(parameter가 절반도 되지 않으면서 Qwen3.5-2B의 69.25를 능가), 초소형 VisionPsy2-490M을 60.98로 향상시키려면(pruning하지 않은 Qwen3.5-0.8B baseline의 59.70을 앞섬) standard supervised fine-tuning을 넘어설 필요가 있었습니다.

두 모델에 공통으로 적용한 사후 학습 recipe는 세 가지 핵심 pillar를 결합합니다.

- 동일 family의 2B teacher를 활용한 logit-level knowledge distillation (BiLD)을 통해 sub-1B 모델의 초기 SFT plateau를 돌파합니다.

- task-vector merging으로 결합한 multi-round specialist reinforcement learning (GRPO)을 통해 catastrophic interference 없이 다양한 visual capability에서 얻은 향상을 누적합니다.

- capability replay 및 anchor를 활용한 on-policy human alignment로 visual reasoning을 저해하지 않으면서 안정적인 multi-turn assistant behavior를 구현합니다.

기본 원칙은 공유하지만, 각 모델은 parameter budget에 맞춘 맞춤형 pipeline을 사용합니다.

## 1. VisionPsy2-850M 사후 학습 {#section-8}

VisionPsy2-850M은 Qwen3.5-0.8B의 full architecture를 유지합니다. 사후 학습 pipeline은 세 단계로 진행됩니다.

- Knowledge-Distilled SFT & Weight Souping: 일반적인 supervised fine-tuning은 sub-1B scale에서 빠르게 plateau에 도달합니다. 따라서 모든 SFT 단계에서 assistant token에 대한 cross-entropy loss와 [Qwen3.5-2B](https://huggingface.co/Qwen/Qwen3.5-2B)의 top-8 BiLD logit distillation을 결합하고, vision encoder는 점진적으로 조정하는 한편 projector와 language backbone에는 더 높은 learning rate를 적용합니다. 먼저 [Nemotron-Image-Training-v3](https://huggingface.co/datasets/nvidia/Nemotron-Image-Training-v3), [FineVision](https://huggingface.co/datasets/HuggingFaceM4/FineVision), [MM-IFInstruct-23k](https://huggingface.co/datasets/ChrisDing1105/MMIF-23k)에서 가져온 2.52M-row general trunk를 학습합니다. 이후 네 가지 curated recipe에 걸쳐 8개의 specialist SFT arm을 학습하고, 30% trunk replay와 70% targeted real-image, synthetic 및 chain-of-thought data를 혼합한 뒤 uniform weight soup으로 결합합니다(총 약 7.5M samples 확인). 그 결과 생성된 soup은 모든 개별 arm보다 뛰어나며, 내부 benchmark development average를 58.88(stock)에서 64.60으로 높였습니다.

- Multi-Round Specialist GRPO & Task-Vector Merging: supervised imitation을 넘어설 수 있도록 여러 round에 걸쳐 약 40회의 짧은 GRPO specialist run을 수행하고, pass@8 prompt filtering을 사용해 모델이 부분적인 역량을 보이는 example에 학습이 집중되도록 합니다. reward는 각 domain에 맞춥니다. OCR transcription(edit distance), key-information extraction(ANLS), table(TEDS), bounding box(IoU), exact-answer math 또는 science에는 엄격한 programmatic verifier를 사용하고, 제약이 많은 instruction following과 open-ended visual description에는 [Qwen3.6-27B](https://huggingface.co/Qwen/Qwen3.6-27B)를 LLM judge로 사용합니다. 긴 순차적 RL run을 연결하는 대신 동일한 checkpoint에서 specialist를 병렬로 학습하고 task vector를 base에 다시 merge합니다. 병렬 specialist는 거의 직교하는 방향으로 이동하므로, merge 시 향상을 보존하면서 run noise를 평균화할 수 있으며, 내부 development average를 64.60에서 68.85로 높였습니다.

- Human Alignment via On-Policy DPO & Alignment GRPO: 실제 assistant behavior를 평가하기 위해 held-out FineVision image를 기반으로 한 3,262개 항목의 사내 영어·중국어 benchmark인 AlignEval을 구축했습니다. 이 benchmark는 QVAC VisionPsy2 identity, false premise 거부, 모호한 request 명확화(과도한 거부를 방지하기 위해 명확한 twin prompt로 균형 조정), sycophancy 저항, multi-turn consistency를 포함한 15개 behavior를 independent judge(Qwen3.6-27B)가 평가합니다. 68.85 capability checkpoint(AlignScore 46.9)에서 시작해 모델 자체의 passing 및 failing response와 최소한의 stylistic edit으로 구성한 두 단계 on-policy DPO를 실행한 후 이를 merge했습니다(AlignScore 55.3, dev average 69.18). 이후 alignment prompt에 capability replay를 혼합하고 loop, prompt leak 및 identity error를 감지하는 automated detector를 사용하는 네 차례의 alignment GRPO를 진행했습니다. 최종 VisionPsy2-850M은 stock Qwen3.5-0.8B의 43.0에서 상승한 AlignScore 67.7을 기록해 Qwen3.5-4B(59.7)를 앞서면서도 전체 benchmark strength(26개 benchmark suite에서 69.30)를 유지합니다.

## 2. VisionPsy2-490M 사후 학습 {#section-9}

VisionPsy2-490M 사후 학습은 아래 structural compression pipeline으로 생성된 compressed, vocabulary-trimmed 490M architecture(16 decoder layer, 축소된 MLP width, Latin 중심 vocabulary)에서 시작합니다. sub-0.5B 모델은 distribution shift와 off-policy supervision에 훨씬 민감하므로, 각 단계는 compact capacity에 맞게 조정됩니다.

- BiLD KD-SFT Trunk, Targeted Anneals & TIES Merging: embedding을 frozen한 compressed 490M model에서 시작해 [Qwen3.5-2B](https://huggingface.co/Qwen/Qwen3.5-2B)로부터 2.52M-row BiLD logit-distilled trunk를 학습합니다. 이는 490M pipeline에서 가장 큰 단일 성능 도약입니다. 이후 dense document parsing(OCR, table, handwriting 및 JSON KIE), receipt 및 form, multi-image reasoning, printed math 및 science를 대상으로 sequential annealing stage를 진행합니다. 그런 다음 lead SFT checkpoint에서 6개의 single-fix anneal을 분기하고, 그중 5개(instruction following, recognition, math 및 scene text 포함)를 task vector에 대한 [TIES merging](https://arxiv.org/abs/2306.01708)으로 결합합니다.

- Light On-Policy DPO & Five Rounds of Specialist GRPO: 다음으로 38.7k rejection-sampled MM-IFInstruct pair에 대해 단 한 번의 가벼운 on-policy DPO를 적용해 verbosity를 늘리지 않으면서 constraint adherence를 강화합니다. 이후 pass@8 prompt filtering과 additive task-vector merge를 사용하는 5 rounds의 specialist GRPO를 실행하며, instruction following, programmatic reasoning, strict output formatting, open generation, visual knowledge, read-then-compute document math, counting, calibrated naming을 대상으로 합니다. calibrated naming에서는 entity의 이름을 추측하는 대신 정확한 description에 reward를 부여합니다. 850M 모델과 마찬가지로 병렬 specialist vector는 거의 직교 상태(cosine similarity 0.05-0.10)를 유지해 5개 round 전체에서 깔끔한 merge가 가능했습니다.

- Light-Touch On-Policy Alignment with Capability Anchors: 멀티모달 accuracy를 훼손하지 않고 490M 모델을 정렬하기 위해 490M checkpoint에서 prompt당 4개의 response를 sampling하고 [Qwen3.6-27B](https://huggingface.co/Qwen/Qwen3.6-27B)가 최선의 candidate를 judge하고 가볍게 polish하도록 하여 약 10.5k개의 on-policy preference pair를 생성했습니다. document-to-Markdown parsing을 보존하고 yes/no bias를 방지하기 위해 이러한 preference example을 capability anchor row(NLL term을 통해 모델을 이전 answer에 anchor) 및 balanced yes/no anchor pool과 결합했습니다. 최종 light alignment pass는 AlignScore를 33.1에서 45.0으로 높여 stock Qwen3.5-0.8B(43.0)를 능가했으며, 평균 benchmark score에서는 약 0.2점만 비용으로 지불했습니다. 그 결과 공개된 VisionPsy2-490M은 26개 benchmark에서 60.98을 기록합니다.

## Pruning & Compression: VisionPsy2-490M 설계 {#section-10}

이번 release의 주요 breakthrough 중 하나는 VisionPsy2-490M입니다. under-capacity representation을 초래하는 경우가 많은 방식인 수십억 token으로 sub-0.5B model을 처음부터 학습하는 대신, 수학적 원칙에 기반한 multi-stage pipeline을 사용해 Qwen3.5-0.8B를 압축하여 VisionPsy2-490M을 만들었습니다. 이 pipeline은 2-Sign Test를 통한 progressive geometric depth pruning, structured MLP-only width pruning, vocabulary surgery로 구성되며, staged logit 및 hidden-state recovery distillation으로 안정화했습니다.

## 1. 2-Sign Test를 통한 Geometric Depth Pruning {#section-11}

기존 depth-pruning 방법은 residual stream을 가장 적게 변화시키는 'idle' layer를 찾습니다. 대규모 3B–13B 모델에는 near-identity layer가 많이 존재하지만, 성능이 뛰어난 sub-1B 모델은 idle computation이 적습니다. 모든 layer가 representation을 능동적으로 변환하며, 한 layer가 앞으로 나아가고 다음 layer가 이를 보정하거나 억제하는 결합된 'push-pull' pair로 작동하는 경우가 많습니다. 보정 layer를 제거하면 이후의 모든 block에 대한 trajectory의 균형이 무너집니다.

Pre-Norm decoder(LayerNorm/RMSNorm)에서 각 block은 hi+1=hi+Δih_{i+1} = h_i + \Delta_ihi+1​=hi​+Δi​에 따라 residual stream을 update합니다. 여기서 vector Δi\Delta_iΔi​는 layer iii가 기여하는 방향성 update('step')를 나타냅니다. normalization은 양의 scale λ>0\lambda > 0λ>0에 대해 N(λh)=N(h)N(\lambda h) = N(h)N(λh)=N(h)를 만족하므로 이후 block은 stream의 길이가 아니라 방향(h^i=hi/∥hi∥)(\hat{h}_i = h_i / \Vert h_i \Vert)(h^i​=hi​/∥hi​∥)만 확인합니다. transformation size를 측정하는 대신 selection rule은 단일 forward pass에서 visual token 전반에 걸쳐 parameter-free인 두 가지 geometric condition을 평가합니다.

- Test A (Trajectory Curvature & Reversal): layer iii가 layer i−1i-1i−1이 취한 step에 반하여 되돌아서는가? 연속된 update 사이의 directional alignment를 측정합니다: cos⁡(Δi−1,Δi)<0\cos(\Delta_{i-1}, \Delta_i) < 0cos(Δi−1​,Δi​)<0. If consecutive updates share a heading (cos⁡>0)(\cos > 0)(cos>0)이면 인접 layer가 step을 늘려 제거된 block을 흡수할 수 있습니다. update가 반대 방향을 가리키면(cos⁡<0)(\cos < 0)(cos<0)), 두 layer는 분리할 수 없는 step-and-correction unit으로 작동하며 correction을 삭제하면 모든 downstream layer에 대해 이전 step이 보정되지 않은 상태로 남습니다.

- Test B (Radial Stream Cancellation): layer iii가 stream에 이미 누적된 정보를 취소하는가? normalized stream을 따라 update를 projection하면(Δi⋅h^i)(\Delta_i \cdot \hat{h}_i)(Δi​⋅h^i​), 누적된 feature를 강화하는지 차감하는지 알 수 있습니다. 양수이면 layer가 이전 representation을 기반으로 구축됩니다. 음수이면(rˉi<0)(\bar{r}_i < 0)(rˉi​<0)), layer가 이전 layer 또는 vision encoder가 기록한 feature를 능동적으로 취소하며, 이를 제거하면 원치 않는 representation이 최종 readout까지 남게 됩니다.

두 test 모두에서 zero cosine은 자연스럽고 threshold가 필요 없는 경계입니다. violation이 zero인 layer(vi=0)(v_i = 0)(vi​=0)는 free layer로 지정됩니다. predecessor를 reverse하지도 않고 누적된 stream content를 cancel하지도 않으므로 안전하게 제거할 수 있습니다. target pruning이 free layer budget을 초과하면 candidate layer를 (vi,bi,−rˉi)(v_i, b_i, -\bar{r}_i)(vi​,bi​,−rˉi​)에 따라 사전식으로 ranking하여 local step reversal보다 global stream cancellation을 피하는 것을 우선합니다. calibration은 gradient computation 없이 2,000개 sample에 대해 단일 forward pass로 실행됩니다. pruning은 단계적인 ladder로 점진적으로 실행됩니다: 24L → 20L → 18L → 16L. 각 중간 단계에서 network를 recovery합니다.

## 2. Width Pruning: MLP-Only Intermediate Compression {#section-12}

depth pruning을 넘어 network를 압축하기 위해 feed-forward MLP의 intermediate dimension에 대해서만 structured width pruning을 수행하며, multi-head attention과 Gated DeltaNet linear-attention head는 완전히 그대로 둡니다. MLP block은 decoder parameter의 약 53%를 포함하므로(각 layer당 3×dintermediate×dhidden3 \times d_{\text{intermediate}} \times d_{\text{hidden}}3×dintermediate​×dhidden​), intermediate neuron을 pruning하면 multi-head attention routing과 token interaction을 온전히 유지하면서 parameter를 크게 줄일 수 있습니다.

## 3. Vocabulary Surgery: Embedding Bloat 제거 {#section-13}

현대의 소형 VLM에서 language backbone tokenizer는 universal web-scale multilingual coverage를 위해 설계된 방대한 vocabulary(예: 152k~248k token)를 할당하는 경우가 많습니다. 1B parameter 미만 모델에서는 이렇게 oversized embedding 및 LM-head matrix가 전체 weight의 놀라운 비율(전체 parameter count의 30–45%인 경우가 많음)을 차지합니다.

depth pruning 후 true structural vocabulary surgery를 수행합니다. (1) 모든 base-BPE token을 character의 Unicode script에 따라 분류합니다. (2) 모든 special/added token, byte fragment, numerical digit, punctuation, whitespace, emoji, ASCII English 및 Latin-extended token을 유지하고, targeted edge VLM deployment에 필요하지 않은 pure non-Latin token(CJK, Arabic, Cyrillic, Devanagari, Hangul 등)을 pruning합니다. (3) 살아남은 token을 연속적인 token ID로 재색인하고, tied embedding matrix를 재구축하며, tokenizer merge를 update하고, configuration mapping을 다시 작성합니다. 이 surgery를 통해 영어 visual reasoning benchmark에서 측정 가능한 degradation 없이 model을 594M에서 490M parameter로 안전하게 줄였습니다.

# 실제 모바일 하드웨어 효율

논문상으로 뛰어난 소형 vision language model도 소비자용 휴대폰에서 throttling이 발생하거나 멈춘다면 쓸모가 없습니다. VisionPsy2-850M과 VisionPsy2-490M을 Google Pixel 11 Pro(Tensor), Samsung Galaxy S26+(Snapdragon), Apple iPhone 17(A-series / NPU)이라는 세 가지 주요 mobile hardware flagship에서 직접 profiling했습니다. 테스트는 두 가지 input resolution인 512x512 및 2048x1024에서 표준화된 llama.cpp runtime engine을 사용해 수행했습니다.

[![performanceFrontier](https://cdn-uploads.huggingface.co/production/uploads/6a512bc901d52eda49267fb8/TUEtHoK5MZ1S83gi4ldbe.png)](https://cdn-uploads.huggingface.co/production/uploads/6a512bc901d52eda49267fb8/TUEtHoK5MZ1S83gi4ldbe.png)

Figure 4: Samsung Galaxy S26+(512×512 resolution)에서 answer까지 걸리는 시간(first token + 128 output token)과 overall benchmark score. VisionPsy2-850M은 Qwen3.5-2B보다 2.5× 빠르게 응답하면서도 더 높은 accuracy를 기록합니다.

| Model | Params | TTFT (iPhone 17) | TTFT (Galaxy S26+) | Peak RSS (512) | Peak RSS (2048) | Decode TPS (Galaxy) |
| --- | --- | --- | --- | --- | --- | --- |
| VisionPsy2-490M | 0.49B | 0.17 s | 1.86 s | 776 MiB | 998 MiB | 120.5 tok/s |
| VisionPsy2-850M | 0.85B | 0.22 s | 2.08 s | 1,209 MiB | 1,429 MiB | 74.9 tok/s |
| InternVL3.5-1B | 1.06B | 2.03 s | 27.22 s | 1,981 MiB | 1,996 MiB | 41.6 tok/s |
| Qwen3.5-2B | 2.02B | 0.53 s | 5.93 s | 2,685 MiB | 3,001 MiB | 36.5 tok/s |
| Gemma4-E2B-it | 2.30B | 0.47 s | 4.04 s | 4,753 MiB | 5,237 MiB | 21.0 tok/s |

Table 2: flagship smartphone에서의 on-device mobile benchmark. VisionPsy2-490M은 sub-1GB memory로 작동하여 background app과 안정적으로 공존할 수 있습니다.

# Model Architecture & Technical Specifications

| Property | VisionPsy2-850M | VisionPsy2-490M |
| --- | --- | --- |
| Developer / Lab | Tether AI Research* | Tether AI Research* |
| Parameters | 총 ~850 Million | 총 ~490 Million (Depth + Width + Vocab Pruned) |
| Language Backbone | Qwen3.5 Backbone | Depth & Width + Vocab Surgery로 pruning한 Qwen3.5 model |
| Compression Method | 없음(Full Foundation) | 2-Sign Test Depth Pruning + Width Pruning + Vocab Surgery |
| Context Length | 131,072 tokens | 131,072 tokens |

* Tether AI Research에 대한 references는 Tether Data, S.A. de C.V.를 가리킵니다.

# Quickstart & Deployment Guide

VisionPsy2-850M과 VisionPsy2-490M은 모두 표준 Hugging Face Transformers API에서 직접 작동합니다. `transformers`, vLLM, `llama.cpp` 또는 QVAC SDK를 사용하는 상세 inference script와 requirements는 [qvac-visionpsy2 Github repository](https://github.com/tether-ai-research/qvac-visionpsy2)를 참조하세요.

```
import torch
from transformers import AutoModelForImageTextToText, AutoProcessor

model_id = "qvac/VisionPsy2-850M"  # or "qvac/VisionPsy2-490M"
processor = AutoProcessor.from_pretrained(model_id)
model = AutoModelForImageTextToText.from_pretrained(model_id, dtype=torch.bfloat16, device_map="auto")

messages = [{"role": "user", "content": [
    {"type": "image", "path": "sample_document.png"},
    {"type": "text", "text": "Describe this image."},
]}]
inputs = processor.apply_chat_template(
    messages, add_generation_prompt=True, tokenize=True, return_dict=True,
    return_tensors="pt", enable_thinking=False,
).to(model.device)

out = model.generate(**inputs, max_new_tokens=256, do_sample=False)
print(processor.decode(out[0, inputs["input_ids"].shape[1]:], skip_special_tokens=True))
```


## Intended Use {#section-14}

VisionPsy2 model은 효율적인 edge vision-language system에 대한 연구 및 교육적 탐구를 위해 공개되었습니다. 연구자와 학생이 제한된 hardware budget에서 on-device multimodal task를 연구할 수 있도록 하는 것이 목적이며, local visual question answering, camera-based assistive perception, dense document 및 chart understanding, private edge robotics 등이 포함됩니다.

## Limitations {#section-15}

· Safety-critical disclaimer: 인간의 검증 없이 자율적인 safety-critical medical diagnosis 또는 high-stakes legal automation에 사용하도록 설계되지 않았습니다.

## Citation {#section-16}

```
@misc{visionpsy2_2026,
  title  = {VisionPsy2: Pushing the Sub-1B Frontier for On-Device VLMs},
  author = {Tether Data, S.A. de C.V. dba Tether AI Research},
  year   = {2026},
  note   = {Tether AI Technical Report & Release Document}
}
```


## References {#section-17}

[1] Yadav, P., Tam, D., Choshen, L., Raffel, C., and Bansal, M. "TIES-Merging: Resolving Interference When Merging Models." Advances in Neural Information Processing Systems 36 (NeurIPS 2023), 2023. [https://arxiv.org/abs/2306.01708](https://arxiv.org/abs/2306.01708)

[2] NVIDIA. "Nemotron-Image-Training-v3." Hugging Face dataset card, 2026. [https://huggingface.co/datasets/nvidia/Nemotron-Image-Training-v3](https://huggingface.co/datasets/nvidia/Nemotron-Image-Training-v3)

[3] Wiedmann, L. et al. "FineVision: Open Data Is All You Need." arXiv preprint arXiv:2510.17269, 2025. [https://arxiv.org/abs/2510.17269](https://arxiv.org/abs/2510.17269)

[4] Qwen Team. "Qwen3.6-27B." Hugging Face model card, 2026. [https://huggingface.co/Qwen/Qwen3.6-27B](https://huggingface.co/Qwen/Qwen3.6-27B)

[5] Rafailov, R., Sharma, A., Mitchell, E., Ermon, S., Manning, C. D., and Finn, C. "Direct Preference Optimization: Your Language Model Is Secretly a Reward Model." Advances in Neural Information Processing Systems 36 (NeurIPS 2023), 2023. [https://arxiv.org/abs/2305.18290](https://arxiv.org/abs/2305.18290)

## Evaluation Footnotes {#section-18}

- ¹ 모든 model은 동일한 harness, prompt 및 setting을 사용해 사내에서 non-thinking mode로 평가했습니다. In-class 비교에는 각 model family의 최신 release를 사용했습니다. overall average에서는 MME-Perception과 MME-Cognition에 각각 절반의 weight를 적용합니다.

- ² Galaxy S26+, 모든 model에 llama.cpp Q4_0 GGUF, 단일 512×512 image를 사용했습니다. Time to answer = time to first token + 128 / decode throughput. Memory는 peak resident set size입니다. "Comparable accuracy"는 66 초과의 평균 score를 기록한 model을 의미합니다(Qwen3.5-2B, LFM3-VL-2B, LFM2.5-VL-3B, MiniCPM-V-4.7-1B).

- ³ AlignEval은 사내 alignment benchmark입니다. tone, infeasible request 거부, false premise, sycophancy, multi-turn 및 format following을 다루는 3,262개 item으로 구성되며, LLM judge(Qwen3.6-27B)가 score를 산정합니다.
