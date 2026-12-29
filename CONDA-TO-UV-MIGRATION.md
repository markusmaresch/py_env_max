# Migrating `py313_win_intel_multi` from Conda to a User-Global `uv` Environment

## Overview & Pre-Migration Audit

Inspecting `architecture/Windows-x86_64/py313_win_intel_multi_conda_env_export.yml` and
`py313_win_intel_multi_pip_freeze.txt` confirms that **Conda provides zero scientific or custom C
libraries** in `py313_win_intel_multi`. Conda only supplies `python=3.13.15` and base C runtime
DLLs, while all ~520 libraries (including `mkl` and `intel-openmp`) are already `pip` wheels.

Only three environment-specific details require attention during conversion:
1. **CUDA wheels:** `torch` and `torchvision` use `+cu128`, whereas `torchaudio` drifted to
   `+cu130`. Align all three to the `cu128` PyTorch wheel index.
2. **Two local hardware packages in OneDrive:** `arena_api` (`.whl`) and `pyLucidIo` (local source
   folder under `Installs/`).
3. **Triplicate OpenCV:** Keep `opencv-contrib-python` only and exclude `opencv-python` and
   `opencv-python-headless` so they stop overwriting the same `cv2/` namespace.

> **Important Storage Rule:** Keep the materialized virtual environment **outside OneDrive** (e.g.,
> `$env:USERPROFILE\.envs\py313_uv_multi`). Syncing 60,000+ `.pyd`/CUDA `.dll` files into OneDrive
> degrades performance and prevents instant NTFS hardlinks from `%LOCALAPPDATA%\uv\cache`. Keep
> only the tiny `pyproject.toml` and `uv.lock` files in OneDrive / Git.

---

## Step 1: Install `uv`, Trust Windows OS Certs, and Bootstrap Python 3.13

Run in PowerShell (keeps your existing Conda environment untouched as a fallback):

```powershell
# 1. Install uv (user-scoped, no admin privileges required)
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"

# 2. Trust Windows OS certificate store globally (for corporate SSL proxies)
New-Item -ItemType Directory -Force -Path "$env:APPDATA\uv" | Out-Null
Set-Content -Path "$env:APPDATA\uv\uv.toml" -Value 'native-tls = true'

# 3. Install standalone Python 3.13 and create the global uv environment
uv python install 3.13
uv venv --python 3.13 "$env:USERPROFILE\.envs\py313_uv_multi"
```

*(Optional)* Install standalone developer CLIs outside the library graph so their dependencies
never constrain scientific or ML packages:

```powershell
uv tool install ruff
uv tool install flake8
```

---

## Step 2: Populate the Environment (Choose Option 1 or Option 2)

### Option 1 — Fastest 2-Minute Exact Clone (Immediate Drop-In)

Normalize `torchaudio` to `+cu128`, strip duplicate OpenCV/packaging entries from
`py313_win_intel_multi_pip_freeze.txt`, and install directly into `py313_uv_multi`:

```powershell
$Freeze = "architecture\Windows-x86_64\py313_win_intel_multi_pip_freeze.txt"
$Req = "$env:TEMP\py313_migration_req.txt"

(Get-Content $Freeze) `
  -replace 'torchaudio==2\.11\.0\+cu130', 'torchaudio==2.11.0+cu128' `
  -notmatch '^(opencv-python|opencv-python-headless|pip|wheel|setuptools)==' |
  Set-Content $Req

uv pip install --python "$env:USERPROFILE\.envs\py313_uv_multi" `
  -r $Req `
  --extra-index-url https://download.pytorch.org/whl/cu128 `
  --index-strategy unsafe-best-match
```

### Option 2 — Clean Declarative Hub (Recommended for Long-Term `uv lock --upgrade`)

Because `pipdeptree` is already installed inside `py313_win_intel_multi`, you can extract **only
your ~95 top-level root packages** (zero transitive noise) automatically:

```powershell
$OldPipDepTree = "$env:USERPROFILE\miniconda3\envs\py313_win_intel_multi\Scripts\pipdeptree.exe"
$Skip = @(
  'pip', 'wheel', 'setuptools', 'ruff', 'flake8',
  'opencv-python', 'opencv-python-headless',
  'arena_api', 'arena-api', 'pylucidio'
)

$Roots = & $OldPipDepTree --warn silence |
  Where-Object { $_ -match '^[A-Za-z0-9]' } |
  ForEach-Object { ($_ -split '==')[0].ToLower() } |
  Where-Object { $_ -notin $Skip }
```

Create a clean Hub folder (e.g., `OneDrive - Sappi\Dev\Current\py_env_uv_hub`) containing
`pyproject.toml`:

```toml
[project]
name = "py313-uv-multi"
version = "2026.12"
requires-python = "==3.13.*"
dependencies = [
  "arena-api",
  "pylucidio",
  "torch",
  "torchvision",
  "torchaudio",
]

