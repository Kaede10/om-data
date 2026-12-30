# RAGFlow 本地部署与使用指南

> 本文档记录在本机（om-datacenter 开发机）上部署 RAGFlow v1.1.0 + Ollama embedding 的完整过程，含配置决策、踩坑、API 用法、检索测试结果。可作为重建或同类部署的参考。
>
> 通用项目洞察见 [`docs/ragflow-insight.md`](ragflow-insight.md)。
>
> 部署日期：2026-12-29 | RAGFlow v1.1.0 | 部署人：Kaede10

---

## 1. 部署环境与前置清理

### 1.1 机器现状（部署前）

| 资源 | 值 | 是否满足 |
|---|---|---|
| CPU | 4 核 | ✅ 达最低线 |
| 内存 | 15Gi total / 10Gi available | ⚠️ 官方推荐 16GB，勉强够 |
| 磁盘 | 99G total / 19G free（80% 已用）| ⚠️ 紧张，需清理 |
| Docker | 24.0.5 + docker-compose v2.39.4（standalone）| ✅ 支持 `include:` 语法 |
| sudo | passwordless | ✅ |
| `vm.max_map_count` | 65530（需调 262144）| ⚠️ ES 必需 |
| 端口占用 | 5432（postgres）/ 6379（已存 redis 容器）| 需避开 |

### 1.2 清理无容器依赖的镜像

释放 ~5.3GB（80% → 75%）：

```bash
docker rmi \
  fedora:latest \
  python:3.11 \
  grafana/grafana:latest \
  docker.elastic.co/elasticsearch/elasticsearch:9.4.0 \
  opensearchproject/data-prepper:2.15.0 \
  openeuler/openeuler:22.03-lts
```

> ⚠️ `docker.elastic.co/elasticsearch/elasticsearch:9.4.0` 是 ES 9.x，**RAGFlow 不兼容**（只支持 8.x，默认 8.19.4）。即便有本地缓存也不能复用。

### 1.3 调内核参数（ES 必需，持久化）

```bash
sudo sysctl -w vm.max_map_count=262144
echo "vm.max_map_count=262144" | sudo tee -a /etc/sysctl.conf
```

### 1.4 关键坑：端口冲突

RAGFlow 的 Kvrocks 默认绑宿主 `6379`，与本机已存 `redis-123456` 容器冲突。改 `.env`：

```bash
# /tmp/opencode/ragflow/docker/.env
KVROCKS_PORT=6380   # 原 6379，改 6380 避冲突（容器内网仍 kvrocks:6379，RAGFlow 访问不受影响）
MEM_LIMIT=4294967296  # 原 8GB，降 4GB 适配 10Gi 可用内存
```

> Kvrocks 的宿主端口仅用于 host-run binary 调试；RAGFlow 容器内走 docker 网络名 `kvrocks:6379`，与宿主映射无关。

---

## 2. 拉起 RAGFlow 主体

### 2.1 拉代码 + 起 Compose

```bash
git clone --depth=1 https://github.com/infiniflow/ragflow.git /tmp/opencode/ragflow
cd /tmp/opencode/ragflow/docker
docker-compose --env-file .env -f docker-compose.yml up -d
```

首次拉镜像 ~5GB（RAGFlow v1.1.0 / ES 8.19.4 / MySQL 8.0.40 / MinIO / Kvrocks 2.16.0 / NATS 2.14.2），约 3-5 分钟。

### 2.2 健康检查

```bash
# RAGFlow 无 compose healthcheck，靠 HTTP 探活
curl -f http://localhost/api/v1/system/healthz
# 返 {"db":"ok","redis":"ok","doc_engine":"ok","storage":"ok","message_queue":"ok","status":"ok"} = ready
```

### 2.3 起来的 6 个容器

