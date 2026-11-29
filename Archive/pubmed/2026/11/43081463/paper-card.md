## 01 基本信息
- **标题**: In Vitro Selection of VHH Antibodies That Recognize the Tertiary Structure of Single-Stranded DNA Aptamers
- **作者与单位**: Khaliq, Nayab; Todoroki, Shota; Kajiga, Naoki; Yamaguchi, Masatoshi; Matsuoka, Koji; Nemoto, Naoto（单位未在摘要中提供）
- **期刊/预印本平台**: Antibodies (Basel, Switzerland)
- **年份**: 2026-11-25（在线发表日期）
- **论文类型**: 研究论文（实验 + 计算预测）
- **领域**: 蛋白质-DNA互作；单链DNA适配体三级结构识别；VHH抗体体外筛选
- **关键词**: VHH抗体；cDNA display；DNA适配体；土霉素（OTC）；三级结构识别；AlphaFold3
- **DOI/arXiv 号**: 10.3390/antib15060107
- **代码**: 未提供
- **数据**: 未提供（NGS 测序数据未公开）
- **阅读日期**: 未提供
- **在该方向中的位置**: 本文属于「蛋白质-DNA互作 × 体外筛选 + AI结构预测」交叉方向。与TF-DNA结合机制课题的关联在于：① 展示了单链DNA（ssDNA）三级结构可被蛋白（VHH）特异性识别，为「DNA结构决定蛋白结合特异性」提供证据；② 使用AlphaFold3预测蛋白-DNA复合物结构，是AI方法用于蛋白-DNA互作预测的实例；③ cDNA display方法可迁移至TF-DNA互作筛选。

## 02 一句话总结
本文通过cDNA display体外筛选从VHH文库中获得识别ssDNA适配体三级结构的单域抗体VHH6，结合SPR动力学分析和AlphaFold3结构预测，证明该识别依赖适配体序列决定的三级结构而非简单电荷效应，且OTC结合可稳定适配体构象从而降低解离速率。

## 03 研究问题
- **具体问题**: 是否存在能够识别ssDNA适配体三级结构（而非仅序列或二级结构）的VHH抗体？这种识别是否依赖于适配体的构象状态（如是否结合小分子配体）？
- **为什么重要**: 自然界中DNA-蛋白互作主要研究双链DNA，而ssDNA结合蛋白（SSB）虽存在，但针对人工ssDNA适配体特定三级结构的蛋白识别尚未被系统探索。若存在此类识别，可开发「适配体-抗体」夹心检测体系（如伪夹心ELISA），并加深对核酸结构-蛋白识别机制的理解。
- **现有方法不足**: 传统抗体筛选针对蛋白抗原；针对核酸适配体的抗体筛选极少，且未关注适配体三级结构。已有针对G-四链体的抗体（Biffi et al., 2013），但未覆盖一般ssDNA适配体的多样化三级结构。
- **精确研究问题**: Can VHH antibodies be selected in vitro to specifically recognize the tertiary structure of a single-stranded DNA aptamer, and does this recognition depend on the aptamer's ligand-bound conformational state?

## 04 背景与发展脉络
（标注：以下脉络为「经外部核验」部分 + 「仅本文框架」部分混合，已分别注明）

1. **DNA适配体技术（SELEX）**（外部核验）: 1990年代发展，从随机核酸文库筛选靶标结合分子。代表性方法：SELEX（Tuerk & Gold, 1990; Ellington & Szostak, 1990）。优点：无需动物免疫、化学稳定、易修饰。局限：适配体本身作为识别分子，缺乏「抗体-适配体」双识别体系。
2. **VHH单域抗体**（外部核验）: 骆驼科重链抗体可变区，~15 kDa，CDR3长且突出，可进入抗原隐蔽表位。优点：小尺寸、高稳定性、易表达。局限：传统筛选依赖动物免疫。
3. **cDNA display**（外部核验）: 体外筛选技术，通过嘌呤霉素连接mRNA与蛋白，实现基因型-表型偶联，适合高通量筛选。优点：文库容量大（>10^12）、无需细胞。局限：对蛋白-DNA复合物稳定性要求高。
4. **针对核酸结构的抗体**（外部核验）: Biffi et al. (2013) 通过噬菌体展示获得G-四链体特异性抗体。局限：仅针对特征性四链结构，未覆盖一般ssDNA三级结构。
5. **AlphaFold3蛋白-核酸复合物预测**（外部核验）: 2024年发布，支持蛋白-DNA/RNA复合物结构预测。优点：无需实验结构。局限：对ssDNA构象多样性预测精度有限。
6. **本文位置**（仅本文框架）: 首次将cDNA display + VHH文库用于筛选识别ssDNA适配体三级结构的抗体，并结合AlphaFold3预测复合物结构，填补「适配体三级结构-蛋白识别」空白。

