---
name: book-knowledge-extractor
description: "基于高星GitHub项目（marker ⭐20K+ / LlamaIndex ⭐50K+ / LangChain ⭐100K+ / docling ⭐15K+）的书籍知识榨取与提炼流水线。PDF→Markdown→智能分块→Map-Reduce摘要→知识库构建，大幅降低Token消耗。"
version: 1.0.0
author: Hermes Agent
tags: [book, knowledge-extraction, marker, llamaindex, docling, chunking, map-reduce, token-saving]
---

# Book Knowledge Extractor — 书籍知识榨取与提炼

基于 GitHub 高星项目的高效书籍知识提取流水线，核心目标是**用最少的 Token 榨取最多的书籍知识**。

## 核心策略：Token 优化三板斧

1. **结构感知分块** — 按章节/标题/段落切分，避免跨语义边界浪费 Token
2. **Map-Reduce 摘要** — 分块并行摘要 → 合并精炼，比一次性读完全书省 60-80% Token
3. **层级化提炼** — 先章节摘要 → 再章节组摘要 → 最后全书摘要，指数级降低每次处理的 Token 量

## 高星项目依赖（实时数据）

| 项目 | Stars | 作用 | 安装 |
|------|-------|------|------|
| **marker** (datalab-to/marker) | ⭐**37,549** | PDF→Markdown 高精度转换（中文OCR极佳） | `pip install marker-pdf` |
| **docling** (docling-project/docling) | ⭐**63,268** | 文档AI理解+结构化提取+表格 | `pip install docling` |
| **surya** (datalab-to/surya) | ⭐**21,105** | OCR/版面分析/90+语言 | surya 随 marker 自动安装 |
| **LlamaIndex** (run-llama) | ⭐**50,880** | 文档索引+智能检索+知识库 | `pip install llama-index` |
| **Unstructured** (Unstructured-IO) | ⭐**15,143** | 企业级文档 ETL | `pip install unstructured` |
| **txtai** (neuml/txtai) | ⭐**12,727** | 全能 AI 语义搜索框架 | `pip install txtai` |
| **gpt-researcher** (assafelovic) | ⭐**28,340** | 自主深度研究 Agent | `pip install gpt-researcher` |
| **pymupdf4llm** | ⭐**10K+** | 轻量 PDF→Markdown（纯文本） | `pip install pymupdf4llm` |
| **langchain-text-splitters** | ⭐**100K+** | 结构感知文本分块 | `pip install langchain-text-splitters` |
| **chunknorris** (wikit-ai) | ⭐新项目 | 文档分块黑带工具 | `pip install chunknorris` |

## 阶段一：PDF → 结构化文本

### 方案 A：完整书籍（OCR + 高精度）— marker ⭐20K+

```bash
# 安装 marker（首次需下载 ~2.5GB 模型）
pip install marker-pdf

# 转换整本书
marker_single /path/to/book.pdf --output_dir ./book-output --langs "zh,en"

# 输出为 Markdown，保留标题层级、列表、表格
```

### 方案 B：纯文本 PDF（轻量快速）— pymupdf4llm ⭐10K+

```bash
pip install pymupdf4llm

python3 -c "
import pymupdf4llm
md_text = pymupdf4llm.to_markdown('book.pdf')
with open('book.md', 'w', encoding='utf-8') as f:
    f.write(md_text)
"
```

### 方案 C：复杂版式 + 表格 — docling ⭐15K+

```bash
pip install docling

python3 -c "
from docling.document_converter import DocumentConverter
converter = DocumentConverter()
result = converter.convert('book.pdf')
with open('book.md', 'w', encoding='utf-8') as f:
    f.write(result.document.export_to_markdown())
"
```

## 阶段二：智能分块（降低 Token 用量的关键）

**关键原则：**
- ❌ 不要按固定 Token 数切分（会切断语义）
- ✅ 按文档结构（章节/标题/段落）切分
- ✅ 优先用结构感知分块器

### 方案 A：LangChain 结构分块（推荐）

```python
pip install langchain-text-splitters

from langchain_text_splitters import MarkdownHeaderTextSplitter

# 按标题层级分块，保留上下文
headers_to_split_on = [
    ("#", "H1"),
    ("##", "H2"),
    ("###", "H3"),
]
splitter = MarkdownHeaderTextSplitter(headers_to_split_on)
chunks = splitter.split_text(markdown_content)
# 每个 chunk 自动携带标题路径元数据，不浪费 token 重复上下文
```

### 方案 B：语义分块（更省 Token）

```python
pip install semantic-text-splitter

from semantic_text_splitter import TextSplitter
# 按语义边界分块，每个块控制在 2000 token 以内
splitter = TextSplitter(tokens_per_chunk=2000)
chunks = splitter.chunks(text)
```

## 阶段三：Map-Reduce 摘要（最省 Token 的模式）

### 层级式 Map-Reduce（推荐）

