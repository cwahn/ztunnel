# Downstream ztunnel for ARM64 page sizes up to 64 KiB

[Istio ztunnel #2231](https://github.com/istio/ztunnel/issues/2231) tracks the
startup failure on ARM64 kernels with 16 KiB pages, including Fedora Asahi.
This fork changes no upstream source. Its manual release workflow replaces
only the ARM64 executable in the official image, building with
`JEMALLOC_SYS_WITH_LG_PAGE=16`, and copies the official AMD64 manifest and
blobs unchanged. This is a downstream package, not an official Istio image.

For an update, review the upstream release, source commit, and image digests
together and update `.github/workflows/release.yml`. Dispatch the workflow
from `master`. It publishes `ghcr.io/cwahn/ztunnel:<upstream-version>` and
refuses to replace an existing version with different bytes. Verify the
published index and run a separate native 16 KiB preflight before deploying
it on Asahi; a successful hosted ARM64 runner smoke test is not that preflight.
