# 投稿记录 (Submission Log)

> 逐次投稿的事实台账：目标刊、级别、日期、稿件版本、结果、原因、下一步。
> 配合「投稿漏斗」串行策略使用（一稿一投，被拒即转，见文末）。
> 期刊级别以本人学校《计算机科学与技术》T4+ 毕业名单为准；推荐清单见
> `/Users/bytedance/WorkSpace/DPRNet/DPRNet_投稿推荐.csv`。
> 各次投稿的完整本地材料统一存放在 `paper/submissions/`，目录索引见其中
> `README.md`。
> **2026-12-17 最新状态**：**#5 Applied Sciences（MDPI，T3，SCIE，`applsci-4813382`）收到 Editorial Pre-Check 退修通知（状态 `Pending resubmission`，要求 3 天内重交，约 2026-12-20 前）**。学术编辑仅提出 1 条方法学意见：要求澄清最终 checkpoint 选点方式并解决选点与评测数据集重叠问题，最好改用独立于测试基准的 checkpoint 报告关键对比。**v2 修订包已完成独立编译验证（17 页 0 告警）**，主表采用**固定评测终点**（`×2@800k / ×3@250k / ×4@250k`）并对齐归档评测，三种子消融沿用作者确认的 `250k` 汇总，正文与回复信披露 `×3/×4` 初始化仍沿用此前参考评测基准选出的 `×2@792.5k` 权重，成品与回复信位于 `paper/submissions/05_applied_sciences_2026-12-15/v2_precheck_2026-12-17/`，待作者在 SuSy 上传重交。以下 12 月 13 日记录留作历史。
> 2026-12-13：TVCJ 仍在审，**未撤稿、未转投**。在审稿指标与其所引原始日志存在差异，需要先由作者核实并联系编辑。新的 Applied Sciences / IEEE SPL 双路线、数据明细与审阅副本见[本次改投资料](../revisions/2026-12-13/README.md)；下文以往推断、时间和推荐顺序仅代表当时判断。
> 作者补充：此前已两次邮件催询进度，均未收到回复，发送日期及正文未提供。下面提到的 11 月草稿是当时留档，不据此推断上述两封信的日期或内容。已准备[出版社支持工单草稿](../revisions/2026-12-13/TVC_support_request.txt)，尚未提交。

---

## 投稿一览表

| # | 目标刊 | 级别 | 出版社 | 投稿日 | 稿件版本 | 状态 | 结果日期 | 结果 |
|---|---|---|---|---|---|---|---|---|
| 1 | Neurocomputing | T2 | Elsevier | 2026-07-29 | `main_els`（elsarticle 单栏） | ❌ Desk reject → **拒绝转投(ATS Declined)** | 2026-08-01 | 编辑初筛拒稿，转投候选无对口刊，已选 Do not transfer |
| 2 | **Machine Vision and Applications (MVAP)** | T4 | Springer | **2026-08-02** | `main_springer`（价值锚点重构版） | ↩️ **作者主动撤稿** | **2026-09-01** | 撤稿时页面仍显示 `With editor`；因毕业时限不能接受预期长周期而撤回，非拒稿 |
| 3 | **Computers & Graphics** | T4 | Elsevier | **2026-09-23** | `main_cag_anonymous`（双栏、行号、双匿名） | ❌ **Desk reject** | **2026-09-23** | 稿号 `CAG-D-26-01076`；未外审，仅因 scope mismatch |
| 4 | **The Visual Computer (TVCJ)** | T3 | Springer | **2026-09-29** | `submissions/04_the_visual_computer_2026-09-29`（实名主稿 + 可编辑源 ZIP） | ↩️ **作者主动撤稿** | **2026-12-15** | 10-21 后长期无更新且两次催稿未复；12-14 发正式撤稿信并开支持工单 `#12194738`，12-15 16:10 收到 Springer Nature 书面确认已撤回（非拒稿） |
| 5 | **Applied Sciences** | T3 | MDPI | **2026-12-15** | `submissions/05_applied_sciences_2026-12-15/v2_precheck_2026-12-17`（v2 固定终点版 17 页 PDF + LaTeX 源 ZIP） | ✏️ **Pending resubmission**（Pre-check v2 已备妥，待 3 天内重交） | — | 稿号 **`applsci-4813382`**；12-17 收到学术编辑 Pre-check 意见（checkpoint 选点独立性）；v2 主表按已归档终点评测报告（`×2@800k / ×3@250k / ×4@250k`），说明微调初始化的历史选点；目标 2027-03 前在线见刊 |

