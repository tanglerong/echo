# EchoMind

EchoMind 是面向客服场景的多 Agent 应用，提供**通用咨询、技术支持、账单处理、升级转人工**等处理路径。它把三路意图识别、Agent 主辅路由、知识库 RAG、外部工具、分层记忆、异步评测和在线监控串在同一条对话链路中，适合学习 Agent 工程、验证业务流程、以及扩展到自己的客服场景。

仓储同时包含 **Python 后端**、**Java 后端**和 **Web 前端**三套实现，以及配套的详细文档与简历说明。Python 与 Java 用于横向对照同一套 Agent 思路的不同工程实现，前端可切换连接任意一个后端。

> 三套实现共享同一套业务语义（意图体系、角色契约、评测口径），但各自独立运行，不要求同时启动。

## 仓库结构

```text
.
├── EchoMind/               Python 后端（FastAPI + 标准 MCP 服务端），含 wiki 详细文档
├── EchoMindJava/           Java 后端（Spring Boot 3.5 + LangChain4j）
├── EchoMindFrontend/       Web 前端（Vue + Vite，可切换 Python / Java 后端）
├── 详细文档+简历说明/       项目文档与简历素材的副本
└── 文档说明.txt            阅读指引
```

| 子项目 | 技术栈 | 入口 |
|---|---|---|
| [EchoMind](EchoMind/README.md) | Python 3.12 · FastAPI · Redis · ChromaDB | Swagger `http://localhost:8000/docs` |
| [EchoMindJava](EchoMindJava/README.md) | Java 21 · Spring Boot 3.5 · LangChain4j | Swagger `http://localhost:8080/docs` |
| [EchoMindFrontend](EchoMindFrontend/README.md) | Vue 3 · Vite · Nginx | `http://localhost:5173` / `http://localhost` |

## 能力概览

| 能力 | 说明 |
|---|---|
| 三路意图识别 | LLM 0.7 + 向量相似度 0.2 + Pattern 规则 0.1 融合，输出领域、实体、紧急度和来源分数 |
| 主辅 Agent 路由 | General / Technical / Billing / Escalation 之间选择路径，必要时并行执行主辅 Agent 再合成回复 |
| RAG 工具调用 | Agent 按需调用共享知识库工具，工具层完成查询改写、召回与重排 |
| 分层记忆 | Redis 保存近期消息与摘要；ChromaDB（或本地向量库）保存情景记忆与用户画像 |
| 标准 MCP | 既作为 MCP 客户端接入外部服务，也把本地知识库暴露给其他 MCP 客户端 |
| 动态 Skills | 从 Markdown 加载业务规范，按 Agent 与关键词匹配后注入提示词，支持运行时热加载 |
| 故障处理与追踪 | 工具超时/缓存/熔断、专业 Agent 失败回退、请求 ID 轨迹查询 |
| 评测与监控 | 异步意图与对话质量评测、Few-shot 校准、回归基线；Prometheus 指标与路由降权恢复 |

### 一条消息的处理链路

```text
POST /chat
  → 鉴权、会话锁、重复请求回执检查
  → 读取近期消息、摘要、情景记忆与用户画像
  → 三路意图识别（LLM + Embedding + Pattern）
  → 路由决策：澄清 / 单 Agent / 主辅并行
  → Agent 执行期间按需调用：共享 RAG 工具 / 角色工具 / 外部 MCP 工具
  → 回答校验 → 事务写入消息与回执 → 返回 ChatResponse
  → 后台记忆压缩与画像更新
```

## 快速开始

三个子项目均支持 Docker Compose 一键启动，**先复制各自的 `.env.example` 为 `.env` 并填写模型 Key**，再在对应目录执行：

```bash
# Python 后端（含 Redis / ChromaDB / Prometheus / Nginx）
cd EchoMind && cp .env.example .env && docker compose up -d --build

# Java 后端
cd EchoMindJava && cp .env.example .env && docker compose up -d --build

# 前端（默认代理到宿主机上的 Python 8000 / Java 8080）
cd EchoMindFrontend && docker compose up -d --build
```

模型服务需支持 **Anthropic Messages 协议及工具调用**（示例为 DeepSeek 的 Anthropic 兼容入口）。详细配置、参数与排障见各子项目的 README：

- [Python 后端说明](EchoMind/README.md) — 配置项、知识库、MCP、评测与监控、部署
- [Java 后端说明](EchoMindJava/README.md) — 请求流程、框架职责、角色契约与工具、测试
- [前端说明](EchoMindFrontend/README.md) — 功能、后端地址与 Docker 部署

## 文档

详细文档集中在 Python 项目的 `wiki` 目录，`详细文档+简历说明/` 为其副本：

| 文档 | 内容 |
|---|---|
| [源码教程 01—12](EchoMind/wiki/教程/README.md) | 从启动、请求链路到工具、知识库、记忆、监控与评测，附动手实验 |
| [完整使用指南](EchoMind/wiki/完整使用指南.md) | 功能操作与使用细节 |
| [业务流程说明](EchoMind/wiki/业务流程说明.md) | 一次请求从接收到响应的处理过程 |
| [技术亮点](EchoMind/wiki/技术亮点.md) | 设计选择、实现方式与适用边界 |
| [重点代码](EchoMind/wiki/重点代码.md) | 核心模块的代码阅读说明 |
| [架构图](EchoMind/wiki/架构图.md) | 整体架构与关键流程图示 |
| [场景扩展指南](EchoMind/wiki/EchoMind%20场景扩展指南.md) | 将项目扩展到其他业务场景 |

## 环境变量与安全

各子项目的凭据（模型 Key、访问 Token 等）统一放在各自的 `.env` 中，**不随仓库提交**。仓库只保留空值的 `.env.example` 模板。对外部署时请设置 `ECHOMIND_ENV=production` 并配置独立的访问 Token。

## 说明

- 账单工具目前提供字段核验与金额差值计算，升级转人工提供交接摘要；实际订单查询、退款执行和工单创建需接入对应业务系统。
- 当前推荐单应用进程部署：评测任务、路由状态与工具缓存均在进程内，不支持多 worker 共享。
