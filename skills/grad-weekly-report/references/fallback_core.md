# Fallback core — 当 nature-skills 未安装时的最小立场

> 这是 nature-skills 未安装时的 fallback。如果用户装了 nature-skills，
> 应优先从那边加载完整版（见 SKILL.md 的 Step 0）。本文件只保留
> 周报场景下绝对不能丢的几条规则。

## Stance — 证据优先（精简自 nature-writing/stance）

- 每个论点必须挂一个可被检验的证据：数字、图、表、commit hash、引文段落。
- 没有证据就明确写 `【证据缺失】`，**不要**用形容词补位（"显著提升"、"效果不错"、"大致符合预期"）。
- 区分"做了什么"（动作）与"得到了什么"（结果）。周报里很多失败案例是只写了动作没写结果，或反过来。

## Ethics — 数据 / 引用 / AI 边界（精简自 _shared/ethics）

- 不编造数字、p 值、样本量、checkpoint 路径、commit hash、文献条目。
- 引用论文必须给可定位的标识（作者+年份，或 DOI / arXiv ID）。
- 如果某段是 AI 辅助生成且未经人工校对，至少在脑内标记一下，别当成自己已确认的事实写进周报。
- 涉及他人未发表数据 / 合作者贡献时，明确归属。

## Output format — 输出框架（精简自 nature-writing/output-format）

- 默认中文。
- 默认双交付：`.pdf` + `.pptx`，从同一份内容计划生成，headline / 关键数字 / 下周计划三者必须一致。
- 文件名格式：`周报_<YYYY-MM-DD>_<姓名或项目>.{pdf,pptx}`。
- 交付消息只给文件路径 + 一句话 headline + 自检结果，**不要**把周报正文复述一遍。

## 何时该升级到完整 nature-skills

如果以下任意一条成立，建议用户装 nature-skills 拿到完整版规则：

- 周报要扩展成一份正式的阶段性报告 / mini-paper（需要 nature-writing 的章节级写作指南）。
- PPT 要做成正式的组会论文分享（需要 nature-paper2ppt 的图片抽取与排版 loop）。
- 需要按 Nature / Nat Comms 投稿风格写文字（需要 nature-writing 的 journal fragments）。

周报本身用本 fallback 就够，不要为了引上游而引上游。
