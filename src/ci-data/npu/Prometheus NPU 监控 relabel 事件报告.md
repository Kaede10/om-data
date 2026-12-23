# Prometheus NPU 监控 relabel 事件报告（2026-12-21 ~ 2026-12-22）

> 数据源：Prometheus
> 指标：`custom_npu_total`（每节点上报一条，值=该节点 NPU 卡数）
> 生成时间：2026-12-22，基于 Prometheus 实际数据回查

## 一、结论速览

近两天内**只发生 1 次 relabel 事件**：

| 项 | 值 |
|---|---|
| 事件时刻 | 2026-12-22 **06:30 UTC**（约 5 分钟窗口，06:25 前旧标签、06:35 后新标签） |
| 影响节点 | **66 个**（占当时在线 116 节点的 56%） |
| 容量变化 | **无**——66 个节点卡数值全部不变，纯标签重命名 |
| churn 虚高 | 旧口径 `sum()` 峰值 **1392**（66 节点双计），新口径 `sum(max by(cluster,node)())` = **888**（口径正确，但有17个节点抓取失败） |

> 注：近两天总量从 1000+ 台阶式降到 800+（Dec 21 18:00 掉 2 节点、Dec 22 00:00 掉 13 节点），初判为真实下线（count 直接降、无尖峰、新旧口径一致），**后经 `up` 指标核实实为 npu-exporter 抓取失败**（17 个 target `up=0`，节点未退役，详见第六节「下线节点分类」）。真实下线仅 1 个（`openmerlin-guiyang-006`，本就被 FIXED 排除、看板无感），真实容量仍是 ~137 节点 ≈ 1096 卡。

## 二、变更字段清单

在 66 个重复节点对中逐标签对比（每对 = 同一物理节点的新旧两条序列）：

| 字段 | 含义 | 变更节点数 | 说明 |
|---|---|---|---|
| **project** | 资源池名称 | **66**（100%） | 全量重命名，11 条映射规则（见下） |
| **instance** | 采集端点 | **48** | `10.0.x.x:9101`（k8s pod IP）→ node IP（`172.22.x.x`/`172.16.x.x`/`192.168.x.x`） |
| **exported_node** | exporter 原生 node 标签 | **48** | 空值 → 有值（与 instance 变更同批 48 个） |
| **env** | 资源类型 | **13** | `cloud` → `lab` |

**未变更字段**（全部 66 对均稳定）：`cluster`、`node`、`npu_type`、`account`、`community`、`region`、`domain`。

> 这就是 `max by(cluster, node)` 能正确去重而 `max by(instance)` 不行的原因：**instance 在 48 个节点上变了**（pod IP→node IP），而 `cluster`+`node` 始终不变。

## 三、project 标签 old→new 映射（资源池重命名规则）

| 旧 project | 新 project | 节点数 |
|---|---|---|
| 昇腾统一资源池-guiyang-004-910C752T | SGLang资源池-贵阳-A3 | 13 |
| 昇腾统一资源池-gy001-910B | Ascend统一资源池-贵阳 | 9 |
| 昇腾统一资源池-guiyang-005-910C752T | vLLM资源池-贵阳-A3 | 9 |
| Ascend统一资源池-乌兰察布 | Ascend统一资源池-wlcb-002-Ascend950 | 8 |
| 昇腾统一资源池-hk-001-910B3 | 参与开源统一资源池-香港-910B3 | 6 |
| 昇腾统一资源池-mind-third-ci-910C560T | veRL资源池-华北-910C560T | 6 |
| 参与开源统一资源池-贵阳-310P | 昇腾统一资源池-guiyang-003-310P | 5 |
| 昇腾统一资源池-aiframework-910C560T | Pytorch资源池-华北-910C560T | 3 |
| 参与开源统一资源池-上海001-Ascend950 | 昇腾统一资源池-sh-001-Ascend950 | 3 |
| 昇腾统一资源池-cn12-001-910C560T | 参与开源统一资源池-华北-910C560T | 2 |
| 参与开源统一资源池-上海002-Ascend950 | 昇腾统一资源池-sh-002-Ascend950 | 2 |

命名规律：旧的「昇腾统一资源池-<集群>-<型号>」/「参与开源统一资源池-<地域>-<型号>」体系，改为新的「<框架/产品>资源池-<地域>-<型号>」体系（SGLang/vLLM/veRL/Pytorch/Ascend），部分集群名规范化（hk-001→香港、gy001→贵阳、sh-001→上海）。

## 四、env 变更与 project 映射的关联

13 个 `env: cloud→lab` 的节点，其 project 映射：