| 容器 | 镜像 | 端口 | 用途 |
|---|---|---|---|
| `docker-ragflow-cpu-1` | `infiniflow/ragflow:v1.1.0` | 80, 443, 9380, 9381 | 主服务（Go 单进程：Admin+API+Ingestor+Syncer+Chatter）|
| `docker-es01-1` | `elasticsearch:8.19.4` | 1200 | 文档引擎（向量+BM25）|
| `docker-mysql-1` | `mysql:8.0.40` | 3306 | 业务元数据 |
| `docker-minio-1` | `pgsty/silo` | 9000, 9001 | 对象存储（文档原文件）|
| `docker-kvrocks-1` | `apache/kvrocks:2.16.0` | 6380（改）| 缓存 + checkpoint |
| `docker-nats-1` | `nats:2.14.2` | 4222, 8222 | 消息队列 |

资源占用：ES ~2.5GB / 4GB，RAGFlow ~246MB，MySQL ~481MB，其它 <70MB 各。总 ~3.3GB。

### 2.4 访问地址

| 入口 | URL | 凭据 |
|---|---|---|
| Web UI | http://localhost | 首次注册 |
| API | http://localhost:9380 | `Authorization: Bearer <API_KEY>` |
| Admin | http://localhost:9381 | 同 UI 登录 |
| ES | http://localhost:1200 | elastic / infini_rag_flow（默认）|
| MinIO Console | http://localhost:9001 | rag_flow / infini_rag_flow（默认）|

> ⚠️ 默认密码硬编码在 `.env`，仅本地评估用。生产必须改。

---

## 3. 配置 Embedding 模型（Ollama + bge-m3）

### 3.1 为什么不用本地缓存的 sentence-transformers

本机 `~/.cache/huggingface/hub/` 有一份 `paraphrase-multilingual-MiniLM-L12-v2`（458MB，384 维），但：
- serve 它必须跑 torch + transformers 栈（镜像 ~1.5GB+）
- 三大现成 model server（Infinity / Xinference / LocalAI）镜像都是 3.8-9.5GB，磁盘吃不消
- MiniLM 偏 paraphrase 训练，**对代码召回不理想**

换 **Ollama + bge-m3**：总 ~630MB，多语言 + 代码友好，1024 维，RAGFlow 原生支持。

### 3.2 装 Ollama + 拉 bge-m3

```bash
curl -fsSL https://ollama.com/install.sh | sh
# 默认只听 127.0.0.1，改听 0.0.0.0 让 docker 容器能访问
sudo mkdir -p /etc/systemd/system/ollama.service.d
printf '[Service]\nEnvironment="OLLAMA_HOST=0.0.0.0:11434"\n' \
  | sudo tee /etc/systemd/system/ollama.service.d/override.conf
sudo systemctl daemon-reload && sudo systemctl restart ollama

ollama pull bge-m3          # ~1.2GB，1024 维 embedding
ollama pull qwen2.5:0.5b    # ~400MB，仅过 RAGFlow UI 门（检索不调）
```

> **qwen2.5:0.5b 的作用**：RAGFlow v1.1.0 UI 强制要求"同时配 embedding 和 Chat LLM"才允许建 Dataset。配了不代表检索会调用——`POST /api/v1/retrieval` 是纯 embedding+BM25，全程不碰 Chat LLM。"功能 1 不烧 LLM token"原则不受影响。

### 3.3 验证容器可达

RAGFlow compose 已配 `extra_hosts: host.docker.internal:host-gateway`：

```bash
docker exec docker-ragflow-cpu-1 \
  curl -s http://host.docker.internal:11434/api/embeddings \
  -d '{"model":"bge-m3","prompt":"test"}'
# 返 1024 维向量 = 通
```

---

## 4. RAGFlow API 配模型 + 建 Dataset

### 4.1 拿 API key

UI 右上角头像 → **API**（或直访 `http://localhost/user-setting/api`）→ Create API Key → 复制 `ragflow-xxxxxxxx`。

> 首把 key 必须 UI 生成（HTTP `POST /api/v1/system/keys` 需先有登录态，鸡生蛋问题）。之后可用已有 key 通过 API 管理更多 key。

### 4.2 通过 API 配 Ollama 模型

