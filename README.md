# 基于大模型的电商智能客服 Agent 系统

## 一、项目概述

本项目实现了一套面向电商场景的**智能客服 Agent 原型**，具备多轮对话记忆、结构化提示词决策、工具调用与 RAG 知识库问答能力，可处理订单查询、物流追踪、售后政策咨询、商品 FAQ 等高频问题，并通过 Streamlit 提供可视化对话界面。近期已加入轻量可观测、并发压测与 RAG 缓存预热能力，用于高并发场景优化。

**技术栈**：Python、LangChain、通义千问（DashScope）、FAISS、Sentence-Transformers、Streamlit、SQLite  

**适用方向**：电商 AI 应用、NLP 工程、AI 产品岗项目展示与面试作品。

---

## 二、系统架构

采用分层模块化设计，数据自上而下流转：

```
用户提问
  → 交互接入层（Streamlit + 会话 ID）
  → Agent 调度层（五层提示词 + 工具决策）
  → 能力执行层（记忆 / 工具 / RAG）
  → 数据资源层（SQLite 模拟数据 + FAQ 文档 + FAISS 索引）
  → 模型推理层（通义千问生成 + 话术合规过滤）
  → 保存对话记忆 → 返回用户
```

| 层级 | 职责 | 对应模块 |
|------|------|----------|
| 交互接入层 | 消息收发、会话管理 | `main.py` |
| Agent 调度层 | 意图判断、工具选择 | `agent_core.py` |
| 能力执行层 | 多轮记忆、工具、检索 | `memory_manager.py`、`tools/`、`rag_engine.py` |
| 数据资源层 | 订单物流、FAQ、向量库 | `data/`、`rag_knowledge/` |
| 模型推理层 | 大模型生成与合规 | `agent_core.py`（通义千问 + 过滤） |

---

## 三、目录结构

```
E-commerce Intelligent Customer Service/
├── 项目介绍.md                    # 本文档
└── EcommerceCustomerAgent/
    ├── main.py                    # Streamlit 入口
    ├── agent_core.py              # 五层提示词 Agent 与回复合规
    ├── memory_manager.py          # 多轮窗口记忆
    ├── rag_engine.py              # RAG 切片、FAISS 构建与检索
    ├── observability.py           # 指标采集（计数器/计时器/gauge）
    ├── perf_load_test.py          # 并发压测脚本（QPS、P95、错误率）
    ├── config.py                  # 配置与环境变量
    ├── run_setup.py               # 一键初始化数据与向量库
    ├── requirements.txt
    ├── .env.example
    ├── tools/
    │   ├── order_tool.py          # 订单查询
    │   ├── logistics_tool.py      # 物流追踪
    │   └── aftersale_tool.py      # 售后规则（RAG）
    ├── rag_knowledge/
    │   ├── faq_doc.txt            # 售后/商品/FAQ 原文
    │   └── faiss_index/           # 向量索引（运行后生成）
    └── data/
        ├── init_data.py           # SQLite 初始化脚本
        └── ecommerce.db           # 模拟订单物流库（运行后生成）
```

---

## 四、核心功能

### 1. 多轮会话记忆

- 按 `session_id` 隔离不同用户会话。
- 使用自定义 `MemoryManager`（`deque` 窗口）保留最近 N 轮对话（默认 6 轮），避免上下文过长。
- 支持「新建会话」清空当前会话记忆。

### 2. Agent 自主决策（LangChain 1.3+）

使用 `langchain.agents.create_agent` 构建（替代旧版 `AgentExecutor` / `create_react_agent`）。  
Agent 根据用户问题自动选择：

| 场景 | 使用能力 |
|------|----------|
| 订单状态、手机号/订单号 | `OrderQuery` 工具 |
| 快递单号、物流进度 | `LogisticsTrack` 工具 |
| 退换货、退款、运费险 | `AftersaleRules` 工具（RAG） |
| 商品规格、价格、发货、FAQ | `KnowledgeSearch` 工具（RAG） |
| 闲聊 | 直接生成，不编造业务数据 |

### 3. 工具调用（模拟业务数据）

- **订单查询**：输入 11 位手机号或 `ORD` 开头订单号。
- **物流追踪**：输入运单号（如 `SF1234567890`）。
- 数据存储在 SQLite，便于后续替换为真实 API。

