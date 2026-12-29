# py_env_max

**`py_env_max`** is a Python CLI tool designed to **maintain, update, and reproduce
a single "maximized" Conda/Python environment** containing hundreds of
packages (data science, PyTorch/CUDA, OpenCV, LangChain/LlamaIndex, Google Cloud,
and industrial I/O libraries) without dependency conflicts.

Instead of splitting conflicting ecosystems into dozens of isolated micro-environments,
`py_env_max` models an installed environment as a **Directed Acyclic Graph (DAG)** sorted into topological dependency levels.
This enables safe, bottom-up package installation, constraint-aware upgrades with automatic rollback,
and cross-platform environment export scripts.

We expect many projects to use the same user global maximized python environment. We do not
want .envs all over the place with almost similar contents that are all hard to maintain and sync

Comment on PIP and UV. This was written prior to UV.
The concept based on the pip resolver might be outdated and a better concept is saught.

---

## Core Architecture & Workflows

1. **Zero-Dependency Bootstrapping**
   - Requires only `pip` ([`requirements.txt`](requirements.txt)) and an activated
     non-`base` Conda environment (`conda >= 25.7.0`, targeting
     Python `3.13` by default in [`py_env_max.py`](py_env_max.py)).
   - Reuses `pip._vendor` (`requests`, `packaging`) and
     bundles [`_vendor/pipdeptree_2_35_1`](_vendor/pipdeptree_2_35_1)
     so no third-party packages need to be pre-installed in a fresh environment.

2. **Environment Introspection & Topological Leveling (`-ei` / `--env_import`)**
   - [`PipCmd`](pip_cmd.py) reads `importlib.metadata.distributions()` into
     a `pipdeptree` `PackageDAG`, checks for broken dependencies (`pip check`)
     and dependency cycles, and serializes package relationships.
   - [`EnvCmd.env_calc_levels`](env_cmd.py) computes reverse dependencies
     (`required_by`) and assigns each package a **topological level**:
     - **Level 1**: Leaf packages with zero dependencies.
     - **Level *N***: Packages whose dependencies all reside at
       levels `< N` (with cycle-breaking fallback up to 20 levels).
   - [`PyPiCmd`](pypi_cmd.py) runs a throttled multi-threaded fetcher
     against `https://pypi.org/pypi/<pkg>/json` (cached for 10 hours),
     pruning yanked releases and storing the latest 40 versions
     plus package summaries.
   - All state is persisted to `<env_name>.json` (with `.old` backup
     and dirty-flag tracking) via [`Database`](database.py).

3. **Constraint-Aware Bottom-Up Upgrade (`-ua` / `--upd_all`)**
   - [`EnvCmd.upd_all`](env_cmd.py) walks packages from **Level 1 upward**:
     - Skips CUDA-pinned PyTorch wheels (`torch*` with `+cu1*`).
     - Filters PyPI releases via [`ReleaseFilter`](release_filter.py)
       (preferring stable releases before falling back to `a`/`b`/`rc`/`dev`/`post`).
     - Aggregates all `requires` specifiers across the entire environment
       in [`Constraints`](constraints.py) (`>`, `>=`, `==`, `!=`, `~=`, `<=`, `<`)
       to filter candidate versions before invoking `pip`.
     - Installs candidates via [`PipCmd.pip_install_roll_back_single`](pip_cmd.py),
       which parses `pip --verbose` stdout/stderr and automatically
       reinstalls any uninstalled versions if an upgrade fails.
     - Automatically triggers `--scripts_export` upon completion.

4. **Dry-Run Stack Installer (`-ip` / `-ip2`)**
   - [`EnvCmd.install_stack`](env_cmd.py) runs `pip install --dry-run`
     on requested packages (passed via CLI or package list files), parses
     `Would install ...`, pushes unresolved transitive dependencies onto
     `PackageStack`, and installs them one-by-one from the bottom up with rollback protection.

5. **Layered Rebuild Scripts & Multi-Architecture Snapshots (`-se` / `--scripts_export`)**
   - [`ScriptsCmd.scripts_export`](scripts_cmd.py) exports OS-native rebuild
     scripts (`.bat` on Windows, `.sh` on Linux/macOS) split by topological
     level (`<env>_00` through `<env>_NN` plus `<env>_all`) interleaved with
     `pip check` every 10 packages or initial-letter change, alongside
     `pip freeze`, `conda list`, and `conda env export` outputs.
   - Pre-built environment snapshots across platforms
     (`Linux-aarch64`, `Linux-x86_64`, `MacOSX-x86_64`, `Windows-x86_64`)
     are stored under [`architecture/`](architecture/).

6. **Top-Level / Orphan Auditing (`-tl` / `--top_level` & `--stat`)**
   - [`CleanupCmd.top_level`](cleanup_cmd.py) finds packages with no
     reverse dependencies (`required_by` empty) that are not explicitly
     allowlisted in [`top_level_exceptions.json`](top_level_exceptions.json),
     helping identify unused or orphaned packages.
   - [`StatCmd.statistics`](stat_cmd.py) prints total package counts
     broken down by dependency level.

---

## CLI Usage

