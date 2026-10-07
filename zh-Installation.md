# 安装

[English](Installation) | [简体中文](zh-Installation)

ovasm 用 **Rust 1.80 或更高版本**从源码编译，暂时没有预编译的程序。三个系统的步骤一样：装 Rust、编译、
确保 `ovasm` 程序在 `PATH` 里。`cargo install --path .` 一步完成后两件事。

| 系统 | 我们是否测试过 |
|---|---|
| Linux | 是 |
| Windows | 是 |
| macOS | 否（步骤是 Rust 的标准做法） |

## Linux

```bash
# 1. 装 Rust。如果 `cargo --version` 已经能用就跳过。需要 gcc 之类的 C 编译器。
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh

# 2. 编译并安装到 ~/.cargo/bin
git clone https://github.com/forageseed/ovasm.git
cd ovasm
cargo install --path .

# 3. 检查。找不到命令的话先开一个新的终端。
ovasm --version
```

rustup 会让新开的终端把 `~/.cargo/bin` 放进 `PATH`。没有编译器？Debian/Ubuntu：`sudo apt install build-essential`；
Fedora：`sudo dnf install gcc`。

**放到别的地方**

```bash
cargo build --release
install -m 755 target/release/ovasm ~/.local/bin/                 # PATH 里已有的文件夹
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc           # 仅当这个文件夹还不在 PATH 里
```

**放进 conda 环境**（环境激活时程序就能被找到）

```bash
conda activate myenv
cp target/release/ovasm "$CONDA_PREFIX/bin/"
```

## macOS（我们没有测试过）

```bash
xcode-select --install                                              # C 工具链
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh      # Rust

git clone https://github.com/forageseed/ovasm.git
cd ovasm
cargo install --path .                                              # 安装到 ~/.cargo/bin
ovasm --version
```

装完 Rust 后开一个新的终端，`~/.cargo/bin` 才会在 `PATH` 里。想用别的文件夹：把 `target/release/ovasm` 复制过去，
再在 `~/.zshrc` 里把这个文件夹加进 `PATH`，比如 `export PATH="$HOME/tools:$PATH"`。
用 Homebrew 的话，`brew install rust` 可以代替 rustup。

## Windows（PowerShell）

1. 从 <https://rustup.rs> 安装 Rust（`rustup-init.exe`，默认 MSVC 工具链）。如果提示，
   就安装 **Microsoft C++ 生成工具**（工作负载选“使用 C++ 的桌面开发”）。
2. 编译并安装：

```powershell
git clone https://github.com/forageseed/ovasm.git
cd ovasm
cargo install --path .        # 安装为 %USERPROFILE%\.cargo\bin\ovasm.exe，rustup 已经把这个文件夹放进了 PATH
ovasm --version               # 在新开的 PowerShell 窗口里运行
```

**放在自己的文件夹**

```powershell
cargo build --release
New-Item -ItemType Directory -Force C:\Tools\ovasm | Out-Null
Copy-Item target\release\ovasm.exe C:\Tools\ovasm\
[Environment]::SetEnvironmentVariable("Path", "C:\Tools\ovasm;" + [Environment]::GetEnvironmentVariable("Path", "User"), "User")
# 再开一个新的 PowerShell 窗口，`ovasm --version` 就能用了
```

## 配合 OrganelleVerse 使用

OrganelleVerse 会在 `PATH` 里找 `ovasm`。如果放在别处，就在 `ORG_VERSE_OVASM_BIN` 里给出完整路径：

```bash
export ORG_VERSE_OVASM_BIN=$HOME/.cargo/bin/ovasm          # Linux / macOS：写进 ~/.bashrc 或 ~/.zshrc
```

```powershell
[Environment]::SetEnvironmentVariable("ORG_VERSE_OVASM_BIN", "$env:USERPROFILE\.cargo\bin\ovasm.exe", "User")   # Windows
```

然后在 Python 里：`ov.assembly.assemble(data, organelle="mitochondrion", method="ovasm")`。

## 更新和卸载

```bash
git pull
cargo install --path . --force      # 更新
cargo uninstall ovasm               # 卸载
```

## 常见问题

| 提示 | 怎么办 |
|---|---|
| `command not found: ovasm` / `'ovasm' is not recognized` | 开一个**新的**终端；确认放着 `ovasm` 的文件夹在 `PATH` 里（`echo $PATH`、`$env:Path`） |
| `linker 'cc' not found`（Linux） | 安装 C 编译器，见上 |
| `link.exe not found`（Windows） | 安装 Microsoft C++ 生成工具，再开一个新窗口 |
| `package requires rustc 1.80` | `rustup update` |
| 编译时下载不了依赖库 | cargo 第一次需要联网；在代理后面请设置 `HTTPS_PROXY` |
