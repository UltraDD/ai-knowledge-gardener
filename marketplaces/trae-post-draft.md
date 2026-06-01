# 〖Skill 创作〗AI 知识花园管家：让文档仓库不再越写越乱

> 一个让 AI 先读地图、再读正文、最后记得收拾桌面的 Markdown 工作区管家

---

## 一、Skill 简介

**AI Knowledge Gardener** 是一个面向 Markdown-heavy workspace 的知识整理 Skill。

它融合了两类能力：

1. **Context Navigator** —— 先读 `CONTEXT.md` / `INDEX.md` 这类入口地图，再按任务只读必要正文，避免递归扫描所有 Markdown。

2. **Knowledge Hygiene** —— 任务结束后判断产物该沉淀、归档、删除还是补索引，让文档仓库不会越写越乱。

**一句话定位**：它不是 RAG，也不是全库扫描器，而是让 AI 知道「先读哪里、别读哪里、做完以后怎么不把文档弄乱」。

---

## 二、解决的痛点

| 痛点 | 场景 |
|---|---|
| **入口迷失** | 项目 docs、决策记录、研究笔记越写越多，AI 每次接手都要重新 `ls` / 搜索 / 扫一遍 Markdown |
| **权威混乱** | `README.md`、`INDEX.md`、历史报告、临时笔记混在一起，不知道谁是当前权威源 |
| **收尾遗忘** | 做完任务后留下截图、报告、草稿、分析文件，但没人更新入口索引 |
| **重复摸索** | 下次 AI 接手同一个仓库，又要重新摸索一遍 |

---

## 三、使用场景

适合这些场景：

- 📚 **项目文档库** —— 产品文档、技术文档、API 文档越积越多
- 📝 **Obsidian Vault** —— 个人知识库需要 AI 能读懂的导航结构
- ⚖️ **决策记录** —— ADR、技术决策、会议纪要需要可追溯
- 🔬 **研究笔记** —— 调研报告、实验记录、分析文档需要分类管理
- 🤖 **AI 项目工作区** —— Prompt、配置、输出文件需要有序存放

---

## 四、创作思路

这个 Skill 的核心洞察是：**很多团队以为 AI 需要的是更强搜索，其实更常见的问题是「没有入口、没有权威源、没有收尾纪律」**。

所以我设计了 6 个模式，覆盖从「开始读」到「做完收尾」的完整闭环：

| 模式 | 做什么 | 像什么 |
|---|---|---|
| **Navigate** | 从索引进入，只读必要文件 | 像看地图找路，不是挨家挨户敲门 |
| **Bootstrap** | 给混乱 Markdown workspace 建 root map 和关键 INDEX | 像给花园画一张总平面图 |
| **Maintain** | 文档移动或新增后，只修最近的索引 | 像修剪枝叶，不是重新种树 |
| **Closeout** | 任务结束时判断什么该留、该删、该归档 | 像做完饭收拾厨房 |
| **Health Review** | 检查 stale route、authority drift 和 clutter | 像定期整理书架 |
| **Validate** | 用脚本检查 schema 和本地链接 | 像检查地图上的路是否还通 |

---

## 五、使用前后对比

### Before：混乱的文档仓库

```
project/
├── README.md (三年前写的)
├── docs/
│   ├── api-v1.md (已废弃)
│   ├── api-v2.md (当前在用)
│   ├── draft-analysis-2024-01.md
│   ├── draft-analysis-2024-06.md
│   └── screenshot-2024-03-15.png
├── decisions/
│   └── (散落在各处的决策)
├── report-final.md
├── report-final-v2.md
└── tmp-notes.md
```

AI 来了：先搜索所有 Markdown → 读了废弃的 API 文档 → 读了临时草稿 → 新报告直接丢在根目录 → 下次重新摸索。

### After：有地图的文档仓库

```
project/
├── CONTEXT.md ← "先读我，我告诉你们该去哪"
├── docs/
│   ├── INDEX.md ← "当前权威文档在这里"
│   ├── api-v2.md
│   └── archive/
│       └── api-v1.md
├── decisions/
│   ├── INDEX.md
│   └── 2024-06-01-use-index-first.md
└── _work/ (被忽略的临时文件夹)
```

AI 来了：先读 `CONTEXT.md` → 根据 Task Routing 只读 1-3 个正文 → 新产物分类为 authority/decision/analysis/temporary → 更新最近的 `INDEX.md` → 临时文件删除或放进 `_work/`。

---

## 六、示例 Prompt

### 场景 1：让 AI 帮你导航文档

```
这个项目的 API 文档在哪里？用 AI Knowledge Gardener 帮我找到正确的入口。
```

### 场景 2：给混乱的仓库建立索引

```
这个 docs 文件夹越来越乱了，用 AI Knowledge Gardener 帮我建立索引，让未来的 AI 知道先读哪里。
```

### 场景 3：任务收尾整理

```
这个调研任务做完了，用 AI Knowledge Gardener 帮我收尾：哪些文档要沉淀、哪些临时文件要删除？
```

### 场景 4：检查索引健康度

```
用 AI Knowledge Gardener 检查这个仓库的 Markdown 索引有没有 stale links 或缺失的权威源。
```

---

## 七、亮点总结

1. **渐进式披露** —— 先读索引，再读正文，避免一上来就递归扫描
2. **最小有用地图** —— 不追求索引所有文件，只建必要的导航节点
3. **闭环工作流** —— 从「开始读」到「做完收尾」完整覆盖
4. **可验证** —— 自带 validator 检查 schema 和本地链接
5. **无依赖** —— 纯 Markdown + Python 脚本，无需向量库或数据库

---

## 八、文件结构

```
ai-knowledge-gardener/
├── skill/
│   └── ai-knowledge-gardener/
│       ├── SKILL.md              # Skill 入口
│       ├── references/
│       │   ├── navigation-checklist.md   # Navigate 模式
│       │   ├── bootstrap-workflow.md     # Bootstrap 模式
│       │   ├── maintenance-rules.md      # Maintain 模式
│       │   ├── hygiene-workflow.md       # Closeout / Health Review 模式
│       │   └── index-template.md         # 索引模板
│       └── scripts/
│           └── validate_indexes.py       # Validate 模式
├── examples/
│   └── minimal-workspace/        # 可公开演示的示例
└── marketplaces/
    └── trae-post-draft.md        # 本文件
```

---

## 九、创作心得

我最满意的地方是它把「AI 怎么读资料」和「AI 做完以后怎么不制造知识垃圾」合成了一条闭环。

很多知识管理工具只关注「怎么存」，但这个 Skill 更关注「怎么读」和「怎么收尾」。因为对于 AI 协作来说，**一张人类和 AI 都能看懂的地图，比完美的分类系统更重要**。

---

## 十、快速开始

1. 把 `skill/ai-knowledge-gardener/` 导入 TRAE SOLO Skill
2. 打开一个 Markdown-heavy workspace
3. 试试这些 prompt：
   - "用 AI Knowledge Gardener 导航这个项目的文档"
   - "用 AI Knowledge Gardener 给这个仓库建立索引"
   - "用 AI Knowledge Gardener 检查索引健康度"

---

*基于 MIT 协议开源，灵感来自 UltraDD/context-navigator-skill*
