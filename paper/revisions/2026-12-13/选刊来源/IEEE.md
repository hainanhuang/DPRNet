# DPRNet 改投：IEEE 选刊证据（2026-12-13）

**结论：保留 IEEE Signal Processing Letters（SPL）为 IEEE 组第一候选，拟选传统订阅路线，但不能把它当作限期录用保底。** 它同时满足学校表 T3、常规范围包含图像处理、近年有直接的轻量单图超分（SISR）论文、无需为开放获取付费四个条件。真正的门槛是：能否在四页技术内容里，用现有实验证明一个有区分度的贡献。GRSL 是改变研究问题才适用的条件刊；IEEE Access 的正式刊名不在所给表内。TVCJ 仍在外审；以下仅是串行备选研究，不是撤稿或投递建议。

## 1. 学校名单与稿件边界

学校证据：[《计算机科学与技术.xlsx》](file:///Users/bytedance/workspace/DPRNet/%E8%AE%A1%E7%AE%97%E6%9C%BA%E7%A7%91%E5%AD%A6%E4%B8%8E%E6%8A%80%E6%9C%AF.xlsx)，SHA-256 `ba2ab07234b9e0ecbbb9039e4600537f09ba198544b2c1c7232c8bed47734959`。用 `openpyxl` 只读遍历唯一工作表 `Sheet1`；第 1 行是「期刊名、级别、学科名称」，第 2–731 行有 730 个非空名称。以下是 **Excel 物理行号（含表头）及 A/B 列原值**，各行 C 列均为「计算机科学与技术」。

| 行 | A：原表刊名 | B | 本稿判断 |
|---:|---|---|---|
| 167 | `IEEE SIGNAL PROCESSING LETTERS` | T3 | 第一候选；“第一”是本研究排序，不是学校的排名。 |
| 151 | `IEEE GEOSCIENCE AND REMOTE SENSING LETTERS` | T3 | 遥感条件刊，不用自然图像原稿直投。 |
| 150 | `IEEE COMPUTER GRAPHICS AND APPLICATIONS` | T3 | 图形实践/交互应用条件刊；不是通用恢复算法的默认出口。 |
| 170 | `IEEE TRANSACTIONS ON CIRCUITS AND SYSTEMS II-EXPRESS BRIEFS` | T3 | 电路与系统贡献条件刊；不等同于视频技术期刊 TCSVT。 |
| 163 | `IEEE JOURNAL ON EMERGING AND SELECTED TOPICS IN CIRCUITS AND SYSTEMS` | T3 | 仅收对应 CFP 的特刊稿，无常规自由投稿路线。 |
| 无 | `IEEE ACCESS` | 无 | 用官方刊名 **IEEE Access** 在全部 730 行做整格匹配，0 条。再做 `ACCESS` 子串诊断，只命中第 277 行 `ACM SYMPOSIUM ON ACCESS CONTROL MODELS AND TECHNOLOGIES`（T4，非该刊）。 |

匹配仅做 Unicode NFKC、大小写统一、首尾/连续空白归一化，不做缩写或模糊匹配。结论限于所给学科表，不能外推到学校所有认定途径；如学院有额外认定，应以适用于本人的书面答复为准。官方英文刊名见 [IEEE Open：IEEE Access](https://open.ieee.org/publishing-options/ieee-access/)。

对照的是 [TVCJ 9 月 29 日原投稿源包](file:///Users/bytedance/workspace/DPRNet/paper/submissions/04_the_visual_computer_2026-09-29/manuscript_latex_source.zip) 的 `sections/3_experiments_setup.tex` 与 `3_experiments_efficiency.tex`：DIV2K 训练，Set5、Set14、BSD100、Urban100、Manga109，自然图像/漫画的双三次退化 ×2/×3/×4；原文明确不主张相对 CATANet 的算力优势。学科归属、算法名含“轻量”、列出 GPU 测速，都不能替代遥感、图形应用或电路贡献。

## 2. 第一候选 SPL：能投什么，代价是什么

| 项目 | 现场证据与判断 |
|---|---|
| 常规范围与初筛 | [SPS 刊页](https://signalprocessingsociety.org/publications-resources/ieee-signal-processing-letters)写明“signal, image, speech, language and audio processing”，强调原创、及时、显著。[刊级作者须知](https://signalprocessingsociety.org/publications-resources/ieee-signal-processing-letters/information-authors-spl)明确，成熟算法的直接组合、实验数据不足可能不送外审。同题先例证明有读者，不证明本稿达到创新门槛。 |
| 篇幅与入口 | 最多 **4 页技术内容 + 第 5 页仅参考文献**；题名、作者、摘要、图表、附录和证明均计入技术内容，初投双栏、单倍行距、字号至少 10 pt。作者须知明确不可付超页费换页。刊页另允许 1 页 Supplementary Material 及 1 页 Information for Reproducibility，不是额外正文。[SPS 官方投稿入口说明](https://signalprocessingsociety.org/publications-resources/submit-manuscript)单列 SPL 作者须知并链接 Author Portal。 |
| 审稿口径 | [SPS 给审稿人的指南](https://signalprocessingsociety.org/publications-resources/guidelines-reviewers)（标注更新于 2025-07）原文：“the peer review cycle for Signal Processing Letters is three weeks”。这是**审稿人一轮工作的时限**，不含编辑初筛、邀审、作者修改、可能重审和终审；不是作者三周后必收首决定或录用信。本次未取得该刊 2026 年全刊首决定或收稿至录用的中位数。 |
| 费用（美元） | 混合刊；传统订阅**不付 OA APC**，合规篇幅无强制超页费，超限是不能发表而不是加价。SPL 作者须知 `Color Graphics` 写明在线彩色图免费。2026 年选择 OA：**$2,800/篇**；[2026 逐刊价目 PDF](https://magazines.ieeeauthorcenter.ieee.org/wp-content/uploads/sites/7/IEEE-Article-Processing-Charges-List.pdf) 第 12 页为 `Signal Processing Lett., IEEE / LSP / Hybrid / $2,800`。[IEEE 年度政策](https://open.ieee.org/for-authors/article-processing-charges/)按**投稿日**定价，适用税另计；2027 年混合刊标准为 $2,995。没有把普通 Transactions 的自愿页费或超页金额算作 SPL 必付项。 |

**对本稿的取舍：** 只在能把动态原型路由解决的具体问题、相对 CATANet 的控制实验和实际开销一起放进四页时选 SPL。若必须删掉匹配条件或关键消融才能压页，保留长文路线，比用附录支撑全文唯一的贡献更合适。作者须知同时禁止在他处审理，并对既往非 scope 原因拒稿的重投提出披露/说明要求；如以后启动，应按[既往决定记录](file:///Users/bytedance/workspace/DPRNet/paper/plan/submission-log.md)核对原信，不把主动撤稿写成拒稿。

## 3. 三篇同刊直接先例：题目契合与耗时分开

下表是一般图像的轻量**单图**超分，不用人脸、视频、遥感或仅做数据蒸馏的文章凑数。IEEE Xplore 官方搜索结果提供摘要和 `Date of Publication`；Crossref 期刊端点返回相同题名、卷页、DOI 与 IEEE 文章 ID。Xplore 直抓本次未返回可读正文，故这里不声称读到了这三篇的出版版首页，也不推断是否带专题标签。

| 论文（正式刊名均为 IEEE Signal Processing Letters） | 为什么是直接先例 | 发表日期；收稿 → 录用 |
|---|---|---|
| Bingzan Liu 等，*A Lightweight Pyramid Feature Fusion Network for Single Image Super-Resolution Reconstruction*，31:1575–1579。[DOI 10.1109/LSP.2024.3410017](https://doi.org/10.1109/LSP.2024.3410017) · [IEEE](https://ieeexplore.ieee.org/document/10549769/) | PFFN 以金字塔空间特征和通道融合，在单图 SR 中比较参数、FLOPs 和重建质量。 | 2024-06-05；**两端均未取得**。 |
| Hanni Oh、Yeongje Im、Suk-Ju Kang，*CRAN: Compressed Residual Attention Network for Lightweight Single Image Super-Resolution*，32:2444–2448。[DOI 10.1109/LSP.2025.3577124](https://doi.org/10.1109/LSP.2025.3577124) · [IEEE](https://ieeexplore.ieee.org/document/11027440/figures) · [作者实验室](https://vids.sogang.ac.kr/?p=2339) | 压缩残差注意力与线性过参数化，直接比较轻量 SISR 的效率与重建效果。作者实验室的 `View` 也指向同一 IEEE 记录。 | 2025-06-06；**两端均未取得**。 |
| Ju Zhang、Baojiang Zhong、Kai-Kuang Ma，*Lightweight Single Image Super-Resolution With High-Continuity Attention*，32:2614–2618。[DOI 10.1109/LSP.2025.3584016](https://doi.org/10.1109/LSP.2025.3584016) · [IEEE](https://ieeexplore.ieee.org/document/11053699) | SDAN 用尺度双注意力连接局部与全局信息；[IEEE 摘要](https://ieeexplore.ieee.org/document/11053699/references)明确约 878 K 参数，尤其接近本稿的轻量跨区域建模问题。 | 2025-06-27；**两端均未取得**。 |

复查入口：[Crossref：SPL，按题名查轻量 SISR](https://api.crossref.org/journals/1070-9908/works?query.title=Lightweight%20Single%20Image%20Super-Resolution&rows=22)。查到的三条记录无 `accepted`；在 OpenAlex 的逐 DOI 记录中亦未取得公开 PDF URL。刊物自己的出版日、Crossref 的 `created/deposited/issued`、arXiv 上传日都不是收稿日或录用日。

## 4. 可复算的实际周期：从出版版首页取日期

| 刊物、研究与原文 | Received | Revised | Accepted | Date of publication | 收→录 / 录→发 |
|---|---|---|---|---|---|
| SPL，Cheng 等，*Quality-Assisted Domain Transfer for Fast Face Super-Resolution*。[DOI](https://doi.org/10.1109/LSP.2026.3669939) · [香港理工大学馆藏期刊版 PDF，首页 1386](https://ira.lib.polyu.edu.hk/bitstream/10397/121684/1/Cheng_Quality_Assisted_Domain.pdf)。快速**人脸** SR，是相邻任务。 | 2025-12-19 | 2026-02-16 | 2026-02-24 | 2026-03-03 | **67 / 7 天** |
| SPL，Gu 等，*Learning Adaptive Parameter Representation for Event-Based Video Reconstruction*。[DOI](https://doi.org/10.1109/LSP.2024.3433403) · [北航作者组期刊版 PDF，首页 1950](https://cvteam.buaa.edu.cn/papers/2024_SPL_Daxin.pdf)。事件视频重建，**非 SISR**；只作为同刊较慢反例。 | 2023-12-12 | 2024-05-18 | 2024-07-19 | 2024-07-25 | **220 / 6 天** |
| GRSL，Qiu 等，*Degradation-Oriented Progressive Learning for Haze-Corrupted Satellite Image Super-Resolution*。[DOI](https://doi.org/10.1109/LGRS.2024.3352731) · [武汉大学作者组期刊版 PDF，首页 6002905](https://sendimage.whu.edu.cn/wp-content/uploads/2-2024_Degradation-Oriented_Progressive_Learning_for_Haze-Corrupted_Satellite_Image_Super-Resolution.pdf)。研究卫星成像中的雾退化，既是周期样本，也是遥感贡献示例。 | 2023-10-12 | 2023-12-25 | 2024-01-08 | 2024-01-29 | **88 / 21 天** |

逐篇在首页同时核对题名、刊头、DOI、`Received / revised / accepted / Date of publication`；天数以公历日期相减，不计起始日。`Revised` 不是首决定；`Date of current version` 不作为发表日。样本是能取得出版版且已录用的目的性样本，有可获得性与幸存者偏差；不跨刊汇总，不估录用率，不将 67–220 天说成投稿等待区间或上下限。

## 5. 条件刊及 Access 对照

**第 151 行 GRSL。** [GRSS 范围页](https://www.grss-ieee.org/publications/scope-of-grsl/)明确：范围由“core contributions”而非“potential applicability”决定；通用方法即使在地球观测数据上演示，若未针对遥感特点改造也不在范围。[作者清单](https://www.grss-ieee.org/publications/checklist-for-authors/)要求方法、实验和核心结果连同参考文献、可选简介共 **≤5 页**；优先真实测量，增强方法应展示下游任务效用。纯 DIV2K/Urban100 不满足，换题目或添一张遥感图也不满足。[MambaFormerSR](https://doi.org/10.1109/LGRS.2024.3453428)（[IEEE](https://ieeexplore.ieee.org/document/10663411)，2024）是轻量**遥感** SR 先例，不是对自然图原稿的背书；其收、录日未取得。若任务包限定不增研究场景，本轮不启用。

- **周期：** [GRSL 刊页](https://www.grss-ieee.org/publications/geoscience-and-remote-sensing-letters/)写“an average turnaround time close to 30 days”；[GRSS 主编访谈](https://www.grss-ieee.org/resources/news/in-focus-publication-spotlight-series-ieee-geoscience-and-remote-sensing-letters/)称“strive for a 30 day turnaround time”。前者为概述、后者为目标，都未明确统计终点、年份及分母，不改写成 30 天首决定或 30 天录用。已发表个案的收→录为 88 天，见上表。
- **传统订阅：** 刊页明确无 OA 付款义务。前 3 页无强制页费，可自愿 $110/页；非 GRSS 会员第 4、5 页各 $230，故四页强制页费 $230、五页 $460，不能超过五页。刊页和主编访谈均称投稿时的**通讯作者**是 GRSS 会员则免这两页费用，不能把该豁免扩展为免 OA APC。2026 逐刊 PDF 第 6 页仍写 `$230/$200 Soc. Mem. Rate`，与两处 GRSS 直接说明冲突；若依赖会员减免，提交前向编辑部书面核价，预算不预扣减免。
- **OA：** 2026 逐刊表第 6 页 `LGRS / Hybrid / $2,800`，与 IEEE Open 按投稿年的 2026 标准一致。GRSL 刊页另写 `$2995` 但未标适用年份，该金额与 IEEE 2027 标准相同；不能据此覆盖逐刊 2026 定价。若实际跨年投稿，重新核价。超页与 OA 分账，非会员 2026 年五页 OA 标准预算为 $2,800 + $460 = **$3,260**，税费如适用另计。

| 其他表内条件刊 / 表外对照 | 范围、常规来稿与页数 | 时间与 2026 年作者成本（USD） |
|---|---|---|
| 150，IEEE Computer Graphics and Applications | [IEEE 正式范围](https://www.ieee.org/membership-catalog/productdetail/showProductDetailPage.html?product=PER306-ELE)：图形、可视化、VR、交互技术，强调实践与使用体验。[本刊给审稿人的须知](https://www.computer.org/digital-library/magazine/cg/reviewers)说杂志文章约 6 页，面向广泛读者；这是典型长度，不写成硬上限。现稿没有被验证的渲染或交互工作流。 | 未核到现行作者硬页限、全刊录用周期或可用的超页单价。2026 逐刊表第 3 页 `MCG / Hybrid / $2,995`；订阅不选 OA 则免 APC。会员目录的订阅标价是**读者价**，不是发表费。 |
| 170，IEEE Transactions on Circuits and Systems II: Express Briefs | [刊页](https://ieee-cas.org/publication/TCAS-II)与[投稿指南](https://ieee-cas.org/publication/TCAS-II/tcas-ii-manuscript-submission-guide)：技术需明确关联电路/系统；严格 **4.5 页内容 + 最后半页仅参考文献**。现稿无电路实现或架构层实验，不因“轻量”自动契合。 | 指南目标是**从收稿当月月底到发表 4 个月**，前提是作者立即回复，采用接受/拒绝二元决定；非四个月录用保证。传统不付 OA APC，指南称录用后向机构请求 $110/页，并非买超页；2026 OA $2,800（指南 N 节和年度表第 2 页一致）。 |
| 163，IEEE Journal on Emerging and Selected Topics in Circuits and Systems | [本刊须知](https://ieee-cas.org/publication/JETCAS/guidelines-authors)明文“only publishes papers ... in response to a specific Call-for-Papers”；[当前 CFP](https://ieee-cas.org/publication/JETCAS/jetcas-active-calls)含 AI for ICs 等，并非视觉恢复常规栏目。[投稿指南](https://ieee-cas.org/publication/JETCAS/manuscript-submission-guide)规定作者简介和照片之前 8–14 页。 | 决定日须查具体 CFP，未核到适用本稿的常规录用周期。传统免 OA APC，2026 OA $2,800（年度表第 5 页）。**超页费冲突**：年度表是 11 页后 $125/页，指南 C/H 节是 9 页后 $175/页（另提自愿 $110/页）；不采用任一金额作为确定报价。 |
| **表外** IEEE Access | [IEEE Open](https://open.ieee.org/publishing-options/ieee-access/)：覆盖 IEEE 领域的多学科、应用导向全 OA 刊。[作者清单](https://ieeeaccess.ieee.org/authors/submission-guidelines/)：研究文章无硬页限，强烈建议少于 20 页；超过 20 页可能要求压缩或说明。 | [快速审稿页](https://ieeeaccess.ieee.org/about-ieee-access/rapid-peer-review/)：平均 **4 周至接受/拒绝通知**，通常 **4–6 周从投稿至发表**，不是 4 周保录。[费用页](https://ieeeaccess.ieee.org/about/article-processing-charges/)及年度表第 1 页：无传统路线，2026 APC **$2,160/篇**，无超页费；2027 标准 $2,245。无学院书面例外时不进毕业候选。 |

费用依据统一为 [IEEE Open 分年政策](https://open.ieee.org/for-authors/article-processing-charges/)及 [IEEE Author Center 2026 逐刊 PDF](https://magazines.ieeeauthorcenter.ieee.org/wp-content/uploads/sites/7/IEEE-Article-Processing-Charges-List.pdf)（页脚 `Updated 6/11/2026`）。**APC 是录用发表时的作者费用，不是递交稿件的手续费**；按实际向 IEEE 投稿的日期选年度，不按首次投 TVCJ 的日期。报价未计当地税，不预设学校协议、折扣、全额减免；逐刊表另列的 `Repository Licensing Fee` 不是传统投稿必付费。

## 6. 毕业期限怎么用这些证据

1. **先确认截止日与证明类型。** 所给任务包未载本人确切毕业材料截止日，也未规定要录用信、正式在线（DOI）还是检索证明。三者不等价。以学院书面口径为准；若要在线，67 天样本录用后又过 7 天才发表；若要检索，本次无 DOI→检索的可靠天数。
2. **用实际可投日，而非今天倒排。** 可投日取「TVCJ 已有正式终局或书面撤稿确认」与「四页技术稿已就绪」中较晚者。举例但不假定校方日期：若材料截止 2027-02-28，从 2026-12-13 起理论上仅 77 天；即便复现 67 天的相邻 SPL 个案，也只余 10 天给原刊结案、改版和手续，若要在线更紧。同刊另有 220 天的重建样本，不能按时限反推应撤稿或必能接收。
3. **决策。** 有时间承担重审、愿意做真正的 Letter 且希望避免 OA 支出：SPL 优先。期限很紧或必须保留长文证据：不要依赖“三周”，保留在审进展并比较其他**学校已列、同题且有真实收→录记录**的期刊；不以 Access 的速度绕过学校名单，也不为 GRSL 临时冒充遥感应用。

核查边界：现场读取学校表、IEEE 学会刊页/作者须知/收费用表、Crossref 出版商元数据及作者机构保存的 IEEE 出版版。未使用第三方投稿经验估算、未把同刊相邻论文冒作同题样本；未登录投稿账户、未联系编辑、未投递、未改主稿。
