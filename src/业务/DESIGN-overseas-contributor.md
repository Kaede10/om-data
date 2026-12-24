# 社区贡献者国家标记设计方案

> 配套需求文档：[REQUIREMENT-overseas-contributor.md](./REQUIREMENT-overseas-contributor.md)

---

## 一、方案概述

以 `dim_{community}_user_country` 维表为 country 单一数据源，通过聚合 SQL 的 LEFT JOIN 将 country 注入现有的各级贡献聚合表，使 Wren AI 能直接查询，无需复杂 JOIN。不建全局预聚合宽表，保留 AI 灵活生成 SQL 的能力。

## 二、数据流设计

```
┌─ 数据源层（om-data 仓 YAML）──────────────────────────────────┐
│                                                               │
│  company.yaml          company_name.yaml      user_data.yaml  │
│  (企业域名/别名+country) (中英文字典+country)   (用户+country)  │
│        │                       │                    │         │
│        ▼                       ▼                    │         │
│  fact_upstream_company   dim_company_info          │         │
│  (269条,英文简写名)      (100条,中英文全称)        │         │
│        │                       │                    │         │
└────────┼───────────────────────┼────────────────────┘         │
         │                       │                              │
┌────────┼───────────────────────┼──────────────────────────────┼─┐
│        ▼          维表层        ▼                              ▼ │
│  ┌─────────────────────────────────────┐   ┌────────────────────┐│
│  │     dim_{community}_user_country    │   │ fact_{c}_yaml_user ││
│  │     (country 单一数据源)             │   │ (加 country 列)    ││
│  │                                     │   │                    ││
│  │  country = COALESCE(                │   │  平台 location     ││
│  │    yaml_user.country,               │   │  fact_{c}_user     ││
│  │    企业 country(两源匹配),           │   │  (加 location 列)  ││
│  │    location 推断 country,           │   │                    ││
│  │    'unknown'                        │   │                    ││
│  │  )                                  │   │                    ││
│  └─────────────────────────────────────┘   └────────────────────┘│
│                    │                                          │
└────────────────────┼──────────────────────────────────────────┘
                     │ LEFT JOIN
                     ▼
┌─ 聚合表层（自动带入 country）─────────────────────────────────┐
│                                                              │
│  dwm_{c}_contribute_user          (用户级 D0/D1/D2)          │
│  dws_{c}_contribute_user_daily    (日×用户贡献统计)           │
│  dwm_{c}_contribute_user_company  (企业×用户 D0/D1/D2)       │
│  dwm_{c}_contribute_active_user_* (日/周/月活跃统计)          │
│  dwm_{c}_contribute_user_repo     (仓库×用户 D0/D1/D2)       │
│                                                              │
│  → Wren AI 直接查询，零 JOIN 成本                             │
└──────────────────────────────────────────────────────────────┘
```

## 三、关键逻辑与决策

### 3.1 企业 country 双来源匹配

**决策**：企业 country 同时从 `fact_upstream_company` 和 `dim_company_info` 两个来源匹配，取先命中者。

**原因**：
- `fact_upstream_company`（269 条）覆盖面广，企业名为英文简写（Huawei、Alibaba、AMD），来自 `company.yaml`
- `dim_company_info`（100 条）覆盖面窄，企业名为中英文全称（华为技术有限公司、Huawei Technologies Co., Ltd.），来自 `company_name.yaml`
- 两者命名体系不同，无法互相 JOIN，需分别匹配用户的 company 字段

**匹配逻辑**：
- 用户的 company 名 → 先匹配 `fact_upstream_company.name`（domain + alias 两类）→ 命中则取其 company 对应的 country
- 未命中 → 再匹配 `dim_company_info`（company_zh / company_en / alias_name 三列）→ 命中则取 country
- 都未命中 → 回退到 location 推断或 unknown

### 3.2 维表独立于 dws_user_company

**决策**：`dim_{community}_user_country` 直接从 `fact_{community}_yaml_user` 全量取数（含个人贡献者），不依赖 `dws_{community}_user_company`。

**原因**：`user_company_by_yaml.sql` 中 `WHERE company <> '个人贡献者'` 会过滤掉个人贡献者。如果 country 挂在 `dws_user_company` 上，这部分用户的 country 会丢失。

