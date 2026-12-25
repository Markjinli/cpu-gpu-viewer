> 🌐 **GitHub Pages：** <https://markjinli.github.io/cpu-gpu-viewer/>

# CPU & GPU Viewer

> **Last updated: 2026-06-03** · Data from [CPU-L v2.9.3](https://play.google.com/store/apps/developer?id=iJR+Software) & [GPU-L v2.8.5](https://play.google.com/store/apps/developer?id=iJR+Software)

## Open the Viewer

### 🔗 [https://markjinli.github.io/cpu-gpu-viewer/](https://markjinli.github.io/cpu-gpu-viewer/)

> Or download `index.html` and double-click to open — no server needed, works offline.

---

## Features

| Feature | Description |
|---------|-------------|
| 📊 Dashboard | CPU & GPU stats overview (5,926 CPUs + 2,218 GPUs) |
| 🔴🔵 AMD/Intel CPU Browse | Sortable tables, filters (socket/cores/fab/year) |
| 🟢🔴🔵 NVIDIA/AMD/Intel GPU Browse | Sortable tables, filters (arch/memory/year) |
| 🔍 Search | Search by name, codename, SSPEC, part number |
| 📋 Detail Panel | Full specs for CPUs (11 sections) and GPUs (7 sections + GFLOPS) |
| ⚖️ Compare | Unlimited CPU+GPU side-by-side comparison |
| 📈 Benchmarks | CPU (Geekbench/Cinebench) + GPU (GFLOPS) rankings |
| 📅 Timeline | Group products by launch year |
| 🏛️ Generations | Core 1st~14th Gen, Ryzen 1000~9000, RTX 20/30/40/50 series |
| 🌐 Language | English / Chinese toggle (200+ translations) |

## Data Source

- CPU data: decrypted from `cpus` file of [CPU-L app](https://www.ijrsoftware.com/)
- GPU data: decrypted from `gpus` file of [GPU-L app](https://www.ijrsoftware.com/)
- Encryption: AES-256-CFB8, key = MD5(packageName).hex()

## Tech

- Single-file HTML (~17MB), vanilla JavaScript
- All data embedded as JSON in `<script>` tag
- No external dependencies, no build step needed
- Works offline after download
