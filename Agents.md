# Agents: Agent-Lite 科研 Pipeline 设计

## 1. 设计原则

当前项目不优先搭建重型多 Agent 自治系统，而采用 **Agent-Lite** 架构：一个主控流程 + 若干模块化 worker。

原因：

- 语料库规模约 300 篇 PDF，中等规模；
- 文献已由用户通过 WOS 检索并下载；
- 科学目标明确：固定硫化物固态电解质，寻找卤化物/卤氧化物界面稳定化材料；
- 当前瓶颈是 PDF 解析质量、稳定性/界面字段抽取质量、可得性描述符和候选物指向性，而不是多 Agent 并发自治。

## 2. 系统使命

将用户已下载的硫化物-卤化物-卤氧化物高质量论文 PDF 语料库，转化为一个 source-grounded 的结构化数据库，并进一步构建可得性描述符、降维图、聚类结果和候选物推荐清单。

核心问题：

```text
在固定硫化物固态电解质体系中，哪些卤化物/卤氧化物最有潜力作为 interlayer、coating、additive 或 buffer layer 来提升界面稳定性？
```

## 3. Agent-Lite 总体流程

```text
PDF Corpus
  -> PDF Parser and Corpus Processor
  -> Pilot Annotation and Template Builder
  -> Focused Extraction Worker
  -> Same-Schema Verification Worker
  -> Accessible Feature Builder
  -> Map-Guided Candidate Discovery Worker
  -> Report and Candidate-Card Generator
```

## 4. Main Research Controller

### 职责

- 调度整个 pipeline；
- 管理配置文件、输入输出路径和运行版本；
- 控制 human-in-the-loop 检查点；
- 确保数据 schema 一致；
- 记录每次运行的参数、模型版本、prompt 版本和输出文件；
- 决定是否进入全语料抽取、降维分析或候选物推荐阶段。

### 输入

- `configs/corpus.yaml`
- `configs/extraction_schema.yaml`
- `configs/material_taxonomy.yaml`
- `configs/target_sulfides.yaml`
- `configs/prompt_templates.yaml`
- 用户对研究目标和候选材料空间的约束。

### 输出

- `outputs/run_manifest.json`
- `outputs/pipeline_log.md`
- `outputs/stage_reports/*.md`
- 可复现运行记录。

### 工具

- Python CLI；
- pydantic / pandera schema 校验；
- Makefile、Snakemake 或轻量 Python orchestrator；
- git 或 DVC 做版本管理。

## 5. PDF Parser and Corpus Processor

### 职责

该 worker 负责高质量论文 PDF 的稳定解析和语料库后处理。这里不做大规模 OCR 工具比较，而采用轻量、可控、够用的解析策略：主解析器优先，OCR 仅作为失败页 fallback。

### 具体任务

- 用主解析器抽取 text-layer PDF 的文本块、坐标和页码；
- 简单识别单列/双列 reading order；
- 保留图注、表格候选区域和 supporting information anchor；
- 对扫描页、图片型表格或解析失败页使用 OCR fallback；
- DOI/title 去重；
- 按 paper role 和 material role 初步分类；
- 构建 source map 和 block anchor。

### 输入

- `data/raw_papers/*.pdf`
- WOS metadata，如有；
- 用户提供的材料体系词表。

### 输出

- `data/metadata/paper_inventory.csv`
- `data/metadata/deduplicated_corpus.csv`
- `data/parsed/blocks.jsonl`
- `data/parsed/tables.jsonl`
- `data/parsed/captions.jsonl`
- `data/parsed/source_map.jsonl`
- `data/metadata/paper_classification.csv`

### 工具选择

- 主工具：`PyMuPDF`，用于文本块、坐标、图片块、页码和 source anchor；
- 结构增强：`GROBID`，仅在需要标题、摘要、章节结构和参考文献边界时使用；
- OCR fallback：`PaddleOCR PP-Structure`，仅用于扫描页、图片型表格或解析失败页；
- 表格补充：`pdfplumber` 或 `Camelot` 只在关键稳定性/界面数据主要位于规则表格时局部使用。

### 不做的事

- 不在第一阶段系统测试大量 PDF 工具；
- 不把 `docTR`、`LayoutParser`、`Nougat`、`Marker`、`MinerU`、`unstructured` 纳入 MVP；
- 不追求通用 OCR benchmark，只检查解析结果是否足够支持稳定性/界面字段抽取。

### 与其他模块关系

- 为 Pilot Annotation 提供代表性 block；
- 为 Focused Extraction Worker 提供 source blocks；
- 为 Verification Worker 提供原始证据和 block anchors。

## 6. Pilot Annotation and Template Builder

### 职责

构建 10-20 篇人工标注 pilot set。该 pilot set 不仅用于计算抽取准确率，还作为 LLM 信息抽取的参照模板。

