# 常见问题

[English](FAQ) | [简体中文](zh-FAQ)

## 内置种子库是编译进程序的吗？需要另外下载吗？

**是的，全部已直接编译进单一可执行文件。** 所有植物/动物/真菌核苷酸种子、三界蛋白面板（`data/*.faa`）、NCBI 遗传密码表、核 rDNA 排杂参考与 `seeddb/full-eukaryota.ovseed` 均在编译时打入 `ovasm` 程序内部，拷贝单文件即可离线运行。只有针对特别冷门或需要自定义参考的物种时，才需通过 `-S` / `--seeds` 额外指定。

## 处理 >50 GB 超大 HiFi 文库怎么跑最快？

1. **优先使用 `bgzip` 压缩（`.bgz` 或 `bgzip` 产出的 `.fq.gz`）：** OVASM 对 BGZF 格式启用多核并行解压与校验；普通单成员 `.gz` 在首轮扫描受限于单流解压速度。
2. **保证缓存盘留足至少 20 GB 额外余量：** 磁盘预算允许时，OVASM 会自动将压缩后的 2-bit 序列与无损质量块落盘缓存，使输出阶段不必重新解压扫描原始文件。

## 支持哪些测序输入与模式？

- 不确定时直接用 **`ovasm run auto`**：自动识别 HiFi、ONT、长短混合、Illumina 短读段及 `modBAM`。
- 已明确数据类型时可用 **`run hifi`**（支持 FASTQ/FASTA/BAM/uBAM）、**`run ont`**（自动区分 R10/R9/CLR）、**`run hybrid`** 与 **`run short`**。
- 若读段已预先富集纯化为纯细胞器文库，加上 `--read-set target` 即可跳过招募直接组装。

## `decisive=false` 代表组装失败了吗？

不是。植物线粒体普遍存在重复介导的多构象共存，原始读段往往等概率支持多种异构体。OVASM 会在 `molecules.fasta` 给出一条代表展开构象，并在 `organelle.gfa` 中完整保留全部读段支撑连接与拷贝数；可通过 `evidence.json` 查看每处连接的支持读段数。

## 为什么跑完后中间文件不见了？

为避免占用数十 GB 磁盘，状态为 `complete` 或 `partial` 时 OVASM 默认自动删除本次记录的大体积招募中间文件（如 `recruit/numt_candidates.fastq`、各轮临时读段池等），并在 `summary.json` 的 `intermediates_removed` 列出。最终招募读段 `recruit/<organelle>.fastq` 与所有 FASTA/GFA/JSON 报告均永久保留；如需全部留存可加 `--keep-intermediates`。

## 遇到 `k_accepted: false` 怎么办？

说明 `1001 → 101` `k` 阶梯均未达到“代表分子覆盖图总长一半”的门槛，程序已保留最接近的一档结果。建议传入近缘物种种子（`-S`），用 Bandage 查看 `organelle.gfa` / `organelle.unresolved.gfa`，或启用 `--recruit both` / `--recover-mito-paths`。
