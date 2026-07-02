# 工作流对比：AutoSEE 参考工作 vs 固定硫化物体系的卤化物/卤氧化物界面工程 Pipeline

## 1. 文件目的

本文档对比参考论文：

**AutoSEE: An Artificial Intelligence Agent for Automated Solid Electrolyte Exploration**  
ACS Energy Letters, 2026, 11, 3369-3376. DOI: `10.1021/acsenergylett.6c00020`

与我们计划开展的工作：

**面向固定硫化物固态电解质的卤化物/卤氧化物界面工程与候选材料指向性筛选**

本文档的目标不是机械复刻 AutoSEE，而是明确：

- AutoSEE 每个模块做了什么；
- 每个模块使用了什么算法、模型或可复现工具；
- 每个模块实现了什么效果；
- 哪些模块可以迁移到我们的体系；
- 哪些模块必须根据“固定硫化物 + 变量卤化物/卤氧化物 + 界面稳定性”目标进行修改；
- 如何从降维图、文献数据库和 Materials Project 等无机盐化学空间中指向性地提出候选物。

## 2. 高层对比

| 维度 | AutoSEE 参考工作 | 我们计划的工作 |
|---|---|---|
| 科学目标 | 自动发现高性能固态电解质设计规律 | 固定硫化物 SE，寻找能稳定硫化物界面的卤化物/卤氧化物候选物 |
| 示例体系 | 卤化物固态电解质 | 硫化物固态电解质 + 卤化物/卤氧化物界面材料 |
| 输入语料 | 226 篇卤化物 SE 论文 | 用户已通过 WOS 检索下载的 300+ 篇高质量论文 PDF |
| 前处理重点 | 语义文献筛选 | 高质量 PDF 的先进 OCR/版面解析、去重、分类、证据定位 |
| 排版挑战 | 未重点讨论 | 不同出版商单列/双列/图表/SI 格式差异显著 |
| 主目标性能 | 离子电导率 | 稳定性、界面阻抗、界面反应、正极兼容性、界面角色 |
| 信息抽取 | 组成、结构、相态、电导率等 | 聚焦稳定性和界面字段，不盲目扩大字段 |
| 自验证 | Yes/No 源文本支持判断 | 对模块四抽取结果做二次同 schema 自验证，不新增复杂二次信息结构 |
| 特征工程 | charge density、ionic potential、半径、电负性等 | 只引入可得性好的描述符；避免依赖后续 DFT 才能获得的特征 |
| 机器学习 | PCA/UMAP + HDBSCAN | PCA/UMAP + HDBSCAN + 富集分析 + 候选物指向性搜索 |
| 规则输出 | 高电荷密度 + 非平衡合成 + 非晶促进高电导率 | 必须输出候选卤化物/卤氧化物，并说明候选物为何值得实验验证 |
| RAG | 基于结果数据库问答 | verified database 建好后再做，不替代结构化抽取 |
| 系统架构 | LLM 中心控制器 + 多工具 | Agent-Lite：主控 + 模块化 worker，暂不做重型多 Agent |

## 3. AutoSEE 参考工作的总体流程

```text
人类输入
  -> 文献筛选
  -> 文本切块
  -> LLM 信息抽取
  -> 自验证
  -> 高可信结构化数据集
  -> 特征工程
  -> 可视化与统计分析
  -> PCA/UMAP 降维
  -> HDBSCAN 聚类
  -> cluster 解释与元素富集
  -> 设计规则提炼
  -> 候选材料设计
  -> 实验验证
  -> RAG 交互式问答
```

AutoSEE 的核心价值在于：将非结构化文献转化为可计算数据，再通过物理化学描述符、无监督学习和实验验证，形成可验证的材料设计规则。

## 4. 模块一：人类输入与 Agent 控制

### 4.1 AutoSEE 的做法

**目的**

用 LLM 作为中心控制器，协调文献筛选、文本挖掘、特征工程、知识可视化、机器学习和知识提炼。

**技术细节**

