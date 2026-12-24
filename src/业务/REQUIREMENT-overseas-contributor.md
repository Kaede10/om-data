# 社区贡献者国家标记与海外贡献者查询

## 一、需求背景

当前系统已采集并聚合了各社区贡献者的 PR、Issue、Comment、Commit 等贡献数据，并按 D0/D1/D2 进行开发者分级，但缺少贡献者的国家/地区维度。无法回答"社区有哪些海外贡献者"、"海外贡献者分别属于哪个国家"、"各社区海外 D2 开发者有多少人"等问题。

数据库已接入 Wren AI 智能问数，用户（运营、社区经理）主要通过自然语言提问获取数据，需要表结构和字段语义能支撑 AI 自动生成正确的 SQL。

## 二、需求目标

1. **标记贡献者国家**：为每个社区贡献者标记 country（国家/地区）字段
2. **查询海外贡献者**：支持按社区、按时间段、按开发者等级（D0/D1/D2）、按企业、按仓库等维度查询海外贡献者人数和列表
3. **支撑 Wren AI 智能问数**：country 字段需融入现有的各级贡献聚合表，AI 可直接查询，无需复杂 JOIN

## 三、数据来源与优先级

### 3.1 企业 country

企业 country 有两个数据来源，需同时配置：

**来源 A（主要）：`company.yaml`（上游企业配置）→ `fact_upstream_company`**

om-data 仓 `src/upstream/company.yaml`，覆盖企业域名和别名（约 269 条），是主要企业数据来源：

```yaml
companies:
  - company_name: Huawei
    country: China             # 新增
    domains: ["huawei.com"]
    aliases: ["huawei", "Huawei"]
```

**来源 B（补充）：`company_name.yaml`（企业中英文字典）→ `dim_company_info`**

om-data 仓 `src/company_name.yaml`，覆盖企业中英文和别名（约 100 条），作为补充：

```yaml
companies:
  - company_cn: 华为技术有限公司
    company_en: Huawei Technologies Co., Ltd.
    country: China              # 新增
    aliases: [huawei, 华为]
```

属于该企业的用户，其 country 取企业对应的 country。两个来源覆盖全局所有社区。

### 3.2 用户 country

在 `user_data.yaml`（各社区 `user_data.yaml`）中为用户新增 `country` 字段：

```yaml
users:
  - gitee_id: "xxx"
    country: "USA"              # 新增，优先级高于企业 country
    companies:
      - company_name: "Google"
        end_date: "2025-12-31"
```

用户自带的 country **优先级高于**企业映射的 country。

### 3.3 平台用户 location

通过 GitHub/Gitee/GitCode 的 user/info 接口，可获取用户在平台 profile 中填写的 `location` 字段（如 "San Francisco, CA"、"Beijing, China"、"Berlin"）。

该字段目前未采集，需在 `fact_{community}_user` 表中新增 `location` 列，并在平台用户采集器中解析入库。通过 location 可推断用户所在国家。

**置信度最低**：location 为用户自由填写，格式不统一、可能过时、可能为空，仅作为前两种来源都识别不到时的兜底补充。

### 3.4 优先级规则

```
country = COALESCE(
    用户 yaml 自带 country,              # 最高优先级（人工维护，准确）
    企业 country,                        # 通过企业名匹配 dim_company_info / fact_upstream_company
    平台用户 location 推断的 country,     # 置信度最低（自由填写，格式不统一）
    'unknown'                            # 兜底
)
```

### 3.5 识别不到的用户

未在 yaml 中登记、所属企业不在企业配置中、且平台 profile 未填写 location 的用户，country 标记为 `unknown`。

## 四、功能场景

### 场景 1：查询某社区海外 D0/D1/D2 开发者人数和列表

> "vllm 社区有哪些海外 D2 开发者？"

基于 `dwm_{community}_contribute_user`（用户级 D0/D1/D2 首次贡献时间表），通过 country 字段筛选非中国用户。

### 场景 2：分时间段查询活跃海外贡献者及贡献量

> "2025 年 Q4 各社区海外贡献者提交了多少 PR？"

基于 `dws_{community}_contribute_user_daily`（日×用户贡献统计表），按日期范围 + country 筛选，聚合 PR/Issue/Comment/代码量等指标。

### 场景 3：按国家分组统计

> "海外贡献者分别属于哪些国家？各有多少人？"

对贡献聚合表按 country 分组统计人数和贡献量。

### 场景 4：分企业查询海外贡献者

> "哪些海外企业的开发者在 openEuler 贡献最多？"

基于 `dwm_{community}_contribute_user_company`（企业×用户 D0/D1/D2 表），按 country + company 分组统计。

### 场景 5：分仓库查询海外贡献者