---

## 详细记录

### 投稿 #1 — Neurocomputing（Elsevier，T2）

- **稿件编号（Ms. Ref. No.）**：`NEUCOM-D-26-16600`
- **标题**：Dynamic Prototype Routing for Lightweight Image Super-Resolution
- **通讯作者**：Hainan Huang（黄海南），China University of Geosciences (Wuhan)；第二作者 Xiang Li（李向）
- **投稿日期**：2026-07-29
- **投稿稿件**：`paper/main_els.tex` → `submit/` 套装（`manuscript_latex_source.zip` / `main_els.pdf` / `abstract.docx` / `highlights.docx` / `cover_letter_neurocomputing.txt`）
- **投稿系统**：Elsevier 新版 "Upload your submission files"（非旧 Editorial Manager 界面）
- **投稿元数据**：subject area = Computer Vision；关键词 6 个；competing interest 在系统内勾选"无"确认。
- **结果**：2026-08-01 收到**编辑级 desk reject**（初筛未送外审）+ **Article Transfer Service (ATS)** 转投 offer。
- **拒稿理由（原文）**：
  > "This paper looks like a fairly straightforward application of existing algorithms.
  > The distinctive contributions to Neural Networks or Learning systems are weak.
  > We receive a much larger number of papers than we are able to accept."
- **转投 offer**：可免重投/免重排把稿件与信息转到另一本 Elsevier 期刊；**答复截止 2026-08-30 23:59**；不保证录用。
  - Agree to Transfer / Decline to Transfer 二选一。
- **归因分析**：Neurocomputing 定位为"神经网络/学习系统"的方法贡献；本文是 CV/图像超分的**工程模块替换**且精度**追平** CATANet，编辑判定对该刊读者的**新意/契合度不足**。属**范围契合 + 新意感知**问题，与既有软肋（"追平精度 + 更重"）一致，非数据/写作硬伤，且未进外审。

#### 针对本次拒稿的决策（待用户确认执行）

1. **ATS 硬规则**：转投目标**必须在 T4+ 名单内**，且应为 **CV/图像类**期刊（勿转通用 ML/NN 刊，会撞同一"新意不足"墙）。
   - 若 ATS 选刊页提供 **CVIU** 或其他 T4+ 的 CV/图像刊 → 可转投（省重排）。
   - 若只提供非名单刊或通用 ML 刊 → **Decline**，改重新投稿。
2. **投稿前必做（无论转投/重投）**：
   - **价值锚点重构**：Abstract/引言/效率段把卖点从"追平精度"改为"可解释、抗坍缩的置信度路由 + 即插即用 + 3-seed 扎实消融，仍显著轻于 SwinIR/SRFormer-light"。
   - **换针对性 Cover Letter**：正面预防"新意不足"质疑，突出 DPR 的机制贡献而非精度碾压。
3. **当时的下一落点（若 Decline）**：CVIU（T3/Elsevier/免费/可复用
   elsarticle）为首选；备选 The Visual Computer（T3/Springer/免费）和
   Machine Vision and Applications（T4/Springer/免费）。该历史排序已由后续
   实际投稿结果和 2026-09-24 严格范围复核取代。

#### 执行记录（2026-08-01）

