Mistral Small 3.1 (2503) with vision is supported by llama-server. 

* Download GGUFs: [bartowski/mistralai_Mistral-Small-3.1-24B-Instruct-2503-GGUF](https://huggingface.co/bartowski/mistralai_Mistral-Small-3.1-24B-Instruct-2503-GGUF). 
* A 24GB GPU can fit: 
  - mistralai_Mistral-Small-3.1-24B-Instruct-2503-Q5_K_L.gguf (17.81GB)
  - mmproj-mistralai_Mistral-Small-3.1-24B-Instruct-2503-f16.gguf (878MB)
  - 32K context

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
  "q8-kv": |
    --cache-type-k q8_0
    --cache-type-v q8_0

models:
  # 13.6 tok/sec - P40
  # 38.5 tok/sec - 3090
  "mistral-small":
    env:
      # limit it to 3090
      - "CUDA_VISIBLE_DEVICES=GPU-6f0"
    cmd: |
      ${server-latest}
      ${q8-kv}
      --ctx-size 32760
      --swa-full
      --model /path/to/models/mistralai_Mistral-Small-3.1-24B-Instruct-2503-Q5_K_L.gguf
      --mmproj /path/to/models/mmproj-mistralai_Mistral-Small-3.1-24B-Instruct-2503-f16.gguf
      # https://huggingface.co/mistralai/Mistral-Small-3.1-24B-Instruct-2503
      --temp 0.15
```