## 05 核心痛点
| 痛点 | 表现 | 成因或作者解释 | 文中证据 |
|------|------|----------------|----------|
| ssDNA适配体三级结构难以被蛋白识别 | 传统抗体筛选针对蛋白抗原，核酸适配体被视为「靶标结合分子」而非「抗原」 | 核酸结构多样性高、构象动态性强，免疫系统难以产生稳定识别 | Introduction: "little research has used in vitro selection to identify proteins that recognize the tertiary structure formed by single-stranded DNA" |
| 体外筛选中非特异性结合干扰 | VHH1-5在SPR中显示非特异性吸附（负响应增加） | 核酸骨架带负电，VHH可能通过静电非特异结合 | Results 3.4: "the response increased negatively... attributed to nonspecific adsorption onto nucleic acids" |
| 适配体-蛋白复合物在筛选过程中不稳定 | 阳性克隆回收率低，富集困难 | ssDNA三级结构柔性大，结合界面结构约束弱，洗涤步骤易解离 | Results 3.2: "recovery yield of VHH antibodies interacting with the OTC binding aptamer did not increase" |
| 构象变化难以实验验证 | PAGE显示OTC结合后适配体迁移率改变，但无法确认具体构象变化 | 缺乏高分辨率结构数据，仅能间接推断 | Results 3.1: "additional distinct band... likely owing to binding with OTC" |
| AlphaFold3预测精度有限 | pTM=0.5, iPTM=0.48，置信度中等 | ssDNA构象多样性超出训练数据覆盖 | Results 3.5: "pTM of 0.5 and iPTM of 0.48" |

## 06 核心思想
1. **表面方法**: 使用cDNA display技术，以OTC结合型ssDNA适配体为靶标，从VHH文库进行4轮体外筛选；对富集克隆进行SPR动力学分析；用AlphaFold3预测VHH-适配体复合物结构。
2. **核心洞察**: 
   - ssDNA适配体的三级结构（而非仅序列）可被VHH抗体特异性识别，且这种识别具有构象选择性——VHH6在OTC(+)条件下解离速率显著降低，说明小分子配体结合可稳定适配体构象，增强蛋白识别。
   - VHH6 CDR3富含芳香族（Trp, Tyr）和正电荷（Arg, Lys）残基，提示π-π堆积和静电相互作用协同驱动核酸结构识别。
   - 序列改组（shuffled ssDNA）导致结合速率显著下降，证明识别依赖序列决定的三级结构而非简单电荷效应。
3. **可能的普适教训** [Analysis]: 
   - 蛋白-核酸识别中，「构象表位」可能比「序列表位」更重要——这对TF-DNA结合机制研究有启示：TF可能识别DNA的局部三维构象（如弯曲、扭曲）而非仅碱基序列。
   - 小分子配体诱导的核酸构象稳定化可增强蛋白结合，提示TF-DNA互作中辅因子（如小分子代谢物）可能通过稳定DNA构象调控结合。
   - AlphaFold3可作为蛋白-核酸互作预测的初筛工具，但需实验验证（SPR、PAGE等）补充。

## 07 方法总览
- **输入**: 
  - VHH cDNA display文库（基于骆驼科VHH序列，由EME公司设计合成）
  - OTC结合型ssDNA适配体（40-mer随机区，来自Niazi et al. 2008）
  - OTC小分子
