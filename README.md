还有这个：


# 📊 R语言构建基线表（Table 1）——基于 `tableone` 包的系统教程

## 🧭 简介

在临床研究、社会科学、公共卫生等数据分析类文章中，通常会在结果部分的最前面展示一个表格，用以描述样本的**基本特征与组间差异**。这个表格即常被称为 **Table 1（基线表 / 描述性统计表）**。

Table 1 通常用于：

* 展示各变量的分布特征（均值、标准差、频数、百分比等）；
* 对比不同分组（如性别、疾病状态、干预组 vs 对照组）间变量的差异；
* 为后续模型分析提供样本概况与变量平衡性说明。

R语言提供了多个构建 Table 1 的工具包，其中以 **`tableone`** 最为经典，也有辅助包如 **`table1`**、**`compareGroups`** 等。本篇将系统介绍 `tableone` 的用法，并结合 NHANES 数据案例展示**加权与不加权的基线表绘制方法**。

---

## 🧩 一、准备工作

### 1. 安装与加载必要包

```r
install.packages(c("tableone", "survey", "compareGroups", "dplyr", "tidyverse", "haven"))
library(tableone)
library(survey)
library(compareGroups)
library(dplyr)
library(tidyverse)
library(haven)
```

---

## 🧮 二、示例数据与变量准备

本教程使用两种数据示例：

* 示例一：`Heart.csv`（心脏病数据）——演示基础用法；
* 示例二：`NHANES`（美国国家健康营养调查数据）——演示复杂设计与加权分析。

### 1. 导入数据

```r
Heart <- read.csv(file.choose())  # 选择本地 Heart.csv 文件
```

### 2. 转换分类变量类型（factor）

```r
for(i in c(3,4,7,8,10,12,14,15)){
  Heart[,i] <- factor(Heart[,i])
}
```

> 💡 **Tip**：分类变量（factor）在 Table 1 中会显示为各水平的频数与百分比，连续变量则显示均值和标准差。

---

## 📋 三、基础描述性统计表（总体样本）

### 1. 构建 Table 1

```r
table1 <- CreateTableOne(
  vars = colnames(Heart)[-1],  # 除ID外的所有变量
  factorVars = colnames(Heart)[c(3,4,7,8,10,12,14,15)],
  data = Heart,
  includeNA = TRUE
)
```

### 2. 打印结果

```r
print(table1, showAllLevels = TRUE)
```

输出结果将展示：

* 连续变量：均值 ± 标准差；
* 分类变量：各水平的样本数与百分比；
* 缺失值（若 includeNA=TRUE）。

---

## 🔍 四、分组描述与差异检验

通常我们希望基于某个变量（如疾病状态）比较不同组之间的差异。

```r
table2 <- CreateTableOne(
  vars = colnames(Heart)[-1],
  factorVars = colnames(Heart)[c(3,4,7,8,10,12,14,15)],
  data = Heart,
  strata = "AHD",  # 按AHD变量分组
  addOverall = TRUE  # 添加总体列
)

print(table2, showAllLevels = TRUE)
```

> 🧠 **说明**：
>
> * `strata`：分组变量；
> * `addOverall`：是否显示总体统计；
> * 输出结果中包含每组均值、频数及p值（但不显示检验统计量）。

---

## 💾 五、导出表格结果

可将结果保存为 CSV 文件，方便后续排版或导入 Word：

```r
write.csv(print(table1, showAllLevels = TRUE), "Table1.csv")
write.csv(print(table2, showAllLevels = TRUE), "Table2_byGroup.csv")
```

---

## 🧠 六、NHANES 案例：复杂抽样设计与加权 Table 1

### 1. 数据准备与重编码

