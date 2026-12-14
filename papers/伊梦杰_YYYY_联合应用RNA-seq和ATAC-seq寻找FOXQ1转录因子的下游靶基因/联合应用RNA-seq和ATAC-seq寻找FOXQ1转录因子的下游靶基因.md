# 联合应用RNA-seq和ATAC-seq寻找FOXQ1转录因子的下游靶基因

> 伊梦杰 ·  · 

[打开 PDF](origin.pdf)

## 一句话总结


## 方法
#### 1. ATAC-seq数据分析
1. 预处理
  1. 质量控制: fastQC
    1. 去除duplicate sequencs
    2. 去除blacklist reads
    3. 原始序列比对后去除重复序列和细胞器序列
2. 下游分析: BWA, Macs2, Homer, Deep tools进行参考序列比对分析, 差异结合位点检测, 特征峰注释
3. 代谢通路分析: KEGG——代谢通路数据库。Fisher计算代谢通路显著性水平(P<0.05),筛选出注释基因富集的显著性代谢通路

## 我的批注

## 待办

- [ ] 
