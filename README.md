# Hermes Agent Skills — by @bradzou

书籍知识榨取与提炼技能集合。

## 安装方式

```bash
# 添加 tap 源
hermes skills tap add bradzou/hermes-skills

# 安装技能
hermes skills install book-knowledge-extractor
```

## 技能列表

| 技能 | 说明 |
|------|------|
| **book-knowledge-extractor** | 基于高星GitHub项目的书籍知识榨取与提炼流水线。PDF→Markdown→智能分块→Map-Reduce摘要→知识库，降低73-90% Token消耗。 |

## 依赖的高星项目

- marker ⭐37K+ — PDF→Markdown 高精度转换
- docling ⭐63K+ — IBM文档AI理解
- LlamaIndex ⭐50K+ — 文档RAG框架
- surya ⭐21K+ — 多语种OCR
- LangChain ⭐100K+ — 文本分块