- **ATS 决定：Declined（选 "Do not transfer submission"）**。转投页给出的 10 个候选刊经真实 T4+ 名单核对：
  - 在名单内的仅 Pattern Recognition(T1)、Neural Networks(T2)、Big Data Research(T2)；
  - 其余 7 个（Array/Displays/BSPC/ISWA/Franklin/NLP Journal/Systems&Soft）**均不在名单**，投了不计入毕业；
  - Pattern Recognition 虽 T1 达标，但对"追平型"稿件 desk/审稿风险高；Neural Networks/Big Data 与 #1 同属"通用 NN/学习"错配方向。
  - 结论：无"名单内 + CV/图像对口 + 现实可中"的转投目标 → 拒绝转投，改重新投稿。
- **价值锚点重构（已完成，投稿前必做项①）**：改 `sections/0_abstract.tex` 摘要 + `sections/1_introduction.tex`「Our approach」段，把叙事从"精度追平"移到**"机制层面贡献：把 center-based 路由改造为 confidence-aware 路由；即插即用；三-seed 受控消融隔离各设计；改进归因于路由设计而非增容"**。效率段末句已有"trade a modest cost increase ... for an interpretable, confidence-aware routing"表述，保留。
  - 摘要重排后压到 246 词（≤250 限制），`main_els` 重编译 37 页、0 undefined。
  - 同步 `make_docx.py` → 刷新 `submit/abstract.docx`（246 词）与整套 `submit/` 投稿件。
- **推荐表已按真实名单重建**：`DPRNet_投稿推荐.csv` 现以 CVIU / The Visual Computer / RTIP / MMTA / MVAP / IET-IP / PRL 等**名单内 CV/图像刊**为主，并显式标注"避免"档（Neurocomputing/Neural Networks/ASOC 通用 NN 方向；TIP/TPAMI/CVPR 冲顶）。

#### 决策更新（2026-08-01，晚）：改投两个免费 Springer 刊，"先投一个、被拒即转"

- **背景**：用户先接受 ¥7000–10000 版面费，后明确"**我需要的只是中稿概率高的期刊**"；且核实 **IET Image Processing 实为纯 Gold OA、APC≈$2800≈¥2万（超预算，无免费通道）**，故放弃 IET-IP。
- **决策**：不再走 Elsevier CVIU（避免与 #1 同体系连续 desk reject 风险），改为**两个免费 Springer 刊并行准备、串行投递**：
  - **首投 = MVAP（Machine Vision and Applications，T4，Springer，免费）**——达标即毕业，且刊名直指 machine-vision applications，与本文"实用轻量 SR 模块"较契合。
  - **备投 = The Visual Computer（TVCJ，T3，Springer，免费）**——MVAP 被拒即转，稿件与作者信息零重排。
- **稿件**：新建 `paper/main_springer.tex`（两刊共用）。因 `sn-jnl.cls` 不在 CTAN、本环境联网获取全部失败，改用标准 `article` 12pt 单栏类——Springer 首投接受可编辑源、不强制模板，录用后再套 `sn-jnl.cls [iicol]`。字体上用 `lmodern`+`T1` 绕过沙箱 pk 位图生成限制。**编译通过：33 页、0 undefined、44 条参考文献。**
- **两封 Cover Letter 已就绪**：`cover_letter_mvap.txt` / `cover_letter_tvcj.txt`——正面预防"新意不足"（直述 TAB 四点缺陷 + DPR 机制贡献 + 即插即用可复用 + 诚实的精度/效率刻画 + 3-seed 消融）；仅刊名与"契合段"不同，稿件标题/作者一字不改。
- **投稿套装**：`make_springer_kit.sh` →
  `submissions/02_machine_vision_and_applications_2026-08-02/`
  （`main_springer.pdf` 单一 PDF 主稿 + `manuscript_latex_source.zip` 可编辑源 +
  MVAP cover letter + `README.txt`）。源 zip 已独立 test-compile 通过 33 页，
  证明自洽。Springer 声明（作者贡献/competing interest/data availability）
  已在稿件 back matter，无需单独文件。

- **~~待办（投稿前必做项②）~~**：~~起草 CVIU 版 Cover Letter~~ → 已由 MVAP/TVCJ 两封 Cover Letter 取代（CVIU 路线已弃用）。

---

### 投稿 #2 — Machine Vision and Applications（Springer，T4）↩️ 已撤稿

