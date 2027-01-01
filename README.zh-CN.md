# Workerd ARM64 VA39 构建

[English](README.md)

适用于 39 位虚拟地址空间（VA39）设备的非官方 Workerd 构建，使用系统内存分配器。构建脚本和文档由 AI 生成并经核对。

- 上游版本：[v1.20261110.1](https://github.com/cloudflare/workerd/releases/tag/v1.20261110.1)，[提交 `7303a1a`](https://github.com/cloudflare/workerd/commit/7303a1a93f226f1b784749e1be113b00f9033603)。
- 目标平台：Linux aarch64（glibc），禁用 TCMalloc。
- 构建工具：Bazel 9.3.1。
- 构建状态：[GitHub Actions](../../actions)；VA39 兼容性仍需在目标设备上实测。

## 构建

手动运行 GitHub Actions 工作流，在标准 ARM64 Runner 上编译固定版本的官方源码：

```sh
bazel build --config=release_linux --strip=always \
  --@workerd//src/workerd/server:use_tcmalloc=False \
  --jobs=4 //src/workerd/server:workerd
```

## 使用

构建成功后，下载并解压 Actions 产物，校验压缩包及可执行文件：

```sh
sha256sum -c SHA256SUMS
mkdir workerd-local
tar -xzf workerd-v1.20261110.1-linux-arm64-system-malloc.tar.gz -C workerd-local
cd workerd-local
sha256sum -c SHA256SUMS
./workerd --version
export MINIFLARE_WORKERD_PATH="$PWD/workerd"
```

工作流包含 Runner 上的实际 HTTP 冒烟测试，不等同于 VA39 设备兼容性测试。
