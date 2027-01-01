# Workerd ARM64 VA39 build

Unofficial Workerd build using the system allocator for 39-bit virtual address space (VA39) devices.

- Upstream: [v1.20261110.1](https://github.com/cloudflare/workerd/releases/tag/v1.20261110.1) ([commit `7303a1a`](https://github.com/cloudflare/workerd/commit/7303a1a93f226f1b784749e1be113b00f9033603)).
- Target: Linux aarch64 (glibc), without TCMalloc.
- Toolchain: Bazel 9.3.1.
- Build status: [GitHub Actions](../../actions). VA39 compatibility still requires on-device verification.

## Build

Run the manually triggered workflow on the standard ARM64 runner. It builds the pinned official source with:

```sh
bazel build --config=release_linux --strip=always \
  --@workerd//src/workerd/server:use_tcmalloc=False \
  --jobs=4 //src/workerd/server:workerd
```

## Use

After a successful run, download and unzip the Actions artifact, then verify both the archive and executable:

```sh
sha256sum -c SHA256SUMS
mkdir workerd-local
tar -xzf workerd-v1.20261110.1-linux-arm64-system-malloc.tar.gz -C workerd-local
cd workerd-local
sha256sum -c SHA256SUMS
./workerd --version
export MINIFLARE_WORKERD_PATH="$PWD/workerd"
```

The build includes an HTTP isolate smoke test on the runner. That is not a substitute for verification on a VA39 device.
