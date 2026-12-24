# 科研工作流 Skills

[English README](README.md) · [开源许可（MIT）](LICENSE) · [贡献指南](CONTRIBUTING.md)

五个 Skill 覆盖文献调研、创新设计、实验审计、学术写作和科研绘图。可以单独核验一篇文献，也可以从已有研究出发，逐步核实论文的核心主张。

## v2 工作流

五个 Skill 均支持 **Lite** 和 **Full**。Lite 用于单点核查、局部修改或小型探针，Full 用于系统综述、正式立项、全稿审计或整套图件。模式决定检查范围，修改原稿和启动实验仍分别需要授权。

| 场&nbsp;景 | 关键规则 |
| --- | --- |
| 选型 | 冻结胜出方案的公式和超参数，通过[独立零调参盲测](skills/research-innovation-design/references/contribution-cards.md)后再考虑立项或扩跑。 |
| 预检 | 训练、推理或先导实验前做 5 分钟 [Preflight Gate](skills/research-experiment-audit/references/protocol-and-audit.md)，核查数据、缓存、内存与算力。 |
| 调参 | 双向对称调参，统一预算或锁定容量。充分训练基线，独立复算。 |
| 审计 | [只读审计](skills/evidence-led-manuscript/references/audit-and-integration.md)只列问题和建议，冻结集成保留定稿与图表。 |
| 归档 | 正文保留关键结果，次要分析存入 [Rebuttal Bank](skills/evidence-led-manuscript/references/paper-planning.md)，日志与哈希内部留存。 |
| 绘图 | 核对精度、图表与公式符号，验证可编辑性。重绘或改结构须附[图注与引图句 Diff](skills/research-figure-workflow/references/planning-and-review.md)。 |

事后胜出方案标记为 `observed-winner (needs blind test)`，不再用原开发集微调。

这些说明依赖助手可用的工具，不保证算法创新、实验成功或论文录用。

## 五个 Skill

| Skill | 适用场景 | 主要产出 |
| --- | --- | --- |
| [research-literature-review](skills/research-literature-review/SKILL.md) | 文献检索、全文阅读、相关工作、前沿方法调研 | 证据图谱、已发表对比方法、可迁移机制、参考文献 |
| [research-innovation-design](skills/research-innovation-design/SKILL.md) | 选题、科研方向停滞、创新性评估、方法改进 | 明确的科学问题、竞争性解释、可证伪假设与验证方案 |
| [research-experiment-audit](skills/research-experiment-audit/SKILL.md) | 实验设计、对比、消融、续跑和结果审查 | 公平评估协议、完整外部基线、独立复算与结论 |
| [evidence-led-manuscript](skills/evidence-led-manuscript/SKILL.md) | 写论文、学术润色、重构、终审 | 贡献导向的论文、准确自信的表达、连贯逻辑 |
| [research-figure-workflow](skills/research-figure-workflow/SKILL.md) | 网络结构图、方法图、科研图表与可编辑交付 | 科学逻辑准确、图文一致、适于发表的图件 |

## 从文献到论文

阅读原论文的方法、实验与消融，区分已核实的发现和待检验的解释。选择与研究问题匹配、可端到端复现的外部基线。实验应能改变下一步决策，证据不足时先补齐影响结论的缺口。

写作时准确陈述已验证的贡献，保留实质性局限，按[叙事审查指南](skills/evidence-led-manuscript/references/narrative-review.md)检查措辞与论证连贯性。新绘或大幅修改图件前，先查阅相关论文中的实际图件，再根据本研究的证据设计原创图件。参见[出版级绘图规范](skills/research-figure-workflow/references/publication-visual-grammar.md)及可选的 [Matplotlib 样式模板](skills/research-figure-workflow/assets/ieee-publication.mplstyle)。

## 使用方法

### Codex

```bash
git clone https://github.com/youdiandai/research-workflow-skills.git
```

1. 选择一个用户级目录。[Codex 用户级技能目录](https://learn.chatgpt.com/docs/build-skills)为 `$HOME/.agents/skills`。[Codex 技能安装器](https://github.com/openai/skills/blob/main/skills/.system/skill-installer/SKILL.md)默认使用 `$CODEX_HOME/skills`，未设置 `CODEX_HOME` 时通常为 `~/.codex/skills`。按现有配置选择一处，避免重复安装。
2. 先备份已有版本，再将仓库 `skills/` 下的每个**完整技能文件夹**分别复制到所选目录。保留原目录名、`SKILL.md`、`references/`、`agents/` 及随附的 `assets/`。绘图技能的可选 Matplotlib 样式文件就在 `assets/` 中。
3. 检查技能是否已显示，必要时重启 Codex。可以按名称调用，也可以由助手按任务选择。

### 使用示例

- 用 `$research-literature-review` 的 Lite 模式核验一条引文，并定位原文依据。
- 用 `$research-innovation-design` 判断一个探索性胜出方案是否具备盲测条件。
- 用 `$research-experiment-audit` 的 Lite 模式复算一张表，不启动训练或推理。
- 用 `$evidence-led-manuscript` 只读核验定稿中的数值与证据，列出建议差异。
- 用 `$research-figure-workflow` 核对数值精度、图注与数学符号，保留原稿。

其他支持相同技能格式的助手也可使用。工具可用性取决于宿主环境，本仓库不包含实验数据、模型权重、第三方插件或运行环境。

## 核心原则

- 科学价值优先。选择最能影响决策的可行实验。
- 证据先行。查阅原文，独立验证，保留重要负面结果，不编造数据或引文。
- 据实表达。直陈已证实的优势，说明局限，避免反复自辩。
- 尊重作者授权。区分重构、润色、审计和集成，保护定稿、图表与结果档案。
- 支持复现。记录决策、来源、协议、配置与证据，私有资料留在项目内。

## 贡献和许可

欢迎提交通用科研流程改进、明确的问题复现以及不包含私人研究资产的示例。参见 [贡献指南](CONTRIBUTING.md)。

本项目自有的 Skill 文本和说明采用 [MIT 许可](LICENSE)，允许自由使用、修改、再发布和商业使用，复制或分发全部或主要内容时须保留版权及许可声明。不要求衍生项目开源，不提供任何保证。第三方工具和资料仍遵守各自许可。
