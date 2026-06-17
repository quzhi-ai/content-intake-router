**English** · [中文](README.zh.md)

# content-intake-router

"Let the agent read broadly. Keep your own attention for what shapes judgment."

「让 Agent 扩大输入，把自己的注意力留给会塑造判断的内容。」

![License](https://img.shields.io/badge/license-MIT-black)
![Skill](https://img.shields.io/badge/Claude%20Code-Skill-blue)
![Agent Agnostic](https://img.shields.io/badge/agent-agnostic-brightgreen)

**A Claude Code skill for deciding whether a piece of content should be read by you, processed by your agent, or handled through a human-agent co-reading workflow.** It is an intake router for articles, videos, podcasts, transcripts, screenshots, reports, threads, and documents.

```bash
npx skills add quzhi-ai/content-intake-router
```

[Why this skill exists](#why-this-skill-exists) · [Fetch first](#fetch-first-route-second) · [How it works](#how-it-works) · [Use cases](#use-cases) · [Install](#install) · [Architecture](#architecture)

---

## Why this skill exists

AI makes it easy to process more information than ever. That creates a new problem: if every piece of content is outsourced to an agent, you may know more conclusions while developing fewer first-order judgments.

This skill separates three jobs:

- **Agent reading** — compress, extract, compare, archive, and turn content into action.
- **Human reading** — preserve attention for taste, values, strategy, emotional resonance, and judgment formation.
- **Co-reading** — let the agent pre-read and select only the fragments worth your direct attention.

The rule is simple:

> Agents can expand your input, but they should not replace the experiences that shape your judgment.

---

## Fetch First, Route Second

This skill assumes a simple rule: **do not route from previews when the original can be fetched**.

For external links, social posts, articles, videos, podcasts, web pages, Feishu documents, and forwarded URLs, use `fetch-skill` first to obtain the original text, transcript, clean Markdown, or structured content. Then use that source as the evidence base for the routing decision.

```text
fetch-skill → source inspection → route decision → optional summary / actions
```

Only skip fetching when the complete source has already been provided in the conversation or as a local attachment.

---

## How It Works

A five-step routing workflow:

1. **Fetch and inspect the content** — article, video, transcript, screenshot, report, thread, or document.
2. **Identify its function** — news, tutorial, framework, strategy, taste sample, project evidence, or values-shaping material.
3. **Choose a route** — `AGENT_READ`, `CO_READ`, or `HUMAN_READ`.
4. **Assign a personal reading score** — 0 to 5.
5. **Decide the output** — temporary summary, action list, project input, long-term judgment, content material, or personal reading task.

```text
Content → Function → Route → Reading score → Output type
```

---

## Routes

### AGENT_READ

Use when the content is mostly information, procedure, tool usage, market update, pricing, comparison, or operational material.

Output:

- core conclusions
- relevance to the user
- action items
- whether to archive, ignore, or convert into a task

### CO_READ

Use when the content may affect the user's current projects or evolving judgment, but full reading is not obviously necessary.

Output:

- 3-5 original fragments worth personal reading
- why each fragment matters
- questions for the user to answer after reading
- delayed synthesis after user reaction

### HUMAN_READ

Use when the original experience matters: strategic judgment, taste, values, expression, narrative rhythm, or emotionally resonant material.

Output:

- recommended reading scope
- questions to carry while reading
- why an agent summary should not come first
- what the agent should help crystallize afterward

---

## Use Cases

### "Should I read this myself?"

Forward an article, video, podcast, screenshot, or transcript:

> Use `content-intake-router` to decide whether I should personally read this, let the agent process it, or co-read it.

### "I collect too much content"

Use the skill as an intake gate before saving links, creating notes, or asking for summaries.

### "I want my agent to learn, but not replace my judgment"

The skill keeps a boundary between information processing and judgment formation.

---

## Design Principles

### Route before summarizing

Do not summarize first and route second. The first decision is whether the user should personally experience the original.

### Attention is scarce

Do not recommend personal reading for everything. The skill protects human attention as a strategic resource.

### Important information is not the same as important experience

Some content is useful because of its conclusions. Some content matters because the user's own reaction to the original is the learning.

### The user's reaction is data

For co-reading and human-reading routes, the user's discomfort, excitement, resistance, or "I don't know why this feels important" reaction should be captured and crystallized.

---

## Install

```bash
npx skills add quzhi-ai/content-intake-router
```

Or manually clone this repo and copy the skill directory into your Claude Code skills directory:

```bash
cp -r skill/content-intake-router ~/.claude/skills/
```

Then tell Claude:

> "Use content-intake-router to route this article."  
> "请用 content-intake-router 判断这篇内容我该亲自读、让 Agent 代读，还是人机共读。"

---

## Architecture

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

### Key files

| File | Purpose |
| --- | --- |
| `skill/content-intake-router/SKILL.md` | The actual routing workflow |
| `skill/content-intake-router/agents/openai.yaml` | UI metadata for the skill |

---

## Support the Project

If content-intake-router has been helpful, consider buying the author a coffee:

| WeChat Pay | Alipay |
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

Read less blindly. Learn more deliberately.
