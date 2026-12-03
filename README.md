### Agent Engineering & Empirical LLM Evaluation

聚焦严肃业务与研究场景下的 **确定性大模型护栏工程（Deterministic Agent Harnesses）** 与 **可复现双盲实证评测（Empirical & Judge-Bias Evaluation）**——用可验证的硬代码门禁约束生成下限，用反事实消融与统计基准度量模型真实边界。

---

#### Track A · Deterministic Agent Skills & QA Harnesses（确定性护栏与工作流工程）

| 项目仓库 | 核心工程机制与量化验证 |
| :--- | :--- |
| **[paper-to-defense-ppt](https://github.com/xiaozi1026-star/paper-to-defense-ppt)**<br>`v1.1.0` · `Python` · `OOXML / PyMuPDF` | **学术论文到原生可编辑答辩 PPTX、SSOT 逐字稿与问答防线的双引擎编排底座**<br>• 支持 `PyMuPDF` 纯矢量图聚类提取（含坐标轴光环保护）、`16:9 / 4:3` 母版无损嫁接与内嵌 Excel 图表跨包 OPC 深拷贝<br>• 内置 CSS/缩放矩阵投影字号门禁与二维表跨行张冠李戴拦截；Ubuntu/Windows 双平台 CI 回归测试 `9/9` 通过 |
| **[prose-ratchet](https://github.com/xiaozi1026-star/prose-ratchet)**<br>`v2.1.0` · `Zero-Dep Stdlib` · `AST / Pint` | **大模型定量技术文档改写防幻觉门禁与受控润色工作流（AI 改写验收机）**<br>• 零第三方依赖实现 CommonMark 序列级 `SHA-256` 结构硬锁与混合分诊（`prepare -> apply` 退出码自动打回闭环）<br>• 结合 `Pint` 式双语量纲/极性/指标就近绑定与临床 NLP `ConText` 定量/定性否定作用域校验；60 组跨领域对抗基准召回率 `92.5%`、合法放行率 `95.0%` |

#### Track B · Empirical LLM Evaluation & Behavioral Benchmarks（大模型实证与元评测）

| 项目仓库 | 实验设计与核心评测发现 |
| :--- | :--- |
| **[llm-farmer-survey-eval](https://github.com/xiaozi1026-star/llm-farmer-survey-eval)**<br>`Python Stdlib` · `Logit Baseline` | **大模型模拟微观调查回答的算法保真度评测管线（Synthetic Survey Fidelity Eval）**<br>• 构建分层测试集与样本外 Logit 基线，开展三档渐进画像（`A -> B -> C`）反事实消融与两轮复测<br>• 定量揭示：补充生产情境可收敛群体边际偏差（`23pp -> 12pp`），但难破个体行为预测瓶颈（`MCC 0.23 -> 0.25`），且主观态度量表呈现 `27%–55%` 方差塌缩 |
| **[doubao-c-end-mini-eval](https://github.com/xiaozi1026-star/doubao-c-end-mini-eval)**<br>`v1.0` · `Double-Blind` · `Meta-Eval` | **国产旗舰模型非思考模式双盲对抗压测与 LLM-as-a-Judge 裁判偏见元评测**<br>• 自建 20 题高区分度 `0/1` 硬约束中文压测集，执行“强制关闭深度思考同台采样 + 人工随机双盲 + 双轮正反序独立 AI 盲评”<br>• 量化硬约束通过率（`90.0% vs 80.0%`）、客观硬指标与主观 GSB 的人机一致率断层（`92.5% vs 25.0%`，揭示 AI 裁判平局厌恶）及位置偏见翻盘率（`5.0%`） |

---

**Tech Stack & Methods:** `Python (Stdlib / AST / Decimal / PyMuPDF / python-pptx)` · `Agent Skills & Deterministic CLI Gates` · `LLM-as-a-Judge & Blind A/B Eval` · `Econometrics & Causal Inference (Stata / Logit / IV)` · `SQL` · `GitHub Actions CI`
