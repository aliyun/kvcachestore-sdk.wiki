# KVCacheStore End-to-End Integration

Find your inference engine and version, then choose an integration. Each solution page lists the required images and packages and how to deploy them.

| Inference Engine | Upstream Release | Integration Option | Overview |
| --- | --- | --- | --- |
| SGLang | v0.5.20 | [Mooncake master托管KVCS index 接入 KVCacheStore](https://github.com/aliyun/kvcachestore-sdk/wiki/Mooncake-master%E6%89%98%E7%AE%A1KVCS-index-%E6%8E%A5%E5%85%A5-KVCacheStore) | Use SGLang’s built-in Mooncake backend with the `26094220` image for Master and RealClient. |
| SGLang | v0.5.23 | [Mooncake P2P 接入 KVCacheStore](https://github.com/aliyun/kvcachestore-sdk/wiki/Mooncake-P2P-%E6%8E%A5%E5%85%A5-KVCacheStore) | Use an adapted SGLang HiCache runtime with Mooncake P2P. RealClient reads from KVCacheStore when no P2P replica is available. |
| vLLM | v0.34.0 | [Patched Mooncake Store connector](https://github.com/aliyun/kvcachestore-sdk/wiki/vLLM-v0.34.0-Patched-Mooncake-Store-Connector) (PR build) | Use the patched vLLM image to forward reads and writes to a local RealClient and split batches to fit the staging buffer. |
| vLLM | v0.34.0 | [External Mooncake connector](https://github.com/aliyun/kvcachestore-sdk/wiki/vLLM-v0.34.0-External-Mooncake-Connector) (development preview) | Keep the upstream vLLM image and install connector 0.2.0 as a wheel, without rebuilding vLLM. |
| vLLM | v0.33.0 | [Patched Mooncake Store connector](https://github.com/aliyun/kvcachestore-sdk/wiki/vLLM-v0.33.0-Patched-Mooncake-Store-Connector) (PR build) | Add DummyClient mode to the v0.33.0 image to read DFS replicas through a local RealClient and split batches to fit the staging buffer. |
