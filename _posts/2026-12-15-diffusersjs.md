---
layout: post
title: "Diffusers.js 소개: 브라우저에서 로컬 이미지, 비디오 및 음악 생성"
author: dailybot
categories: [Translation, HuggingFace]
thumbnail: /blog/assets/diffusersjs/thumbnail.png
image: assets/images/blog/posts/2026-12-15-diffusersjs/thumbnail.png
authors:
  - user: Xenova
slug: "diffusersjs"
source_url: "https://huggingface.co/blog/diffusersjs"
source_published_date: "2026-12-15"
source_published_at: "2026-12-15T00:00:00+00:00"
locale: "ko"
deduplicate_title: true
translation_status: "draft"
translator: "openai"
description: "Diffusers.js는 최첨단 diffusion 모델을 브라우저에서 로컬로 실행하는 JavaScript 라이브러리로, WebGPU kernel을 사용해 이미지 생성·편집·업스케일링, 짧은 비디오, 노래 작곡까지 기기 안에서 처리합니다. 8개 모델군과 사용법, PyTorch 대비 성능 측정을 소개합니다."
---

* TOC
{:toc}
<!--toc-->
_이 글은 Hugging Face 블로그의 [Introducing Diffusers.js: local image, video and music generation in your browser](https://huggingface.co/blog/diffusersjs)를 한국어로 번역한 글입니다._

<!-- Source: https://huggingface.co/blog/diffusersjs -->

---

<!--
Review instructions:
- Verify the Korean translation against the source post.
- Preserve technical meaning, code blocks, links, headings, model names, API names, and product names.
-->

# Diffusers.js 소개: 브라우저에서 로컬 이미지, 비디오 및 음악 생성

오늘 **[Diffusers.js](https://www.npmjs.com/package/@huggingface/diffusers)**를 공개합니다. Diffusers.js는 최첨단 diffusion 모델을 브라우저에서 로컬로 실행하는 JavaScript 라이브러리입니다. 사용자 기기의 GPU에서 custom WebGPU kernels를 사용해 이미지를 생성·편집·업스케일링하고, 짧은 비디오를 만들며, 노래까지 작곡할 수 있습니다. 서버도 API key도 필요하지 않으므로 prompt나 생성 결과가 기기 밖으로 나가지 않습니다.

<figure class="image text-center">
  <video class="mx-auto" src="https://huggingface.co/datasets/huggingface/documentation-images/resolve/main/blog/diffusersjs/diffusersjs-launch-video-small.mp4" width="100%" autoplay muted loop playsinline controls aria-label="The Diffusers.js launch video"></video>
</figure>

## 요약 {#section-1}

- **로컬에서 실행되는 8개 모델군:** Qwen-Image 2.1, FLUX.3 Klein, Ideogram 4.6, DreamLite, Bonsai Image 및 Kandinsky ImageSR 2.0을 사용한 이미지 생성, Wan 2.1을 사용한 비디오 생성, ACE-Step 1.5를 사용한 음악 생성.
- **JavaScript의 Diffusers API:** `from_pretrained`, LoRAs, schedulers, CPU offload 및 PyTorch의 것과 일치하는 seeded generators.
- **변환 단계 없음:** 모델 작성자가 공개한 형식(safetensors, GGUF, MLX 및 bitsandbytes NF4) 그대로 Hugging Face Hub에서 모델을 로드합니다.
- **빠른 실행:** 최적화된 WebGPU kernels인 [`@huggingface/kernels`](https://huggingface.co/blog/webgpu-kernels)에서 실행됩니다. [얼마나 빠른지 확인하세요](#section-5).
- **오픈 소스:** 코드는 [huggingface/diffusers.js](https://github.com/huggingface/diffusers.js)에 있습니다. 코딩 에이전트와 함께 빌드하시나요? 저장소의 [AGENTS.md](https://github.com/huggingface/diffusers.js/blob/main/AGENTS.md)를 참고하세요. 이 파일은 npm package에도 포함되어 있습니다.
- **사용해 보기:** [demo](https://huggingface.co/spaces/webgpu-kernels/diffusers.js)에서 브라우저로 이미지, 비디오 및 노래를 생성할 수 있습니다.

## Transformers.js에서 Diffusers.js로 {#section-2}

웹에서 🤗 Transformers를 사용할 수 있도록 2023년 2월에 [Transformers.js](https://github.com/huggingface/transformers.js)를 공개했습니다. 2026년 10월 한 달에만 npm에서 2,450만 회 이상 다운로드되었습니다. Diffusers는 항상 다음 목표였지만, 당시에는 기술이 준비되지 않았습니다.

- diffusion 모델은 크기가 큽니다.
- 모든 모델은 실행하기 전에 다른 형식으로 변환해야 했습니다.
- 브라우저에서 사용할 수 있는 GPU 코드는 이미지 하나를 처리하는 데 필요한 작업을 수행하기에 턱없이 느렸습니다.

이제 상황이 달라졌습니다. 최근 Hub에 [`@huggingface/kernels`](https://huggingface.co/blog/webgpu-kernels)를 공개했습니다. 실제 디바이스에서 테스트하고 벤치마크한 최적화된 WebGPU kernels입니다. 이번 릴리스에는 이러한 kernel이 257개 포함되며, Diffusers.js는 이를 기반으로 합니다. 각 모델은 JavaScript로 직접 구현되어 있으므로 Diffusers.js는 Python과 동일한 checkpoint 파일을 읽고, 이러한 kernel을 사용해 사용자의 GPU에서 실행합니다.

## 시작하기 {#section-3}

npm에서 preview 버전을 설치합니다.

```bash
npm install @huggingface/diffusers@preview
```


또는 bundler가 없는 페이지에서는 [jsDelivr](https://cdn.jsdelivr.net/npm/@huggingface/diffusers@0.0.1-preview.1) 같은 CDN에서 가져올 수 있습니다. 아래 예제는 이 import를 사용해도 동일하게 작동합니다.

```html
<script type="module">
  import { DiffusionPipeline, Generator } from "https://cdn.jsdelivr.net/npm/@huggingface/diffusers@0.0.1-preview.1";
</script>
```


> **주의:** Diffusers.js는 preview 단계이며 릴리스마다 API가 변경될 수 있습니다. 빌드에 사용하는 정확한 버전을 고정하는 것을 권장합니다(예: `--save-exact` 사용).

Diffusers.js를 사용하려면 WebGPU를 지원하는 브라우저가 필요합니다. 현재는 Chrome 또는 Edge(또는 기타 Chromium 기반 브라우저)를 권장하지만, 대부분의 주요 브라우저가 WebGPU를 지원해야 합니다. 처음 실행할 때 모델 weight(일반적으로 수 GB)를 다운로드하고, 이후 방문을 위해 캐시합니다.

최상의 성능을 위해 `chrome://flags/#enable-unsafe-webgpu`를 활성화하는 것을 권장합니다. 이 옵션은 가장 빠른 kernel이 사용하는 subgroup matrices 같은 실험적인 WebGPU 기능을 활성화합니다. 활성화하지 않아도 모든 기능은 작동하지만 더 느립니다.

Python에서 [🤗 Diffusers](https://github.com/huggingface/diffusers)를 사용해 보았다면 사용법은 이미 알고 있을 것입니다. `from_pretrained`로 checkpoint를 로드한 다음 pipeline을 호출하면 됩니다. 이 예제는 [Bonsai Image](https://huggingface.co/prism-ml/bonsai-image-ternary-4B-mlx-2bit)로 이미지를 생성하고 페이지에 표시합니다.

```js
import { DiffusionPipeline, Generator } from "@huggingface/diffusers";

const model_id = "prism-ml/bonsai-image-ternary-4B-mlx-2bit";

// Check that this browser and GPU can run the model, before downloading anything.
const { ok, reason } = await DiffusionPipeline.checkAvailability(model_id);
if (!ok) throw new Error(reason);

const pipe = await DiffusionPipeline.from_pretrained(model_id);
const { images } = await pipe({
  prompt: "An icy Bonsai tree, in a rainy forest with snowy mountains in the background, photo realistic",
  height: 1024,
  width: 1024,
  num_inference_steps: 4,
  generator: new Generator().manual_seed(0),
});

// Show the result, or download it with `await images[0].save("icy-bonsai.png")`.
document.querySelector("img").src = URL.createObjectURL(await images[0].toBlob());
```


<figure class="image text-center">
  <img class="mx-auto" src="https://huggingface.co/datasets/huggingface/documentation-images/resolve/main/blog/diffusersjs/icy-bonsai.png" alt="A snow-covered bonsai tree in a stone pot, in a rainy pine forest with snowy mountains behind it" width="60%">
  <figcaption>이 예제가 만드는 이미지.</figcaption>
</figure>

다음 몇 가지를 알아 두세요.

- 각 pipeline은 한 번에 하나의 생성만 실행하므로, 다음 생성 전에 각 호출을 `await`해야 합니다.
- 작업이 끝나면 `await pipe.dispose()`가 GPU memory를 해제합니다.
- `DiffusionPipeline`는 checkpoint에 맞는 pipeline class를 선택합니다. 대신 `Flux2KleinPipeline`처럼 해당 class를 직접 import하면 bundler가 다른 class를 제외할 수 있습니다.

<details>
<summary>Python에서 넘어오기</summary>

호출 방식은 동일하지만 몇 가지 규칙이 있습니다.

- Keyword arguments는 하나의 options object가 됩니다.
- 로드하거나 실행하는 모든 작업은 `await`됩니다.
- 이름은 Python 표기를 유지합니다.

| Diffusers (Python) | Diffusers.js |
| --- | --- |
| `pipe = WanPipeline.from_pretrained(model_id, torch_dtype=torch.bfloat16)` | `const pipe = await WanPipeline.from_pretrained(model_id, { dtype: "bfloat16" })` |
| `frames = pipe(prompt=prompt, num_frames=33).frames[0]` | `const { frames } = await pipe({ prompt, num_frames: 33 })` |
| `generator=torch.Generator().manual_seed(0)` | `generator: new Generator().manual_seed(0)` |
| `pipe.load_lora_weights(repo_id, weight_name=name)` | `await pipe.load_lora_weights(repo_id, { weight_name: name })` |
| `pipe.scheduler = Scheduler.from_config(pipe.scheduler.config, shift=1)` | `pipe.scheduler = Scheduler.from_config(pipe.scheduler.config, { shift: 1 })` |
| `pipe.enable_model_cpu_offload()` | `pipe.enable_model_cpu_offload()` |
| `export_to_video(frames, "video.mp4", fps=16)` | `await export_to_video(frames[0], "video.mp4", 16)` |

</details>

## 무엇을 만들 수 있나요? {#section-4}

이번 첫 릴리스는 엄선하고 테스트한 모델 모음입니다. checkpoint를 목록에 추가하기 전에 브라우저에서 seeded run을 실행하고 Python Diffusers pipeline과 비교합니다. 각 모델에는 Diffusers.js가 기본으로 로드하는 Hub repository 링크가 있습니다.

| 모델 | 작업 | 기본 repository | 형식 | 다운로드 | 라이선스 |
| --- | --- | --- | --- | ---: | --- |
| [Qwen-Image 2.1](#qwen-image-21) | Text-to-image, image editing | [`unsloth/Qwen-Image-2.1-Turbo-GGUF`](https://huggingface.co/unsloth/Qwen-Image-2.1-Turbo-GGUF) | GGUF | 9.3 GB | Qwen research |
| [FLUX.3 Klein](#flux3-klein) | Text-to-image | [`unsloth/flux-3-image-klein-GGUF`](https://huggingface.co/unsloth/flux-3-image-klein-GGUF) | GGUF | 13.1 GB | FLUX Kommunity License |
| [Ideogram 4.6](#ideogram-46) | Text-to-image | [`ideogram-ai/Ideogram-4.6-dev-nf4`](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev-nf4) | bitsandbytes NF4 | 9.7 GB | Non-commercial (gated) |
| [DreamLite](#dreamlite) | Text-to-image | [`carlofkl/DreamLite-mobile`](https://huggingface.co/carlofkl/DreamLite-mobile) | safetensors | 3.6 GB | CC BY-NC 4.0 |
| [Bonsai Image](#section-3) | Text-to-image | [`prism-ml/bonsai-image-ternary-4B-mlx-2bit`](https://huggingface.co/prism-ml/bonsai-image-ternary-4B-mlx-2bit) | MLX 2-bit | 3.9 GB | Apache 2.0 |
| [Kandinsky ImageSR 2.0](#kandinsky-imagesr-20) | Upscaling (2×, 4×) | [`kandinskylab/Kandinsky-ImageSR-2.0-GGUF`](https://huggingface.co/kandinskylab/Kandinsky-ImageSR-2.0-GGUF) | GGUF | 4.4 GB | MIT |
| [Wan 2.1 1.3B](#wan-21) | Text-to-video | [`Wan-AI/Wan2.1-T2V-1.3B-Diffusers`](https://huggingface.co/Wan-AI/Wan2.1-T2V-1.3B-Diffusers) | safetensors + GGUF | 6.7 GB | Apache 2.0 |
| [ACE-Step 1.5 XL Turbo](#ace-step-15) | Text-to-music | [`ACE-Music/acestep-v15-xl-turbo-diffusers`](https://huggingface.co/ACE-Music/acestep-v15-xl-turbo-diffusers) | safetensors | 10.8 GB | MIT |

`SUPPORTED_MODELS`에는 library가 지원하는 모든 repository가 나열되어 있습니다. 여기에는 이러한 모델의 다른 버전(Qwen-Image 2.1 base 및 Bonsai Image 1-bit 등), 해당 LoRA 및 빠른 Qwen-Image preview를 위한 작은 autoencoder도 포함됩니다. 아래 예제는 모두 seeded되어 있으므로 표시된 이미지, 비디오 또는 노래를 생성합니다.

### Qwen-Image 2.1

[Qwen-Image 2.1](https://huggingface.co/Qwen/Qwen-Image-2.1)는 prompt에서 이미지를 생성하고, 제공한 사진을 편집하거나 결합합니다. prompt에서 사진을 "Picture 1", "Picture 2" 등으로 지칭하면 됩니다. Turbo는 8-step 버전입니다.

<figure class="image text-center">
  <img class="mx-auto" src="https://huggingface.co/datasets/huggingface/documentation-images/resolve/main/blog/diffusersjs/qwen-poster.png" alt="A hand-drawn chemistry study poster titled 'Chemical Reactions and Equations', with the equation Fe + CuSO4 → FeSO4 + Cu, a reactivity series, a table comparing iron and copper, and an iron nail before and after a dip in copper sulfate solution" width="60%">
  <figcaption>The poster the example below makes, from the prompt in the <a href="https://huggingface.co/Qwen/Qwen-Image-2.1-Turbo">Qwen-Image 2.1 Turbo model card</a>.</figcaption>
</figure>

<details>
<summary>코드</summary>

```js
import { Generator, QwenImage21Pipeline } from "@huggingface/diffusers";

// For the base model, use "unsloth/Qwen-Image-2.1-GGUF" (see the LoRA example below).
// Pick a smaller or larger quantization with { gguf_file: "qwen-image-2.1-turbo-Q3_K_M.gguf" }.
const pipe = await QwenImage21Pipeline.from_pretrained("unsloth/Qwen-Image-2.1-Turbo-GGUF");

// The model card's poster prompt
const prompt =
  'A vertically oriented educational chemistry study poster fills the frame, designed like a ' +
  'hand-drawn classroom notes page with a clean white background, thick dark navy-blue outer ' +
  'border, and thin inner navy rectangular border lines. The overall aesthetic is colorful, ' +
  'high-contrast, and hand-lettered in a signature Topper style using marker and watercolor ' +
  'effects. At the top left, a small header in black handwriting reads "Topper’s Notes", accented ' +
  'by short decorative navy strokes radiating from it. Centered across the top is the main lesson ' +
  'heading in large stylized black-and-yellow bold lettering: "Science – Chapter 1:" followed below ' +
  'by the much larger title "Chemical Reactions and Equations". The title has energetic yellow ' +
  'highlighter strokes underneath and small sparkle doodles nearby. At the top right, inside a ' +
  'small outlined page-number box, the label reads "Page X". Below the header, a wide rounded ' +
  'rectangle framed in dark navy contains a pink brush-stroke highlight banner with the subheading ' +
  '"IMPORTANT CHEMICAL EQUATION:" in black. Inside the same equation panel, the reaction is written ' +
  'very large as "Fe + CuSO₄ → FeSO₄ + Cu". The symbol "Fe" is highlighted in bright orange with an ' +
  'underline, "CuSO₄" is vivid blue and underlined, "FeSO₄" is bright green and underlined, and ' +
  '"Cu" is metallic bronze and underlined. Beneath the left side of the equation is a lavender ' +
  'rounded label connected by a leader line to the iron component; it says "Reactants" and below it ' +
  '"(before the reaction)", with "Reactants" colored purple and underlined. Beneath the right side ' +
  'is a matching pale-green rounded label connected by a leader line to the products; it says ' +
  '"Products" and below it "(after the reaction)", with "Products" colored green and underlined. ' +
  'Along the lower part of this equation box are stylized ball-and-stick molecule models and atomic ' +
  'orbital drawings: a silver-gray sphere labeled "Fe" sits left of center, another cluster shows ' +
  'gray, red, and white spheres representing sulfate groups around blue and green atoms, and a ' +
  'copper-colored sphere appears near the right. Small atom-and-orbit icons sit along the bottom ' +
  'edge of the panel in blue, green, and brown outline styles. The middle portion is enclosed by a ' +
  'large dashed green rounded rectangle titled "REACTIVITY CONCEPT" in green uppercase letters with ' +
  'decorative rays. On the left side of this section, a stepped vertical reactivity-series ladder ' +
  'is drawn with alternating colored horizontal blocks. From top to bottom it lists "K", "Na", ' +
  '"Ca", "Mg", "Al", "Zn", "Fe" with a green oval callout reading "(More reactive)", then continues ' +
  'downward with "Cu", "Ag", "Hg", "Pt", "Au" with an orange oval callout reading "(Less ' +
  'reactive)". Each step is marked by a dark upward-pointing triangular arrow, showing decreasing ' +
  'reactivity downward. In the central-right area, full body text as follows: "Iron (Fe) is higher ' +
  'in the reactivity series than Copper (Cu). This makes Iron more reactive." Below this definition ' +
  'is a visual arrow sequence of overlapping circles: orange "Fe" overlaps blue "Cu", followed by a ' +
  'red arrow pointing toward the phrase "→ More displacement ↓ less reactivity". Under it, a ' +
  'prominent statement in dark handwriting reads "More reactive element displaces less reactive ' +
  'element", emphasized with a bright pink marker underline. On the right, a shield-like badge with ' +
  'a navy outline and light interior contains the bold contrasting font label "DISPLACEMENT ' +
  'REACTION". Below the badge, full body text as follows: "A more reactive element displaces a less ' +
  'reactive element from its compound." The badge includes an internal miniature illustration of ' +
  'circular electron shells and colored particles, reinforcing the chemistry theme. Directly below ' +
  'the reactivity concept box, a smaller rounded rectangular table titled "PROPERTY COMPARISON" ' +
  'compares Iron and Copper. The table has three columns: "IRON (Fe)", "COPPER (Cu)", and a central ' +
  'property column. Row one reads "Reactivity series position" with Iron shown as "Higher (more ' +
  'reactive)" and Copper shown as "Lower (less reactive)". Row two reads "Displaces hydrogen from ' +
  'acids" with Iron marked "Yes" and Copper marked "No". Row three reads "Displaced by other ' +
  'metals" with Iron shown as "Displaced by Zn, Mg, Al, etc." and Copper shown as "Displaced by Fe, ' +
  'Zn, Mg, etc.". Row four reads "Oxidation tendency" with Iron shown as "Gets oxidized easily" and ' +
  'Copper shown as "Does not get oxidized easily". Row five reads "Useful property" with Iron ' +
  'described as "Used where strength & corrosion resistance needed" and Copper described as "Used ' +
  'where conductivity & corrosion resistance needed". The table uses thin navy grid lines, orange ' +
  'tinting for the iron column, pale blue tinting for the copper column, black condensed ' +
  'handwriting, and green checkmarks next to positive traits and red crosses next to limitations. ' +
  'The lower half introduces a large illustrated experiment section with a cream highlight behind ' +
  'the title "BEFORE/AFTER IRON NAIL EXPERIMENT" in bold dark navy uppercase letters. The section ' +
  'is split visually into a left "Before" state and a right "After" state. On the left, a beaker ' +
  'filled with bright blue solution contains a shiny silver iron nail standing diagonally. The ' +
  'beaker label reads "CuSO₄(aq)" in blue, and the bottom label near the nail reads "Fe(s)". A ' +
  'rounded annotation box beside the beaker says "Initial State: Blue Solution & Silver Nail". Two ' +
  'glass test tubes stand to the right of this beaker: the upper test tube is filled with blue ' +
  'solution and labeled "CuSO₄(aq)", while the lower one contains a pale green liquid. Red and blue ' +
  'directional arrows connect these visual elements to explanations: one red arrow points toward ' +
  'the nail with the text "Copper gets deposited", and one blue arrow points toward the liquid with ' +
  'the text "Solution turns pale green". On the right side of the experiment section, another ' +
  'beaker shows the after state with the iron nail now coated in brown copper deposits. Its ' +
  'solution is faded to a pale greenish-blue, and the beaker label reads "FeSO₄(aq)" in green. A ' +
  'nearby rounded annotation box says "Final State: Pale Green Solution & Brown Coated Nail". To ' +
  'the far right are additional test tubes and ion symbols: a test tube containing blue liquid ' +
  'labeled "CuSO₄(aq)" with the note "Blue colour due to Cu²⁺ ions", and a lower test tube ' +
  'containing pale green liquid labeled "FeSO₄(aq)" with the note "Pale green due to Fe²⁺ ions". ' +
  'Beside them are ion diagrams labeled "Cu²⁺(aq)" and "Fe²⁺(aq)", shown as colored charged ' +
  'particles encircled by simple electron-shell rings; the copper ion uses blue particles and the ' +
  'iron ion uses green particles. Small sparkles, arrows, and dashed guide lines emphasize the ' +
  'transformation from blue copper sulfate solution to pale green iron sulfate solution. Near the ' +
  'bottom, a horizontal summary strip has a blue star icon followed by the heading "SUMMARY". Full ' +
  'body text as follows: "In this reaction, Iron (Fe) displaces Copper (Cu) from Copper Sulphate ' +
  '(CuSO₄) solution to form Iron(II) Sulphate (FeSO₄) solution and Copper (Cu)." To the lower left, ' +
  'a bordered key-points box titled "KEY POINTS" lists three starred bullet statements: "Iron is ' +
  'above copper in the reactivity series.", "Fe displaces Cu from CuSO₄ solution.", and "Result: ' +
  'Blue solution turns pale green; copper metal deposits on iron nail." At the very bottom, inside ' +
  'the footer border, spaced text reads "CHEMISTRY • CHANGE IS EVERYWHERE • TOPPER’S NOTES", ' +
  'flanked by small leaf-like ornaments and thin horizontal divider lines. The entire page uses ' +
  'dark navy borders and headings, bright highlighter strokes, watercolor shading, realistic ' +
  'glassware illustrations, and playful scientific doodles to present a chemistry lesson clearly ' +
  'and attractively.';

// Pass one or more pictures as `image` to edit them (see the LoRA example below).
const { images } = await pipe({
  prompt,
  height: 2528,
  width: 1696,
  generator: new Generator().manual_seed(0),
});
```


</details>

### FLUX.3 Klein

Black Forest Labs의 [FLUX.3 Klein](https://huggingface.co/black-forest-labs/flux-3-image-klein)은 distilled text-to-image 모델입니다. Diffusers에서와 마찬가지로 `ModularPipeline`를 통해 로드합니다.

<figure class="image text-center">
  <img class="mx-auto" src="https://huggingface.co/datasets/huggingface/documentation-images/resolve/main/blog/diffusersjs/flux-kyoto.png" alt="A quiet lane of dark wooden houses under a red maple tree, with fallen red leaves on the road" width="60%">
  <figcaption>"A quiet street in Kyoto in autumn, red maple leaves, wooden houses, soft evening light, film photo"</figcaption>
</figure>

<details>
<summary>코드</summary>

```js
import { Generator, ModularPipeline } from "@huggingface/diffusers";

const pipe = await ModularPipeline.from_pretrained("unsloth/flux-3-image-klein-GGUF");
await pipe.load_components();

const [image] = await pipe({
  prompt: "A quiet street in Kyoto in autumn, red maple leaves, wooden houses, soft evening light, film photo",
  generator: new Generator().manual_seed(0),
  output: "images",
});
```


</details>

### Ideogram 4.6

[Ideogram 4.6](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev-nf4)은 이번 릴리스에서 가장 큰 모델입니다. Ideogram이 공개한 4-bit NF4 checkpoint로 실행됩니다. 기본적으로 2048×2048 해상도로 생성하며, 1024×1024는 훨씬 빠릅니다. 또한 [DMD2 LoRA](https://huggingface.co/linoyts/Ideogram-4.6-dev-DMD2-2steps)를 사용하면 12 steps를 2 steps로 줄일 수 있습니다.

이 모델은 gated 모델이므로 로그인한 상태에서 Hub에서 라이선스를 수락한 다음, Hugging Face [access token](https://huggingface.co/settings/tokens)을 `token`로 전달해야 합니다. demo를 빌드한다면 페이지가 로드된 후(예: password field에서) token을 요청하고, token을 하드코딩하거나 bundle에 포함하지 마세요.

<figure class="image text-center">
  <div style="display: flex; gap: 8px;">
    <img src="https://huggingface.co/datasets/huggingface/documentation-images/resolve/main/blog/diffusersjs/ideogram-open-late.png" alt="A neon sign reading 'Open Late' glows in the window of a dark, empty diner" style="flex: 1; min-width: 0; width: 100%;">
    <img src="https://huggingface.co/datasets/huggingface/documentation-images/resolve/main/blog/diffusersjs/ideogram-visit-the-moon.png" alt="A flat-color travel poster reading 'VISIT THE MOON', with a large moon over orange mountains and a crater" style="flex: 1; min-width: 0; width: 100%;">
    <img src="https://huggingface.co/datasets/huggingface/documentation-images/resolve/main/blog/diffusersjs/ideogram-fresh-bread.png" alt="A weathered wooden sign reading 'Fresh Bread' hangs on chains in front of a bakery door" style="flex: 1; min-width: 0; width: 100%;">
  </div>
  <figcaption>"A neon sign that reads 'Open Late' in the window of a rainy diner at night" (the example below), "A vintage travel poster that reads 'VISIT THE MOON', bold lettering, flat colors" and "A hand-painted wooden sign that reads 'Fresh Bread' above a bakery door, morning light".</figcaption>
</figure>

<details>
<summary>코드</summary>

```js
import { Generator, Ideogram46Pipeline } from "@huggingface/diffusers";

const pipe = await Ideogram46Pipeline.from_pretrained("ideogram-ai/Ideogram-4.6-dev-nf4", {
  token: tokenInput.value, // the user's own token, entered at runtime
});
const { images } = await pipe({
  prompt: "A neon sign that reads 'Open Late' in the window of a rainy diner at night",
  height: 1024,
  width: 1024,
  generator: new Generator().manual_seed(0),
});
```


2 steps를 사용하려면 DMD2 LoRA(모델과 마찬가지로 non-commercial)를 로드하고 `num_inference_steps: 2`를 전달합니다.

```js
await pipe.load_lora_weights("linoyts/Ideogram-4.6-dev-DMD2-2steps");
```


</details>

### DreamLite

[DreamLite](https://huggingface.co/carlofkl/DreamLite-mobile)는 경량 text-to-image 모델입니다. 4 steps로 1024×1024 이미지를 생성합니다.

<figure class="image text-center">
  <div style="display: flex; gap: 8px;">
    <img src="https://huggingface.co/datasets/huggingface/documentation-images/resolve/main/blog/diffusersjs/dreamlite-lighthouse.png" alt="An oil painting of a white lighthouse with two lit towers on a cliff above the sea at dusk" style="flex: 1; min-width: 0; width: 100%;">
    <img src="https://huggingface.co/datasets/huggingface/documentation-images/resolve/main/blog/diffusersjs/dreamlite-balloon.png" alt="A watercolor of a striped hot air balloon over lavender fields at sunrise" style="flex: 1; min-width: 0; width: 100%;">
    <img src="https://huggingface.co/datasets/huggingface/documentation-images/resolve/main/blog/diffusersjs/dreamlite-ramen.png" alt="A bowl of ramen topped with an egg and greens, with chopsticks resting on the rim" style="flex: 1; min-width: 0; width: 100%;">
  </div>
  <figcaption>"A lighthouse on a cliff at dusk, oil painting" (the example below), "A hot air balloon over lavender fields at sunrise, watercolor" and "A bowl of ramen with a soft-boiled egg, food photography".</figcaption>
</figure>

<details>
<summary>코드</summary>

```js
import { DreamLiteMobilePipeline, Generator } from "@huggingface/diffusers";

const pipe = await DreamLiteMobilePipeline.from_pretrained("carlofkl/DreamLite-mobile");
const { images } = await pipe({
  prompt: "A lighthouse on a cliff at dusk, oil painting",
  generator: new Generator().manual_seed(0),
});
```


</details>

### Kandinsky ImageSR 2.0

[Kandinsky ImageSR 2.0](https://huggingface.co/kandinskylab/Kandinsky-ImageSR-2.0-GGUF)는 한 번의 step으로 이미지를 2× 또는 4× 업스케일링하거나, 원래 크기에서 이미지를 정리합니다. 0부터 8까지의 `creativity`가 추가할 수 있는 새로운 디테일의 양을 설정합니다.

<figure class="image text-center">
  <img class="mx-auto" src="https://huggingface.co/datasets/huggingface/documentation-images/resolve/main/blog/diffusersjs/upscaling.gif" alt="A slider moves across an illustration of a bird's nest with three eggs, showing the blurry original and the sharp upscaled version" width="90%">
  <figcaption>Kandinsky ImageSR 2.0 적용 전후.</figcaption>
</figure>

<details>
<summary>코드</summary>

```js
import { ModularPipeline } from "@huggingface/diffusers";

const pipe = await ModularPipeline.from_pretrained("kandinskylab/Kandinsky-ImageSR-2.0-GGUF");
await pipe.load_components({ dtype: "bfloat16" }); // as in Diffusers; runs in float16 on WebGPU

const [upscaled] = await pipe({ image: picture, upscale_factor: 4, creativity: 4 });
```


</details>

### Wan 2.1

[Wan 2.1](https://huggingface.co/Wan-AI/Wan2.1-T2V-1.3B-Diffusers)은 prompt를 최대 5초 길이, 초당 16프레임의 비디오로 변환합니다. [CausVid LoRA](https://huggingface.co/Kijai/WanVideo_comfy)를 사용하면 4 steps로 줄어들어 브라우저에서 실용적으로 생성할 수 있습니다. 이 LoRA는 non-commercial 용도로만 라이선스가 부여된다는 점에 유의하세요. LoRA를 사용하지 않는 경우 `guidance_scale: 5`와 함께 약 30 steps를 사용합니다.

<figure class="image text-center">
  <video class="mx-auto" src="https://huggingface.co/datasets/huggingface/documentation-images/resolve/main/blog/diffusersjs/wan-fox.mp4" width="90%" autoplay muted loop playsinline></video>
  <figcaption>눈 덮인 자작나무 숲을 달리는 붉은 여우. 아래 예제가 만들었습니다.</figcaption>
</figure>

<details>
<summary>코드</summary>

```js
import { Generator, WanPipeline, export_to_video } from "@huggingface/diffusers";

const pipe = await WanPipeline.from_pretrained("Wan-AI/Wan2.1-T2V-1.3B-Diffusers");
await pipe.load_lora_weights("Kijai/WanVideo_comfy"); // CausVid

const { frames } = await pipe({
  prompt:
    "A red fox trots from left to right across fresh snow in a quiet birch forest. " +
    "The camera tracks alongside at the fox’s eye level in a single continuous shot. " +
    "Each paw sinks slightly into the snow and kicks up a small puff. " +
    "Nearby birch trunks slide past faster than the distant trees. " +
    "Soft blue winter shadows, warm late-afternoon rim light on the fox’s fur.",
  height: 480,
  width: 832,
  num_frames: 81, // 5 seconds; a smaller size or fewer frames is faster
  num_inference_steps: 4,
  guidance_scale: 1,
  generator: new Generator().manual_seed(0),
});

const video = await export_to_video(frames[0], undefined, 16); // an MP4 Blob
document.querySelector("video").src = URL.createObjectURL(video);
```


</details>

<figure class="image text-center">
  <div style="display: flex; gap: 8px;">
    <div style="flex: 3; min-width: 0; display: flex; flex-direction: column; gap: 8px;">
      <video src="https://huggingface.co/datasets/huggingface/documentation-images/resolve/main/blog/diffusersjs/wan-espresso.mp4" style="width: 100%;" autoplay muted loop playsinline aria-label="Espresso pours from a spout into a white cup"></video>
      <video src="https://huggingface.co/datasets/huggingface/documentation-images/resolve/main/blog/diffusersjs/wan-cat.mp4" style="width: 100%;" autoplay muted loop playsinline aria-label="A tabby and white cat walks through grass toward the camera"></video>
    </div>
    <video src="https://huggingface.co/datasets/huggingface/documentation-images/resolve/main/blog/diffusersjs/wan-moon-jelly.mp4" style="flex: 2; min-width: 0; width: 100%; object-fit: cover;" autoplay muted loop playsinline aria-label="A moon jellyfish drifts through green water"></video>
  </div>
  <figcaption>Wan 2.1의 추가 클립. 가로와 세로 방향.</figcaption>
</figure>

### ACE-Step 1.5

[ACE-Step 1.5 XL Turbo](https://huggingface.co/ACE-Music/acestep-v15-xl-turbo-diffusers)는 설명과 가사로 48 kHz stereo 오디오 형식의 노래를 만듭니다. `[Verse]` 및 `[Chorus]` 같은 section tag가 가사의 구조를 지정하고, `vocal_language`가 노래를 부를 언어를 설정합니다.

<figure class="text-center">
  <audio class="mx-auto w-full max-w-md" controls src="https://huggingface.co/datasets/huggingface/documentation-images/resolve/main/blog/diffusersjs/ace-porch-light.mp3"></audio>
  <figcaption>"Intimate indie folk ballad, fingerpicked acoustic guitar, warm male vocals, gentle waltz feel", at 76 BPM in D major.</figcaption>
</figure>

<figure class="text-center">
  <audio class="mx-auto w-full max-w-md" controls src="https://huggingface.co/datasets/huggingface/documentation-images/resolve/main/blog/diffusersjs/ace-city-lights.mp3"></audio>
  <figcaption>"Upbeat synth-pop, punchy drums, bright female vocals, catchy hook", at 118 BPM in A minor, with the lyrics "City lights are humming low / Every window starts to glow / We run until the morning comes".</figcaption>
</figure>

<details>
<summary>코드</summary>

```js
import { AceStepPipeline, Generator } from "@huggingface/diffusers";

const pipe = await AceStepPipeline.from_pretrained("ACE-Music/acestep-v15-xl-turbo-diffusers");
const { audios } = await pipe({
  prompt: "Intimate indie folk ballad, fingerpicked acoustic guitar, warm male vocals, gentle waltz feel",
  lyrics: "[Verse]\nThe kettle hums a quiet tune\nYour coat still hangs beside the door\n\n[Chorus]\nSo leave the porch light on for me",
  audio_duration: 60,
  bpm: 76,
  keyscale: "D major",
  generator: new Generator().manual_seed(0),
});

document.querySelector("audio").src = URL.createObjectURL(audios[0].toBlob()); // a WAV
```


</details>

## 성능 {#section-5}

Apple M4 Max가 탑재된 MacBook Pro에서 각 모델의 denoising step 하나를 Diffusers.js와 Python Diffusers(PyTorch 2.14, MPS backend)로 동일한 GPU에서 측정했습니다. denoising에 걸리는 시간을 추정하려면 steps 수(Kandinsky의 경우 tiles 수)를 곱하면 됩니다. 1×보다 큰 speedup은 Diffusers.js가 더 빠르다는 뜻입니다.

| 모델 | 한 step | Diffusers.js¹ | PyTorch² | 속도 향상 |
| --- | --- | ---: | ---: | ---: |
| Qwen-Image 2.1 Turbo | 1024×1024 image | **5.77 s** | 6.56 s | 1.14× |
| FLUX.3 Klein | 1024×1024 image | **3.56 s** | 4.20 s | 1.18× |
| DreamLite | 1024×1024 image | **276 ms** | 280 ms | 1.01× |
| Kandinsky ImageSR 2.0 | 1024×1024 tile | **3.77 s** | 3.83 s | 1.02× |
| Wan 2.1 + CausVid LoRA | 33 frames at 480×832 | 6.63 s | 6.63 s | 1.00× |
| ACE-Step 1.5 XL Turbo | 60 s song | **593 ms** | 599 ms | 1.01× |
| Bonsai Image | 1024×1024 image | 2.76 s | n/a³ | n/a |
| Ideogram 4.6 | 1024×1024 image | 9.09 s | n/a³ | n/a |

¹ `enable-unsafe-webgpu`가 활성화하는 실험적인 WebGPU 기능을 사용했습니다. 이 기능을 통해 가장 빠른 kernel이 subgroup matrices를 사용할 수 있습니다([시작하기](#section-3) 참조). Diffusers.js는 Chrome의 WebGPU 구현인 Dawn에서 실행했습니다.

² 두 backend 모두 동일한 weight를 사용했습니다. 위 예제의 GGUF 파일(Qwen-Image와 FLUX.3은 4-bit, Kandinsky는 8-bit), DreamLite와 ACE-Step의 bfloat16 checkpoint, 그리고 Wan의 float16 checkpoint(`dtype: "float16"`)입니다. Wan을 제외하면 PyTorch는 bfloat16으로, Diffusers.js는 float32로 계산합니다. 현재 WebGPU가 bfloat16을 지원하지 않기 때문입니다.

³ 동일한 weight를 사용한 PyTorch 실행은 없습니다. Python의 Diffusers는 Bonsai Image의 2-bit MLX weight를 로드할 수 없으며, Ideogram 4.6의 NF4 weight는 CUDA 또는 ROCm에서 Ideogram 자체 코드로만 실행됩니다.

각 실행에서 첫 번째 step은 건너뛰고 나머지 steps의 실행 시간 중앙값을 측정했습니다. 따라서 model loading, shader compilation, prompt encoding 및 decoding은 제외됩니다. Qwen-Image, Kandinsky 및 Wan에서는 두 backend를 모두 두 가지 순서로 실행하고, 각 backend에 대해 두 중앙값의 평균을 계산했습니다.

작은 차이는 실행마다 발생하는 변동 범위에 포함될 수 있습니다. Wan에서 Diffusers.js는 step당 6.61 s와 6.65 s가 걸렸고, PyTorch는 6.72 s와 6.55 s가 걸렸습니다. 두 backend 모두 두 번의 비교 중 한 번은 더 빨랐습니다.

## 기능 {#section-6}

Diffusers.js는 브라우저 앱에서 가장 중요한 Diffusers 기능을 지원합니다. [API reference](https://github.com/huggingface/diffusers.js/blob/main/index.d.ts)에 모든 option이 문서화되어 있습니다.

- **LoRA adapters:** `load_lora_weights`가 Hub에서 adapter를 로드하고, `set_adapters`가 strength를 설정합니다. Few-step LoRA를 사용하면 브라우저에서 대형 모델을 실용적으로 사용할 수 있습니다(아래 참조).
- **CPU offload:** `enable_model_cpu_offload()`는 메모리가 적은 device를 위해 한 번에 하나의 component(text encoder, denoiser 또는 decoder)만 GPU에 유지합니다. `_exclude_from_cpu_offload`는 지정한 component를 유지합니다.
- **재현 가능한 seed:** `new Generator().manual_seed(42)`는 PyTorch의 CPU generator와 동일한 시작 noise를 생성하고, `new Generator("mps")`는 Apple의 MPS backend와 일치합니다.
- **실시간 preview:** `callback_on_step_end`는 각 step 후의 latent를 제공하며, `pipe.decode_latents`는 이를 이미지로 변환합니다. 작은 autoencoder인 [`madebyollin/taeqi2_1`](https://huggingface.co/madebyollin/taeqi2_1)를 사용하면 비용을 줄일 수 있습니다.
- **진행 상황 및 취소:** `progress_callback`는 download, loading 및 각 denoising step을 보고하고, `signal`로 전달한 `AbortSignal`는 steps 사이에서 호출을 중지합니다.
- **모듈형 pipeline:** 모든 모델은 Diffusers의 새롭고 조합 가능한 API인 `ModularPipeline`를 통해서도 로드할 수 있습니다.
- **그 외:** `from_config`로 교체할 수 있는 schedulers와, 변화가 적은 steps에서 작업을 건너뛰는 Wan용 first-block cache가 있습니다.

<details>
<summary>예제: DMD2 LoRA로 Qwen-Image를 두 step에 실행하기</summary>

이렇게 하면 Qwen-Image 2.1 base 모델이 LoRA를 학습할 때 사용한 schedule에 따라 2-step generator 및 editor로 변환됩니다. 여기서는 [Qwen-Image 2.1 Turbo model card](https://huggingface.co/Qwen/Qwen-Image-2.1-Turbo)의 스케치와 model card의 prompt를 사용해 사진으로 변환합니다.

```js
import { FlowMatchEulerDiscreteScheduler, Generator, QwenImage21Pipeline } from "@huggingface/diffusers";

const pipe = await QwenImage21Pipeline.from_pretrained("unsloth/Qwen-Image-2.1-GGUF");
await pipe.load_lora_weights("linoyts/Qwen-Image-2.1-DMD2-2steps", {
  weight_name: "pytorch_lora_weights_v1_5.safetensors",
  adapter_name: "dmd2",
});
pipe.scheduler = FlowMatchEulerDiscreteScheduler.from_config(pipe.scheduler.config, {
  use_dynamic_shifting: false,
  shift: 1,
  shift_terminal: null,
});

// A picture is any ImageData, or an image a pipeline returned.
const response = await fetch("https://huggingface.co/Qwen/Qwen-Image-2.1-Turbo/resolve/main/assets/turbo-boat-input.png");
const bitmap = await createImageBitmap(await response.blob()); // or a file: input.files[0]
const context = new OffscreenCanvas(bitmap.width, bitmap.height).getContext("2d");
context.drawImage(bitmap, 0, 0);
const sketch = context.getImageData(0, 0, bitmap.width, bitmap.height);

const { images } = await pipe({
  prompt:
    "Create a photorealistic photograph of the motor yacht from the input sketch, sailing on open " +
    "sea, captured in full side profile with the camera at water level. Build the vessel with the " +
    "structure shown in the input sketch: a long low hull; one tall mast stepped forward with a " +
    "small cross-tree platform near its top; a wheelhouse superstructure with an open bridge wing " +
    "just behind the mast; a midships deckhouse carrying a row of four rectangular windows with a " +
    "lifeboat stowed on its roof; a rectangular funnel behind that deckhouse; an aft deckhouse " +
    "with a row of three rectangular windows and a second lifeboat above it; thin railings along " +
    "every deck edge; the hull side pierced by one small square window at the bow, an upper line " +
    "of five round portholes on the raised forward section, and a lower line of nine round " +
    "portholes along the main hull. Paint the hull black, the superstructures and the mast white, " +
    "and the funnel yellow. Set the yacht broadside on a calm deep-blue sea with a low gentle " +
    "swell and a thin white wake trailing from the bow, the straight horizon crossing behind the " +
    "funnel top, under a clear sky with soft scattered clouds; sunlight from the front left " +
    "lights the white superstructures and leaves a bright reflection path on the water beside the " +
    "hull with a soft contact shadow along the waterline; the entire vessel fits inside the frame " +
    "with open water in the foreground and sky above.",
  image: sketch,
  height: 768,
  width: 1344,
  num_inference_steps: 2,
  generator: new Generator().manual_seed(0),
});

pipe.set_adapters("dmd2", 0.8); // change its strength
pipe.unload_lora_weights();      // or remove it
```


<figure class="image text-center">
  <img class="mx-auto" src="https://huggingface.co/datasets/huggingface/documentation-images/resolve/main/blog/diffusersjs/qwen-yacht-sketch.png" alt="A pencil sketch of a long motor yacht in side view, with a mast, a wheelhouse, two lifeboats, a funnel and rows of portholes" width="90%">
  <img class="mx-auto" src="https://huggingface.co/datasets/huggingface/documentation-images/resolve/main/blog/diffusersjs/qwen-yacht.png" alt="The same yacht as a photo in warm evening light, with a black hull, white decks, two lifeboats and a yellow funnel, sailing on a calm blue sea" width="90%">
  <figcaption>스케치와, 이 예제가 두 step으로 만든 사진.</figcaption>
</figure>

</details>

<details>
<summary>예제: CPU offload</summary>

브라우저는 GPU memory가 얼마나 있는지 알려줄 수 없으며, 이 모델들은 크기가 큽니다. offloading을 사용하면 각 component가 해당 stage 후 해제되고, 다음 호출 때 브라우저 cache에서 다시 로드됩니다.

```js
pipe.enable_model_cpu_offload();
pipe._exclude_from_cpu_offload = ["text_encoder"]; // keep the text encoder on the GPU
```


offloading을 사용하지 않으면 첫 번째 호출 후 모든 component가 GPU에 계속 유지되므로 이후 호출에서는 loading을 건너뜁니다.

</details>

## 제한 사항 및 향후 작업 {#section-7}

이번 릴리스는 첫 번째 preview이므로 다음 몇 가지를 염두에 두어야 합니다.

- **엄선된 모델만 지원합니다.** `from_pretrained`는 `SUPPORTED_MODELS`에 나열된 repository만 로드하며, 각 repository는 Python Diffusers와 대조하여 확인되었습니다. 동일한 architecture의 다른 checkpoint도 아직 허용되지 않습니다.
- **대규모 다운로드.** 처음 실행할 때 수 GB의 weight를 다운로드합니다. 이후 방문에서는 브라우저 cache에서 읽습니다.
- **GPU memory.** 브라우저는 GPU memory의 크기를 보고하지 않으며, 가장 큰 모델에는 고급 GPU가 필요합니다. `checkAvailability`와 CPU offload가 도움이 됩니다.
- **호출당 하나의 출력.** 각 호출은 하나의 prompt를 받아 이미지, 비디오 또는 노래 하나를 생성하며, pipeline은 한 번에 하나의 호출만 실행합니다.

더 많은 모델과 작업이 곧 추가될 예정입니다. [demo](https://huggingface.co/spaces/webgpu-kernels/diffusers.js)를 사용해 보고 [library](https://www.npmjs.com/package/@huggingface/diffusers)로 놀라운 무언가를 만들어 보세요. Diffusers.js는 오픈 소스이며, [GitHub](https://github.com/huggingface/diffusers.js/issues)에 기능 요청을 올려 주시기 바랍니다. 또한 모델을 만드는 회사에서 브라우저에서 모델을 실행하고 싶다면, 예를 들어 출시 demo로 사용하고 싶다면, 함께 작업하고 싶습니다. 언제든지 연락해 주세요!
