---
name: nl2sql
description: Use this skill when the user asks natural language questions about hospital CSSD (消毒供应中心) data that require querying a SQL Server database, such as "查一下1号清洗机的记录", "查一下XX器械的回收记录", "最近XX灭菌记录", "XX包的状态", "XX申领单的进度", or any Chinese-language question about 清洗/回收/灭菌/包装/发放/申领/借包/人员/科室 data. Also use when the user wants to explore database tables, describe columns, inspect table structures, get sample data, search for tables, list NL2SQL business domains, or get domain context for building SQL prompts. This skill provides schema.json with 10 CSSD domains (37 tables) and can connect to a live SQL Server database.
---

# nl2sql

自包含的 SQL Server 数据库 Schema 探索工具 + 语义层领域上下文。内置 CSSD 消毒供应中心 10 个业务域的语义层数据（`schema.json`）。

## 目录结构

```
skills/public/nl2sql/
├── SKILL.md                    # 本文件
├── scripts/
│   └── nl2sql-gen             # 主 CLI 工具
├── data/
│   └── schema.json            # 语义层（10域 + 37表 + 列元数据）
└── references/
    └── field_dictionary.json  # 字段含义字典 + 常见错误对照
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

### Schema 探索（连接实时数据库）

```bash
python scripts/nl2sql-gen tables                    # 列出所有表及行数
python scripts/nl2sql-gen describe T_Recycle_Items   # 列级详情
python scripts/nl2sql-gen schema T_Recycle_Items     # CREATE TABLE DDL
python scripts/nl2sql-gen inspect T_Recycle_Items    # 全表分析（列+索引+FK+DDL）
python scripts/nl2sql-gen sample T_Recycle_Items     # 表结构 + 采样数据
python scripts/nl2sql-gen query "SELECT TOP 10 * FROM T_Recycle_Items"  # 执行 SELECT
python scripts/nl2sql-gen search "recycle"           # 按关键词搜索表和字段
python scripts/nl2sql-gen fk T_Recycle_Items        # 外键关系
python scripts/nl2sql-gen indexes T_Recycle_Items   # 索引信息
python scripts/nl2sql-gen relations T_Table1 T_Table2  # JOIN 路径分析
python scripts/nl2sql-gen databases                  # 列出可访问数据库
```

### 语义层（从 schema.json 读取）

```bash
# 列出所有可用业务域
python scripts/nl2sql-gen list-domains

# 获取指定域的上下文信息（供 LLM 构建 prompt 使用）
python scripts/nl2sql-gen context recycle_records
```

输出包含：域描述、核心表、所有表结构（含 PK/字段类型）、preferred JOIN 路径、业务默认条件、字段业务含义。可直接粘贴到 LLM prompt 中使用。

### 完整探索流程

```bash
# Step 1: 查看有哪些域
python scripts/nl2sql-gen list-domains

# Step 2: 查看各表的基本信息
python scripts/nl2sql-gen tables

# Step 3: 深入探索感兴趣的表
python scripts/nl2sql-gen inspect T_Recycle_Items

# Step 4: 查看采样数据
python scripts/nl2sql-gen sample T_Recycle_Items

# Step 5: 获取域的 LLM 上下文
python scripts/nl2sql-gen context recycle_records
```

## 约束规则

1. **只允许 SELECT/WITH**: query 命令有安全检查，拒绝非 SELECT 语句
2. **SQL Server 语法**: 使用 SQL Server 原生语法（TOP、CONVERT、STRING_AGG）
3. **业务默认值**: 语义层中每表默认添加 `IsDelete=0`、`Flag=0`、`HospitalID='HS0001'`

## 离线数据

工具自带 CSSD 消毒供应中心完整的语义层数据（`data/schema.json`），10 域 × 37 表，无需数据库连接即可使用 list-domains 和 context 命令。
