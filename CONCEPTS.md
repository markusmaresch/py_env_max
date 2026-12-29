# Conceptual Evolution: Replacing `pip` DAG Leveling with `uv`

## 1. Executive Verdict: Abandon the Legacy `pip` Concept Entirely

**Should the old `pip` resolver concept (`py_env_max` Python engine) be abandoned?**
**Yes — 100%.** Topological DAG leveling (`Level 1..N`), `--dry-run` stack unrolling
(`PackageStack`), threaded PyPI scraping (`pypi_cmd.py`), custom PEP 440 bound compaction
(`constraints.py`), `<env>.json` state tracking, stdout-parsed rollbacks, and layered `.sh`/`.bat`
scripts existed *solely* to compensate for `pip` lacking a fast, whole-graph lockfile solver and
atomic sync. Astral's `uv` solves all of these natively in Rust in 1–3 seconds.

**Should the "Single Shared Global Environment" goal also be abandoned?**
**Keep the ergonomic goal, modernize the mechanism.**
Pre-`uv`, per-project `.venv` folders were avoided for three valid reasons:
1. **Disk bloat:** Duplicating PyTorch + CUDA + OpenCV + SciPy cost 8–15 GB per `.venv`.
2. **Slow setup:** Solving and installing 400+ packages took 15–45 minutes per environment.
3. **Maintenance drift:** Syncing and configuring interpreters across dozens of repos was painful.

`uv`'s **global content-addressed cache (`~/.cache/uv`) with filesystem hardlinks / Copy-on-Write**
eliminates #1 and #2 automatically (`~0 MB` marginal disk space, `~1s` env creation). However, #3
remains real: maintaining separate `pyproject.toml` + `uv.lock` files and IDE interpreter bindings
across dozens of small research, notebook, and engineering folders is still unnecessary friction.

### The Best Solution (Winner)
**Abandon all custom Python code (`~2,500 LOC`) and Conda.** Adopt a **Zero-Code Declarative `uv`
Global Hub** (**Proposal A + Option B1**), enhanced with **`uv tool` CLI isolation** and
**`tool.uv.conflicts` fork escape hatches**, while **dropping Proposal C** (custom wrapper code):

1. **Zero Custom Code:** Reduce this repo to `pyproject.toml` + `uv.lock` + `README.md` (plus an
   optional `./vendor_wheels/` folder for offline industrial wheels like `arena-api`).
2. **Bootstrap Python Without Conda:** Use `uv python install 3.13` so Conda vs. `pip` metadata
   corruption disappears completely.
3. **Extract Standalone CLIs to `uv tool`:** Install `ruff`, `flake8`, `llm`, and `sphinx` via
   `uv tool install <pkg>` so CLI dependencies never constrain scientific/ML libraries.
4. **One Central Shared Interpreter (`UV_PROJECT_ENVIRONMENT`):** Materialize `uv sync --all-groups`
   into one central directory (e.g., `~/.envs/py_env_max` or `C:\PythonEnvs\py_env_max`). Projects
   contain **zero `.venv` clutter** and share one pre-configured IDE/notebook interpreter.
5. **Domain `[dependency-groups]` + Instant Escape Hatches:** Deploy lean subsets on edge targets
   (`uv sync --group vision --group industrial`), use `tool.uv.conflicts` if two groups ever hit an
   irreconcilable upstream clash, and use `uv run --with <pkg>` for one-off conflicting scripts.

---

## 2. Paradigm Shift: Legacy `pip` DAG vs. `uv` PubGrub Engine