- 中心控制模型：`GPT-4o`。
- 文本抽取模型：主文中使用 `GPT-4o-mini`。
- 人类输入：初始文献集合和任务 prompt。
- 工具模块：文献筛选、文本挖掘、特征工程、知识可视化、机器学习、RAG 助手。

**实现效果**

- 将 LLM 从问答工具提升为科研流程控制器；
- 人类只提供初始需求，系统自动执行材料知识探索；
- 体现从被动检索到主动知识提炼的转变。

### 4.2 我们的迁移方案

**迁移结论：部分复用。**

我们保留 AutoSEE 的模块化思想，但第一版不搭建重型多 Agent。原因是：

- 语料库规模约 300 篇 PDF，中等规模；
- 文献已经由用户完成 WOS 检索；
- 科学任务聚焦：固定硫化物，寻找卤化物/卤氧化物界面材料；
- 当前最关键的是抽取质量、验证质量、描述符可得性和候选物指向性，而不是 Agent 并发自治。

**推荐架构**

```text
Main Research Controller
  -> OCR and Corpus Processor
  -> Focused Extraction Worker
  -> Same-Schema Verification Worker
  -> Accessible Feature Builder
  -> Map-Guided Candidate Discovery Worker
  -> Report and Candidate-Card Generator
```

## 5. 模块二：语料库后处理与先进 OCR/版面解析

### 5.1 AutoSEE 的文献筛选模块

**输入**

- 候选固态电解质论文；
- 面向卤化物 SE 的筛选需求。

**方法**

- LLM 语义分类，而不是关键词匹配；
- 解决材料名称、化学式、缩写和结构描述差异。

**实现效果**

- 处理 226 篇卤化物 SE 论文；
- 文献分类 precision 达到 99%；
- 17 秒完成分类；
- 相比人工筛选，效率提升约 133 倍。

### 5.2 我们的语料库后处理模块

**关键修改**

我们的语料库是用户已下载的高质量论文 PDF，但高质量并不等于容易解析。不同出版商 PDF 可能存在：

- 单列排版；
- 双列排版；
- 跨栏图表；
- 图注与正文混排；
- supporting information 单独成 PDF；
- 表格被嵌入为图片；
- 化学式上下标、希腊字母、单位和特殊符号解析错误。

因此，模块二应采用“够用且稳定”的 PDF 解析策略，而不是在解析工具选择上过度消耗时间。原则是：先用一个主解析器快速跑通，再只对失败页面或关键表格使用 fallback。

**推荐技术路线**

```text
PDF 输入
  -> PyMuPDF 主解析：文本块、坐标、页码、初步 reading order
  -> 规则修正：单列/双列顺序、图注、表格候选块
  -> GROBID 可选增强：标题、摘要、章节结构和参考文献边界
  -> PaddleOCR PP-Structure 仅作 fallback：扫描页、图片型表格、解析失败页
  -> source map 与 page/block anchor
```

**最终工具选择原则**

- 主工具：`PyMuPDF`，负责大多数 text-layer PDF 的文本块、坐标和 source anchor；
- 结构增强：`GROBID`，只在需要章节结构和 metadata 时使用；
- fallback：`PaddleOCR PP-Structure`，只处理扫描页、图片型表格或 PyMuPDF/GROBID 明显失败的页面；
- 表格补充：优先保留表格区域和 caption anchor，只有当稳定性/界面关键数据主要在表格中时，再局部测试 `Camelot` 或 `pdfplumber`。

不再把 `docTR`、`LayoutParser`、`Nougat`、`Marker`、`MinerU`、`unstructured` 等列为第一阶段计划工具。它们只作为未来出现严重解析失败时的备选，不进入 MVP。

**小规模质量检查，而非工具大比拼**

只在 5-10 篇代表性 PDF 上检查解析质量，目标不是比较所有工具，而是确认主流程能否满足后续抽取：

- 双列 reading order 是否可读；
- 图注是否独立保留；
- 表格区域是否有 anchor；
- 化学式和单位是否严重损坏；
- 每个 chunk 是否能追溯到 page/block。

**输出要求**

