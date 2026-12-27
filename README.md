# ASWF CY2027 / MoonRay Render Benchmark

This branch records a partial MoonRay 2026.51.0 run using the ASWF CY2027
environment and OpenUSD 26.08. It is not a complete CY2027 rerun of the
original benchmark.

![Yard 2024 / MoonRay compared with patched ASWF CY2027 / MoonRay](render_sheet.jpg)

## Run configuration

- Renderers: MoonRay 2026.51.0
- OpenUSD: 26.08
- Container: `ghcr.io/nicolaspopravka/usd-render-benchmark@sha256:9d098dd8cc331ca2b43d55d29f65220dcbe14d19265788e5c1fa9e8f8e2b5e15`
- GPU: NVIDIA RTX 2000 Ada Generation, 16 GB
- Driver: NVIDIA 595.112.13
- OS: Rocky Linux 9.8

Stock `usdrecord` creates a GL context via Qt/PySide, which requires a display
server. [`tools/usdrecord_egl.py`](tools/usdrecord_egl.py) replaces this with
direct EGL initialization via ctypes, enabling headless GPU-accelerated
rendering. The Rez OpenUSD package (`packages/openusd/26.08/package.py`) redirects
the `usdrecord` command to this wrapper via `alias("usdrecord", ...)`.

## Results

The results are in [`render_summary.md`](render_summary.md).

Moana Island is intentionally skipped by `render_script.sh` because this
configuration previously terminated with exit status 137.

Rendered images are under [`renderers/Moonray/`](renderers/Moonray/). Complete
logs are under [`logs/`](logs/).
