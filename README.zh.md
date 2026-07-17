# Reference First — 参考先行

**让 AI 代理动手之前，先去找参考。**

一个适配任何 AI 编码代理的极轻量规则——Claude Code、Cursor、Copilot、Windsurf，或任何读 markdown 指令的工具——外加一个给 Claude 用户的可选 skill。它在"我们来做 X"和"开始做 X"之间插入一个便宜的步骤：找**一对**现有方案、对照、抽出可迁移的结构——然后才动工。

[English →](README.md)

## 为什么

AI 生成界面和架构很快，但从白纸出发的产出注定平庸——它没见过你这个具体问题上"好"长什么样。规格驱动框架（Spec Kit、BMAD）强制的是写规格；研究类 skill 都是独立任务。没有人把**找参考做成动工前的闸门、并且配上方法**。这个仓库补的就是这一格，而且方法不是经验之谈——每一步都对应类比研究和设计固着研究里的一个实证发现（见[科学依据](#科学依据)）。

## 方法（30 秒版）

1. **只在真正的新东西上触发**（新项目 / 新功能 / 陌生领域），bug 修复和沿用现有模式的改动不触发
2. **先命名核心不确定性**（交互？信息架构？视觉？算法？语气？定价？）——参考类型必须对准不确定性类型
3. **找一对，不找一个**：近域 1 个 + 远域 1 个，远域要写明类比逻辑
4. **对照**：两家共同做对了什么（那是真约束）？哪些是可迁移原理、哪些只是表面风格？两家共同的缺陷是什么（别照抄进来）？同类产品实际活得怎么样（可行性基础比率）？
5. **动工前压成 3–5 行结论**：偷什么 / 避什么 / 刻意不学什么

## 产出长什么样

任务：给习惯打卡 app 加"连续记录"功能。动手之前，代理先给出：

> **核心不确定性**：交互模式——奖励坚持，但不惩罚中断
> **一对参考**：Duolingo 连胜（近域）· GitHub 贡献格子（远域——同样把"持续性"可视化，但缺一天只是一个空格，从不清零）
> **对照**：两家都把持续性做成一眼可见（这是真约束）。Duolingo 的损失厌恶拉动活跃，但带来断签焦虑；GitHub 只记录、不审判。
> **结论**：偷 GitHub 的"只记录不审判"格子 · 避开清零机制 · 刻意不学连胜冻结——那是变现设计，不是体验设计。

然后才动工。

## 安装

### 规则——任何 AI 代理都能用

[`rules/reference-first.zh.md`](rules/reference-first.zh.md)（或[英文版](rules/reference-first.md)）就是普通 markdown，丢进你的工具存放常驻指令的地方：

| 工具 | 放哪 |
|------|------|
| Claude Code | `.claude/rules/`，或粘进 `CLAUDE.md` |
| Cursor | `.cursor/rules/` |
| GitHub Copilot | `.github/copilot-instructions.md` |
| OpenAI Codex | `AGENTS.md` |
| Windsurf / Cline / Aider / … | 你的规则或指令文件 |
| 任何聊天框 | 会话开头粘一下即可 |

### Skill——给 Claude 用户的加料版

如果你的工具支持 Anthropic 的 Agent Skills 格式（Claude Code、Claude 各端），把 [`skills/reference-first/`](skills/reference-first/) 文件夹复制到 `~/.claude/skills/`（所有项目）或 `.claude/skills/`（仅当前项目）。它装的是完整协议——查询词模板、防固着护栏、对照清单——而且按需加载，只在真出现"做新东西"任务时才触发。别的工具不会自动加载这个格式，用规则就行。

**验证装没装上**：下次你让代理做新东西，它的第一反应应该是「参考侦察建议」而不是直接写代码。随时说「跳过参考」可以绕过。

## 搭配使用

- [Mobbin MCP](https://mobbin.com/mcp) — 62 万+ 真实 app 截图，给代理当设计参考
- [Design Inspiration MCP](https://github.com/YonasValentin/design-inspiration-mcp-server) — 聚合搜 Dribbble/Behance/Awwwards，还能从在线网站抽取设计 token
- [Context7](https://github.com/upstash/context7) — 库的最新官方文档（代码侧的参考）
- DeepWiki — 对任意 GitHub 仓库直接提问

## 科学依据

- **对照一对，而不是研究一个。** 只研究一个案例的人学会那个案例；对比两个案例的人抽出共同原理（类比编码——Gentner, Loewenstein & Thompson, *J. Educational Psychology*, 2003）。
- **偷结构，不偷表面。** 新手按表面特征匹配参考，专家按深层结构匹配。第 3 步的远域参考练的就是这块肌肉（结构映射——Gentner, *Cognitive Science*, 1983；战略应用：Gavetti, Levinthal & Rivkin, *HBR*, 2005）。
- **参考有毒性剂量。** 看过示例方案的设计者会向示例收敛——连缺陷一起抄——且自己毫无察觉（设计固着——Jansson & Smith, *Design Studies*, 1991）。所以才有护栏：远域参考、先自己画再看参考、显式写出"刻意不学什么"。
- **常规为主 + 一撮异类。** 影响力最高的作品约 85–90% 遵循品类常规，只在一两处做刻意的跨域组合——而不是处处求新（Uzzi et al., *Science*, 2013）。
- **参考同时是基础比率。** 同类项目的实际结局，比从内部分析自己的项目更能预测你的结局（外部视角——Kahneman & Lovallo, *Management Science*, 1993）。竞品是别人花钱替你跑完的实验；死掉产品的坟场修正幸存者偏差。侦察顺手就是最便宜的一次可行性检验。

## 设计取舍

- **侦察简报限死 5–8 行。** 会产出长报告的参考步骤，最终会变成被跳过的步骤。
- **判断权留给人。** 规则只强制这一步发生、给出侦察方向；选哪个参考、得出什么结论，是你的事。
- **自带逃生口。** 随时可说"跳过参考"。不能被推翻的强制机制，最后会被卸载。

## 协议

MIT
