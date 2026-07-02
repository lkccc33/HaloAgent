# GOAL: 固定硫化物体系的卤化物/卤氧化物界面稳定化候选物发现项目

## 1. 项目总目标

本项目面向硫化物全固态电池优化，固定硫化物固态电解质体系，利用已下载的 300+ 篇硫化物-卤化物-卤氧化物高质量论文 PDF，构建一个可追溯、可复现、面向界面稳定性的结构化数据库，并进一步通过可得性描述符、降维图、聚类和候选空间投影，指向性筛选最有潜力的卤化物/卤氧化物界面材料。

核心目标不是发现最高本征离子电导率的固态电解质，而是回答：

```text
对于固定硫化物固态电解质，哪些卤化物/卤氧化物最适合作为 interlayer、coating、additive 或 buffer layer 来降低界面阻抗、抑制界面反应并提高硫化物全固态电池稳定性？
```

## 2. 科学假设

### H1：卤化物/卤氧化物界面稳定化假设

某些卤化物或卤氧化物虽然不一定拥有最高本征离子电导率，但可能因更高氧化稳定性、更合适的阴离子化学和更低界面反应倾向，成为硫化物电解质与正极之间的有效稳定化界面材料。

### H2：可得性描述符足以完成第一轮候选物筛选

在第一阶段，不依赖新 DFT 计算，仅使用文献抽取字段、元素属性、离子半径、电负性、组成比例、处理方式和 Materials Project 已有无机盐信息，即可构建具有筛选能力的描述符体系。

### H3：降维图可以从解释工具升级为候选物导航图

UMAP/HDBSCAN 不应只用于解释已有文献 cluster，还应与 Materials Project 或自建无机盐候选空间联用，将未充分报道的候选卤化物/卤氧化物投影到成功/失败区域附近，从而指向性引导实验化学工作者。

### H4：pilot set 是抽取质量的关键

10-20 篇人工标注 pilot set 不仅用于计算 Precision/Recall/F1，也应作为 LLM 抽取稳定性与界面字段的 few-shot 模板，提升抽取一致性。

## 3. 体系定义

### 3.1 固定硫化物体系

优先考虑：

- LGPS-type：Li10GeP2S12 及相关衍生物；
- LPS：Li2S-P2S5、Li7P3S11、Li3PS4；
- Argyrodite：Li6PS5Cl、Li6PS5Br、Li6PS5I 及掺杂体系；
- 复合正极中常用硫化物 SE。

### 3.2 变量候选体系

候选材料来自：

- 卤化物：Li3InCl6、Li3YCl6、Li3ScCl6、Li3ErCl6、Li2ZrCl6 等；
- 混合卤化物：Cl/Br/I 混合体系；
- 卤氧化物：Li-M-O-Cl、Li-Ta-O-Cl、Li-Zr-O-Cl、Li-Al-O-Cl、Li-B-O-Cl、Li-Si-O-Cl 等；
- 文献中作为 coating/interlayer/additive/buffer 或独立电解质出现、但可迁移为硫化物界面材料的无机盐；
- 从 Materials Project 或自建候选池中筛选出的邻近候选物。

## 4. 技术路线

```text
300+ PDF 文献库
  -> PDF 稳定解析与必要 OCR fallback
  -> 语料库后处理与分类
  -> 10-20 篇 pilot set 人工标注
  -> 聚焦稳定性/界面的 LLM 抽取
  -> 同 schema 二次自验证
  -> verified interface database
  -> 可得性描述符构建
  -> 文献数据 UMAP/HDBSCAN
  -> MP/无机盐候选空间投影
  -> 成功区域邻近搜索与候选物筛选
  -> candidate cards
  -> 验证计划与论文级输出
```

## 5. 任务拆分

### Task 1：PDF 稳定解析与必要 OCR fallback

目标：用最小工具组合将不同出版商、单列/双列、正文/图注/表格/SI 格式的 PDF 转为结构化 source blocks，避免在 PDF 工具选择上过度消耗时间。

输出：

- `data/parsed/blocks.jsonl`
- `data/parsed/tables.jsonl`
- `data/parsed/captions.jsonl`
- `data/parsed/source_map.jsonl`

算法/工具：

- `PyMuPDF` 作为主解析工具；
- `GROBID` 作为章节结构和 metadata 增强；
- `PaddleOCR PP-Structure` 仅作为扫描页、图片型表格或解析失败页的 fallback；
- `pdfplumber` 或 `Camelot` 仅在关键数据位于规则表格时局部使用。