- **输出**: 
  - 富集的VHH抗体序列（VHH1-6）
  - 重组表达的VHH蛋白
  - SPR动力学参数（kon, koff, KD）
  - AlphaFold3预测的VHH-适配体复合物结构
- **模块**:
  1. 适配体制备与验证（HPLC、非变性PAGE）
  2. cDNA display文库构建与体外筛选（4轮，含预筛选去除链霉亲和素/磁珠非特异结合）
  3. NGS测序与序列分析（MiSeq）
  4. VHH重组表达与纯化（E. coli, His-tag）
  5. SPR结合动力学分析（Biacore T200，Biotin捕获）
  6. AlphaFold3结构预测
- **训练**: 不适用（无监督学习；AlphaFold3为预训练模型直接推理）
- **反馈回路**: 筛选→NGS→序列选择→表达→SPR验证→AlphaFold3预测→结构-功能关联
- **文字流程**: 合成VHH文库DNA → 体外转录为mRNA → 嘌呤霉素连接 → 体外翻译形成cDNA display分子 → 与OTC-适配体复合物孵育 → 洗涤去除弱结合 → 洗脱回收 → PCR扩增 → 下一轮筛选（共4轮）→ NGS测序 → 选择高频VHH克隆 → E. coli表达纯化 → SPR验证结合 → AlphaFold3预测复合物结构

## 08 核心模块拆解
| 模块 | 功能 | 为何需要 | 输入输出 | 支撑证据 | 移除后的已知或预期影响 |
|------|------|----------|----------|----------|------------------------|
| cDNA display体外筛选 | 从VHH文库富集结合OTC-适配体复合物的克隆 | 传统噬菌体展示文库容量有限，cDNA display可达10^12以上 | 输入：VHH mRNA文库+嘌呤霉素连接子；输出：富集DNA池 | Results 3.2: 4轮筛选后获得VHH1-6 | 预期影响：无此模块则无法获得候选VHH [预期效应] |
| 预筛选（preselection） | 去除结合链霉亲和素磁珠或非靶标核酸的VHH | 减少非特异背景，提高筛选特异性 | 输入：文库+空磁珠；输出：未结合上清 | Methods 2.5: "preselection step was performed before positive selection" | 预期影响：移除后非特异克隆比例升高，筛选效率下降 [预期效应] |
| 负筛选（negative selection） | 去除不依赖OTC的适配体结合VHH | 区分「适配体结构识别」与「OTC依赖识别」 | 输入：文库+无OTC适配体；输出：未结合上清 | Methods 2.5: 第3、4轮含负筛选条件 | 预期影响：移除后可能富集到不依赖OTC构象的VHH [预期效应] |
| SPR动力学分析 | 定量VHH-适配体结合速率与亲和力 | 区分特异与非特异结合，比较不同VHH | 输入：纯化VHH+生物素化适配体；输出：kon, koff, KD | Results 3.4: VHH6在OTC(+)下KD=3.06×10⁻⁷ M | 实测消融效应：无SPR则无法区分VHH1-5的非特异吸附与VHH6的特异结合 |
| AlphaFold3结构预测 | 预测VHH-适配体复合物三维结构 | 提供分子水平结合模式假设 | 输入：VHH序列+适配体序列；输出：复合物结构模型 | Results 3.5: pTM=0.5, iPTM=0.48 | 预期影响：移除后缺乏结构解释，但实验结论不受影响 [预期效应] |
| 序列改组对照（shuffled ssDNA） | 验证结合是否依赖序列/结构 | 排除纯电荷效应 | 输入：改组序列适配体；输出：SPR响应 | Results 3.4: kon显著下降 | 实测消融效应：无此对照则无法证明结构特异性 |

## 09 关键公式符号
不适用（本文无数学公式；SPR动力学参数kon, koff, KD为实验测量值，非推导公式）。

## 10 实验设计与证据链
- **数据集/群体**: 
  - VHH文库：EME公司合成，具体库容量未提供
  - 筛选靶标：OTC结合型ssDNA适配体（40-mer随机区，KD=9.61 nM，来自Niazi et al. 2008）
  - 候选VHH：6个（VHH1-6），其中VHH1-5未显示特异结合，VHH6为最佳候选