- **标题**：Dynamic Prototype Routing for Lightweight Image Super-Resolution
- **通讯作者**：Hainan Huang（黄海南），China University of Geosciences (Wuhan)，`huanghainan.7@cug.edu.cn`；第二作者 Xiang Li（李向）
- **投稿日期**：**2026-08-02**
- **投稿系统**：Springer Nature 新版投稿平台 `submission.springernature.com`（已取代旧 Editorial Manager）
- **Article type**：**Research**（非 Brief Report——后者篇幅受限会逼砍消融，而消融是本文对抗"新意不足"的核心武器）
- **投稿稿件**：`paper/main_springer.tex` →
  `paper/submissions/02_machine_vision_and_applications_2026-08-02/` 套装
  - 主稿以 **LaTeX 源 zip**（`manuscript_latex_source.zip`，含预编译 `.bbl`）上传，平台服务端自行编译（新版平台要求可编辑源，非传 PDF）。
  - Cover letter：`cover_letter_mvap.pdf`（本轮新建 `.tex` 源编译，2 页 PDF 文件上传）。
- **投稿页逐项决策（备查/备投复用）**：
  - **Files**：传 LaTeX 源 zip；Figures and tables / Supplementary material 初投不单独上传（图已在 zip 内，录用后才需高清原图）。
  - **Details**：Title/Abstract 与稿件逐字一致（页面强校验）；Collection 留空（非专刊）。
  - **Authors**：Given=Hainan / Family=Huang（首字母大写）+ 机构邮箱；Add another author = Xiang Li；主单位 China University of Geosciences (Wuhan)。
  - **Author Contributions Statement**：用 initials 叙述（H.H. 实现+全部实验+画图+初稿；X.L. 指导+经费+定稿；All authors approved）——此栏会**取代**稿件内 CRediT 作为发表版。
  - **Third party material**：选 **No**（结果图为自制、底图为公开 benchmark 且正文已 `\cite` 六个数据集，无需版权许可）。
  - **Competing interests**：无；**Data availability**：公开数据集、无新数据、代码因机构限制不公开。
- **稿件技术要点**：标准 `article` 12pt 单栏（`sn-jnl.cls` 不在 CTAN 无法获取，Springer 首投不强制模板）；`lmodern`+`T1` 绕过沙箱 pk 字体生成；复用全部 shared sections/tables/figures + 价值锚点重构版摘要/引言。编译 **33 页、0 undefined、44 条参考文献**。
- **撤稿前状态**：页面显示 **With editor**，未显示已进入同行评审。
- **撤稿日期**：**2026-09-01**。
- **撤稿性质**：作者因毕业时间约束主动撤回，**不是编辑拒稿**；原投稿不得与下一刊形成重叠投稿。
- **撤稿后状态**：用户已确认撤稿完成，可以开始下一刊投稿流程。
- **下一步**：转投 **Computers & Graphics**。现有 Elsevier 稿件可作为基础，但该刊采用双匿名评审，不能直接上传当前含作者身份的 `main_els.pdf`。

---

### 投稿 #3 — Computers & Graphics（Elsevier，T4）❌ Desk reject

- **选择理由**：学校名单名为 `COMPUTERS & GRAPHICS-UK`，T4；选择订阅发表路线无 APC。已核验的历史指标约为实质审稿 78 天、投稿到录用 105 天，但不保证单篇时长。
- **投稿入口**：<https://www.editorialmanager.com/CAG>
- **评审方式**：双匿名。匿名主稿必须删除作者、单位、邮箱、致谢、基金及其他可识别身份的信息；作者信息单独放入 title page。
- **当前可复用基础**：`main_els.tex`、`preamble_els.tex`、共享的 sections/tables/figures、`highlights_els.txt` 和利益冲突声明。
- **正式稿号**：`CAG-D-26-01076`。
- **投稿日期**：2026-09-23。
- **结果日期**：2026-09-23。
- **结果**：Editor-in-Chief 编辑初筛拒稿，未送外审。
- **拒稿原因**：编辑认为稿件的轻量图像超分主题与 C&G 以交互式计算机图形学、
  可视化、虚拟环境和 CG 应用为核心的 Editorial Scope 匹配度低。决定信明确说明
  该决定不反映技术价值或内在质量，而是完全基于 scope and adequacy。
