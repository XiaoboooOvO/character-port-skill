# Re:CoS

*REtargeting Character Outfits and Styles via Large Language Models*

**基于大语言模型的三维角色服饰与外观风格重定向框架**

## 在赛博世界里，成为喜欢的角色，也依然是自己。

Re:CoS 是一套面向 AI Agent 的赛博裁缝手册，探索如何让服饰、发型、瞳色与光影风格在不同三维角色模型之间迁移与重组。

你来挑选喜欢的角色，AI 来完成裁剪、适配与试装。

让来自想象中的装扮，成为赛博世界里的另一种可能。

Re:CoS 目前处于早期预览阶段，以下是一些在 VRChat 中的试装示例。

## 试装展示

第一套装扮：服饰、发型、瞳色与光影的整体适配（Unity 实拍，使用原版材质）。

| 衣服和眼睛 | 头发和衣服背面 | 头发、眼睛、帽子 |
|---|---|---|
| ![](images/result_1_front34.jpg) | ![](images/result_1_back34.jpg) | ![](images/result_1_head_front.jpg) |

同一 Avatar 的另一套装扮：

| 3/4 前侧 | 背面 |
|---|---|
| ![](images/result_2_full34.jpg) | ![](images/result_2_back.jpg) |

## 流程

```mermaid
flowchart LR
    A[源模型<br/>PMX / 网上找的模型] --> B[00 收件拆件]
    T[目标头像<br/>FBX + Unity 工程] --> C[新头像体检]
    B --> D[01 衣服整套转移]
    C --> D
    D --> E[02 贴身件和结构层<br/>在目标身上从零建]
    B --> F[03 头发]
    B --> G[04 眼睛]
    E --> H[05 光影]
    F --> H
    G --> H
    H --> I[06 交付包]
    I --> J[10 Unity 安装]
    J --> K[11 验证]
    K --> L[12 使用者实测反馈]
    L -.回到对应层.-> D
```

离线（Blender）和 Unity 两半分开做，用交付包衔接；Unity 同一时间只有一个写入者。

## 分工

```mermaid
flowchart TB
    M[主 agent<br/>定顺序、写工单、审交付、问使用者] --> X[离线执行 agent<br/>Blender / Python]
    M --> Y[安装 agent<br/>唯一的 Unity 写入者]
    M --> V[验收 agent<br/>独立，手里有验收项]
    U[使用者<br/>只看图做选择] --- M
```

## 模型与成本

这套方法在 Claude（Opus、Sonnet）上用过。**DeepSeek 和 GPT 还没有测试过。**

移植一个角色全流程的估算（约 150 次调用，输入 12M、输出 0.23M；1 美元按 6.67 元）：

| 模型 | 美元 | 人民币 | 状态 |
|---|---|---|---|
| Claude Opus 5.5 | $11.5 | ¥76 | 已用 |
| Claude Sonnet 5.5 | $5.7 | ¥38 | 已用 |
| 混合（130 次 Sonnet + 20 次 Opus） | $6.5 | ¥43 | 已用 |
| GPT-6.2 Sol | $5.7 | ¥38 | 未测试 |
| DeepSeek V4 Pro | $1.5–2.9 | ¥10–20 | 未测试 |
| DeepSeek V4.1 Flash | $0.7 | ¥4.6 | 未测试 |

## 目录

| 路径 | 内容 |
|---|---|
| `SKILL.md` | 原则、步骤顺序、何时问使用者、分工与成本分层、STATE.json |
| `method/` | 每步一页：做法、为什么、坑；另有环境搭建、新头像体检、检查名索引 |
| `numbers.md` | 参考数字：值、测法、适用条件、换目标怎么重测 |
| `templates/` | 工单、验收单、对照图、诊断单、发单前清单、常见错误、STATE.json |
| `third_party.md` | 要装的 Blender 扩展和 Unity MCP：版本、来源、许可、校验值 |

## 安装

放进 Claude Code 的 skills 目录：

```powershell
git clone https://github.com/XiaoboooOvO/character-port-skill "$HOME/.claude/skills/re-cos"
```

然后让 agent 读 `SKILL.md`，按 `method/env_setup.md` 装好 Blender、扩展和 Unity MCP。

## 前提

- 完整的源 3D 模型（网格、UV、贴图）和目标头像的 FBX 与 Unity 工程。
- 源模型和头像的使用许可由使用者自负。
- 人形、骨架可映射到目标、体型差中等。

## 开源协议 · License

Re:CoS 采用 [Apache License 2.0](LICENSE)。欢迎自由使用、改进与分享这本赛博裁缝手册，包括商业用途。项目的贡献记录见 [NOTICE](NOTICE)。

协议适用于项目有权授权的原创文档、方法说明、模板和代码。第三方工具、模型、贴图及包含第三方素材的试装展示图片仍遵循各自的授权；第三方依赖见 [third_party.md](third_party.md)。

## 幕后的裁缝们 · Acknowledgements

Re:CoS 诞生于人与 AI 的共同探索。

感谢 [Claude](https://github.com/claude)、[ChatGPT](https://github.com/codex) 与 [Gemini](https://github.com/gemini-code-assist)，共同参与这个项目的探索、设计与迭代。