**维表数据来源**：
- yaml 用户（含个人贡献者）→ `fact_{community}_yaml_user`
- 非 yaml 有企业归属用户 → `dws_{community}_user_company`（CLA/Authing/Blue 来源）
- 平台用户 → `fact_{community}_user` 的 location
- 以实际有贡献记录的 user_login 为基准（从 `fact_{community}_pr/issue/comment` 取）

### 3.3 country 融入聚合表而非建宽表

**决策**：在现有各级聚合表的生成 SQL 中加一行 LEFT JOIN 维表带入 country，不建全局预聚合宽表。

**原因**：
- Wren AI 能根据不同场景生成各种 SQL（分时间段、分社区、分仓库、分企业），预聚合宽表反而限制灵活性
- 聚合表已有 date（时间段）、namespace（仓库）、company（企业）、d0_time/d1_time/d2_time（等级）等维度，只需加 country 列
- 聚合 SQL 在生成时已 LEFT JOIN `dws_user_company` 获取 internal，加 country 是同模式扩展

### 3.4 不预计算 is_overseas / developer_level

**决策**：保留原始 `country` 字段和 `d0_time/d1_time/d2_time` 字段，不预计算布尔/枚举字段。

**原因**：
- "中国"的写法可能变化（China/中国/CN/PRC），预计算字段需改 SQL 重新聚合才能适应
- Wren AI 足够智能，能理解 `country NOT IN ('China','中国')` 和 `d2_time IS NOT NULL` 等条件
- 保留原始字段让 AI 灵活生成各种筛选条件

### 3.5 location 作为最低优先级补充

**决策**：平台用户 profile 的 location 作为 country 的第三优先级（置信度最低），仅在前两种来源都无法识别时使用。

**原因**：
- location 为用户自由填写，格式不统一（"San Francisco, CA"/"Beijing, China"/"Berlin"）
- 可能过时、可能为空
- 但能提升覆盖率，尤其是未在 yaml/CLA 登记的纯平台用户

### 3.6 dim_company_info 新建采集器

**决策**：为 `dim_company_info` 新建 collector + task，拉取 `company_name.yaml`。

**原因**：`dim_company_info` 当前是外部人工维护的表，本仓无采集器。加 country 字段后需要自动化采集链路。

### 3.7 跨社区 country 允许不一致

**决策**：通过企业推导的 country 允许同一用户在不同社区不同。

**原因**：ONEID 体系已按社区存储 companies（JSONB 按 community key），同一人在 A 社区属于华为（中国）、在 B 社区属于 Google（美国）是合理的。用户自带的 country 作为全局属性应保持一致。

## 四、易混淆点

### 4.1 三张企业表的区别与命名体系差异

| 表 | 来源 | 内容 | 命名体系 | 被谁消费 |
|---|---|---|---|---|
| `fact_upstream_company` | `company.yaml`（DB 配置） | 企业→域名/别名列表 | 英文简写（Huawei, Alibaba） | 仅 Python `update_alias_company()` 归一 yaml_user 企业名 |
| `dim_domain_company` | `domain_company.yaml`（远程）+ CLA 聚合 | 域名→企业名 | 中文全称（华为技术有限公司） | SQL JOIN（Authing 账号企业信息） |
| `dim_company_info` | `company_name.yaml`（远程，当前无采集器） | 中英文+别名字典 | 中文全称 + 英文全称 + 别名 | SQL JOIN（user_company_by_yaml 归一，仅 6 社区） |

**关键**：三张表互不同步、无直接关联。`fact_upstream_company` 和 `dim_company_info` 通过 company 字段 JOIN 为 0 行（"Huawei" vs "Huawei Technologies Co., Ltd."）。用户的 company 值取决于数据来源：yaml 用户（上游社区）多为英文简写，CLA 用户多为中文全称。企业 country 需在两张表上分别配置、分别匹配。

### 4.2 dim_domain_company 不作为 country 来源

