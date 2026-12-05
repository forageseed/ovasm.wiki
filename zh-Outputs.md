# 输出文件

[English](Outputs) | [简体中文](zh-Outputs)

每次 `ovasm run` 都会在输出根目录生成 `result.json`（固定结构 `ovasm.result.v1`）与 `summary.json`。使用 `-G all` / `--organelle both` 时，线粒体与叶绿体结果分别放在 `<out>/mitochondrion/` 与 `<out>/plastid/` 下。

## 根目录文件

| 文件 | 说明 |
|---|---|
| `result.json` | 结构化汇总回执：运行状态 `status`（`complete`、`partial`、`no_molecule`、`failed`）、分子数/长度/成环标记、产物路径、告警、墙钟耗时与峰值内存 |
| `summary.json` | 完整执行溯源：`k` 阶梯尝试记录、`k_accepted`、核峰深度门控参数、`intermediates_removed` 自动清理清单 |
| `auto-dispatch.json` | `ovasm run auto` 专属：记录平台探测、`.ovseed` 谱系打分、modBAM 探测结果及最终转发的子命令参数 |

## 细胞器子目录文件

| 文件 | 说明 |
|---|---|
| `molecules.fasta` | 代表性组装分子（环状陆生植物叶绿体自动规范为标准 `LSC-IRb-SSC-IRa` 四分体定向） |
| `organelle.gfa` | 统一 OV-GFA v1 组装图：保留原始读段支撑的替代重组构象、拷贝深度（`dp:f:`）与可选甲基化片段标签（`MC:f:`、`MP:i:`、`MD:f:`、`MA:f:`） |
| `organelle.unresolved.gfa` | 复杂基因组中未能唯一归位的重复/低深度候选片段附属图（存在时生成） |
| `evidence.json` | 组装图每条连接的原始长/短读段跨接计数与拷贝数自洽校验结果 |
| `assessment.json` | 组装自评估：环化状态、保守基因覆盖清单、`decisive` 标记与图结构复杂度 |
| `recruit/<organelle>.fastq` | 保留的最终招募细胞器读段（自动清理后仍保留） |
| `methylation.bed` | 逐位点 `CG`、`CHG`、`CHH` 5mC 与 `6mA` 修饰统计表（启用 `--methylation` 时输出） |
| `reads.methylation.tsv` | 逐条读段 CpG 甲基化比例与表观 NUMT/NUPT 过滤判定明细 |
| `methylation.json` | 全细胞器修饰总览与自适应 CpG 过滤阈值记录 |

## 大体积中间文件自动清理

当运行状态为 `complete` 或 `partial` 时，OVASM 会自动删除本次运行记录的招募大体积中间文件（包括 `recruit/numt_candidates.fastq`、`recruit/source_candidates/` 读段池及各轮招募临时文件，大库可节省数十 GB 空间），并在 `summary.json` 的 `intermediates_removed` 字段记录清理明细。最终招募读段 `recruit/<organelle>.fastq`、所有 FASTA/GFA/JSON 报告均保留；传入 `--keep-intermediates` 可关闭自动清理（`failed` 与 `no_molecule` 默认保留全部文件以便排查）。
