# Conceptual Evolution: Superseding `pip` with `uv` for a Maximized Global Python Environment

## 1. Executive Summary & Core Design Premise

**The Unchanged Goal:** Maintain **one shared, user-global "maximized" Python environment** (containing hundreds of packages across Data Science, PyTorch/CUDA, Computer Vision, LLM frameworks, Google Cloud, Jupyter, and industrial hardware I/O) usable across all local projects without per-repository `.venv` sprawl, and reproducible across `Windows-x86_64`, `Linux-x86_64`, `Linux-aarch64`, and `macOS`.

**Why the `pip` Architecture Needed Custom Machinery:**
`py_env_max` was engineered around fundamental limitations of `pip`:
1. **Myopic, Stateful Mutation:** Running `pip install <pkg>` resolves primarily around the requested target without holding the full 400+ package environment invariant, frequently breaking sibling packages (`pip check` failures) or entering catastrophic backtracking (`llama-index`).
2. **Lack of Atomic Dry-Run Graph Solving:** Because `pip` could not solve and lock the entire target graph up front across platforms, `py_env_max` had to build its own DAG introspector (`pipdeptree` -> `<env>.json`), topological leveler (`Level 1..N`), multi-threaded PyPI scraper (`pypi_cmd.py`), PEP 440 constraint compactor (`constraints.py`), `--dry-run` stack unroller (`PackageStack`), and stdout-parsing rollback installer (`pip_install_roll_back_single`).
3. **No Separation of Intent vs. Transitive State:** Because `pip` flattens everything into `site-packages`, `py_env_max` needed `top_level_exceptions.json` to distinguish desired packages from transitive dependencies and still struggled with *secondary orphans* (e.g., `tensorflow-estimator` surviving after `tensorflow` removal).

**The `uv` Paradigm Shift:**
Astral's `uv` replaces imperative, bottom-up, package-by-package trial-and-rollback with **declarative, whole-graph PubGrub resolution in memory** followed by **parallel, hardlinked, atomic synchronization**. With `uv` as the workhorse, ~90% of `py_env_max`'s custom resolution, PyPI scraping, level-script generation, and rollback code becomes unnecessary.

---

## 2. Paradigm Comparison: Legacy `pip` DAG vs. `uv` Whole-Graph Engine

```mermaid
flowchart LR
    subgraph Legacy["Current py_env_max (Imperative pip Engine)"]
        direction TB
        L1["Live Env Introspection\n(pipdeptree -> env.json)"] --> L2["Topological Leveling\n(Level 1 Leaves -> Level N)"]
        L2 --> L3["Threaded PyPI JSON Scrape\n+ Local Constraint Filter"]
        L3 --> L4["Sequential pip install\n+ Parse stdout & Rollback"]
        L4 --> L5["Export Level .sh/.bat Scripts\nwith interleaved pip check"]
    end

    subgraph Modern["Proposed uv Architecture (Declarative Whole-Graph Engine)"]
        direction TB
        U1["Declarative Root Manifest\n(pyproject.toml + Groups)"] --> U2["Rust PubGrub Solver\n(Universal Cross-OS Graph)"]
        U2 --> U3["Single Lockfile (uv.lock)\n(CUDA + Local Wheels + Markers)"]
        U3 --> U4["Atomic Parallel uv sync\n(CoW/Hardlink Global Cache)"]
    end

    Legacy ==>|"Supersedes"| Modern
```

### Capability-by-Capability Mapping

