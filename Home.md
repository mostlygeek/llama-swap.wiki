Welcome to the llama-swap wiki!

> [!WARNING]
> This is a work in progress. Trying out different structure and conventions for
> the wiki pages.

## Model Guides

These are community contributed guides for using llama-swap with models, backends and configurations. 

| Company | Model | VRAM | Server | Notes | Link | 
| --- | --- | --- | --- | --- | --- | 
| BGE | reranker v2 m3 | 343MB | llama.cpp | local OpenAI `v1/reranker` API llama-server | [link](llama-cpp-reranker) |
| Meta | llama-3.3-70B | 55GB | llama.cpp | 13 to 20 tok/sec with 2x3090 and P40 for speculative decoding | [link](llama-3.3-70B-Q4_K_M-with-Spec-decoding) |
| Nomic-AI | nomic-embed-text v1.5 | 280MB | llama.cpp | local OpenAI `v1/embeddings` API with llama-server | [link](llama-server-embedding) |
| OpenAI | whisper-large-v3-turbo | 1.4GB | whisper.cpp | speech to text with whisper.cpp | [link](whisper-cpp-large-v3-turbo) |
| Qwen | qwen3-30b-a3b | 24 GB | llama.cpp | 113tok/s on a 3090 | [link](qwen3-30B-24GB-VRAM) |
| Qwen | QwQ, Coder 32B | 24 GB to 48GB | llama.cpp | Local copilot with Aider, QwQ and Qwen2.5 Coder 32B | [link](aider,-QwQ,-Qwen‐Coder-2.5) |