```bash
export RF_KEY="<YOUR_API_KEY>"

# 用户已在 UI 建了 Ollama instance "bge"，但没设 base_url 和模型。
# 检查 instance：
curl -s http://localhost:9380/api/v1/providers/Ollama/instances \
  -H "Authorization: Bearer $RF_KEY"

# 加 embedding 模型
curl -X POST http://localhost:9380/api/v1/providers/Ollama/instances/bge/models \
  -H "Authorization: Bearer $RF_KEY" -H "Content-Type: application/json" \
  -d '{"model_name":"bge-m3","model_type":["embedding"]}'

# 加 chat 模型（过 UI 门用）
curl -X POST http://localhost:9380/api/v1/providers/Ollama/instances/bge/models \
  -H "Authorization: Bearer $RF_KEY" -H "Content-Type: application/json" \
  -d '{"model_name":"qwen2.5:0.5b","model_type":["chat"]}'

# 设默认模型（每次调一个）
curl -X PATCH http://localhost:9380/api/v1/models/default \
  -H "Authorization: Bearer $RF_KEY" -H "Content-Type: application/json" \
  -d '{"model_provider":"Ollama","model_instance":"bge","model_name":"bge-m3","model_type":"embedding"}'

curl -X PATCH http://localhost:9380/api/v1/models/default \
  -H "Authorization: Bearer $RF_KEY" -H "Content-Type: application/json" \
  -d '{"model_provider":"Ollama","model_instance":"bge","model_name":"qwen2.5:0.5b","model_type":"chat"}'
```

### 4.3 建 Dataset（每仓一个）

⚠️ **关键坑：embedding_model 格式必须是 3 段 `model@instance@provider`**。

`bge-m3@Ollama`（2 段）会让 RAGFlow 把 instance 默认成 `"default"`，报 `instance "default" lookup failed`。源码在 `internal/common/model.go:86`：2 段格式 `model@provider` → instance 写死 `"default"`。必须用 `bge-m3@bge@Ollama`。

```bash
for repo in om-datacenter om-dataarts APIMagic datastat-manage-website om-deployment om-nlquery; do
  curl -X POST http://localhost:9380/api/v1/datasets \
    -H "Authorization: Bearer $RF_KEY" -H "Content-Type: application/json" \
    -d "{\"name\":\"$repo\",\"language\":\"Chinese\",\"embedding_model\":\"bge-m3@bge@Ollama\",\"parse_type\":1,\"parser_id\":\"general\",\"permission\":\"me\"}"
done
```

**建的 6 个 Dataset ID**：

| dataset | id |
|---|---|
| om-datacenter | `a80f37c53a5046a89b3b64a7bea01b3b` |
| om-dataarts | `de80c0c30cca4144bda5a28f62949549` |
| APIMagic | `591762d1706445fc93d8cc3d46b925e2` |
| datastat-manage-website | `9d712f9e09db4becaaa6cfdd7f951c18` |
| om-deployment | `d4a7a65ce3cc4a0ea8a97ba577f59e18` |
| om-nlquery | `c2445b7673ee465387f0c79675863d58` |

> parser_id 选 `general`（通用文本/markdown/代码都适用）。代码场景后续可考虑 `one`（整篇一个 chunk，适合短文件）或调小 `chunk_token_num`。

---

## 5. 上传文档 + 触发解析

### 5.1 上传（API multipart）

```bash
DS_ID="a80f37c53a5046a89b3b64a7bea01b3b"  # om-datacenter
REPO=/home/wcp/my-projects/doc-code/om-datacenter

curl -X POST "http://localhost:9380/api/v1/datasets/$DS_ID/documents?type=local" \
  -H "Authorization: Bearer $RF_KEY" \
  -F "file=@$REPO/CLAUDE.md"
```

响应 `data[0].id` = document_id，`run` = `UNSTART`（未解析）。

### 5.2 触发解析

```bash
curl -X POST "http://localhost:9380/api/v1/datasets/$DS_ID/chunks" \
  -H "Authorization: Bearer $RF_KEY" -H "Content-Type: application/json" \
  -d '{"document_ids":["<doc_id_1>","<doc_id_2>","<doc_id_3>"]}'
```

### 5.3 轮询解析状态

