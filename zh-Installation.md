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

在集群节点从 GHCR 直接拉取为 `.sif`（运行时无需 root）：

```sh
apptainer pull ovasm-v1.2.1.sif docker://ghcr.io/forageseed/ovasm:v1.2.1

apptainer exec --bind "$PWD:/work" ovasm-v1.2.1.sif \
  ovasm run auto -i /work/sample.hifi.fq.gz -G all -t 16 -o /work/result
```

或使用仓库根目录 `ovasm.def` 与 Linux 二进制本地打包后传入无外网超算：

```sh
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
