**中文** · [English](README.md)

# content-intake-router

「让 Agent 扩大输入，把自己的注意力留给会塑造判断的内容。」

"Let the agent read broadly. Keep your own attention for what shapes judgment."

![License](https://img.shields.io/badge/license-MIT-black)
![Skill](https://img.shields.io/badge/Claude%20Code-Skill-blue)
![Agent Agnostic](https://img.shields.io/badge/agent-agnostic-brightgreen)

**一个用于“内容输入路由”的 Claude Code Skill。** 当你看到一篇文章、一个视频、一段播客、一份逐字稿、一张截图、一个报告或一个链接时，它先判断：这份内容应该由你亲自看，还是交给 Agent 代读，还是进入人机共读流程。

```bash
npx skills add quzhi-ai/content-intake-router
```

[为什么需要它](#为什么需要它) · [先-fetch-再路由](#先-fetch-再路由) · [它怎么工作](#它怎么工作) · [三种路由](#三种路由) · [安装](#安装) · [项目结构](#项目结构)

---

## 为什么需要它

AI 让我们每天能处理更多信息，但也带来一个新问题：

如果所有内容都交给 Agent 代读，短期效率会变高，长期可能会变成另一种损失：你知道了很多结论，但自己的判断、审美、战略直觉和价值排序没有被训练。

这个 Skill 把内容输入拆成三件事：

- **Agent 代读**：压缩信息、提取结论、比较方案、归档、转行动。
- **本人亲读**：保留给那些会影响判断力、审美、价值观、战略直觉和表达方式的内容。
- **人机共读**：Agent 先读全文，只挑出最值得你亲自看的片段；你读完后，Agent 再把你的反应沉淀成判断和行动。

一句话：

> Agent 可以替你扩大输入，但不能替你完成“判断力是怎么长出来的”。

---

## 先 Fetch 再路由

这个 Skill 默认遵守一条规则：**能抓到原文，就不要只看预览卡片做判断。**

遇到外部链接、社交媒体帖子、文章、视频、播客、网页、飞书文档或转发链接时，先用 `fetch-skill` 获取原文、逐字稿、干净 Markdown 或结构化内容，再基于真实原文做路由判断。

```text
fetch-skill → 原文检查 → 路由判断 → 可选摘要 / 行动
```

只有当完整内容已经在对话里、附件里或本地文件里提供时，才可以跳过 fetch。

---

## 它怎么工作

五步路由流程：

1. **Fetch 并检查内容**：文章、视频、播客、逐字稿、截图、报告、帖子、文档。
2. **判断内容功能**：新闻、教程、方法论、战略判断、审美样本、项目证据、价值观材料。
3. **选择路由**：`AGENT代读`、`人机共读`、`本人亲读`。
4. **给出亲读指数**：0-5 分。
5. **决定输出去向**：临时摘要、行动清单、项目输入、长期判断、内容素材、亲读任务。

```text
内容 → 功能判断 → 路由 → 亲读指数 → 输出去向
```

---

## 三种路由

### AGENT代读

适合信息型、流程型、工具型、价格型、对比型、新闻型内容。

输出：

- 核心结论
- 跟你的关系
- 可执行动作
- 是否归档、忽略、转任务或进入项目材料

### 人机共读

适合那些“可能重要，但不一定值得全文读”的内容。

输出：

- 3-5 个最值得你亲自看的原文片段或时间点
- 每个片段为什么值得看
- 读完后你要回答的问题
- 等你反馈后，再做最终沉淀

### 本人亲读

适合会影响长期判断、战略方向、价值排序、审美、表达方式或情绪反应的内容。

输出：

- 建议亲读范围：全文 / 重点章节 / 具体时间段
- 阅读时要带着的问题
- 为什么不建议先看 Agent 摘要
- 读完后让 Agent 帮你沉淀什么

---

## 亲读指数

| 分数 | 含义 |
| --- | --- |
| 0 | 不值得处理，忽略或仅归档 |
| 1 | Agent 简要总结即可 |
| 2 | Agent 代读并转行动 |
| 3 | 人机共读，读少量关键片段 |
| 4 | 本人应读重点部分 |
| 5 | 本人应读完整原文 / 看完整视频 |

---

## 使用示例

把链接、截图、文档或逐字稿发给 Agent，然后说：

```text
请用 content-intake-router 帮我路由一下：
这个内容是我自己亲自看，还是让 Agent 代我看，还是人机共读？
```

它会先回答：

```text
路由结论：人机共读
亲读指数：4 / 5

1. 这份内容的本质
2. 为什么这样路由
3. 如果您不亲自读，会错过什么
4. 推荐处理方式
5. 下一步输出
```

---

## 设计原则

### 先路由，再总结

不要一上来就总结。第一步应该先判断：这份内容是否值得你亲自经历原文。

### 注意力是稀缺资源

不是每一篇好内容都值得亲自读。这个 Skill 的价值不是制造更多阅读任务，而是保护人的注意力。

### 重要信息不等于重要体验

有些内容的价值在结论里，Agent 代读即可。  
有些内容的价值在你读原文时产生的触动、反感、兴奋和不舒服里，这部分不能完全外包。

### 用户反应也是输入

如果你读完某段后说“这个点击中我了”“我不舒服”“我说不清但觉得重要”，这就是后续沉淀判断的核心材料。

---

## 安装

```bash
npx skills add quzhi-ai/content-intake-router
```

或手动复制：

```bash
cp -r skill/content-intake-router ~/.claude/skills/
```

然后告诉 Claude：

> “请用 content-intake-router 路由这篇文章。”  
> “这个内容我该亲自读，还是让 Agent 代读？”

---

## 项目结构

```text
content-intake-router/
├── README.md
├── README.zh.md
├── LICENSE
├── demos/
│   └── donate/
│       ├── wechat-pay.jpg
│       └── alipay.jpg
└── skill/
    └── content-intake-router/
        ├── SKILL.md
        └── agents/
            └── openai.yaml
```

### 关键文件

| 文件 | 用途 |
| --- | --- |
| `skill/content-intake-router/SKILL.md` | Skill 的实际路由工作流 |
| `skill/content-intake-router/agents/openai.yaml` | Skill 展示元数据 |

---

## 支持项目

如果 content-intake-router 对你有帮助，欢迎请作者喝杯咖啡：

| 微信支付 | 支付宝 |
|:---:|:---:|
| <img src="demos/donate/wechat-pay.jpg" width="200"> | <img src="demos/donate/alipay.jpg" width="200"> |

## Star History

<p align="center">
  <a href="https://star-history.com/#quzhi-ai/content-intake-router&Date">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=quzhi-ai/content-intake-router&type=Date&theme=dark" />
      <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/svg?repos=quzhi-ai/content-intake-router&type=Date" />
      <img alt="Star History Chart" src="https://api.star-history.com/svg?repos=quzhi-ai/content-intake-router&type=Date" width="600" />
    </picture>
  </a>
</p>

---

## License

MIT — see [LICENSE](LICENSE).

---

少一点盲目阅读，多一点有意识地学习。
