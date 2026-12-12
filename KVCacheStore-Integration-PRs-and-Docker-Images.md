| 模块 | PR | Docker 镜像 | 新增功能 |
| --- | --- | --- | --- |
| Mooncake v0.3.14 | [Mooncake #6345](https://github.com/kvcache-ai/Mooncake/pull/6345) | `ghcr.nju.edu.cn/aliyun/kvcs/mooncake:pr6345-8d6d172c-kvcs0.6.0` | Standard SDK 接入共享盘池、租户隔离与版本化存储键、Low Level 挂载点索引（默认 0）、OpLog 切主恢复与水位回收 |
| ~~Mooncake main~~ | [~~Mooncake #6250~~](https://github.com/kvcache-ai/Mooncake/pull/6250) | ~~`ghcr.nju.edu.cn/aliyun/kvcs/mooncake:pr6250-a06ce67-kvcs0.6.0`~~ | ~~Standard SDK 接入共享盘池、按最近访问时间做 DFS 水位回收、读写与删除统一使用租户键~~ |
| vLLM DummyClient（G49 测试镜像，基于 v0.33.0） | vLLM #73810 | 内网测试 tag `v0.33.0-dummy-client-upstream-a3584932be86` | `dummy-client` 模式、经本机 `mooncake_client` 访问 DFS 副本、按缓冲区容量拆分批量读取 |
