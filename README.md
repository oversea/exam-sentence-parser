# 考研长难句句法解析器（Exam Long Sentence Parser）

一个 WorkBuddy 插件／Skill，用结构化句法体系拆解英语长难句：输出「原文切片—成分—担当者—判断依据」，识别 S/V/O/C/A、从句类型、非谓语与特殊结构；体系明示多解时并列输出各解；着色按宿主能力自动降级。

本仓库仅包含**合规发布版**。本地自用版（含原资料引文、行号、书名与人名）不在仓库中。

## 触发示例

- 「拆分这句长难句并标注主干：The evidence that animals have emotions is growing.」
- 「判断这个从句是定语从句还是同位语从句，并说明依据。」
- 「把句子成分按颜色高亮，输出可复制的着色例句。」

## 目录结构

```text
exam-sentence-parser/
├── .codebuddy-plugin/plugin.json    插件清单
├── skills/exam-sentence-parser/     技能正文与 references
├── ai.workbuddy/assets/icon.svg     图标
├── dist/                            v1.2.0 发布包（plugin + skill + 官方市场上传包）
├── platforms/doubao/                豆包智能体发布资产（设定描述 / 扣子知识库方案 / 发布说明）
├── CHANGELOG.md
├── LICENSE
└── README.md
```

## 安装

### 方式一：作为 WorkBuddy 插件安装

把本仓库放到本地市场目录：

```bash
git clone <你的仓库地址> ~/.workbuddy/plugins/marketplaces/workbuddy-plugins-local/exam-sentence-parser
```

然后在 WorkBuddy 中通过插件管理启用，或执行：

```bash
python3 <WorkBuddy 安装目录>/plugins/workbuddy-builtin/skills/plugin-creator/scripts/register_plugin.py \
  ~/.workbuddy/plugins/marketplaces/workbuddy-plugins-local/exam-sentence-parser
```

### 方式二：只装 Skill

取 `dist/exam-sentence-parser-skill-v1.2.0.zip`，解压到对应 Agent 的 `skills/` 目录。例如：

- WorkBuddy：`~/.workbuddy/skills/`
- OpenCode：`~/.opencode/skills/`
- DeepSeek Harness：`~/.dsh/skills/`（默认扫描根，rank 400；也兼容共享根 `~/.agents/skills/`）
- OpenCode：`~/.opencode/skills/`

DeepSeek Harness / OpenCode 装完 Skill 后，新会话中说出触发语即可调用；无需连接器或 API Key。

### 豆包

豆包没有文件系统式 Skill 加载，走智能体路线，见 `platforms/doubao/`：

- `智能体设定描述.md`：压缩提示词，直接粘贴到豆包「创建 AI 智能体」的设定描述（约 1750 字，在上限内）。
- `扣子知识库方案.md`：把全部规则文件上传扣子知识库后发布到豆包，获得完整能力。
- `发布说明.md`：两条路线的分步操作与渲染降级说明。

豆包聊天区不渲染色块，固定走 L3 纯文本着色。

## 着色降级

着色默认输出，按宿主能力自动选级：

| 级别 | 环境 | 形态 |
|---|---|---|
| L0 | WorkBuddy 内联组件 | 真实色块 + 图例，片段内只放英文原词 |
| L1 | 保留 inline style 的预览 | 可复制 `<mark style>` / `<span style>` HTML |
| L2 | 只认固定 token 的聊天区 | `==` / `!!` / `++` 近似色，图例仍写精确 hex |
| L3 | 纯文本、盲测判分 | 先完整英文原句 + 完整参考译文，再英中同标签成分对齐表 + 同一图例（先整句、后拆解） |

盲测三字段判分协议固定走 L3，不启用富文本，按其三字段协议输出。

### DSH web 看到彩色卡片的前置条件

DSH web 聊天区恒把 HTML 当字面文本，因此对话里固定走 L3（先整句 → 对齐表 → 图例 → 骨架）。要看到真实彩色卡片，需：① 安装 `dsh-markdown-render-plus`（`dsh plugin --profile web add dsh-markdown-render-plus`，允许 inline CSS）；② 轻触 `cordis.patch.yml` 触发热重载（或重启 web 端），插件面板显示「Markdown 渲染增强 · 启用」；③ 把 L1 彩色版保存为 `.md` 在**右侧文件预览**打开。详见 `skills/exam-sentence-parser/references/color_scheme.md` 第 7 节与 DSH 插件仓库 `oversea/dsh-exam-sentence-parser` 的 README。

**L1 彩色显示示例**（支持 inline style 的预览中直接呈现）：

原句：<span style="background-color:#FFF2B8;color:#1a1a1a;padding:2px 3px;border-radius:4px">I</span> <span style="background-color:#FFB0B0;color:#1a1a1a;padding:2px 3px;border-radius:4px">sent</span> <span style="background-color:#BFE3FF;color:#1a1a1a;padding:2px 3px;border-radius:4px">her</span> <span style="background-color:#BFE3FF;color:#1a1a1a;padding:2px 3px;border-radius:4px">a letter</span>.

译文（同成分同色）：<span style="background-color:#FFF2B8;color:#1a1a1a;padding:2px 3px;border-radius:4px">我</span><span style="background-color:#FFB0B0;color:#1a1a1a;padding:2px 3px;border-radius:4px">寄了</span><span style="background-color:#BFE3FF;color:#1a1a1a;padding:2px 3px;border-radius:4px">一封信</span><span style="background-color:#BFE3FF;color:#1a1a1a;padding:2px 3px;border-radius:4px">给她</span>。

图例（两句共用）：■ S 主语 #FFF2B8｜■ V 谓语 #FFB0B0｜■ O 宾语（IO/DO）#BFE3FF　**骨架**：SVOO

## 合规说明

发布版重写了表达层，未收录原书中的逐字引文、行号、书名与人名；保留的是判定逻辑与方法本身。版权保护表达，不保护方法。

## 许可证

MIT，见 [LICENSE](LICENSE)。
