# ASWF CY2026 / MoonRay Render Benchmark

This branch records a partial MoonRay 2026.51.0 run using the ASWF CY2026
environment and OpenUSD 26.03. It is not a complete CY2026 rerun of the
original benchmark.

![Yard 2024 / MoonRay compared with patched ASWF CY2026 / MoonRay](render_sheet.jpg)

## Run configuration

- Renderers: MoonRay 2026.51.0
- OpenUSD: 26.03
- Container: `ghcr.io/nicolaspopravka/usd-render-benchmark@sha256:0610c20c17a000929e12715d9a0ac61c2e946394816875e8e0d50c562dc6d327`
- GPU: NVIDIA RTX PRO 4000 Blackwell, 24 GB
- Driver: NVIDIA 595.112.07
- OS: Rocky Linux 8.10

Stock `usdrecord` creates a GL context via Qt/PySide, which requires a display
server. [`tools/usdrecord_egl.py`](tools/usdrecord_egl.py) replaces this with
direct EGL initialization via ctypes, enabling headless GPU-accelerated
rendering. The Rez OpenUSD package (`packages/openusd/26.03/package.py`) redirects
the `usdrecord` command to this wrapper via `alias("usdrecord", ...)`.

## Results

The results are in [`render_summary.md`](render_summary.md).

Moana Island is intentionally skipped by `render_script.sh` because this
configuration previously terminated with exit status 137.

Rendered images are under [`renderers/Moonray/`](renderers/Moonray/). Complete
logs are under [`logs/`](logs/).