### 具体任务

- 选择覆盖不同出版商、单列/双列、正文/表格/SI、正例/负例/模糊例的论文；
- 人工标注稳定性和界面字段；
- 总结字段定义、常见表达和失败模式；
- 构造 1-3 个可放入 prompt 的 few-shot 示例；
- 形成 gold template。

### 输入

- `data/parsed/blocks.jsonl`
- `data/parsed/tables.jsonl`
- 代表性论文列表。

### 输出

- `data/annotations/pilot_gold_records.jsonl`
- `data/annotations/pilot_guidelines.md`
- `configs/prompt_templates.yaml`
- `configs/extraction_schema.yaml` 初版。

### 标注重点

- sulfide host；
- halide/oxyhalide candidate；
- candidate role；
- stability claim；
- interfacial resistance；
- impedance evolution；
- decomposition products；
- characterization method；
- test condition；
- processing method。

### 与其他模块关系

- 为 Extraction Worker 提供 few-shot 模板；
- 为 Verification Worker 提供 benchmark；
- 为 Main Controller 提供是否进入全语料抽取的依据。

## 7. Focused Extraction Worker

### 职责

该 worker 只抽取稳定性和界面相关字段，不盲目扩大为全材料数据库。

### 输入

- OCR/解析后的 source blocks；
- pilot few-shot 模板；
- `configs/extraction_schema.yaml`；
- 材料词表和硫化物 host 列表。

### 输出

- `data/extracted/raw_interface_records.jsonl`
- `data/extracted/extraction_errors.jsonl`
- `data/extracted/field_coverage.csv`

### 第一版核心 schema

```yaml
record_type: interface_stability_record
paper_info:
  paper_id:
  doi:
  title:
  year:
  source_block_ids:
material_system:
  sulfide_host:
  halide_or_oxyhalide_candidate:
  cathode_material:
  candidate_role:
processing:
  synthesis_or_preparation_method:
  mixing_or_coating_method:
  heat_treatment:
  stack_pressure:
stability_and_interface:
  reported_stability_claim:
  electrochemical_window_or_voltage_range:
  interfacial_resistance:
  impedance_evolution:
  decomposition_products:
  characterization_methods:
cell_or_test_condition:
  cell_type:
  current_density_or_c_rate:
  temperature:
  cycling_performance:
extraction_notes:
  missing_key_information:
  ambiguity_note:
```

### 工具

- 支持 JSON schema 输出的 LLM；
- few-shot prompt；
- 正则表达式做候选 chunk 预筛；
- `pymatgen.Composition` 做化学式解析和初步合法性检查；
- 表格解析器用于性能表。

### 约束

- 缺失信息输出 `null`；
- 不允许编造 DFT 反应能、迁移势垒等文献未报告信息；
- 优先抽取与稳定性、界面和候选物角色直接相关的信息。

## 8. Same-Schema Verification Worker

### 职责

对 Extraction Worker 输出的同一 schema 记录进行二次自验证。该 worker 不创建新的二次信息结构，不引入额外复杂关系表。

### 输入

- `data/extracted/raw_interface_records.jsonl`
- 原始 source blocks；
- source map；
- pilot gold records。

### 输出

- `data/verified/verified_interface_records.parquet`
- `data/verified/rejected_fields.jsonl`
- `data/verified/verification_report.md`
- `data/verified/precision_recall_f1.md`

### 验证逻辑

```text
raw JSON record
  + source blocks
  -> verifier LLM 使用同一 schema 检查
  -> unsupported 字段置为 null 或标记 rejected
  -> supported 字段保留 evidence_block_id
  -> 输出 verified JSON record
```

### 输出原则

- 字段结构与模块四保持一致；
- 对每个关键字段给出 supported / unsupported / unclear；
- 不抽取新字段；
- 不生成复杂二次关系；
- 结构表必须干净、稳定、可直接进入特征工程。

### 质量评价

- 基于 pilot set 计算 Precision、Recall、F1；
- 优先关注核心字段：candidate role、stability claim、interfacial resistance、decomposition products、processing method。

## 9. Accessible Feature Builder

### 职责

从 verified records 中生成可得性好的描述符。第一版不引入必须通过新 DFT 才能获得的特征，也不把证据质量作为材料特征。

### 输入

- `data/verified/verified_interface_records.parquet`
- 元素属性表；
- Shannon 半径；
- Pauling 电负性；
- 材料词表；
- 可选：Materials Project 导出的无机盐候选池。

### 输出

- `data/features/material_descriptors.parquet`
- `data/features/interface_role_descriptors.parquet`
- `data/features/mp_candidate_descriptors.parquet`
- `data/features/feature_dictionary.md`

### 描述符范围

组成/元素描述符：