```bash
curl -s "http://localhost:9380/api/v1/datasets/$DS_ID/documents?page_size=10" \
  -H "Authorization: Bearer $RF_KEY" \
  | python3 -c "
import sys,json
d=json.load(sys.stdin)
for doc in d['data']['docs']:
    print(f\"{doc['name']:<24} chunks={doc.get('chunk_count',0):<6} progress={doc.get('progress','')}\")
print('has_active_tasks:',d['data']['has_active_tasks'])
"
```

`has_active_tasks: false` 即全部解析完。

### 5.4 实测数据

上传 3 个文档到 `om-datacenter` dataset：

| 文档 | 大小 | chunks | 耗时 |
|---|---|---|---|
| CLAUDE.md | 35KB | 45 | ~10s |
| README.md | 30KB | 35 | ~10s |
| .claude/skills/quick-start/SKILL.md | 18KB | 21 | ~25s |

另有一份 UI 上传的 `权限判定方案.md`（48 chunks）。合计 **149 chunks**。

---

## 6. 检索 API 用法

### 6.1 基本调用

```bash
curl -X POST http://localhost:9380/api/v1/retrieval \
  -H "Authorization: Bearer $RF_KEY" -H "Content-Type: application/json" \
  -d '{
    "question": "本次需求描述或关键词",
    "dataset_ids": ["a80f37c53a5046a89b3b64a7bea01b3b"],
    "page_size": 10,
    "similarity_threshold": 0.25,
    "vector_similarity_weight": 0.3,
    "keyword": true,
    "top_k": 256
  }'
```

### 6.2 关键参数

| 参数 | 默认 | 推荐（你的场景）| 说明 |
|---|---|---|---|
| `similarity_threshold` | 0.2 | **0.25** | bge-m3 中文 sim 普遍 0.3-0.5，threshold 太高会漏召回 |
| `vector_similarity_weight` | 0.3 | **0.3** | 代码场景可降到 0.2（更依赖 BM25 精确匹配标识符）|
| `keyword` | false | **true** | 开 BM25，代码/表名/函数名精确命中 |
| `top_k` | 1024 | 256-512 | 召回候选数，越大越全但慢 |
| `page_size` | 10 | 10 | 返回结果数 |
| `dataset_ids` | — | 多仓传多个 | 跨库检索需 embedding 模型一致（都是 bge-m3 即可）|
| `metadata_condition` | — | 可选 | 按 `repo`/`path`/`author` 等元数据过滤 |

### 6.3 metadata 过滤示例

```json
{
  "question": "权限判定",
  "dataset_ids": ["a80f37c53a5046a89b3b64a7bea01b3b"],
  "metadata_condition": {
    "logic": "and",
    "conditions": [
      {"name":"repo","comparison_operator":"in","value":["om-datacenter"]}
    ]
  }
}
```

### 6.4 跨 dataset 检索

```bash
# 一次查多个仓
curl -X POST http://localhost:9380/api/v1/retrieval \
  -H "Authorization: Bearer $RF_KEY" -H "Content-Type: application/json" \
  -d '{
    "question": "新增社区端到端清单",
    "dataset_ids": [
      "a80f37c53a5046a89b3b64a7bea01b3b",
      "de80c0c30cca4144bda5a28f62949549"
    ],
    "page_size": 10
  }'
```

> 前提：所有 dataset 用同一 embedding 模型（本部署都是 bge-m3@bge@Ollama）。

---

## 7. 检索测试结果（10 个查询）

### 7.1 测试矩阵

