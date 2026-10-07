# 种子库

[English](Seed-library) | [简体中文](zh-Seed-library)

ovasm 靠把 reads 和**种子**基因组匹配，从全基因组数据里找出细胞器 reads。程序里编进了一个陆生植物细胞器基因组的内置库，
所以 `ovasm run` 不需要任何参考文件。

- **版本 `v20261007`**：16 个线粒体基因组（7.0 Mb）和 44 个叶绿体基因组（6.4 Mb），都是完整的 RefSeq（或 GenBank）记录。
  文件在仓库的 `seeddb/` 文件夹里，`manifest.json` 列出了每一条记录。
- **运行时怎么用它。** 没给 `--seeds` 的细胞器就用这个库；用到的种子会写到 `<out>/seeds/`，运行因此记录了确切用了什么。
  你给某个细胞器的种子只替换该细胞器的库。两个细胞器总是一起加种子（这样各自招各自的 reads）；
  `--single-seed` 让另一个细胞器不加种子，不建议这样做。
- **库里有拟南芥**（NC_037304.1 和 NC_000932.1）。所以拿拟南芥做测试时，种子就是它自己的基因组，不算盲测。
  水稻（*Oryza sativa*）和丹参（*Salvia miltiorrhiza*）仍然没有放进去，让它们的测试保持独立。
- **覆盖面故意很窄**：每个类群只有少数几个物种。物种太远时可能招到的 reads 很少（库里没有代表的类群，
  线粒体可能几乎招不到）。这时用 `--seeds` 给一个更近的基因组，或者用[无种子模式](zh-Seed-free-mode)。
  库里没有蕨类和石松类的线粒体；叶绿体里有蕨类和石松类。

## 用自己的种子

```bash
ovasm run --reads sample.hifi.fastq.gz --organelle both \
  --seeds mitochondrion=mt_close_relative.fasta --seeds plastid=pt_close_relative.fasta --out out/
```

重复写 `--seeds` 可以给多个文件。用 `--organelle mitochondrion` 或 `plastid` 时，只写一个路径就是给该细胞器加种子：
`--seeds mt.fasta`。对招募来说，一个近缘物种比整个库更好；用一个近缘物种时，还可以用 `--recruit-depth 150`
限制深度。用多物种库时不要设它。

## 库里有什么

**线粒体（16）**

| 登录号 | 物种 |
|---|---|
| NC_015099.1 | *Beta vulgaris* subsp. *maritima* |
| NC_008285.1 | *Brassica napus* |
| NC_010303.1 | *Cycas taitungensis* |
| NC_027976.1 | *Ginkgo biloba* |
| NC_020455.1 | *Glycine max* |
| NC_023337.1 | *Helianthus annuus* |
| NC_021152.1 | *Liriodendron tulipifera* |
| NC_037508.1 | *Marchantia polymorpha* subsp. *ruderalis* |
| NC_006581.1 | *Nicotiana tabacum* |
| NC_037468.1 | *Nymphaea colorata* |
| NC_007945.1 | *Physcomitrium patens* |
| NC_028096.1 | *Populus tremula* |
| NC_036024.1 | *Triticum aestivum* |
| NC_012119.1 | *Vitis vinifera* |
| NC_008332.1 | *Zea mays* subsp. *parviglumis* |
| NC_037304.1 | *Arabidopsis thaliana* |

**叶绿体（44）**：*Alsophila spinulosa*、*Amborella trichopoda*、*Angiopteris evecta*、*Cedrus deodara*、*Citrus sinensis*、
*Cryptomeria japonica*、*Cucumis sativus*、*Cycas taitungensis*、*Daucus carota*、*Ephedra equisetina*、*Equisetum arvense*、
*Eucalyptus globulus*、*Ginkgo biloba*、*Glycine max*、*Gnetum parvifolium*、*Gossypium hirsutum*、*Helianthus annuus*、
*Hordeum vulgare*、*Huperzia lucidula*、*Isoetes flaccida*、*Lactuca sativa*、*Lygodium japonicum*、*Marchantia paleacea*、
*Medicago truncatula*、*Myriopteris lindheimeri*、*Nicotiana tabacum*、*Nymphaea alba*、*Ophioglossum californicum*、
*Panax ginseng*、*Physcomitrium patens*、*Pinus thunbergii*、*Populus trichocarpa*、*Prunus persica*、*Psilotum nudum*、
*Sorghum bicolor*、*Spinacia oleracea*、*Taxus mairei*、*Theobroma cacao*、*Triticum aestivum*、*Vitis vinifera*、
*Welwitschia mirabilis*、*Zamia furfuracea*、*Zea mays*、*Arabidopsis thaliana*（NC_000932.1）。登录号见
`seeddb/manifest.json`。
