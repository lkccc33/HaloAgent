# PROJECT LOG: HaloAgent 固态电池文献智能抽取与候选物发现项目

## 2026-06-27：项目启动与参考论文解析

### 用户初始需求

用户上传 AutoSEE 论文 PDF，并要求：

- 完整阅读论文；
- 复现论文技术路线；
- 拆解为可执行科研流程；
- 将方法迁移到卤化物-硫化物全固态电池体系；
- 最终构建可支持论文级科研输出的 pipeline；
- 输出 `GOAL.md` 和 `Agents.md`；
- 在初步拆解后先停止确认，不一次性输出最终结果。

### 初步论文理解

确认参考论文的核心不是单纯发现 `LiTaB0.32O0.98Cl5`，而是提出 AutoSEE：

```text
文献 -> 自验证抽取 -> 高可信数据库 -> 特征工程 -> 无监督学习 -> 规则提炼 -> 实验验证
```

初步识别 AutoSEE 的核心规则：

```text
非平衡合成 + 高电荷密度框架离子 + 非晶相
  -> 高卤化物/卤氧化物离子电导率
```

### 用户确认与修正

用户确认技术路线总体合理，但强调：

- 已经设计 WOS 检索词并下载了 300+ 篇硫化物-卤化物-卤氧化物文献；
- 文献筛选更像是对已有语料库的后处理；
- 后续流程应是：自验证抽取 -> 特征工程 -> 无监督学习 -> 规则提炼 -> 实验验证；
- 研究目标不是泛化全固态电解质发现，而是硫化物固态电池优化；
- 应固定硫化物固态电解质，寻找符合要求的卤化物/卤氧化物电解质来实现硫化物稳定的界面工程。

### 输出文件

生成第一版：

- `GOAL.md`
- `Agents.md`

核心定位：固定硫化物 host，变量为卤化物/卤氧化物界面材料。

## 2026-06-27：多 Agent 必要性讨论

### 用户问题

用户提出疑问：

- 对 300 篇 PDF 和相对简单的材料寻优任务，是否真的有必要搭建多 Agent？
- 多 Agent 并发是否会效率不高？

### 讨论结论

形成共识：

- 不建议第一版搭建完整多 Agent 系统；
- 300 篇 PDF 更适合结构化 pipeline；
- 并发适合 PDF 解析和 chunk 抽取，不适合科研判断；
- 第一版应采用 Agent-Lite：主控程序 + 模块化 worker。

推荐架构：

```text
Main Research Controller
  -> Corpus Processor
  -> Extraction Worker
  -> Verification Worker
  -> Feature Builder
  -> Analysis Worker
  -> Report Generator
```

## 2026-06-27：参考论文 SI 加入与 workflow 对比文件生成

### 用户新增材料

用户上传 Supporting Information：`nz6c00020_si_001.pdf`。

### 从 SI 中提取的关键技术细节

AutoSEE 关键技术细节包括：

- 文本切块：3000 characters + 500 characters overlap；
- 自验证 prompt：判断 extracted value 是否被 source text 明确支持；
- 只保留 Yes 的结果；
- 评估指标：TP、FP、FN、Precision、Recall、F1；
- 描述符：charge density、ionic potential、average ionic radius、average electronegativity；
- 降维：PCA + UMAP；
- UMAP 参数：`n_neighbors=15`, `min_dist=0.1`, `metric=euclidean`；
- 聚类比较：K-Means、GMM、HDBSCAN；
- 指标：Silhouette Score、Davies-Bouldin Index；
- HDBSCAN 被选为首选聚类算法；
- 实验验证：LiTaBOCl 及 Si/Sn/Zr 对照，球磨、XRD、EIS。

### 输出文件

生成并后续转中文：

- `WORKFLOW_COMPARISON.md`

## 2026-06-28：WORKFLOW_COMPARISON.md 中文化

### 用户需求

用户要求将 `WORKFLOW_COMPARISON.md` 改为中文。

### 执行结果

将 `WORKFLOW_COMPARISON.md` 全文改写为中文版本，保留技术细节和模块对比结构。

## 2026-06-29：用户对 workflow 的关键修正

### 用户对模块二的修正

用户提醒：

