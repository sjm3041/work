# 物理常量与公式知识图谱 — Neo4j CSV导入方案

## 概述

本数据集包含物理常量和公式的完整知识图谱，以CSV格式导出，可直接导入Neo4j图数据库。

| 文件 | 行数 | 内容 |
|------|------|------|
| `physics_nodes.csv` | 240 (含表头) | 含 103 个常量 + 122 个公式 + 14 个子领域 (Subfield) |
| `physics_relationships.csv` | 325 (含表头) | 9 种关系类型, 324 条关系边 |

## 数据来源

- **CODATA 2022 推荐值** — NIST SP 959, Rev. Mod. Phys. 97, 025002 (2025)
- **Wikipedia** — 物理常数、公式页面
- **标准物理教科书** — 力学、热力学、电磁学、量子力学、相对论、粒子物理、宇宙学

## Schema设计

### 节点标签 (Node Labels)

| 标签 | 解释 | 主要属性 |
|------|------|----------|
| `:Constant` | 物理常数 | `symbol`, `numericValue`, `unit`, `uncertainty`, `isExact`, `subfield` |
| `:Formula` | 物理公式 | `name`, `latexNotation`, `description`, `subfield` |
| `:Subfield` | 物理分支 | `name`, `description` |

### 关系类型 (Relationship Types)

| 关系 | 起点→终点 | 语义 | 示例 |
|------|-----------|------|------|
| `APPEARS_IN` | Constant → Formula | 该常量出现在该公式中 | `c APPEARS_IN E=mc²` |
| `DEFINES` | Formula → Constant | 该公式定义了该常量 | `a₀ = 4πε₀ħ²/(m_e·e²) DEFINES a₀` |
| `DEFINED_BY` | Constant → Formula | 该常量通过该公式定义（反向） | `α DEFINED_BY α = e²/(4πε₀ħc)` |
| `DERIVED_FROM` | Constant → Constant | 该常量从另一个常量推导而来 | `ħ DERIVED_FROM h` |
| `DERIVES_FROM` | Formula → Formula | 该公式从另一公式推导 | `E²=(pc)²+(mc²)² DERIVES_FROM E=mc²` |
| `PART_OF` | Formula → Formula | 该公式是更大框架的一部分 | 麦克斯韦方程组各方程 PART_OF 麦克斯韦方程组 |
| `BELONGS_TO` | Constant/Formula → Subfield | 属于哪个物理分支 | `H₀ BELONGS_TO Cosmology` |
| `RELATED_TO` | Constant ↔ Constant | 一般性关联 | `pc RELATED_TO ly` |

## Neo4j导入方法

### 方法一：使用neo4j-admin bulk import（新数据库）

```bash
neo4j-admin database import full \
  --nodes=Constant=physics_nodes.csv \
  --relationships=physics_relationships.csv \
  --trim-strings=true \
  --skip-duplicate-nodes=true \
  --high-io=true
```

注意：由于CSV中混合了多种节点标签，需要使用Cypher方式。

### 方法二：使用LOAD CSV Cypher命令（推荐，已有数据库）

```cypher
// 1. 创建常量节点
LOAD CSV WITH HEADERS FROM 'file:///physics_nodes.csv' AS row
WITH row WHERE row[':LABEL'] = 'Constant'
CREATE (c:Constant {
  id: row[':ID'],
  name: row.name,
  symbol: row.symbol,
  value: toFloat(row.numericValue),
  unit: row.unit,
  uncertainty: row.uncertainty,
  isExact: row.isExact = 'true',
  subfield: row.subfield,
  description: row.description,
  wikipediaUrl: row.wikipediaUrl,
  latexNotation: row.latexNotation
});

// 2. 创建公式节点
LOAD CSV WITH HEADERS FROM 'file:///physics_nodes.csv' AS row
WITH row WHERE row[':LABEL'] = 'Formula'
CREATE (f:Formula {
  id: row[':ID'],
  name: row.name,
  latex: row.latexNotation,
  description: row.description,
  subfield: row.subfield,
  wikipediaUrl: row.wikipediaUrl
});

// 3. 创建子领域节点
LOAD CSV WITH HEADERS FROM 'file:///physics_nodes.csv' AS row
WITH row WHERE row[':LABEL'] = 'Subfield'
CREATE (s:Subfield {
  id: row[':ID'],
  name: row.name,
  description: row.description
});

// 4. 创建关系索引
CREATE INDEX constant_id FOR (c:Constant) ON (c.id);
CREATE INDEX formula_id FOR (f:Formula) ON (f.id);
CREATE INDEX subfield_id FOR (s:Subfield) ON (s.id);

// 5. 导入关系
LOAD CSV WITH HEADERS FROM 'file:///physics_relationships.csv' AS row
MATCH (start {id: row[':START_ID']})
MATCH (end {id: row[':END_ID']})
CALL apoc.create.relationship(start, row[':TYPE'], {
  description: row.description,
  derivationPath: row.derivationPath
}, end)
YIELD rel
RETURN count(rel);
```