| # | 类型 | 查询 | 命中源 | 最佳 sim | 评估 |
|---|---|---|---|---|---|
| T1 | 架构型 | PostgreSQL 在架构中的角色 | CLAUDE.md 整体架构图 | 0.350 | ✅ 准 |
| T2 | 流程型 | 怎么同步子模块到最新 | CLAUDE.md `git submodule update --remote` | **0.519** | ✅ 精准 |
| T3 | 代码标识符 | magic_api_file_v2 表 | CLAUDE.md APIMagic 后端 | 0.413 | ✅ 准 |
| T4 | 铁规 | 哪些文件不能提交到仓库 | 命中数据复用而非铁规 | 0.438 | ⚠️ 偏题 |
| T5 | 权限文档 | 权限判定逻辑 D0 D1 D2 | 权限判定方案.md 权限分组 | 0.361 | ✅ 准 |
| T6 | 英文 mixed | APIMagic redis password | SKILL.md redis 配置坑 | 0.499 | ✅ 精准 |
| T7 | 预览环境 | 预览集群 namespace 命名 | SKILL.md `infra-hk-preview-cluster-003` | 0.359 | ✅ 准 |
| T8 | 跨文档 | backlog issue workflow | README + CLAUDE + SKILL 三文档 | 0.457 | ✅ 准 |
| T9 | 表名精确 | fact_page_config | CLAUDE.md 场景 B | 0.444 | ✅ 准 |
| T10 | BM25 | sync_pg_database（keyword=true）| SKILL.md 数据同步 | 0.306 | ✅ 准但 sim 低 |

### 7.2 关键发现

**表现好：**
- 流程型精准命中（T2 sim=0.52，直接命中段落标题）
- 跨文档召回（T8 一个查询命中 3 个文档）
- 中英混合（T6）+ 代码标识符（T3/T9/T10）都能召回
- BM25 对精确标识符有效（T10 total=9，远小于纯向量的 64）

**待优化：**
- **T4 偏题**："哪些文件不能提交"没命中"🔒 铁规：敏感信息绝不入仓"——根因是 bge-m3 把"不能提交"语义匹配到了"假设要新建"上下文。**修法**：用更精确的查询词如"铁规 敏感信息 config.yaml github.txt"，或调高 `vector_similarity_weight`
- **整体 sim 偏低**（0.30-0.52）：bge-m3 对中文技术文档的相似度普遍在此区间，**不代表不准**——threshold 设 0.25 即可召回相关内容

### 7.3 推荐生产参数

```json
{
  "similarity_threshold": 0.25,
  "vector_similarity_weight": 0.3,
  "keyword": true,
  "page_size": 10,
  "top_k": 256
}
```

### 7.4 召回质量总评

| 维度 | 评分 | 说明 |
|---|---|---|
| 准确率 | **8/10** | 10 查询中 8 个直接命中相关段落 |
| 覆盖度 | **4/4 文档** | 4 个文档都被召回过 |
| 跨文档 | ✅ | T8 一查询命中 3 文档 |
| 中英混合 | ✅ | T6 验证通过 |
| 代码标识符 | ✅ | T3/T9/T10 表名函数名精确命中 |
| 整体可用性 | **可用于 agent 召回** | 配合 `keyword=true` + `threshold=0.25` |

---

## 8. 管理命令

### 8.1 RAGFlow 服务

```bash
# 停止
cd /tmp/opencode/ragflow/docker && docker-compose down

# 重启
cd /tmp/opencode/ragflow/docker && docker-compose up -d

# 看日志
docker logs -f docker-ragflow-cpu-1
docker-compose logs -f es01

# 看资源
docker stats --no-stream
docker-compose ps
```

### 8.2 Ollama

```bash
systemctl status ollama          # 服务状态
systemctl restart ollama         # 重启
ollama list                      # 已拉模型
ollama rm <model>                # 删模型
ollama pull <model>              # 拉新模型
```

### 8.3 配置变更

改 `/tmp/opencode/ragflow/docker/.env` 后：

```bash
cd /tmp/opencode/ragflow/docker && docker-compose up -d
```

会按新配置重建受影响容器（数据卷保留）。

### 8.4 API key 管理

```bash
# 列出
curl http://localhost:9380/api/v1/system/keys -H "Authorization: Bearer $RF_KEY"
# 创建
curl -X POST http://localhost:9380/api/v1/system/keys -H "Authorization: Bearer $RF_KEY"
# 删除
curl -X DELETE http://localhost:9380/api/v1/system/keys/<key> -H "Authorization: Bearer $RF_KEY"
```

---

## 9. 已知问题与后续优化

### 9.1 当前局限