```mermaid
flowchart LR
    subgraph Legacy["Abandon: Legacy pip Engine (~2,500 LOC)"]
        direction TB
        L1["pipdeptree -> env.json"] --> L2["Topological Levels 1..N"]
        L2 --> L3["PyPI Scrape + Constraints"]
        L3 --> L4["Sequential pip + Rollback"]
        L4 --> L5["Layered .sh/.bat Scripts"]
    end

    subgraph Modern["Adopt: Zero-Code uv Hub (0 LOC)"]
        direction TB
        U1["pyproject.toml + Groups"] --> U2["Rust PubGrub Solver"]
        U2 --> U3["Universal uv.lock"]
        U3 --> U4["Atomic Hardlinked uv sync"]
    end

    Legacy ==>|"100% Superseded"| Modern
```

### How Native `uv` Replaces Every Legacy Component

| Legacy Mechanism | Native `uv` Replacement |
| :--- | :--- |
| Activated Conda global env | `UV_PROJECT_ENVIRONMENT=~/.envs/py_env_max` + `uv python` |
| `pip._vendor` + `pipdeptree` | Standalone static `uv` binary + `uv tree` / `uv tree --invert` |
| Level 1..N `upd_all` + rollback | `uv lock --upgrade && uv sync --all-groups` (pre-solved) |
| `-ip` / `-ip2` `PackageStack` | `uv add <pkgs>` (solves entire 400+ pkg graph in ~1–3s) |
| `pypi_cmd` yank + `ReleaseFilter` | Native PEP 592 yank exclusion + `prerelease` strategy |
| `top_level_exceptions.json` | Root intent in `pyproject.toml`; `uv sync` prunes all orphans |
| `architecture/<OS>/*.sh\|.bat` | Single universal `uv.lock` with `tool.uv.environments` markers |
| Hardcoded `torch+cu1*` skip | Explicit `[[tool.uv.index]]` + `[tool.uv.sources]` OS markers |
| Non-PyPI wheels (`-f` hack) | `find-links = ["./vendor_wheels"]` or path sources |
| `verify=False` / `--trusted-host` | `native-tls = true` / `--system-certs` (OS trust store) |

---

## 3. Critical Evaluation of Proposals A, B, C & Full Abandonment

### Proposal A: Declarative `uv` Global Hub (`pyproject.toml` + `uv.lock`)
- **Concept:** Promote `top_level_exceptions.json` into `[project.dependencies]` and domain
  `[dependency-groups]` (`ml`, `vision`, `llm`, `gcloud`, `jupyter`, `industrial`). Sync into one
  central global path (`UV_PROJECT_ENVIRONMENT`).
- **Strengths:** Zero custom Python code to maintain; exact cross-OS reproducibility (`win32`,
  `linux x86_64`, `linux aarch64`, `darwin`) in one `uv.lock`; automatic secondary-orphan pruning;
  fixes silent `cv2/` namespace overwrites (`opencv-python` vs. `contrib` vs. `headless`) via
  `override-dependencies`.
- **Verdict:** **ADOPT as core architecture**, augmented with `uv tool install` for standalone CLIs
  so linters/doc tools do not artificially cap library versions.

### Proposal B: System C / Conda Boundary (`uv` + Native Libraries)
- **Option B1 (Conda-Free `uv python` + OS Tools):** `uv python install 3.13` provides Python;
  modern PyPI wheels (`manylinux`, `win_amd64`, `macosx`, PyTorch CUDA index) already bundle C/CUDA
  runtimes. Rare external binaries (`graphviz`, `zbar`, `ffmpeg`) install once via `winget`, `apt`,
  or `brew`.
- **Option B2 (Minimal Python-Free Conda Base + `uv`):** Keep Conda strictly for non-Python C libs
  when OS package managers are unavailable (e.g., locked-down servers).
- **Verdict:** **ADOPT Option B1 by default.** Completely drop Conda to eliminate the Conda-vs-`pip`
  metadata bug noted in `todo.txt`. Use Option B2 (or `pixi`, which embeds `uv`) only on restricted
  hosts lacking root OS package access.

### Proposal C: Thin `py_env_max` v2 Wrapper CLI (~200 LOC Around `uv`)
- **Concept:** Keep a small Python CLI around `uv` for binary-search conflict bisection on bulk
  imports, "version ceiling" bottleneck reports, release cooldowns, and `py_env_YYYYMM` rotation.
