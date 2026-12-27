---
layout: post
title: "에이전트의 메모리는 답을 찾을 수 있을까요? recall-eval 소개"
author: dailybot
categories: [Translation, HuggingFace]
thumbnail: /blog/assets/recall-eval/thumbnail.jpg
image: assets/images/blog/posts/2026-12-09-recall-eval/thumbnail.jpg
authors:
  - user: dacorvo
slug: "recall-eval"
source_url: "https://huggingface.co/blog/recall-eval"
source_published_date: "2026-12-09"
source_published_at: "2026-12-09T00:00:00+00:00"
locale: "ko"
deduplicate_title: true
translation_status: "draft"
translator: "openai"
description: "recall-eval은 실제 코딩 에이전트 transcript에서 메모리 도구가 답을 얼마나 잘 찾는지 측정하는 데이터셋으로, 세 언어 여섯 세트에 질문 676개와 메시지 수준 ground truth, 종속성 없는 scorer, baseline 메모리 도구를 포함합니다. BM25 baseline과 funes 1.14.0의 평가 결과를 함께 소개합니다."
---

* TOC
{:toc}
<!--toc-->
_이 글은 Hugging Face 블로그의 [Can Your Agent's Memory Find the Answer? Introducing recall-eval](https://huggingface.co/blog/recall-eval)를 한국어로 번역한 글입니다._

<!-- Source: https://huggingface.co/blog/recall-eval -->

---

<!--
Review instructions:
- Verify the Korean translation against the source post.
- Preserve technical meaning, code blocks, links, headings, model names, API names, and product names.
-->

# 에이전트의 메모리는 답을 찾을 수 있을까요? recall-eval 소개

코딩 에이전트는 금붕어와 같고, 메모리 도구는 세션 간에도 일관성을 유지하도록 도와줍니다. 우리 도구인 [funes](https://huggingface.co/blog/funes)를 개선하려면 벤치마크가 필요했습니다.

[LongMemEval](https://huggingface.co/datasets/xiaowu0162/longmemeval-cleaned)는 적합하지 않았습니다. 채팅 기록을 기반으로 만들어졌지만, 코딩 에이전트의 세션은 대부분 도구 호출과 도구 결과로 이루어져 있기 때문입니다.

그래서 실제 코딩 에이전트 transcript에서 메모리 도구가 얼마나 잘 답을 찾는지 측정하기 위한 데이터셋 [`huggingface/recall-eval`](https://huggingface.co/datasets/huggingface/recall-eval)를 만들었습니다. 이 데이터셋에는 Parquet 형식의 표준 [세션 추적](https://huggingface.co/docs/hub/en/session-traces-format), 메시지 수준의 ground truth, 종속성이 전혀 없는 scorer, 그리고 [baseline 메모리 도구](#section-4)가 포함되어 있어 누구나 자신의 솔루션을 평가할 수 있습니다.

## 세 언어로 구성된 코딩 에이전트 및 채팅 transcript 여섯 세트 {#section-1}

`recall-eval` 데이터셋에는 영어, 중국어, 포르투갈어로 구성된 여섯 세트의 질문 676개가 포함되어 있습니다.

| 세트 | 질문 | 세션 | 메시지 | 세션 내용 |
|---|---|---:|---:|---|
| `funes-memory` | 240 (영어) | 139 | 38,703 | [funes](https://github.com/huggingface/funes) 구축: Claude Code 세션 94개, Codex 세션 38개, pi 세션 7개 |
| `thomasmustier-pi-sessions` | 100 (영어) | 715 | 161,068 | 한 개발자가 16개 프로젝트에서 [pi](https://github.com/badlogic/pi-mono) 사용 |
| `swe-chat` (중국어) | 100 (중국어) | 635 | 104,646 | SWE-chat 세션 527개(Claude Code, OpenCode, Cursor, Codex) 및 pi-web 세션 108개 |
| `swe-chat` (포르투갈어) | 36 (포르투갈어) | 153 | 39,414 | SWE-chat 세션(Claude Code, Gemini CLI) |
| `sharegpt` (영어) | 100 (영어) | 2,000 | 6,738 | 도구 호출 없이 모델과 나눈 프로그래밍 채팅 |
| `sharegpt` (중국어) | 100 (중국어) | 2,000 | 6,738 | 동일한 프로그래밍 채팅 2,000개와 중국어 질문 100개 |

여섯 세트 중 네 세트는 Hub에 공개된 실제 코딩 에이전트 transcript에서 가져왔습니다.

- [`huggingface/funes-memory`](https://huggingface.co/datasets/huggingface/funes-memory)
- 16개 [`thomasmustier/*-sessions`](https://huggingface.co/thomasmustier) 데이터셋
- [`SALT-NLP/SWE-chat`](https://huggingface.co/datasets/SALT-NLP/SWE-chat) ([Baumann et al., 2026](https://arxiv.org/abs/2604.20779))
- [`woxQAQ/pi-web`](https://huggingface.co/datasets/woxQAQ/pi-web)

두 `sharegpt` 세트는 [`shareAI/ShareGPT-Chinese-English-90k`](https://huggingface.co/datasets/shareAI/ShareGPT-Chinese-English-90k)에서 가져왔습니다. 도구 호출이 없고 동일한 채팅을 두 언어로 짝지었기 때문에, 깔끔한 채팅 대조군으로 사용할 수 있습니다.

`funes-memory`, `sharegpt`, `swe-chat`의 trace는 Hub의 session-trace 스키마(`messages`, `tools`, `trace`, `harness`, `sent_at` 및 메타데이터)에 맞춘 Parquet 파일로 저장소에 직접 제공됩니다. `pi-web` 및 `thomasmustier` 세션은 각 세트의 `sessions*.jsonl` 파일에 revision이 고정된 상태로, Hub가 원본 저장소에서 생성한 Parquet 변환본을 직접 읽습니다.

## 답을 드러내지 않는 질문 {#section-2}

각 질문은 과거 작업에서 있었던 한 가지를 묻습니다. 코딩 에이전트 세트에서 질문의 `kind`는 다음 중 하나입니다.

- `decision`: 사용자가 밝힌 선택
- `investigation`: 사용자가 에이전트에게 확인해 달라고 요청한 내용
- `verdict`: 테스트, 빌드 또는 벤치마크의 결과

다음은 `thomasmustier-pi-sessions/questions.jsonl`의 첫 번째 항목입니다.

```json
{
  "id": "t001",
  "kind": "investigation",
  "question": "Once reasoning traces became clickable, what did the defensiveness and verbosity review of pine-of-glass PR #108 call its biggest remaining problem?",
  "gold": [
    {"session_id": "01a07c52-130c-769d-bafe-dae209dd616d", "message": 341}
  ],
  "quote": "Reviewed revision `801c841`. There are still useful cuts; the biggest remaining issue is test realism, not comments. No changes made. ### Findings 1. **The streaming test updates an already-completed call.** `tests/contract/pi-traceline-click.test.ts:118–122` creates `b` with a final result, then su"
}
```


`gold`는 답을 담고 있는 메시지 341을 가리키지만, `pine-of-glass`, `PR #108`, `clickable`, `defensiveness` 또는 `verbosity`는 전혀 언급하지 않습니다. 이 내용은 세션에서 더 앞선 위치, 즉 해당 메시지보다 16개의 도구 호출 및 도구 결과 메시지 앞에 있습니다.

모든 질문에는 답과 단어 단위로 일치하지 않도록 하는 작성 규칙이 적용됩니다.

- 몇 주 후 누군가가 물어볼 법한 방식으로 작성되며, 주제를 명시합니다.
- 답의 내용을 포함하지 않습니다.
- 답이 포함된 메시지와 연속된 네 단어(중국어 문자 여섯 개)를 공유하지 않습니다.

답은 요약, 커밋 메시지 또는 후속 세션에서 나중에 반복되는 경우가 많습니다. `gold`에는 이러한 재진술도 나열되어 있으며, 이 중 하나라도 찾으면 발견한 것으로 계산합니다.

## recall-eval에서 메모리 도구를 평가하는 방법 {#section-3}

세트에서 메모리 도구를 평가하는 과정은 네 단계로 이루어집니다.

1. 세트의 `sessions*.jsonl` 파일에 나열된 정확한 transcript를 **수집**합니다.
2. 세트의 언어로 각 질문을 원문 그대로 한 번씩 **질문**합니다.
3. 반환된 각 hit를 실제로 표시된 메시지에 **매핑**하고, 질문별로 전체 응답 길이를 문자 수로 기록한 JSON 줄 하나를 작성합니다.

```json
{"id": "t001", "hits": [[{"session_id": "…", "message": 41}], [{"session_id": "…", "message": 7}, {"session_id": "…", "message": 8}]], "chars": 9120}
```


4. Python 표준 라이브러리만 사용하는 `score.py`로 파일을 **평가**합니다.

```bash
python3 score.py thomasmustier-pi-sessions/questions.jsonl hits.jsonl
```


예를 들어, [이 세트에 공개된 funes 1.14.0 hit](https://huggingface.co/datasets/dacorvo/funes-recall-eval/blob/d99cfdd6afd87bc28d1eaa56e3c777de70739188/results/thomasmustier-pi-sessions/steps/1.14.0/recall.jsonl)를 평가하면 다음과 같은 결과가 나옵니다.

```text
thomasmustier-pi-sessions/questions.jsonl: 100 questions, scored on their first 8 hits. 0 got no hits.

                   hit@1 hit@5 found@8     MRR  questions
all                   38    79      87   0.543        100
  decision            12    17      19   0.646         21
  investigation       22    57      63   0.496         73
  verdict              4     5       5   0.750          6

reply size: median 15,656 chars
```


첫 8개의 hit 중 하나가 `gold`(`found@8`)에 나열된 메시지를 표시하면 답을 찾은 것으로 계산합니다. scorer는 **중앙값 응답 크기**와 함께 `hit@1`, `hit@5`, `MRR`도 보고합니다. recall 옆에 응답 크기가 없다면 도구가 전체 transcript를 에이전트의 context에 그대로 넣어 `found@8`를 부풀릴 수 있습니다.

## one-command baseline으로 recall-eval 검증하기 {#section-4}

데이터셋과 `score.py`를 검증하기 위해 `recall-eval`은 `baseline.py`에 간단한 메모리 도구를 제공합니다. 반환되는 각 hit는 하나의 메시지이며, 그 점수는 비교를 위한 baseline을 제공합니다.

- **BM25:** SQLite의 full-text index를 사용하는 키워드 검색으로, 상위 8개 메시지를 유지
- **Reranked:** BM25의 상위 30개 메시지를 [`BAAI/bge-reranker-v2-m3`](https://huggingface.co/BAAI/bge-reranker-v2-m3) cross-encoder로 rerank하고 상위 8개를 유지

한 번의 명령으로 여섯 세트 모두를 실행하고 평가할 수 있습니다.

```bash
uv run baseline.py
```


<figure class="image text-center">
  <img class="mx-auto" src="https://huggingface.co/datasets/huggingface/documentation-images/resolve/main/blog/recall-eval/baseline-ceiling.svg" alt="Horizontal chart of the recall-eval baseline across all six sets: on sharegpt chat, BM25 and cross-encoder reranking reach 96 percent found@8 against a 97 percent top-30 ceiling, while on coding-agent transcripts BM25's top 30 contains no message with the answer for 19 to 33 percent of questions." width="95%">
  <figcaption style="text-align: center;">
    <em>여섯 세트 전체에 대한 단일 메시지 BM25와 cross-encoder reranking.</em>
  </figcaption>
</figure>

`sharegpt` 채팅과 코딩 에이전트 transcript는 즉시 서로 다른 양상을 보입니다.

- `sharegpt`에서는 BM25의 상위 30개에 거의 모든 질문의 답이 포함되며, reranking을 거치면 상위 8개 안으로 들어옵니다.
- 코딩 에이전트 transcript에서는 BM25의 상위 30개가 질문의 19%~33%에서 답을 놓치므로 reranker가 답을 확인할 수 없습니다.

`uv run baseline.py --rerankers`에 다른 cross-encoder를 적용하면 순위는 개선되지만, 놓친 답을 복구할 수는 없습니다. [데이터셋 카드](https://huggingface.co/datasets/huggingface/recall-eval)에 있는 다섯 개의 open reranker 중:

- [`Qwen3-Reranker-0.6B`](https://huggingface.co/Qwen/Qwen3-Reranker-0.6B)와 `bge-reranker-v2-m3`가 여섯 세트 전체의 평균에서 가장 높은 순위를 보입니다.
- [`gte-reranker-modernbert-base`](https://huggingface.co/Alibaba-NLP/gte-reranker-modernbert-base)는 `funes-memory`에서 가장 높은 순위를 보입니다.

<figure class="image text-center">
  <img class="mx-auto" src="https://huggingface.co/datasets/huggingface/documentation-images/resolve/main/blog/recall-eval/baseline-rerankers.svg" alt="Horizontal chart of five open cross-encoder rerankers on funes-memory, from 23M to 600M parameters: BM25 reaches 47 percent found@8 and the rerankers 54 to 58 percent against a 67 percent top-30 ceiling, with the best MRR (0.398) for gte-reranker-modernbert-base, the reranker funes uses." width="95%">
  <figcaption style="text-align: center;">
    <em><code>funes-memory</code>에서 BM25 상위 30개 메시지를 rerank하는 다섯 개의 오픈 cross-encoder.</em>
  </figcaption>
</figure>

## recall-eval에서 funes 평가하기 {#section-5}

[funes](https://github.com/huggingface/funes)는 코딩 에이전트를 위해 우리가 구축한 오픈 소스 메모리 도구입니다. transcript를 로컬에서 Lance 데이터셋으로 색인하고, 정확한 provenance와 함께 원문 그대로의 구절을 반환하는 `recall` 도구를 에이전트에 제공합니다. funes는 더 큰 다국어 reranker가 아니라 동일한 소형 `gte-reranker-modernbert-base` reranker를 로컬에서 실행하지만, hybrid search와 exchange framing을 통해 `found@8`를 단일 메시지의 한계를 훨씬 넘어 끌어올립니다.

공정하게 말하면, funes는 이 데이터셋으로 튜닝되었으므로 여기서는 홈 경기와 같습니다. 모든 실행 결과와 스크립트는 [`dacorvo/funes-recall-eval`](https://huggingface.co/datasets/dacorvo/funes-recall-eval)에 공개되어 있습니다. 다음은 여섯 세트에서 [`funes 1.14.0`](https://github.com/huggingface/funes/releases/tag/v1.14.0)가 보이는 성능입니다.

<figure class="image text-center">
  <img class="mx-auto" src="https://huggingface.co/datasets/huggingface/documentation-images/resolve/main/blog/recall-eval/funes-vs-baseline.svg" alt="Comparison of BM25, reranked BM25, and funes 1.14.0 across all six sets on found@8, MRR, and median reply size: funes reaches 82 to 92 percent found@8 on the four coding-agent sets and 98 to 99 percent on sharegpt." width="95%">
  <figcaption style="text-align: center;">
    <em>기본 설정(후보 30개에서 rerank한 hit 8개)의 <code>funes 1.14.0</code>과 단일 메시지 baseline 비교.</em>
  </figcaption>
</figure>

각 구성 요소가 얼마나 기여하는지 확인하기 위해, 각 세트에서 동일한 hybrid index를 대상으로 reranker 또는 pool shares를 끈 `funes 1.14.0`도 평가하고, exchange framing이 있을 때만 찾을 수 있는 답의 수를 세었습니다.

<figure class="image text-center">
  <img class="mx-auto" src="https://huggingface.co/datasets/huggingface/documentation-images/resolve/main/blog/recall-eval/funes-ablations.svg" alt="Three-panel chart of funes 1.14.0 across all six sets: surrounding exchange turns add 15 to 30 percentage points of found@8 on coding-agent transcripts versus at most 1 point on sharegpt, the cross-encoder reranker raises hit@1 on five of six sets (from 26 to 48 percent on funes-memory and from 18 to 49 percent on English sharegpt), and equal block-type pool shares add 4 to 6 points of found@8 on funes-memory and thomasmustier-pi-sessions." width="95%">
  <figcaption style="text-align: center;">
    <em>exchange framing, cross-encoder reranking, 블록 유형별 pool 비중이 각각 <code>funes 1.14.0</code>에 더하는 것.</em>
  </figcaption>
</figure>

- **하이브리드 semantic·키워드 검색.** 전체 메시지에 BM25를 실행하는 대신, funes는 각 블록을 chunk로 나누고 semantic search([`bge-small-en-v1.5`](https://huggingface.co/BAAI/bge-small-en-v1.5), 또는 `--multilingual`가 설정된 경우 [`multilingual-e5-small`](https://huggingface.co/intfloat/multilingual-e5-small))와 BM25를 결합하여 30개 후보 pool을 채웁니다. 이를 통해 같은 개념을 다른 단어로 표현한 구절도 가져올 수 있습니다. reranker를 꺼도 funes는 exchange framing과 함께 네 코딩 에이전트 세트에서 이미 71%~86%의 `found@8`에 도달합니다.
- **교환 프레이밍(exchange framing).** 검색 결과는 결정에 이르기까지의 논의나 확인 과정과 일치할 수 있지만, 답을 담은 메시지는 짧은 사용자 응답("두 번째 옵션으로 진행해")이거나 마무리 요약일 수 있습니다. 교환을 시작한 prompt, 어시스턴트의 마무리 메시지, 다음 prompt를 연결하면 코딩 에이전트 세트에서 `found@8`가 크게 향상됩니다(`sharegpt`에서는 거의 향상되지 않음). 동시에 중앙값 응답 크기도 관리할 수 있습니다.
- **로컬 cross-encoder reranking.** hybrid search가 30개 후보 pool을 채운 뒤, `gte-reranker-modernbert-base`로 로컬에서 reranking하면 모든 세트에서 `found@8`가 향상되고, 여섯 세트 중 다섯 세트에서 `hit@1`도 높아집니다.
- **블록 유형별 동일한 pool 비중.** 모든 블록이 하나의 pool에서 경쟁하면 reranker가 실행되기 전에 `tool_result` chunk가 대화를 밀어냅니다. 블록 유형별로 hybrid search를 한 번씩 실행하고(`text`, `thinking`, `tool_use`, `tool_result`), 각 유형에 pool의 동일한 비중을 할당하면 `funes-memory` 및 `thomasmustier-pi-sessions`에서 `found@8`가 향상됩니다. `swe-chat`에서는 변화가 거의 없고 텍스트만 사용하는 `sharegpt`에서는 변화가 없습니다.

## 메모리 도구에서 recall-eval을 실행하거나 funes를 사용해 보세요 {#section-6}

코딩 에이전트용 메모리 도구를 구축하고 있다면 [`huggingface/recall-eval`](https://huggingface.co/datasets/huggingface/recall-eval)를 clone하고, 도구가 세션 목록을 가리키도록 한 뒤 hit에 `score.py`를 실행해 보세요.

코딩 에이전트가 세션과 머신을 넘어 과거 작업을 기억하도록 하려면 `funes`를 사용할 수 있습니다. 계정이나 API key가 필요 없는 단일 로컬 바이너리이며, 소유한 비공개 Hugging Face 데이터셋으로 선택적 동기화도 지원합니다. `v1.14.0`부터는 macOS 및 Linux와 함께 Windows에서도 네이티브로 실행되며, **Google Antigravity**(`funes add agy`)가 **Claude Code**, **Codex**, **pi**, **Hermes**에 합류합니다.

macOS 및 Linux:

```bash
curl -fsSL https://huggingface.co/buckets/huggingface/funes/resolve/install.sh | sh
```


Windows(PowerShell):

```powershell
irm "https://huggingface.co/buckets/huggingface/funes/resolve/install.ps1" | iex
```


그런 다음 에이전트에 연결합니다.

```bash
funes add claude
```