- 每个 block 必须有 `paper_id`、`page`、`block_id`、`section`、`block_type`；
- `block_type` 至少包括：正文、方法、图注、表格、SI、参考文献；
- 保留原始文本和清洗文本；
- 保留 OCR 置信度或解析质量标记，但该标记仅用于抽取 QA，不进入材料特征工程。

**迁移结论**

AutoSEE 的语义筛选思想可保留，但我们模块二的重点应变成：高质量 PDF 的稳定解析、阅读顺序恢复和 source anchor 构建；OCR 只作为失败页 fallback。

## 6. 模块三：文本切块

### 6.1 AutoSEE 的切块协议

**来源**

Supporting Information Note S1。

**方法**

```text
PDF 全文
  -> plain text
  -> 3000 字符 chunk
  -> 500 字符 overlap
  -> 每个 chunk 独立 LLM 抽取
```

**目的**

- 适应 LLM 上下文窗口；
- 保留局部上下文；
- 提高抽取召回率。

### 6.2 我们的切块策略

**迁移结论：部分复用。**

AutoSEE 的 3000 字符 + 500 overlap 可作为 baseline，但我们应该在 OCR/版面解析之后做 section-aware chunking。

**推荐策略**

```text
结构化 block
  -> 去除参考文献和无关声明
  -> 优先保留 Abstract / Results / Discussion / Methods / Caption / Table / SI
  -> 基于关键词和 embedding 召回稳定性/界面相关 block
  -> 3000-4000 字符 chunk
  -> 400-600 字符 overlap
  -> 传入聚焦 schema 抽取
```

**优先关键词**

- stability, stable, unstable, decomposition, interphase, interface;
- impedance, EIS, interfacial resistance;
- coating, interlayer, buffer layer, additive, composite cathode;
- sulfide, halide, oxyhalide, chloride, argyrodite, LGPS, LPS;
- XPS, Raman, XRD, TEM, SEM, ToF-SIMS;
- voltage window, cycling, capacity retention。

## 7. 模块四：聚焦稳定性与界面的 LLM 信息抽取

### 7.1 AutoSEE 的抽取模块

**模型**

- 主文说明使用 `GPT-4o-mini` 做文本挖掘。

**抽取字段**

- 化学式；
- 结构对称性；
- 晶态/非晶态；
- 离子电导率；
- 电化学稳定窗口；
- 其他关键物理化学参数。

**效果**

- 化学式 precision：98.9%；
- 结构描述符 precision：95.56%；
- 离子电导率 precision：91.11%。

**评价方法**

- 两位专家构建 ground truth；
- 使用 TP、FP、FN；
- 计算 Precision、Recall、F1；
- 随机审计高可信数据集。

### 7.2 我们的抽取模块

**关键原则**

不盲目扩大字段。第一版抽取应聚焦于稳定性能和界面字段，避免把系统变成泛化材料数据库。

**推荐第一版核心 schema**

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
  candidate_role: [interlayer, coating, additive, buffer, mixed_electrolyte, reference_electrolyte, control]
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
  characterization_methods: [XPS, Raman, XRD, TEM, SEM, ToF-SIMS, EIS, other]
cell_or_test_condition:
  cell_type:
  current_density_or_c_rate:
  temperature:
  cycling_performance:
extraction_notes:
  missing_key_information:
  ambiguity_note:
```

**字段取舍说明**

第一版不把所有可能的材料字段都纳入抽取，只保留与以下问题直接相关的信息：

- 候选卤化物/卤氧化物是否提升稳定性；
- 它与哪种硫化物 host 搭配；
- 它在体系中扮演什么角色；
- 它是否降低界面阻抗；
- 是否有分解产物或稳定化证据；
- 测试条件是否足够清楚。

**pilot set 的作用**

10-20 篇人工标注 pilot set 不只用于计算准确率，还应用作 LLM 的抽取参照模板。

pilot set 应提供：

- 典型正例：清楚报告 halide/oxyhalide 稳定 sulfide 界面的论文；
- 典型负例：材料高电导但界面不稳定的论文；
- 模糊例：只报告电导率但没有界面稳定证据的论文；
- 表格例：性能主要在表中；
- 图注例：阻抗或循环信息主要在图注中；
- SI 例：实验细节主要在 supporting information 中。

**LLM 使用方式**

- pilot set 先人工标注成 gold template；
- 抽取 prompt 中提供 1-3 个结构化示例；
- 强制输出固定 JSON schema；
- 缺失字段输出 `null`，不要编造；
- 抽取结果进入模块五进行同 schema 二次验证。

## 8. 模块五：简化自验证协议

### 8.1 AutoSEE 的自验证方法

**来源**

Supporting Information Note S1。

**验证 prompt**

```text
For the extracted value "extracted_value" of parameter "parameter_name",
does the provided source text "source_text" explicitly support this
information? Answer with a simple "Yes" or "No".
```

**规则**

- 只有回答 `Yes` 的数据点被保留；
- 每个保留数据点链接到对应 source chunk；
- 保证数据可追溯。

### 8.2 我们的简化自验证

**关键修改**

不再创建区别于模块四的新二次信息结构。模块五只对模块四已经抽取出的同一 schema 进行二次确认、删改和置信度标记。

**推荐流程**

```text
模块四 raw JSON record
  + 原始 source blocks
  -> verifier LLM 使用同一个 schema 检查
  -> 输出 verified JSON record
  -> unsupported 字段置为 null 或标记 rejected
  -> 不新增复杂关系字段
```

**推荐 verifier 输出**

```yaml
verified_record:
  # 与模块四完全相同的字段结构
field_verification:
  field_name:
    status: [supported, unsupported, unclear]
    evidence_block_id:
    short_reason:
record_level_confidence: [high, medium, low]
```

**原则**

- 不抽取新信息；
- 不改变字段体系；
- 不创建额外复杂关系表；
- 只做确认、删除、置空、置信度标记；
- 保持最终表格结构可控、干净、可用于后续分析。

## 9. 模块六：可得性优先的特征工程

### 9.1 AutoSEE 的特征工程

**来源**

主文 Figure 3 与 Supporting Information Note S3。

**明确描述符**

1. 阳离子电荷密度：

```text
rho_i+ = Z_i e / ((4/3) pi r_i^3)
rho_avg+ = sum(x_i rho_i+)
```

2. 离子势：

```text
Phi = Z / r
```

3. 平均离子半径：

```text
r_avg = sum(n_i r_i) / sum(n_i)
```

4. 平均电负性：

```text
chi_avg = sum(n_i chi_i) / sum(n_i)
```

5. 其他统计描述符：

- 元素摩尔分数；
- including/excluding Li；
- coefficient of variation；
- percentile features；
- phase label；
- synthesis method label。

### 9.2 我们的特征工程原则

**关键原则**

新增描述符必须具有高可得性，优先来自：

- 文献抽取字段；
- 元素周期表属性；
- Shannon 半径；
- Pauling 电负性；
- pymatgen 可直接解析的组成信息；
- Materials Project 可批量导出的已存在结构/无机盐属性。

第一版避免引入必须通过后续 DFT 才能获得的描述符，例如新界面反应能、slab 计算能、迁移势垒等。

### 9.3 推荐描述符

**组成与元素描述符**

- Li fraction；
- S/Cl/Br/I/O fraction；
- halogen fraction；
- oxygen fraction；
- framework cation fraction；
- average cation valence；
- average cation charge density；
- ionic potential；
- average ionic radius；
- radius mismatch；
- average electronegativity；
- electronegativity mismatch；
- anion type one-hot：sulfide/chloride/bromide/iodide/oxyhalide；
- high-charge-density cation flag；
- oxyhalide flag。

**文献可得的性能/界面描述符**

- candidate_role；
- reported stability label：stable/unstable/improved/unclear；
- interfacial resistance value if reported；
- impedance increased/decreased/stable；
- electrochemical window or voltage upper limit；
- decomposition product count；
- characterization evidence count；
- cycling retention if reported；
- cathode type label；
- sulfide host family label。

**处理描述符**

处理描述符必须在模块四抽取 schema 中提前设定，否则后续无法稳定构建特征。

- synthesis_or_preparation_method；
- mixing_or_coating_method；
- heat_treatment；
- ball_milling flag；
- annealing flag；
- solution_processing flag；
- dry_mixing flag；
- coating flag；
- stack_pressure if reported。

**不进入第一版特征工程的内容**

- 证据质量描述符：只用于 QC 和筛选，不作为材料特征；
- 需要新 DFT 计算的反应能、界面能、迁移势垒；
- 过于复杂且缺失严重的力学参数；
- 图像形貌定量特征，除非后续专门做图像分析。

## 10. 模块七：统计可视化

### 10.1 AutoSEE 的可视化

AutoSEE 使用：

- parallel coordinate plots；
- 离子电导率分布；
- 活化能分布；
- 按阴离子组成/合成方法/相态分组的性能图；
- 描述符-property 散点图；
- 元素富集 heat map；
- Aitchison composition-space mapping；
- ternary plot。

**效果**

证明简单二维相关性不足，需要进入高维降维和聚类分析。

### 10.2 我们的可视化

我们需要将可视化直接服务于候选物发现。

**建议图表**

- 固定 sulfide host vs halide/oxyhalide candidate 矩阵；
- candidate role 分布图；
- interfacial resistance vs voltage upper limit；
- stability label vs composition family；
- decomposition product map；
- UMAP 图，按 host family、candidate family、candidate role、stability label、impedance label 着色；
- 候选物在文献空间与 MP 无机盐空间中的相对位置；
- top candidate 与 known successful systems 的邻近关系图。

## 11. 模块八：降维

### 11.1 AutoSEE 的降维方法

**来源**

Supporting Information Note S4。

**算法**

- PCA：线性降维，用于初步方差结构分析；
- UMAP：非线性流形学习，用于二维材料地图和聚类输入。

**UMAP 参数**

```text
n_neighbors = 15
min_dist = 0.1
metric = euclidean
output dimension = 2D
```

**可复现开源工具**

- `scikit-learn`：PCA；
- `umap-learn`：UMAP。

### 11.2 我们的降维方法

**迁移结论：高度可复用。**

建议构建两个互补降维图：

1. 文献抽取数据库降维图

```text
verified interface records
  -> accessible descriptors
  -> PCA/UMAP
  -> known stable/unstable systems 标记
