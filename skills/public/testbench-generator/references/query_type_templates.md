# Query Type Prompt Templates

## list（列表查询）

适合：
- 用户想知道"有哪些"、"列出"、"查一下"
- 带排序、TOP LIMIT、时间范围
- 带业务默认条件

Prompt 骨架：
```
生成 N 条列表查询。
每条应包含：
- 1~2 个 WHERE 条件（时间范围 + 业务限制）
- ORDER BY（通常时间倒序）
- TOP N（适度限制条数）
- 返回字段：标识 + 名称 + 业务关键字段
```

## detail（详情查询）

适合：
- 用户查"某个单据/包的详细信息"
- 按 ID/条码/PackageID 精确匹配
- 有时需要关联一张 Content 表获取明细

Prompt 骨架：
```
生成 N 条详情查询。
每条应包含：
- WHERE 精确条件：ID = xxx 或 PackageBarCode = 'xxx'
- 如需要明细内容，JOIN 对应的 Content 表
- 返回字段：所有关键信息字段
```

## count（计数统计）

适合：
- "多少个"、"多少条"、"共有"
- COUNT(*) + 条件
- 可以按时间/科室/类型分组

Prompt 骨架：
```
生成 N 条计数查询。
每条应包含：
- COUNT(*) 或 COUNT(DISTINCT col)
- 1~2 个 WHERE 条件
- 如按维度统计，加 GROUP BY + ORDER BY
```

## aggregation（聚合统计）

适合：
- "统计"、"汇总"、"每个科室/设备/类型的..."
- SUM/AVG/MAX/MIN + GROUP BY
- 带聚合结果排序

Prompt 骨架：
```
生成 N 条聚合查询。
每条应包含：
- 聚合函数：SUM/COUNT/AVG/MAX/MIN
- GROUP BY 分组
- ORDER BY 聚合结果排序
- HAVING 可选（过滤聚合后结果）
```

## status_query（状态查询）

适合：
- "哪些在...状态"、"还没完成"、"已完成的"
- 按业务状态字段过滤（WashFlag, SterilizerFlag, WorkPhase 等）

Prompt 骨架：
```
生成 N 条状态查询。
每条应包含：
- WHERE 条件包含状态字段（如 WashFlag=0, WorkPhase=270 等）
- 业务默认条件
- 有时需要 JOIN 状态码表（如 T_Base_WorkPhase）来获取状态名称
```

## expiry_check（效期检查）

适合：
- "快要过期"、"快到期"、"还剩多久"
- ExpiryDate + GETDATE() 比对
- DATEDIFF 计算剩余天数

Prompt 骨架：
```
生成 N 条效期检查。
每条应包含：
- 较验条件：ExpiryDate >= GETDATE() AND ExpiryDate <= DATEADD(DAY, N, GETDATE())
- DATEDIFF 计算剩余天数
- 按过期时间从近到远排序
```

## search（模糊搜索）

适合：
- "查一下包含...的"、"模糊搜索..."
- LIKE/NVARCHAR 模糊匹配
- 中文名称/条码/拼音码搜索

Prompt 骨架：
```
生成 N 条模糊搜索。
每条应包含：
- WHERE field LIKE '%keyword%'
- TOP N 限制结果
- 搜索字段通常是 PackageName, ItemName 等文本字段
- 拼音码辅助搜索（PYM, WBM 字段）
```

## cross_domain（跨域查询）

适合：
- "从...到...的全流程"、"关联查询"
- 3+ 表 JOIN，涉及不同业务域
- 需要跨 preferred_join_paths

Prompt 骨架：
```
生成 N 条跨域查询。
每条应包含：
- 3 张以上表 JOIN
- 完整的 JOIN 条件链
- 每条必须标注使用了哪些域
- 跨域时允许使用非 preferred 的 JOIN 路径，但必须合理
```
