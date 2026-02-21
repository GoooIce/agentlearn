---
name: code-description-format
description: 定义源代码描述的标准格式，用于从 Rust 代码提取结构化描述
triggers:
  - "代码描述"
  - "code description"
  - "提取代码"
  - "源代码分析"
---

# 源代码描述格式规范

## 概述

源代码描述是 Rust 代码的自然语言表示，用于让 Agent 在不接触原始代码的情况下重新实现功能。

## 标准格式

每个代码描述文件（`.code-desc.md`）必须包含以下部分：

```markdown
## 模块：[模块名称]

### 概述
[一句话描述模块的功能和用途]

### 类型定义

#### [类型名称]

**描述：** [类型的用途]

**泛型参数：**
- `T`: [参数说明和约束]

**字段：**（如果是结构体）
- `field_name`: [字段用途]

### 公共 API

#### [函数名]([参数]) -> [返回类型]

**描述：** [函数用途]

**参数：**
- `param`: [参数说明]

**返回：**
- [返回值说明]

**行为：**
- [执行时的具体行为]
- [边界情况处理]

---

[重复每个公共 API]

### 依赖

**外部 crate：**
- crate-name: [用途说明]

**内部模块：**
- module/path: [依赖关系]

### 约束条件

- [类型约束]
- [不变量]
- [使用前提条件]

### 性能特性

- [时间复杂度，如果重要]
- [空间复杂度，如果重要]
- [并发特性]
```

## 各部分说明

### 概述

- 模块的整体目的
- 主要解决的问题
- 与其他模块的关系

### 类型定义

对于每个公开类型，需要描述：

1. **用途**：这个类型存在的目的
2. **泛型参数**：每个泛型参数的含义和约束
3. **字段**（结构体）：每个字段的用途
4. **变体**（枚举）：每个变体的含义

### 公共 API

对于每个公开函数/方法，需要包含：

1. **描述**：函数的目的和用途
2. **参数**：每个参数的语义和约束
3. **返回值**：返回值的含义，包括各种情况
4. **行为**：执行时的具体行为，包括边界情况
5. **错误**：可能产生的错误及其原因

### 依赖

明确列出：
- 需要的外部 crate 和用途
- 依赖的内部模块
- 版本要求（如果有特殊要求）

### 约束条件

描述：
- trait bound 的含义
- 类型不变量
- 使用前提条件

## 与测试描述的区别

| 维度 | 测试描述 (test-enhancer) | 代码描述 (crate-enhancer) |
|------|-------------------------|--------------------------|
| 目标 | 验证行为 | 实现功能 |
| 范围 | 单个测试 | 整个模块/crate |
| 详细度 | 测试步骤 | API 语义 |
| 依赖 | 框架信息 | crate 依赖 |

## 示例

### 输入代码

```rust
use std::future::Future;
use std::pin::Pin;

pub trait AsyncTask {
    type Output;

    fn execute(self) -> Pin<Box<dyn Future<Output = Self::Output> + Send>>;
}

pub struct TaskRunner {
    max_concurrent: usize,
}

impl TaskRunner {
    pub fn new(max_concurrent: usize) -> Self {
        Self { max_concurrent }
    }

    pub async fn run<T: AsyncTask + Send + 'static>(
        &self,
        tasks: Vec<T>,
    ) -> Vec<T::Output> {
        // 实现细节...
    }
}
```

### 输出描述

```markdown
## 模块：async_task

### 概述
提供异步任务执行框架，支持并发限制的任务调度。

### 类型定义

#### AsyncTask

**描述：** 异步任务的 trait 定义

**关联类型：**
- `Output`: 任务执行完成后的输出类型

**必须实现：**
- `execute(self)`: 返回一个可 Send 的 Future

#### TaskRunner

**描述：** 任务运行器，管理并发任务执行

**字段：**
- `max_concurrent`: 最大并发任务数

### 公共 API

#### new(max_concurrent: usize) -> Self

**描述：** 创建新的任务运行器

**参数：**
- `max_concurrent`: 允许同时运行的最大任务数

**返回：** 新创建的 TaskRunner 实例

**约束：**
- `max_concurrent` 应该大于 0

---

#### run<T>(&self, tasks: Vec<T>) -> Vec<T::Output>

**描述：** 并发执行一组任务

**参数：**
- `tasks`: 要执行的任务列表

**返回：** 所有任务的输出结果，顺序与输入对应

**行为：**
- 同时运行的任务数不超过 `max_concurrent`
- 等待所有任务完成后返回
- 保持输出顺序与输入顺序一致

**泛型约束：**
- `T`: 必须实现 `AsyncTask` + `Send` + `'static`

### 依赖

**标准库：**
- std::future::Future
- std::pin::Pin

### 约束条件

- 任务必须实现 `Send` 以支持跨线程
- 输出类型必须可以在线程间传递
- 任务执行期间 runner 必须存活

### 性能特性

- 并发数受 `max_concurrent` 限制
- 内存使用与任务数量相关
- 使用工作窃取调度
```

## 质量检查清单

- [ ] 模块概述清晰
- [ ] 所有公开类型都有描述
- [ ] 所有公开 API 都有文档
- [ ] 泛型约束完整
- [ ] 依赖关系明确
- [ ] 约束条件清晰
- [ ] 性能特性（如重要）已说明
