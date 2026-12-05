# Decoupling Stream-Scoped Prefetching from Request-Scoped Drop-Behind Eviction in Multi-Order Page Caches

This repository contains the Linux 7.0 kernel patches, user-space invariant verifiers, benchmark harnesses, randomized trial schedules, raw run-level datasets, and figure generation scripts accompanying the manuscript:

> **Decoupling Stream-Scoped Prefetching from Request-Scoped Drop-Behind Eviction in Multi-Order Page Caches**  
> Hanghang Chen, Xiaobo Hai (North China University of Technology, Beijing 100144, China)

## Download the Complete Artifact

**[Download GitHub_Artifact_Release.zip](https://github.com/chhvfhhgfc/bounded-ra-artifact/raw/refs/heads/main/GitHub_Artifact_Release.zip)**

The complete artifact is distributed as a ZIP archive containing 74 files (kernel patches, experiment code, raw datasets, and analysis scripts). Download and extract it before following the commands below. The directory tree below describes the contents of the extracted archive.

## Archive Structure

```text
.
├── patches/
│   ├── bounded-ra-v3.patch        # Final Epoch-Guarded Adaptive Bounded Readahead (+215 / -9 lines, Linux 7.0)
│   ├── bounded-ra-v2.patch        # Intermediate ablation patch
│   └── bounded-static-v0.patch    # Static-clipping ablation baseline (+43 / -2 lines)
├── experiments/
│   ├── e7-37-mitigation/          # Initial mitigation & KVM harness
│   ├── e7-38-adaptive/            # Five-way KVM/NVMe ablation (4,050 trials), KASAN/lockdep debug suite,
│   │                              # qemu-img/rsync LD_PRELOAD shim, and ASan/UBSan invariant verifier
│   └── e7-39-final/               # 16-vCPU native-NVMe benchmark suite (2,340 trials), v3 invariant verifier,
│                                  # kernel build scripts, and 50%-warm application workflow runners
├── results/
│   ├── e7-37/                     # Baseline mitigation CSV/JSON results and randomized plan
│   ├── e7-38/                     # Five-way KVM/NVMe raw rows, summary.json, and debug_safety_summary.json
│   ├── e7-39/                     # Supplementary KVM sensitivity trials (600 trials) and v3 invariant report
│   └── e7-39-cloud/               # 16-vCPU native-NVMe dataset (2,340 trials: stock & bounded-ra v3),
│                                  # exact kernel configs, summary.json, and summary.md
└── figures_scripts/
    ├── build_figures.py           # Reproduces Figures 1--5 from raw results
    └── vector_canvas.py           # Dependency-free vector PDF/SVG/PNG rendering helper
```

## Quick Start

### 1. Apply the Final Kernel Patch (`bounded-ra`)
Against upstream Linux `v7.0`:
```bash
git apply patches/bounded-ra-v3.patch
```
The patch modifies 5 files (`include/linux/fs.h`, `include/linux/pagemap.h`, `fs/inode.c`, `mm/filemap.c`, `mm/readahead.c`) with `+215 / -9` lines.

### 2. Run the User-Space Invariant Verifier (`ASan`/`UBSan`)
```bash
gcc -O2 -g -fsanitize=address,undefined -pthread     experiments/e7-39-final/verify_v3_invariants.c -o verify_v3_invariants
./verify_v3_invariants
```
This sweeps 21,840 multi-order window combinations and 128,000 64-thread epoch-revocation races, and verifies non-power-of-two alignment capping and `io_uring` `IOCB_NOWAIT` `-EAGAIN` epoch preservation.

### 3. Inspect or Re-Analyze the Raw Experimental Datasets
- **Five-way KVM/NVMe ablation (4,050 trials) & 36-guest KASAN/lockdep verification**:
  - `results/e7-38/results/summary.json`
  - `results/e7-38/results/debug_safety_summary.json`
- **16-vCPU native-NVMe server campaign (2,340 trials across 78 conditions, n = 15 runs/kernel)**:
  - `results/e7-39-cloud/summary.md` and `results/e7-39-cloud/summary.json`
  - `results/e7-39-cloud/stock/trials.json` and `results/e7-39-cloud/v3/trials.json`
  - Exact kernel `.config` files: `results/e7-39-cloud/config-7.0.0-e739-{stock,v3}`

## License
Kernel patches are released under **GPL-2.0**; benchmark harnesses, scripts, and datasets are released under the **MIT License** (see `LICENSE`).