| 旧 project | 新 project | 节点数 |
|---|---|---|
| Ascend统一资源池-乌兰察布 | Ascend统一资源池-wlcb-002-Ascend950 | 8 |
| 参与开源统一资源池-上海001-Ascend950 | 昇腾统一资源池-sh-001-Ascend950 | 3 |
| 参与开源统一资源池-上海002-Ascend950 | 昇腾统一资源池-sh-002-Ascend950 | 2 |

即 env 变更集中在乌兰察布(wlcb)和上海(sh)两地的 Ascend950 节点——这批从「云上(cloud)」改判为「实验室(lab)」资源类型。

## 五、instance 变更分类

48 个 instance 变更节点，旧端点**全是** `10.0.x.x:9101`（k8s pod IP，pod 重建即变），新端点网段分布：

| 新端点网段 | 节点数 |
|---|---|
| 172.22.x.x:9101 | 22 |
| 172.16.x.x:9101 | 15 |
| 192.168.x.x:9101 | 11 |

语义：采集从「pod IP 抓取」改为「node IP 抓取」。node IP 稳定（物理机 IP），pod IP 随 pod 重建变。这次切换让 `instance` 标签更稳定了，但切换瞬间造成了 48 个节点的 instance 标签 churn。

## 六、影响量化

### churn 峰值（06:30 UTC）总量对比

| 口径 | 总量 | 说明 |
|---|---|---|
| 旧 `sum(custom_npu_total{...})` | **1392** | 66 节点旧/新双序列都被算入，虚高 |
| 新 `sum(max by(cluster,node)(custom_npu_total{...}))` | **888** | 按 (cluster,node) 去重，正确 |
| 虚高量 | **504** | ≈ 66 节点 × ~8 卡 |

### 时间线

| 时刻(UTC) | 节点数 | 新口径总量 | 事件 |
|---|---|---|---|
| Dec 21 00:00-18:00 | ~131 | 1008-1024 | 稳定（真实容量） |
| Dec 21 18:05-18:10 | 131→129 | 1008→992 | **2 节点抓取失败**（presmoke exporter 挂，非 relabel） |
| Dec 21 19:00-24:00 | ~129 | 992 | 稳定 |
| Dec 22 00:05 | 129→116 | 992→888 | **13 节点抓取失败**（suzhou-lab exporter 批量挂，非 relabel） |
| Dec 22 06:30 | 116+66=182 | 888（新）/ 1392（旧） | **relabel 事件**：66 节点标签重命名，5 分钟内旧/新共存 |
| Dec 22 06:35 后 | 116 | 888 | 旧序列 stale 过期，仅新标签留存 |

> ⚠️ **更正**：此前将 Dec 21 18:00、Dec 22 00:00 两次台阶下降误判为「真实节点下线」。经 `up` 指标核实，实为 npu-exporter 抓取失败（target 仍配置、`up=0`），节点并未退役。详见下节「下线节点分类（真实下线 vs 抓取失败）」。

### 下线节点分类（真实下线 vs 抓取失败）

时间线中 Dec 21 18:00、Dec 22 00:00 两次台阶下降，经 `up{job="npu-exporter"}` 指标核实，**绝大多数是抓取失败而非真实下线**。判定方法：用 Dec 21 04:00 节点快照（134 个）与当前 `up` target 列表（138 个）做集合运算——在 `up` 里且 `up=0`=抓取失败（target 还在配置、exporter 没响应）；已从 `up` 消失=真实下线（target 从 scrape 配置移除、节点退役）。

| 类别 | 数量 | 判定依据 |
|---|---|---|
| **真实下线** | **1** | Dec21 有、现在 `up` 里已消失（target 从 scrape 配置移除）|
| **抓取失败** | **17** | target 仍配置、`up=0`（exporter 无响应，节点可能还在）|
| 健康（up=1）| 116 | 正常 |
| 新增 target | 5 | Dec21 没有、现在新出现 |

**真实下线（1 个，已退役）**

| cluster | node | project | npu_type | region | 备注 |
|---|---|---|---|---|---|
| `guiyang-006` | `172.22.6.177` | `openmerlin-guiyang-006` | 910B4 | 贵阳 | project 在 FIXED 排除规则内，看板本就无感 |

仅此 1 个真正从 scrape 配置移除，且本就被 `project!="openmerlin-guiyang-006"` 排除，**看板口径下真实下线 = 0**。

**抓取失败（17 个，exporter 挂了，节点可能还在）**

