# Installation

[English](Installation) | [简体中文](zh-Installation)

All OVASM `1.2.1` binaries, container images, and Conda recipes ship the self-contained Rust engine with **all built-in seed databases compiled into the executable**. No external database download, Python environment, or `htslib` runtime library is needed.

## 1. Direct Binary (Recommended)

### Linux x86_64 (glibc ≥ 2.34) & macOS (`arm64` / `x86_64`)

```sh
curl -fsSL https://raw.githubusercontent.com/forageseed/ovasm/v1.2.1/scripts/install.sh | sh
export PATH="$HOME/.local/bin:$PATH"
ovasm --version
```

Offline install from downloaded assets:

```sh
sh scripts/install.sh --bin-dir /path/to/my/bin \
  --archive /path/to/ovasm-v1.2.1-linux-x86_64.tar.gz \
  --checksums /path/to/SHA256SUMS
```

### Windows x86_64

Download `ovasm-v1.2.1-windows-x86_64.zip` from [GitHub Releases](https://github.com/forageseed/ovasm/releases/tag/v1.2.1), extract completely, and double-click `install.cmd` (or extract and run `bin\ovasm.exe` directly). Static CRT linking means no Visual C++ redistributable is required.

## 2. Docker (GHCR)

```sh
docker pull ghcr.io/forageseed/ovasm:v1.2.1

docker run --rm --user "$(id -u):$(id -g)" \
  -v "$PWD:/work" ghcr.io/forageseed/ovasm:v1.2.1 \
  run auto -i /work/sample.hifi.fq.gz -G all -t 16 -o /work/result
```

## 3. Apptainer / Singularity (`.sif`)

Download the prebuilt `.sif` image (~14 MB, self-contained with all built-in seeds) from [GitHub Releases](https://github.com/forageseed/ovasm/releases/tag/v1.2.1):

```sh
curl -fsSLO https://github.com/forageseed/ovasm/releases/download/v1.2.1/ovasm-v1.2.1-linux-x86_64.sif
curl -fsSLO https://github.com/forageseed/ovasm/releases/download/v1.2.1/ovasm-v1.2.1-linux-x86_64.sif.sha256
sha256sum -c ovasm-v1.2.1-linux-x86_64.sif.sha256

apptainer run --bind "$PWD:/work" ovasm-v1.2.1-linux-x86_64.sif \
  run auto -i /work/sample.hifi.fq.gz -G all -t 16 -o /work/result
```

Or pull from GHCR / build locally using `ovasm.def`:

```sh
apptainer pull ovasm-v1.2.1.sif docker://ghcr.io/forageseed/ovasm:v1.2.1

apptainer build --fakeroot --build-arg ovasm_binary=/absolute/path/to/ovasm \
  ovasm-v1.2.1-linux-x86_64.sif ovasm.def
```

## 4. Conda / Mamba

The cross-platform recipe lives at `packaging/conda-forge/recipes/ovasm/meta.yaml` in the main repository:

```sh
# Once merged on conda-forge:
conda install -c conda-forge ovasm
# or
mamba install -c conda-forge ovasm

# Local recipe build today:
conda build packaging/conda-forge/recipes/ovasm
```

## 5. Build from Source (Rust 1.80+)

```sh
git clone https://github.com/forageseed/ovasm.git
cd ovasm
cargo install --path . --locked
ovasm --version
```

## 6. Mainland China / Restricted-GitHub Installation

When GitHub or Docker Hub (`docker.io`) is blocked or slow:

- **Conda TUNA / BFSU mirror (no GitHub needed once merged on `conda-forge`):**
  ```sh
  conda install -c https://mirrors.tuna.tsinghua.edu.cn/anaconda/cloud/conda-forge ovasm
  # or BFSU:
  conda install -c https://mirrors.bfsu.edu.cn/anaconda/cloud/conda-forge ovasm
  ```
- **GHCR direct pull:** `docker pull ghcr.io/forageseed/ovasm:v1.2.1` or `apptainer pull ovasm-v1.2.1.sif docker://ghcr.io/forageseed/ovasm:v1.2.1`
- **Offline single-file copy:** download `ovasm-v1.2.1-linux-x86_64.tar.gz` or `ovasm-v1.2.1-linux-x86_64.sif` plus checksums on any connected machine, transfer via `scp`, and verify `sha256sum -c`.
- **Rust source build via `rsproxy.cn`:** set `RUSTUP_DIST_SERVER=https://rsproxy.cn`, `RUSTUP_UPDATE_ROOT=https://rsproxy.cn/rustup`, and point `[source.crates-io]` to `rsproxy-sparse` in `~/.cargo/config.toml`.
