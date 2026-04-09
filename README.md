# grounded-writer-skill-v1.0.1

这是一个可直接使用的深度长文写作 skill，目标不是模仿某个外部作者，而是稳定产出**有主判断、有证据意识、少幻觉、可发布**的文章。

它适合，
- 公众号长文
- 技术分析
- 产品评论
- 调查验证
- 方法论文章
- 演讲稿
- 复杂素材整合
- 去 AI 味改写

## 这版和前面版本的差别

这版不是再堆风格规则，而是把最容易翻车的部分硬化了。

重点增强，
1. 增加事实安全层，专门压制幻觉
2. 增加输出模式层，按风险选择写法
3. 增加 intake 模板，减少“拿到素材直接开写”的失真
4. 增加标题模式库，避免标题和正文脱节
5. 增加验证报告，方便你直接检查有没有明显结构问题
6. 保留风格样本与改写案例，但不再把它们当人格模仿器

## 目录

- `SKILL.md`：核心行为规范
- `references/fact_safety.md`：事实安全与反幻觉规则
- `references/output_modes.md`：不同任务的输出策略
- `references/article_patterns.md`：文章结构模板
- `references/style_profile.md`：风格参数
- `references/title_patterns.md`：标题模式库
- `references/style_samples.md`：风格样本
- `references/rewrite_cases.md`：改写案例
- `references/eval_rubric.md`：评估标准
- `references/intake_template.md`：写作输入抽取模板
- `examples/example_tasks.md`：示例任务
- `VALIDATION_REPORT.md`：这次打包前的人工校验结果

## 推荐使用方式

让 Agent 触发后按这个顺序工作，
1. 先看 `references/fact_safety.md`
2. 用 `references/intake_template.md` 抽取素材
3. 在 `references/article_patterns.md` 里选结构
4. 在 `references/style_profile.md` 里定参数
5. 用 `references/output_modes.md` 选输出方式
6. 写完后按 `references/eval_rubric.md` 自检

## 最关键的现实提醒

这版已经可以直接用，但它仍然不是“你的终极风格本体”。

真正让它继续变强的，是你后面把自己的真实文章、真实改稿痕迹、真实常用结构，持续回灌到 `references/` 里。

你最该继续补的是，
- 你自己满意的 5 到 10 篇代表作
- 你真实做过的改稿前后对照
- 你常用且反复有效的结构套路

这三类东西一进来，它就会越来越像你，而不是像一份写作说明书。