```

2. Materials Project / 无机盐候选空间降维图

```text
MP 导出的含 Li、卤素、氧、相关金属的无机盐
  -> 同一套可得性描述符
  -> PCA/UMAP
  -> 与文献成功区域对齐
  -> 搜索邻近候选物
```

**目的**

不仅解释已有文献，还要用降维图指向性地引导化学工作者寻找潜在候选物。

## 12. 模块九：聚类

### 12.1 AutoSEE 的聚类方法

**比较算法**

- K-Means；
- GMM；
- HDBSCAN。

**评价指标**

- Silhouette Score；
- Davies-Bouldin Index。

**结论**

- K-Means 强制形成球形 cluster；
- GMM 未揭示清晰结构；
- HDBSCAN 能识别非球形 cluster 和 noise points；
- HDBSCAN 被选为首选算法。

**结果**

- 得到 6 个 cluster；
- Cluster 5 为高性能 cluster；
- Cluster 5 与非晶相、高电荷密度和球磨相关。

### 12.2 我们的聚类方法

**迁移结论：可复用。**

建议：

- 仍比较 K-Means、GMM、HDBSCAN；
- HDBSCAN 作为首选候选算法；
- 聚类结果必须与稳定性标签、界面阻抗和候选物角色联合解释。

**聚类解释维度**

- sulfide host family；
- candidate family；
- candidate role；
- stability label；
- interfacial resistance trend；
- decomposition products；
- processing route。

## 13. 模块十：规则提炼与候选物指向性发现

### 13.1 AutoSEE 的规则提炼

AutoSEE 使用：

- cluster-property 对比；
- 富集分析；
- logistic regression；
- 元素频率偏差分析；
- Aitchison composition-space mapping；
- 文献机制解释。

最终规则：

```text
非平衡合成 + 高电荷密度框架离子
  -> 非晶/无序卤化物或卤氧化物相
  -> 弱配位阴离子框架
  -> 更低 Li 迁移势垒
  -> 高离子电导率
