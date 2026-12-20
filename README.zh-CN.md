<div align="center">

# i-need-check-skill

**先想清楚，再设计，最后写代码。**

一个通用的 AI 技能（Skill）：在实现之前，把任何新需求变成可审核的设计。

[![AI Agent Skill](https://img.shields.io/badge/AI%20Agent-Skill-6B4FBB?style=flat-square)](#)
[![Any project type](https://img.shields.io/badge/project%20type-any-2E7D6E?style=flat-square)](#)
[![No runtime dependencies](https://img.shields.io/badge/runtime%20dependencies-none-2E7D6E?style=flat-square)](#)
[![Interactive HTML demo](https://img.shields.io/badge/demo-interactive%20HTML-D97706?style=flat-square)](#)
[![License: MITNC-1.0](https://img.shields.io/badge/license-MITNC--1.0-2E7D6E?style=flat-square)](LICENSE)

[English](README.md) · [工作方式](#工作方式) · [快速开始](#快速开始) · [输出](#输出)

</div>

---

## 为什么需要它

大多数返工发生在写第一行代码之前：方向错了、漏掉了现实约束、模块边界事后补救。

这个技能让“先想清楚”变成可审核的产物：设计页、可运行的可交互演示、疑问/缺陷/红线清单；用户明确批准后，才拆解模块与实现顺序。

| 问题 | 这个技能怎么做 |
|---|---|
| 方向错了 | 先复述目标、范围、非目标与成功标准，再开始设计 |
| 漏掉约束 | 推演现实或业务步骤、消耗、失败模式与极限 |
| 模块边界事后补救 | 把已批准的设计拆成模块、对象、依赖、测试与实现顺序 |

## 工作方式

```mermaid
flowchart LR
  A["复述与定级"] --> B["澄清分叉"]
  B --> C["同类调研"]
  C --> D["现实 / 业务推演"]
  D --> E["设计页 + 演示"]
  E --> F["疑问与缺陷"]
  F --> G{"用户批准?"}
  G -- "否" --> E
  G -- "是" --> H["实现拆解"]
  H --> I["按顺序实现"]
```

## 快速开始

**1. 安装**

适用于任何支持 Skill（`SKILL.md`）的 AI 工具或智能体。把整个文件夹放进你所使用的 AI 工具的全局或项目技能目录（例如通用的 `.agents/skills`）：

```text
macOS / Linux（全局）:  ~/.agents/skills/i-need-check-skill
Windows（全局）:        %USERPROFILE%\.agents\skills\i-need-check-skill
项目级:                 <工作区>/.agents/skills/i-need-check-skill
```

（也可放入所用 AI 工具指定的 `skills/` 目录。）不需要构建，也没有运行时依赖。

**2. 调用**

```text
/i-need-check-skill 设计一个预约流程，包含取消、超时和重试规则
```

也可以直接描述新需求。技能会在新功能、系统、交互、工具、流程、模拟/物理行为出现时触发；纯 bug 修复和例行小改动不走它。

**3. 审核**

打开生成的设计页，试用演示，阅读疑问与缺陷清单，然后决定批准或打回。只有明确批准后才开始实现。

## 输出

所有内容写到工作区根目录的 `.ineedcheck/`（或你指定的目录）：

```text
<工作区>/.ineedcheck/
  README.md
  <Feature>_Design_<YYYY-MM-DD>.html
  <Feature>_Implementation_<YYYY-MM-DD>.md
  <Feature>_Issues_<YYYY-MM-DD>.md   # 可选
```

| 产物 | 作用 |
|---|---|
| `*_Design_*.html` | 审核用设计页：规则、可交互演示、规格、配置、验收、疑问 |
| `*_Implementation_*.md` | 实现拆解：顺序、模块、对象、依赖、测试 |
| `*_Issues_*.md` | 可选的疑问、缺陷与红线跟踪表 |

## 设计页

页面自带可运行的可交互演示与完整讲解。默认视觉基调是 **设计档案 / Design Dossier**：纸张感、衬线标题、克制的编号章节、醒目红线提示。

| # | 章节 |
|---|---|
| 1 | 需求与目标 |
| 2 | 问题与现状 |
| 3 | 设计原则 |
| 4 | 可交互演示 + 讲解 |
| 5 | 机制规格 |
| 6 | 依据与简化 |
| 7 | 配置表 |
| 8 | 验收标准 |
| 9 | 疑问、缺陷与红线 |
| 10 | 参考与取舍 |
| 11 | 决策与待确认 |
| 12 | 模块与测试 |
| 13 | 版本记录 |

演示不是动画，而是可执行规格：每个控件都真的改变状态，失败路径能触发，讲解与实际行为一致。

## 不可违反的规则

- 演示必须讲清楚，且与真实行为一致。
- 出错、未验证的假设、未完成的部分必须如实说明，不能隐藏。
- 未经明确批准，不能简化、替换或降级实际需求。
- 不能编造参考、数据、测试结果或批准记录。
- 思考中发现的疑问和缺陷必须列出，哪怕用户没提过。
- 违法违规、侵权或损害用户利益的需求标红，并在澄清前阻止实现。

## 目录结构

```text
i-need-check-skill/
  LICENSE
  SKILL.md
  README.md
  README.zh-CN.md
  assets/
    ineedcheck-readme-template.md
  references/
    research-playbook.md
    reality-modeling.md
    design-html-spec.md
    design-page-style.md
    module-plan.md
    questions-and-defects.md
```

`SKILL.md` 是工作流；`references/` 是详细清单；`assets/` 是 `.ineedcheck` 索引模板。

## 适用范围

| ✅ 适合 | ❌ 不适合 |
|---|---|
| 新功能、系统、工具、流程 | Bug 修复与崩溃排查 |
| 交互、机制与模拟 | 改文案、改常量 |
| 现实行为或业务流程建模 | 已有固定步骤的任务 |
| 还没有明确设计的需求 | 单行改动 |

## 备注

- `.ineedcheck/` 是工作区本地目录，按项目规则决定是否提交。
- 可交互演示只验证规则，不代表最终 UI/视觉实现。
- 技能不预设项目类型、技术栈或团队结构。

## License

[MITNC-1.0](LICENSE)