| cluster | 数量 | node | instance | project |
|---|---|---|---|---|
| `suzhou-lab-shanghai1` | **15** | ascend910b-01~13、ascend910c-02、ai-910b-node03 | `10.244.x.x:9101`（pod IP） | 苏州实验室-苏州-Ascend950 |
| `presmoke` | 2 | k8s-node1、k8s-node3 | `10.0.x.x:9101`（pod IP） | CANN资源池一-苏州-Ascend950 |

这 17 个 target 仍配置在 Prometheus 里（138 个一个没少），只是 `up=0`——exporter pod 没响应。全部是 pod IP 抓取（`10.244.x.x`/`10.0.x.x`），**都没在 06:30 relabel 里切到 node IP**，pod 一重启 IP 即失效 → 抓取失败。

**对「缩容」事件的更正**

| 报告原称 | 时刻 | 实际 |
|---|---|---|
| ~~缩容1（presmoke -2节点）~~ | Dec 21 18:00 | **抓取失败**（k8s-node1/node3 exporter 挂，presmoke up 1.0→0.60） |
| ~~缩容2（suzhou-lab -13节点）~~ | Dec 22 00:00 | **抓取失败**（suzhou-lab 15 个 exporter 批量挂，up 0.94→0.15） |

真实容量根本没缩：138 个 target 一个没少，只是 17 个 exporter 挂了抓不到。总量从 1000+ 掉到 888 是**抓取失败导致的少算**，不是节点退役。真实容量仍是 ~137 节点（138 - 1 真实下线）≈ 1096 卡。

**总卡数接口的 max_over_time 兜底**：瞬时值因 17 个 exporter 挂而偏低（888-896），但接口用 `max_over_time(...[2h:1m])` 取 2h 峰值（1016，132 节点时的值），比瞬时更接近真实。不过 1016 仍低于真实 ~1096，因为那 17 个 target 在 2h 内从没抓到过。根治需修复这 17 个 exporter（尤其 suzhou-lab 的 15 个），或把它们切到 node IP 抓取（和 06:30 relabel 对那 48 个做的一样）。

## 七、对看板的影响与处理

### 已修复

`magic-api/api/prometheus/总卡数.ms` 已改为 `sum(max by(cluster, node)(custom_npu_total{...}))`：
- `cluster`+`node` 是这次 relabel 中**唯一始终稳定**的物理节点身份（instance 变了 48 个、project 变了全部 66 个、env 变了 13 个）
- churn 峰值正确从 1392 塌到 888，掉线节点 `max_over_time[2h:1m]` 兜底仍有效

### 遗留限制

1. **按 env/project 拆分在 churn 窗口必然虚高**：13 个 cloud→lab 节点在过渡期同时有 cloud（旧 stale）和 lab（新）两条序列，任何按 env 或 project 分别求和再相加的查询都会双计。过渡期 ~5min 后 stale 过期自动恢复。这不是查询写法问题，是过渡期数据本身的二义性。
2. **`max by(instance)` 不可用作去重键**：48 个节点的 instance 变了（pod IP→node IP）。
3. **`exported_node` 不可用作去重键**：82 个节点该标签为空。
4. **17 个 target 抓取失败导致总量持续少算**（采集侧问题，非查询口径）：suzhou-lab 15 个 + presmoke 2 个 exporter `up=0`，全在 pod IP 抓取、未切 node IP。瞬时总量偏低（888-896），`max_over_time` 取 2h 峰值（1016）部分兜底但仍低于真实 ~1096。根治需修复这些 exporter 或切 node IP 抓取，不在本仓范围。可查 `up{job="npu-exporter"} == 0` 监控。

### 验证查询

```promql
# 是否处于 churn（>1 即 churn 中，此时 env/project 分项不可信、总量仍可信）
count by(cluster, node)(custom_npu_total{project!="unknown",project!~".*(test|测试|昇思|coder|argo|openmerlin-guiyang-006|统一资源池-ascend-mind).*"}) > 1

# 总量正确口径
sum(max by(cluster, node)(custom_npu_total{...}))

# 是否虚高：对比新旧口径，新<旧则有 churn
sum(custom_npu_total{...})  vs  sum(max by(cluster, node)(custom_npu_total{...}))
```

## 八、附：排查方法

1. **扫 churn 尖峰**：`count(custom_npu_total{...})` 5min 步长，找超基线 10% 的点 → 定位 relabel 时刻。
2. **定位变更字段**：在尖峰峰值时刻，按 `(cluster,node)` 分组找重复对，逐标签对比两条序列 → 找出哪些字段不同。
3. **判定真实下线 vs relabel**：count 直接下降无尖峰=真实下线；count 先涨后跌=relabel。
4. **判定总量是否虚高**：新口径 < 旧口径 = 虚高（churn 中）；新口径 = 旧口径 = 真实值。
