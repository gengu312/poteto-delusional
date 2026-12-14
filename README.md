# poteto-delusional · 显式高杠杆工程诊断与护栏技能

一个面向 Agent Skills 生态的中文优先技能，参考 **Lauren Tan（`@poteto`）** 的高杠杆工程方法论，并结合真实生产项目交叉审查经验补齐**分流门禁、证据纪律与反偏见护栏**。

核心定位：**显式调用的深度诊断与提示词升级工具**——帮你把“10% 局部微调”升级为直击根因的高杠杆方案，同时防止 AI 把小任务过度扩张成失控大重构、编造无基线提速数字或误删运行中的关键逻辑。

## 与原始热梗的区别

| 维度 | 保留的高价值思路 | 主动收紧与纠偏 |
|---|---|---|
| **触发与范围** | 打破 10% 局部缝补，直击架构、词汇与不变量 | **显式调用 + 四模式分流**：小修不触发；模式 A 改写提示词/词汇升维即停；模式 B 专项审查只吐证据表；模式 C 先 10 秒复述对齐再规划；模式 D 只读审计文本债 |
| **性能评估** | 拆开本地算力与外部网络等待，追求数量级改进 | **严禁拍脑袋编倍数**：拆清「历史实测 / 当前基线 / 实验目标」，未测明标「待测」；反奖励黑客；优先可执行实证，弃用空对空对抗式 Review |
| **代码瘦身** | 消灭真正重复层，常规守最小改动、根因腐坏拒绝创可贴 | **废除硬性删行 KPI**：删前查 `git blame`、后台任务与运维入口；保留业务 Why 注释，不误删运行中同步/防御路径 |
| **文本清债** | 将可机械强制的规则下沉进 7 层确定性工程阶梯 | **只读审计 + 删前确认**：不盲删业务口径/客户红线/运维契约；严禁默认跑满 18 轮消融烧 Token，仅核心根指令大改时做 1–2 轮轻量 A/C 对照 |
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

- **模式 A（仅改写提示词 / `/reframe` 词汇升维）**：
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
- **模式 D（仓库文本清债与硬化审计）**：
  ```text
  $poteto-delusional 只读审计本仓的 AGENTS.md、Rules、Skills 和架构文档，按三分法给出 Lint/测试替代方案和精简草案，先不删文件。
  ```

## 来源与许可

- 灵感来源：[Lauren Tan (`@poteto`) 2026-11-19《Automate Anything with Grok Bot》](https://x.com/poteto/status/2123159537016533493)、[2026-11-28 狂野提示词](https://x.com/poteto/status/2126754224843473374)、[2026-12-02 12 词与 `/reframe`](https://x.com/poteto/status/2128224903812006072)、[2026-12-03 文本清债审计](https://x.com/poteto/status/2128595523787431957)、[2026-12-07 7 层确定性清单](https://x.com/poteto/status/2130046873268334977)、[2026-12-10 职能演进与底座 Harness](https://x.com/poteto/status/2130810986537885779)、[2026-12-13 `rageprompt`](https://x.com/poteto/status/2131783153215766591)与 2026-12-04 *Latent Space* 访谈；官方插件包 [cursor/plugins/pstack](https://github.com/cursor/plugins/tree/main/pstack)；提示词改写参考 [DannyMac180/skills (`be-delusional`)](https://github.com/DannyMac180/skills)；并吸收了 Martin Fowler（Guides×Sensors）、Dex Horthy（RPI 上下文隔离）与 Andrej Karpathy（Ratchet Loop）的确定性工程实践。
- 本项目按 [MIT 许可证](LICENSE) 分发，重新分发技能目录时请保留许可证文件。
