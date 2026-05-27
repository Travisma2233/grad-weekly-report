# grad-weekly-report-skills

一个面向研究生的「周报 / 组会汇报」生成 skill，**默认同时产出 PDF 报告和 PPTX 幻灯片**，两份交付物从同一份内容计划生成，口径完全一致。

适用于湿实验、AI / 算法、文献驱动、理论推导等各种方向的研究生，按用户实际素材自适应章节权重。

> **设计**：薄壳 + 可选上游依赖。若已安装 [nature-skills](https://github.com/Yuan1z0825/nature-skills)，
> 本 skill 自动复用其 stance / ethics / workflow / PPTX 工具链；未安装则用本仓库内置的精简 fallback。
> 二者切换对用户透明，且 skill 会在 intake 阶段告知当前用了哪条路径。

---

## 设计原则

- **证据导向**：每条进展必须挂一个数字 / 图 / commit / 引文，否则标 `【证据缺失】`。
- **不编造**：缺数据如实标注，不四舍五入修饰，不虚构文献。
- **不写日记**：按「计划→完成→证据→阻碍→下周→请求」论证链，而不是按天流水账。
- **PDF / PPT 一致**：从同一份内容计划生成，headline、关键数字、下周计划完全对齐。
- **轻量**：默认 PDF ≤ 2 页，PPT 6–10 页；不强行扩写。

---

## 安装

### 推荐：先装 nature-skills（可选但建议）

```bash
git clone https://github.com/Yuan1z0825/nature-skills.git
mkdir -p ~/.claude/skills
for d in nature-skills/skills/nature-*; do cp -R "$d" ~/.claude/skills/; done
cp -R nature-skills/skills/_shared ~/.claude/skills/   # 别忘了 _shared
```

不装也可以，本 skill 会自动用内置 fallback。

### 装 grad-weekly-report

```bash
git clone https://github.com/<your-name>/grad-weekly-report.git
mkdir -p ~/.claude/skills
cp -R grad-weekly-report/skills/grad-weekly-report ~/.claude/skills/
```

Codex 用户把 `~/.claude/skills` 换成 `~/.codex/skills` 即可。装完重启 Claude Code / Codex 让 skill 列表刷新。

---

## 使用方式

直接用自然语言触发，例如：

> 用 grad-weekly-report，基于 `/Users/me/Desktop/本周素材/` 里的内容帮我生成本周周报，PDF 和 PPT 都要。

或：

> 帮我把这周的实验记录 `~/notes/2026-W22.md` + 训练曲线 `runs/exp42/loss.png` 整理成研究生周报。导师姓张。

skill 会：

1. 在 intake 阶段告诉你**当前用的是 nature-skills 上游路径还是 fallback**；
2. 一次性确认时间范围 / 输出格式 / 输入素材；
3. 建一份内部内容计划，PDF 与 PPTX 共享，避免漂移；
4. 用 Markdown 写正文，按 pandoc → weasyprint → reportlab 三级回退导出 PDF（中文字体兼容）；
5. 用 `python-pptx` 生成 6–10 页 16:9 幻灯片；
6. 跑一次自检（数字是否来自素材、中文是否渲染、PDF/PPT 是否一致），通过后再交付。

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
        ├── SKILL.md                       # 主入口，6 步工作流 + Step 0 自动检测上游
        └── references/
            ├── report_template.md         # PDF 正文模板
            ├── slide_outline.md           # PPTX 默认骨架
            └── fallback_core.md           # nature-skills 未装时的精简 stance/ethics/格式
```

仓库里不再分发任何 nature-skills 的原始文件 —— 上游内容在运行时按需 Read，避免重复维护。

---

## 与 nature-skills 的边界

| 任务 | 用谁 |
|------|------|
| 每周给导师的进展更新 / 组会周报 | **本 skill** |
| 一次完整的论文阅读分享 PPT | nature-paper2ppt |
| 写论文章节 / 改 Nature 风格英文 | nature-writing / nature-polishing |
| 阶段性总结升级成 mini-paper | 本 skill 起草，再交给 nature-writing 精修 |

---

## License

[MIT](LICENSE)。本仓库不再分发 nature-skills 源文件，仅在运行时按用户本地安装情况选择性加载。
