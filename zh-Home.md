# OVASM 中文百科

**跨真核生物全谱系的证据分层细胞器基因组组装、碱基甲基化分析与物种泛基因组重建引擎。**

[English](Home) | [简体中文](zh-Home)

OVASM 是零外部运行时依赖的纯 Rust 单一可执行文件。**全部内置种子库、三界保守蛋白面板、`.ovseed` 标记包与核 rDNA 过滤库均已编译打入可执行文件内部**，安装后无需额外下载数据库即可离线运行，原生支持直接二进制、Docker、Apptainer `.sif`、Conda 与源码编译五种部署方式。

![OVASM 工作框架](https://raw.githubusercontent.com/forageseed/ovasm/main/docs/figures/fig1_ovasm_architecture.png)

## 文档导航

| 主题 | 页面 |
|---|---|
| 直接二进制、Docker、Apptainer `.sif`、Conda 与源码安装 | [安装与容器](zh-Installation) |
| `run auto`、HiFi、ONT、混合、Illumina、modBAM 与 `pan` 常用命令 | [快速上手](zh-Quick-start) |
| 全量核心参数含义、默认值与平台差异说明 | [参数手册](zh-Parameters) |
| `result.json`、`molecules.fasta`、`organelle.gfa` 与各输出文件详解 | [输出文件](zh-Outputs) |
| 编译内置的三界种子库、`.ovseed` 与自定义 `-S` 用法 | [内置种子库](zh-Seed-library) |
| 无参考蛋白自播种（`-P`）与深度簇无种子识别 | [无种子与蛋白自播种](zh-Seed-free-mode) |
| 原生 `modBAM` 甲基化分析与表观剔除 NUMT/NUPT | [甲基化与 NUMT 过滤](zh-Methylation) |
| 物种泛细胞器图谱构建、短读段个体重建与群体汇总 | [物种泛图](zh-Pangenome) |
| 常见问题（`decisive=false`、`k_accepted=false`、BGZF 提速、空间清理） | [常见问题](zh-FAQ) |
