# 引用

## 方法论文

使用本网站或本地软件开展研究时，请引用以下论文，并注明所用的软件版本。

Yang X, Liu G, Zou X, Liu Y, Wu X, Chang Y, Liu L, Xia X, Feng Y. [A high-resolution nested PCR assay for genotyping *Orientia tsutsugamushi* based on a defined 700 bp segment of the TSA56 gene](<https://www.ijidonline.com/article/S1201-9712(26)00694-6/fulltext>). *International Journal of Infectious Diseases*. 2026;171:109059.

[DOI 10.1016/j.ijid.2026.109059](https://doi.org/10.1016/j.ijid.2026.109059) · [PubMed](https://pubmed.ncbi.nlm.nih.gov/42612784/)

## 软件引用

[CITATION.cff](../../CITATION.cff) 中的首选引用为上述论文。单独引用软件时，请使用文件顶层的软件名称、贡献者和发布信息。

## Methods 建议文字

> TSA56 样本序列使用 MAFFT v7.525 的 `--add --keeplength` 加入整理后的 60 条参考序列比对。使用 IQ-TREE v3.0.1、TVM+F+R5 模型、1,000 次 ultrafast bootstrap、BNNI 优化和设备自适应线程进行最大似然系统发育推断。基因型根据参考锚定的树拓扑、分支支持度和系统发育距离证据判定；证据不明确的结果列为人工复核。

正式论文应按实际验证设计调整文字，并引用 MAFFT、IQ-TREE 和参考分型来源。

## Code Availability 建议文字

> 恙虫东方体 TSA56 系统发育分型软件、参考序列清单、容器配置、文档和测试可从 https://github.com/xiaoyaobujue/orientia-tsa56-phylogenetic-typing 获取（版本 1.1.0）。

论文应注明实际使用的软件版本，诊断或临床相关结论不得超出研究证据范围。