- **规模**: 4轮筛选；SPR测试5个浓度（4000-15.625 nM，4倍稀释）；NGS测序（MiSeq）
- **指标**: DNA回收率（qPCR）、SPR响应值、KD、kon、koff、pTM/iPTM
- **基线**: 无明确基线；负筛选条件作为对照
- **预算**: 未提供
- **骨干/仪器**: Biacore T200（SPR）、MiSeq（NGS）、HPLC
- **oracle输入**: 不适用（无监督/无真值标签）
- **评测协议**: SPR在OTC(+)与OTC(−)两种条件下分别测量；负筛选使用无OTC适配体；改组序列对照

| 实验 | 检验的claim | 对比与条件 | 结果 | 支持的结论 | 不支持更强的结论 | 来源 |
|------|------------|-----------|------|------------|----------------|------|
| 适配体-OTC结合验证 | 适配体确实结合OTC | HPLC定量未结合OTC；PAGE迁移率 | 224.4 pmol适配体结合（56.1%）；PAGE显示OTC(+)额外条带 | 适配体-OTC结合有效 | 无法区分结合与构象变化 | Results 3.1, 图3A-D |
| 4轮cDNA display筛选 | VHH文库可富集适配体结合克隆 | 每轮qPCR监测回收率 | 回收率未显著增加 | 筛选未实现强富集 | 无法证明筛选效率 | Results 3.2, 图4A |
| NGS序列分析 | 存在特异性VHH序列 | 正/负筛选条件序列比较 | VHH1-6被鉴定，VHH4因类似负筛选序列被排除 | 部分克隆可能特异 | 低频克隆可能遗漏 | Results 3.2, 图4B |
| SPR结合分析（VHH1-5） | VHH1-5特异结合适配体 | OTC(+) vs OTC(−) | 负响应增加，非特异吸附 | VHH1-5无非特异结合 | 无法排除低亲和特异结合 | Results 3.4, 图S11-S14 |
| SPR结合分析（VHH6） | VHH6特异识别OTC-适配体复合物 | OTC(+) vs OTC(−) vs 改组序列 | OTC(+)下KD=3.06×10⁻⁷ M；OTC(−)下kon高但koff高；改组序列kon显著下降 | VHH6识别依赖适配体三级结构，OTC稳定构象 | 无法确定精确结合表位 | Results 3.4, 图5A-D |
| AlphaFold3结构预测 | VHH6-适配体复合物结构 | 所有VHH变体预测 | VHH6呈经典VHH折叠，CDR3含Trp/Tyr/Arg/Lys | 结构支持π-π和静电互作 | pTM/iPTM低，预测不确定 | Results 3.5, 图5E, 图S6-S10 |

## 11 结论正确解读
- **任务范围**: 本文仅证明VHH6可结合OTC结合型ssDNA适配体，且结合依赖适配体结构；未证明VHH6可识别其他适配体或天然ssDNA结构。
- **oracle/真值输入**: 无监督筛选；SPR为实验真值，AlphaFold3预测未经实验结构验证。
- **端到端状态**: 非端到端；筛选、表达、SPR、结构预测为独立步骤，未整合为自动化流程。
- **算力成本**: 未提供；AlphaFold3为云端/本地推理，成本未报告。
- **历史数据依赖**: 依赖Niazi et al. (2008)的适配体序列和结合数据；VHH文库设计依赖EME公司。
- **模型依赖**: AlphaFold3预测置信度中等（pTM=0.5, iPTM=0.48），不能作为高置信结构证据。
- **最难情形**: 筛选富集效率低（回收率未显著增加）；VHH1-5非特异吸附；ssDNA构象动态性导致SPR信号复杂。
- **群体/领域边界**: 结论限于「OTC结合型ssDNA适配体-VHH6」这一特定系统；不能推广至所有ssDNA-蛋白互作。
- **不确定性**: 未提供重复实验次数、统计误差；SPR数据未显示误差棒；NGS深度未报告。
- **有边界的复述**: 在cDNA display筛选条件下，VHH6能够以微摩尔级亲和力（KD≈0.3 µM）结合OTC结合型ssDNA适配体，其结合速率依赖适配体序列（改组后kon显著下降），解离速率受OTC结合影响（OTC(+)下koff降低），提示适配体三级结构和小分子配体构象稳定化共同驱动VHH6识别。