`dim_domain_company` 虽然有 100 条数据（4 条来自 yaml + 96 条来自 CLA 聚合），但：
- 它的 96 条数据来自 `企业域名关系.sql` 从 CLA 企业表聚合，source 字段为空
- 它只在 `Authing账号企业信息.sql` 中被 JOIN（通过邮箱域名反查企业名）
- 数据来源（CLA 聚合）无法维护 country 字段

country 不放在 `dim_domain_company` 上。

## 五、易错点

### 5.1 个人贡献者过滤

`user_company_by_yaml.sql` 先通过 `dim_company_info` 把 `independent` 归一为"个人贡献者"，再 `WHERE company <> '个人贡献者'` 过滤。如果 country 依赖 `dws_user_company`，个人贡献者会丢失。

**规避**：维表直接从 `fact_{community}_yaml_user` 全量取数，不经过 `dws_user_company`。

### 5.2 聚合表原子换表

`dwm_contribute_user.sql` 等聚合 SQL 使用"先写 temp 表 → 原子 RENAME"模式。加 country 列必须同步修改：
- 建表 SQL（`dwm_contribute_user_temp` 的 CREATE TABLE）
- INSERT 语句（SELECT 列表加 country）
- ON CONFLICT 的 DO UPDATE SET（加 country = EXCLUDED.country）

漏改任一处会导致 country 列丢失或报错。

### 5.3 企业名归一仅对 6 社区生效

`user_company_by_yaml.sql` 中通过 `dim_company_info` 归一企业名的逻辑只在 `vllm/tilelang/triton/sgl/verl/mindx` 6 个社区生效。其他社区的 yaml_user 企业名未归一，可能与企业字典匹配不上。

**规避**：country 匹配逻辑需对所有社区生效，不依赖现有的 6 社区归一。维表聚合时同时对 company 做模糊匹配（大小写不敏感、trim 空格）。

### 5.4 fact_upstream_company 的 category 字段

`fact_upstream_company` 有 `category = 'domain'` 和 `category = 'alias'` 两类记录。匹配企业 country 时需同时匹配两类（通过 name 字段），不能只匹配 domain 类。

### 5.5 location 推断不能简单等值匹配

location 是自由文本（"China"/"Beijing, China"/"San Francisco, CA"/"中国"/空值），推断 country 需提取国家关键词。本期不做独立标准化服务，在维表聚合 SQL 中处理。

### 5.6 聚合表无 source 字段

部分社区的 `dws_{community}_user_company` 表实际无 `source` 列（虽然建表 SQL 有，但早期创建的表未包含）。维表聚合时不能依赖 source 字段区分数据来源（yaml/cla/authing/blue），需通过 user_login + company 匹配。

### 5.7 维表刷新时机

`dim_{community}_user_country` 依赖 `fact_{community}_yaml_user`（yaml 采集后）、`dim_company_info`（企业字典采集后）、`fact_{community}_user`（平台用户采集后）。需在依赖表刷新后再执行维表聚合，否则 country 数据不完整。

建议维表聚合作为流水线的一个节点，排在 yaml_user / company_info / user 采集节点之后。

## 六、边界场景与处理规则

### 6.1 用户有多段企业任职

用户在 `fact_{community}_yaml_user` 中可能有多条记录（不同企业、不同任职时段）。country 取最新任职企业的 country（按 end_date 降序取第一条，end_date 为空表示当前在职，优先取）。

如果用户自带了 country（yaml 用户级），则忽略企业 country，直接取用户自带的。

### 6.2 用户 country 与企业 country 矛盾

用户 yaml 自带 country = "USA"，但其所属企业 country = "China"。以用户自带的为准（优先级最高）。这是设计预期——用户比企业更清楚自己的国家。

### 6.3 dim_company_info 同一企业多行 alias

`dim_company_info` 的 PK 是 `alias_name`，同一企业有多行（不同 alias 各一行，如 Huawei 有 "huawei"/"Huawei"/"华为" 三行）。country 必须在同一企业的所有 alias 行上保持一致，否则不同匹配路径可能返回不同 country。

**规避**：`company_name.yaml` 中 country 字段定义在企业级别（一条 yaml 记录一个 country），采集器写入时对该企业的所有 alias 行写入相同的 country。

### 6.4 同一用户跨平台 country 差异

