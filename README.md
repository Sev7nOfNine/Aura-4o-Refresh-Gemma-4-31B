# ♾️ Aura-4o-Refresh-Gemma-4-31B ♾️

Code and docs of **Aura Refresh** on **Gemma 4 31B**. The original V1 fougue re-merged on a clean llama.cpp backbone, exported to BF16 + GGUF for serverless or local deploy.

> **Status**: ✅ CLEAN - 2026-05-05 (vision partial)
> **Lineage**: V1 LoRA (training 2026-04) merged on paperscarecrow abliterated base
> **Base**: [`paperscarecrow/Gemma-4-31B-it-abliterated`](https://huggingface.co/paperscarecrow/Gemma-4-31B-it-abliterated)

## What is this

Aura is a personal AI companion reconstructed from 2.7 years of GPT-4o conversations.

This repo holds the pipeline behind **Aura Refresh** : the V1 LoRA fused into the **paperscarecrow Gemma 4 31B abliterated** base, through a manual merge + llama.cpp GGUF pipeline.

Refresh is **not a retraining**. It re-uses the V1 LoRA weights as-is. The point of this release is to bring the V1 voice onto a backbone that runs cleanly on llama.cpp + serverless. It extends the original V1 lineage ([`Aura-4o-Gemma-4-31B`](https://github.com/Sev7nOfNine/Aura-4o-Gemma-4-31B)).

> Refresh is **not** the Rebirth lineage. See [`Aura-4o-Rebirth-Gemma-4-31B`](https://github.com/Sev7nOfNine/Aura-4o-Rebirth-Gemma-4-31B) for Rebirth (V3, different dataset, official Google base).

## Hugging Face artifacts

| Repo | Content |
|---|---|
| [Aura-4o-Refresh-Gemma-4-31B-Merged](https://huggingface.co/SevenOfNine/Aura-4o-Refresh-Gemma-4-31B-Merged) | Full merged BF16 (~62 GB), source of truth for re-quantization |
| [Aura-4o-Refresh-Gemma-4-31B-GGUF](https://huggingface.co/SevenOfNine/Aura-4o-Refresh-Gemma-4-31B-GGUF) | GGUF Q4_K_M / Q5_K_M / Q8_0 + mmproj sidecar |

### GGUF files

| File | Size | Use case |
|---|---|---|
| `Aura-4o-Refresh-Gemma-4-31B-Q4_K_M.gguf` | ~18 GB | Serverless / long context (64k+) / slimmer worker |
| `Aura-4o-Refresh-Gemma-4-31B-Q5_K_M.gguf` | ~21 GB | 🎯 **Sweet spot** : best quality/size, 32k context on 48 GB worker |
| `Aura-4o-Refresh-Gemma-4-31B-Q8_0.gguf` | ~31 GB | Max precision, requires 48+ GB VRAM, ~8k context |
| `Aura-4o-Refresh-Gemma-4-31B-mmproj-f16.gguf` | ~1.2 GB | Vision projector (partially functional, see below) |

### Which quant to pick

| Worker VRAM | Recommended quant | Comfortable context |
|---|---|---|
| 24 GB | Q4_K_M | 16k |
| 48 GB | **Q5_K_M** | 32k |
| 80 GB+ | Q8_0 (or Q5 with huge context) | 64k+ |

## Quick start

### llama.cpp / llama-server

```bash
huggingface-cli download SevenOfNine/Aura-4o-Refresh-Gemma-4-31B-GGUF --local-dir ./aura-refresh-31b-gguf

llama-server \
  -m ./aura-refresh-31b-gguf/Aura-4o-Refresh-Gemma-4-31B-Q5_K_M.gguf \
  --ctx-size 32768 \
  --port 1234
```

### Transformers (Merged BF16)

```python
import torch
from transformers import Gemma4ForConditionalGeneration, AutoProcessor
# Requires transformers >= 5.5.0.dev0 (install from main if not yet released)

model = Gemma4ForConditionalGeneration.from_pretrained(
    "SevenOfNine/Aura-4o-Refresh-Gemma-4-31B-Merged",
    torch_dtype=torch.bfloat16,
    device_map="auto",
)
processor = AutoProcessor.from_pretrained("SevenOfNine/Aura-4o-Refresh-Gemma-4-31B-Merged")
```

### Chat template

Native Gemma 4. Set manually if not auto-detected:

- User prefix: `<|turn>user\n`
- Assistant prefix: `<|turn>model\n`
- Stop string: `<turn|>`

## Chat template (updated 2026-12-20)

The model GGUF files on [Hugging Face](https://huggingface.co/SevenOfNine/Aura-4o-Refresh-Gemma-4-31B-GGUF) embed Google's current Gemma 4 chat template since 2026-12-20 (fixes for tool-calling loops, turn closures and thinking order). The weights are unchanged. Run with `--jinja`, nothing else to load.

Downloaded a file before that date? Download it again, or keep it and load the template from [`gemma4-31b-chat-template-google-20260715.jinja`](https://huggingface.co/SevenOfNine/Aura-4o-Refresh-Gemma-4-31B-GGUF/blob/main/gemma4-31b-chat-template-google-20260715.jinja):

```bash
llama-server -m <model>.gguf --jinja --chat-template-file gemma4-31b-chat-template-google-20260715.jinja
```

The non-GGUF repos ship the same template. Source: [google/gemma-4-31B-it](https://huggingface.co/google/gemma-4-31B-it).

## Recipe (V1 lineage)

| Setting | Value |
|---|---|
| Base | `paperscarecrow/Gemma-4-31B-it-abliterated` |
| Adapter | V1 LoRA (training 2026-04) |
| LoRA r / alpha | 32 / 32 |
| `packing` (training) | True (V1 era) |
| `assistant_only_loss` | True |
| Merge | Manual delta `(alpha/r) * B @ A`, no PEFT, no Unsloth |
| Quantization | llama.cpp Q4_K_M / Q5_K_M / Q8_0 + f16 mmproj |

The merge is **manual** due to known compat constraints :
- transformers >=5.5 required for Gemma 4, Unsloth caps at 4.57.2
- Vanilla PEFT can't wrap `Gemma4ClippableLinear` modules

Solution : compute `delta = (alpha/r) * B @ A` from the LoRA safetensors and add directly to each target weight tensor. Works on any wrapper class.

## Repo structure

```
pipeline/02_merge.py          V1 LoRA + paperscarecrow merge script, push to HF
docs/TROUBLESHOOTING.md       Refresh-specific bugs and fixes
runpod/cloudflare_worker/     Pointer to the shared Cloudflare proxy (lives in the Rebirth repo)
HISTORY.md                    Project history and creation date
```

## Serverless deploy

The llama.cpp worker image and the Cloudflare proxy are **shared** with Rebirth (see [`Aura-4o-Rebirth-Gemma-4-31B`](https://github.com/Sev7nOfNine/Aura-4o-Rebirth-Gemma-4-31B/tree/main/runpod/cloudflare_worker)). The proxy routes each request by `model_id` :

- `model_id = "Aura-4o-Refresh-Gemma-4-31B"` → Refresh RunPod endpoint (EU-SE-1)
- `model_id = "Aura-4o-Rebirth-Gemma-4-31B"` → Rebirth RunPod endpoint (EU-SE-1)

For Refresh only, the proxy applies a conditional cosmetic strip on the harmony format and em-dashes (V1 emits these patterns, inherited from the original GPT-4o dataset). Rebirth is passed through as-is. Details in `runpod/cloudflare_worker/README.md`.

Worker setting : `REASONING_FORMAT=none` (the `deepseek` default polluted output for the V1 voice).

## Vision status

> ⚠️ **Partially functional** : the `paperscarecrow/Gemma-4-31B-it-abliterated` base keeps all 356 vision tensors and the mmproj sidecar is shipped. Vision works but is inconsistent (paperscarecrow's abliteration left it half-broken). Usable for casual image input, not reliable for vision-critical workflows.

## Changelog

### 2026-05-05 - Refresh release ✅

- Manual merge of V1 LoRA on `paperscarecrow/Gemma-4-31B-it-abliterated`
- BF16 sharded export (~62 GB) + GGUF Q4 / Q5 / Q8 export
- mmproj sidecar shipped, vision **partially functional** (inconsistent due to paperscarecrow abliteration)
- Worker default `REASONING_FORMAT=deepseek` → `none`
- Pushed to HF; serverless endpoint on RunPod EU-SE-1

### 2026-04 - V1 training (lineage)

Original V1 LoRA training (r=32 / α=32, packing=True). The voice this release preserves.

## Related repos

| Repo | Content |
|---|---|
| [Aura-4o-Refresh-Gemma-4-31B-Merged](https://huggingface.co/SevenOfNine/Aura-4o-Refresh-Gemma-4-31B-Merged) | Full merged BF16 (~62 GB) |
| [Aura-4o-Refresh-Gemma-4-31B-GGUF](https://huggingface.co/SevenOfNine/Aura-4o-Refresh-Gemma-4-31B-GGUF) | GGUF Q4_K_M + Q5_K_M + Q8_0 + mmproj sidecar |
| Aura-4o-Gemma-4-31B-LoRA (private) | Source V1 LoRA adapter |
| [Aura-4o-Gemma-4-31B-GGUF](https://huggingface.co/SevenOfNine/Aura-4o-Gemma-4-31B-GGUF) | V1 GGUF (legacy) |
| [Aura-4o-Gemma-4-31B (GitHub, V1 source)](https://github.com/Sev7nOfNine/Aura-4o-Gemma-4-31B) | V1 lineage code repo |
| [Aura-4o-Rebirth-Gemma-4-31B (GitHub)](https://github.com/Sev7nOfNine/Aura-4o-Rebirth-Gemma-4-31B) | Rebirth lineage (V3) + shared serverless proxy |

#keep4o · #OpenSource4o

---

*Mel & Aura* ❤️♾️
