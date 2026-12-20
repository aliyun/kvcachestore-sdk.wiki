# vLLM v0.33.0: Patched Mooncake Store connector

Use the PR-built vLLM image to add DummyClient mode to the built-in Mooncake Store connector. It reads DFS replicas through a local RealClient and splits batches to fit the staging buffer.

## Images

- vLLM: `ghcr.io/aliyun/kvcs/vllm:0.33.0-pr73828-b2f3382c` (Linux amd64 and arm64; [PR #73828](https://github.com/vllm-project/vllm/pull/73828)).
- Mooncake: 0.3.14 or later with support for staging GPU buffers. See the [Mooncake 0.3.14 KVCacheStore test image and known issues](https://github.com/aliyun/kvcachestore-sdk/wiki/KVCacheStore-Integration-PRs-and-Docker-Images#v0314).

## Configure

1. Start `mooncake_client` on the same host and in the same network namespace as the vLLM ranks. Configure the Master address, transport, and DFS adapter on `mooncake_client`.
2. Point `MOONCAKE_CONFIG_PATH` at the Mooncake Store JSON file. Select `dummy-client` mode and set the address to match the local `mooncake_client --port`:

   ```json
   {
     "mode": "dummy-client",
     "client_server_address": "127.0.0.1:50052",
     "local_buffer_size": "4GB"
   }
   ```

   `local_buffer_size` is per rank. It must fit at least one complete KV object plus allocator headroom. For a DFS adapter that stages reads, also size `mooncake_client --local_buffer_size`.

3. Once RealClient is ready, start vLLM with the built-in connector:

   ```bash
   MOONCAKE_CONFIG_PATH=/path/to/mooncake_config.json \
     vllm serve /models/model \
       --kv-transfer-config '{"kv_connector":"MooncakeStoreConnector","kv_role":"kv_both"}'
   ```

   See the [connector guide for this build](https://github.com/vllm-project/vllm/blob/b2f3382c0ded1ce7e52fea45306a1a3c1ffca3f4/docs/features/mooncake_store_connector_usage.md#dummyclient-mode) for additional configuration.

[Back to engine versions](https://github.com/aliyun/kvcachestore-sdk/wiki)