- **作者元数据**：Hainan Huang（通讯，`huanghainan.7@cug.edu.cn`）；
  Xiang Li（`lixiang@cug.edu.cn`）。共同单位为 School of Computer Science,
  China University of Geosciences (Wuhan), Future City Campus,
  No. 68 Jincheng Street, East Lake High-tech Development Zone, Wuhan,
  Hubei 430078, China。
- **投稿包状态（2026-09-23）**：
  `paper/submissions/03_computers_and_graphics_2026-09-23/` 已重新生成，包含匿名主稿、
  title page、匿名 cover letter、highlights、Declaration of Interest、生成式 AI
  声明、审稿人字段参考和上传说明；cover letter 与利益声明日期均为
  September 23, 2026。
- **推荐审稿人**：优先 Radu Timofte（德国）和 Kyoung Mu Lee（韩国）；
  备选 Yapeng Tian（美国）和 Pier Luigi Dragotti（英国）。机构邮箱、推荐理由
  与官方来源见 `paper/reviewer_suggestions_cag.txt`。作者报告无已知排除或
  利益冲突，并按期刊规则确认近三年内无合作关系。
- **排版与验证**：匿名主稿为双栏 16 页，带行号，References 从第 13 页开始；
  cover letter 已解释略超通常 12 页建议的原因。编译无 error、未定义引用或
  Overfull box，PDF 正文与 metadata 未检出作者身份。
- **提交文件类型**：Anonymised Cover Letter、Declaration of competing interests、
  Manuscript without author details、Highlights、Title page with author details。
- **审批 PDF**：
  `paper/submissions/03_computers_and_graphics_2026-09-23/CAG-S-26-01680.pdf`，
  21 页；逐页核验内容完整，匿名主稿未检出作者身份。该文件名不是正式稿号；
  当前仓库未保留该系统生成文件，仅保留本核验记录。
- **转投邮件**：Elsevier Transfer Your Manuscript Service 已发送候选刊推荐；未核验
  学校名单、方向和周期前不接受 transfer，无合适候选时选择 `Decline all`。
- **下一步**：改投 The Visual Computer；不申诉、不向 C&G 重投。
- **官方要求**：<https://www.elsevier.com/journals/computers-and-graphics/0097-8493/guide-for-authors>

---

### 投稿 #4 — The Visual Computer（Springer，T3）↩️ 已撤稿（2026-12-15）

- **名单匹配**：学校名单以 JCR 题名 `VISUAL COMPUTER` 登记，级别 T3；对应
  Springer 现刊名 The Visual Computer。
- **选择理由**：官网 scope 明确包含 `Image and Video Processing, Restoration,
  and Enhancement`，并将 visual computing 定义为 graphics、computer vision
  与 AI 的交叉。2024--2026 年连续刊发多篇 lightweight/efficient SISR 论文，
  包括 `10.1007/s00371-024-03753-0`、`10.1007/s00371-025-03894-w`、
  `10.1007/s00371-026-04376-3` 和 `10.1007/s00371-026-04357-6`。该证据是稳定
  同类发表记录，不再依赖单篇先例。
- **费用**：Hybrid；录用后选择 subscription publishing，无 APC。
- **投稿日期**：2026-09-29。
- **Submission ID**：`b1c6e861-7da7-4e0d-bd7d-78c1af65f32a`；版本 `v.1.0`。
  该 UUID 是当前 Springer 投稿标识，不等同于后续可能分配的期刊正式稿号。
- **当前状态（2026-11-19 核查）**：`Your submission is in peer review`。
  `Technical check`、`Editorial assignment` 和 `With editor` 均已完成，稿件已通过
  技术检查和编辑初筛并进入外审。