| `py_env_max` Goal / Pain Point | Current `pip`-Based Mechanism | `uv`-Based Replacement | Architectural Gain |
| :--- | :--- | :--- | :--- |
| **Single Shared Global Env** | Activated Conda env (`py_env_YYYYMM`) mutated in place | `UV_PROJECT_ENVIRONMENT` pointing to global path (e.g., `~/.envs/py_env_max` or `~/.envs/py_env_YYYYMM`) | Zero per-project `.venv` sprawl; IDEs and shells point to one canonical interpreter |
| **Zero-Dependency Bootstrap** | Python + Conda + `pip._vendor` + vendored `pipdeptree` | Single standalone `uv` static binary (manages Python `3.13+` itself via `uv python install`) | No chicken-and-egg Python, `pip`, or `_vendor` patching needed |
| **Safe Full Upgrade (`-ua`)** | Level 1 -> *N* loop, `Constraints` pre-filter, `pip install`, rollback on failure | `uv lock --upgrade && uv sync` (or `uv lock --upgrade-package <pkg>`) | Solves *new* transitive dependencies before touching disk; zero partial broken states |
| **Complex Package Install (`-ip` / `-ip2`)** | `pip install --dry-run` -> `PackageStack` bottom-up one-by-one install | `uv add <pkg1> <pkg2>` (solves entire 400-pkg graph in ~1–3s) | Eliminates infinite loops and `llama-index` stack fragmentation |
| **Yanked & Pre-Release Filtering** | Custom `pypi_cmd.py` yanked pruning + `ReleaseFilter` enum | Native PEP 592 yanked exclusion + `prerelease = "if-necessary-or-explicit"` | Always respects PyPI yanks; falls back to `rc`/`b` only when mathematically required |
| **Top-Level & Secondary Orphans (`-tl`)** | `top_level_exceptions.json` + manual `required_by` walk | Root intent lives in `pyproject.toml`; `uv remove <pkg>` + `uv sync` | Automatically prunes both primary and *secondary* transitive orphans |
| **Cross-OS Export (`architecture/*`)** | Per-OS `.sh`/`.bat` scripts (`_01`..`_14`) with `pip >=` and `pip check` | Single universal `uv.lock` with `tool.uv.environments` & PEP 508 OS markers | Exact cross-OS determinism (`win32`, `linux x86_64`, `linux aarch64`, `darwin`) in one file |
| **PyTorch + CUDA Pinning (`+cu1*`)** | Hardcoded skip (`if startswith('torch') and '+cu1' in ver: continue`) | Explicit `[[tool.uv.index]]` + `[tool.uv.sources]` with OS/arch markers | Safely upgrades `torch`/`torchvision`/`torchaudio` *within* the target CUDA wheelhouse |
| **Local Vendor Wheels (`arena-api`)** | Fails PyPI lookup unless `-f` (`--force`) is passed | `[tool.uv.sources]` local path or `find-links = ["./wheels"]` | First-class offline/vendor SDK wheel resolution alongside PyPI |
| **Corporate SSL Inspection** | `verify=False` and `--trusted-host` (MITM risk) | `native-tls = true` / `--system-certs` (uses OS certificate store) | Full TLS verification using corporate root CAs already in Windows/Linux trust stores |
| **DAG Inspection (`--stat`, `-ei`)** | `<env>.json` + `stat_cmd.py` | `uv tree`, `uv tree --invert <pkg>`, `uv pip list --outdated` | Instant dependency & reverse-dependency queries without maintaining a 4.5 MB JSON DB |

---

## 3. Three Conceptual Proposals

All three proposals preserve the core philosophy of **one shared user-global maximized Python environment** powered by `uv`, differing in how system C libraries (formerly Conda) and conflict edge cases are orchestrated.

---

### Proposal A: Pure Declarative "Global Hub" (`pyproject.toml` + Universal `uv.lock`) — *Recommended Baseline*

**Concept:**
Treat this repository (`py_env_max`) not as an imperative installer script, but as the **central declarative definition ("Hub") of the user's global Python environment**. `top_level_exceptions.json` graduates directly into `[project.dependencies]` and modular `[dependency-groups]` inside `pyproject.toml`.

A single global environment directory (e.g., `~/py_env_max` or monthly `~/.envs/py_env_202612` exposed on user `PATH` / `UV_PROJECT_ENVIRONMENT`) is materialized from `uv.lock`. All projects on the machine simply use this global Python interpreter.

#### Key Mechanics
1. **Global Target Binding:**
   Set `UV_PROJECT_ENVIRONMENT` (e.g., `C:\PythonEnvs\py_env_max` on Windows or `~/.local/share/py_env_max` on Linux/macOS). Running `uv sync` inside the `py_env_max` repo updates that single shared global environment atomically.
2. **Modular Profiles Instead of Separate Repos (`architecture/` replacement):**
   Notice that `architecture/` currently tracks variants like `py_env_mini`, `py_env_jupyter`, `py_env_bvm`, `py_env_nia`, `py_env_wca`, and `py_env_gpu`. In `uv`, these become composable **`[dependency-groups]`** sharing **one unified solver constraint space**! Every group is guaranteed by `uv lock` to be mutually compatible with every other group:
   - Base `dependencies`: Core data science (`numpy`, `pandas`, `scipy`, `polars`, `pyarrow`, `ruff`, `pytest`).
   - Groups: `vision`, `llm`, `gcloud`, `jupyter`, `industrial-io`, `ml-torch`.
   - Full maximized workstation: `uv sync --all-groups`.
   - Edge / industrial target (`Linux-aarch64` / `bvm` / `wca`): `uv sync --group vision --group industrial-io`.
