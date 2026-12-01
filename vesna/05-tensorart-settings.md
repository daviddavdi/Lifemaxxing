# Tensor.art – exact settings for Vesna

Settings panel: below/next to the prompt boxes there is usually an "Advanced" / settings section or a small arrow to expand. If you only see prompt + negative prompt, look for a Basic/Advanced (or Pro) toggle at the top of the Create page.

## Model choice
Use an SDXL realistic checkpoint (search the model picker for "Juggernaut XL" or "RealVisXL").
- Cheaper in credits than Flux, good realism, allows spicy content, uses negative prompts.

## Image settings (SDXL)
| Setting | Value |
|---|---|
| Model | Juggernaut XL / RealVisXL (realistic SDXL) |
| LoRA | vesna LoRA, weight 0.8 (raise to 0.9 if face drifts, lower to 0.7 if images look stiff) |
| Size – portrait/POV | 832 × 1216 |
| Size – city/landscape | 1216 × 832 |
| Size – square | 1024 × 1024 |
| Sampler | DPM++ 2M Karras (or dpmpp_2m + scheduler karras) |
| Steps | 28 |
| CFG scale | 5.5 |
| Clip skip | 1 |
| Seed | -1 (random); copy the seed of a winner to make variations / growth sequences |
| Batch | 4 |
| VAE | Automatic / sdxl_vae |
| ADetailer (face fix) | ON, face_yolov8n, denoise 0.35 – only if it doesn't burn many credits |
| Hires fix | OFF while testing. ON only for keepers: 1.5×, upscaler 4x-UltraSharp (or R-ESRGAN 4x+), denoise 0.35, 15 hires steps |

Credit saver: generate at base size → pick the best → re-run only those with Hires fix/upscale.

## If you use Flux instead
Steps 20–25 · CFG 1 · Guidance 3.5 · Sampler euler · Scheduler simple · Negative prompt is ignored (leave empty) · LoRA weight 0.9–1.0

## LoRA training (Tensor.art "Train" / "Online Training")
| Setting | Value |
|---|---|
| Base model | the same SDXL checkpoint you generate with |
| Images | 30 (1024px, cropped clean) |
| Trigger word | vsn4woman |
| Auto-caption | ON, then delete words about her hair/eye color/face from each caption |
| Repeat | 10 |
| Epoch | 8 |
| Network dim / alpha | 32 / 16 |
| Learning rate | keep default (≈1e-4 unet) |
| Save every epoch | ON → test epochs 5–8, keep the best |
If unsure, leave everything else default.
