# 无种子与蛋白自播种模式

[English](Seed-free-mode) | [简体中文](zh-Seed-free-mode)

当待测物种在[内置种子库](zh-Seed-library)中缺少近缘核酸参考时，OVASM 可在 PacBio HiFi 全基因组文库上直接基于读段自身深度簇与六框 BLOSUM62 保守蛋白锚点完成无核酸参考的细胞器招募。

## 1. 默认蛋白自播种（`-P` / `--protein-seeds`）

`ovasm run hifi` 全基因组模式下**全谱系默认开启**：

1. 构建有界 k-mer 深度草图，确定核基因组主峰深度门控；
2. 抽样高深度细胞器候选读段，结合对应遗传密码表与内置蛋白面板执行六框翻译比对（附带反转序列假阳性对照校验）；
3. 将选出的样本原生种子写入 `<out>/protein-seeds/` 参与竞争招募；仅当某个细胞器未找到置信簇时才回退至 `-x` 内置核苷酸种子库。

如需严格仅用核苷酸种子（跳过蛋白自播种），可加 `--no-protein-seeds`。

## 2. 完全无种子深度簇发现（`--recruit discover | both`）

```sh
ovasm run hifi -i sample.hifi.fq.gz -G all --recruit discover -t 16 -o out_discover/
```

| 取值 | 招募来源 | 适用场景 |
|---|---|---|
| `seeds`（默认，搭配 `-P`） | 样本自提取蛋白种子 + 内置/自定义 `--seeds` | 常规全基因组组装 |
| `discover` | 按深度聚类（`find discover`）+ 蛋白判别（`find classify`）得到的簇读段 | 远缘物种无近缘参考验证 |
| `both` | `seeds` 招募读段与 `discover` 目标簇读段去重合并 | 极端分裂线粒体补全或交叉验证 |

各步骤亦可分步调试查看：

```sh
ovasm find discover --reads sample.hifi.fq.gz --out discover --threads 16
ovasm find classify --reads discover/cluster_*.fastq --out classify.json
```
