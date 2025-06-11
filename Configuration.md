> [!NOTE]
> Docs are a WIP. However, try copy/pasting the example below into
> an LLM, it should be able to answer questions about it with the 
> comments provided. 

# Full Example

```yaml
# llama-swap YAML configuration example
# -------------------------------------
#
# - Below are all the available configuration options for llama-swap. 
# - Settings with a default value, or noted as optional can be omitted. 
# - Settings that are marked required must be in your configuration file

# Seconds to wait for upstream to load and be ready to serve requests
# the minimum is 15 seconds and the default is 120 seconds
healthCheckTimeout: 500

# Valid log levels: debug, info (default), warn, error
logLevel: info

# Automatic Port Values
# use ${PORT} in model.cmd and model.proxy to use an automatic port number
# when you use ${PORT} you can omit a custom model.proxy value, as it will
# default to http://localhost:${PORT}

# override the default port (5800) for automatic port values
# in this example, ${PORT} will start at 10001 and the next usage
# of it will be 10002, 10003, etc. 
startPort: 10001

# macros create reusable snippets that can be used in 
# model.cmd, model.cmdStop, model.proxy and model.checkEndpoint
# macros are optional.
macros: 
  "latest-llama": >
    /path/to/llama-server/llama-server-ec9e0301
    --port ${PORT}

# `models` is required and defines all the settings for starting and 
# stopping the server for a model.
models:
  "llama":
    # cmd is required.
    cmd: |
      # from macros above
      ${latest-llama}
      --model path/to/Qwen2.5-1.5B-Instruct-Q4_K_M.gguf

    # environment variables are optional. Any variables define are made a part of
    # of the cmd's environment.
    env:
      - "CUDA_VISIBLE_DEVICES=0,1,2"

    # `proxy` defines a URL where to reach the server started by cmd. 
    # it defaults to `http://localhost:${PORT}` so if you use ${PORT} in 
    # `cmd` you can skip setting this. 
    proxy: http://127.0.0.1:8999

    # aliases names to use this model for
    aliases:
      - "gpt-4o-mini"
      - "gpt-3.5-turbo"

    # check this path for an HTTP 200 OK before serving requests
    # default: /health to match llama.cpp
    # use "none" to skip endpoint checking, but may cause HTTP errors
    # until the model is ready
    checkEndpoint: /custom-endpoint

    # automatically unload the model after this many seconds
    # ttl values must be a value greater than 0
    # default: 0 = never unload model
    ttl: 60

    # `useModelName` overrides the model name sends a specific name to the 
    # upstream server. Useful when the upstream server expects names in a 
    # specific format.
    useModelName: "qwen:qwq"

  # unlisted models do not show up in /v1/models or /upstream lists
  # but they can still be requested as normal
  "qwen-unlisted":
    unlisted: true
    cmd: llama-server --port ${PORT} -m Llama-3.2-1B-Instruct-Q4_K_M.gguf -ngl 0

  # container run times like Docker and Podman can also be used with a 
  # a combination of cmd and cmdStop. 
  "docker-llama":
    proxy: "http://127.0.0.1:${PORT}"
    cmd: |
      docker run --name dockertest
      --init --rm -p ${PORT}:8080 -v /mnt/nvme/models:/models
      ghcr.io/ggml-org/llama.cpp:server
      --model '/models/Qwen2.5-Coder-0.5B-Instruct-Q4_K_M.gguf'

    # use a custom command to stop the model when swapping. By default
    # this is SIGTERM on POSIX systems, and taskkill on Windows systems
    # the ${PID} variable can be used in cmdStop, it will be automatically replaced
    # with the PID of the running model
    cmdStop: docker stop dockertest

# Groups provide advanced controls over model swapping behaviour. Using groups
# some models can be kept loaded indefinitely, while others are swapped out.
#
# Using `groups` is optional. By default all models are placed into an internal `(default)` 
# group that will only keep one model running at a time. 
#
# Tips:
#
#  - model ids must be defined in the Models section
#  - a model can only be a member of one group
#  - group behaviour is controlled via the `swap`, `exclusive` and `persistent` fields
#  - see issue #109 for details
#
# NOTE: the example below uses model names that are not defined above for demonstration purposes
groups:
  # group1 is the default behaviour of llama-swap where only one model is allowed
  # to run a time across the whole llama-swap instance
  "group1":
    # swap controls the model swapping behaviour in within the group
    # - true : only one model is allowed to run at a time
    # - false: all models can run together, no swapping
    swap: true

    # exclusive controls how the group affects other groups
    # - true: causes all other groups to unload their models when this group runs a model
    # - false: does not affect other groups
    exclusive: true

    # members references the models defined above
    members:
      - "llama"
      - "qwen-unlisted"

  # models in this group are never unloaded
  "group2":
    swap: false
    exclusive: false
    members:
      - "docker-llama"
      # (not defined above, here for example)
      - "modelA"
      - "modelB"

  "forever":
    # setting persistent to true causes the group to never be affected by the swapping behaviour of
    # other groups. It is a shortcut to keeping some models always loaded.
    persistent: true

    # set swap/exclusive to false to prevent swapping inside the group and effect on other groups
    swap: false
    exclusive: false
    members:
      - "forever-modelA"
      - "forever-modelB"
      - "forever-modelc"

#
# llama-server key flag reference
# ===============================
#
# For full flags and documentation see: 
# see: https://raw.githubusercontent.com/ggml-org/llama.cpp/refs/heads/master/tools/server/README.md
#
# > At the very least, you need to define the model:
# -m, --model FNAME | model path
#
# > controls listening address for llama-server
# --host HOST | ip address to listen, defaults to 127.0.0.1
# --port PORT | port to listen on, defaults to 8080, recommend using ${PORT} macro
#
# > key inference flags:
#
# -fa, --flash-attn | enable Flash Attention (default: disabled)
# -ngl, --gpu-layers, --n-gpu-layers N | number of layers to store in VRAM
# -c, --ctx-size N | size of the prompt context (default: 4096, 0 = loaded from model)
#
# > use these to quantize the KV cache, uses less memory but impacts performance
# > recommended to use q8_0. default is f16
#
# -ctk, --cache-type-k TYPE | KV cache data type for K
# -ctv, --cache-type-v TYPE | KV cache data type for V
#
# > enable logging, usually unnecessary 
# --verbose | enable verbose logging 

```