- **Critical Re-Evaluation — Why `uv` Does Not Need It:**
  - *Conflict bisection?* `uv`'s PubGrub solver uses Conflict-Driven Clause Learning (CDCL) and
    already prints the exact minimal root-cause conflict derivation in `< 1s`.
  - *Ceiling / hold-back audits?* `uv tree --outdated` natively highlights outdated packages inline
    within the dependency hierarchy, showing which parent requirement caps each transitive package.
  - *Broken day-0 release cooldown?* `uv` supports `exclude-newer = "7 days"` natively in
    `pyproject.toml`.
  - *Safe rollback / snapshots?* `git revert` on `uv.lock` + `uv sync` restores any prior state in
    seconds from the local hardlink cache.
- **Verdict:** **REJECT / ABANDON Proposal C.** Writing wrapper code around `uv` adds maintenance
  debt without adding solver capability.

### Option D: Pure Per-Project `.venv`s Everywhere (No Global Hub)
- **Concept:** Delete `py_env_max` completely and use standard per-repo `uv init` + `.venv`.
- **Critical Re-Evaluation:** Thanks to `~/.cache/uv` hardlinks, per-repo `.venv`s cost zero extra
  disk space and sync in ~1s—ideal for deployed production services. However, for daily R&D,
  notebooks, and 20+ internal repos sharing the same ML/vision stack, maintaining 20 separate
  lockfiles and IDE interpreters violates the project's core anti-sprawl requirement.
- **Verdict:** **Use selectively for production apps or conflicting one-offs**, while keeping the
  **Proposal A Global Hub** as the shared workstation and edge standard.

### Summary Decision Matrix

| Approach | Code | Sprawl | Verdict |
| :--- | :--- | :--- | :--- |
| Legacy `pip` DAG (`py_env_max`) | ~2,500 LOC | None | **Abandon** (obsolete solver workarounds) |
| **Proposal A + B1 + `uv tool`** | **0 LOC** | **None** | **BEST SOLUTION (Adopt)** |
| Proposal B2 (Conda C + `uv`) | 0 LOC | None | Fallback only on hosts without `apt`/`brew` |
| Proposal C (`uv` Python wrapper) | ~200 LOC | None | **Abandon** (native `uv` covers all cases) |
| Pure per-repo `.venv`s only | 0 LOC | High | Use only for isolated production deployments |

---

## 4. Reference Blueprint for the Best Solution

### 4.1 Directory & Environment Layout

```text
~/.cache/uv/                  # Single content-addressed wheel store on disk
~/.local/bin/                 # Standalone CLIs via `uv tool install ruff llm`
~/.envs/py_env_max/           # Shared global interpreter (UV_PROJECT_ENVIRONMENT)
~/dev/py_env_max/             # Git-tracked Hub repo (zero Python code):
  ├── pyproject.toml          # Curated root packages, groups, indexes, overrides
  ├── uv.lock                 # Universal cross-OS lockfile (Win/Linux/ARM/macOS)
  ├── vendor_wheels/          # Local non-PyPI wheels (e.g., arena_api-*.whl)
  └── README.md               # 5-command operational runbook
```

### 4.2 Reference `pyproject.toml` (<= 100 chars wide)

