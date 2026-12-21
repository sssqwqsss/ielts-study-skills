# IELTS Study Skills

如果你正在跟 B 站公开课自学雅思，多半遇到过同一个痛点：老师讲得很细，但**没有现成、系统、方便二次批注的笔记**，自己边听边整理又太耗时间。

本项目基于 B 站四门主流雅思公开课（2023–2025 版），借助 AI 助手（如 Codex、Claude Code、Antigravity 等）在真实备考过程中边学边整理，沉淀了 **38 份可直接打开批注的 DOCX 四科方法笔记**。

这个仓库提供三层核心价值：

1. **拿来就能用的 38 份现成笔记**：覆盖听说读写四科核心题型，下载即读可批注，无需懂代码或配环境。
2. **不会过时的笔记整理 Skill**：真题和公开课每年更新，具体笔记有时效性，但整理笔记的 Skill 可长期复用——换新课或换老师，依然能按同样规范继续生成。
3. **可高度自定义的练后复盘流程**：在爱听写等公开练习网站完成做题（或录好口语音频）后，由 AI 助手授权抓取作答与平台反馈（或转写录音），结合课程方法输出定制化的深度复盘。

> 原创代码、Skill 规则、模板与合成示例采用 [MIT License](LICENSE) 开源；课程笔记仅供个人学习交流，来源与权利边界见 [THIRD_PARTY.md](THIRD_PARTY.md)。

## 1. 怎么用（按需选一种即可）

- **只想看现成笔记（零门槛）**　直接打开[四科笔记索引](notes/README.md)，按科目和题型下载对应的 `.docx` 文件，用 Word / WPS / Pages 边看边做批注即可，无需安装任何工具。
- **想用 AI 助手整理新课 / 做练习复盘（推荐）**　不需要自己一步步折腾配置。直接把 [Agent 自动接入指南](docs/agent-setup.md) 发给你的 AI 助手，按提示确认授权后，由助手代你完成环境检查、爱听写结果页只读抓取与口语录音转写接入。可直接发送：
  > 请先读取 `docs/agent-setup.md`，帮我检查并接入这个仓库的雅思复盘与笔记整理流程（含爱听写只读抓取与口语录音转写），列出需要我确认的授权项后再执行。
- **想先看离线示例怎么跑**　可对照[原创课程输入](examples/synthetic/unit.toml)与[一页成品](examples/synthetic/reading.docx)，或参考[快速开始](docs/getting-started.md)在本地复现与渲染。

## 2. 样页预览

| 方法与规则页 · 口语 Part 1 | 题目与复盘修订页 · 阅读复盘 |
| --- | --- |
| [![口语笔记第 1 页，展示回应、扩展和组织方法](docs/assets/speaking-part1.png)](docs/assets/speaking-part1.png) | [![阅读复盘第 1 页，展示题面高亮、原文定位、错答核对与逐题修订](docs/assets/reading-review.png)](docs/assets/reading-review.png) |
| 课程方法页（口语 P05–P06 第 1 页）：开篇原则、配色规则与答题结构表。 | 具体复盘页（原创阅读复盘第 1 页）：原题、原文同号定位、错答核对与逐题修订。 |

点击图片可放大。两图均来自 DOCX 实际渲染，口语页受[第三方内容边界](THIRD_PARTY.md)约束。

## 3. 现成四科笔记（共 38 份）

