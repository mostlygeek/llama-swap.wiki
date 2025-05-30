These configurations for gemma3 27b fit 100K context on: 

- a single 24GB GPU with Q8 KV quantization
- dual 24GB GPUs with no KV quantization 
- examples tested on single 3090, single P40, dual 3090 and dual P40s. 

## Setup

* Download both the model and the mmproj files from Google's huggingface repo: [google/gemma-3-27bit-qat-q4_0](https://huggingface.co/google/gemma-3-27b-it-qat-q4_0-gguf/tree/main)
* Use latest llama-server.  Version ([b5547](https://github.com/ggml-org/llama.cpp/releases/tag/b5547)) used for these configs.

## Config

```yaml
macros:
  "server-latest":
    /path/to/llama-server/llama-server-latest
    --host 127.0.0.1 --port ${PORT}
    --flash-attn -ngl 999 -ngld 999
    --no-mmap

  # quantize KV cache to Q8, increases context but
  # has a small effect on perplexity
  # https://github.com/ggml-org/llama.cpp/pull/7412#issuecomment-2120427347
  "q8-kv": "--cache-type-k q8_0 --cache-type-v q8_0"

models:
  # fits on a single 24GB GPU w/ 100K context
  # requires Q8 KV quantization
  "gemma":
    env:
      # 3090 - 35 tok/sec
      - "CUDA_VISIBLE_DEVICES=GPU-6f0"

      # P40 - 11.8 tok/sec
      #- "CUDA_VISIBLE_DEVICES=GPU-eb1"
    cmd: |
      ${server-latest}
      ${q8-kv}
      --ctx-size 102400
      -ngl 99
      --model /path/to/models/google_gemma-3-27b-it-Q4_K_L.gguf
      --mmproj /path/to/models/gemma-mmproj-model-f16-27B.gguf
      --temp 1.0
      --repeat-penalty 1.0
      --min-p 0.01
      --top-k 64
      --top-p 0.95

  # Requires 30GB VRAM
  #  - Dual 3090s, 38.6 tok/sec
  #  - Dual P40s, 15.8 tok/sec
  "gemma-full":
    env:
      # 3090s
      - "CUDA_VISIBLE_DEVICES=GPU-6f0,GPU-f10"

      # P40s
      # - "CUDA_VISIBLE_DEVICES=GPU-eb1,GPU-ea4"
    cmd: |
      ${server-latest}
      --ctx-size 102400
      -ngl 99
      --model /path/to/models/google_gemma-3-27b-it-Q4_K_L.gguf
      --mmproj /path/to/models/gemma-mmproj-model-f16-27B.gguf
      --temp 1.0
      --repeat-penalty 1.0
      --min-p 0.01
      --top-k 64
      --top-p 0.95
      # uncomment if using P40s
      # -sm row
```

> [!TIP]
> Try [path.to.sh](https://github.com/mostlygeek/path.to.sh).