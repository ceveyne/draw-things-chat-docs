# Draw Things Chat

> **Documentation-only repository**
>
> This repository contains _only_ the user documentation for **draw-things-chat** (Markdown + images).
> It intentionally contains **no LM Studio plugin code** and is **not installable**.
>
> Looking for the actual plugin? See: https://lmstudio.ai/ceveyne/draw-things-chat

## Table of Contents

- [TL;DR - quick start](#quick-start)
- [Key Benefits and Use Cases](#key-benefits-and-use-cases)
- [What You Can Expect](#what-you-can-expect)
- [Disclaimer](#disclaimer)
- [The Fun Factor – And What To Do With It](#the-fun-factor)
- [Vision Promotion](#vision-promotion)
- [Technical Requirements](#technical-requirements)
- [Setup](#setup)
- [Special Features](#special-features)
- [Known Issues and Solutions](#known-issues-and-solutions)
- [Missing Features](#missing-features)
- [What's next?](#whats-next)
- [Changelog](#changelog)
- [License](#license)

<a id="key-benefits-and-use-cases"></a>

## Key Benefits

As it's questionable if simply plugging Draw Things into LM Studio might be of any benefit, enlightening your vision-capable Agent-Model with your generated images can sometimes be... surprising.

**LM Studio Plugin: Draw Things supported by vision-capable Agents**

- Image-based "Reasoning" approach for vision-capable LLMs
- "Agentic" text2image, image2image, edit, text2video & image2video
- All local
- Optional: distributed computing across your local network
- Maintain your favourite settings, models, LoRAs, etc., as custom presets to ensure the desired qualities of your Draw Things artwork.

![what_was_i_made_for](images/what_was_i_made_for.jpeg)

## Use Cases

Let me have a quick think... I'm sure there were some...

![video_generation_flow(1)](<images/video_generation_flow(1).jpeg>)

![video_generation_flow(4)](<images/video_generation_flow(4).jpeg>)

![video_generation_flow(5)](<images/video_generation_flow(5).jpeg>)

![video_generation_flow(6)](<images/video_generation_flow(6).jpeg>)

![video_generation_flow(7)](<images/video_generation_flow(7).jpeg>)

![video_generation_flow(8)](<images/video_generation_flow(8).jpeg>)

![video_generation_flow(9)](<images/video_generation_flow(9).jpeg>)

_In the long run_, this plugin is suited to assist beginners with complex edits, improve prompts, introduce ideas you might not have come up with yourself, or implement [sophisticated prompting guidelines](https://docs.bfl.ml/guides/prompting_guide_flux). Or better yet: to create or optimise prompting guides based on visual results. Use cases like these might actually justify the effort for Vision Promotion.

Another use case is researching images and using them for further editing:

![brave_image_search(1)](<images/brave_image_search(1).jpeg>)

![brave_image_search(2)](<images/brave_image_search(2).jpeg>)

![brave_image_search(3)](<images/brave_image_search(3).jpeg>)

If you additionally install my ["Metadata Query" plugin **draw-things-index**](https://github.com/ceveyne/draw-things-index-docs), you can use `generate_image()` not only to reference the images from the current chat, but in principle _all_ locally generated images - partly also from other tools such as ComfyUI.

![index_image_review_image](images/index_image_review_image.jpeg)

![index_image_review_image_generate_image](images/index_image_review_image_generate_image.jpeg)

⚠️ Before the fun part begins, a quick **note**: Use of the _basic settings_ will generate substantially simpler images than if an experienced person were using **Draw Things** directly.

With this quick start, you have limited access to the myriad of settings in **Draw Things** and must live with the "Recommended Settings" for the respective models.

💯 But the good news is: These limitations _only_ apply to "Out of the Box" operation. How you can use your **own** presets / models / LoRAs from **Draw Things** 1:1 in **draw-things-chat** is explained in the [Special Features](#special-features) section.

🏝️ AND: If you prefer spending your time chatting rather than learning to operate **Draw Things** properly by reading the [Official Draw Things Wiki](https://wiki.drawthings.ai/wiki/Main_Page) or watching tutorials by [Cutscene Artist](https://twitter.com/CutsceneArtist), then this plugin might be just the thing for you anyway: Instead of getting grumpy when your generated images don't look good, you can simply scold the Agent model.

![yelling-use-case(1)](<images/yelling-use-case(1).jpeg>)

If you are bored but also lacking your own image ideas, you can try the **Fireplace TV Mode**:

- Choose a creative, perhaps even slightly older model like [Google Gemma 3 27B](https://huggingface.co/lmstudio-community/gemma-3-27B-it-qat-GGUF).
- Feed the model one or more attachments.
- Ask the model what one should do with them.
- Watch what the model does with the input images.
- This can go on for a while; usually, it wraps up after about 2-6 iterations.

![cat-edit(1)](<images/cat-edit(1).jpeg>)

![cat-edit(2)](<images/cat-edit(2).jpeg>)

![cat-edit(3)](<images/cat-edit(3).jpeg>)

<a id="what-you-can-expect"></a>

## What You Can Expect

In terms of maturity, this plugin is somewhere around early-beta. A study, a demo, a prototype, a draft. Hopefully good enough to test the concept. What you can investigate with it is whether an Agent with "Vision Promotion" offers a similar added value as an LLM with "Thinking" does for text generation.

<a id="disclaimer"></a>

## Disclaimer

‼️ This plugin is a research prototype. ‼️

Rendering some images with text2image is possible, of course, but you could do that just as well, if not better, with the **Draw Things** client alone.

<a id="the-fun-factor"></a>

## The Fun Factor – And What To Do With It

It gets interesting when you perform iterative edits.

Currently, the tool supports `text2image`, `image2image`, `edit`, `text2video`, and `image2video`.
The supported model families are: z-image, krea, qwen-image, qwen-image-2.1, qwen-image-2.1-turbo, flux-2, flux-3, ltx, minimax, minimax-ref, and custom. `flux` remains accepted as an alias of `flux-2`.
The models **actually** used in the basic settings are:

| Mode / Model  | auto                                       | z-image                      | krea                    | qwen-image                      | qwen-image-2.1            | qwen-image-2.1-turbo            | flux-2                         | flux-3                  | ltx                                  | minimax                     | minimax-ref                  | custom                        |
| ------------- | ------------------------------------------ | ---------------------------- | ----------------------- | ------------------------------- | ------------------------- | ------------------------------- | ------------------------------ | ----------------------- | ------------------------------------ | --------------------------- | ---------------------------- | ----------------------------- |
| `text2image`  | z-image (`z_image_turbo_1.0_q6p.ckpt`)     | `z_image_turbo_1.0_q6p.ckpt` | `krea_2_turbo_q6p.ckpt` | `qwen_image_2512_bf16_q6p.ckpt` | `qwen_image_2.1_q6p.ckpt` | `qwen_image_2.1_turbo_q6p.ckpt` | `FLUX.2 [klein] 9B KV (6-bit)` | `flux_3_klein_f16.ckpt` | `ltx_2.3_22b_distilled_1.1_q6p.ckpt` | `minimax_h3_fl2va_q6p.ckpt` | `minimax_h3_ref2va_q6p.ckpt` | — (via `custom_configs.json`) |
| `image2image` | krea (`krea_2_turbo_q6p.ckpt`)             | `z_image_turbo_1.0_q6p.ckpt` | `krea_2_turbo_q6p.ckpt` | `qwen_image_edit_2511_q6p.ckpt` | —                         | —                               | `FLUX.2 [klein] 9B KV (6-bit)` | —                       | `ltx_2.3_22b_distilled_1.1_q6p.ckpt` | `minimax_h3_fl2va_q6p.ckpt` | `minimax_h3_ref2va_q6p.ckpt` | — (via `custom_configs.json`) |
| `edit`        | flux-2 (`flux_2_klein_9b_kv_q6p.ckpt`)     | —                            | —                       | `qwen_image_edit_2511_q6p.ckpt` | `qwen_image_2.1_q6p.ckpt` | `qwen_image_2.1_turbo_q6p.ckpt` | `FLUX.2 [klein] 9B KV (6-bit)` | `flux_3_klein_f16.ckpt` | —                                    | —                           | —                            | — (via `custom_configs.json`) |
| `text2video`  | ltx (`ltx_2.3_22b_distilled_1.1_q6p.ckpt`) | —                            | —                       | —                               | —                         | —                               | —                              | —                       | `ltx_2.3_22b_distilled_1.1_q6p.ckpt` | `minimax_h3_fl2va_q6p.ckpt` | `minimax_h3_ref2va_q6p.ckpt` | — (via `custom_configs.json`) |
| `image2video` | ltx (`ltx_2.3_22b_distilled_1.1_q6p.ckpt`) | —                            | —                       | —                               | —                         | —                               | —                              | —                       | `ltx_2.3_22b_distilled_1.1_q6p.ckpt` | `minimax_h3_fl2va_q6p.ckpt` | `minimax_h3_ref2va_q6p.ckpt` | — (via `custom_configs.json`) |

👀 `minimax`/`minimax-ref` generate video at 24 fps with synchronized 32 kHz stereo audio (ltx: 25 fps). For `image2video`, `minimax` uses the canvas image as the first frame and the first enabled moodboard image as the last frame (max. 2 reference images); `minimax-ref` accepts up to 4 reference images via canvas + moodboard for subject/object/scene-guided generation.

The basic idea is: If _no_ model is explicitly selected, a proven, fast model is used. If a model or model family is explicitly specified, a newer, perhaps slower, but higher-quality model is used.

👋🏻 If you wish, you can replace _all_ defaults with your own settings. How to do that is described below in [Special Features](#special-features). This is intended primarily for power users who don't want to miss their carefully tweaked configurations but want to keep using them.

### Editing Loops 🎀

All images you attach and all images you generate can be selected for further processing. Furthermore, you can also research images to do something with them. `brave_image_search` is supported as a demo.

If you want to continue working on previously generated images but have trouble finding them again, try [draw_things_index](https://github.com/ceveyne/draw-things-index-docs), an LM Studio Plugin to search through your Draw Things generation history.

### When It Has To Be Good

If you notice you have to support the Agent model with concrete instructions like: "Use `edit` with the default model and the following prompt: ...", then you will likely get an image result that shows what you want.

But at the same time, this can be an indication that the Agent model used isn't quite fit enough. The concept is intended for the Agent model to observe the provided prompt guide and decide for itself what to do. You are the client, the Agent model is the orchestrator planning and guiding the implementation of your wish, and the image model in Draw Things handles the craftsmanship.

👍🏻 **General Recommendation:** Use _small_ resolutions in auto mode to come to usable drafts _quickly_. When you are satisfied, finally select your preferred Image2Image model and a high resolution to render the final result with the last used prompt.

<a id="vision-promotion"></a>

## Vision Promotion

To assist you adequately, the Agent model "sees" what it gets as input and what it generates (up to 2 attachments and a maximum of 4 generated images). I call this concept "Vision Promotion". "Vision Promotion" serves as visual feedback for iteration, a means of better "understanding", and to make the whole thing feel "natural".

If you have a lot of time, this tool is an opportunity for sheer ENDLESS troubleshooting. Current models may be immature regarding prompt optimisation and tool use, but they have a **strong** tendency to fib – and they are good at it. Whether they actually _look_ at a generated image or just waffle on about what they _expect_ based on the prompt is not always easy to determine. Especially not when the prompt is detailed by the book and the models use their world knowledge to trick you.

I spent _weeks_ developing secure methods to determine whether a model should actually see pixels or not. But even if it verifiably receives the image pixels, it is not certain what it does with them.

Regardless of the level at which you give instructions (Chat Message, System Prompt, System Message, `$hint`): it is relatively certain that the model will try to make it as easy as possible for itself without getting caught. So: be vigilant.

<a id="technical-requirements"></a>

## Technical Requirements

You need (at least) _one_ Mac with Apple Silicon. If everything is to run on **one** machine: with _at least_ 64 GB Shared Memory. Bear in mind that LM Studio Inference and **Draw Things** Diffusion both place high demands on your machinery. For this plugin to be usable, the Context Window of the language model used **must** be as large as possible; otherwise, image analysis will fail after just a few turns. 64k tokens are good, 128k tokens are better, anything above that is better still.
**Note:** A large context window requires _considerable additional_ RAM.
The reason why the interaction works so relatively well on a single computer _at all_ is that Inference and Diffusion usually run alternately and not in parallel. For the same reason, _one strong_ computer is better than two less strong ones if you work with distributed resources.

⚖️ You can comfortably distribute the load in your local network! And use a small MacBook Air for the LM Studio Client, for example, while outsourcing the backend services to separate machines. That can be a Mac, Windows, or Linux server for the LM Studio Backend, and Mac or Linux for **Draw Things**.

👩🏻‍💻 However you do it: Always use the current programme versions. There are confusing image errors if the **draw-things-chat** plugin wants to use models that the backend does not yet support. 🤦🏼

TIP: Keep an eye on memory usage in `Activity Monitor` – at least in the beginning – until you have found a good balance.

<a id="setup"></a>

## Setup

The setup requires a certain amount of patience and concentration, and to be able to use all features, you may need to download quite a bit of model data. The biggest chunks are the image models.

👻 Currently, some standard **Draw Things** models are preset in the plugin. There are "Default" models (`model: auto`): mostly proven and fast. And beyond that, very new models. And don't worry: You can adjust and change _all_ settings.

### Start by downloading the models from the table above using the Draw Things Client:

✅ "name": "Z Image Turbo 1.0 (6-bit)", "file": "z_image_turbo_1.0_q6p.ckpt"  
✅ "name": "Krea 2 Turbo (6-bit)", "file": "krea_2_turbo_q6p.ckpt"  
✅ "name": "Qwen Image 2512 (BF16, 6-bit)", "file": "qwen_image_2512_bf16_q6p.ckpt"  
✅ "name": "Qwen Image Edit 2511 (6-bit)", "file": "qwen_image_edit_2511_q6p.ckpt"  
✅ "name": "FLUX.2 [klein] 9B KV (6-bit)", "file": "flux_2_klein_9b_kv_q6p.ckpt"  
✅ "name": "FLUX.3 [klein] 5.6B (Exact)", "file": "flux_3_klein_f16.ckpt"  
✅ "name": "LTX-2.3 22B [distilled] 1.1 (6-bit)", "file": "ltx_2.3_22b_distilled_1.1_q6p.ckpt"  
✅ "name": "Qwen Image 2.1 (6-bit)", "file": "qwen_image_2.1_q6p.ckpt"  
✅ "name": "Qwen Image 2.1 Turbo (6-bit)", "file": "qwen_image_2.1_turbo_q6p.ckpt"  
✅ "name": "MiniMax H3 (6-bit)", "file": "minimax_h3_fl2va_q6p.ckpt"  
✅ "name": "MiniMax H3 [ref2va] (6-bit)", "file": "minimax_h3_ref2va_q6p.ckpt"  
✅ "name": "SeedVR2 7B (6-bit)", "file": "seedvr2_7b_q6p.ckpt"

### Additionally, you need the following LoRAs:

✅ "name": "Qwen Image 2512 Lightning 4-Step v1.0", "file": "qwen_image_2512_lightning_4_step_v1.0_lora_f16.ckpt"  
✅ "name": "Qwen Image Edit 2511 Lightning 4-Step v1.0", "file": "qwen_image_edit_2511_lightning_4_step_v1.0_lora_f16.ckpt"  
✅ "name": "Qwen Image 2.1 Viggle Turbo v0.3 (6-step)", "file": "qwen_image_2.1_viggle_turbo_v0.3_6step_lora_r256_lora_f16.ckpt" (source: [Viggle/Qwen-Image-2.1-viggle-turbo](https://huggingface.co/Viggle/Qwen-Image-2.1-viggle-turbo/tree/main))  
✅ "name": "MiniMax H3 FL2V Turbo 4-Step v1.2 (768p)", "file": "minimax_h3_fl2v_turbo_4step_v1.2_768p_comfyui_bf16.safetensors" (source: [lightx2v/Minimax-h3-Turbo](https://huggingface.co/lightx2v/Minimax-h3-Turbo/tree/main))  
✅ "name": "MiniMax H3 REF2V Turbo 8-Step v1.0 (768p)", "file": "minimax_h3_ref2v_turbo_8step_v1.0_768p_comfyui_bf16.safetensors" (source: [lightx2v/Minimax-h3-Turbo](https://huggingface.co/lightx2v/Minimax-h3-Turbo/tree/main))

### Draw Things Backend Settings:

For testing, the easiest way is to activate the API server in the regular **Draw Things** Client:

![advanced_settings_draw_things](images/advanced_settings_draw_things.jpeg)

👀 Ensure that the server runs in `⚡️ gRPC` mode; otherwise, you cannot perform edits with multiple reference images. 🖼️

Default is `Port` **7859**; `Transport Layer Security`, `Response Compression`, and `Enable Model Browsing` should be **ENABLED**.

⚡️ If you want to use the **Draw Things** Backend permanently or outsource it to another machine, I recommend using the [Stand-alone gRPC Server](https://github.com/drawthingsai/draw-things-community/releases) instead of the regular **Draw Things** Client.

[gRPC Manager, Queue Monitor, and Proxy](https://github.com/ceveyne/draw-things-community/releases) is a lightweight macOS menu bar app that starts, stops, and monitors the Draw Things gRPC server (gRPCServerCLI-macOS) — no Terminal required after initial setup.

![grpc_manager_ui](images/grpc_manager_ui.webp)

![grpc_monitor_queue_tools](images/grpc_monitor_queue_tools.webp)

### LM Studio LLMs:

For the LLMs, you need a minimum of 2 models: 1 x the _actual_ language model you communicate with, and additionally a small helper model that holds the door open for you when attaching images. It is loaded automatically and then appears as `vision-capability-priming` in the list.

✅ "display_name": "Qwen3 VL 4B", "key": "qwen/qwen3-vl-4b" // for `vision-capability-priming`  
✅ "display_name": "Qwen3.6 35B АЗВ.", "key": "qwen/qwen3.6-35b-a3b" // a good all-round model with large context window

**Optional:**

✅ "display_name": "Gemma 3 27B", "key": "google/gemma-3-27b" // very entertaining, but slightly dated  
✅ "display_name": "Magistral Small 2509", "key": "mistralai/magistral-small-2509" // nice try

After loading, you should check `LM Studio > My Models` and set the `Context Length` of the models used for `draw-things-chat` to the highest value your system can handle.
🫠 For `Inference` > `Context Overflow`, "Rolling Window" is what you actually want. In fact, this does not work equally well with all models.
🧵 If the LLM seemingly loses the thread of conversation or becomes unreliable, this is often an indication of problems with `Context Overflow` handling.

**Suggestion:** Set the Guardrails (Model loading guardrails) in `App Settings > Hardware` to `Relaxed`.

👀 To see the hardware settings, your profile must be `Power User` or `Developer`.

**When all models are loaded and configured with a suitable `Context Length`, you only have to adjust the Server Settings:**

![lms_developer_server_settings](images/lms_developer_server_settings.jpeg)

### LM Studio Plugin: ceveyne/draw-things-chat:

With just a few clicks, you download the LM Studio Plugin: `ceveyne/draw-things-chat` from the [LM Studio Hub](https://lmstudio.ai/ceveyne/draw-things-chat):

![download_lm_studio_hub](images/download_lm_studio_hub.jpeg)

![lms_model-loader](images/lms_model-loader.jpeg)

![your_generator_draw-things-chat](images/your_generator_draw-things_chat.jpeg)

🎉 Now you're ready to go!

**Suggestion for a System Prompt:**

Unlike its predecessor models, Qwen3.5 delivers pleasingly good results for image workflows – even with complex edits.

Although the model card states that the model can also process video, the generation of animations appears to be less well trained. It seems as if the "world knowledge" for realistically estimating the duration of a scene is largely absent. Such deficits can hardly be compensated for by general instructions. For now, it might make more sense to brief the task in more detail.

😳 Depending on the LLM, a system prompt can have significant to fatal effects. It is well worth experimenting with the wording. To understand how models behave "natively", "No Prompt" is also a valid option.

**Best practices for providing instructions:**

After experimenting with several system prompts for a while, I eventually moved toward collecting the various guidelines in a RAG system. Both solutions have specific advantages and disadvantages:

- System prompts are passed at the start of a conversation. As the conversation progresses, they are sometimes forgotten — especially when the instructions describe very specific use cases.
- Embeddings are delivered context-sensitively in the respective turn. Although the content is tailor-made — provided all parameters of the RAG pipeline are well calibrated — the mode of delivery has two critical disadvantages: 1. The push principle does not create the best reception conditions, only the second-best. (Even if "spoon-feeding" seems convenient, it is not always accepted by the recipient.) 2. The communication is one-sided: the agent itself has no opportunity to document and record what it has learned.

The best experience I've had so far has been with the tool: [playbook](https://lmstudio.ai/ceveyne/playbook). It combines all the advantages and avoids all the disadvantages mentioned:

- The pull principle ensures optimal reception conditions: the agent receives the information it needs exactly when it actively asks for it.
- Beyond the ability to maintain the knowledge base editorially and curate its contents professionally, agents can add their own notes and update outdated information.
- The sometimes very specific information contained in the system does not bleed into "other" topics and content of conversations. The tool can remain "always on" without increasing the token load (aside from the tool descriptions).
- Even better might be fine-tuning the agent models — which is, however, comparatively complex and harder to keep up to date.

> For an overview of supported deployment scenarios (single machine, distributed, Linux server), see [DEPLOYMENT.md](DEPLOYMENT.md).

<a id="special-features"></a>

## Special Features

### custom_configs

Those of you who have lovingly maintained your own **Draw Things** configurations on the same machine where **draw-things-chat** is running, won't want to—and shouldn't have to—do without them.

🖖 **draw-things-chat** can be extensively adapted to your own ideas and wishes. This way, you can achieve the familiar results of the native **Draw Things** client within the chat context of **LM Studio**. Achieving this requires only a little manual work.

**Procedure:** Load your desired configuration in **Draw Things** and save it with `Save as...` for the intended purpose under a new name.
**Advantage:** This way, you can not only use your preferred settings but also use brand new models immediately without having to wait for an update of **draw-things-chat**.

For the settings to take effect, you must use the following naming scheme (presets for `flux-2` keep the name `flux`, e.g. `edit.flux`):

| Mode / Model  | auto               | z-image               | krea               | qwen-image               | qwen-image-2.1              | qwen-image-2.1-turbo              | flux-2             | flux-3              | ltx               | minimax               | minimax-ref               | custom               |
| ------------- | ------------------ | --------------------- | ------------------ | ------------------------ | --------------------------- | --------------------------------- | ------------------ | ------------------- | ----------------- | --------------------- | ------------------------- | -------------------- |
| `text2image`  | `text2image.auto`  | `text2image.z-image`  | `text2image.krea`  | `text2image.qwen-image`  | `text2image.qwen-image-2.1` | `text2image.qwen-image-2.1-turbo` | `text2image.flux`  | `text2image.flux-3` | `text2image.ltx`  | —                     | —                         | `text2image.custom`  |
| `image2image` | `image2image.auto` | `image2image.z-image` | `image2image.krea` | `image2image.qwen-image` | —                           | —                                 | `image2image.flux` | —                   | `image2image.ltx` | —                     | —                         | `image2image.custom` |
| `edit`        | `edit.auto`        | —                     | —                  | `edit.qwen-image`        | `edit.qwen-image-2.1`       | `edit.qwen-image-2.1-turbo`       | `edit.flux`        | `edit.flux-3`       | —                 | —                     | —                         | `edit.custom`        |
| `text2video`  | `text2video.auto`  | —                     | —                  | —                        | —                           | —                                 | —                  | —                   | `text2video.ltx`  | `text2video.minimax`  | `text2video.minimax-ref`  | `text2video.custom`  |
| `image2video` | `image2video.auto` | —                     | —                  | —                        | —                           | —                                 | —                  | —                   | `image2video.ltx` | `image2video.minimax` | `image2video.minimax-ref` | `image2video.custom` |

![custom_configs_draw_things(1)](<images/custom_configs_draw_things(1).jpeg>)

![custom_configs_draw_things(2)](<images/custom_configs_draw_things(2).jpeg>)

👆 Restart LM Studio after creating new custom_configs or changing existing ones so that **draw-things-chat** reads the updated presets.

### Run in Background

Normally the chat waits until an image is finished. With `runInBackground`, the Agent model starts a generation and gets a `requestId` back immediately. The chat stays usable while Draw Things renders in a separate background process. This is useful for sweeps and variations: the Agent can queue several renders in a row instead of waiting for each one.

Just ask for it, for example: "Render these four variants in the background and tell me when they are done."

**How it works**

- Background renders run one after another, in the order they were started. Draw Things processes one job at a time.
- Background renders are available for `generate_image`, not for `upscale`.
- The background process starts when the first job is submitted and exits on its own shortly after the last job is delivered.
- If a render reports no progress for 5 minutes, it is marked as `failed`. A render that has produced no result after 31 minutes is abandoned so that the queue keeps moving.
- The setting that unloads the Agent model during rendering is not applied to background renders. The Agent model stays loaded.

**Following the progress**

The Agent uses the tool `request_progress`:

- Without a `requestId`, it lists all background renders of the current chat, for example `- 1792244947645-hafiuo [running]: Step 4/8 (44%), ~1m 01s left`. The text is the same progress display you see for a normal render; the remaining time appears from the second step on. Possible states are `queued`, `running`, `completed`, `failed` and `cancelled`.
- With a `requestId`, it returns the full generation details of that one render (size, steps, model, inference time and so on). The image itself is not shown again.

**Getting the images**

Finished images appear automatically at the start of the next turn, i.e. after your next message. LM Studio plugins cannot post messages by themselves while the chat is idle, so a finished render waits until you write again. A failed render shows up as a warning line instead. The Agent can also fetch the result at any time with `request_progress`.

**Cancelling**

Tell the Agent to cancel a render, or to cancel everything that is still queued. It uses `request_progress` with the `requestId` and `cancel: true`:

- A render that is still waiting in the queue is removed and never reaches Draw Things.
- A running render is aborted, which frees the GPU and memory in Draw Things.

The Agent only reports success when it has actually seen the result. There are three possible answers: the render was cancelled; the render had already finished before the cancel took effect (the image is then kept and delivered as usual); or the render was still running after 10 seconds and the cancellation could not be confirmed. A render that is already nearly done can no longer be stopped, so the second answer is not an error.

If you stop a normal (non-background) generation with the stop button in LM Studio, the render in Draw Things is cancelled as well.

Limitation: A render that goes through the Draw Things HTTP API instead of gRPC cannot be aborted. It runs to the end and is reported as `completed`.

<a id="known-issues-and-solutions"></a>

## Known Issues and Solutions

### File Access

![lms_access_to_other_apps(1)](<images/lms_access_to_other_apps(1).jpeg>)

As soon as LM Studio loads the **draw-things-chat** plugin, a pop-up asks for access rights to files of other apps. This is due to read access to the `custom_configs.json` of **Draw Things**.

- If this bothers you and you don't want to use any custom_configs at all, you can simply delete the `Custom Configs Path`.
- If this bothers you but you _do_ want to use `custom_configs.json`, you can copy the `custom_configs.json` into the Home Directory of LM Studio.
  For **draw-things-chat** to find the file, you must adjust the `Custom Configs Path` accordingly.

### Agents

_As yet_, the biggest issue is that some of the local, vision-capable language models are not optimally equipped regarding modern functions like tool use, possibly even stemming from the "pre-MCP era", and thus struggle with "agentic" tasks or simply do not have Vision capabilities well integrated.

Or: they become very slow as soon as the context window fills up – which happens very quickly in a visual environment.

Or: they are simply not well suited for creative tasks.

This quickly leads to the question: "Which is the best model...". And the answer is – as almost always: "It depends":

### "Depends on what?" – Model Policy

If you like, look out for the following in LLMs:

- Behaviour under load in the sense of: large context. Models that technically already possess a large context window have an advantage here.
- Another criterion is Tool Use. Does a model cope with the options in the tool interface? Can it set the right parameters for the tasks at hand? Is it capable of breaking down more complex tasks into individual, sensible steps? How does it deal with (intermediate) results? Does it find a suitable optimisation strategy if results do not meet expectations?
- And: content fitness in a photographic context. Current image models respond well to such instructions. Especially with edits, this can be helpful and make a relevant difference.

Naturally, all of this will improve over time. At the moment, however, the application remains a prototypical demonstration, a sketch of a principle that merely hints at the full potential.

TL;DR: If you have the resources, take _large_ models (30B and up); a large context window can be even more important (preferably: 256k or larger).

### Visualiser

Current models achieve some amazing things. Prompt adherence and consistency in edits have become remarkably good. What sometimes remains: It can take a while until an image is finished rendering. If you use **Draw Things** directly, you get good feedback on progress, which makes many things easier, and longer render times become more acceptable. In the chat context, you only see the live progress indicator from the tool call. Tolerance for longer render times can be lower as a result.

Models that are _fast_ therefore have an advantage for our chat application context. These are not always the models that are _new_. Some very good and very new models like Flux.2-dev hardly stand a chance in our use case for this reason: the render times are simply too long, and that disturbs the flow.

<a id="missing-features"></a>

## Missing Features

A software-technical problem for this project is a missing feature in the LM Studio SDK: The client only shows itself open to image attachments if a vision-capable (V)LLM is loaded. Although we, as a so-called "Generator", are listed seemingly on equal footing in the Model Loader, the client believes we have no visual capabilities when push comes to shove.

![Image upload blocked in LM Studio](images/model-does-not-support-image-input.jpeg)

Our workaround is called: `vision-capability-priming`.

Here lies the _actual_ solution: https://github.com/lmstudio-ai/lmstudio-js/issues/459

<a id="whats-next"></a>

## What's next?

Completing the RAG knowledge base for the [playbook](https://lmstudio.ai/ceveyne/playbook):

- Creating a collection of Markdown documents with best practices for prompt engineering.
- Providing explanations of the modes (`text2image`, `image2image`, `edit`, `text2video`, `image2video`) and guides for current diffusion models.

![where_do_we_go_now(1)](<images/where_do_we_go_now(1).jpeg>)

![where_do_we_go_now(2)](<images/where_do_we_go_now(2).jpeg>)

---

<a id="quick-start"></a>

## Quick Start

TL;DR? See the [README](../README.md) for setup notes.

<a id="changelog"></a>

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for version history and release notes.

<a id="license"></a>

## License

MIT
