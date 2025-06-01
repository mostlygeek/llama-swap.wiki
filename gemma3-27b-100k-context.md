
> [!WARNING]
> There is a currently a bug with gemma3 at high context that produces `<unused32>` errors.
> see this [issue](https://github.com/ggml-org/llama.cpp/issues/12433#issuecomment-2927445730)

These configurations for gemma3 27b fit 100K context on: 

- a single 24GB GPU with q4_0 KV quantization
- dual 24GB GPUs with no KV quantization 
- examples tested on single 3090, single P40, dual 3090 and dual P40s. 

## Setup

* Download both the model and the mmproj files from Google's huggingface repo: [google/gemma-3-27bit-qat-q4_0](https://huggingface.co/google/gemma-3-27b-it-qat-q4_0-gguf/tree/main)
* Use latest llama-server.  Version ([b5555](https://github.com/ggml-org/llama.cpp/releases/tag/b5555)) used for these configs.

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

  "gemma3-args": |
      --model /path/to/models/gemma-3-27b-it-q4_0.gguf
      --temp 1.0
      --repeat-penalty 1.0
      --min-p 0.01
      --top-k 64
      --top-p 0.95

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
      ${gemma3-args}
      --ctx-size 102400
      --mmproj /path/to/models/gemma-mmproj-model-f16-27B.gguf

  # single GPU w/ draft model (lower context)
  "gemma-fit":
    env:
      - "CUDA_VISIBLE_DEVICES=GPU-6f0"
    cmd: |
      ${server-latest}
      ${q8-kv}
      ${gemma3-args}
      --ctx-size 32000
      --ctx-size-draft 32000
      --model-draft /path/to/models/gemma-3-4b-it-q4_0.gguf
      --draft-max 8 --draft-min 4

  # Requires 30GB VRAM for 100K context and non-quantized cache
  #  - Dual 3090s, 38.6 tok/sec
  #  - Dual P40s, 15.8 tok/sec
  "gemma-full":
    env:
      # 3090 - 38 tok/sec
      - "CUDA_VISIBLE_DEVICES=GPU-6f0,GPU-f10"

      # P40 - 15.8 tok/sec
      #- "CUDA_VISIBLE_DEVICES=GPU-eb1,GPU-ea4"
    cmd: |
      ${server-latest}
      ${gemma3-args}
      --ctx-size 102400
      --mmproj /path/to/models/gemma-mmproj-model-f16-27B.gguf
      #-sm row

  # Requires: 35GB VRAM for 100K context w/ 4b model
  # with 4b as a draft model
  # note: --mmproj not compatible with draft models

  "gemma-draft":
    env:
      # 3090 - 38 tok/sec
      - "CUDA_VISIBLE_DEVICES=GPU-6f0,GPU-f10"
    cmd: |
      ${server-latest}
      ${gemma3-args}
      --ctx-size 102400
      --model-draft /path/to/models/gemma-3-4b-it-q4_0.gguf
      --ctx-size-draft 102400
      --draft-max 8 --draft-min 4
```

## Speculative Decoding Stats

Uses [this testing script](llama-server-spec-decoding-script).

### no draft model
| prompt | n | tok/sec | draft_n | draft_accepted | ratio |
|--------|---|---------|---------|----------------|-------|
| create a one page html snake game in javascript | 1600 | 38.71 | null | null | N/A |
| write a snake game in python | 1929 | 38.49 | null | null | N/A |
| write a story about a dog | 859 | 38.88 | null | null | N/A |

### 4b draft model
| prompt | n | tok/sec | draft_n | draft_accepted | ratio | Δ % |
|--------|---|---------|---------|----------------|-------|-----|
| create a one page html snake game in javascript | 1542 | 49.07 | 1422 | 956 | 0.67 | 26.7% |
| write a snake game in python | 1904 | 50.67 | 1709 | 1236 | 0.72 | 31.6% |
| write a story about a dog | 982 | 33.97 | 1068 | 282 | 0.26 | -14.4% |

> [!TIP]
> Try [path.to.sh](https://github.com/mostlygeek/path.to.sh).