# DeepResearch

基于 LangGraph 的多智能体研究系统：给一个研究问题，多路检索并行展开、互相批判、迭代收敛，最后输出一份带引用的研究报告。

> 本项目为跟课项目，我参与研发，负责**工作流编排、任务队列、流式交互**三个模块。

## 我负责的三个模块

### 1. 工作流编排 — `backend/src/agent/graph.py`

主图把研究流程拆成检索、批判、成稿几个阶段，检索阶段用 LangGraph 的 `Send` 扇出 **6 路并行**子任务，结果统一合并后再进入批判节点。

- 扇出实现：`backend/src/agent/sub_agents/research_agent.py:173`、`:320`
- 图定义：`backend/src/agent/graph.py`

### 2. 任务队列 — `backend/src/agent/task_queue.py`

整条链路走 Redis Streams，不靠内存队列：

- 提交任务 `XADD research:tasks`（`task_queue.py:100`，`maxlen=1000`）
- 后台消费 `XREADGROUP` + 执行 LangGraph 图 + `XACK` 确认（`task_queue.py:144`、`:299`）
- 执行过程写事件流 `XADD research:events:{task_id}`，长度上限 `EVENT_STREAM_MAXLEN = 500`（`task_queue.py:31`）

任务结束后事件流不立刻销毁，`expire` **保留 86400 秒**（`task_queue.py:301`），因此用户在 24 小时内的任何时候回来，都能重放这次研究的全过程。

### 3. 流式交互 — `backend/src/agent/app.py`

后端通过 SSE 向前端推事件。关键在断线处理：客户端重连时带上 `Last-Event-ID` 请求头，服务端从该位置继续回放，不丢中间事件、也不重复推送。

- 读取水位：`backend/src/agent/app.py:206`
- 按水位回放：`backend/src/agent/app.py:210`

## 压力测试

20 并发 / 20 次完整研究请求：

| 指标 | 值 |
|---|---|
| 成功率 | 100% |
| 平均耗时 | 12.25 s |
| p95 | 14.44 s |
| 最长 | 15.25 s |

原始记录：`eval/load_test_20261212_223031.json`

## 技术栈

LangGraph · LangChain · FastAPI · Redis Streams · SSE · React + Vite · PostgreSQL

## 快速开始

**环境**：Python 3.11+、Node.js + npm、一个可用的 API Key（[百炼](https://bailian.console.aliyun.com/)）

```bash
# 后端
cd backend
pip install .

# 前端
cd frontend
npm install
```

配好 API Key 后分别启动后端与前端服务；`run.sh` 是一体化的启动与部署脚本（Linux / macOS）。

启动后：

| 地址 | 用途 |
|---|---|
| http://127.0.0.1:2024 | LangGraph 后端根地址（`/runs/stream`、`/threads` 等标准端点） |
| http://127.0.0.1:2024/docs | FastAPI Swagger 文档 |
| LangSmith Studio | 可视化查看节点执行流程与耗时，用于调试 |

## 代码结构

```
backend/src/agent/
├── app.py              # FastAPI 入口 + SSE 流式接口
├── graph.py            # 主工作流定义
├── task_queue.py       # Redis Streams 任务队列与事件流
├── state.py            # 图状态数据结构
├── sub_agents/         # research / writer 子 agent
├── kb/                 # 知识库：抽取、事实存储、生命周期
├── db/                 # 数据库连接与初始化
├── auth/               # 认证与会话
├── search_cache.py     # 检索结果缓存
├── reranker.py         # 检索结果重排
└── prompts.py          # 提示词模板

frontend/src/            # React 前端（活动时间线、消息视图、输入表单）
```