## 12 作者自认局限
| 局限 | 具体表现 | 作者提出的未来方向 | 来源 |
|------|----------|-------------------|------|
| 筛选富集效率低 | 回收率未显著增加，VHH1-5无非特异结合 | 调整洗涤次数和时长以控制不同解离速率的克隆 | Results 3.2: "by adjusting the number and duration of washing steps, it may be possible to control the selective pressure" |
| 静电相互作用干扰 | 非特异吸附影响SPR分析 | 通过调整筛选过程中的盐浓度最小化静电效应 | Results 3.2: "the influence of electrostatic interactions can be minimized by adjusting the salt concentration" |
| 适配体长度限制 | 40-mer适配体较长，不利于构象变化 | 开发更短的适配体以诱导显著构象变化 | Discussion: "shorter nucleic acids are preferable for inducing conformational changes through binding to small molecules" |
| AlphaFold3预测置信度有限 | pTM=0.5, iPTM=0.48 | 未明确提及（隐含需要实验结构验证） | Results 3.5 |

**作者提及的相关约束**（非正式局限）:
- VHH1-5在SPR中显示负响应，可能因核酸表面非特异吸附，作者未深入分析这些克隆的序列特征。
- 未进行VHH6-适配体复合物的突变分析或竞争实验，无法确定精确结合表位。
- 未测试VHH6是否结合其他ssDNA适配体或天然ssDNA底物。

## 13 批判性分析
| [Analysis] 观察 | 潜在问题或替代解释 | 为何重要 | 如何检验 | 依据 |
|-----------------|-------------------|----------|----------|------|
| VHH6在OTC(−)下kon高但koff也高 | 可能VHH6对裸适配体有弱结合，OTC结合后构象稳定化降低koff；但也可能是OTC本身与VHH6直接结合 | 若VHH6识别OTC而非适配体结构，则核心结论不成立 | 用OTC-磁珠直接拉下VHH6；或SPR中固定OTC（无适配体）检测VHH6结合 | Results 3.4, 图5A-D |
| 改组序列对照仅改变序列未控制结构 | 改组序列可能形成完全不同的三级结构，kon下降可能反映结构差异而非「序列特异性」 | 无法区分「序列特异性」与「结构特异性」 | 使用多种改组序列或预测结构相似的突变序列 | Results 3.4: "kon decreased significantly when the sequence was shuffled" |
| AlphaFold3预测pTM=0.5 | 该置信度下复合物结构预测可能不可靠，π-π堆积结论可能过度解读 | 若结构预测错误，则CDR3芳香族残基作用机制不成立 | 需实验结构（NMR、冷冻电镜）或交联质谱验证 | Results 3.5: "pTM of 0.5 and iPTM of 0.48" |
| 筛选靶标为OTC-适配体复合物，但未做无OTC对照筛选 | 无法排除VHH6识别「适配体-OTC复合物」的新表位（而非适配体本身结构） | 若VHH6仅识别复合物构象，则「识别适配体三级结构」结论需限定条件 | 用无OTC适配体进行平行筛选，比较富集克隆 | Methods 2.5: 负筛选使用无OTC适配体，但未报告负筛选克隆序列 |
| VHH1-5的SPR负响应未深入分析 | 负响应可能来自适配体从芯片解离或VHH聚集，而非非特异吸附 | 若为实验伪影，则VHH1-5可能也有特异结合但被掩盖 | 更换芯片表面化学、增加洗涤、使用MALS验证VHH状态 | Results 3.4: "response increased negatively... attributed to nonspecific adsorption" |
| 未报告NGS测序深度和克隆频率统计 | 无法评估筛选的多样性和富集倍数 | 影响对筛选效率的客观判断 | 补充NGS数据（如R1/R2比例、Shannon熵） | Results 3.2: 仅列出VHH1-6序列，未提供统计 |

## 14 学到什么
**Agent 提炼的知识候选**（面向TF-DNA结合机制 × AI/物理模拟方向）:

1. **构象表位概念可迁移至TF-DNA研究**: 本文证明蛋白可识别ssDNA的三级结构而非仅序列。TF-DNA互作中，DNA弯曲、扭曲、大沟宽度等结构特征可能构成「构象表位」。可借鉴此思路，在TF-DNA结合预测模型中引入DNA结构特征（如螺旋参数、弯曲度）作为输入特征，而非仅用序列one-hot编码。

2. **小分子配体稳定DNA构象增强蛋白结合**: OTC结合稳定适配体构象从而降低VHH6解离速率。TF-DNA互作中，代谢物、信号分子等小分子可能通过稳定特定DNA构象调控TF结合。可设计实验：在TF-DNA结合测定中加入候选小分子，检测结合动力学变化。

3. **cDNA display可用于TF-DNA互作筛选**: 本文展示了cDNA display筛选DNA结合蛋白的可行性。可迁移至TF-DNA方向：构建TF突变体文库，以特定DNA序列为靶标筛选高亲和力TF变体，用于工程化TF设计。

4. **AlphaFold3用于蛋白-ssDNA复合物预测的局限性**: pTM=0.5/iPTM=0.48表明当前AI结构预测对ssDNA-蛋白复合物精度有限。TF-DNA预测中应谨慎使用AlphaFold3结果，需实验验证；可考虑结合MD模拟优化预测结构。

5. **SPR动力学区分特异与非特异结合**: 本文通过比较OTC(+)/OTC(−)/改组序列三种条件下的kon/koff差异，有效区分了特异结构识别与非特异静电吸附。TF-DNA互作研究中可采用类似策略：比较野生型DNA、突变DNA、随机DNA的动力学参数，区分序列特异与非特异结合。

6. **筛选压力调节策略**: 通过调整洗涤次数和时长控制筛选严格度，可富集不同解离速率的克隆。TF工程化筛选中可借鉴：逐步增加洗涤严格度，筛选高稳定性TF-DNA复合物。

7. **π-π堆积在核酸识别中的作用**: VHH6 CDR3中Trp富集提示π-π堆积是蛋白-核酸识别的重要驱动力。TF-DNA互作中，TF的芳香族残基（Tyr, Trp, Phe）与DNA碱基的π-π堆积可能贡献结合自由能，可在力场参数化或机器学习特征中显式考虑。

## 15 与已有知识连接
- **Biffi et al. (2013)** [外部核验]: 通过噬菌体展示获得G-四链体特异性抗体，本文扩展至一般ssDNA适配体三级结构。两者共同表明核酸结构可作为抗体识别表位。
- **Niazi et al. (2008)** [外部核验]: 本文使用的OTC适配体来源于此，KD=9.61 nM。本文进一步证明该适配体结合OTC后构象变化可被VHH识别。
- **AlphaFold3 (Abramson et al., 2024)** [外部核验]: 本文使用AlphaFold3预测蛋白-DNA复合物，是AI结构预测在核酸-蛋白互作中的应用实例。与TF-DNA结构预测（如AlphaFold3预测TF-DNA复合物）直接相关。
- **cDNA display (Murakami et al., 2022)** [外部核验]: 本文使用的VHH文库设计参考此方法。cDNA display在蛋白-核酸互作筛选中具有潜力。
- **单链DNA结合蛋白（SSB）** [外部核验]: 自然界SSB（如RPA、gp32）识别ssDNA，但主要结合磷酸骨架而非特定三级结构。本文证明人工VHH可实现序列/结构特异性ssDNA识别，扩展了SSB功能谱。
- **TF-DNA结合机制** [候选方向]: 本文的「构象表位」概念与TF识别弯曲DNA（如TBP识别TATA盒弯曲）的现象一致。可连接至TF-DNA弯曲诱导识别机制研究。
- **SELEX与适配体结构** [外部核验]: 适配体功能依赖其三级结构，本文反向利用该特性筛选识别适配体结构的蛋白，与「适配体-蛋白共价偶联」策略互补。

## 16 研究想法
**Agent 生成的研究候选**:

1. **候选名称**: TF-DNA构象表位预测模型
   - **来源局限/观察**: 本文证明ssDNA三级结构可被蛋白特异性识别；现有TF-DNA结合预测模型主要基于序列特征，忽略DNA结构构象。
   - **核心假设**: TF-DNA结合特异性部分由DNA局部三维构象决定，引入DNA结构特征可提升结合位点预测精度。
   - **初步方法**: 使用MD模拟或RNAfold/DNAfold类工具生成DNA结构集合，提取螺旋参数（roll, tilt, twist）、弯曲角、沟宽等特征，与TF蛋白结构特征（表面静电势、形状互补性）融合，训练机器学习模型（如XGBoost或图神经网络）预测TF-DNA结合亲和力。
   - **验证方式**: 在公共TF-DNA结合数据集（如JASPAR、CIS-BP）上对比加入结构特征前后的AUC/PRC；对预测的高置信位点进行EMSA验证。
   - **创新状态**: unverified

2. **候选名称**: 小分子配体调控TF-DNA结合的动力学筛选
   - **来源局限/观察**: 本文发现OTC结合稳定适配体构象从而增强VHH6结合（koff降低）。TF-DNA互作中，小分子代谢物可能通过类似机制调控结合。
   - **核心假设**: 特定小分子可通过稳定DNA构象增强或抑制TF-DNA结合，且该效应可通过SPR动力学参数（koff变化）检测。
   - **初步方法**: 选择已知TF-DNA系统（如p53-DNA、NF-κB-DNA），在SPR缓冲液中加入候选小分子库（如代谢物、药物），高通量筛选koff变化；对阳性小分子进行MD模拟验证其DNA构象稳定化机制。
   - **验证方式**: SPR动力学比较；MD模拟结合自由能计算；细胞报告基因实验验证功能影响。
   - **创新状态**: unverified

3. **候选名称**: AlphaFold3-MD联合的TF-DNA复合物结构精修
   - **来源局限/观察**: 本文AlphaFold3预测pTM=0.5/iPTM=0.48，精度有限；TF-DNA复合物预测可能面临类似问题。
   - **核心假设**: AlphaFold3预测的TF-DNA复合物结构可作为MD模拟初始构象，经显式溶剂MD精修后可获得更可靠的结合界面信息。
   - **初步方法**: 对已知TF-DNA复合物（如Zif268-DNA、GCN4-DNA）进行AlphaFold3预测，以预测结构为起点进行μs级MD模拟，比较精修前后与实验结构的RMSD、界面接触残基一致性。
   - **验证方式**: 与PDB实验结构对比；计算结合自由能（MM-PBSA）与实验KD相关性。
   - **创新状态**: partially checked（AlphaFold3-DNA预测已有文献，但MD精修流程未系统验证）

4. **候选名称**: cDNA display筛选TF-DNA高亲和力变体
   - **来源局限/观察**: 本文用cDNA display筛选DNA结合VHH；该方法可反向用于筛选TF突变体。
   - **核心假设**: 通过cDNA display可筛选出对特定DNA序列亲和力显著提高的TF变体，用于合成生物学工具开发。
   - **初步方法**: 构建TF（如dCas9、锌指蛋白）突变文库，以目标DNA序列为靶标进行cDNA display筛选；对富集变体进行SPR亲和力测定和特异性验证。
   - **验证方式**: 与野生型TF比较KD、特异性（突变DNA结合）；细胞中报告基因活性检测。
   - **创新状态**: unverified

5. **候选名称**: DNA适配体构象集合的增强采样与VHH识别机制研究
   - **来源局限/观察**: 本文通过PAGE和AlphaFold3间接推断适配体构象变化，但缺乏原子级动态信息。
   - **核心假设**: 增强采样MD（如副本交换、元动力学）可揭示OTC结合诱导的适配体构象系综变化，解释VHH6选择性识别的分子机制。
   - **初步方法**: 对OTC适配体进行无配体与有配体MD模拟，使用元动力学采样自由能面，识别关键构象态；将VHH6对接至不同构象态，计算结合能差异。
   - **验证方式**: 模拟预测的构象变化与PAGE迁移率变化对比；VHH6突变体实验验证关键残基。
   - **创新状态**: unverified