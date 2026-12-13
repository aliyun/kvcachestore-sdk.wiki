This page tracks the integration of Alibaba Cloud KVCacheStore with Mooncake and vLLM. It records the pull request, Docker image or test tag, and key changes for each build so you can choose an image for integration testing.

## Docker image tag conventions

- **Release** `<component-version>[-kvcs<libkvcs-version>][-<arch>]`
- **PR build (new tags)** `<component-version>-pr<PR-number>-<commit-prefix>[-kvcs<libkvcs-version>][-<arch>]`

For example, a release tag is `0.3.14-kvcs0.6.0` and a PR build tag is `0.3.14-pr6345-f86c33cc-kvcs0.6.0`.

## Mooncake 

### v0.3.14

[Mooncake PR #6345](https://github.com/kvcache-ai/Mooncake/pull/6345) targets `release/v0.3.14`. The [Docker build](https://github.com/aliyun/kvcachestore-sdk/actions/runs/49057005476) for [`f86c33cc`](https://github.com/kvcache-ai/Mooncake/commit/f86c33cc6e6ad6596752d610d01d30d0e3e977ca) includes `linux/amd64` and `linux/arm64`.

```text
ghcr.io/aliyun/kvcs/mooncake:0.3.14-pr6345-f86c33cc-kvcs0.6.0
```

- Shared disk pool support through the Standard SDK
- Tenant-scoped and versioned storage keys
- Mountpoint selection by index in the Low Level SDK (defaults to `0`)
- OpLog-based failover recovery and watermark-driven reclamation
- When KVCS returns `OBJECT_NOT_FOUND` during `BatchGet`, the client sends the original user key and tenant separately. The Master removes the stale DFS replica only if its ID still matches, so a retry can refill the key without invalidating a newer replica.

#### Known issue with same-key refill after OpLog failover

The PR #6345 amd64 integration test reproduced this by restarting both the Mooncake Master and the RealClient that owned the L2 memory segment. The test replaced the RealClient first, then restarted the Master with OpLog enabled. OpLog recovery retained the old `COMPLETE` replica record after the original segment was lost.

Once the key has no readable replica, a same-key `BatchPut` can report success without writing data because `PutStart` returns `OBJECT_ALREADY_EXISTS`. KVCS watermark eviction can expose this when it removes the last readable replica.

The fix is deferred. A memory-only OpLog restore test also reproduced the same write behavior on [upstream Mooncake `main` at `e6b51fa73`](https://github.com/kvcache-ai/Mooncake/commit/e6b51fa73d506b91af3c5ee1973975d238deb0b1). [Related Mooncake RFC #3321](https://github.com/kvcache-ai/Mooncake/issues/3321).


### main (historical)

> **This pull request and Docker image are incomplete.**

[Mooncake PR #6250](https://github.com/kvcache-ai/Mooncake/pull/6250)

**Docker image**

```text
ghcr.io/aliyun/kvcs/mooncake:pr6250-a06ce67-kvcs0.6.0
```

- Shared disk pool support through the Standard SDK
- DFS watermark eviction ordered by last access
- Tenant-scoped keys for reads, writes, and deletes



## vLLM Images

### v0.34.0

[vLLM PR #73967](https://github.com/vllm-project/vllm/pull/73967) targets `releases/v0.34.0`. The [Docker build](https://github.com/aliyun/kvcachestore-sdk/actions/runs/49074901656) for [`4118c190`](https://github.com/vllm-project/vllm/commit/4118c19016caaf2a2c1fd2cf91f4c54e7472874b) passed the import smoke test on `linux/amd64` and `linux/arm64`.

```text
ghcr.io/aliyun/kvcs/vllm:0.34.0-pr73967-4118c190
```

Set `"mode": "dummy-client"` in the Mooncake Store configuration to forward requests to a local `mooncake_client`. The worker splits batch reads and writes to fit the staging buffer.

An amd64 test with Mooncake 0.3.14 and registered CPU buffers read back four 3 MiB objects through an 8 MiB staging buffer. With DFS-only replicas on the POSIX backend, all bytes matched and the client's DFS read counter increased by 12 MiB.

### v0.33.0


[vLLM PR #73828](https://github.com/vllm-project/vllm/pull/73828) targets `releases/v0.33.0`.


```text
ghcr.io/aliyun/kvcs/vllm:0.33.0-pr73828-b2f3382c
```



The image includes `linux/amd64` and `linux/arm64`. Both builds passed the import smoke test and mocked DummyClient initialization and batch splitting checks. [Validation run](https://github.com/aliyun/kvcachestore-sdk/actions/runs/48970165300)

- DummyClient mode (`dummy-client`)
- Access to DFS replicas through the local `mooncake_client`
- Batch reads split to fit the staging buffer

### main branch
[vLLM PR #73810](https://github.com/vllm-project/vllm/pull/73810) tracks the change on `main`.