预期：

- 90% 以上论文可获得可读正文 blocks；
- 图注和表格至少建立可追溯 source anchor；
- 抽取失败或低质量 PDF 被标记；
- 不进行大规模 PDF parser benchmark。

### Task 2：语料库后处理与论文分类

目标：去重并判断论文是否包含稳定性/界面相关信息。

输出：

- `data/metadata/deduplicated_corpus.csv`
- `data/metadata/paper_classification.csv`

算法/工具：

- DOI/title fuzzy matching；
- regex formula/unit detection；
- LLM semantic classifier。

预期：

- 明确哪些论文进入抽取；
- 标记 sulfide、halide、oxyhalide、interface、composite cathode、review 等类型。

### Task 3：pilot set 人工标注与模板构建

目标：选择 10-20 篇代表性论文，人工标注稳定性和界面字段，形成 LLM 抽取模板。

输出：

- `data/annotations/pilot_gold_records.jsonl`
- `data/annotations/pilot_guidelines.md`
- `configs/extraction_schema.yaml`
- `configs/prompt_templates.yaml`

算法/工具：

- 人工专家标注；
- JSON schema；
- few-shot prompt template。

预期：

- 明确字段定义；
- 形成正例、负例、模糊例、表格例、图注例、SI 例；
- 支撑后续抽取准确率评估。

### Task 4：聚焦稳定性和界面的信息抽取

目标：只抽取与稳定性、界面、候选物角色和处理方式相关的字段。

输出：

- `data/extracted/raw_interface_records.jsonl`
- `data/extracted/field_coverage.csv`

算法/工具：

- LLM JSON schema extraction；
- pilot few-shot examples；
- section-aware chunking；
- regex prefilter；
- pymatgen Composition 合法性检查。

预期：

- 不盲目扩大字段；
- 对核心字段实现稳定结构化输出；
- 缺失信息用 `null` 表示。

### Task 5：同 schema 二次自验证

目标：对模块四抽取结果进行二次核验，不新增二次信息结构。

输出：

- `data/verified/verified_interface_records.parquet`
- `data/verified/rejected_fields.jsonl`
- `data/verified/precision_recall_f1.md`

算法/工具：

- LLM verifier；
- source block matching；
- field-level supported/unsupported/unclear 标记；
- Precision/Recall/F1。

预期：

- 核心字段 precision 目标：>85%，理想 >90%；
- unsupported 字段置空或 rejected；
- 最终结构表干净可用。

### Task 6：可得性描述符构建

目标：只构建不依赖新 DFT 的可得性描述符。

输出：

- `data/features/material_descriptors.parquet`
- `data/features/interface_role_descriptors.parquet`
- `data/features/feature_dictionary.md`

算法/工具：

- pymatgen；
- matminer；
- Shannon ionic radii；
- Pauling electronegativity；
- one-hot encoding；
- missing value strategy。

预期：

- 覆盖主要候选材料；
- 支持 UMAP/HDBSCAN；
- 证据质量仅用于 QC，不进入材料特征工程。

### Task 7：文献数据降维、聚类与规则提炼

目标：识别稳定界面相关区域和化学特征。

输出：

- `data/rankings/literature_clusters.csv`
- `outputs/figures/umap_literature_space.svg`
- `outputs/reports/cluster_interpretation.md`

算法/工具：

- PCA；
- UMAP：初始参数 `n_neighbors=15`, `min_dist=0.1`, `metric=euclidean`；
- HDBSCAN；
- K-Means/GMM baseline；
- Silhouette Score；
- Davies-Bouldin Index；
- enrichment analysis。

预期：

- 找到稳定/不稳定界面区域；
- 解释成功区域富集的元素、阴离子组合、处理方式和候选物角色。

### Task 8：MP/无机盐候选空间投影

目标：将 Materials Project 或自建无机盐候选池用同一描述符投影到文献降维空间。

输出：

- `data/features/mp_candidate_descriptors.parquet`
- `data/rankings/mp_projected_candidates.csv`
- `outputs/figures/umap_mp_projection.svg`

算法/工具：

- Materials Project 数据导出；
- 相同描述符计算；
- UMAP transform 或重训练对齐；
- k-nearest neighbors。

预期：

- 找到靠近文献成功区域且文献报道较少的候选物；
- 给出候选物指向性，而不是只做已有文献总结。