### 4. RAG 知识库（父子块检索 + 重排序）

- 数据源：`rag_knowledge/faq_doc.txt`（售后规则、商品说明、FAQ）。
- 流程：语义父块切分（标题级）→ 子块细粒度切分 → 子块向量化入 FAISS → 子块召回 → 重排序（语义分 + 关键词匹配分）→ 回传父块上下文。
- 支持结果缓存（TTL + 最大容量）与热门查询预热，降低高并发下重复检索开销。
- 首次运行自动构建索引，亦可执行 `python run_setup.py` 强制重建。

### 5. 提示词治理（五层结构）

- 在 `agent_core.py` 中采用五层提示词：系统角色层、背景上下文层、核心任务层、边界规则层、输出格式层。
- 核心任务层采用强指令步骤（识别意图 → 判断信息充分性 → 工具调用 → 结果整合 → 人工转接判断）。
- 输出格式固定为四段：`【处理结论】`、`【关键依据】`、`【下一步建议】`、`【是否转人工】`，并内置 few-shot 示例以提升一致性。

### 6. 回复合规与人工分流

- 过滤夸大承诺、私下转账等敏感表述。
- 识别「转人工」「投诉」等关键词，标记人工接入。
- 回复过长自动截断并提示继续提问。

### 7. 监控压测与并发优化（H + D）

- 新增 `observability.py`：统一采集请求数、错误数、Agent耗时、RAG耗时、缓存命中/未命中等指标。
- 在 `main.py` 侧边栏展示实时指标快照，便于开发阶段快速观察瓶颈。
- 新增 `perf_load_test.py`：支持并发压测，输出 `QPS`、`P50/P95/P99`、错误率。
- RAG 增强缓存与预热：
  - 缓存键：`query + top_k`
  - 策略：TTL 过期 + LRU 风格淘汰
  - 启动预热：自动执行热门问题检索，降低冷启动延迟

---

## 五、环境与运行

### 1. 依赖安装

您已配置 `faiss-cpu` 等环境后，可在项目目录安装其余依赖：

```bash
cd EcommerceCustomerAgent
pip install -r requirements.txt
```

### 2. 配置 API Key

复制环境变量示例并填入通义千问 Key：

```bash
copy .env.example .env
```

在 `.env` 中设置：

```
DASHSCOPE_API_KEY=你的密钥
LLM_MODEL=qwen-turbo
RAG_CACHE_TTL_SECONDS=600
RAG_CACHE_MAX_SIZE=256
RAG_PREWARM_ENABLED=true
RAG_PREWARM_QUERIES=七天无理由退货怎么退,退款多久到账,蓝牙耳机续航多久
```

也可在 PyCharm 运行配置中直接添加环境变量 `DASHSCOPE_API_KEY`。

### 3. 初始化数据（可选）

`main.py` 首次启动会自动初始化数据库与向量索引。也可手动执行：

```bash
python run_setup.py
```

### 4. 启动对话界面

在 PyCharm 中将工作目录设为 `EcommerceCustomerAgent`，运行：

```bash
streamlit run main.py
```

浏览器访问终端提示的本地地址（通常为 `http://localhost:8501`）。

### 5. 并发压测（新增）

```bash
python perf_load_test.py --total 50 --concurrency 10 --prompt "七天无理由退货怎么退"
```

输出包含：

- 总请求数、并发数、成功/失败数
- `QPS`
- 延迟统计（`avg / p50 / p95 / p99 / max`）
- 当前指标快照（缓存命中、Agent耗时等）

---

## 六、试用示例

| 用户输入 | 预期行为 |
|----------|----------|
| 帮我查一下手机号 13800138000 的订单 | 调用订单工具，返回多条订单 |
| 单号 SF1234567890 物流到哪了 | 调用物流工具，展示节点与 ETA |
| 七天无理由退货怎么操作 | RAG 检索售后政策并口语化回答 |
| 蓝牙耳机续航多久 | 知识库检索商品参数 |
| 转人工 | 标记人工客服转接 |

**模拟数据速查**：

- 手机：`13800138000`、`13900139000`、`13700137000`
- 订单：`ORD20240501001`、`ORD20240503004`
- 物流：`SF1234567890`、`YT9876543210`

---
