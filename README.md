# HelpMesh

一个可运行的 AI 智能客服 Agent：能查订单与物流、检索政策知识库并给出来源、走退款/工单子流程，也带数据飞轮和主题分类器。默认业务场景是电商客服，核心链路与具体行业解耦，换知识库和工具即可复用。

## 能力

- 流式对话与结构化信息提取
- Function Calling 工具：订单、商品、物流、退款、工单
- RAG：切块、嵌入、MySQL + Milvus 双写、混合检索、RRF、重排、引用与拒答
- LangGraph 工作流：意图分流、指代消解、ReAct Agent、退款/工单 interrupt/resume
- 上下文管理：滑窗、滚动摘要、前缀缓存
- 工具系统：内置工具 + MCP 动态发现 + 统一执行引擎 + 审计
- 可观测：Langfuse trace、按意图成本账、置信度校准
- 数据飞轮：低置信度问题落池、标准化查重、人工审核、写回知识库
- 主题分类器：语料构建、微调、阈值扫描、ONNX 推理服务

## 技术栈

FastAPI + LangGraph / LangChain + SQLAlchemy / MySQL + Milvus。

聊天、嵌入、重排三组上游各自直连，没有网关层。模型名和地址在 `.env` 里配置（`CHAT_*` / `EMBED_*` / `RERANK_*`），换供应商或模型不用改代码。

## 快速开始

```bash
cp .env.example .env      # 填 CHAT_* / EMBED_* / RERANK_* 三组
docker compose up -d      # MySQL、Milvus、MinIO、etcd
make seed                 # 灌 FAQ 与会话种子数据
make kb-build             # 切块入库
make kb-vectorize         # 向量化写入 Milvus
make dev                  # MCP :8101/:8102 + 应用 :8000
```

浏览器打开 <http://localhost:8000>。

更完整的部署步骤与排错见 [DEPLOY.md](DEPLOY.md)。

## 目录

| 位置 | 内容 |
| - | - |
| `app/api/` | HTTP 入口：聊天、Agent、知识库、审核、观测、主题分布、分类器看板 |
| `app/graph/` | LangGraph 图：状态、节点、分流规则、组装 |
| `app/core/` | 上游客户端、检索、重排、意图、指代、摘要、置信度、飞轮、可观测 |
| `app/kb/` | 切块、嵌入、MySQL 与 Milvus 双写、去重、对话挖知识 |
| `app/tools/` | 内置 `@tool`、MCP 客户端、注册表、统一执行引擎 |
| `app/db/` | 表模型与仓储 |
| `app/static/` | 前端页面 |
| `mcp_servers/` | 物流与售后两台业务 MCP Server，独立进程 |
| `sql/` | 建表与种子 SQL，容器首启按文件名顺序执行 |
| `scripts/` | 建库、评估、微调、成本统计等离线任务 |
| `tests/` | 单元测试与评测数据 |
| `data/kb/` | 知识库源文档 |

## 常用命令

```bash
make test          # 单元测试，不调用真实模型
make eval          # 结构化提取评估
make eval-agent    # Agent 工具调用评估
make eval-rag      # 混合检索 + 重排 + 生成评估
make help          # 查看全部命令及前置条件
```

需要真实模型与完整服务的评估命令，先按 `DEPLOY.md` 把 MySQL、Milvus、MCP Server 和应用拉起来。

## 端口

| 端口 | 用途 |
| - | - |
| 8000 | 应用 |
| 8101 / 8102 | 业务 MCP Server：物流 / 售后 |
| 8110 | 主题分类器推理服务（`make classifier-up` 之后） |
| 3000 | Langfuse（`make langfuse-up` 之后） |
| 19530 | Milvus |

## 页面

`/` 聊天、`/kb` 知识库录入、`/review` 飞轮待审、`/observability` 观测与成本、`/topics` 主题分布、`/acceptance` 分类器看板、`/admin` 后台首页。

## 说明

- `.env` 含密钥，已在 `.gitignore` 中排除；仓库里只保留 `.env.example`。
- 演示用的订单、商品、物流均为 mock 数据，不含真实客户信息。
- `data/kb/` 是知识库源文档；SQLite checkpoint、PID、日志、模型产物等运行文件已在 `.gitignore` 中排除。`data/` 下少量评估报告按仓库现状保留，可按需删除或加入忽略。