使用 NHANES 清洗数据 `DATA_ALL.csv`（[下载链接](https://pan.baidu.com/s/1L7fjUz_Mn9FoFz7s24wnqA?pwd=cjrg) 提取码：cjrg）：

```r
mydata <- read.table("DATA_ALL.csv", header=TRUE, sep=",")
```

对变量进行重编码与分桶（部分示例）：

```r
mydata$gender <- factor(mydata$gender, levels=c(1,2), labels=c("Boys","Girls"))
mydata$race <- factor(mydata$race, levels=c(3,1,2,4,5),
                      labels=c("Non–Hispanic White","Mexican American","Other Race","Non–Hispanic Black","Other Race"))
mydata$n_pir <- cut(mydata$pir, breaks=c(-0.01,1,5),
                    labels=c("Below poverty level","Above poverty level"), right=TRUE)
```

---

### 2. 加权设计对象（Survey Design）

NHANES 属于复杂抽样数据，需引入抽样权重、分层与PSU信息：

```r
mydatasvy <- svydesign(
  data = mydata,
  ids =  ~ psu,
  strata =  ~ strata,
  weights =  ~ wtsb2yr,
  nest = TRUE
)
```

---

### 3. 绘制加权 Table 1

```r
allVars <- c("cycle", "gender", "age", "race", 
             "sample.collection.period", "BMI", 
             "cotinine.category", "blood.collection.time", "n_age", "n_pir")
fvars <- c("cycle", "gender","race", 
           "sample.collection.period","cotinine.category", 
           "blood.collection.time","n_pir")

Svytab1 <- svyCreateTableOne(vars = allVars, strata = "n_age", data = mydatasvy, factorVars = fvars)
print(Svytab1, showAllLevels = TRUE)
```

---

### 4. 不加权版本（compareGroups 包）

```r
tab <- descrTable(~ age+BMI+cycle + race+ sample.collection.period + cotinine.category + blood.collection.time + n_pir, data = mydata)
tab1 <- descrTable(gender ~ age+BMI+cycle + race+ sample.collection.period + cotinine.category + blood.collection.time + n_pir, data = mydata)
export2word(tab1, file='table1_gender.docx')
```

---

## 🧾 七、结果导出与排版建议

* **表格导出格式**：CSV / Word (`export2word`)；
* **推荐结构**：

  1. 总体样本统计；
  2. 按主要分组变量（如性别、疾病状态）对比；
  3. 标注显著性水平（p < 0.05 / 0.01）。

> 💡 **排版技巧**：
>
> * 连续变量统一两位小数；
> * 分类变量显示百分比；
> * 适当调整列宽、合并单元格；
> * 对于学术论文，可参考《Epidemiology》《JAMA》等期刊格式。

---

## 📚 八、扩展阅读与参考文献

1. **NHANES 官网**: [https://wwwn.cdc.gov/nchs/nhanes/](https://wwwn.cdc.gov/nchs/nhanes/)
2. **PubMed 复现论文**: [Environmental chemical exposure and sex hormones in children (2022)](https://pubmed.ncbi.nlm.nih.gov/35114227/)
3. R Documentation: [`tableone` CRAN Manual](https://cran.r-project.org/web/packages/tableone/index.html)

---

## 🧾 术语表（Glossary）

| 术语                | 含义                      |
| ----------------- | ----------------------- |
| Table 1           | 论文中描述样本特征的首个表格          |
| Factor 变量         | 分类变量（如性别、种族）            |
| Continuous 变量     | 连续变量（如年龄、BMI）           |
| strata            | 分组变量，用于比较不同组间特征         |
| survey design     | 复杂抽样设计结构（权重、分层、PSU）     |
| svyCreateTableOne | `tableone` 中用于加权样本分析的函数 |

---

## 🧭 小结

* `tableone` 包可快速生成分组或总体描述性统计表；
* 可结合 `survey` 实现加权设计；
* 对于论文撰写，推荐输出至 CSV/Word 后美化；
* 若需自动生成可视化表格，可进一步使用 `gtsummary`、`furniture` 等包扩展。

