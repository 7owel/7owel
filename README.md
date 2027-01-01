<p>
  <a href="https://github.com/7owel/ZX-Codec">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/7owel/ZX-Codec/main/assets/brand/zx-mark-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/7owel/ZX-Codec/main/assets/brand/zx-mark-light.svg">
      <img src="https://raw.githubusercontent.com/7owel/ZX-Codec/main/assets/brand/zx-mark-dark.svg" alt="ZX-Codec mark" width="44" height="44">
    </picture>
  </a>
</p>

# Zheng Xie (`7owel`)

Building **[ZX-Codec](https://github.com/7owel/ZX-Codec)** — an open-decoder lossless image, video, and 3D volume codec suite for high-bit-depth imaging, VFX, and scientific workflows.

### What I Build · [ZX-Codec](https://github.com/7owel/ZX-Codec)

- **Apache-2.0 Open Pure Decoder (`libzxdec`)** — Multi-core C++20 decoder for all 6 formats (`C11 ABI 1`), standard CMake `install()` and `pkg-config`, zero static symbol leaks, complete 6-format bit-level specs (`verify_specs.py`), and 287.05M public `ASan+UBSan+LSan` `libFuzzer` executions with 0 crashes (alongside 24.08B C99 reference runs)
- **Desktop Viewer, Host Plug-ins & Python Wheels** — Viewer, player, system thumbnails, native host plug-ins (Photoshop, DaVinci Resolve, Blender, Cinema 4D, QuickLook), and prebuilt Python wheels (`pip install zx-codec`)
- **Symmetric C++ Benchmarks & Zero-Build Repro** — Same-process C++20 verification against OpenEXR and native FFmpeg `libavcodec` FFV1 (`repro_fair_cpp/`), plus standalone single-binary `zxdec-bench` verification bundles on Releases
- **Perpetual Free Offline Exporter** — Standalone tool recovering all 6 formats back to PNG, TIFF, OpenEXR, DNG, MOV, or slice stacks with SHA-256 manifests and zero lock-in
- **Current Focus** — Upstream OpenImageIO and FFmpeg integration, industrial 3D CT (`.z3`) and I/O-bound AI data-loading tooling, next-generation codec research, and native ARM64 / macOS support

[Repository](https://github.com/7owel/ZX-Codec) · [简体中文文档](https://github.com/7owel/ZX-Codec/blob/main/README.zh-CN.md) · [Releases](https://github.com/7owel/ZX-Codec/releases/latest) · [PyPI](https://pypi.org/project/zx-codec/) · [Format Specs](https://github.com/7owel/ZX-Codec/tree/main/docs/specs) · [Benchmarks](https://github.com/7owel/ZX-Codec/blob/main/docs/benchmarks.md)

---

面向高色深影像、视频与三维体数据的开放纯读无损编解码器及工具集 **[ZX-Codec](https://github.com/7owel/ZX-Codec)**。

- Contact / 交流与反馈：[support@zxcodec.com](mailto:support@zxcodec.com)