> "vllm 哪个仓库的海外贡献者最多？"

基于 `dwm_{community}_contribute_user_repo`（仓库×用户 D0/D1/D2 表），通过 country 维表 JOIN 获取国家信息。

### 场景 6：时间段内海外 D0/D1/D2 活跃人数

> "上个月各社区海外 D1 活跃开发者有多少人？"

基于 `dwm_{community}_contribute_active_user_{day/week/month}`（活跃用户统计表），按日期 + country 筛选，统计 d0_count/d1_count/d2_count。

### 场景 7：Wren AI 自然语言问数

用户通过 Wren AI 用自然语言提问，AI 根据 country 字段自动生成 SQL。典型问题包括：

- "各社区海外开发者人数？"
- "vllm 社区海外 D2 开发者列表及所属企业"
- "2025 年 12 月海外贡献者按国家分组的 PR 数量"
- "openeuler 海外贡献者最多的仓库是哪些"

## 五、数据范围

### 5.1 覆盖用户范围

- **yaml 登记用户**：在 `user_data.yaml` 中配置的用户（含个人贡献者），通过用户自带 country 或所属企业获取 country
- **非 yaml 用户（有企业归属）**：通过 CLA、Authing 等渠道获取企业归属的用户，通过企业名匹配 `fact_upstream_company` / `dim_company_info` 获取 country
- **平台用户（有 location）**：未在 yaml/CLA 中登记但平台 profile 填写了 location 的用户，通过 location 推断 country（置信度低）
- **未登记用户**：以上来源均无法识别的用户，country 标记为 `unknown`

### 5.2 覆盖社区范围

所有已接入的社区（vllm、openeuler、openubmc、pytorch、triton、sgl、tilelang、verl、mindspore、opengauss 等）。

### 5.3 country 字段落点

country 字段需出现在以下表中，由聚合 SQL 在生成时自动 LEFT JOIN 维表带入：

| 表 | 粒度 | 用途 |
|---|---|---|
| `dim_{community}_user_country` | 用户×社区 | country 维表（单一数据源） |
| `fact_{community}_user` | 平台用户 | 新增 `location` 列，采集平台 profile 的 location（country 推断的原材料） |
| `dwm_{community}_contribute_user` | 用户级 D0/D1/D2 | 开发者列表查询 |
| `dws_{community}_contribute_user_daily` | 日×用户 | 时间段贡献量查询 |
| `dwm_{community}_contribute_user_company` | 企业×用户 | 分企业查询 |
| `dwm_{community}_contribute_active_user_{period}` | 日/周/月×维度 | 时间段活跃人数 |

### 5.4 不做的事

- **不建全局预聚合宽表**：不预先计算 `is_overseas`、`developer_level` 等字段，由 Wren AI 根据查询场景动态生成 SQL 条件
- **不修改 `dws_{community}_user_company` 的过滤逻辑**：个人贡献者的 country 通过维表独立保留，不依赖 `dws_user_company`
- **不做 location → country 的自动标准化**：location 为自由文本（如 "San Francisco, CA"），本期仅采集原始值，location → country 的推断逻辑在维表聚合 SQL 中处理，不做独立的标准化服务

## 六、约束与注意事项

1. **个人贡献者不被丢弃**：`user_company_by_yaml.sql` 中 `WHERE company <> '个人贡献者'` 的过滤会导致个人贡献者不出现在 `dws_user_company` 中。country 维表需独立于 `dws_user_company`，直接从 `fact_{community}_yaml_user` 全量取数（含个人贡献者）。

2. **跨社区一致性**：同一用户在不同社区的企业归属可能不同（ONEID 体系已支持按社区存储 companies），通过企业推导的 country 允许跨社区不一致。用户自带的 country 作为全局属性应保持一致。

3. **企业名匹配**：企业 country 通过两个来源匹配——`fact_upstream_company`（主要，约 269 条，企业英文简写名 + 域名/别名）和 `dim_company_info`（补充，约 100 条，中英文全称 + 别名）。两个来源的企业名命名体系不同，需分别匹配。未覆盖的企业其用户 country 回退到 location 推断或 `unknown`。

4. **location 置信度**：平台 profile 的 location 为用户自由填写，存在格式不统一（"China"/"Beijing, China"/"中国"/"PRC"）、可能过时、可能为空等问题。仅在前两种来源（用户 yaml、企业 country）都无法识别时使用，作为兜底补充。location → country 的推断需处理多种格式。

5. **country 取值规范**：企业配置中的 country 值建议使用统一的国家名称（如 `China`、`USA`、`Germany`），便于 AI 生成筛选条件。location 推断出的 country 需归一化到同一命名体系。具体取值规范在数据维护时约定，不在本期做标准化处理。
