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

Founder of **ZhenXiang (Wuxi) Technology Co., Ltd.**（帧象（无锡）科技有限公司）, building **[ZX-Codec](https://github.com/7owel/ZX-Codec)** — an offline, bit-exact lossless codec family for multi-channel float HDR, 16-bit straight-alpha video, 16-bit layered imaging, camera RAW, and single-file 3D industrial CT volumes (`.z3`).

### Flagship Project · [ZX-Codec](https://github.com/7owel/ZX-Codec)

- **Apache-2.0 Open Pure Decoder (`libzxdec`)** — Multi-core C++20 decoder for all 6 formats with C11 ABI 1, CMake `install()` / `pkg-config`, zero static symbol leaks, full 6-format bit-level specs (`verify_specs.py`), and 287.05M public ASan+UBSan+LSan libFuzzer runs with 0 crashes (alongside 24.08B C99 reference runs)
- **Free Read & Write for Individuals and Academia** — Windows desktop viewer, player, thumbnails, 5 native host plug-ins (Photoshop, DaVinci Resolve, Blender, Cinema 4D, QuickLook), and prebuilt Windows / Linux Python wheels (`pip install zx-codec`)
- **Symmetric C++ Benchmarks & Zero-Build Repro** — Same-process C++20 verification against OpenEXR and native FFmpeg `libavcodec` FFV1 (`repro_fair_cpp/`), plus standalone zero-compile `zxdec-bench` verification bundles on Releases
- **Perpetual Free Offline Exporter** — Standalone Windows and Linux tool recovering all 6 ZX formats back to PNG, TIFF, OpenEXR, DNG, MOV, or slice stacks with SHA-256 manifests and zero lock-in
- **Ecosystem & Roadmap** — Upstream OpenImageIO and FFmpeg integration patches, single-file industrial CT & AI data-loading tooling, and native ARM64 / macOS support

[Repository](https://github.com/7owel/ZX-Codec) · [简体中文文档](https://github.com/7owel/ZX-Codec/blob/main/README.zh-CN.md) · [Releases](https://github.com/7owel/ZX-Codec/releases/latest) · [PyPI](https://pypi.org/project/zx-codec/) · [Format Specs](https://github.com/7owel/ZX-Codec/tree/main/docs/specs) · [Benchmarks](https://github.com/7owel/ZX-Codec/blob/main/docs/benchmarks.md) · [Commercial](https://github.com/7owel/ZX-Codec/blob/main/COMMERCIAL.md)

---

**帧象（无锡）科技有限公司**创始人，专注离线逐位无损编解码与底层数据管线研发，覆盖多通道浮点 HDR、16 位直通透明视频、16 位多层广色域影像、相机 RAW 与单文件工业三维 CT 体数据（`.z3`）。

- **Commercial & OEM Licensing / 商业授权与合作**：[business@zxcodec.com](mailto:business@zxcodec.com)
- **Technical Support / 技术支持**：[support@zxcodec.com](mailto:support@zxcodec.com)
