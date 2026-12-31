<div align="center">

# 范珣枭 · Xunxiao Fan

**用确定性代码给大模型兜底，用实证评测量出模型的真实边界**

<sub>Deterministic guardrails for LLM agents · Empirical evaluation of what LLMs can and cannot do</sub>

<br>

![Open to Internship](https://img.shields.io/badge/Open%20to-Internship-2ea44f?style=flat-square) ![Available Now](https://img.shields.io/badge/Available-Now-0969da?style=flat-square) ![Base Beijing](https://img.shields.io/badge/Base-Beijing-8250df?style=flat-square) ![9+ Months](https://img.shields.io/badge/Duration-9%2B%20months-bf8700?style=flat-square)

</div>

---

### 关于我

- **求职方向**：AI 产品（Agent / 模型评测方向）· 大模型评测 · 数据分析实习。可立即到岗，Base 北京，每周 5 天，可连续实习 9 个月以上
- **教育背景**：四川农业大学 农林经济管理 本科（2023–2027）→ 哈尔滨工业大学 公共管理学 学术硕士（2027 级，推免）
- **研究成果**：SCI JCR Q1 第一作者论文 1 篇（*Agriculture*, 2026）；研究入选第 18 届 CAER-IFPRI 国际学术年会
- **开源作品**：独立设计、开发并开源 5 个项目，包括 1 个已上线 C 端 AI 应用、2 个大模型评测研究和 2 个 AI Agent 质检工具

---

### 已上线 C 端 AI 应用

#### [wardrobe-maxwear-agent](https://github.com/xiaozi1026-star/wardrobe-maxwear-agent) · 买衣服前的试搭决策工具（[在线体验](https://www.modelscope.cn/studios/xiaozi1230/maxwear-wardrobe)）

- **做了什么**：网购看中一件衣服拿不准要不要买时，结合衣柜旧衣和全国 343 座城市气候，在 2.5D 试衣台上直接叠穿试搭，算出一年真能多穿几天；旧衣够穿就穿出一套现有旧衣劝你省钱。先用冷暖热阻和合身松量把穿不上的组合筛掉，再用端侧离线小模型排序，并支持按需开启脱敏云端精排
- **结果**：在淘宝中文套装三级零交集盲测（2,305 题）上，端侧 **115 KB** 蒸馏模型准确率从规则基线 **30.50% 提到 55.36%**（**+24.86pp**，AUC **0.7366**）；Polyvore 零重叠服装集（3,845 题）从 **24.40% 提到 40.91%**；5 城衣橱硬红线 **0 违规**，**188 项**自动化测试全通过，已零成本部署至魔搭创空间

### 大模型评测与实证研究

#### [doubao-c-end-mini-eval](https://github.com/xiaozi1026-star/doubao-c-end-mini-eval) · 豆包 vs DeepSeek 盲评，以及 AI 裁判靠不靠谱

- **做了什么**：关闭深度思考后，两个模型谁更守规矩？自建 20 道原创硬约束题，先做人工单盲评审，再让 AI 裁判正反序各评一轮做交叉验证
- **结果**：硬约束通过率 **90% vs 80%**；发现 AI 裁判有“平局厌恶”，对错判定上人机一致率 **92.5%**，胜负判定上只有 **25%**

#### [llm-farmer-survey-eval](https://github.com/xiaozi1026-star/llm-farmer-survey-eval) · 大模型扮演农户答问卷，能替代真实调查吗

- **做了什么**：以 766 户四川稻农入户调查为基准，做三档画像信息量的消融实验，并和统计模型基线对比
- **结果**：补充村庄与政策情境后，群体偏差从 **23pp 降到 12pp**，但个体判别力几乎没变（MCC **0.23 → 0.25**）；态度题回答趋同，方差只剩真实的 **27%–55%**

### AI Agent 质检工具（开源）

#### [paper-to-defense-ppt](https://github.com/xiaozi1026-star/paper-to-defense-ppt) · 论文一键生成可编辑的答辩 PPT

- **做了什么**：AI 做的答辩 PPT 常有字太小、改不动、数据和论文对不上、盖住学校模板等问题。这个工具从论文生成可直接编辑的 PPT、逐字稿和问答预案，并用脚本自动检查字号、数据一致性和模板合规
- **结果**：经 **3 轮外部代码审查**迭代到 v1.1.0；**9 项**自动化测试，Windows / Ubuntu 双平台 CI；已用于本人本科答辩（19 页）

#### [prose-ratchet](https://github.com/xiaozi1026-star/prose-ratchet) · 大模型改写报告的自动验收工具

- **做了什么**：让大模型润色实验报告时，它常把数字改错、把结论改反。这个工具锁住表格、代码等不该动的部分，逐项核对改写前后的数值、单位、指标和否定词，不合格就打回重改
- **结果**：在 **60 组**跨领域对抗样本上，篡改拦截率 **92.5%**（正则基线 45%），合法改写放行率 **95%**；单次核验不到 0.1 秒，零第三方依赖

---

### 技能

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white) ![Stata](https://img.shields.io/badge/Stata-1A5F91?style=flat-square) ![LLM Evaluation](https://img.shields.io/badge/LLM-Evaluation-ff6f00?style=flat-square) ![Agent Skills](https://img.shields.io/badge/Agent%20Skills-Claude%20Code%20%7C%20Codex%20%7C%20Cursor-6f42c1?style=flat-square) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

- **评测方法**：评测集设计、人工盲评、LLM-as-a-Judge 偏差检验（位置偏差、平局倾向、篇幅偏好）、消融实验
- **数据与统计**：计量经济学（Logit / OLS / IV / 2SLS）、MCC 等分类指标、田野调查（个人完成 200+ 份问卷、8000+ 分钟访谈）
- **工程**：Python CLI 工具开发、自动化测试与 CI、PPTX / PDF 文档处理

<div align="center">
<sub>每个项目的完整方法、实验数据和复现步骤都在对应仓库的 README 中</sub>
</div>
