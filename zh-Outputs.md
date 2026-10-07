# 输出文件

[English](Outputs) | [简体中文](zh-Outputs)

`ovasm run --out out/` 为每个细胞器写一个文件夹（`out/mitochondrion/`、`out/plastid/`）；只拼一个细胞器时直接写进
`out/`。旁边还有：`out/summary.json`（整次运行）、`out/seeds/`（用到的种子和它们的 manifest）和 `out/recruit/`
（招募到的 reads 和招募报告）。

## 每个细胞器

| 文件 | 内容 |
|---|---|
| `assembly.gfa` | GFA 格式的组装图。片段（`S` 行）带深度（`dp:f`），连接（`L` 行）带重叠 |
| `assembly.json` | 图的摘要，和 `assembly.gfa` 写在一起 |
| `evidence.json` | 每个连接有多少 reads 支持；每个分叉处走少数路径的 reads 占多少；哪些片段是重复，以及 reads 如何跨过重复配对 |
| `molecules.fasta` | 代表分子，沿 reads 支持的路径解开得到。表头里有 `circular=true/false`、`length` 和片段的 `path`，比如 `>linear circular=true length=367808 path=u0+,u5-,u1-,...` |
| `linearization.json` | 代表序列是怎么选的，reads 能不能把它单独选出来（`decisive`） |
| `organelle.gfa`、`organelle.json` | 同一张图，写成统一的 OV-GFA 格式：平端连接、片段名为 `样本.片段`、PanSN 路径。`ovasm pan` 合并的就是它 |
| `summary.json` | 一个文件里的运行摘要，见下 |
| `molecules.partial.fasta` | 只在有部分路径时才有：没有分子能解释、但 reads 仍然连起来的路径（`complete=false`）。它们**不是分子**，也不计入分子数 |
| `assembly.filtered.gfa`、`components.json` | 只在 `--recruit discover` 或 `both` 时有：去掉不属于目标细胞器的部分之后的图，以及每个部分留下或删掉的原因 |

## `summary.json`

| 字段 | 含义 |
|---|---|
| `backend` | `ovasm` |
| `k`、`k_accepted`、`k_tried` | 用的 k；是否被接受（分子能解释至少一半的图）；试过的每个 k，以及分子数和被解释的比例 |
| `lengths`、`circular` | 分子长度（bp）；每个是否成环 |
| `links` | 图里的连接数 |
| `decisive` | reads 能不能确定唯一的结构 |
| `elapsed_seconds` | 这个阶段的耗时 |
| `files` | 上面这些文件的路径 |

## 怎么读结果

- `circular=true`，并且有一个长度大致符合预期的分子，是常见的好结果。
- `decisive=false` 对植物线粒体很正常：reads 同时符合重复序列的几种排列。代表分子是其中一种；
  `evidence.json` 能看出哪些连接点支持得好。
- `k_accepted=false` 表示没有哪个 k 的分子能解释一半的图。看看 `k_tried`，并考虑用更近的种子（`--seeds`）或更多数据。
- 预期是一个环的基因组却得到多个分子，通常是招到的 reads 里有缺口，不是真的断开。