Activate a non-`base` Conda environment first, then run [`py_env_max.py`](py_env_max.py):

```bash
# Show environment package statistics by topological level
python py_env_max.py --stat

# Import the active environment and PyPI release metadata into <env_name>.json
python py_env_max.py -ei

# Install specific packages (bottom-up stack resolution via pip --dry-run)
python py_env_max.py -ip <pkg1> <pkg2>

# Install packages listed in one or more text files
python py_env_max.py -ip2 packages.txt

# Update all packages bottom-up within constraints, then export rebuild scripts
python py_env_max.py -ua

# Export OS-native layered rebuild scripts, pip freeze, and conda exports
python py_env_max.py -se

# Export cumulative requirements_<env>_<level>.txt files
python py_env_max.py -re

# Audit top-level / potentially orphaned packages against top_level_exceptions.json
python py_env_max.py -tl
```

Optional flags:
- `-f` / `--force`: Force creation/overwriting or continue past certain non-PyPI / conflict checks.
- `-e <name>` / `--env <name>`: Override target Conda environment name.

---

## Module Map

| File | Responsibility |
| :--- | :--- |
| [`py_env_max.py`](py_env_max.py) | CLI entry point, pre-flight platform/pip/conda checks, and command dispatch. |
| [`env_cmd.py`](env_cmd.py) | Core engine: DAG import, level calculation, PyPI metadata sync, `PackageStack` installer, and `upd_all` loop. |
| [`database.py`](database.py) | `<env>.json` state management, dirty tracking, `.old` backups, and constraint aggregation across package trees. |
| [`pip_cmd.py`](pip_cmd.py) | Subprocess wrapper around `pip` (`install`, `--dry-run`, `check`, `freeze`), rollback logic, and `pipdeptree` DAG extraction. |
| [`pypi_cmd.py`](pypi_cmd.py) | Multi-threaded PyPI JSON API client, yanked-release pruning, and retry backoff. |
| [`conda_cmd.py`](conda_cmd.py) | Cross-platform Conda executable discovery, active environment detection, `conda list`, and `conda env export`. |
| [`constraints.py`](constraints.py) | Version specifier parsing, bound compaction (`optimize`), and PEP 440 candidate filtering. |
| [`release_filter.py`](release_filter.py) | Regex-based filtering for pre/post/dev/alpha/beta/rc release tags. |
| [`scripts_cmd.py`](scripts_cmd.py) | Generates level-by-level `.sh`/`.bat` install scripts and Conda/pip environment exports. |
| [`cleanup_cmd.py`](cleanup_cmd.py) & [`top_level_exceptions.json`](top_level_exceptions.json) | Identifies unreferenced top-level/orphan packages against a curated allowlist. |
| [`req_cmd.py`](req_cmd.py) & [`yml_cmd.py`](yml_cmd.py) | Cumulative `requirements_<env>_<level>.txt` export (`req_export`); `req_import` and `yml_*` are currently unimplemented stubs. |
| [`os_platform.py`](os_platform.py), [`version.py`](version.py), [`utils.py`](utils.py) | OS detection, PEP 440 `PackagingVersion` sorting/conversion, and PEP 503 package name canonicalization. |

---

## Technical, Security & Governance Notes

- **TLS / Corporate Proxy Workarounds:**
  - [`pypi_cmd.py`](pypi_cmd.py) suppresses `Unverified HTTPS request`
    warnings and calls `requests.get(..., verify=False)`,
    while [`pip_cmd.py`](pip_cmd.py) passes `--trusted-host` flags
    for `pypi.org`, `pypi.python.org`, and `files.pythonhosted.org`.
    While often used behind SSL-inspecting corporate proxies, disabling
    certificate validation exposes package downloads to MITM tampering;
    configuring `PIP_CERT` / `REQUESTS_CA_BUNDLE` with the corporate root CA is recommended.
- **Repository Governance:**
  - This is a personal repository and therefore company tooling and
    environment specifications do NOT apply.
- **Known Limitations & Technical Debt (see [`todo.txt`](todo.txt)):**
  - **Vendored `pipdeptree` drift:** [`pip_cmd.py`](pip_cmd.py) uses
    [`_vendor/pipdeptree_2_35_1`](_vendor/pipdeptree_2_35_1) (patched
    in `get_cycles` for `pip >= 26.3.1`),
    while [`_vendor/pipdeptree_4_1_0`](_vendor/pipdeptree_4_1_0) contains
    a compiled `_rust.abi3.so` binary and is currently unused.
  - **Stubbed CLI flags:** `-ri` (`--req_import`), `-yi` (`--yml_import`),
    and `-ye` (`--yml_export`) currently return `True` without performing actions.
  - **Transitive new dependencies in `upd_all`:** `upd_all` checks
    existing installed constraints before upgrading a package, relying
    on `pip_install_roll_back_single` when a new release introduces
    new conflicting requirements rather than pre-checking via `--dry-run`.
  - **Non-PyPI wheels:** Locally installed wheels (e.g., vendor SDK wheels)
  are not listed on PyPI and require `-f` (`--force`) during `env_import` if release lookup fails.
