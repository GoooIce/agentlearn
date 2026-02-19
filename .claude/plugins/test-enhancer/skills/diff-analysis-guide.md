---
name: diff-analysis-guide
description: 指导如何分析原始实现与 Agent 实现之间的差异
triggers:
  - "差异分析"
  - "diff analysis"
  - "比对代码"
---

# 差异分析指南

## 概述

差异分析是 Test Enhancer 的核心步骤，目标是识别 Agent 实现与原始代码之间的差距，并确定差距的根本原因。

## 分析维度

### 1. 编译层面

| 差异类型 | 表现 | 严重度 |
|---------|------|--------|
| 语法错误 | 代码无法编译 | 严重 |
| 类型错误 | 类型不匹配 | 严重 |
| 依赖缺失 | 找不到模块/函数 | 中等 |
| API 签名错误 | 参数/返回值不匹配 | 中等 |

### 2. 运行时层面

| 差异类型 | 表现 | 严重度 |
|---------|------|--------|
| 运行时错误 | panic/exception | 严重 |
| 逻辑错误 | 结果不正确 | 严重 |
| 性能问题 | 响应过慢 | 低 |
| 资源泄漏 | 内存/连接未释放 | 中等 |

### 3. 模式层面

| 差异类型 | 表现 | 严重度 |
|---------|------|--------|
| 架构偏差 | 使用了不同的设计模式 | 中等 |
| 习惯用法错误 | 不符合框架惯用法 | 中等 |
| 过度设计 | 实现过于复杂 | 低 |
| 欠缺设计 | 缺少必要的抽象 | 中等 |

## 分析流程

```
1. 运行 Agent 实现的测试
   ↓
2. 记录测试结果（通过/失败/错误）
   ↓
3. 如果失败，分析失败原因
   ↓
4. 比对代码差异
   ↓
5. 归类差异类型
   ↓
6. 确定根本原因
```

## 差异分类算法

```python
def classify_diff(original, agent_impl, test_result):
    if test_result == "compile_error":
        if is_syntax_error(agent_impl):
            return "语法问题", "hook"
        elif is_type_error(agent_impl):
            return "类型问题", "hook"
        elif is_missing_import(agent_impl):
            return "依赖缺失", "hook"

    elif test_result == "runtime_error":
        if is_api_misuse(original, agent_impl):
            return "API 使用错误", "hook"
        elif is_logic_error(original, agent_impl):
            return "逻辑错误", "skill"

    elif test_result == "pass":
        if is_idiomatic_difference(original, agent_impl):
            return "风格差异", "skill"
        else:
            return "无明显差异", None

    return "未知问题", "skill"
```

## 常见差异模式

### 模式 1：API 名称混淆

**原始代码：**
```rust
let mutex = tokio::sync::Mutex::new(0);
```

**Agent 实现：**
```rust
let mutex = std::sync::Mutex::new(0);
```

**分析：** Agent 混淆了同步和异步 Mutex
**归类：** API 使用错误 → Hook

### 模式 2：异步模式误解

**原始代码：**
```rust
tokio::spawn(async move {
    let mut guard = mutex.lock().await;
    *guard += 1;
});
```

**Agent 实现：**
```rust
tokio::spawn(async move {
    let mut guard = mutex.lock();  // 缺少 .await
    *guard += 1;
});
```

**分析：** Agent 忘记 await 异步操作
**归类：** 概念理解问题 → Skill

### 模式 3：过度设计

**原始代码：**
```rust
let counter = Arc::new(AtomicU32::new(0));
```

**Agent 实现：**
```rust
let counter = Arc::new(Mutex::new(RefCell::new(Box::new(0))));
```

**分析：** Agent 过度包装类型
**归类：** 设计偏差 → Skill

## 分析报告格式

```json
{
  "test_name": "test_concurrent_mutex",
  "test_result": "fail",
  "diffs": [
    {
      "location": "line 15",
      "original": "tokio::sync::Mutex",
      "agent_impl": "std::sync::Mutex",
      "category": "API 使用错误",
      "root_cause": "混淆同步和异步 Mutex",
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
