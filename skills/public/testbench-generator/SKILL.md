---
name: testbench-generator
description: Use this skill when the user wants to validate NL2SQL query correctness, build evaluation benchmarks from query sets, evaluate NL2SQL accuracy with multi-dimensional scoring, run SQL test suites against a live database, optimize query pass rates through iterative analysis, or manage NL2SQL test datasets for quality assurance. Triggers on queries like "validate these SQL queries", "build a benchmark from the queries", "evaluate NL2SQL accuracy", "check if these queries pass", "run the test suite", "optimize the pass rate", "measure SQL correctness", "test the generated queries", or when doing NL2SQL quality evaluation and testing.
---

# testbench-generator

自包含的 NL2SQL 测试集构建工具。内置 CSSD 消毒供应中心 10 个业务域的语义层数据（`schema.json`），支持验证 → 基准构建 → 评测 → 自优化完整流程，目标通过率 ≥90%。

## 目录结构

```
skills/public/testbench-generator/
├── SKILL.md                    # 本文件
├── scripts/
│   └── testbench-gen           # 主 CLI 工具
├── data/
│   ├── schema.json            # 语义层（10域 + 37表 + 列元数据）
│   ├── queries/               # 离线测试集（10个域 × 124条，100% PASS）
│   ├── benchmark_eval.json    # 评测集（87条）
│   └── few_shot_pool.json     # Few-shot池（37条，620变体）
├── references/
│   ├── field_dictionary.json  # 字段含义字典 + 常见错误对照
│   └── query_type_templates.md # 8种查询类型 prompt 模板
└── optimize_log/              # 自优化迭代日志输出目录
```

## 前置依赖

```bash
pip install pymssql         # 数据库连接
export NL2SQL_DB_HOST="192.168.131.11"   # 默认已有值，按需修改
export NL2SQL_DB_USER="sa"
export NL2SQL_DB_PASSWORD="your_password"
```

也可通过环境变量覆盖全部连接参数：`NL2SQL_DB_HOST`、`NL2SQL_DB_PORT`、`NL2SQL_DB_NAME`、`NL2SQL_DB_USER`、`NL2SQL_DB_PASSWORD`。

## CLI 命令

### `testbench-gen validate <path>`

批量 SQL 验证。支持单个文件或目录。

```bash
# 验证单个域的查询
python scripts/testbench-gen validate data/queries/recycle_records.json

# 验证全部域
python scripts/testbench-gen validate data/queries/

# 输出报告
python scripts/testbench-gen validate data/queries/ -o report.json
```

验证内容：MySQL 语法检出、业务默认条件缺失检查、字段存在性检查、数据库执行验证。

### `testbench-gen evaluate <benchmark>`

三粒度评测：Execution Accuracy + Structured Score + 按域统计。

```bash
python scripts/testbench-gen evaluate data/benchmark_eval.json
python scripts/testbench-gen evaluate data/benchmark_eval.json -o eval_result.json
```

六维结构化评分：
- 语法合规 (10%)
- 选表正确性 (20%)
- JOIN正确性 (20%)
- 条件完整性 (25%)
- 聚合/排序正确性 (15%)
- 字段选取 (10%)

### `testbench-gen build-benchmark <queries-dir>`

将查询文件按 70/30 拆分为评测集和 few-shot 池（保证域和类型覆盖）。

```bash
python scripts/testbench-gen build-benchmark data/queries -o data/
```

### `testbench-gen optimize <benchmark>`

自优化循环。迭代评估→分析→报告，直至达到目标通过率。

```bash
python scripts/testbench-gen optimize data/benchmark_eval.json --target 90.0
python scripts/testbench-gen optimize data/benchmark_eval.json --target 95.0 --max-iterations 3
```

## 完整工作流程

### Phase 1: 准备查询

使用 `nl2sql` skill 探索数据库并生成领域上下文，然后使用 LLM 根据 `references/query_type_templates.md` 和 `references/field_dictionary.json` 生成 NL2SQL 查询对。

### Phase 2: 验证

```bash
python scripts/testbench-gen validate data/queries/
```

确保所有 SQL 执行通过。

### Phase 3: 构建基准

```bash
python scripts/testbench-gen build-benchmark data/queries/ -o data/
```

### Phase 4: 评测

```bash
python scripts/testbench-gen evaluate data/benchmark_eval.json -o eval_result.json
```

### Phase 5: 自优化

```bash
python scripts/testbench-gen optimize data/benchmark_eval.json --target 90.0
```

## 约束规则

1. **字段存在性**: SQL 中引用的每个 `TABLE.Column` 必须在 schema.json 中存在
2. **业务默认值**: 每表添加 `IsDelete=0`、`Flag=0`、`HospitalID='HS0001'`
3. **SQL Server 语法**: 禁用 `DATE_FORMAT`、`GROUP_CONCAT`、`LIMIT`
4. **时间范围对齐**: NL 中的时间范围必须与 SQL 完全匹配
5. **动态日期**: 用 `GETDATE()` 而非硬编码参考日期

## 离线数据

工具自带 124 条已生成并验证通过的查询（10 域全覆盖）：

| 域 | 条数 | 变体 |
|------|------|------|
| recycle_records | 13 | 65 |
| wash_monitoring | 13 | 65 |
| package_pipeline_status | 16 | 80 |
| packaging_records | 12 | 60 |
| sterilization_management | 13 | 65 |
| application_requests | 12 | 60 |
| distribution_inventory | 13 | 65 |
| loaner_instruments | 10 | 50 |
| package_item_details | 13 | 65 |
| organization_staff | 9 | 45 |
| **合计** | **124** | **620** |

当前评测通过率：**100%**（87/87，全部域 PASS）
