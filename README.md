# SaturnEA

[![Official Website](https://img.shields.io/badge/Website-rexsprolab.com-111318?style=for-the-badge&logo=googlechrome&logoColor=white)](https://www.rexsprolab.com/)
[![GitHub Sponsors](https://img.shields.io/badge/Sponsor-GitHub-EA4AAA?style=for-the-badge&logo=githubsponsors&logoColor=white)](https://github.com/sponsors/Igloo-Garage)
[![YouTube Showcase](https://img.shields.io/badge/YouTube-3x_Gameplay_Test-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/watch?v=oRFOmc8h260)

**SaturnEA** is an Android-native (`arm64-v8a`), performance-engineered Sega Saturn emulator built upon a heavily customized [Ymir](https://github.com/ymir-emu/Ymir) core with a pure **Vulkan 1.1** backend.

The Sega Saturn's unconventional 8-chip architecture is notoriously difficult to emulate—and even harder to optimize at the hardware level on mobile. Designed from the ground up for modern ARM64 smartphones and dedicated retro gaming handhelds (such as Anbernic, Retroid, and AYN devices), SaturnEA focuses on overcoming mobile thermal throttling and TBDR GPU bottlenecks without sacrificing emulation accuracy.

---

## 🎬 Work-in-Progress Showcase (3x VDP Resolution Scaling)

[![SaturnEA — 3x VDP Resolution Scaling Gameplay Test](https://img.youtube.com/vi/oRFOmc8h260/maxresdefault.jpg)](https://www.youtube.com/watch?v=oRFOmc8h260)  
(https://www.youtube.com/watch?v=oRFOmc8h260)

> **Test Device:** Honor Magic 6 Pro (Snapdragon 8 Gen 3 / Adreno 750)  
> **Development Note:** SaturnEA is actively in development. Pushing **3x internal resolution** combined with CRT and upscaling filters still cannot hold a locked 60 FPS in all heavy scenes yet—profiling and pipeline optimization are ongoing to achieve smooth, accurate, full-speed Saturn emulation on Android.

---

## Core Mobile & Architectural Optimizations

- **Custom SH-2 → ARM64 JIT:** Compiles Saturn SH-2 CPU code directly to native ARM64 instructions with **Fastmem** for major speedups over interpretation.
- **2x / 3x Internal Resolution Scaling (VDP1/VDP2):** Renders Saturn 3D quads at up to **3x native resolution** using distortion-free mapping, texture caching, and fast pixel skipping for crisp 3D geometry.
- **Multi-Threaded + Android ADPF Tuning:** Dedicated threads across CPU, VDP1/VDP2, audio, and Vulkan with **big.LITTLE core pinning**, Android ADPF integration, and spin-wait idle-loop skipping to keep the dual CPUs, two VDPs, and sound processors in tight sync.
- **Pure Vulkan 1.1 Rendering Pipeline & Shaders:**
  - Frame-pipelined VDP1/VDP2 rendering engineered to minimize memory bandwidth and framebuffer overhead on **ARM Mali (G52/G57/G71)** and **Qualcomm Adreno** GPUs.
  - GPU spatial upscaling (**MMPX / Qualcomm GSR 1.0 / RCAS**) + low-overhead **Trinitron CRT** & 90s Cabinet shaders.
  - Seamless VDP1 mesh-translucency smoothing.
- **ARM64 NEON & Cache Efficiency:** SIMD-accelerated pixel and audio routines tailored for both flagship and mid-range/legacy SoCs (e.g., Unisoc T820, Helio G99, Kirin 960).
- **Modern Quality-of-Life Features:**
  - Ultra-fast **Zstandard (`.zst`)** compressed save states.
  - Native 6-button Sega Saturn controller layout mapping (zero-latency HID support for devices like the Anbernic RG ARC series).
  - Scoped Storage (SAF) support and direct front-end launcher integration (ES-DE, Daijisho, Beacon).

---

## Performance Benchmarks & Optimization Progress

To validate real-world mobile efficiency across hardware tiers, **SaturnEA** is benchmarked not only on modern flagships (Snapdragon 8 Gen 3) but also on legacy, bandwidth-constrained hardware (**Huawei P10 Plus — Kirin 960 / ARM Mali-G71**) running demanding hi-res interlaced titles like *Fighters Megamix* with **GSR 1.0 upscaling, Trinitron CRT shaders, and AAudio** enabled simultaneously.

### *Fighters Megamix* — Phase 1 Optimization Impact (+134% FPS on Kirin 960)

| Initial MVP Baseline | Phase 1 Tuned Build |
| :---: | :---: |
| ![Before Optimization](docs/images/bench_before.jpg) | ![After Optimization](docs/images/bench_after.jpg) |
| **17.9 FPS** (`52.52 ms` frame time)<br>VDP2 Interlaced `704×448p` \| CPU7 @ `2096 MHz` | **41.9 FPS** (`25.04 ms` frame time)<br>VDP2 Half-Height `704×224p` \| CPU7 @ `2217 MHz` |

**Key Engineering Gains Demonstrated:**
- **2.34× Throughput Increase:** Frame time cut in half (from `52.52 ms` down to `25.04 ms`) while keeping post-processing shaders (`GSR 1.0 + CRT`) active.
- **VDP2 Progressive Scanline Reduction:** Dynamically optimizing interlaced `704×448p` output to `704×224p` progressive scanlines dramatically reduces Mali TBDR tile-memory bandwidth overhead.
- **Big-Core CPU Affinity & Pipelining:** Pinning dual SH-2 threads to performance cores (`CPU7` sustained at `2217 MHz`) alongside spin-wait idle-loop skipping eliminates synchronization stalls.

---

## Current Status & Roadmap

- [x] **MVP Milestone:** Core boot, dual SH-2 execution, and basic Vulkan 1.1 output verified on mobile hardware.
- [x] **Phase 1:** Mali TBDR bandwidth tuning, big.LITTLE core affinity + Android ADPF scheduling, and CD-DA audio ring-buffer stabilization.
- [x] **Phase 2:** Custom SH-2 → ARM64 JIT with Fastmem, 2x/3x VDP1/VDP2 internal resolution scaling, and pure Vulkan 1.1 shaders (MMPX / GSR 1.0 / RCAS + Trinitron CRT).
- [ ] **Phase 3 (In Progress):** Heavy-scene 3x pipeline profiling & optimization (targeting locked 60 FPS across demanding scenes), Public Beta release, and HD texture replacement pipeline.

---

## Release Model & Early Access Policy

SaturnEA follows a dual-track release cadence:

1. **Early Access Builds (Patreon):** New experimental rendering features, device-specific SoC profiles, UI refinements, and bleeding-edge optimizations are first released to Patreon supporters for real-world hardware testing.
2. **Community Releases (Public GitHub):** Once Early Access features are stabilized and verified across target devices, the changes are merged into this public repository alongside free community APK releases (typically 4–8 weeks after initial EA testing).

*Note on GPLv3 Compliance: In strict accordance with the GNU General Public License v3.0, complete corresponding source code archives are provided directly to all Early Access recipients alongside every binary distribution.*

---

## Legal & Disclaimer

- **No BIOS or Games Included:** SaturnEA does not include any Sega Saturn BIOS files or copyrighted game ROMs. Users must dump their own legally owned console BIOS and game discs.
- Sega and Sega Saturn are registered trademarks of SEGA Corporation. This project is an independent preservation and engineering effort by **REXABYTE SOFTWARE INC.** and is not affiliated with or endorsed by SEGA.

---

## Upstream Credits & License

- **Upstream Core:** Powered by [Ymir](https://github.com/ymir-emu/Ymir), created by [StrikerX3](https://github.com/StrikerX3). Huge thanks to the upstream team for building a clean, modern, and accurate C++20 Sega Saturn architecture.
- **License:** Licensed under the **GNU General Public License v3.0 (GPLv3)**. See the `LICENSE` file for full details.
