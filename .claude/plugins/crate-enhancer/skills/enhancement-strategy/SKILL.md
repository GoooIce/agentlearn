---
name: enhancement-strategy
description: 决定何时生成 Hook vs Skill 的策略指南
triggers:
  - "增强策略"
  - "hook or skill"
  - "生成增强"
---

# 增强策略决策指南

## 概述

根据差异分析结果，决定生成 Hook 还是 Skill 来增强 Agent 能力。

## 决策原则

### 何时生成 Hook

Hook 适用于**具体的、可检测的、高频的错误模式**：

1. **语法/类型细节**
   - 忘记生命周期注解
   - 缺少 trait bound
   - 类型转换错误

2. **API 使用细节**
   - 函数名拼写错误
   - 参数顺序错误
   - 缺少 `?` 或 `.await`

3. **常见陷阱**
   - 典型的 Rust 陷阱
   - 容易忽略的细节

**Hook 特点：**
- 触发条件明确
- 建议具体
- 即时生效

### 何时生成 Skill

Skill 适用于**概念性的、需要理解的、复杂的知识领域**：

1. **设计模式**
   - 错误处理策略
   - 所有权模式
   - 并发模式

2. **概念混淆**
   - 生命周期概念
   - trait 对象 vs 泛型
   - 同步 vs 异步

3. **最佳实践**
   - API 设计原则
   - 性能优化策略
   - 安全编码实践

**Skill 特点：**
- 知识体系完整
- 包含示例和解释
- 需要学习理解

## 决策树

```
差异类型分析
    │
    ├─ 是编译错误吗？
    │   ├─ 语法/类型细节 → Hook
    │   ├─ Trait bound 缺失 → Hook
    │   └─ 概念理解错误 → Skill
    │
    ├─ 是所有权问题吗？
    │   ├─ 引用 vs 所有权选择 → Skill
    │   └─ 生命周期注解 → Hook
    │
    ├─ 是错误处理问题吗？
    │   ├─ 忘记 ? → Hook
    │   └─ 错误处理策略 → Skill
    │
    ├─ 是异步问题吗？
    │   ├─ 忘记 .await → Hook
    │   └─ 异步模式选择 → Skill
    │
    └─ 是模式问题吗？
        ├─ 惯用法偏差 → Skill
        └─ 设计选择 → Skill
```

## Rust 特有决策示例

### 示例 1：生命周期注解

**差异：** Agent 缺少必要的生命周期参数

```rust
// 原始
fn get<'a>(&'a self) -> &'a str

// Agent
fn get(&self) -> &str  // 可能在复杂场景失败
```

**决策：** Hook
- 触发条件：返回引用但参数有多个生命周期
- 原因：具体的语法提醒

### 示例 2：所有权语义

**差异：** Agent 使用了不同的所有权模式

```rust
// 原始：借用语义
fn process(data: &[u8]) -> Vec<u8>

// Agent：所有权语义
fn process(data: Vec<u8>) -> Vec<u8>
```

**决策：** Skill
- 主题：所有权语义选择
- 原因：需要理解不同场景的权衡

### 示例 3：错误处理策略

**差异：** Agent 使用 panic 而不是 Result

```rust
// 原始
fn parse(s: &str) -> Result<Data, Error>

// Agent
fn parse(s: &str) -> Data  // 可能 panic
```

**决策：** Skill
- 主题：错误处理策略
- 原因：需要理解何时使用 Result vs panic

### 示例 4：忘记 .await

**差异：** Agent 调用 async 函数但忘记 await

```rust
// 原始
let result = async_fn().await;

// Agent
let result = async_fn();  // Future 未执行
```

**决策：** Hook
- 触发条件：调用 async 函数后没有 await
- 原因：具体的语法提醒

## 生成模板

### Hook 模板

```yaml
---
name: rust-{主题}-{问题}
trigger: "{触发条件}"
---

# {标题}

## 触发条件
{描述何时触发}

## 常见错误
{描述错误模式}

## 正确做法

```rust
// 错误
{错误代码}

// 正确
{正确代码}
```

## 说明
{简要解释}
```

### Skill 模板

```yaml
---
name: rust-{主题}
description: "{简短描述}"
triggers:
  - "{关键词1}"
  - "{关键词2}"
---

# {标题}

## 概述
{详细介绍}

## 核心概念
{解释关键概念}

## 模式指南

### 模式 1：{名称}
{描述、示例、适用场景}

### 模式 2：{名称}
{描述、示例、适用场景}

## 常见错误
{列出典型错误}

## 最佳实践
{总结推荐做法}
```

## 质量检查

### Hook 检查
- [ ] 触发条件清晰可检测
- [ ] 建议具体可行
- [ ] 示例代码正确
- [ ] 不过于泛化

### Skill 检查
- [ ] 知识完整自洽
- [ ] 示例丰富多样
- [ ] 层次结构清晰
- [ ] 可作为参考文档
