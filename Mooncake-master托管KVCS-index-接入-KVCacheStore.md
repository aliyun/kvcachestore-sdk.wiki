 ## 方案简介

下文以社区 [SGLang v0.5.20](https://github.com/sgl-project/sglang/releases/tag/v0.5.20) 为例，使用其自带的 Mooncake HiCache 后端。HiCache 把缓存读写交给 Mooncake RealClient，由 RealClient 通过 EFC 访问 KVCacheStore。

- **Mooncake：** 部署使用 `0.3.13` 的 Index 集成构建 `26094220`，基于社区 `main` 的 [`80eb52cc`](https://github.com/kvcache-ai/Mooncake/commit/80eb52cc7855b6b8c8f5a332d85fd279945ff7e2)。该基线在 `v0.3.14-rc1` 之后，由 [PR #3845](https://github.com/kvcache-ai/Mooncake/pull/3845) 合入。
- **主要改动：** Mooncake Master 维护 KVCacheStore 元数据索引，减少后端查询；RealClient 合并同一个 key 的并发读，共用一次 KVCacheStore 读取，并通过 FIFO 缓存复用已读数据。
- **KVCacheStore SDK：** `0.4.7`。

### PPU 适配

| 硬件 | Mooncake 离线镜像 | Mooncake 适配 |
| --- | --- | --- |
| PPU 1.5 | [PPU Mooncake 镜像（Linux amd64）](https://kvcachestore.oss-cn-hangzhou.aliyuncs.com/mooncake_kvcs/mooncake-kvcs-ppu1.5-sdk2.2.2-kvcs0.4.7-26094220-9c8e0259-test-amd64.docker.tar.zst) | 基于 `26094220`，适配提交 `9c8e0259`，使用 PPU SDK `2.2.2` 的 eRDMA 用户态库。 |

## 支持的推理引擎版本

| 推理引擎 | 版本 | 适用范围 |
| --- | --- | --- |
| SGLang | `v0.5.20` | 可按下文部署 |
| SGLang | `v0.5.21` 及后续版本 | 待验证 |
| vLLM | `v0.34.0` | 支持 |

## 1. 准备环境和镜像

| 配置项 | 要求 |
| --- | --- |
| 推理运行时 | SGLang `v0.5.20`，包含支持独立存储模式的 Mooncake Python 库 |
| 示例模型 | GLM-5.3-Flash |
| Mooncake Master / RealClient | 使用同一 [Index 离线镜像（Linux amd64）](https://kvcachestore.oss-cn-hangzhou.aliyuncs.com/mooncake_kvcs/mooncake-kvcs-probe-d5e92aa6-26094220-test-amd64-20261211.docker.tar.zst)；PPU 适配镜像见上表 |
| KVCacheStore | EFC 已配置为连接目标存储集群；RealClient 具备可用的 RDMA 设备、`libibverbs` provider 和足够的锁页内存 |

将所选离线包下载并保存为 `mooncake-amd64.tar.zst`，在镜像准备机导入。使用 `docker load` 输出的镜像标签，将同一镜像分发到 Kubernetes 节点或节点可访问的镜像仓库。

```bash
set -o pipefail
zstd -dc mooncake-amd64.tar.zst | docker load
```

## 2. 部署架构

```mermaid
flowchart LR
  sglang[SGLang HiCache / DummyClient] -->|共享内存 shm| real[Mooncake RealClient]
  real -->|Unix Socket 和共享内存| efc[KVCS EFC]
  real -.->|元数据 RPC| master[独立 Mooncake Master Pod]
  efc --> kvcs[KVCacheStore 存储集群]
```

- **DummyClient 与 RealClient** 必须访问同一片共享内存（shm）。DummyClient 在 SGLang 进程内运行，通过 shm 与 RealClient 交换缓存数据。
- **RealClient 与 EFC** 共享 `/var/run/kvcs` 和 `/dev/shm/kvcs`；两侧分别挂载到相同的底层卷。
- **Master** 管理缓存元数据和副本位置，不转发缓存数据。RDMA 用于 Mooncake 内存传输；KVCacheStore 读写通过 EFC。

启动顺序：**EFC 和 Master 就绪 → RealClient → SGLang**。

## 3. 启动 Mooncake Master

在 Master 容器执行。Kubernetes Service 须将 `50051/TCP` 指向 Master 容器；下文以服务名 `mooncake-master` 为例。

```bash
set -e
D=$(python3 -c 'import mooncake,os;print(os.path.dirname(mooncake.__file__))')

exec "$D/mooncake_master" \
  --rpc_address=0.0.0.0 \
  --rpc_port=50051 \
  --metrics_host=0.0.0.0 \
  --metrics_port=9001 \
  --default_kv_lease_ttl=30000 \
  --eviction_high_watermark_ratio=0.9
```

## 4. 启动 Mooncake RealClient

在 RealClient 容器中执行。按实际环境调整 Master 地址和内存容量；示例分别为内存缓存段和传输缓冲分配 4 GiB。

```bash
set -e
export MOONCAKE_KVCS_QUERY_TIMEOUT_MS=5000
export MOONCAKE_KVCS_OPERATION_TIMEOUT_MS=20000

D=$(python3 -c 'import mooncake,os;print(os.path.dirname(mooncake.__file__))')
IP=$(python3 -c 'import socket;print(socket.gethostbyname(socket.gethostname()))')
MASTER_ADDRESS=mooncake-master:50051
GLOBAL_SEGMENT_SIZE=4294967296
LOCAL_BUFFER_SIZE=4294967296

exec "$D/mooncake_client" \
  --host="$IP" \
  --metadata_server=P2PHANDSHAKE \
  --master_server_address="$MASTER_ADDRESS" \
  --protocol=rdma \
  --port=50052 \
  --threads=8 \
  --global_segment_size="$GLOBAL_SEGMENT_SIZE" \
  --local_buffer_size="$LOCAL_BUFFER_SIZE" \
  --enable_http_server=true \
  --http_port=9401
```

RealClient 启动时通过 EFC Socket 接入 KVCacheStore。`P2PHANDSHAKE` 用于建立 Mooncake 数据传输连接，不替代 Master RPC 地址。

## 5. 启动 SGLang

RealClient 就绪后，在 SGLang 容器中设置 `MODEL_PATH`、`TP_SIZE` 和 `MOONCAKE_CLIENT`，分别指定模型目录、张量并行数和 RealClient 的监听地址及端口（示例端口 `50052`），再执行：

```bash
set -e
: "${MODEL_PATH:?请设置模型目录}"
: "${TP_SIZE:?请设置张量并行数}"
: "${MOONCAKE_CLIENT:?请设置 RealClient 的地址和端口}"
export MOONCAKE_STANDALONE_STORAGE=1
export MOONCAKE_CLIENT

exec python3 -m sglang.launch_server \
  --model-path "$MODEL_PATH" \
  --host 0.0.0.0 \
  --port 8000 \
  --tp-size "$TP_SIZE" \
  --enable-hierarchical-cache \
  --hicache-ratio 1.5 \
  --hicache-storage-backend mooncake \
  --hicache-mem-layout page_first \
  --hicache-write-policy write_through \
  --hicache-storage-prefetch-policy timeout
```

## 6. 整体 TTFT

以下结果来自 8×NVIDIA H20、DeepSeek-V4.1-Flash、基于 SGLang `v0.5.23` 的混合缓存构建，使用本页的 Mooncake Index `0.3.13`（`26094220`）及 KVCacheStore SDK `0.4.7`。与上方部署示例不同，实测使用 Mooncake TCP、HiCache `wait_complete`，不分配 Mooncake 内存缓存段。

全长预热后，串行测试三组不同的 **202,819 token** 输入。每组先全量重算并等待缓存写入完成，再清理引擎的 GPU 和主机缓存，重放相同输入。TTFT 从客户端发出流式请求计时，到收到第一个实际输出 token 为止。

| 场景 | P50（ms） | 平均值（ms） | P95（ms） |
| --- | ---: | ---: | ---: |
| 全量重算（同轮输入） | 59,483.0 | 59,483.8 | 59,494.6 |
| **KVCacheStore 回读** | **1,166.2** | **1,133.8** | **1,169.4** |

三轮回读 TTFT 分别为 1,065.6、1,166.2、1,169.8 ms；每轮 GPU 和主机缓存均零命中，经 EFC 实际从 KVCacheStore 读取缓存，命中 **202,752 token（99.967%）**，只重算 **67 token**。P95 是三个样本的线性插值，不代表生产尾延迟。三轮首 token 均与全量重算一致，但后续 token 存在差异；这组数据仅用于评估 TTFT，不作为输出一致性结论。

[返回推理引擎版本索引](https://github.com/aliyun/kvcachestore-sdk/wiki)
