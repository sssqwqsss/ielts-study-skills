# IELTS Study Skills

用 38 份可批注的 DOCX 学习雅思听说读写方法，用 `ielts-course-notes` 把课程材料整理成同类笔记，并用四科复盘 Skill 对自己的练习作答做结构化复盘。原创代码、Skill 规则、模板与合成示例采用 [MIT License](LICENSE) 开源；课程笔记仅供个人学习交流，来源与权利边界见 [THIRD_PARTY.md](THIRD_PARTY.md)。

## 1. 快速体验

- **直接读**　打开[四科索引](notes/README.md)，选择题型，用支持 DOCX 的应用打开。无需安装 Python 或配置智能助手。
- **交给 Agent 自动接入（推荐）**　不需要手工逐步配置环境。把 [Agent 自动接入指南](docs/agent-setup.md) 发给你的 AI 助手（Codex / Claude Code / Antigravity 等），确认授权后由它代你完成依赖检查、爱听写结果页读取与口语录音转写接入。可直接发送：
  > 请先读取 `docs/agent-setup.md`，帮我检查并接入这个仓库的雅思复盘与笔记整理流程（含爱听写只读抓取与口语录音转写），列出需要我确认的授权项后再执行。
- **手工复现示例**　也可对照[原创输入](examples/synthetic/unit.toml)与[一页成品](examples/synthetic/reading.docx)，按[快速开始](docs/getting-started.md)在本地生成并渲染。

## 2. 样页预览

| 阅读 · 句子填空 | 口语 · Part 1 |
| --- | --- |
| [![原创阅读示例第 1 页，按时间区分两次借用](docs/assets/reading-r01.png)](docs/assets/reading-r01.png) | [![口语笔记第 1 页，展示回应、扩展和组织方法](docs/assets/speaking-part1.png)](docs/assets/speaking-part1.png) |
| 原创 R01 第 1 页。沿〔1〕找出 morning 对应的证据。 | 口语 P05–P06 第 1 页。对照开篇提示和答题结构表。 |

点击图片可放大。两图均来自 DOCX 的实际渲染，口语页受[第三方内容边界](THIRD_PARTY.md)约束。

## 3. 四科笔记

| 科目 | 份数 | 从这里开始 |
| --- | ---: | --- |
| [听力](notes/README.md#听力) | 7 | 填空预测、地图路线、选择与配对 |
| [口语](notes/README.md#口语) | 9 | 直接回应、话题展开、事实与观点 |
| [阅读](notes/README.md#阅读) | 9 | 预读顺序、原文定位、判断与匹配 |
| [写作](notes/README.md#写作) | 13 | 图表分组、审题、论证与范文 |

## 4. 用自己的课程生成笔记

让助手读取[课程 Skill](.agents/skills/ielts-course-notes/SKILL.md)，提供课程版本、完整单元、讲义页码、转写和必要题文。下面是一段可直接使用的请求。

> 按 ielts-course-notes 整理阅读单元 R01。只读取 examples/synthetic/unit.toml 内的讲义与模拟转写。保留两题的题面和完整原文，在证据旁标同一题号。另存到我的私有输出目录，报告来源覆盖和逐页检查结果。

缺材料时先列出缺项。固定示例生成器只复现 R01，其他课程由助手按规则整理。

## 5. 工作流程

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

[设计依据](docs/design.md)解释两条入口和标注规则。[质量检查](docs/quality.md)说明怎样验收及保留草稿。

## 6. 支持范围

当前主线提供 38 份课程笔记、课程整理 Skill、四科练后复盘 Skill 与空白模板、原创课程与写/读复盘示例、包检查和本地渲染缓存。Mac 自定义渲染入口已验证 17 份课程笔记及全部原创示例（共 7 页）。其余 21 份沿用原视觉基线。通用 LibreOffice 适配、Windows / Word / WPS 跨应用分页、各客户端自动发现 Skill 与在线网页采集按需另行验证。

## 7. 四科练习复盘

主线内置四科完全自包含的复盘 Skill（[共同契约](.agents/skills/_shared/review-contract.md)）：写作 [ielts-writing-revision](.agents/skills/ielts-writing-revision/SKILL.md)、阅读 [ielts-reading-review](.agents/skills/ielts-reading-review/SKILL.md)、听力 [ielts-listening-review](.agents/skills/ielts-listening-review/SKILL.md) 与口语 [ielts-speaking-review](.agents/skills/ielts-speaking-review/SKILL.md)，配套[基线与错题模板](templates/error-log/README.md)（按需另存到私有工作区）。

首次使用无需手工折腾配置：先让助手读 [Agent 自动接入指南](docs/agent-setup.md) 完成授权与环境接入，之后直接把爱听写结果页链接、口语录音路径或手工整理的题面/作答发给助手即可自动复盘（不提供自动官方估分或默认进度写入）。原创写/读复盘示例与复现说明见 [复盘验收记录](docs/b2-review-skills-todo.md)。

## 8. 来源、许可与隐私

- **开源协议**：本项目原创代码、五套 Skill 规则、空白模板与合成示例按 [MIT License](LICENSE) 发布。
- **来源标注**：[来源导航](sources/README.md)区分官方说明、教师方法和整理者补充；课程出处与第三方内容边界见 [THIRD_PARTY.md](THIRD_PARTY.md)。
- **隐私边界**：原始练习材料、个人作答、本地配置（`config.local.toml`）与渲染缓存均应保留在私有工作区，不纳入 Git。使用外部助手或云端服务前，请自行确认材料权限和数据去向。

## 9. 反馈

通过[问题记录模板](docs/quality.md#问题记录模板)向维护者提供科目、分集、页码、预期和实际表现。涉及隐私或权利问题时仅提供定位与问题摘要，避免附上原始材料。