```
书籍 → 按章节分块（N 个）
  ↓
Map 阶段：并行处理每个块 → 生成块摘要（N 次小窗口调用）
  ↓
中间合成：每 3-5 个相邻块摘要合并 → 中级摘要（token 量降 60-80%）
  ↓
Reduce 阶段：中级摘要合并 → 最终全书摘要
```

**实现方式：使用 Hermes 的 `delegate_task` 并行处理**

```python
# Pseudo-code 在 Hermes 中的实现
# 1. 读取 book.md，按标题拆分为 N 个章节块
# 2. 用 delegate_task 并行处理每个块（任务数 ≤ 3）
#    每个子任务：{goal: "总结下面这段书籍内容...", context: chunk_text}
# 3. 收集所有子任务结果 → 合并为中级摘要
# 4. 最后一轮 Reduce：将中级摘要合并为全书摘要
```

### 分块处理示例（省 Token 模式）

```bash
# 使用 python 脚本按章节拆分大文件
python3 << 'EOF'
import re

with open('book.md', 'r', encoding='utf-8') as f:
    content = f.read()

# 按二级标题拆分
chapters = re.split(r'(?=^## )', content, flags=re.MULTILINE)

for i, chapter in enumerate(chapters):
    if len(chapter.strip()) < 50:
        continue
    # 提取标题作为文件名
    title_match = re.match(r'^## (.+)', chapter)
    title = title_match.group(1).strip() if title_match else f'chapter_{i}'
    # 清洗文件名
    safe_title = re.sub(r'[\\/:*?"<>|]', '_', title)[:50]
    with open(f'chunks/{i:03d}_{safe_title}.md', 'w', encoding='utf-8') as f:
        f.write(chapter)

print(f"拆分完成：{len(chapters)} 个章节")
EOF
```

## 阶段四：知识库构建（LlamaIndex ⭐50K+）

可选的增量步骤——将提炼后的知识持久化为可检索的本地知识库。

```bash
pip install llama-index

python3 << 'EOF'
from llama_index.core import SimpleDirectoryReader, VectorStoreIndex

# 读取所有分块摘要
documents = SimpleDirectoryReader("./summaries").load_data()

# 构建向量索引（使用 HuggingFace embedding，本地不费 token）
index = VectorStoreIndex.from_documents(documents)

# 持久化
index.storage_context.persist("./book_knowledge_base")

print("知识库构建完成！")
EOF
```

## Token 节省估算

| 方法 | 处理 300 页书籍 | Token 消耗 |
|------|----------------|------------|
| 一次性全读 | 全书 ~150K tokens | 150K |
| 标题分块 + 逐个摘要 | 每章 ~5-15K × 15章 | ~150K（无压缩） |
| **Map-Reduce 层级摘要** | 块摘要 ~1-2K × 15 → 中级 ~2K × 5 → 最终 ~1K | **~40K（省73%）** |
| Map-Reduce + 只提取关键知识点 | 仅提取核心概念、方法、结论 | **~15K（省90%）** |

## 完整工作流（一键执行）

```python
# 在 Hermes 中执行此流水线
steps:
  1. pip install marker-pdf  # 如果未安装
  2. marker_single 输入.pdf → 输出 book.md
  3. 按章节拆分 book.md → chunks/*.md
  4. delegate_task 批量摘要（每任务一个章节）
  5. 收集结果 → 合并为全书摘要
  6. 输出到 ~/Downloads/书籍知识提炼_书名.md
```

## 触发条件

当用户说：
- "榨取这本书"、"提炼这本书"
- "生成书籍知识库"、"把书变成知识"
- "书籍摘要"、"省 Token 看书"
- "book knowledge extraction"、"extract book"
- 任何提及"PDF书籍"+"提取/提炼/摘要/总结"的指令

## 相关 Hermes 已有技能

- `ocr-and-documents` — 已整合 marker ⭐20K+ / pymupdf

---

## 方法论：如何找到高星工具/项目

**用户偏好：优先选择 GitHub 高星项目，而非社区小工具。**

当需要为某个任务选择工具时：

1. **先搜索高星项目** — 不要只看 Hermes Skills Hub
2. **标准命令：**
   ```bash
   gh search repos "<关键词>" --sort stars --limit 10
   ```
3. **验证实时数据：**
   ```bash
   gh repo view <owner>/<repo> --json stargazersCount,description
   ```
4. **仓库可能迁移** — 知名项目（marker/docling/surya）常换组织，API 返回 Moved Permanently 时跟踪重定向
5. **参考文件** `references/github-projects.md` 中有已验证的项目清单

## 参考资料

- `references/github-projects.md` — 已验证的高星项目清单（含实时 Star 数、当前地址）

## 陷阱与注意

1. **marker 首次使用需下载模型**（~2.5GB），确保磁盘空间 > 5GB
2. **中文书籍推荐用 marker**，英文纯文本用 pymupdf4llm 更快
3. **Token 节省的前提**：你不需要逐字阅读全书，只需要知识精华
4. **分块大小建议**：每块 1000-2000 token 是最优性价比区间
5. **并行度**：Hermes 的 delegate_task 最多 3 个并行子任务
