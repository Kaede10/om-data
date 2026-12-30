# RAGFlow 项目洞察报告

> 本文档是对外部项目 [infiniflow/ragflow](https://github.com/infiniflow/ragflow) 的研究洞察，非 om-datacenter 自身架构组成部分。撰写于 2026-12-29，基于仓库 main HEAD + 官方 docs + AGENTS.md + docker-compose/Dockerfile/conf + release_notes.md。最新稳定版 **v1.1.0（2026-12-07）**，GA 版 v1.0.0（2026-11-06）。96.4k stars / Apache-2.0 / InfiniFlow 出品。

## 0. 一句话定位

RAGFlow 是 **agent-native 的 RAG 引擎**——把"丑文档高保真解析 → 切块 → 多路召回 → 重排 → 带引文生成"整条链路做成可自部署的完整产品，定位是"给 LLM 当上下文基础设施"。

---

## 1. 技术架构

### 1.1 核心变革：v1.0 (2026-11) 全面 Python → Go 重写

这是理解当前 RAGFlow 的**第一前提**。v1.0.0-rc1 起整个 Python 后端（`api/` `rag/` `deepdoc/` `agent/`）**被删除**，后端只剩 Go。AGENTS.md 明确："Do not reintroduce a Python server, compatibility layer, fallback, or dual-backend path."

| 维度 | v0.x（旧） | v1.0+（现） |
|---|---|---|
| 后端语言 | Python | **Go 1.27**（单进程入口 `cmd/ragflow_server.go`）|
| 部署形态 | 多 Python worker + 重依赖 | 单 Go 二进制（Admin+API+Ingestor+Syncer+Chatter 同进程）|
| 消息队列 | Redis | **NATS JetStream** |
| 缓存/检查点 | Redis | **Kvrocks**（Redis 协议兼容的 SSD KV）|
| 资源占用 | 重 | "substantial reduction"（官方原话）|
| DeepDoc | Python + ONNX | **Go + ONNX（CGO 链 native 静态库）**，CPU only（OSS）|

### 1.2 技术栈全景

```
┌─ Frontend (web/) ─────────── React + TypeScript + Vite
├─ Backend (cmd/ + internal/) ─ Go 1.27 单进程，CGO 链 pdfium/pdf_oxide/office_oxide/onnxruntime
├─ Doc Engine (向量+BM25) ──── ES(默认) / Infinity(自研) / OpenSearch / OceanBase / opengauss / vastbase / seekdb / gaussdb
├─ Metadata DB ─────────────── MySQL(默认) / PostgreSQL / gaussdb / oceanbase / vastbase (GORM)
├─ Object Storage ──────────── MinIO / AWS S3 / Azure Blob / GCS
├─ Queue ───────────────────── NATS JetStream
├─ Cache/Checkpoint ────────── Kvrocks
└─ Observability ───────────── ClickHouse + OpenTelemetry
```

### 1.3 内部模块布局（`internal/`，35 个子目录）

| 模块 | 职责 |
|---|---|
| `deepdoc/` | ONNX 版面分析 + OCR + 表格识别（DeepDoc）|
| `parser/` | markdown/html/pdf/docx/xlsx/text 解析器 + chunk 算子 + splitter + tableutil |
| `ingestion/` | **DSL 驱动的 pipeline**（canvas adapter + components: file/parser/chunker/tokenizer/extractor）+ `knowledge_compile/`（Wiki/Graph/Tree/PageIndex/MindMap/Timeline/Skills）|
| `rag/` | 检索逻辑 + prompts + 资源 |
| `agent/` | agent 运行时、canvas、组件、workflow |
| `agentic_rag/` | Agentic RAG 模板（见下文 smart-reasoning）|
| `harness/` | **Pregel-style 图执行引擎 + Agent Development Kit**（ReAct/中间件/检查点/human-in-the-loop/streaming/event sourcing）— ⚠️ **尚未接入 OSS server entrypoint**，目前仅库形态 |
| `mcp/` | 内置 MCP server（`/api/v1/mcp`）|
| `syncer/` | 文件同步连接器（WebDAV / Azure DevOps / sitemap / BigQuery 增量）|
| `engine/` | 搜索/索引后端（ES / Infinity）|
| `migration/` | schema 迁移（`ragflow_server --migrate`）|
| EE stubs | `*_ee.go` build tag → 企业版在下游仓补齐 |

### 1.4 Agentic RAG 设计（核心差异化）

`conf/agentic_rag.yaml` 定义 `smart-reasoning` 模板，工具集：

- `grep_chunks`（POSIX 正则，类 `grep -E -i`）
- `search_bm25_chunks` / `search_semantic_chunks`（双路召回）
- `list_chunks`（**深读**，anchor + 邻居 N，长文 chained 调用）
- `navigate_tree` / `navigate_structure`（编译产物导航）
- `search_metadata`（元数据过滤器）
- `run_javascript`（ES5.1 沙箱，做算术/JSON 后处理，无网络）
- `web_search`（可选，1-3 关键词）

设计哲学：**Evidence-First**——"corpus is the authority even when you know a conflicting fact"，每条事实必须带 `[ID:n]` 引用 handle，pipeline 自动渲染成编号引文。思考深度档位原为 Low/Med/High/Ultra，v1.0.0-rc2 起统一为 Agentic mode。

---

## 2. 核心优势

| # | 优势 | 说明 |
|---|---|---|
| 1 | **DeepDoc 深度文档理解** | ONNX 版面分析 + OCR + 表格识别，能把扫描件/复杂 PDF/表格切得有意义，不是按字数硬切。这是对标其它 RAG 工具的最大卖点（"Quality in, quality out"）|
| 2 | **模板化 chunking** | 按文档类型选模板，可解释、可人工干预（可视化 chunk 后人工调整）|
| 3 | **Agentic RAG 多步检索** | 模型自己分拆问题→检索→验证证据→补检索，带 Low/Med/High/Ultra 思考深度档；高档能处理"跨多篇文档对比"类复杂问题 |
| 4 | **Knowledge Compilation** | 把文档/库编译成 Wiki/知识图谱/树/PageIndex/思维导图/时间线/Skills 七种结构化制品，支持结构化导航（`navigate_tree`）|
| 5 | **grounded citations / 低幻觉** | 切块可视化 + 引文可追溯，每条事实带 `[ID:n]` handle，pipeline 强制渲染成编号 marker |
| 6 | **后端可插拔** | 7+ 种 doc engine、5 种 metadata DB、4 种对象存储 → 能贴企业既有栈（GaussDB/opengauss/vastbase/OceanBase 对国内信创场景友好）|
| 7 | **Go-only 性能** | v1.0 重写后单进程、资源占用大幅下降；v1.1.0 又加 standalone 单进程模式进一步降 |
| 8 | **Agent + MCP + SDK 全套** | 可视化 canvas 拼 agent、内置 MCP server（接 Claude Desktop 等）、Python SDK 仍维护（client only）|
| 9 | **数据源连接器丰富** | WebDAV / Azure DevOps / sitemap / BigQuery 增量同步 / 邮件（IMAP）/ S3 等 |
| 10 | **模型生态广** | 50+ LLM provider，支持 PaddleOCR-VL / MinerU 4 / MonkeyOCRv2 / Unlimited-OCR-2 自部署 OCR |
| 11 | **开源 + 可自部署** | Apache-2.0，数据完全自有；也有 cloud.ragflow.io 托管版 |
| 12 | **i18n 完善** | 11 种语言 README，UI 多语种含土耳其语/阿拉伯语 |

---

## 3. 使用和部署

### 3.1 三种部署形态

| 形态 | 适用 | 资源 |
|---|---|---|
| **Docker Compose**（推荐入门/生产） | 快速评估、集成测试、生产 | 4 CPU / 16GB RAM / 50GB disk 起 |
| **standalone 单进程模式**（v1.1.0 新增） | 资源受限场景 | 比完整 Compose 更省 |
| **源码启动** | 开发调试 | Go 1.27.4 + Clang 20 + LLD 20 + CMake ≥4.0 + PCRE2 dev |
| **cloud.ragflow.io** | 不想自部署 | 订阅制，REST API 受 plan 限制 |

### 3.2 Docker 一键起（v1.1.0）

```bash
git clone https://github.com/infiniflow/ragflow.git
cd ragflow/docker
git checkout v1.1.0
# 用 ES 必须先设这个
sudo sysctl -w vm.max_map_count=262144
docker compose -f docker-compose.yml up -d
# 健康检查
curl -f http://localhost/api/v1/system/healthz   # 200 = ready
# 浏览器开 http://<server-ip> 登录
```

端口：nginx 80/443，API 9380，Admin 9381。entrypoint 会自动跑 DB migration + 初始化超级用户。

### 3.3 源码构建（CGO 重型）

```bash
git clone https://github.com/infiniflow/ragflow.git && cd ragflow
uv run tools/scripts/download_dev_deps.py   # 拉 native 静态库 + DeepDoc 模型
./build.sh --all
docker compose --env-file docker/.env -f docker/docker-compose-base.yml up -d --wait es01 mysql minio nats kvrocks
./bin/ragflow_server
# 前端（可选）
cd web && npm install && npm run dev
```

`download_dev_deps.py` 拉 pdfium / pdf_oxide / office_oxide / onnxruntime 到 `~/ragflow-native-libs`，cl100k BPE 表 / DeepDoc `.ort` 权重 / embedding tokenizer 到 `deps/`。

### 3.4 配置入口

- `docker/.env` — 选择 `DOC_ENGINE` / `DB_TYPE` / `DEVICE` / 端口 / 默认密码
- `conf/service_conf.yaml` — 服务级配置（DB 连接、MinIO、ES/Infinity、模型 provider 等）
- `docker/service_conf.yaml.template` — Compose 用模板，entrypoint.sh 用 bash 渲染 env 占位符
- 模型 provider 在 UI 里加（embedding/chat/rerank），见 `llm_factories.json` 预置列表

### 3.5 测试分层（`build.sh`）

| 层 | build tag | 默认跑 | 依赖 |
|---|---|---|---|
| Unit | 无 | Yes | 内存 SQLite/miniredis/httptest |
| Integration | `integration` | No | 真实单一服务（MySQL/MinIO/ES/LLM）|
| E2E | `e2e` | No | 全链路 ingest→index→retrieve |
| Manual | `manual` | No | 极慢（deepdoc parity/snapshot），**CI 永不跑** |

---

## 4. 缺点与风险

### 4.1 架构/工程层

1. **v1.0 重写是破坏性升级**
   - v0.27.2 → v1.0 数据迁移**不可逆**，无回滚路径
   - v0.27.2 之前的版本要先升到 v0.27.2 再升 v1.0
   - 旧 Python API 别名全部移除（`http_api_reference#removed-api-aliases`）
   - 任何基于 v0.x Python 后端做的二次开发/插件**全部作废**
   - 升级前**必须全量备份**

2. **CGO + native 静态库构建链复杂**
   - 源码构建需 Clang 20 + LLD 20 + CMake ≥4.0 + PCRE2 dev，不是 `go build` 就能跑
   - 跨编译困难，强绑 linux/amd64
   - Docker 镜像内打包了 native libs（pdfium 等），镜像不小

3. **架构仍多组件**
   - 即便 Go 重写后，仍需 doc engine + metadata DB + MinIO + Kvrocks + NATS（+ 可选 ClickHouse）
   - "单进程模式"只是把 Go 服务合并，外部依赖没消
   - Docker 镜像里 Go server + nginx 共存，"single binary" 实际不纯粹

### 4.2 功能/性能层

4. **DeepDoc 在 OSS 仅 CPU**
   - v1.0.0-rc1 known issue，OSS 1.0 仍 true
   - 大批量解析慢，GPU 加速只在企业版/云服务
   - 这是自部署最大性能瓶颈

5. **harness（Pregel 图 agent 框架）尚未接入 OSS server**
   - `internal/harness/` 功能完整（ReAct/中间件/checkpoint/human-in-the-loop/streaming/event sourcing）
   - 但 AGENTS.md 明示 "not yet wired into the OSS server entrypoint"
   - 官方宣传的"stateful multi-agent"在 OSS 当前版本拿不到开箱即用

6. **资源占用仍不轻**
   - 最低 4CPU/16GB/50GB，ES 默认 `mem_limit=8GB`
   - 生产 + 多文档 + 多模型，实际要 32GB+ 起
   - 比"轻量 RAG"类工具（如 LangChain + Chroma）重得多

7. **Agentic RAG 高档位 token 成本高**
   - High/Ultra 多轮检索+推理，复杂问题 token 烧得快
   - 没看到内置成本控制/预算上限机制

### 4.3 生态/部署层

8. **平台支持窄**
   - 官方只目标 Linux AMD64
   - macOS 不支持部署（macOS compose 文件存在但标注不支持）
   - arm64 Docker 镜像 v1.0.0-rc2 才加，成熟度待验证

9. **默认密码硬编码**
   - `.env` 里 `ELASTIC_PASSWORD=infini_rag_flow` / `MYSQL_PASSWORD=infini_rag_flow` / `MINIO_PASSWORD=infini_rag_flow` / `OPENSEARCH_PASSWORD=infini_rag_flow_OS_01`
   - 仓里有显式 SECURITY WARNING，但仍有用户会漏改

10. **EE/OSS 功能刻意分割**
    - `*_ee.go` build tag 模式意味着部分高级能力（合规/权限等）在 OSS 故意缺
    - OSS 用户看到的某些 UI 入口可能点了无效

11. **Team/Me 权限模型仍不成熟**
    - v1.0.0-rc1 完全不支持，rc2 才加回
    - 团队协作场景在 OSS 当前版本仍在完善

12. **Infinity 是厂商绑定**
    - 默认 ES，但官方力推 Infinity（"AI-native database optimized for RAG"）
    - 选 Infinity 等于押注 InfiniFlow 自研生态
    - doc engine 之间功能对齐度不一致（FAQ 原话："Support levels and available features may vary"）

### 4.4 文档/社区层

13. **文档落后于代码**
    - v1.0 是完全重写，部分文档可能仍描述 v0.x Python 行为
    - AGENTS.md 自己强调"Prefer the code and the current AGENTS.md over any older convention or remembered project shape"——暗示旧文档不可全信

14. **中文社区优先**
    - issues/discussions 中文密度高
    - 英文社区比 LangChain/LlamaIndex 小，遇到偏门问题英文资料少

15. **云版与自部署功能不对等**
    - cloud 的 REST API 访问受 subscription plan 限制
    - 想要完整 API 能力必须自部署（自部署 = 自己扛所有 ops）

---

## 5. 一句话总结

**RAGFlow = 想认真做"文档高保真 RAG + 带引文 Agent"的工程团队的选择**，DeepDoc + Agentic RAG + Knowledge Compilation 是真护城河；代价是 v1.0 重写后的成熟度阵痛、CGO 重型构建、DeepDoc CPU-only 性能瓶颈、以及 OSS vs EE 功能刻意的割裂。

**适合**：有运维能力、文档量大且格式复杂、对引文可追溯有强需求的中大型团队。
**不适合**：想 5 分钟搭个轻量 RAG demo、或需要 arm64/macOS 部署、或需要 v0.x Python 后端定制迁移的场景。
