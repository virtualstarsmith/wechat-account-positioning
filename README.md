# 公众号定位 Skill

用于帮助创作者通过个人经历、职业目标、项目实践和经确认的博主案例，找到并确认公众号方向。

Skill 支持两条路径：

- 已有大致方向，希望研究博主并判断哪些方法适合自己。
- 没有方向，希望通过逐个比较博主和整理自己的反馈逐步认识方向。

方法基础包括 Life Design、Effectuation、定位理论、April Dunford 的差异化分析，以及 Geoffrey Moore 的定位陈述。完整方法和适用边界见 [methodology-review.md](references/methodology-review.md)。

输出是一页定位结论，包含工作方向、创作者希望写给谁、两到四个由用户提出的内容支柱、首选方向及必要的博主比较。方向过宽或存在明显分歧时才提供备选。目标读者属于创作者侧假设，不代表经过市场验证。

## 使用

可以通过 Skills CLI 安装：

```bash
npx skills add virtualstarsmith/wechat-account-positioning
```

也可以把 `wechat-account-positioning` 目录放入对应工具的技能目录：Codex 通常使用 `~/.codex/skills/`，Claude Code 使用项目内 `.claude/skills/` 或用户级 `~/.claude/skills/`。保留技能目录名，并确保其中有 `SKILL.md`。安装后可在支持 Skill 的环境中显式调用：

```text
$wechat-account-positioning
```

已有方向时可以这样开始：

```text
我大致想写【方向】，请帮我找适合比较的博主，分析哪些做法适合我的经历和时间。
```

没有方向时可以这样开始：

```text
我还没有确定公众号方向，请根据我确认提供的材料，推荐一位适合参考的博主，再通过我的反馈逐步探索。
```

材料不足时，Skill 会参考 [访谈指南](references/interview-guide.md) 追问可能改变当前判断的信息。

## 定位之后

用户确认定位后，可要求输出模板中的可选交接块，作为后续工作的背景。在本地工作流中，可把它提供给 `wechat-viral-topic` 探索选题，或提供给 `content-factory`、`wechat-article-pro` 辅助写作。这些流程是否可用取决于当前环境，本 Skill 不会自动调用它们，也不会代为生成选题或文章。下游账号数据用于运营复盘，不用于反向判定这份定位。

## 设计原则

- 尊重用户对本地材料的确认流程。
- 区分事实、材料支持的信息、推断和假设。
- 通过 Life Design 与 Effectuation 支持创作者侧的方向探索。
- 把博主拆成起步条件、内容方法、关键转折和适用边界。
- 优先比较起步条件相近且创作方法可观察的案例，并标注来源类别。
- 通过用户自己的创作意愿与个人材料检查内容支柱是否成立。
- 只有方向过宽或存在明显分歧时才给备选方向，按需提供下游交接块。
- 每位博主分析后等待用户反馈，再更新内部方向线索。
- 不研究读者需求、账号指标或市场容量。
- 用户明确确认定位后结束，不反复重开方向选择。

## 评测用例

[`evals/evals.json`](evals/evals.json) 保留三类人工复核用例，覆盖已有方向、无方向探索和超出本 Skill 边界的请求。每条用例记录预期行为，供修改 Skill 后进行一致性检查。
