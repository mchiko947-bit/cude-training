# CUDA Masterclass — Offline Install Checklist

**Goal:** run **`CUDA_Masterclass.ipynb`**, **`CUDA_Python_Masterclass.ipynb`**, and **`CUDA_CPP_Masterclass.ipynb`** on an **air-gapped machine** that has an **NVIDIA GPU** but no internet.

Everything below is what you should download **on an internet-connected machine first**, then carry over on a USB drive / external SSD.

---

## 0. Before you start: know your target machine

You need to know these facts about the offline PC **before** downloading anything. If you can, run these commands there once (they don't need internet):

| Info | Where to find it | Why it matters |
|---|---|---|
| **OS + architecture** | Windows: `winver` + `systeminfo`. Linux: `uname -a`, `cat /etc/os-release`. | Every driver, toolkit, and wheel is OS-specific. |
| **GPU model** | Windows: Device Manager → Display adapters. Linux: `lspci \| grep -i nvidia`. | Determines minimum driver version and compute capability. |
| **Current NVIDIA driver** (if any) | `nvidia-smi` | Tells you if the driver is new enough for the CUDA Toolkit you plan to install. |
| **Existing Python** | `python --version`, `where python` / `which python` | You may want to install a fresh Python to control the environment. |
| **Free disk space** | ≥ 20 GB recommended (drivers + CUDA Toolkit + PyTorch wheel + CuPy wheel + VS Code + Nsight are heavy) |

> **Driver ↔ CUDA compatibility rule:** the driver version must be ≥ the minimum required by your chosen CUDA Toolkit version. See NVIDIA's "CUDA Toolkit and Corresponding Driver Versions" table before you pick a toolkit.

---

## 1. NVIDIA driver

Needed for **all three notebooks** (`nvidia-smi` and any GPU access at all).

| OS | What to download | Source | Filename pattern |
|---|---|---|---|
| **Windows 10/11 x64** | Latest Studio or Game Ready driver for your GPU | https://www.nvidia.com/Download/index.aspx | e.g. `551.xx-desktop-win10-win11-64bit-international-dch-whql.exe` |
| **Linux (Ubuntu/Debian)** | `.run` installer *or* `.deb` local repo | https://www.nvidia.com/Download/index.aspx (choose Linux 64-bit → your distro) | e.g. `NVIDIA-Linux-x86_64-550.xx.run` or `nvidia-driver-local-repo-*.deb` |
| **Linux (RHEL/Rocky/Fedora)** | `.rpm` local repo | same page | `nvidia-driver-local-repo-*.rpm` |

If the machine already has a working `nvidia-smi`, you can skip a driver reinstall — but the CUDA Toolkit you install must be compatible with that driver.

---

## 2. CUDA Toolkit

Needed for **`CUDA_CPP_Masterclass.ipynb`** (provides `nvcc`, headers, `cuda-gdb`, `compute-sanitizer`) and **strongly recommended** for **`CUDA_Python_Masterclass.ipynb`** if you want Numba's custom kernels to compile.

> PyTorch wheels bundle their own CUDA runtime, so PyTorch alone works even without the Toolkit. But the CUDA_CPP notebook will not.

- **Download page (all OS, offline installers):** https://developer.nvidia.com/cuda-downloads
  - Choose: your OS → architecture → distro → version → **Installer Type = `exe (local)` / `deb (local)` / `rpm (local)` / `runfile (local)`**. The word **"local"** is critical — it means the whole toolkit is bundled, no network needed at install time.
- **Recommended version:** **CUDA 12.x** (matches modern PyTorch and CuPy wheels). Only fall back to 11.8 if your driver is too old for 12.
- **Approx download size:** 3–4 GB.
- **Filename examples:**
  - Windows: `cuda_12.4.0_551.61_windows.exe`
  - Ubuntu: `cuda-repo-ubuntu2204-12-4-local_12.4.0-*_amd64.deb`
  - RHEL:   `cuda-repo-rhel9-12-4-local-12.4.0_*.rpm`
  - Runfile: `cuda_12.4.0_550.xx_linux.run`

**What's inside** (good to know for the notebooks):
- `nvcc` — the CUDA C++ compiler (used everywhere in `CUDA_CPP_Masterclass.ipynb`).
- `cuda-gdb` — CUDA-aware GDB (mentioned in Module 7 of the C++ notebook).
- `compute-sanitizer` — memory / race checker (mentioned in Module 7).
- `nsys` (Nsight Systems) — timeline profiler (Module 7 and 8).
- `ncu` (Nsight Compute) — kernel profiler (Module 7 and 8).
- CUDA headers such as `cuda_runtime.h`.

> Nsight Systems and Nsight Compute are included in the CUDA Toolkit, but NVIDIA also ships **standalone newer versions**. If you want the latest GUI/profiler, also grab them separately (optional):
> - Nsight Systems: https://developer.nvidia.com/nsight-systems (offline installers per OS)
> - Nsight Compute: https://developer.nvidia.com/nsight-compute (offline installers per OS)

---

## 3. Host C++ compiler

`nvcc` needs a normal C++ compiler behind it.

| OS | What you need | Notes |
|---|---|---|
| **Windows** | **Visual Studio 2022 Community** with the **"Desktop development with C++"** workload (installs MSVC + Windows SDK). | The **Build Tools for Visual Studio 2022** package (`vs_BuildTools.exe`) is smaller and enough if you don't want the full IDE. Both have **offline layout** support — see next line. |
|  | Offline layout for VS 2022 Build Tools: https://learn.microsoft.com/visualstudio/install/create-an-offline-installation-of-visual-studio → run the documented `--layout` command on an online PC to produce a folder you can copy. | Only way to install VS/BuildTools without internet at install time. |
| **Linux (Ubuntu/Debian)** | `build-essential` (contains `g++`, `make`, etc.). Grab the `.deb` files with `apt-get download build-essential gcc g++ make libc6-dev`. | Version pinned by your distro. |
| **Linux (RHEL/Rocky)** | `gcc-c++`, `make`, `glibc-devel` `.rpm` packages. | Use `dnf download --resolve` on an online RHEL box. |

---

## 4. CMake

Used by `CUDA_CPP_Masterclass.ipynb` Module 6 (the generated `CMakeLists.txt` requires **`cmake_minimum_required(VERSION 3.24)`** because it uses `CUDA_ARCHITECTURES native`).

- Download: https://cmake.org/download/ → **Binary distributions** → pick your OS.
- **Version:** 3.24 or newer (3.28+ recommended).
- **Filenames:**
  - Windows: `cmake-3.29.x-windows-x86_64.msi` or `.zip`
  - Linux: `cmake-3.29.x-linux-x86_64.tar.gz` (portable; extract anywhere and put `bin/` on `PATH`)
  - macOS: `cmake-3.29.x-macos-universal.dmg` (not covered by these notebooks but listed for completeness)

---

## 5. Python

The notebooks assume Python 3.10 – 3.12 (whatever PyTorch and Numba currently support). If the offline machine already has a Python that PyTorch supports, skip this.

- **Windows:** installer `.exe` from https://www.python.org/downloads/windows/ (get the "Windows installer (64-bit)"). Check **Add python.exe to PATH** at install.
- **Linux:** usually pre-installed. Otherwise `python3` from your distro packages, or Miniconda (see below).
- **Cross-platform alternative:** **Miniconda** — a single installer that gives you a whole isolated Python. Download the offline installer:
  - https://docs.conda.io/projects/miniconda/en/latest/ → matching `.exe` / `.sh` / `.pkg` for your OS.

---

## 6. Python packages (wheels)

This is the trickiest offline step. On an **online machine with the same OS, architecture, and Python version** as the offline machine, run **`pip download`** with the destination folder set to a USB drive. That gives you every `.whl` you need, transitive dependencies included.

### 6.1 Recipe (run this on an online machine that mirrors the offline one)

```bash
# Pick a folder on the USB drive
mkdir -p /media/usb/wheels
cd /media/usb/wheels

# --- 1) NumPy (foundation) ---
pip download numpy --dest .

# --- 2) PyTorch with CUDA 12.x (adjust for your CUDA version) ---
# The --index-url tells pip to fetch the CUDA-enabled wheel from NVIDIA's PyTorch index.
pip download torch torchvision torchaudio \
    --index-url https://download.pytorch.org/whl/cu121 \
    --dest .

# --- 3) CuPy matching your CUDA family (pick ONE) ---
pip download cupy-cuda12x --dest .    # for CUDA 12.x
# pip download cupy-cuda11x --dest .  # for CUDA 11.x

# --- 4) Numba (Python-level CUDA kernels) ---
pip download numba --dest .
# If your CUDA Toolkit isn't installed, also grab NVIDIA's PTX helper packages:
pip download nvidia-cuda-nvcc-cu12 nvidia-cuda-runtime-cu12 --dest .

# --- 5) Jupyter runtime (needed by VS Code's Jupyter extension) ---
pip download jupyter ipykernel --dest .

# Optional:
pip download tensorflow --dest .    # only used in an "is it installed?" ecosystem check
pip download ruff --dest .          # if you want the Ruff VS Code extension to work
```

Then on the offline machine:

```bash
pip install --no-index --find-links /media/usb/wheels torch numpy numba cupy-cuda12x jupyter ipykernel
```

> **Match versions exactly.** `pip download` on Windows Python 3.11 produces different wheels than Linux Python 3.12. Do the download on an OS/arch/Python-version *identical* to the offline target.

> **Big files warning.** The `torch` CUDA wheel alone is ~2 GB. CuPy wheels are ~500 MB. Budget the USB drive accordingly.

### 6.2 What each package is used for in the notebooks

| Package | Notebook | Cells using it |
|---|---|---|
| `numpy` | Python + Hub | Data-parallel demo, Numba kernel host arrays |
| `torch` (with CUDA) | Python + Hub + C++ (comparison cell) | Every PyTorch cell |
| `numba` | Python | `@cuda.jit` custom kernels (SAXPY, 2D image invert, debug printf) |
| `cupy` | Python | NumPy-like GPU arrays, `cp.RawKernel` SAXPY, DLPack interop |
| `jupyter` + `ipykernel` | All | Required by VS Code's Jupyter extension to actually run cells |
| `tensorflow` (optional) | Hub + Python | Only a `find_spec("tensorflow")` availability check |

---

## 7. VS Code

- **Download:** https://code.visualstudio.com/Download
  - Windows: `VSCodeUserSetup-x64-<ver>.exe` **or** the standalone **`VSCode-win32-x64-<ver>.zip`** (zip = portable, no admin rights).
  - Linux: `.deb` (Ubuntu/Debian) or `.rpm` (RHEL/Fedora) or `code-stable-x64-<ver>.tar.gz`.

---

## 8. VS Code extensions (VSIX files)

VS Code extensions install fine offline from `.vsix` files. On an online machine, go to the Marketplace page for each and click **"Download Extension"** on the right-hand sidebar. On the offline machine:

```bash
code --install-extension /path/to/extension.vsix
```

or in VS Code: **Extensions view → `…` menu → Install from VSIX…**

### 8.1 Required extensions

| Extension | Marketplace ID | Marketplace URL | Why the notebooks need it |
|---|---|---|---|
| **Python** (Microsoft) | `ms-python.python` | https://marketplace.visualstudio.com/items?itemName=ms-python.python | Selects Python interpreter, runs Python code. |
| **Jupyter** (Microsoft) | `ms-toolsai.jupyter` | https://marketplace.visualstudio.com/items?itemName=ms-toolsai.jupyter | Opens and runs `.ipynb` files inside VS Code. |
| **Pylance** (Microsoft) | `ms-python.vscode-pylance` | https://marketplace.visualstudio.com/items?itemName=ms-python.vscode-pylance | IntelliSense for Python (pulled in by the Python extension, but grab explicitly for offline). |
| **C/C++** (Microsoft) | `ms-vscode.cpptools` | https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools | IntelliSense/highlighting for `.cu` files; needed by `c_cpp_properties.json` in Module 6 of the C++ notebook. |
| **CMake Tools** (Microsoft) | `ms-vscode.cmake-tools` | https://marketplace.visualstudio.com/items?itemName=ms-vscode.cmake-tools | Optional but referenced in Module 6 of C++ notebook (`CMakeLists.txt` build). |
| **Nsight Visual Studio Code Edition** (NVIDIA) | `nvidia.nsight-vscode-edition` | https://marketplace.visualstudio.com/items?itemName=NVIDIA.nsight-vscode-edition | Local CUDA debugging (`launch.json` uses `"type": "cuda-gdb"` — provided by this extension). |

> ⚠️ **cpptools has an OS-specific VSIX.** On the Marketplace, click **"Version History"** and pick the `-linux-x64.vsix` / `-win32-x64.vsix` / `-darwin-arm64.vsix` that matches the offline machine. The generic download can fail to install compiled components offline.

### 8.2 Extensions you should **NOT** carry

| Extension | Why skip |
|---|---|
| **Google Colab** (`google.colab`) | This is the *fallback* path used when the local machine has no GPU. If you have a local GPU and no internet, this extension is useless (it requires cloud auth). |

### 8.3 Optional extensions

| Extension | Marketplace ID | When to bring |
|---|---|---|
| **Ruff** | `charliermarsh.ruff` | If you want linting per Module 0 of the Python notebook. |
| **GitLens** | `eamodio.gitlens` | Quality-of-life for source control. |
| **Even Better TOML** | `tamasfe.even-better-toml` | Editing `pyproject.toml`. |

### 8.4 Getting a VSIX manually (Marketplace shortcut)

The Marketplace's "Download Extension" link uses this URL pattern:

```
https://<publisher>.gallery.vsassets.io/_apis/public/gallery/publisher/<publisher>/extension/<name>/<version>/assetbyname/Microsoft.VisualStudio.Services.VSIXPackage
```

Easiest path: click **Version History** on the extension page, then **Download** for the platform you need.

---

## 9. Optional: Nsight profilers (standalone, newer than bundled)

The CUDA Toolkit ships Nsight Systems and Nsight Compute, but they are usually a version or two behind. If you plan to actually profile:

| Tool | URL | Offline installers |
|---|---|---|
| **Nsight Systems** | https://developer.nvidia.com/nsight-systems | `.exe` / `.deb` / `.rpm` / `.run` — pick your OS. |
| **Nsight Compute** | https://developer.nvidia.com/nsight-compute | same. |

Login to https://developer.nvidia.com may be required — do it while you're online.

---

## 10. Final "put it all on the USB drive" checklist

Copy each of these into a folder on the USB before you leave the internet:

```
usb/
├── 01_driver/
│   └── NVIDIA-Linux-x86_64-550.xx.run                     # or the Windows .exe
├── 02_cuda_toolkit/
│   └── cuda_12.4.0_*_linux.run                             # or .exe / .deb / .rpm (local installer)
├── 03_host_compiler/
│   ├── vs_BuildTools_offline_layout/                       # Windows only
│   └── build-essential-debs/                               # Linux only
├── 04_cmake/
│   └── cmake-3.29.x-linux-x86_64.tar.gz                   # or .msi on Windows
├── 05_python/
│   └── python-3.11.x-amd64.exe                            # or Miniconda installer
├── 06_wheels/
│   ├── numpy-*.whl
│   ├── torch-*+cu121-*.whl
│   ├── torchvision-*.whl
│   ├── torchaudio-*.whl
│   ├── cupy_cuda12x-*.whl
│   ├── numba-*.whl
│   ├── llvmlite-*.whl                                     # pulled in by numba
│   ├── jupyter-*.whl
│   ├── ipykernel-*.whl
│   └── ... every transitive dep pip downloaded ...
├── 07_vscode/
│   └── VSCode-win32-x64-<ver>.zip                         # or .deb / .tar.gz
├── 08_vsix/
│   ├── ms-python.python-<ver>.vsix
│   ├── ms-python.vscode-pylance-<ver>.vsix
│   ├── ms-toolsai.jupyter-<ver>.vsix
│   ├── ms-vscode.cpptools-<ver>-linux-x64.vsix            # match OS!
│   ├── ms-vscode.cmake-tools-<ver>.vsix
│   └── nvidia.nsight-vscode-edition-<ver>.vsix
├── 09_nsight_optional/
│   ├── NsightSystems-linux-public-*.run
│   └── nsight-compute-linux-*.run
└── 10_notebooks/
    ├── CUDA_Masterclass.ipynb
    ├── CUDA_Python_Masterclass.ipynb
    ├── CUDA_CPP_Masterclass.ipynb
    └── OFFLINE_INSTALL_CHECKLIST.md                       # this file
```

---

## 11. Install order on the offline machine

Do the steps in this order — each one depends on the previous:

1. **NVIDIA driver** (from `01_driver/`) → reboot → confirm `nvidia-smi` prints your GPU.
2. **Host C++ compiler** (from `03_host_compiler/`).
3. **CUDA Toolkit** (from `02_cuda_toolkit/`) → confirm `nvcc --version` works. On Linux, add `/usr/local/cuda/bin` to `PATH` and `/usr/local/cuda/lib64` to `LD_LIBRARY_PATH`.
4. **CMake** (from `04_cmake/`) → confirm `cmake --version` ≥ 3.24.
5. **Python** (from `05_python/`) → confirm `python --version`.
6. **Python packages:**
   ```bash
   pip install --no-index --find-links /path/to/06_wheels/ \
       numpy torch cupy-cuda12x numba jupyter ipykernel
   ```
   Confirm with:
   ```python
   import torch; print(torch.cuda.is_available())
   import numba.cuda; print(numba.cuda.is_available())
   import cupy; print(cupy.cuda.runtime.getDeviceCount())
   ```
7. **VS Code** (from `07_vscode/`).
8. **VS Code extensions** (from `08_vsix/`):
   ```bash
   code --install-extension 08_vsix/ms-python.python-<ver>.vsix
   code --install-extension 08_vsix/ms-python.vscode-pylance-<ver>.vsix
   code --install-extension 08_vsix/ms-toolsai.jupyter-<ver>.vsix
   code --install-extension 08_vsix/ms-vscode.cpptools-<ver>-linux-x64.vsix
   code --install-extension 08_vsix/ms-vscode.cmake-tools-<ver>.vsix
   code --install-extension 08_vsix/nvidia.nsight-vscode-edition-<ver>.vsix
   ```
9. **(Optional) Nsight standalone** (from `09_nsight_optional/`).
10. **Open the notebook folder** (`10_notebooks/`) in VS Code → **Select Kernel** → pick the local Python you installed → run the **Module 0 diagnostic** cell of `CUDA_Masterclass.ipynb`.

If the diagnostic prints your GPU name and `torch.cuda.is_available() = True`, you are ready. Then jump into either sibling notebook per the hub's decision tree.

---

## 12. Common offline gotchas

| Gotcha | Symptom | Fix |
|---|---|---|
| Driver too old for the CUDA Toolkit version. | `CUDA driver version is insufficient for CUDA runtime version`. | Reinstall a newer driver, or downgrade the Toolkit. |
| PyTorch wheel doesn't match Python version. | `ERROR: torch-*.whl is not a supported wheel on this platform`. | Re-download with `pip download` on a machine that matches the offline Python's `major.minor` exactly. |
| CuPy family mismatch. | `ImportError: libcudart.so.11.0: cannot open shared object file`. | You installed `cupy-cuda11x` on a CUDA-12 system (or vice versa). Install the matching family. |
| Numba can't find `libnvvm`. | `NvvmSupportError: libNVVM cannot be found`. | Install the CUDA Toolkit *or* `pip install nvidia-cuda-nvcc-cu12` and set `CUDA_HOME`. |
| VS Code C/C++ extension didn't install correctly offline. | No IntelliSense, "Cannot find offline installer" message. | You grabbed the platform-agnostic VSIX. Re-download the platform-specific one from **Version History**. |
| `nvcc` not on `PATH` after Toolkit install (Linux). | `nvcc: command not found`. | `export PATH=/usr/local/cuda/bin:$PATH` (add to `~/.bashrc`). |
| `%%writefile` cell creates the file but Jupyter isn't running. | Cell shows no output. | You forgot to install `jupyter`/`ipykernel` wheels — VS Code's Jupyter extension needs a Python kernel. |
| `torch.cuda.is_available()` returns `False` even though `nvidia-smi` works. | Wrong PyTorch build (CPU-only wheel). | Reinstall using the `+cu121` wheels from `download.pytorch.org/whl/cu121`. |

---

## 13. TL;DR minimum kit

If disk space is really tight and you only want to run the notebooks (no debugging / no Nsight):

- ✅ NVIDIA driver installer
- ✅ CUDA Toolkit **local** installer
- ✅ Host C++ compiler (VS Build Tools offline layout on Windows, `build-essential` `.deb`s on Linux)
- ✅ Python 3.11 installer
- ✅ Wheels: `numpy`, `torch` (`+cu121`), `numba`, `cupy-cuda12x`, `jupyter`, `ipykernel`
- ✅ VS Code
- ✅ 4 VSIX files: `ms-python.python`, `ms-python.vscode-pylance`, `ms-toolsai.jupyter`, `ms-vscode.cpptools` (OS-matched)
- ✅ The three `.ipynb` files

Everything else (CMake ≥ 3.24, Nsight VS Code, Nsight standalone, Ruff, GitLens, TensorFlow) is nice-to-have for specific modules.