1. **chunk 边界**：`general` parser 默认 `chunk_token_num=128`，markdown 标题边界可能被切断。可在 Dataset > Configuration 调到 256-512
2. **代码召回弱**：bge-m3 是通用多语言 embedding，非 code-tuned。代码场景可换 `bge-code` / `voyage-code-2` / `jina-embeddings-v2-code`
3. **Extractor 未开**：raw embedding 召回上限有限。为高价值文档（架构/API 文档）单独开 Extractor（关键词/问题增强）能提升召回，但会调 Chat LLM（一次性消耗）
4. **磁盘紧**：17GB 空闲，扩容文档需关注

### 9.2 后续可做

- [ ] 接 GitHub 数据源连接器自动同步（UI > Data Source > GitHub，填 token + repo + 路径 `docs/**/*.md`）
- [ ] 为代码文件单独建 Dataset + 调小 chunk_token_num
- [ ] 开 rerank（`ollama pull bge-reranker-v2-m3`）提升 top-k 质量
- [ ] 测试 MCP 集成（RAGFlow 内置 `/api/v1/mcp`，agent 可直接挂载）
- [ ] 评估 Knowledge Compilation（需开 Chat LLM，为结构化导航场景准备）

### 9.3 功能 2（用户问答）启用路径

当前只启用功能 1（agent 召回）。启用功能 2 时：
1. 已有 Chat 模型 `qwen2.5:0.5b`（已配），但 0.5b 太小。换 `qwen2.5:7b` 或 `deepseek-v2`
2. UI > Application > Chat > Create chat > 选 LLM Model + Datasets
3. 选 Naive（简单问答）或 Agentic（多步推理）模式
4. 已有 Dataset 和 embedding 不用动，平滑升级

---

## 10. 踩坑速查

| 现象 | 根因 | 修法 |
|---|---|---|
| Kvrocks 起不来 `Bind for 0.0.0.0:6379 failed` | 与本机已存 redis 容器端口冲突 | `.env` 改 `KVROCKS_PORT=6380` |
| ES 起不来 `max virtual memory areas vm.max_map_count [65530] is too low` | 内核参数不够 | `sudo sysctl -w vm.max_map_count=262144` + 持久化到 `/etc/sysctl.conf` |
| ES OOM 或被 kill | `MEM_LIMIT` 默认 8GB 超内存 | `.env` 改 `MEM_LIMIT=4294967296`（4GB）|
| UI 建 Dataset 提示 "Please add both embedding model and LLM" | RAGFlow v1.1.0 UI 强制要求配齐两种模型 | 配 Chat 模型（`ollama pull qwen2.5:0.5b`），仅为过门，检索不调 |
| API 建 Dataset 报 `instance "default" lookup failed` | `embedding_model` 用了 2 段格式 `model@provider`，instance 被写死成 `"default"` | 用 3 段格式 `model@instance@provider`，如 `bge-m3@bge@Ollama` |
| ghcr.io 拉 TEI 镜像 `denied: denied` | ghcr.io 在本环境被限 | 改用 Docker Hub 上的替代（Ollama / LocalAI / Xinference），或自建 Python+torch serving |
| Ollama 容器内访问不到 | 默认只听 127.0.0.1 | systemd override 配 `OLLAMA_HOST=0.0.0.0:11434` |
| `docker compose` 命令不存在 | 本机只有 standalone `docker-compose`（v2.39.4）| 用 `docker-compose`（带连字符），不用 `docker compose`（v2 plugin 形式）|

---

## 附：与 RAGFlow MCP 的关系

RAGFlow 内置 MCP server `http://localhost:9380/api/v1/mcp`，但只暴露 3 个**只读**工具：

| MCP 工具 | 功能 |
|---|---|
| `ragflow_retrieval` | 从 dataset 召回段落 |
| `ragflow_list_datasets` | 列出已有 dataset |
| `ragflow_list_chats` | 列出已有 chat assistant |

**不能通过 MCP 建 dataset / 上传文档 / 触发解析**——这些是管理操作，必须走 HTTP API 或 UI。MCP 定位是给 agent 消费知识（检索），不是管理 RAGFlow 实例。

正确工作流：**一次性建库用 UI 或 API → 日常检索用 MCP**。
