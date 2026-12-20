# vLLM v0.34.0: External Mooncake connector

Keep the upstream vLLM image and install Mooncake connector 0.2.0 as a wheel to connect vLLM to a local Mooncake RealClient without rebuilding vLLM.

> Development preview.

## Images and packages

- vLLM: `vllm/vllm-openai:v0.34.0-x86_64`.
- Mooncake Master and RealClient: `ghcr.io/aliyun/kvcs/mooncake:0.3.12.post1-pr6413-a31312c689d6-kvcs0.6.0`.
- Download the [matching release assets](https://github.com/aliyun/kvcachestore-sdk/releases/tag/0.3.12.post1-pr6413-a31312c689d6-kvcs0.6.0) to one directory. The client wheels require Linux amd64, Python 3.12, and glibc 2.35 or newer.

## Deploy

1. Follow the [Mooncake and KVCacheStore setup](https://github.com/aliyun/kvcachestore-sdk/wiki/Mooncake-KVCS-SGLang-and-vLLM#2-部署架构) to start EFC, Master, and RealClient before starting vLLM. vLLM and RealClient need the same host and network namespace; the example uses a shared pod.
2. In the vLLM container, run from the release asset directory:

   ```bash
   if python3 -m pip show mooncake-transfer-engine-cuda13 >/dev/null 2>&1; then
     python3 -m pip uninstall -y mooncake-transfer-engine-cuda13
   fi
   bash install.sh vllm
   ```

   This installs the matching Mooncake native wheel and connector while keeping the existing vLLM, Torch, and GPU dependencies.

3. Once RealClient is ready, run from the same directory:

   ```bash
   unset PYTORCH_CUDA_ALLOC_CONF
   export MODEL=/models/model
   export VLLM_IMAGE_TAG=vllm/vllm-openai:v0.34.0-x86_64
   export REAL_CLIENT_ADDRESS=127.0.0.1:50052
   export MOONCAKE_CACHE_PREFIX=auto
   export MOONCAKE_LOCAL_BUFFER_SIZE=16777216
   export MOONCAKE_READ_BUFFER_SIZE=134217728
   export MOONCAKE_WRITE_BUFFER_SIZE=134217728
   export MOONCAKE_KV_ROLE=kv_both

   exec bash launch.sh \
     --host 0.0.0.0 --port 8000 --tensor-parallel-size 8 \
     --enable-prefix-caching --enable-prompt-tokens-details
   ```

   `launch.sh` reads `kv-transfer-config.json` and applies the environment overrides. Buffer sizes are bytes per worker and take effect on restart. The local GPU cache and external KVCacheStore cache work independently. Shared store reset and sleep/cache remapping are not supported.

[Back to engine versions](https://github.com/aliyun/kvcachestore-sdk/wiki)
