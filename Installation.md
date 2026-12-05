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

Pull from GHCR on HPC login nodes:

```sh
apptainer pull ovasm-v1.2.1.sif docker://ghcr.io/forageseed/ovasm:v1.2.1

apptainer exec --bind "$PWD:/work" ovasm-v1.2.1.sif \
  ovasm run auto -i /work/sample.hifi.fq.gz -G all -t 16 -o /work/result
```

Or build locally from a Linux release binary using `ovasm.def` in the repository root:

```sh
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
