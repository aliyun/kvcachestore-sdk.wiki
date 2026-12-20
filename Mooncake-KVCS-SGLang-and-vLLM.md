# Mooncake KVCS 开发预览：vLLM 外置连接器

**部署 SGLang v0.5.20 请走 [Mooncake master托管KVCS index 接入 KVCacheStore](https://github.com/aliyun/kvcachestore-sdk/wiki/SGLang-v0.5.20-KVCacheStore-with-Mooncake)。** SGLang 方案使用 Index `26094220` 离线镜像。本页的 Prefix 镜像和启动命令用于 vLLM 外置连接器预览。

| 项目 | 版本 / 制品 |
| --- | --- |
| Mooncake | 从社区 main@4eecc4ae 整合，源码 `a31312c689d698931dd483fa2e38a48d4a09ff5d`；[社区 Draft PR #6413](https://github.com/kvcache-ai/Mooncake/pull/6413) |
| 服务镜像 | `ghcr.io/aliyun/kvcs/mooncake:0.3.12.post1-pr6413-a31312c689d6-kvcs0.6.0`，含 amd64 / arm64 |
| vLLM | 社区 `vllm/vllm-openai:v0.34.0-x86_64` |
| vLLM connector | 0.2.0 |
| 下载 | [开发预发行版与全部配套附件](https://github.com/aliyun/kvcachestore-sdk/releases/tag/0.3.12.post1-pr6413-a31312c689d6-kvcs0.6.0)；三个 wheel 与安装、启动脚本 |

外置适配与打包源码见 [SDK Draft PR #43](https://github.com/aliyun/kvcachestore-sdk/pull/43)。配套 wheel 要求 Linux amd64、Python 3.12、glibc ≥ 2.35；服务二进制版本为 `0.3.14 (git: a31312c)`，native wheel 发行版本为 `0.3.12.post1`。

## 1. 本版改动

- 增加 KVCS 轻量索引，减少重复查询，并隔离后台存储核对与前台读取。
- 优化批量读写和重复读取复用。
- 压缩重复 key 前缀，降低 Master 索引的内存占用；支持 Master 重启后重新登记。
- 完善 DummyClient 关闭与共享内存释放，避免在途操作仍使用的缓冲被提前回收。
- 配套 vLLM connector 0.2.0，登记连接器实际使用的 key 前缀。

本版为开发预发行版。Master 重启后的前缀重新登记不等于完整索引恢复；存储操作结果未知时需人工处理，进程重启本身不能解除该状态。

## 2. 部署架构

```mermaid
flowchart LR
  subgraph pod[推理 Pod]
    engine[vLLM connector<br/>进程内 DummyClient]
    real[Mooncake RealClient]
    efc[KVCS EFC]
    engine -->|本地 RPC / 共享内存| real
    real -->|KVCS SDK| efc
  end
  master[独立 Mooncake Master]
  kvcs[KVCacheStore 存储集群]
  real -.->|元数据 / 前缀登记| master
  efc --> kvcs
```

推理 Pod 包含 vLLM、RealClient、EFC 三个容器。vLLM 与 RealClient 共享网络命名空间及 `/dev/shm`；RealClient 与 EFC 共享 `/var/run/kvcs` 和 `/dev/shm/kvcs`。Master 管理元数据，缓存数据不经过 Master。

启动顺序：**EFC 和 Master → RealClient → vLLM**。地址、模型与容量按实际环境替换；独立 Master 的示例 Service 名为 `mooncake-master`。

## 3. 启动 Mooncake

Master 和 RealClient 必须一起升级到本版服务镜像。amd64 可固定为下面的不可变镜像，避免浮动 tag：

```text
ghcr.io/aliyun/kvcs/mooncake@sha256:61b0a6283606251ebc7d419d4f27d8728831c870327b5b8e822eee2124249d84
```

**Master：**

```bash
D=$(python3 -c 'import mooncake,os;print(os.path.dirname(mooncake.__file__))')
exec "$D/mooncake_master" \
  --rpc_address=0.0.0.0 --rpc_port=50051 \
  --enable_http_metadata_server=true \
  --http_metadata_server_host=0.0.0.0 --http_metadata_server_port=8080 \
  --metrics_host=0.0.0.0 --metrics_port=9001
```

**RealClient：**先确认本地 EFC 已连接 KVCS 存储集群。

```bash
export MOONCAKE_DFS_FS_ADAPTER=kvcs-lowlevel
export MOONCAKE_KVCS_EFC_SOCKET=/var/run/kvcs/efc-grpc.sock
export KVCS_SHM_DIR=/dev/shm/kvcs
export MOONCAKE_KVCS_MAX_KEY_SIZE=1024

D=$(python3 -c 'import mooncake,os;print(os.path.dirname(mooncake.__file__))')
IP=$(python3 -c 'import socket;print(socket.gethostbyname(socket.gethostname()))')
exec "$D/mooncake_client" \
  --host="$IP" --port=50052 --threads=8 --protocol=tcp \
  --global_segment_size=4294967296 --local_buffer_size=4294967296 \
  --master_server_address=mooncake-master:50051 \
  --metadata_server=http://mooncake-master:8080/metadata \
  --enable_http_server=true --http_port=9401
```

示例内存缓存段和传输缓冲各 4 GiB，两者分别占用内存；存储中转缓冲默认另占 1280 MiB，还需计入 SDK 和进程开销。

## 4. 部署 SGLang 0.5.20

见 [Mooncake master托管KVCS index 接入 KVCacheStore](https://github.com/aliyun/kvcachestore-sdk/wiki/SGLang-v0.5.20-KVCacheStore-with-Mooncake)。该方案使用 Index `26094220` 离线镜像和 SGLang 内置的 Mooncake HiCache 后端。

## 5. 部署 vLLM 0.34.0

见 [vLLM v0.34.0：外置 Mooncake connector](https://github.com/aliyun/kvcachestore-sdk/wiki/vLLM-v0.34.0-External-Mooncake-Connector)。保留社区镜像，安装 connector 0.2.0 wheel，无需重建 vLLM 镜像。

## 6. 版本记录

| 版本 | 主要变化 | 服务镜像 | vLLM connector |
| --- | --- | --- | --- |
| 当前版（Prefix） | 保留索引/读写优化，新增前缀压缩、重新登记与安全关闭 | 表中 `a31312c689d6` 开发版镜像 | 0.2.0，配套附件见当前 Release |
| Index · `26094220` | 轻量索引、后台核对隔离与批量读写优化；SDK 0.4.7 | [旧离线镜像包](https://kvcachestore.oss-cn-hangzhou.aliyuncs.com/mooncake_kvcs/mooncake-kvcs-probe-d5e92aa6-26094220-test-amd64-20261211.docker.tar.zst) | [0.1.0 配套包](https://kvcachestore.oss-cn-hangzhou.aliyuncs.com/mooncake_kvcs/mooncake-vllm-dummy-0.1.0-configurable-launch1-linux-x86_64-cp312-20261211-28d48d368f79.tar.gz) |

正文部署说明面向当前版。旧 Index 制品仅作历史记录，不将旧服务与当前 connector 混用。