| 科目 | 份数 | 对应课程版本 | 核心覆盖内容 |
| --- | ---: | --- | --- |
| [听力](notes/README.md#听力) | 7 | 2025 剑桥 20 版 | 填空预测、地图路线、选择与配对 |
| [口语](notes/README.md#口语) | 9 | 2023 方法课版 | 直接回应、话题展开、Part 1–3 结构 |
| [阅读](notes/README.md#阅读) | 9 | 2024 剑桥 18 版 | 预读顺序、原文定位、判断与匹配 |
| [写作](notes/README.md#写作) | 13 | 2025 公开课版 | 小作文图表分组、大作文审题、论证与范文 |

## 4. 用可复用 Skill 整理新版课程

公开课和真题每年更新，单靠静态笔记会过时。本仓库的 [课程笔记 Skill](.agents/skills/ielts-course-notes/SKILL.md) 沉淀了四科笔记结构、统一配色与题号回指规范；把新课的讲义页码、逐字稿和原题交给 AI 助手即可继续产出同款可批注 DOCX（缺材料时先列缺项，不凭空编造）。例如：

> 按 ielts-course-notes 整理阅读单元 R01。只读取 examples/synthetic/unit.toml 内的讲义与模拟转写。保留两题的题面和完整原文，在证据旁标同一题号。另存到我的私有输出目录，报告来源覆盖和逐页检查结果。

## 5. 可高度自定义的练后复盘（与现有公开仓的区别）

典型流程很简单：**在爱听写等公开练习网站完成做题（或录好口语音频）→ 让 AI 助手授权只读抓取结果页（或转写录音、手工粘贴材料）→ 自动按四科规则生成可批注的定制复盘 DOCX**。首次使用直接把 [Agent 自动接入指南](docs/agent-setup.md) 发给助手即可完成接入。

相比常见以资料导航、通用提示词或固定模板打分为主的公开雅思仓库，本项目复盘模块的特点在于**高度可自定义**：全部规则均为纯 Markdown 文件（[共同契约](.agents/skills/_shared/review-contract.md) + 写作 [ielts-writing-revision](.agents/skills/ielts-writing-revision/SKILL.md) / 阅读 [ielts-reading-review](.agents/skills/ielts-reading-review/SKILL.md) / 听力 [ielts-listening-review](.agents/skills/ielts-listening-review/SKILL.md) / 口语 [ielts-speaking-review](.agents/skills/ielts-speaking-review/SKILL.md)），可自由调整复盘顺序、颜色标注与课程体系，侧重在原题原稿上做原位对照，并独立复核平台 AI 纠错中的误判（不盲信机器估分）。配套[基线与错题模板](templates/error-log/README.md)，原创写/读复盘示例见 [复盘示例说明](docs/review-examples.md)。

## 6. 工作流程

```mermaid
flowchart LR
  A[已有笔记] --> B[按题型检索] --> C[另存副本并批注]
  D[自备讲义和转写] --> E{单元与证据齐全？}
  E -->|缺项| F[补齐指定材料]
  F --> E
  E -->|齐全| G[分科整理 DOCX]
  G --> H[核对内容与包结构]
  H --> I[渲染并逐页检查]
  I -->|通过| C
  I -->|有问题| G
```

[设计依据](docs/design.md)解释笔记与复盘两条入口的设计思路，[质量检查](docs/quality.md)说明如何做逐页排版验收。

## 7. 当前已验证范围

本仓库包含 38 份课程笔记、1 套课程整理 Skill、4 套练后复盘 Skill 与空白模板、原创课程与写/读复盘示例、包检查及本地渲染缓存脚本。目前已在 macOS 渲染环境下完成 17 份课程笔记及全部原创示例（共 7 页）的逐页视觉抽检，其余 21 份沿用既有视觉基线；通用 LibreOffice 适配、Windows / Word / WPS 跨应用分页及不同客户端的在线网页抓取可按需在本地验证。

## 8. 来源、许可与隐私

- **开源协议**：本项目原创代码、五套 Skill 规则、空白模板与合成示例按 [MIT License](LICENSE) 发布。
- **来源标注**：[来源导航](sources/README.md)区分官方说明、教师方法和整理者补充；四门公开课入口与第三方内容边界见 [THIRD_PARTY.md](THIRD_PARTY.md)。
- **隐私边界**：个人练习原件、作答、录音、本地配置（`config.local.toml`）与渲染缓存均保存在仓库外的私有工作区，不纳入 Git。使用云端模型前请自行确认材料权限与数据去向。

## 9. 反馈

如发现笔记错漏、排版异常或规则改进建议，欢迎按[问题记录模板](docs/quality.md#问题记录模板)提交 Issue，提供科目、分集、页码、预期和实际表现。涉及隐私或权利问题时仅提供定位与问题摘要，避免附上原始材料。