```

### 13.2 我们的规则提炼必须更进一步

我们的目标不是只总结规则，而是必须输出候选物。规则提炼应向前推进为“地图引导的候选物发现”。

**核心思路**

```text
已知文献成功区域
  + 文献失败/不稳定区域
  + 可得性好的描述符
  + MP/无机盐候选空间
  -> 降维图定位
  -> 邻域搜索
  -> 候选卤化物/卤氧化物清单
  -> 候选物理由与验证优先级
```

**候选物发现流程**

1. 在文献 UMAP 图上标记：
   - 已知稳定界面体系；
   - 已知不稳定体系；
   - 阻抗降低体系；
   - 阻抗升高体系；
   - 高电压正极兼容体系。

2. 识别成功区域：
   - HDBSCAN 稳定 cluster；
   - 成功体系的密集邻域；
   - 富集元素、阴离子组合和处理方式。

3. 导入 Materials Project 或自建无机盐候选池：
   - Li-containing chlorides；
   - Li-containing oxychlorides；
   - mixed halides；
   - high-charge-density cation oxyhalides；
   - 与已知成功体系组成邻近但文献少报道的无机盐。

4. 使用相同描述符投影到降维空间：
   - 不使用需要新 DFT 的描述符；
   - 保证文献点和候选池点在同一特征空间。

5. 候选物筛选：
   - 接近成功 cluster；
   - 远离失败 cluster；
   - 具备可合成性；
   - 组成中不含明显高风险元素；
   - 与固定 sulfide host 有合理化学兼容性；
   - 文献中缺少充分报道，具备新颖性。

6. 输出候选卡片：
   - candidate formula；
   - 对应 sulfide host；
   - 建议角色：interlayer/coating/additive/buffer；
   - 与成功 cluster 的距离；
   - 关键描述符；
   - 预期优势；
   - 主要风险；
   - 推荐验证实验。

**这一步是整篇工作的重中之重。**

最终论文不能只说“我们发现某些描述符重要”，而必须给出明确候选物，并解释为什么这些候选物值得化学工作者优先合成和验证。

## 14. 模块十一：实验验证

### 14.1 AutoSEE 的实验验证

**候选材料**

- `LiTaB0.32O0.98Cl5`，简称 LiTaBOCl。

**选择理由**

- B 具有高电荷密度，但在原始数据集中报道少；
- 将 B 与 Ta 结合，用于验证 high-charge-density rule 的外推能力。

**合成与表征**

- 高能球磨：400 rpm，24 h；
- FRITSCH Pulverisette 5；
- XRD：Rigaku Smartlab 8KW，Cu K-alpha，2theta 10-80°；
- EIS：Biologic SP300；
- 120 mg 粉末；
- 300 MPa 压片 5 min；
- 30 °C；
- 7 MHz 到 0.1 Hz。

**结果**

- LiTaBOCl 为非晶；
- 30 °C 离子电导率 7.82 mS cm-1；
- 高于 LiTaOCl 的 6.62 mS cm-1；
- 对照趋势符合平均框架阳离子电荷密度下降。

### 14.2 我们的验证设计

我们的验证必须服务于硫化物界面稳定，而不是只测试单材料电导率。

**优先验证**

- 固定 sulfide host + candidate 混合后的化学兼容性；
- 界面阻抗是否降低或增长变慢；
- cathode/composite cathode 中 candidate 是否改善循环；
- 是否抑制 XPS/Raman/XRD 可见分解产物。

**最低验证组合**

```text
Top candidates: 3-5 个
Negative controls: 2-3 个
Fixed sulfide host: 1-2 个代表体系
测试：XRD/Raman + EIS + 简单电池循环或对称界面测试
```

## 15. 模块十二：RAG 交互式问答系统

### 15.1 AutoSEE 的 RAG

**离线阶段**

```text
source materials
  -> embedding model
  -> vector embeddings
  -> vector database