- **审稿进展（2026-11-19 核查）**：编辑已邀请超过 10 名审稿人，2 名接受邀请，
  已收到 1 份审稿报告；尚未显示编辑决定。2026-10-16 留档时为 1 人接受邀请，
  未显示报告提交。
- **页面最后更新**：`21 October 2026`。不能据此确定报告提交日期或判断此后是否
  仍有审稿活动。
- **投稿包状态（2026-09-29）**：
  `paper/submissions/04_the_visual_computer_2026-09-29/` 已生成，包含 33 页实名主稿、
  可编辑 LaTeX 源 ZIP、单页 cover letter（PDF/TXT）、可复制投稿元数据、两位作者
  50--100 词简介、上传说明、提交确认记录及 Springer 生成的审稿 PDF。
- **系统提交核验**：源 ZIP 被识别为 70 个文件，LaTeX 转换成功；服务器生成 PDF
  为 33 页，提取文本与本地 PDF 完全一致，首页栅格一致。
- **提交元数据**：Article type = Research；single-anonymous review；
  Hainan Huang 为 Primary corresponding author，ORCID `0009-0002-6971-4311`；
  Xiang Li 为第二作者。两位作者均关联计算机学院未来城校区完整地址。
- **声明与选项**：无利益冲突、无重复发表、无第三方授权材料、使用公开研究数据、
  无外部资助；拒绝 Research Square / In Review 预印本公开。
- **已完成的投稿前更新**：
  1. Cover letter 日期更新为 September 29, 2026，并明确对应 TVCJ 的
     `Image and Video Processing, Restoration, and Enhancement` scope；
  2. 作者单位更新为 School of Computer Science / Future City Campus，Xiang Li
     邮箱更新为 `lixiang@cug.edu.cn`；
  3. 两位作者 biography 已生成，分别为 57 和 59 词；
  4. 主稿声明补齐 funding 和生成式 AI 辅助说明；完整可编辑源文件已打包并验证。
- **作者简介与照片**：初投系统未提供上传字段，因此没有作为 supplementary/related
  file 强行上传；如技术检查或修回阶段要求，使用已准备的简介并补交真实黑白证件照。
- **下一步**：考虑已投稿 51 天及毕业时间约束，建议礼貌询问一次进度。
  官方联系邮箱为 `visualcomputer@miralab.ch`；英文询问草稿
  `status_inquiry_2026-11-19.txt` 已准备但未发送。若发送后 7--10 个工作日无回复，
  可沿原线程跟进一次；继续保持一稿一投。
- **风险边界**：
  - 本轮投稿已通过编辑初筛，先前的 scope desk-reject 风险不再是当前阶段的主要
    风险。
  - 主要风险已转为外审中的创新性和技术判断：DPRNet 相对 CATANet 的 PSNR 提升
    较小且计算量略高，需在可能的修回中继续突出 confidence-aware routing、
    动态原型和三随机种子受控消融。
  - 当前 2 名接受邀请，已收到 1 份报告；可能仍在等其余报告或编辑处理，具体原因
    未确认。报告数量不表明报告倾向，也不能据此预测首轮决定日期。
  - 官网的首决定中位数约 3 天包含 desk reject，不代表外审或录用周期；既有近期
    样本中位数约 77 天也只是小样本历史，不是承诺。
- **备选顺序**：IJPRAI（T4，US$100 不可退投稿费）→ Algorithms（T4，
  CHF 1800 APC，付费快线）。两刊官网均明确覆盖图像处理/计算机视觉，且分别有
  至少 4 篇和 3 篇 2024--2026 直接 SR 论文；Algorithms 当前为 ESCI，付费投稿前
  需确认学院是否另有 SCIE 硬要求。
