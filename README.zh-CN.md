# 科研工作流 Skills

[English README](README.md) · [开源许可（MIT）](LICENSE) · [贡献指南](CONTRIBUTING.md)

面向 AI 辅助科研的五个互相衔接的 Skill，覆盖文献调研、科学创新设计、实验验证、学术写作以及专业科研绘图。

本项目旨在解决科研 Agent 常见的三个问题：反复执行工程优化却没有形成可证伪的科学问题，实验不完整或口径不一致，以及论文经过润色后变得防御、缺乏自信和论证连贯性。Skills 用于指导科研决策与证据积累，不承诺算法创新、实验成功和论文录用。

## 五个 Skill

| Skill | 适用场景 | 主要产出 |
| --- | --- | --- |
| [research-literature-review](skills/research-literature-review/SKILL.md) | 文献检索、全文阅读、相关工作、前沿方法调研 | 证据图谱、已发表对比方法、可迁移机制、参考文献 |
| [research-innovation-design](skills/research-innovation-design/SKILL.md) | 选题、科研方向停滞、创新性评估、方法改进 | 明确的科学问题、竞争性解释、可证伪假设与验证方案 |
| [research-experiment-audit](skills/research-experiment-audit/SKILL.md) | 实验设计、对比、消融、续跑和结果审查 | 公平评估协议、完整外部基线、独立复算与结论 |
| [evidence-led-manuscript](skills/evidence-led-manuscript/SKILL.md) | 写论文、学术润色、重构、终审 | 贡献导向的论文、准确自信的表达、连贯逻辑 |
| [research-figure-workflow](skills/research-figure-workflow/SKILL.md) | 网络结构图、方法图、科研图表与可编辑交付 | 科学逻辑准确、图文一致、适于发表的图件 |

## 核心理念

- **科研的目标不是做更多实验。** 每一轮有价值的实验应回答科学问题，并能够改变下一步研究决策。既不因为追求最省事而进行无意义的小规模反复测试，也不为了复杂度而堆叠模块。
- **以文献和证据发现创新。** 阅读原论文的方法、实验及消融，明确现有方法的假设、缺陷和可能迁移的机制；不要以只有摘要的阅读代替全文分析。
- **实验口径优先。** 采用已发表且能够端到端完成的对比算法，充分训练并公平比较，必要时补齐缺失的数据与中间结果。内部原型和消融不能被误称为外部基线。
- **论文应自信、严谨、连贯。** 直接陈述有证据支持的发现，去除无意义的防御性免责句；真实局限和不利结果仍须准确披露。重新检查问题、方法、实验和结论的论证链条。
- **绘图前先学习高水平论文的实际图件。** 研究目标期刊或相关顶会论文中的构图、科学叙事、图形语言、定量图与真实案例呈现方式，再根据本研究的数据和方法设计原创图件。提供[出版级绘图规范](skills/research-figure-workflow/references/publication-visual-grammar.md)及可选的 [Matplotlib 样式模板](skills/research-figure-workflow/assets/ieee-publication.mplstyle)。
- **区分操作类型。** 科学重构、学术润色、数据核验、图文集成不是同一项工作。保护作者已定稿的内容和已冻结实验，不擅自重写或者启动新实验。

## 使用方法

### Codex

```bash
git clone https://github.com/youdiandai/research-workflow-skills.git
```

把仓库 `skills/` 下的五个子目录分别复制到 Codex 的个人 Skills 目录（`$CODEX_HOME/skills`，未设置时为 `~/.codex/skills`；Windows 默认是 `%USERPROFILE%\.codex\skills`）。保留各目录中的 `SKILL.md`、`references/`、`agents/`。如有同名版本，先备份并对比，再替换。重新加载技能或打开新会话。

例如直接在 Codex 输入：

- `$research-innovation-design`：结合现有实验及全文文献，评估最值得推进的科研方向。
- `$research-experiment-audit`：审查对照算法、数据口径、训练预算和已有结果，明确还需要哪项决定性验证。
- `$evidence-led-manuscript`：在不改变实验结论的前提下，改善学术表达自信度，减少不必要的防御性表述，逐句、逐段、逐节检查逻辑连贯性。

也可以由支持相同技能格式的助手自动选择。工具可用性取决于宿主环境，本仓库不包含实验数据、模型权重、第三方插件或运行环境。

## 贡献和许可

欢迎提交通用科研流程改进、明确的问题复现以及不包含私人研究资产的示例。参见 [贡献指南](CONTRIBUTING.md)。

本项目自有的 Skill 文本和说明采用 [MIT 许可](LICENSE)，允许自由使用、修改、再发布和商业使用，复制或分发全部或主要内容时须保留版权及许可声明；不要求衍生项目开源，不提供任何保证。第三方工具和资料仍遵守各自许可。