3. **Clean Resolution of Existing Ecosystem Friction:**
   - **CUDA vs. CPU/macOS Routing:** Handled declaratively via `[[tool.uv.index]]` (`explicit = true`) and `[tool.uv.sources]` markers.
   - **Fixing Broken Upstream Upper Bounds & Duplicate Namespace Packages:**
     In the current `top_level_exceptions.json`, `opencv-python`, `opencv-contrib-python`, and `opencv-python-headless` are all installed at once—silently overwriting the same `cv2/` folder depending on install order because different libraries (`albumentations` vs. `imutils` vs. custom scripts) depend on different OpenCV package names. `tool.uv.override-dependencies` solves this cleanly by redirecting or standardizing conflicting sub-constraints across the entire maximized graph.
4. **Zero-Cost Monthly Snapshots (`py_env_YYYYMM`) & Instant Rollback:**
   Because `uv` stores unpacked wheels in a single global cache and populates environments via **hardlinks (Windows/Linux) or Copy-on-Write reflinks (macOS APFS / Linux Btrfs/XFS)**:
   - Creating `py_env_202701` alongside `py_env_202612` with 450 packages takes **< 5 seconds** and consumes **near-zero extra disk space** for unchanged wheels.
   - Rolling back a bad monthly upgrade is just switching the active symlink/interpreter path back to `py_env_202612` or running `git checkout uv.lock && uv sync`.

#### Illustrative `pyproject.toml` Blueprint (Conceptual)

```toml
[project]
name = "py-env-max-global"
version = "2026.12"
requires-python = "==3.13.*"
dependencies = [
    "numpy",
    "pandas",
    "polars",
    "pyarrow",
    "scipy",
    "scikit-learn",
    "matplotlib",
    "seaborn",
    "plotly",
    "ruff",
    "pytest",
]

[dependency-groups]
ml = ["torch", "torchvision", "torchaudio", "lightning", "xgboost", "pyod"]
vision = ["opencv-contrib-python", "pillow", "scikit-image", "albumentations", "pyzbar", "qrcode"]
llm = ["openai", "langchain", "langchain-openai", "llama-index", "llm"]
gcloud = ["google-cloud-aiplatform", "google-cloud-bigquery", "google-cloud-storage", "pandas-gbq"]
jupyter = ["jupyterlab", "ipykernel", "ipywidgets"]
industrial = [
    "pyserial",
    "yoctopuce",
    "pylucidio",
    "arena-api ; sys_platform == 'win32' or sys_platform == 'linux'",
]

[tool.uv]
# Restrict universal lock resolution to actual supported hardware targets
environments = [
    "sys_platform == 'win32' and platform_machine == 'AMD64'",
    "sys_platform == 'linux' and platform_machine == 'x86_64'",
    "sys_platform == 'linux' and platform_machine == 'aarch64'",
    "sys_platform == 'darwin'",
]
prerelease = "if-necessary-or-explicit"
native-tls = true
find-links = ["./vendor_wheels"]

# Prevent duplicate cv2 namespace collisions across 400+ packages:
# Force any transitive dependency asking for headless/plain opencv to accept contrib
override-dependencies = [
    "opencv-python-headless ; sys_platform == 'never'",
]

[[tool.uv.index]]
name = "pytorch-cu126"
url = "https://download.pytorch.org/whl/cu126"
explicit = true

[[tool.uv.index]]
name = "pytorch-cpu"
url = "https://download.pytorch.org/whl/cpu"
explicit = true

[tool.uv.sources]
torch = [
    { index = "pytorch-cu126", marker = "(sys_platform == 'linux' or sys_platform == 'win32') and platform_machine != 'aarch64'" },
    { index = "pytorch-cpu", marker = "sys_platform == 'darwin' or platform_machine == 'aarch64'" },
]
torchvision = [
    { index = "pytorch-cu126", marker = "(sys_platform == 'linux' or sys_platform == 'win32') and platform_machine != 'aarch64'" },
    { index = "pytorch-cpu", marker = "sys_platform == 'darwin' or platform_machine == 'aarch64'" },
]
torchaudio = [
    { index = "pytorch-cu126", marker = "(sys_platform == 'linux' or sys_platform == 'win32') and platform_machine != 'aarch64'" },
    { index = "pytorch-cpu", marker = "sys_platform == 'darwin' or platform_machine == 'aarch64'" },
]
```

---

### Proposal B: Two-Layer "System C + `uv` Python" Architecture (Addressing the Conda Boundary)