- 语料库为高质量论文 PDF；
- 不同出版商论文排版不同，包括单列、双列；
- 希望使用更先进的 OCR 技术，而不是普通文本抽取。

对应修改：

- 将模块二从普通语料库后处理升级为“先进 OCR 与版面解析”；
- 推荐 GROBID、PyMuPDF、pdfplumber、PaddleOCR PP-Structure、LayoutParser、docTR、Nougat、Marker、MinerU、unstructured、Camelot/Tabula 等候选工具；
- 强调 reading order、表格、图注、source anchor。

### 用户对模块四的修正

用户提醒：

- 不希望盲目扩大抽取字段；
- 更希望聚焦稳定性能和界面字段；
- 10-20 篇人工标注 pilot set 不仅用于计算抽取准确率，还应给 LLM 一个提取信息的参照模板。

对应修改：

- 将抽取 schema 聚焦为 `interface_stability_record`；
- 核心字段集中在 sulfide host、halide/oxyhalide candidate、candidate role、processing、stability claim、interfacial resistance、decomposition products、characterization methods、cell/test condition；
- 明确 pilot set 用作 few-shot template 和 benchmark。

### 用户对模块五的修正

用户提醒：

- 原先提出的自验证协议太复杂；
- LLM 可能混淆，导致结构表不可用；
- 建议只对模块四提取的信息进行二次自验证，不创建区别于模块四的二次信息。

对应修改：

- 设计 Same-Schema Verification；
- verifier 不抽取新字段；
- unsupported 字段置空或 rejected；
- 保持最终表格结构干净稳定。

### 用户对特征工程的修正

用户提醒：

- 新增描述符要可得性好；
- 避免出现必须后续 DFT 才能获得的特征；
- 处理描述必须在信息抽取模块中提前设定；
- 证据质量描述符不必进入特征工程。

对应修改：

- 特征工程限定为可得性描述符；
- 不把新 DFT 反应能、界面能、迁移势垒作为第一版特征；
- 处理字段提前写入 extraction schema；
- 证据质量只用于 QC，不进入材料特征矩阵。

### 用户对模块十的修正

用户提醒：

- 规则提炼应进一步向前推进；
- 要联合降维图或从 Materials Project 导出的无机盐降维图，指向性引导化学工作者找到最有潜力候选物；
- 候选物指出是整篇文章重中之重。

对应修改：

- 增加 Map-Guided Candidate Discovery；
- 构建文献 UMAP/HDBSCAN 稳定区域；
- 导入 MP/无机盐候选空间；
- 使用同一可得性描述符投影候选物；
- 通过 distance-to-success、distance-from-failure、kNN、富集规则和可合成性过滤输出候选物。

### 用户对 RAG 的确认

用户赞同：

> RAG 应在 verified database 建好之后再做，不应替代结构化抽取。

对应修改：

- RAG 被放入 optional future module；
- 不作为 MVP 第一阶段核心。

## 2026-06-29：本轮输出文件

根据用户修正，更新/生成：

- `WORKFLOW_COMPARISON.md`
- `Agents.md`
- `GOAL.md`
- `PROJECT_LOG.md`

## 当前项目共识

### 系统架构共识

采用 Agent-Lite，不采用第一版重型多 Agent：

```text
Main Research Controller
  -> OCR and Corpus Processor
  -> Pilot Annotation and Template Builder
  -> Focused Extraction Worker
  -> Same-Schema Verification Worker
  -> Accessible Feature Builder
  -> Map-Guided Candidate Discovery Worker
  -> Report and Candidate-Card Generator
```

### 科学目标共识

```text
固定硫化物固态电解质，筛选卤化物/卤氧化物界面材料，
目标是稳定硫化物界面、降低界面阻抗、提升复合正极/界面层性能。
```

### 技术优先级共识

1. 高质量 OCR 和版面解析；
2. 10-20 篇 pilot set 人工标注；
3. 聚焦稳定性/界面的 schema 抽取；
4. 同 schema 二次自验证；
5. 可得性描述符；
6. UMAP/HDBSCAN 文献地图；
7. MP/无机盐候选空间投影；
8. 明确候选物和 negative controls；
9. RAG 后置。
