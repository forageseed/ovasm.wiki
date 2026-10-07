# ovasm

**用测序数据组装植物线粒体和叶绿体基因组，给出的不只是一条序列，还有证据。**

[English](Home) | [简体中文](zh-Home)

ovasm 是一个小程序。你给它全基因组测序数据（HiFi、ONT、CLR 或 Illumina），它挑出细胞器 reads，建组装图，
数出支持每个连接点的 reads，再解出代表分子；reads 分不出结构时它会明说。程序内置了陆生植物种子库，
所以不需要参考文件。它是 [OrganelleVerse](https://github.com/forageseed/organelleverse) 的一部分。

![ovasm 流程](https://raw.githubusercontent.com/forageseed/ovasm/main/docs/workflow.svg)

## 从这里开始

| 我想…… | 页面 |
|---|---|
| 在 Linux、macOS 或 Windows 上安装，并放进 `PATH` | [安装](zh-Installation) |
| 拼出第一个基因组 | [快速上手](zh-Quick-start) |
| 看懂每个输出文件 | [输出文件](zh-Outputs) |
| 了解它用哪些种子，或用自己的种子 | [种子库](zh-Seed-library) |
| 完全不用参考序列来组装 | [无种子模式](zh-Seed-free-mode) |
| 看它和 Oatk、HiMT、PMAT 的比较 | [测评](zh-Benchmarks) |
| 解决问题 | [常见问题](zh-FAQ) |

## 一分钟上手

```bash
git clone https://github.com/forageseed/ovasm.git && cd ovasm
cargo install --path .
ovasm run --reads sample.hifi.fastq.gz --organelle both --out out/ --threads 8
```

用结果之前，先看 `out/mitochondrion/summary.json` 和 `out/plastid/summary.json`。
