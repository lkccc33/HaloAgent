# HaloAgent 对话有效信息归档

## 1. 项目定位

项目名称暂定为 **HaloAgent**。

本项目面向硫化物全固态电池优化，核心不是泛化发现所有固态电解质，而是：

```text
固定硫化物固态电解质体系
  -> 从卤化物/卤氧化物材料中寻找界面稳定化候选物
  -> 用于 interlayer / coating / additive / buffer layer
  -> 降低界面阻抗、抑制界面反应、提升复合正极或界面层稳定性
```

固定硫化物体系包括：

- LGPS-type：如 Li10GeP2S12 及衍生物；
- LPS：如 Li2S-P2S5、Li7P3S11、Li3PS4；
- Argyrodite：如 Li6PS5Cl、Li6PS5Br、Li6PS5I 及掺杂体系；
- 复合正极中实际使用的硫化物固态电解质。

变量候选体系包括：

- 卤化物：Li3InCl6、Li3YCl6、Li3ScCl6、Li3ErCl6、Li2ZrCl6 等；
- 混合卤化物：Cl/Br/I 混合体系；
- 卤氧化物：Li-M-O-Cl、Li-Ta-O-Cl、Li-Zr-O-Cl、Li-Al-O-Cl、Li-B-O-Cl、Li-Si-O-Cl 等；
- 文献中作为 coating、interlayer、additive、buffer 或独立电解质出现、但可迁移为硫化物界面材料的无机盐；
- 从 Materials Project 或自建候选池中筛选出的邻近候选物。

## 2. 参考论文与可迁移工作流

参考论文：

**AutoSEE: An Artificial Intelligence Agent for Automated Solid Electrolyte Exploration**  
ACS Energy Letters, 2026, 11, 3369-3376. DOI: `10.1021/acsenergylett.6c00020`

参考论文核心工作流：

```text
文献筛选
  -> 文本切块
  -> LLM 信息抽取
  -> 自验证
  -> 高可信结构化数据集
  -> 特征工程
  -> PCA/UMAP 降维
  -> HDBSCAN 聚类
  -> cluster 解释与富集分析
  -> 设计规则提炼
  -> 候选材料实验验证
  -> RAG 交互式问答
```

AutoSEE 的关键技术细节：

- 中心控制模型：`GPT-4o`；
- 抽取模型：`GPT-4o-mini`；
- 文本切块：3000 characters；
- chunk overlap：500 characters；
- 自验证：判断 extracted value 是否被 source text 明确支持，只保留 `Yes`；
- 评估指标：Precision、Recall、F1；
- 描述符：charge density、ionic potential、average ionic radius、average electronegativity 等；
- 降维：PCA + UMAP；
- UMAP 参数：`n_neighbors=15`、`min_dist=0.1`、`metric=euclidean`；
- 聚类比较：K-Means、GMM、HDBSCAN；
- 聚类评价：Silhouette Score、Davies-Bouldin Index；
- 参考工作选择 HDBSCAN，因为其适合非球形 cluster 和 outlier；
- 实验验证材料：LiTaB0.32O0.98Cl5，简称 LiTaBOCl；
- 参考论文规则：高电荷密度 + 非平衡合成 + 非晶相有利于高卤化物/卤氧化物离子电导率。

## 3. 本项目相对 AutoSEE 的关键改造

本项目不直接复刻 AutoSEE，而进行以下改造：

```text
AutoSEE：
  卤化物单体系，高电导率发现

HaloAgent：
  固定硫化物 host，寻找卤化物/卤氧化物界面稳定化候选物
```

关键变化：

- 文献筛选改为已有 300+ 篇 WOS PDF 的语料库后处理；
- 抽取目标从泛化材料属性改为稳定性与界面字段；
- 自验证改为同 schema 二次验证，不新增复杂二次结构；
- 特征工程只使用可得性好的描述符，不依赖新 DFT；
- 证据质量只用于 QC，不作为材料特征；
- 规则提炼必须进一步输出明确候选物；
- RAG 在 verified database 完成后再做，不替代结构化抽取。

## 4. 当前推荐系统架构：Agent-Lite

不建议第一版搭建重型多 Agent 系统。当前项目更适合 **Agent-Lite**：

```text
Main Research Controller
  -> PDF Parser and Corpus Processor
  -> Pilot Annotation and Template Builder
  -> Focused Extraction Worker
  -> Same-Schema Verification Worker
  -> Accessible Feature Builder
  -> Map-Guided Candidate Discovery Worker
  -> Report and Candidate-Card Generator
```

理由：

- 语料库规模约 300 篇 PDF，中等规模；
- 用户已完成 WOS 检索；
- 科学目标聚焦；
- 当前瓶颈是 PDF 解析、schema 抽取、验证质量、可得性描述符和候选物发现，而不是多 Agent 并发自治。

## 5. PDF 解析策略

用户提醒不要在 PDF 工具选择上浪费过多时间。最终策略收敛为：

```text
主解析：
  PyMuPDF

结构增强：
  GROBID

必要 fallback：
  PaddleOCR PP-Structure

局部表格补充：
  pdfplumber 或 Camelot
```

