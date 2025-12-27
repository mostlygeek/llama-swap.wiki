## Sources

- https://github.com/leejet/stable-diffusion.cpp
- https://github.com/leejet/stable-diffusion.cpp/tree/master/examples/server
- https://github.com/leejet/stable-diffusion.cpp/pull/1037 (PR for sd-server w/ examples)

the only workaround required is for health check endpoint since it doesn't expose a `/health`

```
macros:
  "home": "/home/user"
  "cache": "/home/user/.cache"

  "sd-server": |
    sd-server
    --listen-port ${PORT}
    --diffusion-fa
    --verbose

models:
  "z-image-turbo:Q8_0":
    checkEndpoint: "/"
    cmd: |
      ${sd-server}
      --diffusion-model ${home}/src/stable-diffusion.cpp/models/z_image_turbo-Q8_0.gguf
      --vae ${home}/src/ComfyUI/models/vae/ae.safetensors
      --llm ${cache}/llama.cpp/unsloth_Qwen3-4B-Instruct-2507-GGUF_Qwen3-4B-Instruct-2507-Q8_0.gguf
      --lora-model-dir ${home}/src/ComfyUI/models/loras/
```