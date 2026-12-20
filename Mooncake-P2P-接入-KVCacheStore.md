## 方案简介

本方案基于 Mooncake commit [`07c10b81`](https://github.com/kvcache-ai/Mooncake/commit/07c10b8135b9e57475a2f5d174286e82ffc35575) 的 P2P Store 接入 KVCacheStore。SGLang HiCache 通过 P2P DummyClient 将缓存读写交给同节点的 RealClient；RealClient 优先访问普通 P2P 副本，普通副本明确未命中时，才通过 EFC 从 KVCacheStore 读取。

- **Mooncake：** KVCacheStore 接入改动见 [PR #6657](https://github.com/kvcache-ai/Mooncake/pull/6657)（目标分支 `P2P-Mooncake-Store`，草稿尚未合入）。
- **主要改动：** P2P Master 在普通副本索引之外维护独立的冷布局索引。RealClient 异步写入 KVCacheStore，写入成功后才登记冷布局；回读时 Master 返回布局，RealClient 读取正文。冷索引驻内存，Master 重启后不自动恢复。
- **KVCacheStore SDK：** C/C++ `libkvcs` `1.0.2`（修订 `69941ac9`），仅启用冷层的 RealClient 加载。

## 支持的推理引擎版本

| 推理引擎 | 版本 | 适用范围 |
| --- | --- | --- |
| SGLang | [`v0.5.23`](https://github.com/sgl-project/sglang/releases/tag/v0.5.23) | 使用带 DeepSeek V4 Hybrid HiCache 适配的运行时和配套 P2P Dummy wheel，可按下文部署。未修改的社区运行时不作为本示例的部署包。 |

## 1. 准备环境和镜像

| 配置项 | 要求 |
| --- | --- |
| 推理运行时 | 带 V4 Hybrid HiCache 适配的 SGLang `v0.5.23`，搭配由 Mooncake commit `07c10b81` 构建的 P2P Dummy wheel `0.3.14+p2p.baseline.07c10b81`（Python 3.12、Linux amd64）。 |
| 示例模型 | DeepSeek-V4.1-Flash。 |
| Mooncake Master / RealClient | 共用 `mooncake-p2p-kvcs-20261218-07c10b81-8e2445fbb386-amd64.docker.tar.zst`（Linux amd64）。从交付渠道获取离线镜像，以及上面的适配运行时和 wheel。 |
| KVCacheStore | EFC 已部署并连接目标 KVCacheStore 后端，所选挂载点可读写。使用多个 RealClient 时，各节点需接入同一共享后端，并使用相同的缓存命名空间。 |

在镜像准备机导入离线包，按 `docker load` 输出的标签将同一镜像分发给 Master 和 RealClient。

```bash
set -o pipefail
zstd -dc mooncake-p2p-kvcs-20261218-07c10b81-8e2445fbb386-amd64.docker.tar.zst | docker load
```

## 2. 部署架构

```mermaid
flowchart LR
  sglang["SGLang HiCache / DummyClient"] <-->|"本地 RPC 和共享 Host 缓冲"| real["Mooncake P2P RealClient"]
  real <-->|"普通副本数据"| peer["其他 RealClient"]
  real -.->|"普通路由、冷布局 RPC"| master["Mooncake P2P Master"]
  real <-->|"Unix Socket 和共享内存"| efc["KVCS EFC"]
  efc <-->|"冷数据读写"| store["KVCacheStore"]
```

- **DummyClient 与 RealClient：** DummyClient 运行在 SGLang 进程内。RealClient 的 Dummy RPC 监听本地回环地址，注册 Host 缓冲时通过抽象 Unix Socket 传递文件描述符。Kubernetes 示例将两者放在同一 Pod，共用网络命名空间。
- **RealClient 与 EFC：** 两侧分别挂载同一底层 Socket 卷和共享内存卷，示例路径为 `/var/run/kvcs` 和 `/dev/shm/kvcs`；共享内存卷需支持并容纳 SDK 数据缓冲。该共享内存与 SGLang 的 Host 缓冲是两块独立的内存。
- **Master 与各 RealClient：** Master `50051/TCP` 用于元数据 RPC，不转发缓存正文。各 RealClient 的 `12345/TCP` 用于 Peer RPC，需要在参与 P2P 的节点间可达。管理端口仅用于受信网络，不对公网开放。

启动顺序：**EFC 和 Master 就绪 → RealClient → SGLang**。

## 3. 启动 Mooncake P2P Master

在 Master 容器中执行。Kubernetes Service 将 `50051/TCP` 指向 Master，下文使用服务名 `mooncake-p2p-master`。

```bash
exec /opt/mooncake/bin/mooncake_p2p_master \
  --rpc_address=0.0.0.0 --rpc_port=50051 --enable_ha=false \
  --metrics_host=127.0.0.1 --metrics_port=9001 \
  --kvcs_enabled=true --kvcs_index_max_bytes=1073741824
```

`kvcs_index_max_bytes` 必须大于 `0`；示例为 1 GiB。每条索引按「键长度 + 32 字节」计入预算，不含索引容器开销，也不是 KVCacheStore 数据容量。

## 4. 启动 Mooncake P2P RealClient

在 RealClient 容器中执行。使用 Kubernetes Downward API 将 `status.podIP` 注入 `POD_IP`，按实际 EFC 配置填写挂载点编号，并为该业务设置独立的 `MOONCAKE_KVCS_NAMESPACE`。示例使用 TCP，普通 DRAM 层分配 4 GiB；生产环境按缓存需求调整容量。

```bash
set -e
: "${POD_IP:?请注入 RealClient 的 Pod IP}"
export KVCS_SHM_DIR=/dev/shm/kvcs
export MOONCAKE_KVCS_EFC_SOCKET=/var/run/kvcs/efc-grpc.sock
export MOONCAKE_KVCS_MOUNTPOINT_INDEX=1
export MOONCAKE_KVCS_NAMESPACE=sglang-p2p

exec /opt/mooncake/bin/mooncake_p2p_client \
  --host="$POD_IP" --master_server_address=mooncake-p2p-master:50051 \
  --metadata_server=P2PHANDSHAKE --protocol=tcp --port=50052 --client_rpc_port=12345 \
  --tiered_backend_config='{"tiers":[{"type":"DRAM","capacity":4294967296,"priority":100,"allocator_type":"OFFSET"}]}' \
  --runtime_config='{"kvcs_enabled":true}' \
  --enable_http_server=true --http_port=9401
```

`1` 是示例挂载点编号，必须与目标 EFC 的配置一致。`P2PHANDSHAKE` 用于建立 Mooncake 数据传输连接，不替代 Master RPC 地址。只设置环境变量不会开启冷层，RealClient 的 `--runtime_config` 和 Master 的 `--kvcs_enabled` 都要启用。

## 5. 启动 SGLang

在带 V4 适配的 SGLang 容器中，用启动 SGLang 的同一个 Python 环境安装配套 Dummy wheel。

```bash
python3 -m pip install --no-deps 'mooncake_transfer_engine-0.3.14+p2p.baseline.07c10b81-cp312-cp312-manylinux_2_39_x86_64.whl'
```

RealClient 就绪后，在同一 SGLang 容器中设置 `MODEL_PATH`、`TP_SIZE` 和 `EP_SIZE`，分别指向模型目录、张量并行数和专家并行数，再执行：

```bash
set -e
: "${MODEL_PATH:?请设置模型目录}"
: "${TP_SIZE:?请设置张量并行数}"
: "${EP_SIZE:?请设置专家并行数}"
export MOONCAKE_STORE_BACKEND=p2p
export SGLANG_ENABLE_DSV41_ENGRAM_HOST_TABLE=1

exec python3 -m sglang.launch_server \
  --model-path "$MODEL_PATH" --host 0.0.0.0 --port 8000 \
  --tp-size "$TP_SIZE" --ep-size "$EP_SIZE" --reasoning-parser deepseek-v41 \
  --disable-cuda-graph --no-enable-decoder-swa-bounded-replay \
  --page-size 256 --enable-hierarchical-cache --hicache-ratio 1.0 \
  --hicache-storage-backend mooncake --hicache-mem-layout page_first --hicache-io-backend kernel \
  --hicache-write-policy write_through --hicache-storage-prefetch-policy wait_complete \
  --hicache-storage-backend-extra-config '{"standalone_storage":true,"check_server":false,"client_server_address":"127.0.0.1:50052"}'
```

`client_server_address` 指向同 Pod 的 RealClient Dummy RPC 端口，不填 Master 的 `50051`。SGLang 容器不需要设置 EFC Socket 或 KVCacheStore 挂载点。