[tool.uv]
prerelease = "if-necessary-or-explicit"
exclude-newer = "7 days"
override-dependencies = [
  "opencv-python ; sys_platform == 'never'",
  "opencv-python-headless ; sys_platform == 'never'",
]

[[tool.uv.index]]
name = "torch-cu128"
url = "https://download.pytorch.org/whl/cu128"
explicit = true

[tool.uv.sources]
torch = { index = "torch-cu128" }
torchvision = { index = "torch-cu128" }
torchaudio = { index = "torch-cu128" }

[tool.uv.sources.arena-api]
path = "../../../Installs/Lucid_Vision_Labs/ArenaPython/arena_api-2.9.5-py3-none-any.whl"

[tool.uv.sources.pylucidio]
path = "../../../Installs/LucidControl/pyLucidIo-2.4"
```

Then add the extracted root packages and synchronize into the global environment:

```powershell
$env:UV_PROJECT_ENVIRONMENT = "$env:USERPROFILE\.envs\py313_uv_multi"
uv add $Roots
uv sync
```

Future whole-environment upgrades take one atomic command inside the Hub directory:

```powershell
uv lock --upgrade ; uv sync
```

---

## Step 3: Use Globally from Scripts, CMD, and PowerShell

Unlike Conda (which requires `conda activate` so `Library\bin` OpenSSL/SQLite DLLs resolve), a `uv`
virtual environment works **directly without activation hooks**.

Register it once in your Windows User Environment Variables:

```powershell
$GlobalEnv = "$env:USERPROFILE\.envs\py313_uv_multi"
[Environment]::SetEnvironmentVariable("UV_PROJECT_ENVIRONMENT", $GlobalEnv, "User")
[Environment]::SetEnvironmentVariable("VIRTUAL_ENV", $GlobalEnv, "User")

# Prepend Scripts folder to User PATH so `python` resolves globally
$UserPath = [Environment]::GetEnvironmentVariable("Path", "User")
if ($UserPath -notlike "*$GlobalEnv\Scripts*") {
    [Environment]::SetEnvironmentVariable("Path", "$GlobalEnv\Scripts;$UserPath", "User")
}
```

How scripts run afterward (open a new terminal so `PATH` reloads):
- **Interactive PowerShell / CMD / `.ps1` / `.bat`:** Run `python script.py` directly—no `conda
  init` PowerShell startup lag and no `call conda activate py313_win_intel_multi` boilerplate.
- **Task Scheduler / Detached Services:** Call
  `"%USERPROFILE%\.envs\py313_uv_multi\Scripts\python.exe" script.py` directly.
- **Via `uv` CLI:** Run `uv run --active script.py`.

---

## Step 4: Configure PyCharm Once Across All Projects

1. **Register the Shared Global Interpreter:**
   - Open **Settings (`Ctrl+Alt+S`) -> Project -> Python Interpreter -> Add Interpreter -> Add
     Local Interpreter...**
   - Choose **Select existing**, select **`uv`** (or **Virtualenv**), and set **Python path** to:
     `C:\Users\<user>\.envs\py313_uv_multi\Scripts\python.exe`
   - Open **Python Interpreter dropdown -> Show All... -> Edit (pencil icon)**, rename it to
     `Global uv 3.13 (py313_uv_multi)`, and ensure **"Associate this virtual environment with the
     current project"** is **unchecked** so all projects can share it.

2. **Make It the Default for All New Projects (Prevents `.venv` Sprawl):**
   - Open **File -> New Projects Setup -> Settings for New Projects... -> Python Interpreter**.
   - Select **`Global uv 3.13 (py313_uv_multi)`** and click **OK**. PyCharm will now automatically
     bind newly opened or created folders to your global `uv` environment instead of creating
     per-project `.venv` folders.

3. **Jupyter Notebooks in PyCharm / JupyterLab:**
   - Because `ipykernel` and `jupyterlab` are installed in `py313_uv_multi`, PyCharm's managed
     Jupyter server uses this environment automatically when selected as the project interpreter.

---

## Step 5: Smoke Test & Retire Conda

Open a new PowerShell window and verify GPU, vision, and hardware SDK imports:

```powershell
python -c "import torch, cv2, arena_api; print('CUDA:', torch.cuda.is_available())"
uv pip check
```

Once verified across your scripts and PyCharm projects, remove the legacy Conda environment:

```powershell
conda env remove -n py313_win_intel_multi
```

---

## Step 6: Useful Commands (Everyday Maintenance for Former `pip`/`Conda` Users)

### The One Mental-Model Shift from `pip` and `Conda`

In `pip` and `conda`, you mutated the live environment directly (`pip install X`), leaving no clean
separation between packages you asked for and transitive sub-dependencies.

With `uv` and your Hub folder (`OneDrive - Sappi\Dev\Current\py_env_uv_hub`):
- **For changing packages:** `cd` into your Hub folder and use `uv add`, `uv remove`, and `uv sync`
  (do **not** use `uv pip install` for permanent packages). `uv` updates `pyproject.toml` and
  `uv.lock` first, then syncs `$env:UV_PROJECT_ENVIRONMENT` atomically—automatically removing
  leftover transitive orphans.
- **For read-only checks from anywhere:** `uv pip list` and `uv pip check` inspect your active
  `VIRTUAL_ENV` from any directory.

### Quick Translation Table (`pip` / `Conda` -> `uv`)

| Old `pip` / `Conda` Habit | New `uv` Command (run changes in Hub folder) |
| :--- | :--- |
| `pip install <pkg>` / `conda install` | `uv add <pkg>` |
| `pip uninstall <pkg>` (kept orphans) | `uv remove <pkg>` (also removes unused sub-deps) |
| `pip install --dry-run <pkg>` | `uv add <pkg> --dry-run` (or `uv sync --dry-run`) |
| `pip install -U <pkg>` | `uv lock --upgrade-package <pkg> ; uv sync` |
| `conda update --all` / `py_env_max -ua` | `uv lock --upgrade ; uv sync` |
| `conda list` / `pip list` | `uv pip list` (works from any folder) |
| `pip list --outdated` | `uv tree --outdated --depth 1` |
| `pip show <pkg>` / `pipdeptree -r` | `uv tree --package <pkg> --invert` |
| `pip check` | `uv pip check` (works from any folder) |
| `pip freeze > requirements.txt` | `uv export --no-hashes -o requirements.txt` |
| `conda clean --all` / `pip cache purge` | `uv cache prune` (safe) or `uv cache clean` (all) |
| `conda update python` | `uv python upgrade 3.13` |
| `conda update -n base conda` | `uv self update` |

### Everyday Maintenance Recipes

#### 1. Add, Pin, or Remove Packages Cleanly (Run in Hub Folder)

```powershell
cd "$env:USERPROFILE\OneDrive - Sappi\Dev\Current\py_env_uv_hub"

