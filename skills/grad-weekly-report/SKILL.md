---
name: grad-weekly-report
description: Build a complete graduate-student weekly progress report (研究生周报) for lab meeting, advisor sync, or group meeting. Generates an evidence-led Chinese report from user-supplied notes, experiment logs, code commits, training curves, reading lists, or rough drafts, and exports the final deliverable as PDF and/or PPTX. Use this skill whenever the user asks to write/draft/restructure 周报、研究生周报、组会汇报、weekly report、进度汇报、给导师的进展更新, or asks to turn this week's notes into a slide deck or a printable report.
version: 0.1.0
author: grad-weekly-report contributors
license: MIT
---

> **依赖**：本 skill 是一个**薄壳**。若已安装 [nature-skills](https://github.com/Yuan1z0825/nature-skills)
> (MIT © Yuan Yizhe)，会自动复用其 stance / ethics / workflow / PPTX 工具链；否则回退到
> 本仓库 `references/fallback_core.md` 的精简版。详见 Step 0。

# Purpose

Turn a graduate student's raw weekly material (实验记录、代码改动、训练曲线、阅读笔记、未完成事项) into a tight, advisor-ready weekly report. Default deliverable: a **PDF report** + a **PPTX deck** built from the same content backbone. Never stop at an outline — produce the actual `.pdf` and `.pptx` files unless the user explicitly says "outline only".

This is a *general-purpose* graduate weekly report skill (covers wet-lab, dry-lab/AI/algorithm, literature-driven, and theory work). Adapt the section weights to whatever evidence the user actually has — do not force empty sections.

# Core Principle — Evidence-led, not diary-style

A good weekly report answers, in order:

1. **本周目标是什么？** (planned vs. actual)
2. **取得了什么可被检验的进展？** (figures, numbers, commits, finished sub-tasks)
3. **证据是什么？** (a curve, a table, a screenshot, a paragraph from a paper, an experimental readout)
4. **遇到了什么阻碍 / 不确定？** (root cause if known; otherwise a clean question for the advisor)
5. **下周打算做什么？为什么是这件事？** (linked back to the project's larger milestone)
6. **需要导师/合作者帮什么？** (decisions, resources, reviews)

This logic — *planned → done → evidence → blocker → next → ask* — is the spine of every section. Do **not** default to a diary that lists every day.

# Lean Operating Mode

Do:
- Ask the user once for the missing inputs (week range, project name, advisor name optional). Then proceed.
- Read only the files the user points at; do not crawl the project.
- Produce both a PDF and a PPTX from one shared content plan, so the two stay consistent.
- Keep the PPTX to **6–10 slides**; keep the PDF to **1–2 pages** unless the user explicitly wants more.
- Embed real evidence (figures, small tables, code-diff snippets, key quotes) when the user supplies them; otherwise mark `【证据缺失】` and continue — do not fabricate numbers.
- Run a final self-audit pass (see "Self-audit checklist" below) before delivery.

Avoid:
- Padding with project background the advisor already knows.
- Bullet-only slides with no figure / number / quote.
- Translating into English unless asked.
- Generating extra deliverables (Word, Markdown report, email draft) unless the user asks.
- Fabricating metrics, p-values, accession numbers, or citations.

# Inputs the user may provide

Any subset is fine; treat absent items as "this week had no activity in that area" rather than inventing.

- 本周时间范围 (e.g. 2026-05-19 ~ 2026-05-25). If absent, infer from today's date (Monday-of-this-week to today).
- 课题/项目名 + 当前里程碑
- 实验/数据：原始记录、表格、图、显著性、样本量
- 代码/模型：commit list、训练曲线、消融结果、checkpoint 路径
- 文献：本周读过的论文（标题/DOI/一句话 takeaway）
- 阻碍 / 决策点 / 需导师确认的事项
- 上周遗留的 TODO 完成情况
- 下周计划草稿

# Toolchain Policy

Use a cross-platform Python-first stack:

- **PPTX**: `python-pptx` for slide authoring. One title slide + section slides + closing slide ("下周计划 / 需要的帮助"). Use 16:9. Keep on-slide text ≤ ~60 汉字 per text box; split a slide if it overflows. Prefer one figure + ≤ 4 短 bullets per slide.
- **PDF**:
  - Preferred path: write a clean Markdown intermediate, then convert with **`pandoc` → PDF** (xelatex with a CJK-capable font such as `Noto Serif CJK SC` / `Songti SC`).
  - Fallback if pandoc/LaTeX is unavailable: render the Markdown to HTML and use **`weasyprint`** (pure-Python, no LaTeX needed) with a CJK font fallback.
  - Last-resort fallback: build the PDF directly with **`reportlab`** using `STSong-Light` / `MSung-Light` Adobe CJK fonts so Chinese renders without local font installation. Do not use the default `Helvetica` for Chinese — it produces tofu.
- **Figures / tables**: embed only what the user supplied; do not regenerate plots from raw data unless the user asks. If a figure file is too large or unreadable, downsample with Pillow before embedding.
- Before writing files, check (and create if missing) the output directory the user chose; default to the current working directory, file names `周报_<YYYY-MM-DD>_<姓名或项目>.pdf` / `.pptx`.

If a required Python package is missing, install it with `pip install --quiet ...` once; if installation fails (e.g. offline / sandbox), fall back along the chain above and tell the user which path was used.

# Workflow

Run all 6 steps every time. Do not skip planning even if the user asks for slides immediately.

### 0. Load shared stance (always)

Before step 1, load the "stance + ethics + output framing" core. **优先用上游 nature-skills，没装才用本仓库 fallback**：

1. 用 Bash 探测 nature-skills 是否已安装：
   ```bash
   ls ~/.claude/skills/nature-writing/static/core/ 2>/dev/null \
   || ls ~/.codex/skills/nature-writing/static/core/ 2>/dev/null
   ```
2. **若任意一条返回了文件列表**（即 nature-skills 已装），Read 以下三个文件：
   - `<found-path>/stance.md`
   - `<found-path>/output-format.md`
   - 同时 Read `~/.claude/skills/_shared/core/ethics.md`（或 `~/.codex/...` 同位置）
3. **若都没找到**，Read [references/fallback_core.md](references/fallback_core.md) 一份就够 —— 它把 stance / ethics / output format 三件事压缩到了几十行。

在 intake 消息里**告诉用户当前用了哪条路径**（"已检测到 nature-skills，使用上游完整规则" / "未检测到 nature-skills，使用本仓库 fallback 规则"），方便他判断要不要去装。

写作 / PPT 阶段如果遇到棘手细节，也按同样的"上游优先 → fallback"逻辑去 Read：

| 场景 | 上游路径（优先） | fallback |
|------|------------------|----------|
| 写作 8 步工作流 | `nature-writing/static/core/workflow.md` | 本 SKILL.md 第 3 步已含简化版，无需额外 fallback |
| PPT 工具链 / 自审 loop | `nature-paper2ppt/SKILL.md` | 本 SKILL.md 「Toolchain Policy」 + 第 4 步已含够用版 |

### 1. Intake (one short turn)

In one short message, confirm:
- 本周时间范围 (default: this Mon → today)
- 输出物：PDF / PPTX / 两者都要 (default: 两者)
- 是否有具体文件/笔记要读（路径或粘贴内容）

If the user already provided everything, skip the question and just state the detected values in one line.

### 2. Build the shared content plan

Before touching any file, draft an internal plan with these fields. This plan is reused by both the PDF and the PPTX so they cannot drift apart.

```
姓名 / 项目 / 周次：
一句话总结 (≤ 40 汉字)：       # this week's headline
本周目标 vs 实际：              # planned → done / partial / dropped
关键进展 (3–5 条，每条附证据)： # number, figure, commit, quote
阻碍与未决问题：                # root cause if known, else clean question
下周计划 (3–5 条，按优先级)：
需要导师/合作者的支持：          # decisions, reviews, resources
```

If a field has no real content, write `（本周无）` rather than padding.

### 3. Draft the Markdown intermediate

Use [references/report_template.md](references/report_template.md) as the structure. Fill it from the content plan in step 2. Keep total length to **≤ 2 A4 pages** at 11pt unless the user asks for more.

如果装了 nature-skills 且对论证链组织没把握，临时 Read `nature-writing/static/core/workflow.md` 的 8 步法（planning 1–3、drafting 4–6、checking 7–8），按其中 step 1–3 先写 one-sentence argument 再扩成各节。没装就跳过——周报 1–2 页规模本来也不太需要 8 步法。

Writing rules:
- 每个"进展" bullet 必须能回答 *做了什么 → 证据是什么 → 含义是什么*。
- 数字、p 值、acc、loss、样本量、commit hash 必须来自用户提供的素材；不要四舍五入修饰。
- 文献条目格式：`作者 et al., 年份, 期刊/会议. 一句话 takeaway. (DOI/链接)`。
- 阻碍部分要有"下一步排查方向"或"想请导师定方向的问题"，不要只罗列困难。

### 4. Generate the PPTX

Use [references/slide_outline.md](references/slide_outline.md) as the default deck skeleton. Map the content plan onto slides one-to-one — same headline, same numbers, same evidence — so the deck and the PDF are obviously the same report.

遇到具体工具问题（python-pptx 的 16:9 设置、字号策略、文本溢出处理、headless 预览等），若装了 nature-skills 可查阅 `nature-paper2ppt/SKILL.md`（更完整）；否则按下方 Slide rules + Toolchain Policy 已经够用。

Slide rules (enforce in `python-pptx`):
- 16:9, 标题 28–32pt, 正文 18–22pt, 备注栏写完整口述稿。
- 一张幻灯片只承担一个论点；超过 6 条 bullet 必须拆页。
- 有图的页：图占 ≥ 50% 面积；bullet 不重复图里已经说清的事。
- 末页固定为「下周计划 + 需要的支持」，让导师可以直接顺着这页给反馈。

### 5. Generate the PDF

Convert the Markdown from step 3 along the toolchain chain (pandoc → weasyprint → reportlab). Verify:
- CJK 字符正常显示（无 tofu / 方块）。
- 页眉含「姓名 · 项目 · 周次」。
- 关键表格不被截断；过宽时改为竖排或拆表。

### 6. Self-audit checklist (must run before declaring done)

For both deliverables, verify and report inline:

- [ ] 每条"进展"都挂着一个具体证据（数字 / 图 / commit / 引文），没有空话。
- [ ] 没有编造的数字、引用或文献。
- [ ] "阻碍"段落给出了下一步动作或明确请教导师的问题，不是单纯抱怨。
- [ ] "下周计划"条目按优先级排序，且与本周阻碍/里程碑挂钩。
- [ ] PDF 与 PPTX 的 headline、关键数字、下周计划完全一致。
- [ ] PPTX 没有任何一页文本溢出文本框；中文字号 ≥ 18pt。
- [ ] PDF 中文字体正常，无 tofu。
- [ ] 文件名带日期；输出路径已告知用户。

如有任何一项未通过，先修复再交付，不要在交付消息里"提醒用户自行检查"。

# Output message to the user

交付时，给用户一段简短的消息，包含：

1. 生成的文件绝对路径（PDF / PPTX）。
2. 一句话 headline（与文件中的一致）。
3. self-audit 的结果（全部通过 / 哪些点用了占位符等待用户补充）。
4. 如果用了 fallback 工具链（例如 reportlab 而非 pandoc），明确说明。

不要附上完整周报正文 —— 文件就是交付物。