```toml
[project]
name = "py-env-max-global"
version = "2026.12"
requires-python = "==3.13.*"
dependencies = [
    "numpy", "pandas", "polars", "pyarrow", "scipy", "scikit-learn",
    "matplotlib", "seaborn", "plotly", "xlsxwriter", "tqdm", "pyyaml",
]

[dependency-groups]
ml = ["torch", "torchvision", "torchaudio", "lightning", "xgboost", "pyod"]
vision = [
    "opencv-contrib-python", "pillow", "scikit-image",
    "albumentations", "imutils", "pyzbar", "qrcode",
]
llm = ["openai", "langchain", "langchain-openai", "llama-index"]
gcloud = [
    "google-cloud-aiplatform", "google-cloud-bigquery",
    "google-cloud-storage", "pandas-gbq",
]
jupyter = ["jupyterlab", "ipykernel", "ipywidgets"]
industrial = [
    "pyserial", "yoctopuce", "pylucidio", "braincube-connector",
    "arena-api ; sys_platform == 'win32' or sys_platform == 'linux'",
]

[tool.uv]
environments = [
    "sys_platform == 'win32' and platform_machine == 'AMD64'",
    "sys_platform == 'linux' and platform_machine == 'x86_64'",
    "sys_platform == 'linux' and platform_machine == 'aarch64'",
    "sys_platform == 'darwin'",
]
prerelease = "if-necessary-or-explicit"
exclude-newer = "7 days"          # Cooldown against broken day-0 PyPI releases
native-tls = true                 # Use OS certificate store for corporate proxies
find-links = ["./vendor_wheels"]  # Resolve local non-PyPI hardware SDK wheels

# Prevent duplicate cv2/ overwrites when transitive deps request plain/headless opencv:
override-dependencies = [
    "opencv-python ; sys_platform == 'never'",
    "opencv-python-headless ; sys_platform == 'never'",
]

# Optional escape hatch if two groups ever develop an irreconcilable upstream clash:
# conflicts = [[{ group = "llm" }, { group = "industrial" }]]

[[tool.uv.index]]
name = "torch-cu126"
url = "https://download.pytorch.org/whl/cu126"
explicit = true

[[tool.uv.index]]
name = "torch-cpu"
url = "https://download.pytorch.org/whl/cpu"
explicit = true

[tool.uv.sources]
torch = [
  { index = "torch-cu126", marker = "sys_platform == 'win32'" },
  { index = "torch-cu126", marker = "sys_platform == 'linux' and platform_machine == 'x86_64'" },
  { index = "torch-cpu", marker = "sys_platform == 'darwin' or platform_machine == 'aarch64'" },
]
torchvision = [
  { index = "torch-cu126", marker = "sys_platform == 'win32'" },
  { index = "torch-cu126", marker = "sys_platform == 'linux' and platform_machine == 'x86_64'" },
  { index = "torch-cpu", marker = "sys_platform == 'darwin' or platform_machine == 'aarch64'" },
]
torchaudio = [
  { index = "torch-cu126", marker = "sys_platform == 'win32'" },
  { index = "torch-cu126", marker = "sys_platform == 'linux' and platform_machine == 'x86_64'" },
  { index = "torch-cpu", marker = "sys_platform == 'darwin' or platform_machine == 'aarch64'" },
]
```

### 4.3 Complete Daily Operations (Replacing All Legacy CLI Flags)

```bash
# 1. One-time bootstrap (no Conda, no pre-installed Python needed)
uv python install 3.13
uv tool install ruff
uv tool install llm
export UV_PROJECT_ENVIRONMENT="$HOME/.envs/py_env_max"

# 2. Materialize full maximized environment (replaces layered _01.._14 scripts)
uv sync --all-groups

# 3. Materialize lean subset on Linux-aarch64 / industrial edge host
uv sync --group vision --group industrial

# 4. Add or remove packages cleanly (replaces -ip, -tl, and orphan cleanup)
uv add --group vision scikit-video && uv sync --all-groups
uv remove --group vision scikit-video && uv sync --all-groups

# 5. Safe whole-graph upgrade & bottleneck check (replaces -ua & --stat)
uv lock --upgrade && uv sync --all-groups
uv tree --outdated --depth 2

# 6. Instant rollback if an upstream release misbehaves at runtime
git checkout HEAD~1 -- uv.lock && uv sync --all-groups

# 7. Run a one-off script needing a conflicting version without touching the global env
uv run --isolated --with "pydantic==1.10.18" legacy_experiment.py
```
