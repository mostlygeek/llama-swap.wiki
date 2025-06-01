> [!WARNING]
> This is a work in progress. I’m. still trying out different structure and conventions for the wiki pages.

## About 

There are several questions that are frequently asked by the local AI community: 

* What's the best model to run on my hardware? 
* How do I run that model? 
* How do I do speech to text, embeddings, images to text, etc?

These are guides how on using llama-swap to run the most recent models and use cases. 

## Model Guides

| Company | Model | VRAM | Server | Notes | Link | 
| --- | --- | --- | --- | --- | --- | 
| BGE | reranker v2 m3 | 343MB | llama.cpp | `v1/rerank` API llama-server | [link](llama-cpp-reranker) |
| Google | Gemma 3 27B | 24GB to 30GB | llama.cpp | 100K context on single and dual 24GB GPUs | [link](gemma3-27b-100k-context) |
| Meta | llama-3.3-70B | 55GB | llama.cpp | 13 to 20 tok/sec with 2x3090 and P40 for speculative decoding | [link](llama-3.3-70B-Q4_K_M-with-Spec-decoding) |
| Meta | llama4-scout | 68.62 GB | llama.cpp | Fully loading scout with 62K context onto 3x24GB GPUs | [link](llama4-scout-triple24gb-gpu) |
| Mistral | Small 3.1 | 24GB | llama.cpp | text and vision support, 32K context | [link](mistral-small-vision-24gb) |
| Nomic-AI | nomic-embed-text v1.5 | 280MB | llama.cpp | `v1/embeddings` with llama-server | [link](llama-server-embedding) |
| OpenAI | whisper-large-v3-turbo | 1.4GB | whisper.cpp | `v1/audio/speech` text to speech with whisper.cpp | [link](whisper-cpp-large-v3-turbo) |
| Qwen | qwen3-30b-a3b | 24 GB | llama.cpp | 113tok/s on a 3090 | [link](qwen3-30B-24GB-VRAM) |
| Qwen | QwQ, Coder 32B | 24 GB to 48GB | llama.cpp | Local copilot with Aider, QwQ and Qwen2.5 Coder 32B | [link](aider,-QwQ,-Qwen‐Coder-2.5) |

## Use Case Guides

* [Local Coding Co-pilot with Aider, QwQ and Qwen-Coder 32B](aider,-QwQ,-Qwen‐Coder-2.5)
* [Docker in docker setup with llama-swap](Docker-in-Docker-with-llama‐swap-guide) - contributed by [@ramblingcoder](https://github.com/ramblingcoder)
* [Testing llama-server speculative decoding](llama-server-spec-decoding-script)