- **撤稿记录（2026-12-14 至 2026-12-15）**：
  - 2026-12-14：因 2027 年 3 月前在线见刊毕业时限且两次催稿无回复，征得共同作者同意后由通讯作者邮箱 `huanghainan.7@cug.edu.cn` 向 `visualcomputer@miralab.ch`（抄送 `lixiang@cug.edu.cn`）发送正式撤稿邮件，并于同日提交 Springer Nature 官方支持工单（**Ticket ID `[#12194738]`**）。当晚 20:17 收到 Publishing Support（Jerwin Ellima，`journalsubmissions@springernature.com`）人工受理回复，确认已转交 TVC 编辑团队处理。
  - 2026-12-15 16:10：收到 Springer Nature Submissions（Bhuvaneswari Rangasamy，`bhuvaneswari.rangasamy@springernature.com`）正式书面确认邮件（主题 `Re: Dynamic Prototype Routing for Lightweight Image Super-Resolution has been removed from our system`），明确确认稿件已撤回且移出审理系统。
- **结案状态**：已正式撤回结案，并于同日（2026-12-15 21:22）转投 **#5 Applied Sciences**（`applsci-4813382`）。
- **官方页面**：
  - <https://link.springer.com/journal/371/contact-the-journal>
  - <https://www.springer.com/journal/371>
  - <https://www.springer.com/journal/371/submission-guidelines>
  - <https://www.springer.com/journal/371/how-to-publish-with-us>

### 投稿 #5 — Applied Sciences（MDPI，T3，SCIE，常规栏目）

- **稿件编号（Manuscript ID）**：`applsci-4813382`
- **标题**：Confidence-Guided Token Routing with Image-Specific Prototypes for Lightweight Image Super-Resolution
- **栏目 / 稿件类型**：`Computing and Artificial Intelligence`（常规栏目，未选 Special Issue）/ `Article`
- **投稿时间**：2026-12-15 21:22 CST（13:22 UTC），平台 MDPI SuSy
- **当前状态**：`Pending resubmission`（2026-12-17 收到 Editorial Pre-Check 退修通知，Assigned Editor: Weishi He，3 天内截止；v2 修订包已备妥待重交）
- **状态时间线**：
  - `2026-12-15 21:22 CST`：`Submitted / Pending Pre-check`（截图 `submission_confirmation_2026-12-15.png`）
  - `2026-12-16 19:32 CST`：`Pending editor decision`（截图 `status_pending_editor_decision_2026-12-16.png`；距投稿约 22 小时，尚未经过外审，属于 MDPI 初检后的学术编辑/栏编送审前初筛决定阶段，暂未收到正式决定邮件或外审意见）
  - `2026-12-17 CST`：`Pending resubmission`（Editorial Pre-Check，Assigned Editor `Weishi He`；邮件归档 `precheck_revision_email_2026-12-17.txt`，系统截图归档 `status_pending_resubmission_2026-12-17.png` / `academic_editor_comment_2026-12-17.png` / `resubmit_upload_form_2026-12-17.png`；已按「固定最终迭代协议」完成 v2 修订、零告警编译与逐点英文回复信，归档 `v2_precheck_2026-12-17/`，待重交）
- **通讯作者**：Hainan Huang（Mr.，`huanghainan.7@cug.edu.cn`，ORCID `0009-0002-6971-4311`）；第二作者 Xiang Li（`lixiang@cug.edu.cn`）
- **共同单位**：School of Computer Science, China University of Geosciences (Wuhan), Future City Campus, No. 68 Jincheng Street, East Lake High-tech Development Zone, Wuhan 430078, China
- **本地归档**：`paper/submissions/05_applied_sciences_2026-12-15/`（含 17 页编译定稿 `DPRNet_Applied_Sciences.pdf`、9.24 MB 完整 LaTeX 源包 `DPRNet_Applied_Sciences_source.zip`、正式单页 `Cover_Letter_DPRNet_Applied_Sciences.pdf`、字段卡、推荐审稿人清单、提交确认记录、确认页截图 `submission_confirmation_2026-12-15.png` 与 2026-12-16 状态截图 `status_pending_editor_decision_2026-12-16.png`）
- **核心数值口径**：沿用作者确认值（Urban100 ×2/×3/×4：`33.15 / 29.06 / 26.89 dB`，×4 SSIM `0.8089`，`660 K` 参数；Manga109 ×4：`31.32 dB / 0.9181`；三随机种子 ×4 C1 消融：DPR `26.87±0.02` vs EMA `26.76±0.06` dB on Urban100，`32.57±0.02` vs `32.51±0.04` dB on Set5）。独立 `latexmk` 验证 0 Error / 0 Undefined / 0 Overfull / 0 Underfull。
- **关键提交选项**：
  - `Published materials`: No；`Recruiting Reviewers`: Yes（加速编审认领）；`Open Peer-Review`: No；`Funding`: No（与正文一致）；`Alternative Journals`: No（避免自动转投至非 T3 期刊）；未选 `Preprints.org`；
  - `Data Availability`: `Original data generated = Yes`，`Publicly available repository = No`，已填入与正文逐字一致的声明（使用公开基准数据集，代码与权重因机构限制不公开）；
  - `GenAI Disclosure`: 声明使用 GPT-6 (OpenAI) 进行英文润色与结构整理（与正文一致）；
  - `APC`: `2400 CHF`（无提前收费，仅在录用后开票）。