**Concept:**
`todo.txt` highlights a classic failure mode: *"investigate, what is preventing environment update, if conda installs are present"*. Mixing `conda install <python-pkg>` and `pip install <python-pkg>` corrupts `dist-info` metadata and creates dual-solver tug-of-war.

However, a maximized engineering environment occasionally needs **non-Python native binaries/DLLs** not bundled inside PyPI wheels (e.g., `zbar` shared library for `pyzbar`, Graphviz `dot` executable for `pydot`, `ffmpeg`, or Intel `mkl` / system CUDA tools).

Proposal B enforces a **strict layer boundary** with two implementation flavors:

1. **Option B1 — Conda-Free Native OS + `uv` (Simplest):**
   - `uv python install 3.13` provides the standalone Python toolchain (Astral `python-build-standalone`).
   - Modern PyPI binary wheels (`manylinux`, `win_amd64`, `macosx`) already bundle almost all C/C++/CUDA libraries (`torch`, `pyarrow`, `opencv`, `h5py`, `llvmlite`, `av`).
   - Remaining 2–3 standalone OS tools (`graphviz`, `zbar`, `ffmpeg`) are installed once via OS package managers (`winget`/`scoop` on Windows, `apt` on Linux, `brew` on macOS — similar to existing `brew_setup.sh`), eliminating Conda/Miniconda completely.
2. **Option B2 — Strict Conda Non-Python Base + `uv sync --active --inexact`:**
   - If Conda must remain on servers/aarch64 boards, Conda is restricted **exclusively** to `python=3.13` plus pure C/system packages (`graphviz`, `zbar`, `ffmpeg`), with **zero** Conda-installed Python libraries.
   - `uv` manages 100% of Python site-packages inside that Conda prefix via `UV_PROJECT_ENVIRONMENT=$CONDA_PREFIX uv sync --all-groups`.
   - *(Note: Tools like `pixi` take this a step further by embedding `uv`'s Rust crate directly alongside Conda-forge's `rattler` solver in one `pixi.lock`, though if `uv` CLI itself is the desired workhorse, Option B1 or B2 keeps pure `uv` workflows intact.)*

---

### Proposal C: Thin "`py_env_max` v2" Orchestrator Over `uv` (Greedy Maximizer & Conflict Bisector)

**Concept:**
While Proposal A replaces 95% of `py_env_max` with native `uv` commands, maintaining an **ultra-wide 400–600 package maximized environment** introduces three high-scale maintenance questions where a **lightweight (~200-line) Python CLI wrapper around `uv`** adds real value beyond raw `uv`:

```mermaid
flowchart TD
    A["Candidate Package Batch\n(e.g. packages.txt or monthly upgrade)"] --> B["uv lock --dry-run\n(Whole-Graph PubGrub Check)"]
    B -->|"Solved (~1s)"| C["uv sync\n(Atomic Global Update)"]
    B -->|"Unsatisfiable Conflict"| D["Automated Binary-Search Bisector\n(Isolates Exact Culprit Package)"]
    D --> E["Report PubGrub Derivation +\nSuggest override-dependencies or Defer"]
    C --> F["Hold-Back Bottleneck Audit\n(Compare uv.lock vs PyPI Latest)"]
```

