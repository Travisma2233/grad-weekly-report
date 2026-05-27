# grad-weekly-report

一个面向研究生的「周报 / 组会汇报」生成 skill，**默认同时产出 PDF 报告和 PPTX 幻灯片**，两份交付物从同一份内容计划生成，口径完全一致。

适用于湿实验、AI / 算法、文献驱动、理论推导等各种方向的研究生，按用户实际素材自适应章节权重。

> 灵感与结构参考自 [nature-skills](https://github.com/Yuan1z0825/nature-skills)，独立维护，专注「周报」这一单一场景。

---

## 设计原则

- **证据导向**：每条进展必须挂一个数字 / 图 / commit / 引文，否则标 `【证据缺失】`。
- **不编造**：缺数据如实标注，不四舍五入修饰，不虚构文献。
- **不写日记**：按「计划→完成→证据→阻碍→下周→请求」论证链，而不是按天流水账。
- **PDF / PPT 一致**：从同一份内容计划生成，headline、关键数字、下周计划完全对齐。
- **轻量**：默认 PDF ≤ 2 页，PPT 6–10 页；不强行扩写。

---

## 安装

这是一个 Claude Code / Codex 通用的 skill 目录。把 `skills/grad-weekly-report` 复制到对应的 skills 目录即可。

### Claude Code

```bash
git clone https://github.com/<your-name>/grad-weekly-report.git
mkdir -p ~/.claude/skills
cp -R grad-weekly-report/skills/grad-weekly-report ~/.claude/skills/
```

### Codex

```bash
mkdir -p ~/.codex/skills
cp -R grad-weekly-report/skills/grad-weekly-report ~/.codex/skills/
```

安装后重启 Claude Code / Codex 让其重新加载 skills。

---

## 使用方式

直接用自然语言触发，例如：

> 帮我写本周研究生周报，素材在 `~/notes/2026-W22.md`，再附上 `runs/exp42/loss.png`。导师姓张，课题是 XX。要 PDF 和 PPT。

或更轻量的：

> 用 grad-weekly-report 生成本周周报，本周主要做了 A、B、C，遇到 D 问题，下周打算做 E。

skill 会：

1. 一次性确认时间范围 / 输出格式 / 输入素材；
2. 建一份内部内容计划，PDF 与 PPTX 共享；
3. 用 Markdown 写正文，按 pandoc → weasyprint → reportlab 三级回退导出 PDF（解决 macOS / Linux 上中文字体差异导致 tofu 的问题）；
4. 用 `python-pptx` 生成 6–10 页 16:9 幻灯片，「一论点一证据」排版；
5. 跑一次自检（数字是否来自素材、中文是否渲染、PDF/PPT 是否一致），通过后再交付。

---

## 依赖

skill 会按需自动 `pip install`，但你也可以提前装好：

```bash
pip install python-pptx pillow weasyprint reportlab
# 可选：pandoc + xelatex（最优 PDF 质量）
brew install pandoc                 # macOS
brew install --cask mactex-no-gui   # macOS，含 xelatex
```

中文字体（任一即可）：`Noto Serif CJK SC`、`Songti SC`、`Source Han Serif SC`。

---

## 目录结构

```
grad-weekly-report/
├── README.md
├── LICENSE
├── .gitignore
└── skills/
    └── grad-weekly-report/
        ├── SKILL.md                       # 主入口，6 步工作流
        └── references/
            ├── report_template.md         # PDF 正文模板（本项目）
            ├── slide_outline.md           # PPTX 默认骨架（本项目）
            ├── stance.md                  # 证据优先的论证立场（改编自 nature-skills）
            ├── writing_workflow.md        # 8 步写作流程（改编自 nature-skills）
            ├── output_format.md           # 输出格式约定（改编自 nature-skills）
            ├── ethics.md                  # 引用/数据/AI 边界（改编自 nature-skills）
            └── pptx_construction.md       # python-pptx 工具链与自审 loop（改编自 nature-paper2ppt）
```

> `references/` 中标注「改编自 nature-skills」的文件遵循上游 MIT 协议，
> 归属 © Yuan Yizhe，本项目仅作小幅裁剪以适配周报场景。

---

## 贡献

欢迎 issue 与 PR。优先合并方向：

- 不同学科（湿实验 / 理论 / 工程）的示例输入与产出对照
- 更稳的 PDF 渲染回退路径
- PPTX 排版细节优化（避免文本溢出、图文混排）

---

## License

[MIT](LICENSE)