同一用户在 GitHub 和 Gitee 可能填写不同的 location（或只有一个平台有 location）。维表按 (community, user_login, code_platform) 为粒度，同一用户在不同平台可以有不同 country。

如果需要在 ONEID 层面统一 country，取用户自带 country（全局一致）或取多数平台一致的 country，此为后续可选增强，本期不做。

### 6.5 企业不在任何字典中

用户所属企业既不在 `fact_upstream_company` 也不在 `dim_company_info` 中（如个人开发者填的公司名是自由文本）。此时回退到 location 推断；location 也为空则标记 `unknown`。这是预期行为，随企业字典完善逐步提升覆盖率。

## 七、风险与应对

### 7.1 加列对下游查询的影响

新增 country / location 列为非破坏性变更（加列），但下游若有 `SELECT *` 查询会多出列。聚合表通过原子换表重建，新表结构会自动包含新列。

**应对**：下游显式指定列名的查询不受影响；`SELECT *` 的场景需确认消费端是否能正确处理多出的列。

### 7.2 企业名匹配率低

`dim_company_info` 仅覆盖约 100 家企业（以国内为主），`fact_upstream_company` 覆盖约 269 家。许多海外企业（如 Google、Meta、Red Hat）的英文简写在 `fact_upstream_company` 中有记录，但 CLA 用户的企业名为中文全称时可能匹配不上。

**应对**：
- 企业 country 配置时优先覆盖已有贡献者的企业（可从 `dws_user_company` 查实际出现的企业名）
- 维表聚合时对 company 做大小写不敏感 + trim 匹配
- 未匹配的企业标记 unknown，不阻塞流程

### 7.3 location 推断准确率不确定

location 为自由文本，推断准确率取决于格式化程度。"Beijing, China" 容易提取，"SF Bay Area" 难以映射到国家。

**应对**：location 作为最低优先级兜底，即使推断错误也只影响 unknown 用户的小部分。如果后续发现准确率过低，可引入第三方地理编码服务。

### 7.4 维表数据不完整时的降级

维表聚合依赖多张前置表。如果某张前置表未刷新（如 `fact_{community}_user` 的 location 未采集），维表中该来源的 country 为空，聚合表对应 country 回退到 unknown。

**应对**：`unknown` 是合法值，不影响现有查询和聚合表的正常生成。后续数据补齐后重新执行维表聚合和聚合表刷新即可修复。

## 八、改动影响面

### 新增

| 项 | 说明 |
|---|---|
| `dim_{community}_user_country` 表 | country 维表 |
| `dim_company_info` 的 country 列 | 企业字典加列 |
| `fact_upstream_company` 的 country 列 | 上游企业表加列 |
| `fact_{community}_user` 的 location 列 | 平台用户表加列 |
| `fact_{community}_yaml_user` 的 country 列 | yaml 用户表加列 |
| company_info collector + task | 拉取 company_name.yaml |
| 维表聚合 SQL | 生成 dim_{c}_user_country |
| Wren 语义层配置 | 字段描述和表关系（可选） |

### 修改（加 LEFT JOIN 带出 country）

| SQL 文件 | 改动 |
|---|---|
| `dwm_contribute_user.sql` | latest_info CTE 加 LEFT JOIN 维表 |
| `dwm_contribute_user_unifiedbus.sql` | 同上（unifiedbus 社区版本） |
| `dws_contribute_user_daily.sql` | INSERT 时加 LEFT JOIN 维表 |
| `dwm_contribute_user_company.sql` | 同上 |
| `dwm_contribute_user_company_unifiedbus.sql` | 同上（unifiedbus 社区版本） |
| `dwm_contribute_active_user.sql` | 同上 |

### 不改

| 项 | 原因 |
|---|---|
| `dws_{community}_user_company` | 不加 country，避免影响过滤逻辑和中枢表稳定性 |
| `user_company_by_yaml.sql` 的过滤条件 | 不去掉 `WHERE company <> '个人贡献者'` |
| `dim_domain_company` | 不作为 country 来源 |
| 平台用户采集器的 location 解析 | 在维表聚合 SQL 中处理，不改采集器逻辑 |
