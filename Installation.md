# Installation

[English](Installation) | [简体中文](zh-Installation)

ovasm is built from source with **Rust 1.80 or newer**. There are no pre-built binaries yet. On every system the steps
are the same: install Rust, build, and make sure the `ovasm` program is on your `PATH`. `cargo install --path .` does
the last two together.

| System | Tested by us |
|---|---|
| Linux | yes |
| Windows | yes |
| macOS | no (the steps are the standard Rust ones) |

## Linux

```bash
# 1. Rust. Skip this if `cargo --version` already works. A C compiler such as gcc is needed.
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh

# 2. Build and install into ~/.cargo/bin
git clone https://github.com/forageseed/ovasm.git
cd ovasm
cargo install --path .

# 3. Check. Open a new shell first if the command is not found.
ovasm --version
```

rustup adds `~/.cargo/bin` to the `PATH` of new shells. No compiler? Debian/Ubuntu: `sudo apt install build-essential`;
Fedora: `sudo dnf install gcc`.

**Put it somewhere else**

```bash
cargo build --release
install -m 755 target/release/ovasm ~/.local/bin/                 # a folder that is on your PATH
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc           # only if that folder is not on it yet
```

**Into a conda environment** (the program is then found whenever the environment is active)

```bash
conda activate myenv
cp target/release/ovasm "$CONDA_PREFIX/bin/"
```

## macOS (not tested by us)

```bash
xcode-select --install                                              # C toolchain
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh      # Rust

git clone https://github.com/forageseed/ovasm.git
cd ovasm
cargo install --path .                                              # installs to ~/.cargo/bin
ovasm --version
```

Open a new terminal after installing Rust so that `~/.cargo/bin` is on your `PATH`. To use another folder, copy
`target/release/ovasm` there and add the folder to `PATH` in `~/.zshrc`, for example
`export PATH="$HOME/tools:$PATH"`. If you use Homebrew, `brew install rust` is an alternative to rustup.

## Windows (PowerShell)

1. Install Rust from <https://rustup.rs> (`rustup-init.exe`, default MSVC toolchain). If it asks, install the
   **Microsoft C++ Build Tools** (workload "Desktop development with C++").
2. Build and install:

```powershell
git clone https://github.com/forageseed/ovasm.git
cd ovasm
cargo install --path .        # installs %USERPROFILE%\.cargo\bin\ovasm.exe, a folder rustup already put on PATH
ovasm --version               # in a new PowerShell window
```

**Put it in a folder of your own**

```powershell
cargo build --release
New-Item -ItemType Directory -Force C:\Tools\ovasm | Out-Null
Copy-Item target\release\ovasm.exe C:\Tools\ovasm\
[Environment]::SetEnvironmentVariable("Path", "C:\Tools\ovasm;" + [Environment]::GetEnvironmentVariable("Path", "User"), "User")
# open a new PowerShell window; `ovasm --version` should now work
```

## Use it from OrganelleVerse

OrganelleVerse looks for `ovasm` on your `PATH`. If it is somewhere else, give the full path in
`ORG_VERSE_OVASM_BIN`:

```bash
export ORG_VERSE_OVASM_BIN=$HOME/.cargo/bin/ovasm          # Linux / macOS: put it in ~/.bashrc or ~/.zshrc
```

```powershell
[Environment]::SetEnvironmentVariable("ORG_VERSE_OVASM_BIN", "$env:USERPROFILE\.cargo\bin\ovasm.exe", "User")   # Windows
```

Then, in Python: `ov.assembly.assemble(data, organelle="mitochondrion", method="ovasm")`.

## Update and remove

```bash
git pull
cargo install --path . --force      # update
cargo uninstall ovasm               # remove
```

## Problems

| Message | What to do |
|---|---|
| `command not found: ovasm` / `'ovasm' is not recognized` | open a **new** terminal; check that the folder holding `ovasm` is on `PATH` (`echo $PATH`, `$env:Path`) |
| `linker 'cc' not found` (Linux) | install a C compiler, see above |
| `link.exe not found` (Windows) | install the Microsoft C++ Build Tools, then open a new window |
| `package requires rustc 1.80` | `rustup update` |
| the build cannot download crates | cargo needs internet access once; behind a proxy set `HTTPS_PROXY` |