原则：

- 不做大规模 PDF parser benchmark；
- 只用 5-10 篇代表性 PDF 检查主流程是否够用；
- 不在 MVP 阶段系统测试 docTR、LayoutParser、Nougat、Marker、MinerU、unstructured；
- OCR 只用于扫描页、图片型表格或解析失败页；
- 评价目标不是通用 OCR 分数，而是是否支持稳定性/界面字段抽取。

## 6. 聚焦抽取 schema

第一版抽取不盲目扩大字段，只聚焦稳定性和界面字段。

核心 schema：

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

10-20 篇人工标注 pilot set 的作用：

- 计算抽取 Precision/Recall/F1；
- 作为 LLM few-shot 抽取模板；
- 覆盖正例、负例、模糊例、表格例、图注例、SI 例。

## 7. 自验证策略

采用 **Same-Schema Verification**：

```text
模块四 raw JSON record
  + 原始 source blocks
  -> verifier LLM 使用同一 schema 检查
  -> unsupported 字段置为 null 或 rejected
  -> 不新增复杂关系字段
```

原则：

- 不抽取新信息；
- 不改变字段体系；
- 不创建额外复杂关系表；
- 只做确认、删除、置空、置信度标记；
- 保持最终表格结构可控、干净、可用于后续分析。

## 8. 特征工程原则

只使用可得性好的描述符，优先来自：

- 文献抽取字段；
- 元素周期表属性；
- Shannon 半径；
- Pauling 电负性；
- pymatgen 可直接解析的组成信息；
- Materials Project 已存在的可导出无机盐信息。

不纳入第一版特征工程：

- 新 DFT 反应能；
- 界面能；
- 迁移势垒；
- 缺失严重的力学参数；
- 未经系统图像分析的形貌特征；
- 证据质量描述符。

候选描述符：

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
- oxyhalide flag；
- candidate_role；
- reported stability label；
- interfacial resistance；
- impedance trend；
- voltage upper limit；
- decomposition product count；
- characterization method count；
- cycling retention；
- cathode type label；
- sulfide host family label；
- processing flags。

## 9. 候选物发现是核心输出

本项目不能只停留在规则总结，必须输出候选物。

核心发现流程：

```text
verified literature records
  -> accessible descriptors
  -> PCA/UMAP/HDBSCAN
  -> 标记稳定/不稳定区域
  -> Materials Project 或自建无机盐候选池
  -> 同一描述符投影到降维空间
  -> distance-to-success / distance-from-failure / kNN
  -> top candidates + negative controls
```

每个候选物必须输出：

- formula；
- 推荐 sulfide host；
- 推荐角色：interlayer/coating/additive/buffer；
- 与成功 cluster 的距离；
- 远离失败 cluster 的程度；
- 关键描述符；
- 推荐理由；
- 风险；
- 最小验证实验。

预期输出：

- 5-10 个 top candidates；
- 2-5 个 negative controls；
- candidate cards；
- validation plan。

## 10. LLM 配置建议

主脑 LLM 不必须是多模态，第一阶段强文本模型即可。

推荐分工：

```text
Brain LLM:
  强文本推理、长上下文、schema 管理、候选解释、报告生成

Extraction LLM:
  便宜、稳定、支持 JSON schema 的文本模型

Verification LLM:
  保守文本模型，用于 same-schema 二次核验

Vision LLM:
  可选 fallback，仅用于解析失败页、图片型表格、复杂图像证据

Embedding Model:
  RAG 阶段再配置
```

主脑要求：

- 强文本推理；
- 长上下文，最低 32k，理想 64k-128k；
- JSON schema / structured output；
- tool calling；
- 低幻觉；
- 中英文学术能力；
- 低 temperature 稳定输出。

多模态不是必需品，只是疑难 PDF 页面和图表证据的备用工具。

## 11. GitHub 与开源 Agent 架构引用原则

当前优先参考 AutoSEE 论文架构，不默认引入 GitHub 上的重型 Agent 框架。

如果未来借鉴开源 Agent 架构，必须记录：

- 借鉴了哪个项目；
- 借鉴了什么模块；
- 为什么需要借鉴；
- 是否进入最终实现；
- 论文中如何引用。

第一阶段不优先引入 LangGraph、AutoGen、CrewAI、LlamaIndex Agent 等重框架；除非后续 workflow 状态管理、RAG、工具调用或多 worker 编排复杂度明显升高。

## 12. 当前项目文件

当前重要文件包括：

- `GOAL.md`：项目目标、任务拆分、时间表、预期输出；
- `Agents.md`：Agent-Lite 架构；
- `WORKFLOW_COMPARISON.md`：AutoSEE 与本项目 workflow 对比；
- `PROJECT_LOG.md`：阶段讨论日志；
- `CHAT_CONTEXT.md`：当前对话有效信息归档；
- AutoSEE 主文 PDF；
- AutoSEE Supporting Information PDF；
- `paper_text.txt` 和 `si_text.txt`：参考论文抽取文本；
- `extracted_pages/`：主文逐页文本抽取结果。

