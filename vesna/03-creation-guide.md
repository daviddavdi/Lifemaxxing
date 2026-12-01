# Vesna – Creation Guide (tools, budget, prompts)

## Recommended stack (tight budget)
| Job | Tool | Cost (approx, verify current pricing) |
|---|---|---|
| Images + LoRA training | RunPod or Vast.ai cloud GPU running ComfyUI (pay per hour) | ~$0.30–0.80/hr GPU; LoRA training ~$2–6 one-off |
| Free fallback | Tensor.art / SeaArt (free daily credits, LoRA training, NSFW allowed with settings) | $0–10/mo |
| Own PC (if NVIDIA 12GB+ VRAM) | ComfyUI locally | $0 |
| Video | Wan (open source) in ComfyUI on the same rented GPU | included in GPU hours |
| Voice | ElevenLabs Voice Design (fictional voice, starter plan) | ~$5/mo |
| Compositing | Photopea (free Photoshop clone) | $0 |
Target month-1 budget: $30–60.

Avoid for main pipeline: Midjourney/ChatGPT/Gemini/Leonardo/Kling (block adult content, weak face lock). OK for SFW ideas only.

## Step 1 – Find her face (base model: Flux or a realistic SDXL checkpoint)
Prompt:
```
close-up portrait photo of a 28-year-old woman, mature adult face, defined cheekbones, strong jawline,
green eyes, long wavy dark auburn hair, small beauty mark under left eye, full lips, light natural makeup,
gold hoop earrings, confident amused half-smile, looking down at the camera, soft golden hour light,
shot on 85mm lens, shallow depth of field, ultra realistic skin texture, natural pores
```
SDXL negative:
```
cartoon, anime, 3d render, doll, plastic skin, airbrushed, childlike, young-looking, teen, deformed,
extra fingers, bad hands, blurry, watermark, text, oversaturated
```
Generate 50–100 → pick ONE face. That's Vesna forever.

## Step 2 – Build the training set (25–40 images)
Feed the chosen face as reference into an edit/identity tool (Flux Kontext, Qwen-Image-Edit, PuLID or IP-Adapter FaceID in ComfyUI) and make variations:
- Angles: front, 3/4 left, 3/4 right, profile, looking down (low camera), looking up
- Shots: 40% face close-ups, 40% half body, 20% full body
- Outfits/backgrounds: vary every image (so the LoRA learns HER, not the dress)
- Expressions: smile, smirk, serious, laughing, teasing
- Body: tall, athletic-curvy, gold anklet – keep identical
Delete anything where the face drifts.

## Step 3 – Train the LoRA
- Tool: ai-toolkit or kohya_ss on RunPod (templates exist), or Tensor.art trainer.
- Trigger word: `vsn4woman`
- Captions: describe outfit/background/pose, NOT her face/hair (so they stay fixed to the trigger).
- Settings (Flux starting point): ~1500–2500 steps, LR 1e-4, rank 16–32, 1024px.
- Save checkpoints every 250 steps, test each, keep the best.

## Step 4 – Scene prompts (append the LoRA + trigger)
POV looming:
```
vsn4woman, giantess, extreme low angle POV from the ground looking up at a giant woman towering above,
she smiles down at the viewer, city street, cars at her feet, atmospheric haze on her upper body, cinematic lighting
```
Palm scene:
```
vsn4woman, close-up of a woman holding a tiny man on her open palm, she looks at him with an amused smile,
macro photography, shallow depth of field, cozy bedroom light
```
City / SFW funnel:
```
vsn4woman, colossal woman sitting on top of a skyscraper at sunset, legs dangling over the city,
tiny cars and people below, aerial drone shot, volumetric light, epic scale
```
Footstep:
```
vsn4woman, giant bare foot with gold anklet stepping down onto a city street, ground-level camera,
dust cloud, cracked asphalt, cars for scale, dramatic perspective
```
Growth sequence: same seed + prompt; change size words step by step
(normal size in a living room → as tall as the ceiling → bursting through the roof → towering over the neighborhood).
Use start/end frames for video in Wan.

## Scale tips
- Low camera + wide lens (14–24mm) + haze on far parts of her = size reads correctly.
- Always include scale cues: cars, windows, street lights, people.
- Hard scenes: generate tiny man separately, composite in Photopea, run a light img2img pass (denoise 0.2–0.35) to blend.

## Weekly costs (example)
Sunday batch: 3–4h GPU ≈ $1.50–3.50 → 40–60 images + 5–10 clips. Month ≈ $10–20 GPU + $5 voice.