# Install a new package (solves whole graph, updates lockfile, installs wheels)
uv add polars-lts-cpu

# Add a package with a version bound
uv add "protobuf<7.0"

# Install a new local vendor wheel
uv add "C:\path\to\vendor_sdk-1.2.0-py3-none-any.whl"

# Remove a package AND automatically prune all its orphaned sub-dependencies
uv remove polars-lts-cpu
```

#### 2. Upgrade Packages Safely & Roll Back Instantly (Run in Hub Folder)

```powershell
# Preview what a full environment upgrade would change without touching disk
uv lock --upgrade --dry-run

# Upgrade a single package (and only sub-dependencies needed for that upgrade)
uv lock --upgrade-package langchain ; uv sync

# Upgrade the entire 500-package environment safely in seconds
uv lock --upgrade ; uv sync

# Undo a bad upgrade in ~2 seconds (restores exact prior state via git + cache)
git checkout -- pyproject.toml uv.lock ; uv sync
```

#### 3. Inspect Dependencies & Find Why a Version Is Held Back (Run in Hub Folder)

```powershell
# Show top-level packages and highlight which ones have newer releases on PyPI
uv tree --outdated --depth 1

# Answer "Why is protobuf installed, and which package caps its version?"
uv tree --package protobuf --invert

# Verify from ANY folder that no installed package has broken requirements
uv pip check
```

#### 4. Repair Accidental Drift (If Someone Ran `pip install` Directly)

If PyCharm or a script accidentally installed extra packages directly into `py313_uv_multi`, running
`uv sync` inside the Hub folder immediately prunes unlisted packages and restores exact match with
`uv.lock`:

```powershell
cd "$env:USERPROFILE\OneDrive - Sappi\Dev\Current\py_env_uv_hub"
uv sync
```

#### 5. Test a Conflicting Package One-Off Without Polluting Your Global Env

Need to run a legacy script requiring `numpy==1.26.4` or an experimental library without risking
your global environment? Run it inside a disposable cached sandbox from any folder:

```powershell
# Runs in a temporary isolated env from uv's cache; global env stays untouched
uv run --isolated --with "numpy==1.26.4" --with pandas legacy_script.py

# Run a one-off CLI tool (like black or pyinstaller) without installing it
uvx black --check my_script.py
```

#### 6. Monthly Housekeeping (`uv`, Python Patch Releases, Tools, and Disk Cache)

```powershell
# Update uv itself to the latest release
uv self update

# Upgrade Python 3.13 to the latest security patch (e.g., 3.13.x -> 3.13.y)
uv python upgrade 3.13

# Upgrade global standalone CLI tools installed via `uv tool install`
uv tool upgrade --all

# Remove unused cached wheels while keeping wheels linked by active environments
uv cache prune
```
