# Karpathy LLM Wiki 方法论

Karpathy 的 [LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) 核心思想是：**让 LLM 增量构建并维护一个持久的 wiki**，而非简单的检索增强生成（RAG）。

参考文章：[NikolaAI](三层架构包括：原始源（不可变）→ Wiki（LLM 生成的 markdown）→ Schema（配置文档指导行为）。)

## 核心架构

三层架构包括：原始源（不可变）→ Wiki（LLM 生成的 markdown）→ Schema（配置文档指导行为）。

### 第一层：Raw Sources（原始资料）
你的资料库。文章、论文、图片、数据文件，什么都往里丢。这一层是不可变的——LLM 只读不写，这是你的信息源头。
实操上，Karpathy 用 Obsidian Web Clipper 浏览器插件把网页文章一键转成 Markdown，再用快捷键把文章里的图片全部下载到本地。这样 LLM 就能直接读图，不用依赖可能失效的外链。
### 第二层：Wiki（知识库）
LLM 生成和维护的 Markdown 文件集合。包括：摘要页、实体页、概念页、对比分析、综述文章、索引文件。所有页面之间有交叉链接。
关键点：这一层完全由 LLM 拥有。你读，它写。每次新增一个原始资料，LLM 不只是写一篇摘要，它会更新所有相关的实体页、概念页，标注新旧数据的矛盾，维护交叉引用。一个新资料可能触发 10-15 个页面的更新。
### 第三层：Schema（规则文件）
一个配置文档（比如 Claude Code 的 CLAUDE.md），告诉 LLM wiki 的结构规范、命名约定、工作流程。这是让 LLM 从"通用聊天机器人"变成"专业 wiki 维护员"的关键。你和 LLM 一起迭代这个文件，越用越精确。

## 三大核心操作：Ingest、Query、Lint
架构搭好之后，日常使用就围绕三个动作展开。
### Ingest（摄入）
往 raw 目录丢一个新资料，让 LLM 处理它。LLM 会读原文，写摘要页，更新索引，然后扫一遍 wiki 里所有相关页面做增量更新。
Karpathy 说他更喜欢一次处理一个资料，全程参与——读 LLM 写的摘要，检查更新，引导 LLM 该强调什么。当然你也可以批量丢一堆资料让 LLM 自己处理，看你的风格。
### Query（查询）
对着 wiki 提问。LLM 先读索引文件找到相关页面，再深入阅读，最后综合回答。答案可以是 Markdown 文档、对比表格、Marp 幻灯片、matplotlib 图表——取决于你问什么。
这里有个我觉得很聪明的地方：好的回答可以反哺 wiki。你做了一个对比分析，觉得有价值？存回 wiki 变成新页面。你的每次提问都在给知识库"加料"，不会消失在聊天记录里。
### Lint（健康检查）
定期让 LLM 给 wiki 做体检：找矛盾的数据、过时的结论、没有入链的孤立页面、被提到但还没有独立页面的概念、可以用网络搜索补充的数据缺口。

## 生产环境经验

1. 先分类再提取。 不要把所有文档一视同仁。50 页的报告和 2 页的信件需要不同的处理策略。先按类型分类，再用类型专属的提取流程。这能省大量 token，结果也更好。
2. 给索引设 token 预算。 他们用了四级渐进式披露：L0（约 200 token，项目上下文，每次会话都加载）、L1（1-2K，索引文件，会话开始时加载）、L2（2-5K，搜索结果）、L3（5-20K，完整文章）。关键纪律：不读完索引就不读全文。
3. 每种实体类型一个模板。 人物页、事件页、文档摘要页需要不同的字段结构。他们定义了 7 种实体类型，每种有专属的必填字段。LLM 会严格遵守，wiki 的结构一致性就有了保障。
4. 每个任务产出两个输出。 这条最关键。用户问了一个分析问题，LLM 给出答案——这是输出一。输出二是把相关发现更新回 wiki 对应的文章。如果不在 schema 里明确要求这一点，LLM 做完分析就把知识丢在聊天记录里了。
5. 从第一天就设计跨域标签。 如果你的知识可能跨多个项目、客户或研究领域，在 frontmatter 里加 domain 标签。出现在多个领域的共享实体（人物、组织、概念）会成为知识图谱里最有价值的节点。后期补这个很痛苦。
6. 人类负责验证。 LLM 可以在不引用来源的情况下做综合，你不仔细看根本发现不了。在 schema 里强制要求来源引用，定期抽查 wiki 内容——不只是查最终交付物。LLM 是作者，你是主编。


# 开源框架推荐：

---

