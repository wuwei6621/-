---
name: xhs-title-methodology
description: Xiaohongshu爆款标题方法论。Use when Codex needs to diagnose, rewrite, generate, merge, teach, or build workflows for 小红书/RED titles, 爆款标题, 标题优化, 标题公式, 标题诊断, 封面标题配合, 选题标题化, or content hooks for Chinese social content.
---

# 小红书爆款标题方法论

## Core Workflow

Use this skill to turn a one-sentence topic direction, fuzzy topic, draft, or weak title into stronger Xiaohongshu titles.

Default input mode: the user only needs to provide one sentence describing the topic direction. Do not ask follow-up questions unless the topic is impossible to understand or involves sensitive claims. Infer the likely user, scene, value, pain, and content promise from that sentence, then generate title options.

Follow this order:

1. Restate the inferred content promise from the user's one-sentence topic.
2. Infer the target user, concrete scene, value, and pain.
3. Generate titles across the required directions: knowledge summary, pain, user, scene, contrarian claim, trend, contrast, half-revealed hook, new term, and subjective emotion.
4. Polish words: remove weak words, add specific numbers when credible, sharpen user/scenario/value/pain.
5. Recommend the best 3 titles and explain why they work.

If the user asks for diagnosis only, do not rewrite unless asked. If the user asks for usable titles, output polished title options directly.

## Load References

Read `references/title-methodology.md` when:

- generating more than 5 title options;
- diagnosing title quality;
- teaching the title method;
- merging or rewriting course material about titles;
- creating reusable prompts, SOPs, or course content.

## Output Shapes

For title generation:

```markdown
## 选题理解
- 选题方向：
- 内容承诺：
- 目标用户：
- 使用场景：

## 分类标题
### 知识总结
- ...

### 痛点挖掘
- ...

### 用户指向
- ...

### 场景指向
- ...

### 颠覆常识
- ...

### 蹭热门
- ...

### 对比
- ...

### 说一半留一半
- ...

### 造新词
- ...

### 主观情绪化
- ...

## 最终建议
### 最推荐标题
1. ...
2. ...
3. ...

### 推荐理由
- ...

### 使用建议
- ...
```

For diagnosis:

```markdown
## 标题诊断
- 用户是否明确：
- 场景是否具体：
- 知识总结/痛点是否足够：
- 是否有点击钩子：
- 字词问题：

## 修改方向
- ...
```

## Guardrails

- Do not overpromise results that the content cannot support.
- Do not keep vague words like “几个、一些、很好、有用、分享一下” when a specific expression is possible.
- Avoid pure clickbait. If using a contrarian or half-revealed title, ensure the note can answer it.
- For commercial notes, keep the title connected to conversion intent, not just broad traffic.
- Prefer Chinese titles unless the user explicitly asks otherwise.
