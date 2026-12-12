This page tracks the integration of Alibaba Cloud KVCacheStore with Mooncake and vLLM. It records the pull request, Docker image or test tag, and key changes for each build so you can choose an image for integration testing.

## Mooncake image tag conventions

- **Release builds** use `<mooncake-version>-kvcs<libkvcs-version>`, for example `0.3.14-kvcs0.6.0`.
- **PR builds** use `pr<PR-number>-<commit-prefix>-kvcs<libkvcs-version>`. In `pr6345-8d6d172c-kvcs0.6.0`, `6345` is the Mooncake PR number, `8d6d172c` is the source commit prefix, and `0.6.0` is the libkvcs SDK version.
- **Architecture-specific tags** end in `-amd64` or `-arm64`. The base tag supports both architectures.
- **Nightly builds** publish the moving `mainline` tag from upstream Mooncake `main` with the latest published libkvcs SDK.

Set the `tag` input explicitly when dispatching a release or PR build in the [Mooncake image workflow](https://github.com/aliyun/kvcachestore-sdk/actions/workflows/mooncake-images.yml).

## Mooncake v0.3.14

[Mooncake PR #6345](https://github.com/kvcache-ai/Mooncake/pull/6345)

**Docker image**

```text
ghcr.io/aliyun/kvcs/mooncake:pr6345-8d6d172c-kvcs0.6.0
```

- Shared disk pool support through the Standard SDK
- Tenant-scoped and versioned storage keys
- Mountpoint selection by index in the Low Level SDK (defaults to `0`)
- OpLog-based failover recovery and watermark-driven reclamation

## vLLM DummyClient

vLLM PR #73810

**G49 internal test image tag** (based on vLLM `v0.33.0`)

```text
v0.33.0-dummy-client-upstream-a3584932be86
```

- DummyClient mode (`dummy-client`)
- Access to DFS replicas through the local `mooncake_client`
- Batch reads split to fit the staging buffer

## Mooncake main (historical)

> **This pull request and Docker image are incomplete.**

[Mooncake PR #6250](https://github.com/kvcache-ai/Mooncake/pull/6250)

**Docker image**

```text
ghcr.io/aliyun/kvcs/mooncake:pr6250-a06ce67-kvcs0.6.0
```

- Shared disk pool support through the Standard SDK
- DFS watermark eviction ordered by last access
- Tenant-scoped keys for reads, writes, and deletes