### Task 9：候选物筛选与 candidate cards

目标：输出明确候选物清单。

输出：

- `data/rankings/top_candidates.csv`
- `outputs/candidate_cards/*.md`
- `outputs/reports/design_rules_and_candidates.md`

算法/工具：

- distance-to-success；
- distance-from-failure；
- kNN；
- rule-based filters；
- novelty and feasibility filtering。

预期：

- 输出 5-10 个 top candidates；
- 输出 2-5 个 negative controls；
- 每个候选物明确 formula、host、role、推荐理由、风险和验证实验。

### Task 10：验证计划与论文输出

目标：设计最小实验或后续计算验证路线。

输出：

- `outputs/reports/validation_plan.md`
- `outputs/reports/manuscript_outline.md`

预期：

- top 3-5 候选物进入实验验证；
- negative controls 用于证明规则有效；
- 形成论文主线：数据库 -> 地图 -> 规则 -> 候选物 -> 验证。

## 6. 项目进度日期预期

以下时间表以 **2026-06-29** 为项目设计起点，并假设用户在 2026-07-01 前上传完整 PDF 包。如上传时间变化，后续阶段顺延。

| 阶段 | 时间 | 目标 | 里程碑 |
|---|---|---|---|
| Phase 0 | 2026-06-29 至 2026-07-01 | 项目文件、schema 草案、workflow 固化 | `GOAL.md`, `Agents.md`, `WORKFLOW_COMPARISON.md` 完成 |
| Phase 1 | 2026-07-02 至 2026-07-07 | PDF 主解析流程确认 | 用 5-10 篇样例确认 PyMuPDF 主流程与必要 fallback |
| Phase 2 | 2026-07-08 至 2026-07-14 | 10-20 篇 pilot set 人工标注 | 完成 gold records 和 few-shot template |
| Phase 3 | 2026-07-15 至 2026-07-21 | pilot extraction + self-verification | 核心字段 precision/recall/F1 初评估 |
| Phase 4 | 2026-07-22 至 2026-08-02 | 全语料抽取与验证 | 300+ PDF 形成 verified interface database |
| Phase 5 | 2026-08-03 至 2026-08-09 | 可得性描述符构建 | feature matrix 和 feature dictionary 完成 |
| Phase 6 | 2026-08-10 至 2026-08-16 | UMAP/HDBSCAN 与富集分析 | 稳定界面区域和初步规则完成 |
| Phase 7 | 2026-08-17 至 2026-08-23 | MP/无机盐候选空间投影 | MP candidates 映射到降维图 |
| Phase 8 | 2026-08-24 至 2026-08-30 | 候选物筛选与 candidate cards | top candidates + negative controls 完成 |
| Phase 9 | 2026-08-31 至 2026-09-13 | 验证计划与论文框架 | validation plan 和 manuscript outline 完成 |

## 7. 计划达到的预期

### 数据层预期

- 完成 300+ PDF 的结构化解析和 source map；
- 建立聚焦稳定性/界面的 verified database；
- 每条核心记录可追溯到 source block。

### 抽取质量预期

- 核心字段 precision >85%，理想 >90%；
- 对 candidate_role、stability_claim、interfacial_resistance、decomposition_products、processing_method 进行重点评估；
- 低置信记录不进入候选物排序。

### 模型与分析预期

- 构建可得性描述符体系；
- 生成文献 UMAP/HDBSCAN 稳定性地图；
- 识别稳定界面相关 cluster 和富集特征；
- 将 MP/无机盐候选池投影到同一化学空间。

### 候选物预期

- 输出 5-10 个最有潜力的卤化物/卤氧化物候选物；
- 输出 2-5 个 negative controls；
- 每个候选物都有明确推荐 host、推荐角色、关键描述符、邻近成功区域证据和验证实验建议。

### 论文级预期

形成以下论文主线：

```text
高质量 PDF 文献库
  -> source-grounded interface database
  -> 可得性描述符与稳定性地图
  -> 成功界面区域规则
  -> MP/无机盐空间候选物导航
  -> top candidates 与验证计划
```

潜在论文题目方向：

1. 基于文献知识图谱和降维地图的硫化物固态电池卤化物界面材料发现；
2. 面向硫化物界面稳定化的卤化物/卤氧化物候选物机器辅助筛选；
3. Source-grounded AI pipeline for map-guided halide/oxyhalide interface discovery in sulfide all-solid-state batteries。
