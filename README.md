# poteto-delusional · 土豆姐心法（理性护栏版）

一个可直接装进 Codex、Claude Code、Antigravity、OpenCode、Cursor 等工具的 **Agent Skill**。

它把 **Lauren Tan（`@poteto`，“土豆姐”，xAI Grok Bot 核心负责人）** 近期刷屏的工程与产品方法论，和开发者社区（X / Hacker News / Reddit）对它的**七条关键批判排雷**整合到了一起：既用“狂妄目标”逼 AI 跳出 10% 修修补补的平庸惯性，又用硬护栏防止它把真实生产项目改炸。

## 为什么不只照搬原版？

原版热梗和插件非常犀利，但在真实业务仓库里直接照搬有明显翻车坑。本技能明确做了**取舍**：

| 维度 | 我们吸纳的精华 | 我们主动剔除 / 加固的坑 |
|---|---|---|
| **4 条狂妄杠杆** | 提速 100x、激进减法、历史 Bug 全变属性测试、穷举隐式不变量与反例 | **反奖励黑客**：禁止通过跳过慢分支、放宽校验、只测热缓存/小样本来凑“100 倍”；强制拆开本地算力与外部网络天花板 |
| **代码瘦身** | 先减后加、消灭平行重复系统与单一事实源 | **切斯特顿栅栏检查**：废除盲凑 50% 行数 KPI，改为「绿灯纯去重 / 黄灯谨慎重构 / 红灯禁动边界防御」三区治理，删前必查 `git blame` 与业务 Why |
| **工程纪律（`pstack`）** | 外部冷酷裁判、先根因后落笔、小切片可验证、教训编入硬结构 | **拒绝教条主义**：不采纳一刀切删光 99% 注释（保留解释业务 Why 与怪癖的注释），不脱离架构前提盲禁语言原语，不追“月产数千 PR”虚荣指标 |
| **Agent / 产品审视** | 目标优先、信任阶梯（L0–L3）、Anti-Job 硬禁令、反效率表演 | **大局护栏（Strategic Gate）**：任何大改前先核对跨仓生态、平台契约与未来路线图，防止 100x 加速撞错墙 |

完整批判分析见 [references/critiques-and-anti-patterns.md](skills/poteto-delusional/references/critiques-and-anti-patterns.md)，24 条原则速查见 [references/pstack-24-principles.md](skills/poteto-delusional/references/pstack-24-principles.md)。

## 安装与使用

### 方式一：通过标准 `.agents/skills` 目录安装（Codex / Claude Code / Antigravity / OpenCode 通用）

```sh
git clone https://github.com/gengu312/poteto-delusional.git
mkdir -p "$HOME/.agents/skills"
ln -s "$(pwd)/poteto-delusional/skills/poteto-delusional" "$HOME/.agents/skills/poteto-delusional"
```

如果你使用 [Magpie](https://usemagpie.ai) 统一管理多 Agent 技能，可以接着运行：

```sh
magpie library skill take-over poteto-delusional
```

### 方式二：直接复制技能目录

将 [skills/poteto-delusional](skills/poteto-delusional) 整目录放入你所用 Agent 工具的 `skills/` 目录（保持 `SKILL.md` 与 `references/` 结构不变）。

### 示例用法

```text
$poteto-delusional 我们这个 PDF 排版模块现在 15 页要跑 3 分钟，别做 10% 微调，先帮我用土豆姐心法分析怎么提速 100 倍、列出硬不变量和冷酷裁判，先不改代码。
```

```text
$poteto-delusional 扫描这个仓库近半年的 fix commit 和核心不变量，现场打出反例，再给一份不破坏大局扩展性的代码瘦身红黄绿清单。
```

本技能默认运行在**只读诊断 / 规划模式**：输出六问拆解、风险评估与升级后指令后自动停手，等待你明确确认才会动代码。

## 来源与许可

- 灵感与方法论参考：[Lauren Tan (`@poteto`)](https://x.com/poteto/status/2126754224843473374)、[DannyMac180/skills (`be-delusional`)](https://github.com/DannyMac180/skills) 与 [PickleBoxer/pstack](https://github.com/PickleBoxer/pstack)。
- 本项目结合社区工程批判重构为中文优先、自带安全护栏的跨 Agent 技能，按 [MIT 许可证](LICENSE) 分发。