### 方法三：使用APOC + 批量处理（大数据量推荐）

```cypher
// 使用apoc.periodic.iterate分批处理
CALL apoc.periodic.iterate(
  "LOAD CSV WITH HEADERS FROM 'file:///physics_nodes.csv' AS row RETURN row",
  "WITH row WHERE row[':LABEL'] = 'Constant'
   CREATE (c:Constant {
     id: row[':ID'],
     name: row.name,
     symbol: row.symbol,
     value: toFloat(row.numericValue),
     unit: row.unit,
     uncertainty: row.uncertainty,
     isExact: row.isExact = 'true',
     subfield: row.subfield,
     description: row.description,
     wikipediaUrl: row.wikipediaUrl,
     latexNotation: row.latexNotation
   })",
  {batchSize: 100, parallel: true}
);
```

## 示例查询 (Sample Queries)

### Q1: 哪些常量出现在 E=mc² 中？
```cypher
MATCH (c:Constant)-[:APPEARS_IN]->(f:Formula {name: 'Mass-Energy Equivalence'})
RETURN c.name, c.symbol, c.value, c.unit
```

### Q2: 某个常量定义了哪些其他常量？
```cypher
MATCH (c:Constant {symbol: 'ħ'})-[:DERIVED_FROM]->(derived:Constant)
RETURN derived.symbol, derived.name, derived.value
```

### Q3: 从7个SI定义常量出发，能推导出哪些其他常量？
```cypher
MATCH (si:Constant {isExact: true})
MATCH path = (si)-[:DERIVED_FROM|DEFINES|RELATED_TO*1..4]->(other:Constant)
WHERE other.isExact = false
RETURN si.symbol, other.symbol, length(path) as hops
ORDER BY hops
```

### Q4: 整个推导链可视化（从 h 出发）
```cypher
MATCH path = (h:Constant {symbol: 'h'})-[:DERIVED_FROM|DEFINES*1..5]->(derived:Constant)
RETURN path
```

### Q5: 某个子领域的所有常量和公式
```cypher
MATCH (entity)-[:BELONGS_TO]->(s:Subfield {name: 'Quantum Mechanics'})
RETURN labels(entity) as Type, entity.name, entity.symbol
```

### Q6: 最短推导路径（如从 SI常量到 R_y）
```cypher
MATCH path = shortestPath(
  (start:Constant {symbol: 'c'})-[:DERIVED_FROM|APPEARS_IN|DEFINES*]-(end:Constant {symbol: 'R_y'})
)
RETURN path
```

### Q7: 公式与常量的网络（生成度中心性分析）
```cypher
MATCH (c:Constant)-[r:APPEARS_IN]->(f:Formula)
RETURN c.symbol, count(r) as formulaCount
ORDER BY formulaCount DESC
```

### Q8: 知识图谱统计
```cypher
MATCH (n) RETURN labels(n) as Type, count(*) as Count
UNION ALL
MATCH ()-[r]->() RETURN type(r) as Type, count(*) as Count
```

## 常量推导层级

```
第一层 (SI定义常量, exact, uncertainty=0):
  Δν_Cs, c, h, e, k, N_A, K_cd

第二层 (从SI常量直接推导, exact):
  ħ = h/(2π)
  R = N_A·k
  F = N_A·e
  ε₀ = e²/(2αhc)  (需α)
  K_J = 2e/h
  R_K = h/e²
  Φ₀ = h/(2e)

第三层 (需已知α, G等):
  a₀, R∞, Ry, Eh, λ_C, r_e, μ_B, μ_N
  σ_SB, c₁, c₂, b_Wien
  m_P, l_P, t_P, E_P, T_P
  ε₀, μ₀, Z₀

第四层 (观测与复合常量):
  H₀, Ω_m, Ω_Λ, σ₈, n_s
  m_W, m_Z, m_H, m_t, sin²θ_W
  Λ, ρ_crit, T_CMB
  M_☉, R_☉, L_☉, AU, pc
```

## 关系统计

| 关系类型 | 数量 | 说明 |
|----------|------|------|
| APPEARS_IN | 185 | 常量出现在公式中 |
| BELONGS_TO | 27 | 实体所属子领域 |
| DERIVED_FROM | 49 | 常量间推导关系 |
| DEFINES | 31 | 公式定义常量 |
| DERIVES_FROM | 11 | 公式间推导 |
| PART_OF | 4 | 公式属于更大框架 |
| RELATED_TO | 15 | 一般关联 |
| DEFINED_BY | 2 | 常量的定义公式 |

## 与现有工作的关系

本数据集受 arXiv:2508.05724 启发，但做了以下扩展和不同：
- 该工作收集了400个公式和244个概念（共644节点, 12018边）
- 本数据更侧重于**常量-公式的推导关系网络**
- 包含CODATA 2022最新精确值
- 涵盖粒子物理和宇宙学参数，这是该工作中缺失的