## 🔧 1. SwarmVault（⭐ 384+）
**GitHub**: https://github.com/swarmclawai/swarmvault

### 核心优势
- ✅ **本地优先架构**：所有数据存储在本地，支持 git 版本控制，天然支持团队协作 
- ✅ **弹性扩展设计**：混合搜索（SQLite FTS + 语义嵌入）支持百页以上知识库，`compile --max-tokens` 控制输出规模 
- ✅ **MCP 协议支持**：作为 MCP Server 暴露能力，可被 Claude Code、Cursor、Codex 等 48+ 工具调用 
- ✅ **任务记忆系统**：`task start/update/finish` 记录跨会话任务历史，支持团队接力开发 
- ✅ **冲突检测**：自动标记不同来源的矛盾主张，支持人工审核队列 

### 团队协作用法
```bash
# 初始化团队知识库
swarmvault init --profile team-research

# 添加共享数据源
swarmvault source add ./shared-docs/ --guide

# 多人编译后合并
swarmvault graph merge ./alice-graph.json ./bob-graph.json --out combined.json

# 为不同角色生成上下文包
swarmvault context build "Refactor auth module" --target ./src --budget 8000
```

---

## 🧩 2. Kompl（Knowledge Compiler）
**GitHub**: https://github.com/tuirk/Kompl

### 核心优势
- ✅ **批量异步编译**：支持批量添加源后后台编译，适合团队异步协作 
- ✅ **三层实体解析**：模糊匹配 + 向量 + LLM 消歧，自动合并"LLM"/"大语言模型"等变体 
- ✅ **MCP 原生集成**：提供 `search_wiki`、`read_page` 等标准工具，便于嵌入现有工作流 
- ✅ **成本与速率控制**：支持每日预算上限、速率限制，适合企业级部署 

### 扩展性设计
```yaml
# 配置示例：支持多模型路由与降级
providers:
  primary: gemini-flash  # 主模型
  fallback: ollama/gemma4  # 本地降级
tasks:
  compileProvider: primary
  queryProvider: fallback  # 查询用轻量模型
```

---

## 🌐 3. OmegaWiki（⭐ 480+）
**GitHub**: https://github.com/skyllwt/OmegaWiki

### 核心优势
- ✅ **完整研究生命周期**：23 个 Claude Code Skills 覆盖"论文摄入→知识图谱→论文撰写→审稿回复"全流程 
- ✅ **类型化知识图谱**：9 种实体类型 + 9 种关系边，支持结构化查询与推理 
- ✅ **中英双语支持**：原生支持中英文混合知识库，适合国际化团队 
- ✅ **技能插件机制**：新 Skills 每周更新，团队可自定义领域技能 

### 团队工作流示例
```bash
# 团队成员添加论文
claude "Add this paper to OmegaWiki" --file ./paper.pdf

# 自动生成对比分析
claude "Generate comparison table of LLM architectures"

# 导出团队共享报告
omega export --format marp --output ./team-review.marp
```

---

## 📚 4. Synthadoc（⭐ 231+）
**GitHub**: https://github.com/axoviq-ai/synthadoc

### 核心优势
- ✅ **零 API 密钥模式**：支持通过 Claude Code / Opencode 订阅调用，无需额外 API Key 
- ✅ **YouTube 转录摄入**：自动提取字幕生成带时间戳的知识页面，适合会议记录共享 
- ✅ **知识缺口检测**：查询结果薄弱时自动建议补充搜索，引导团队完善知识库 
- ✅ **钩子与调度系统**：支持 `on_ingest_complete` 等事件钩子 + cron 调度，便于集成 CI/CD 

### 企业级特性
| 特性 | 说明 |
|------|------|
| 🔐 审计追踪 | `audit.db` 记录每次摄入的源哈希、token 消耗、时间戳 |
| 💰 成本控制 | 软警告 + 硬阈值双机制，防止预算超支 |
| 🌍 多语言查询 | 支持中文/日文/韩文查询，无虚假知识缺口误报 |
| 🔄 多模型支持 | Gemini/Groq/Ollama/Anthropic/OpenAI/DeepSeek 等 7+ 后端 |

---

## 🔄 5. Link MCP（轻量级方案）
**GitHub**: https://github.com/gowtham0992/link

### 适合场景
- 小团队快速启动，无需复杂配置
- 需要标准 MCP 接口与现有工具链集成
- 重视代码健康检查与图谱修复

### 核心命令
```bash
# 一键体验预置知识库
python3 link.py demo

# 健康检查与自动修复
link.py doctor --fix

# 重建本地知识图谱链接
link.py rebuild-backlinks
```

---