- Li fraction；
- S/Cl/Br/I/O fraction；
- halogen fraction；
- oxygen fraction；
- average cation valence；
- average cation charge density；
- ionic potential；
- average ionic radius；
- radius mismatch；
- average electronegativity；
- electronegativity mismatch；
- anion type one-hot；
- high-charge-density cation flag；
- oxyhalide flag。

文献可得性能/界面描述符：

- candidate_role；
- reported stability label；
- interfacial resistance if reported；
- impedance trend；
- voltage upper limit；
- decomposition product count；
- characterization method count；
- cycling retention if reported；
- cathode type label；
- sulfide host family label。

处理描述符：

- synthesis_or_preparation_method；
- mixing_or_coating_method；
- heat_treatment；
- ball_milling flag；
- annealing flag；
- solution_processing flag；
- dry_mixing flag；
- coating flag；
- stack_pressure if reported。

### 不纳入第一版特征工程

- 证据质量描述符；
- 新 DFT 反应能；
- 界面能；
- 迁移势垒；
- 缺失严重的力学参数；
- 未经系统图像分析的形貌特征。

## 10. Map-Guided Candidate Discovery Worker

### 职责

这是项目的核心发现模块。它不仅解释已有文献，还要结合文献降维图和 MP/无机盐候选空间，指向性地提出最有潜力的候选物。

### 输入

- verified literature feature matrix；
- MP 或自建无机盐候选池；
- candidate descriptor matrix；
- 成功/失败稳定性标签；
- fixed sulfide host definitions。

### 输出

- `data/rankings/literature_clusters.csv`
- `data/rankings/mp_projected_candidates.csv`
- `data/rankings/top_candidates.csv`
- `outputs/candidate_cards/*.md`
- `outputs/figures/umap_literature_space.*`
- `outputs/figures/umap_mp_projection.*`
- `outputs/reports/design_rules_and_candidates.md`

### 算法

- PCA：初步方差结构分析；
- UMAP：文献数据和 MP 候选池降维；
- HDBSCAN：识别稳定界面 cluster；
- 富集分析：识别成功 cluster 中的元素、阴离子、处理方式和角色富集；
- k-nearest neighbors：在降维空间或标准化特征空间寻找接近成功 cluster 的候选；
- distance-to-success / distance-from-failure：候选物指向性评分；
- rule-based filters：去除明显不可合成、高风险或与目标 host 不匹配候选。

### 候选物输出要求

每个候选物必须包含：

- formula；
- 推荐 sulfide host；
- 推荐角色：interlayer/coating/additive/buffer；
- 与成功 cluster 的距离；
- 远离失败 cluster 的程度；
- 关键描述符；
- 推荐理由；
- 风险；
- 最小验证实验。

## 11. Report and Candidate-Card Generator

### 职责

生成面向科研决策和论文写作的输出。

### 输入

- verified records；
- feature matrices；
- clustering results；
- MP projection results；
- top candidates；
- design rules。

### 输出

- `outputs/reports/workflow_summary.md`
- `outputs/reports/design_rules_and_candidates.md`
- `outputs/reports/validation_plan.md`
- `outputs/candidate_cards/*.md`
- `outputs/tables/top_candidates.csv`
- `outputs/figures/*.svg`

### 输出内容

- 数据库规模和字段覆盖率；
- 抽取准确率；
- 降维图和 cluster 解释；
- 成功区域的化学特征；
- 明确候选物清单；
- negative controls；
- 实验验证优先级。

## 12. Optional Future Modules

### 12.1 RAG QA Module

在 verified database 完成后再建设。用途是 source-grounded 问答，不替代结构化抽取。

### 12.2 DFT Validation Module

作为后续扩展，而不是第一版特征工程依赖。可用于 top candidates 的反应能、稳定性或界面模型验证。

### 12.3 Experiment Planning Module

用于将 top candidates 转换成具体实验矩阵，包括正例、负例和外推候选。

## 13. Human-in-the-Loop 检查点

1. PDF 解析和必要 OCR fallback 质量检查；
2. 10-20 篇 pilot set 标注检查；
3. 抽取 schema 和 few-shot 模板确认；
4. pilot extraction 准确率检查；
5. 全语料抽取前确认；
6. 降维图和 cluster 解释确认；
7. MP 候选空间投影确认；
8. top candidates 和 negative controls 确认；
9. 验证计划确认。

## 14. 质量控制规则

- 每个核心字段必须有 source block anchor；
- 自验证不新增字段，只清洗模块四结果；
- unsupported 字段置空或 rejected；
- 第一版特征只使用可得性好的描述符；
- 证据质量只用于 QC，不进入材料特征工程；
- 候选推荐必须明确指出 formula、host、role、推荐理由和风险；
- RAG 只能在 verified database 之后建设。