```

**在线阶段**

```text
user query
  -> query embedding
  -> similarity search
  -> relevant documents
  -> LLM answer with retrieved context
```

### 15.2 我们的 RAG

我们同意以下原则：

> RAG 应在 verified database 建好之后再做，不应替代结构化抽取。

**用途**

- 查询某个候选物为什么被推荐；
- 追溯某个稳定性结论来自哪篇论文；
- 支持论文写作时的证据查找；
- 辅助人工检查异常记录。

**优先级**

RAG 是第二阶段工具，不是第一阶段 MVP 的核心。

## 16. 模块迁移性总结

| 模块 | 可迁移性 | 修改重点 |
|---|---:|---|
| LLM 中心控制 | 部分 | 第一版改成 Agent-Lite |
| 文献筛选 | 部分 | 改成高质量 PDF 稳定解析与语料库后处理；OCR 仅作 fallback |
| 文本切块 | 部分 | 采用 section-aware + fixed-length 混合策略 |
| LLM 信息抽取 | 高 | 聚焦稳定性和界面字段，不盲目扩张 |
| pilot set | 很高 | 同时用于准确率评估和 LLM 抽取模板示范 |
| 自验证 | 很高 | 二次同 schema 验证，不新增复杂信息结构 |
| 特征工程 | 高 | 只用可得性好、不依赖新 DFT 的描述符 |
| 证据质量特征 | 不采用 | 用于 QC，不进入材料特征工程 |
| PCA/UMAP | 高 | 同时用于文献数据和 MP 候选空间投影 |
| HDBSCAN | 高 | 用于发现稳定界面 cluster |
| 富集分析 | 高 | 用于解释成功 cluster 的化学特征 |
| 候选物发现 | 必须增强 | 规则必须转化为明确候选物清单 |
| RAG | 中 | verified database 后建设 |
| 实验验证 | 部分 | 从单材料电导率验证改为硫化物界面验证 |

## 17. 我们项目的修正版 MVP 工作流

```text
Step 1: 高质量 PDF 稳定解析与必要 OCR fallback
  输入：300+ PDF
  输出：结构化 text blocks、tables、captions、source map

Step 2: 语料库后处理
  输入：source map
  输出：去重、分类、paper role、material role

Step 3: 10-20 篇 pilot set 人工标注
  输出：gold extraction template、字段定义、失败模式

Step 4: 聚焦 schema 抽取
  输入：稳定性/界面相关 chunks + pilot examples
  输出：raw interface_stability_records

Step 5: 同 schema 二次自验证
  输入：raw records + source blocks
  输出：verified records，unsupported 字段置空

Step 6: 可得性描述符生成
  输入：verified records + 元素属性表
  输出：material descriptors + interface role descriptors

Step 7: 文献数据降维与聚类
  算法：PCA、UMAP、HDBSCAN、富集分析
  输出：稳定/不稳定区域和解释性规则

Step 8: MP/无机盐候选空间投影
  输入：MP 导出候选池 + 同一描述符
  输出：候选物在降维图上的位置

Step 9: 候选物指向性筛选
  方法：邻近成功区域、远离失败区域、可合成性和新颖性过滤
  输出：候选物清单与 candidate cards

Step 10: 验证计划
  输出：top candidates、negative controls、实验/DFT-free 初筛验证方案
```

## 18. 总结

AutoSEE 最值得迁移的是：

- chunk-based LLM extraction；
- self-verification；
- 高可信结构化数据库；
- 物理化学描述符；
- UMAP + HDBSCAN；
- 富集分析；
- 由规则外推候选物并实验验证。

我们项目的关键改造是：

- 使用轻量主解析 + 必要 OCR fallback 处理高质量但多版式 PDF；
- 信息抽取聚焦稳定性和界面字段；
- pilot set 同时作为准确率评估和 LLM 示例模板；
- 自验证只做同 schema 二次确认，避免结构混乱；
- 特征工程只采用高可得性描述符，避免依赖新 DFT；
- 规则提炼必须进一步转化为候选物发现；
- RAG 在 verified database 完成后再建设。
