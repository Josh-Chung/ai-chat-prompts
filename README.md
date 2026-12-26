# AI Chat Prompts

Two ready-to-paste instructions for an AI chat app that supports project or
custom instructions. Each comes in English and Chinese.

| Prompt | Use it when | What you get |
|--------|-------------|--------------|
| [clarify-then-improve-prompt](clarify-then-improve-prompt/) | you have a prompt and want a better one | a change log and an improved prompt, after at most three questions; it never runs the prompt |
| [improve-then-answer](improve-then-answer/) | you have a question or a task | a refined version of your request, then the answer from a domain expert or a strict but warm mentor |

## Quick start

1. Open the prompt you want:
   - clarify-then-improve-prompt: [English](clarify-then-improve-prompt/prompt.md) / [中文](clarify-then-improve-prompt/prompt.zh.md)
   - improve-then-answer: [English](improve-then-answer/prompt.md) / [中文](improve-then-answer/prompt.zh.md)
2. Click **Copy raw file** on GitHub, so you copy the Markdown source.
3. Paste it into your project's instructions and start a new chat.

Use one prompt per project and one language per prompt. Both versions follow the
language you write in. The two prompts treat your messages differently, so do
not combine them.

## Tested on

Claude Sonnet 5.6 and Claude Haiku 5.5, through the command line, in December
2026. ChatGPT, Gemini and other models are not tested yet. Each folder's README
lists the test cases, results and known limits.

Found a reply that does not match? Open an issue with the model, your message
and the reply.

## 中文简介

两个可以直接粘贴到 AI 聊天项目中的指令，均提供中文版和英文版：

- **clarify-then-improve-prompt**：改进你写的提示词。最多问三个问题，然后给出修改说明和改进后的提示词，但不会执行它。
- **improve-then-answer**：先改进你的问题，再以领域专家或导师的身份回答。

使用方法：打开 `prompt.zh.md`，点击 GitHub 的“Copy raw file”，粘贴到项目指令中，然后新建一个对话。每个项目只用一个提示词。

## License

[MIT](LICENSE)
