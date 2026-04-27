# dankoe-title-skill

Dan Koe 风格爆款标题 Skill，面向中文公众号、小红书、视频号、播客、课程和长文标题优化。

核心公式：

> 趋势压迫感 + 身份跃迁感 + 方法可执行感 + 个人命运感

## Why

AI 生成的标题常见问题是：正确、完整、平滑、无聊。

这个 Skill 的目标不是制造标题党，而是让标题更像一个真正的人写出的判断：有冲突、有趋势、有身份感，也能被正文承接。

## What it does

- 提取文章的“命运钩子”
- 判断标题策略：时间压缩、身份跃迁、反常识、生存焦虑、财富自由、数字化确定性
- 生成标题池：流量优先、人设优先、稳健合规、强观点/反常识
- 按 100 分制评分
- 输出首发推荐、备选标题和合规替代版

## Usage

在 OpenClaw 中安装或复制：

```bash
mkdir -p ~/.openclaw/skills/dankoe-title
cp skills/dankoe-title/SKILL.md ~/.openclaw/skills/dankoe-title/SKILL.md
```

使用时可以直接说：

```text
用 Dan Koe 标题方法论给这篇文章起标题。
```

或：

```text
调用 dankoe-title 优化标题，输出首发标题和备选标题。
```

## Example prompts

```text
这是一篇关于 AI Agent 工作流的公众号文章，请用 dankoe-title 生成 12 个标题，按点击欲、身份感、趋势感、可信度、星河契合度评分。
```

```text
把这个普通标题《如何提升 AI 写作效率》改成 Dan Koe 风格，但不要标题党。
```

## Files

- `skills/dankoe-title/SKILL.md`：Skill 主文件
- `articles/`：方法论文章
- `examples/`：示例输入输出

## Note

Inspired by publicly visible Dan Koe-style headline patterns. Not affiliated with Dan Koe.

This project focuses on structural learning and Chinese content adaptation, not copying copyrighted content.
