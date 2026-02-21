---
name: diff-analysis-guide
description: 指导如何分析原始实现与 Agent 实现之间的差异
triggers:
  - "差异分析"
  - "diff analysis"
  - "比对代码"
  - "代码对比"
---

# 差异分析指南

## 概述

差异分析是 Crate Enhancer 的核心步骤，目标是识别 Agent 实现与原始代码之间的差距，并确定差距的根本原因。

## 分析维度

### 1. 编译层面

| 差异类型 | 表现 | 严重度 |
|---------|------|--------|
| 语法错误 | 代码无法编译 | 严重 |
| 类型错误 | 类型不匹配 | 严重 |
| Trait bound 缺失 | 泛型约束不满足 | 严重 |
| 生命周期错误 | 借用检查失败 | 严重 |
| 依赖缺失 | 找不到模块/crate | 中等 |

### 2. 语义层面

| 差异类型 | 表现 | 严重度 |
|---------|------|--------|
| API 签名错误 | 参数/返回值不匹配 | 严重 |
| 所有权问题 | 值被意外移动 | 严重 |
| 错误处理不当 | panic 或错误被忽略 | 中等 |
| 可变性错误 | &mut vs & 使用不当 | 中等 |

### 3. 模式层面

| 差异类型 | 表现 | 严重度 |
|---------|------|--------|
| 架构偏差 | 使用了不同的设计模式 | 中等 |
| 惯用法错误 | 不符合 Rust 惯用法 | 低 |
| 性能问题 | 效率低于预期 | 低 |
| 可读性问题 | 代码难以理解 | 低 |

## 分析流程

```
1. 编译 Agent 实现的代码
   ↓
2. 记录编译结果（通过/失败/警告）
   ↓
3. 如果失败，分析错误信息
   ↓
4. 比对代码差异
   ↓
5. 归类差异类型
   ↓
6. 确定根本原因
```

## Rust 特有差异模式

### 模式 1：生命周期注解错误

**原始代码：**
```rust
pub fn get<'a>(&'a self, key: &str) -> Option<&'a Value>
```

**Agent 实现：**
```rust
pub fn get(&self, key: &str) -> Option<&Value>
```

**分析：** 生命周期省略规则可能不适用
**归类：** 生命周期问题 → Hook 或 Skill

### 模式 2：Trait bound 缺失

**原始代码：**
```rust
impl<T: Clone + Send> Cache<T> {
    pub fn get(&self) -> T { ... }
}
```

**Agent 实现：**
```rust
impl<T> Cache<T> {
    pub fn get(&self) -> T { ... }  // 缺少 Clone 约束
}
```

**分析：** Agent 没有理解隐含的类型约束
**归类：** Trait bound 问题 → Hook

### 模式 3：错误处理模式

**原始代码：**
```rust
pub fn parse(s: &str) -> Result<Value, ParseError> {
    // ...
}
```

**Agent 实现：**
```rust
pub fn parse(s: &str) -> Value {
    // 直接返回，忽略错误
}
```

**分析：** Agent 忽略了错误处理
**归类：** 错误处理 → Skill

### 模式 4：所有权语义

**原始代码：**
```rust
pub fn process(data: &[u8]) -> Vec<u8> {
    data.to_vec()
}
```

**Agent 实现：**
```rust
pub fn process(data: Vec<u8>) -> Vec<u8> {
    data
}
```

**分析：** 所有权语义不同，影响调用方式
**归类：** API 设计 → Skill

### 模式 5：异步模式

**原始代码：**
```rust
pub async fn fetch(&self) -> Result<Data, Error> {
    let resp = self.client.get(&self.url).await?;
    Ok(resp.json().await?)
}
```

**Agent 实现：**
```rust
pub async fn fetch(&self) -> Result<Data, Error> {
    let resp = self.client.get(&self.url).await;  // 缺少 ?
    Ok(resp.json().await?)
}
```

**分析：** 忘记使用 `?` 传播错误
**归类：** 错误处理 → Hook

## 分析报告格式

```json
{
  "file": "src/cache.rs",
  "compile_result": "fail",
  "diffs": [
    {
      "location": "impl block, line 25",
      "original": "impl<K: Eq + Hash + Clone, V: Clone>",
      "agent_impl": "impl<K, V>",
      "category": "Trait bound 缺失",
      "root_cause": "不理解泛型约束的必要性",
      "enhancement_type": "hook"
    }
  ],
  "summary": {
    "total_diffs": 3,
    "hooks_needed": 2,
    "skills_needed": 1
  }
}
```

## 质量检查

- [ ] 所有编译错误都已分析
- [ ] 差异分类准确
- [ ] 根本原因识别合理
- [ ] 增强类型选择正确
