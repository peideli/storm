# STORM 二次开发项目

## 项目概述

基于 [stanford-oval/storm](https://github.com/stanford-oval/storm) 进行二次开发。

STORM 是斯坦福开发的 LLM 驱动知识整理系统，能够自动研究主题并生成带引用的维基百科风格长文章。核心流程：
1. **Pre-writing**: 通过多视角问答收集信息，生成大纲
2. **Writing**: 基于大纲和引用生成完整文章

## 开发目标

### 目标 1: 本地 ASR 文件混合检索模块

**需求**: 从本地文件夹检索通话 ASR 转写文件作为知识来源

**检索策略**:
1. 语义向量检索（Embedding 相似度）
2. 关键词检索（BM25），查询词需先用 LLM 自动扩展泛化
3. 两路结果用 RRF 算法融合去重

**实现位置**: `knowledge_storm/rm.py`，新增 `ASRHybridRM` 类

**接口要求**: 继承 `dspy.Retrieve`，实现 `forward(query) -> dspy.Prediction`

**参考**: 项目中已有的 `VectorRM` 类实现

### 目标 2: Kimi K2.5 模型支持

**需求**: 集成 Moonshot AI 的 Kimi K2.5 作为 LLM 后端

**API 信息**:
- Base URL: `https://api.moonshot.cn/v1`
- 格式: OpenAI 兼容
- 模型: `kimi-k2.5-latest` / `moonshot-v1-128k`
- 上下文: 256K tokens

**实现位置**: `knowledge_storm/lm.py`，新增 `KimiModel` 类

**参考**: 项目中已有的 `OpenAIModel` 实现

---

## 技术栈

- Python 3.11
- DSPy (LLM 编排框架)
- sentence-transformers (Embedding)
- rank_bm25 (关键词检索)
- jieba (中文分词)

## 项目结构

```
storm/
├── knowledge_storm/              # 核心引擎
│   ├── storm_wiki/
│   │   ├── engine.py            # ⭐ STORMWikiRunner 主类
│   │   └── modules/
│   ├── collaborative_storm/
│   ├── lm.py                    # ⭐ 语言模型接口 (添加 Kimi)
│   ├── rm.py                    # ⭐ 检索模块接口 (添加 ASR RM)
│   └── interface.py
├── examples/
│   └── storm_examples/
│       ├── run_storm_wiki_gpt.py
│       └── run_storm_wiki_gpt_with_VectorRM.py  # 参考实现
├── frontend/
├── lixin/                        #通话的ASR文件，每通通话一个文件
└── tests/

```

## 编码规范

- 遵循 PEP 8
- 必须使用 type hints
- 类名 PascalCase，函数 snake_case
- 所有 public 方法需要 docstring

## 关键约束

### ASR 检索模块
- 返回必须是 `dspy.Prediction(passages=List[str], urls=List[str])`
- 中文场景用 `BAAI/bge-base-zh-v1.5` 做 embedding
- 中文分词用 jieba
- 支持 `vector_weight` 参数调节两路检索权重
- 需支持索引持久化（避免重复构建）

### Kimi 模型
- 使用 OpenAI SDK 调用（兼容格式）
- 需处理 rate limit，添加重试逻辑
- API Key 从环境变量 `MOONSHOT_API_KEY` 读取


## 环境变量

```bash
MOONSHOT_API_KEY=sk-xxx  # Kimi API
```

## 参考资源

- [STORM README](https://github.com/stanford-oval/storm)
- [DSPy 文档](https://dspy-docs.vercel.app/)
- [Moonshot API 文档](https://platform.moonshot.cn/docs)
- [RRF 算法说明](https://plg.uwaterloo.ca/~gvcormac/cormacksigir09-rrf.pdf)