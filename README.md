# 同一句话，四个 AI 各做一遍：提示词

对比视频里用到的三份提示词原文。四个模型收到的文字一字不差，发出后不再补充要求。

| 题目 | 提示词 |
|---|---|
| 1. 着色器翻译器：把 HLSL / GLSL 翻译成 Metal | [prompts/01-shader-translator.md](prompts/01-shader-translator.md) |
| 2. 口袋掌机：一个网页，三个原创小游戏 | [prompts/02-pocket-arcade.md](prompts/02-pocket-arcade.md) |
| 3. 3D 卡丁车：用 three.js 做一个完整的竞速游戏 | [prompts/03-kart-racer.md](prompts/03-kart-racer.md) |

## 参赛模型

每个模型用自家的命令行工具，思考强度都设为 high。

| 模型 | 命令行工具 |
|---|---|
| GPT-6.3 Astra（fast 模式） | Codex |
| Claude Opus 5.5 | Claude Code |
| Claude Fable 5.2 | Claude Code |
| Gemini 4 Neon | Antigravity CLI |

## 想自己试

- 每道题新建一个空文件夹，在里面启动工具，把整份提示词贴进去。
- 第 1 题要在装了 Xcode 和 Metal 工具链的 Mac 上跑。
- 第 3 题要先把 three.js r187 放到 `vendor/three/`：npm 包 `three@0.187.0` 里 `build/` 下的 `three.module.js`、`three.core.js`，以及 `examples/jsm/`（改名为 `addons/`）。
