# KVCacheStore End-to-End Integration

This wiki describes the recommended ways to integrate SGLang or vLLM with KVCacheStore. Choose your upstream release to find the matching images, setup steps, and what has been validated.

## SGLang

### v0.5.20

#### [Upstream image with an external HiCache backend](https://github.com/aliyun/kvcachestore-sdk/wiki/Mooncake-KVCS-SGLang-and-vLLM#4-部署-sglang-0520)

The external HiCache backend uses DummyClient to connect to the matching Mooncake RealClient.

Hardware validation:

- [ ] NVIDIA
- [ ] PPU

<details>
<summary>Deployment and validation notes</summary>

With the default configuration, DummyClient and RealClient must run on the same host and share a network namespace. Running them in the same pod is one option, not a requirement.

This setup uses the development prerelease from PR #6413 and external HiCache backend 0.1.0. Real KVCacheStore I/O and GPU inference have not yet been validated.

</details>

## vLLM

### v0.34.0

#### [Patched image](https://github.com/aliyun/kvcachestore-sdk/wiki/KVCacheStore-Integration-PRs-and-Docker-Images#v0340)

Use the patched image for this vLLM release and connect to the matching Mooncake 0.3.14 RealClient in DummyClient mode.

Hardware validation:

- [ ] NVIDIA
- [ ] PPU

<details>
<summary>Validation notes</summary>

PR #73967 provides images for amd64 and arm64. Batched reads with batch splitting were verified on amd64 using a POSIX backend, not KVCacheStore.

</details>

#### [Upstream image with an external connector (development preview)](https://github.com/aliyun/kvcachestore-sdk/wiki/Mooncake-KVCS-SGLang-and-vLLM#5-部署-vllm-0340)

Install external connector 0.2.0 in the upstream image and use DummyClient to connect to the matching Mooncake development build.

Hardware validation:

- [ ] NVIDIA
- [ ] PPU

<details>
<summary>Validation notes</summary>

This setup uses the development prerelease from PR #6413. Installation and CPU/DRAM reads and writes were validated. Real KVCacheStore I/O and GPU inference have not yet been validated.

</details>

### v0.33.0

#### [Patched image](https://github.com/aliyun/kvcachestore-sdk/wiki/KVCacheStore-Integration-PRs-and-Docker-Images#v0330)

Use the patched image for this vLLM release and connect to the matching Mooncake RealClient in DummyClient mode.

Hardware validation:

- [ ] NVIDIA
- [ ] PPU

<details>
<summary>Validation notes</summary>

PR #73828 provides images for amd64 and arm64. Tests verified imports, mocked DummyClient initialization, and batch splitting.

</details>