#### What the Thin `uv` Orchestrator Does (Without Re-Implementing Solver Logic)
1. **Fault-Tolerant Bulk Ingestion (`-ip2 packages.txt` Successor):**
   - In pure `uv`, `uv add $(cat packages.txt)` is all-or-nothing: if 1 out of 50 requested packages has an irreconcilable dependency conflict (or lacks a Python 3.13 wheel), the entire command aborts.
   - A thin wrapper runs `uv lock` in memory; on conflict, it performs **binary search (bisection)** over the candidate list using `uv lock --dry-run` (which takes ~0.5s per probe thanks to `uv`'s warm metadata cache!). Within seconds, it commits the 49 compatible packages and outputs a crisp conflict report for the 1 incompatible package.
2. **"Who Is Holding My Environment Back?" Audit (Maximizer Intelligence):**
   - When `uv lock --upgrade` succeeds, PubGrub automatically holds shared dependencies back to satisfy the strictest upper bound in your 400-package graph (e.g., a forgotten legacy package pinning `protobuf<5` or `numpy<2.1` silently holds back 30 modern packages!).
   - Because PubGrub succeeds silently whenever *any* valid intersection exists, a `pem bottleneck` command runs `uv pip list --outdated --format json` + `uv tree --invert <outdated-pkg>` to rank **which top-level packages are imposing the tightest version ceilings** on the global environment—letting you decide whether to drop an obsolete top-level tool or add an `override-dependencies` rule.
3. **Cooldown Window Against Broken Day-0 Releases:**
   - Wraps `uv lock --upgrade --exclude-newer "3 days"` (or configurable `exclude-newer` in `pyproject.toml`) so a freshly published broken release on PyPI cannot destabilize the maximized environment before upstream yanks it.
4. **Automated Monthly Rotation (`py_env_YYYYMM`):**
   - Automates creating `~/.envs/py_env_YYYYMM` via `uv venv`, syncing the newly upgraded `uv.lock` via hardlinks, running a smoke-test suite (`import torch; assert torch.cuda.is_available()`, `uv pip check`), and atomically flipping a `~/.envs/py_env_current` junction/symlink only when all checks pass.

---

## 4. Trade-Off Matrix & Architectural Recommendation

| Criterion | Legacy `py_env_max` (`pip`) | Proposal A: Pure `uv` Global Hub | Proposal B: Minimal Conda/OS + `uv` | Proposal C: `uv` Hub + Thin Maximizer CLI |
| :--- | :--- | :--- | :--- | :--- |
| **Custom Code to Maintain** | ~2,500 LOC + vendored `pipdeptree` | **0 LOC** (pure `pyproject.toml` + `uv`) | **0 LOC** (+ tiny OS/Conda bootstrap) | **~200 LOC** (orchestrating `uv` CLI) |
| **Full Upgrade Speed (400 pkgs)** | 20–90+ minutes (sequential + retries) | **2–10 seconds** (solve + hardlink sync) | **2–10 seconds** | **5–15 seconds** (+ bottleneck report) |
| **Rollback Safety** | Reactive (`pip` stdout parse + reinstall) | **Preventive & Atomic** (pre-solved lock) | **Preventive & Atomic** | **Preventive + Symlink Env Swap** |
| **Secondary Orphan Cleanup** | Manual / Incomplete | **Automatic** (`uv sync` prunes all) | **Automatic** (for all PyPI pkgs) | **Automatic** |
| **Multi-OS Reproducibility** | Fragile layered `.sh`/`.bat` (`>=`) | **Exact** (`uv.lock` universal graph) | **Exact** for Python; OS script for C libs | **Exact** (`uv.lock` universal graph) |
| **Partial Progress on Bad Batch** | Partial (but prone to stack loops) | All-or-nothing per `uv add` | All-or-nothing per `uv add` | **Yes** (fast `uv lock` bisection) |
| **Visibility into Version Ceilings** | Printed during `Constraints` loop | Manual (`uv tree --invert`) | Manual (`uv tree --invert`) | **Automated Bottleneck Report** |

### Recommended Target Path

Adopt **Proposal A as the foundation**, paired with **Option B1 (Conda-free `uv python`)** wherever pure binary wheels suffice, and layer **Proposal C's thin diagnostics** only for bulk-import bisection and version-ceiling ("hold-back") reporting:

1. **Retire Imperative Graph & Rollback Machinery:** Sunset `<env>.json`, vendored `pipdeptree`, `pypi_cmd.py`, `constraints.py`, `release_filter.py`, `PackageStack`, `pip_install_roll_back_single`, and layered `.sh`/`.bat` script generation.
2. **Promote `top_level_exceptions.json` to `pyproject.toml`:** Convert the curated allowlist in `top_level_exceptions.json` into `[project.dependencies]` + logical `[dependency-groups]` (`ml`, `vision`, `llm`, `gcloud`, `jupyter`, `industrial`), resolving the duplicate `opencv-*` collision via `override-dependencies`.
3. **Establish One Universal Lockfile (`uv.lock`):** Configure explicit PyTorch CUDA/CPU indexes with platform markers, `./vendor_wheels` via `find-links`, `native-tls = true` for corporate proxies, and `environments` covering `Windows-x86_64`, `Linux-x86_64`, `Linux-aarch64`, and `macOS`.
4. **Bind Global Environment Path:** Point `UV_PROJECT_ENVIRONMENT` (or monthly hardlinked `~/.envs/py_env_YYYYMM` directories behind a stable `current` junction/symlink) so every project on the workstation shares one fast, conflict-free, maximized Python installation.
5. **(Optional) Thin `uv` Diagnostic Wrapper:** Keep `py_env_max` as a concise ~200-line helper strictly for **hold-back bottleneck auditing** (identifying which top-level package restricts shared core libraries like `numpy`/`protobuf`/`pydantic`), **bisecting bulk package additions**, and **atomic `py_env_YYYYMM` rotation**.
