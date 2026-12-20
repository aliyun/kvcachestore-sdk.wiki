# KVCacheStore End-to-End Integration

Choose your upstream release to find the matching images, setup steps, and validation results. For setup and validation notes by solution, see the [integration overview](https://github.com/aliyun/kvcachestore-sdk/wiki/KVCacheStore-End%E2%80%90to%E2%80%90End-Integration).

<table>
  <thead>
    <tr>
      <th scope="col">Inference Engine</th>
      <th scope="col">Upstream Release</th>
      <th scope="col">Integration Option</th>
      <th scope="col">GPU Support</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th scope="rowgroup">SGLang</th>
      <th scope="row">v0.5.20</th>
      <td><a href="https://github.com/aliyun/kvcachestore-sdk/wiki/Mooncake-KVCS-SGLang-and-vLLM#4-部署-sglang-0520">Upstream image with an external HiCache backend</a></td>
      <td>&#9744; NVIDIA · &#9744; PPU</td>
    </tr>
  </tbody>
  <tbody>
    <tr>
      <th scope="rowgroup" rowspan="3">vLLM</th>
      <th rowspan="2">v0.34.0</th>
      <td><a href="https://github.com/aliyun/kvcachestore-sdk/wiki/KVCacheStore-Integration-PRs-and-Docker-Images#v0340">Patched image</a></td>
      <td>&#9744; NVIDIA · &#9744; PPU</td>
    </tr>
    <tr>
      <td><a href="https://github.com/aliyun/kvcachestore-sdk/wiki/Mooncake-KVCS-SGLang-and-vLLM#5-部署-vllm-0340">Upstream image with an external connector</a> (development preview)</td>
      <td>&#9744; NVIDIA · &#9744; PPU</td>
    </tr>
    <tr>
      <th scope="row">v0.33.0</th>
      <td><a href="https://github.com/aliyun/kvcachestore-sdk/wiki/KVCacheStore-Integration-PRs-and-Docker-Images#v0330">Patched image</a></td>
      <td>&#9744; NVIDIA · &#9744; PPU</td>
    </tr>
  </tbody>
</table>
