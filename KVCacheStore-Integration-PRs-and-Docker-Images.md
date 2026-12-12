This page tracks the integration of Alibaba Cloud KVCacheStore with Mooncake and vLLM. It records the pull request, Docker image or test tag, and key changes for each build so you can choose an image for integration testing.

## Docker image tag conventions

- **Release** `<component-version>[-kvcs<libkvcs-version>][-<arch>]`
- **PR build (new tags)** `<component-version>-pr<PR-number>-<commit-prefix>[-kvcs<libkvcs-version>][-<arch>]`

For example, a release tag is `0.3.14-kvcs0.6.0` and a PR build tag would be `0.3.14-pr6345-8d6d172c-kvcs0.6.0`.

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

### Known issue with same-key refill after OpLog failover

After a Mooncake Master failover, a restored memory replica can retain `COMPLETE` status while it waits for the original RealClient to remount its segment. If the key has no readable replica, a same-key `BatchPut` can report success without writing data because `PutStart` returns `OBJECT_ALREADY_EXISTS`. KVCS watermark eviction can expose this when it removes the last readable replica.

The fix is deferred. Reproduced with the PR #6345 amd64 build above and with memory replicas only on [upstream Mooncake `main` at `e6b51fa73`](https://github.com/kvcache-ai/Mooncake/commit/e6b51fa73d506b91af3c5ee1973975d238deb0b1). [Related Mooncake RFC #3321](https://github.com/kvcache-ai/Mooncake/issues/3321).

## vLLM DummyClient

[vLLM PR #73828](https://github.com/vllm-project/vllm/pull/73828) targets `releases/v0.33.0`.

[vLLM PR #73810](https://github.com/vllm-project/vllm/pull/73810) tracks the change on `main`.

**GHCR test image for PR #73828** (vLLM `v0.33.0`)

```text
ghcr.io/aliyun/kvcs/vllm:0.33.0-pr73828-b2f3382c
```

The image includes `linux/amd64` and `linux/arm64`. Both builds passed the import smoke test and mocked DummyClient initialization and batch splitting checks. [Validation run](https://github.com/aliyun/kvcachestore-sdk/actions/runs/48970165300)

**Existing G49 internal test image tag** (based on vLLM `v0.33.0`)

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
