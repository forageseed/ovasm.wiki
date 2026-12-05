# 安装与容器

[English](Installation) | [简体中文](zh-Installation)

OVASM `1.2.1` 所有发行包均提供零外部运行时依赖的纯 Rust 二进制，**全部内置种子库与蛋白面板已直接编译进程序**，无需额外配置数据库、`htslib` 或 Python 环境。

## 1. 直接二进制安装（推荐）

### Linux x86_64（glibc ≥ 2.34）与 macOS（Apple Silicon / Intel）

```sh
curl -fsSL https://raw.githubusercontent.com/forageseed/ovasm/v1.2.1/scripts/install.sh | sh
export PATH="$HOME/.local/bin:$PATH"
ovasm --version
```

无外网服务器可下载压缩包与 `SHA256SUMS` 后离线校验安装，或解压后直接执行 `./bin/ovasm`：

```sh
sh scripts/install.sh --bin-dir /path/to/my/bin \
  --archive /path/to/ovasm-v1.2.1-linux-x86_64.tar.gz \
  --checksums /path/to/SHA256SUMS
```

### Windows x86_64

从 [GitHub Releases](https://github.com/forageseed/ovasm/releases/tag/v1.2.1) 下载 `ovasm-v1.2.1-windows-x86_64.zip`，完整解压后双击 `install.cmd` 并重开终端（也可直接运行 `bin\ovasm.exe`）。静态链接 CRT，免安装运行库。

## 2. Docker（GHCR 镜像）

```sh
docker pull ghcr.io/forageseed/ovasm:v1.2.1

docker run --rm --user "$(id -u):$(id -g)" \
  -v "$PWD:/work" ghcr.io/forageseed/ovasm:v1.2.1 \
  run auto -i /work/sample.hifi.fq.gz -G all -t 16 -o /work/result
```

## 3. Apptainer / Singularity（`.sif`）

可直接从 [GitHub Releases](https://github.com/forageseed/ovasm/releases/tag/v1.2.1) 下载预构建单文件 `.sif`（约 14 MB，已内置全部种子库）：

```sh
curl -fsSLO https://github.com/forageseed/ovasm/releases/download/v1.2.1/ovasm-v1.2.1-linux-x86_64.sif
curl -fsSLO https://github.com/forageseed/ovasm/releases/download/v1.2.1/ovasm-v1.2.1-linux-x86_64.sif.sha256
sha256sum -c ovasm-v1.2.1-linux-x86_64.sif.sha256

apptainer run --bind "$PWD:/work" ovasm-v1.2.1-linux-x86_64.sif \
  run auto -i /work/sample.hifi.fq.gz -G all -t 16 -o /work/result
```

也可直接从 GHCR 拉取转换或使用根目录 `ovasm.def` 本地打包：

```sh
apptainer pull ovasm-v1.2.1.sif docker://ghcr.io/forageseed/ovasm:v1.2.1

apptainer build --fakeroot --build-arg ovasm_binary=/absolute/path/to/ovasm \
  ovasm-v1.2.1-linux-x86_64.sif ovasm.def
```

## 4. Conda / Mamba

`conda-forge` 配方维护于仓库 `packaging/conda-forge/recipes/ovasm/meta.yaml`：

```sh
# 配方并入 conda-forge 后：
conda install -c conda-forge ovasm
# 或
mamba install -c conda-forge ovasm

# 现阶段本地构建配方：
conda build packaging/conda-forge/recipes/ovasm
```

## 5. 源码编译（Rust 1.80+）

```sh
git clone https://github.com/forageseed/ovasm.git
cd ovasm
cargo install --path . --locked
ovasm --version
```

## 6. 国内网络安装指南（GitHub / Docker Hub 访问不顺畅时）

国内高校与超算若直连 GitHub 不稳定、且直连 Docker Hub（`registry-1.docker.io`）通常超时，推荐使用以下经实测可用途径：

- **Conda 清华 / 北外源（`conda-forge` 并入后无需访问 GitHub）：**
  ```sh
  conda install -c https://mirrors.tuna.tsinghua.edu.cn/anaconda/cloud/conda-forge ovasm
  # 或北外源：
  conda install -c https://mirrors.bfsu.edu.cn/anaconda/cloud/conda-forge ovasm
  ```
- **GHCR 直连拉取：**
  `docker pull ghcr.io/forageseed/ovasm:v1.2.1` 或 `apptainer pull ovasm-v1.2.1.sif docker://ghcr.io/forageseed/ovasm:v1.2.1`
- **单文件离线传集群：** 本机下载 `ovasm-v1.2.1-linux-x86_64.tar.gz`（~12 MB）或 `ovasm-v1.2.1-linux-x86_64.sif`（~14 MB）及对应 `SHA256SUMS` / `.sif.sha256`，`scp` 上传后先 `sha256sum -c` 再使用；所有种子已编译内置。
- **源码编译 `rsproxy.cn` 镜像：** 设置 `RUSTUP_DIST_SERVER=https://rsproxy.cn`、`RUSTUP_UPDATE_ROOT=https://rsproxy.cn/rustup`，并在 `~/.cargo/config.toml` 将 `crates-io` 替换为 `rsproxy-sparse`。
