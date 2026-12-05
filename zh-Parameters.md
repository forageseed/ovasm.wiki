# 参数手册

[English](Parameters) | [简体中文](zh-Parameters)

> 任意子命令可执行 `ovasm <模块> <子命令> -h` 查看常用选项，或 `--help` 查看全部参数。注意：`run auto`、`run hifi`、`run short` 支持短选项 `-i`、`-G`、`-o`；而 `run ont` 与 `run hybrid` 需使用长选项 `--reads`（或 `--long` + `--short`）、`--organelle` 与 `--out`。

## 核心组装参数（`run`）

| 参数 | 适用子命令 | 含义与默认值 |
|---|---|---|
| `-i, --reads <FILE>...` | `auto`、`hifi`、`short`（`ont` 用 `--reads`） | 输入 FASTQ/FASTA（支持未压缩、`.gz`、`.bgz`）或 BAM/uBAM；可多文件空格传入或重复传参 |
| `--long`、`--short` | `auto`、`hybrid` | 混合模式分别指定长读段与双端短读段 |
| `-o, --out <DIR>` | 全部（`ont`/`hybrid` 用 `--out`） | 输出根目录，生成 `result.json`、`summary.json` 及细胞器子目录 |
| `-G, --organelle <TARGET>` | 全部（`ont`/`hybrid` 用 `--organelle`） | 目标细胞器：`mitochondrion`（`mt`，`hifi`/`short` 默认）、`plastid`（`pt`）或 `both`（`all`） |
| `-x, --lineage <LINEAGE>` | 全部 | 内置种子与蛋白谱系：`landplants`（`0`）、`metazoa`（`1`）、`fungi`（`2`）、`chlorophyta`、`rhodophyta`、`stramenopiles`、`alveolata`、`amoebozoa_other`（`run auto` 默认 `auto`，其余默认 `landplants`） |
| `-S, --seeds <SPEC>` | 全部（`ont`/`hybrid` 用 `--seeds`） | 自定义种子 FASTA（`mt=PATH` / `pt=PATH`，单目标可直传 `PATH`）；覆盖内置对应细胞器种子 |
| `-t, --threads <N>` | 全部（`hifi`/`short` 兼容 `-T`） | 线程数（默认使用全部逻辑 CPU 核心） |
| `-g, --genome-size <SIZE>` | `hifi`、`short` | 核基因组单套折叠大小（`k`/`m`/`g`，如 `1.26g`），辅助深度门控 |
| `--nuclear-depth <FLOAT>` | `hifi`、`short` | 手动指定核主峰深度（多倍体或高重复核基因组推荐指定） |
| `-P, --protein-seeds` / `--no-protein-seeds` | `hifi` | 是否优先从样本自身读段提取蛋白种子（HiFi WGS 默认启用，未命中回退内置种子库） |
| `--read-set <MODE>` | `auto`、`hifi`、`short`、`ont`、`hybrid` | `whole-genome`（默认全基因组招募）或 `target`（已富集的目标细胞器读段直接组装） |
| `--mode <MODE>` | 全部 | `fast`（默认，单次组装+图证据）或 `standard`（增加降采样重复检验连接复现率） |
| `--resolve-pooled-haplotypes` | `hifi`、`short`、`ont`、`hybrid` | 利用原始长读段在混池或异质性相位块内求解自洽单倍型 |
| `-p, --sample <NAME>` | 全部 | 输出 GFA 片段名与 PanSN 路径中的样本名（默认 `sample`） |
| `--keep-intermediates` | `hifi`、`short` | 保留招募大体积中间文件；默认在 `complete`/`partial` 后自动清理 |
| `--json` | `hifi`、`short` | 运行结束时将 `result.json` 摘要输出到标准输出 |

## 缓存与 ONT 纠错参数

| 参数 | 适用子命令 | 说明 |
|---|---|---|
| `--ram-cache-gb <GiB>` | `hifi` | 允许序列与质量缓存占用内存上限（默认 `0`：磁盘至少留有 20 GB 余量时优先落盘缓存） |
| `--no-recruit-cache` | `hifi`、`short` | 禁用读取缓存，全程直接从原始输入文件流式扫描 |
| `--placeholder-qualities` | `hifi` | 回放阶段省略原始质量分（改用 `*`），大幅降低磁盘/内存开销 |
| `--keep-recruit-qualities` | `hifi` | 在输出招募读段中保留原始 FASTQ 质量分 |
| `--chemistry <CHEM>` / `--r10` | `ont`、`hybrid` | ONT 纠错策略：`auto`（R10 FASTQ 自动相位重叠纠错；R9/CLR 用 `k=17,25` dBG）、`r10` 或 `legacy` |
| `--recruit-rounds <N>` | `ont`、`hybrid` | 长读段招募最大轮数（默认 ONT 2 轮、CLR 5 轮） |
| `--recruit-max-bases <BYTES>` | `hifi`、`ont`、`hybrid` | 单个细胞器进入纠错/组装阶段的碱基总量上限 |

## 甲基化与 `.ovseed` 跨界参数

| 参数 | 适用子命令 | 说明 |
|---|---|---|
| `--methylation` | `hifi`、`ont`、`hybrid` | 读取 BAM `MM`/`ML` 标签，产出 `methylation.{bed,json}` 并为 GFA 片段写修饰标签 |
| `--methylation-bam <BAM>...` | `hifi`、`ont`、`hybrid` | 主输入为 FASTQ/FASTA 时，额外传入同一样本 `modBAM` |
| `--max-read-methylation <FLOAT>` | `hifi`、`ont`、`hybrid` | 剔除单读段 CpG `5mC` 比例高于此阈值的读段（如 `0.40`），过滤高甲基化核插入 |
| `--no-methylation` | `auto` | 禁用对 `modBAM` 的默认自动甲基化分析与过滤 |
| `--ovseed <FILE>` | `auto`、`hifi`、`ont`、`hybrid`、`short` | 指定外部 `.ovseed` 标记包（不传时使用编译内置的 `full-eukaryota.ovseed`） |
| `--ovseed-compete-kingdoms` | `hifi`、`ont`、`hybrid`、`short` | 在原读段上同时竞争真核多界与细菌诱饵面板，拦截跨界/细菌污染 |

## 泛基因组参数（`pan`）

详见 [物种泛图](zh-Pangenome)。
