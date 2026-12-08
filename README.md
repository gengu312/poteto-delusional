# poteto-delusional · 显式高杠杆工程诊断与护栏技能

一个面向 Agent Skills 生态的中文优先技能，参考 **Lauren Tan（`@poteto`）** 的高杠杆工程方法论，并结合真实生产项目交叉审查经验补齐**分流门禁、证据纪律与反偏见护栏**。

核心定位：**显式调用的深度诊断与提示词升级工具**——帮你把“10% 局部微调”升级为直击根因的高杠杆方案，同时防止 AI 把小任务过度扩张成失控大重构、编造无基线提速数字或误删运行中的关键逻辑。

## 与原始热梗的区别

| 维度 | 保留的高价值思路 | 主动收紧与纠偏 |
|---|---|---|
| **触发与范围** | 打破 10% 局部缝补，直击架构与不变量 | **显式调用 + 三模式分流**：小修不触发；改写提示词只吐提示词；专项审查只吐证据表；仅明确要求时才做系统规划 |
| **性能评估** | 拆开本地算力与外部网络等待，追求数量级改进 | **严禁拍脑袋编倍数**：拆清「历史实测 / 当前基线 / 实验目标」，未测明标「待测」；反奖励黑客 |
| **代码瘦身** | 消灭真正重复层，降低维护心智负担 | **废除硬性删行 KPI**：删前查 `git blame`、后台任务与运维入口；保留业务 Why 注释，不误删运行中同步/防御路径 |
| **缺陷与反例** | 主动挖掘隐式不变量与历史回归规律 | **反例必须追到生产入口**：记录 SHA、输入、返回值、下游兜底与真实用户影响，允许结论“未复现” |
| **外部写入与 Agent** | 目标优先、信任阶梯（L0–L3）、引擎层 Anti-Job | **幂等覆盖“远端成功但本地丢回执”**；规则学习须经有权人确认、限定作用域且可撤销，防止单次特例污染全局 |

详细规则见 [SKILL.md](skills/poteto-delusional/SKILL.md)、[references/pstack-24-principles.md](skills/poteto-delusional/references/pstack-24-principles.md) 与 [references/critiques-and-anti-patterns.md](skills/poteto-delusional/references/critiques-and-anti-patterns.md)。

## 安装与使用

### 已验证的本机安装方式（macOS · `.agents/skills` + Magpie）

```sh
git clone https://github.com/gengu312/poteto-delusional.git
mkdir -p "$HOME/.agents/skills"
ln -s "$(pwd)/poteto-delusional/skills/poteto-delusional" "$HOME/.agents/skills/poteto-delusional"
```

若本机使用 [Magpie](https://usemagpie.ai) 同步多客户端技能库，可执行：

```sh
magpie library skill take-over poteto-delusional
```

*(已在本机 macOS 通过 Magpie CLI 实测同步至 Claude Code、Codex、Antigravity 与 OpenCode；其他遵循 `SKILL.md` 规范的客户端可将 [skills/poteto-delusional](skills/poteto-delusional) 整目录放入其技能发现目录，具体路径以各客户端版本文档为准。)*

### 示例用法

- **模式 A（仅改写提示词）**：
  ```text
  $poteto-delusional 帮我把“优化一下导出速度”改写成带硬不变量和裁判标准的高杠杆提示词，先不改代码。
  ```
- **模式 B（专项审查找反例）**：
  ```text
  $poteto-delusional 对支付/外部写入模块做只读不变量审查，逐条给出输入、调用入口和真实影响，没复现的如实标明。
  ```
- **模式 C（系统级规划）**：
  ```text
  $poteto-delusional 先不改代码，帮我做一份完整的性能与架构演进规划，严格区分近期上线必修项和独立实验项。
  ```

## 来源与许可

- 灵感来源：[Lauren Tan (`@poteto`) 2026-11-28 推文](https://x.com/poteto/status/2126754224843473374)与 2026-12-04 *Latent Space* 访谈；提示词改写结构参考 [DannyMac180/skills (`be-delusional`)](https://github.com/DannyMac180/skills)；24 条工程原则名称对照社区移植仓库 [PickleBoxer/pstack](https://github.com/PickleBoxer/pstack)（从 Cursor `pstack` 插件移植至 Claude Code 等环境的开源版本）。
- 本项目按 [MIT 许可证](LICENSE) 分发，重新分发技能目录时请保留许可证文件。