- **推荐审稿人（5 位 MDPI 活跃超分研究者，均已核验机构邮箱；回避审稿人留空）**：
  1. Ka-Cheng Choi (`rebeccachoi@mpu.edu.mo`, Macao Polytechnic University)
  2. Yeon-Kug Moon (`ykmoon@sejong.ac.kr`, Sejong University)
  3. Jeng-Wei Lin (`jhewlin@fcu.edu.tw`, Feng Chia University)
  4. Lihua You (`lyou@bournemouth.ac.uk`, Bournemouth University)
  5. Michal Kawulok (`michal.kawulok@polsl.pl`, Silesian University of Technology)
- **后续跟进**：
  1. 提醒共同作者 Xiang Li（`lixiang@cug.edu.cn`）留意并确认 MDPI 共同作者确认邮件；
  2. 24–48 小时内关注邮箱与 SuSy 预审（Pre-check）状态，如有格式/声明补充需求当天响应；
  3. 外审返修预计 2–4 周，收到审稿意见后在 5–7 天内高质量回复以冲刺 2027 年 3 月前在线见刊。

---

## 投稿漏斗（串行策略，一稿一投）

学术论文必须**一稿一投**；被拒后**当天转投**下一个以提速。禁止同时投多个期刊/会议。

```
#1 Neurocomputing (T2, Elsevier)  ❌ desk reject 2026-08-01
      │  （价值锚点重构 + 换 Cover Letter）
      ▼
#2 Machine Vision and Applications (T4, Springer, 免费)  ↩️ 2026-09-01 作者主动撤稿
      │  （毕业时限不能接受预期长周期；非拒稿）
      ▼
#3 Computers & Graphics (T4, Elsevier, 订阅免费)  ❌ scope desk reject 2026-09-23
      │  （未外审；技术质量未被否定）
      ▼
#4 The Visual Computer (T3, Springer, 订阅免费)  ↩️ 2026-12-15 作者主动撤稿
      │  （外审 77 天无决定且两次催稿未复；工单 #12194738 次日书面确认撤回）
      ▼
#5 Applied Sciences (T3, MDPI, SCIE, 常规栏目, APC CHF 2400)  ✏️ Pending resubmission（2026-12-17 Pre-check v2 已备妥，applsci-4813382）
      │  （3 天内重交；v2 主表按归档终点评测 800k/250k/250k 报告并披露微调初始化来源；归档 paper/submissions/05_applied_sciences_2026-12-15/v2_precheck_2026-12-17/）
```

- 模板成本：TVCJ 可复用 `main_springer` 正文，但需刷新作者信息、cover letter、
  biography 和照片；IJPRAI 需换 World Scientific 格式。
- TVCJ 选择订阅发表路线，无 APC；Algorithms 是接受付费时的快速保底。
- CVPR 2027 虽在学校名单中为 T2 且 2026-11-16 截稿，但创新性风险高、最终决定
  到 2027-02-25，且评审期会阻塞期刊主线，因此不纳入快速毕业投稿漏斗。
- 详见推荐表 `DPRNet_投稿推荐.csv`（含各刊级别、费用、周期、可行性和来源链接）。
