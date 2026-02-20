# Test Enhancer 实现计划

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** 创建一个 Claude Code 插件，通过测试驱动的方式自动生成 hooks 和 skills 来增强 Agent 使用框架的准确率。

**Architecture:** 三阶段流水线架构 - Extractor Agent 提取测试描述 → Builder Agent 并行实现 → Analyzer Agent 分析差异并生成增强。插件作为完整 package 包含 agents、skills、commands。

**Tech Stack:** Claude Code Plugin System, Markdown, YAML, Task/Team API

---

## Task 1: 创建插件基础结构

**Files:**
- Create: `.claude/plugins/test-enhancer/plugin.json`

**Step 1: 创建插件目录**

```bash
mkdir -p .claude/plugins/test-enhancer/{agents,skills,commands,templates}
```

**Step 2: 创建 plugin.json**

```json
{
  "name": "test-enhancer",
  "version": "0.1.0",
  "description": "通过测试驱动的方式增强 Agent 使用框架的准确率",
  "author": "agentlearn",
  "commands": [
    {
      "name": "enhance",
      "description": "运行测试增强流程，生成 hooks 和 skills",
      "file": "commands/enhance.md"
    }
  ],
  "agents": [
    {
      "name": "test-extractor",
      "file": "agents/test-extractor.md"
    },
    {
      "name": "test-builder",
      "file": "agents/test-builder.md"
    },
    {
      "name": "diff-analyzer",
      "file": "agents/diff-analyzer.md"
    }
  ],
  "skills": [
    {
      "name": "test-description-format",
      "file": "skills/test-description-format.md"
    },
    {
      "name": "diff-analysis-guide",
      "file": "skills/diff-analysis-guide.md"
    },
    {
      "name": "enhancement-strategy",
      "file": "skills/enhancement-strategy.md"
    }
  ]
}
```

**Step 3: 验证结构**

```bash
ls -la .claude/plugins/test-enhancer/
```

Expected: 显示 plugin.json 和四个子目录

**Step 4: Commit**

```bash
git add .claude/plugins/test-enhancer/plugin.json
git commit -m "feat(test-enhancer): 初始化插件结构"
```

---

## Task 2: 创建测试描述格式 Skill

**Files:**
- Create: `.claude/plugins/test-enhancer/skills/test-description-format.md`

**Step 1: 创建 skill 文件**

```markdown
---
name: test-description-format
description: 定义测试描述的标准格式，用于从测试代码提取结构化描述
triggers:
  - "测试描述"
  - "test description"
  - "提取测试"
---

# 测试描述格式规范

## 概述

测试描述是测试代码的自然语言表示，用于让 Agent 在不接触原始代码的情况下重新实现测试。

## 标准格式

每个测试描述文件（`.test-desc.md`）必须包含以下部分：

```markdown
## 测试：[测试名称]

### 目标框架
- 框架名：[框架名称]
- 版本要求：[版本范围]
- 关键模块：[模块列表，逗号分隔]

### 测试意图
[一句话描述测试要验证什么]

### 前置条件
1. [条件1]
2. [条件2]
...

### 测试步骤
1. [步骤1]
2. [步骤2]
...

### 预期结果
- [结果1]
- [结果2]
...

### 边界情况
- [边界情况1]
- [边界情况2]
...
```

## 各部分说明

### 目标框架
- 必须明确指出涉及的框架和模块
- 帮助 Builder Agent 加载正确的知识

### 测试意图
- 核心目标，一句话概括
- 不包含实现细节

### 前置条件
- 测试运行前必须满足的条件
- 包括数据准备、依赖配置等

### 测试步骤
- 测试的具体操作流程
- 足够详细让 Agent 能实现
- 不暴露具体的 API 调用

### 预期结果
- 测试通过的判断标准
- 包括返回值、状态变化、副作用等

### 边界情况
- 需要特别处理的特殊情况
- 帮助 Agent 理解完整性

## 示例

```markdown
## 测试：test_concurrent_mutex_access

### 目标框架
- 框架名：tokio
- 版本要求：1.x
- 关键模块：tokio::sync::Mutex, tokio::task

### 测试意图
验证多个并发任务能够正确地共享和修改 Mutex 保护的值

### 前置条件
1. 创建一个共享的计数器，初始值为 0
2. 计数器需要在多个任务间共享

### 测试步骤
1. 启动 10 个并发任务
2. 每个任务获取锁，将计数器加 1
3. 等待所有任务完成
4. 读取最终计数器值

### 预期结果
- 最终计数器值应等于 10
- 所有操作应无死锁完成
- 每个任务的修改都应原子性地应用

### 边界情况
- 单任务场景（计数器应为 1）
- 空任务场景（计数器应保持 0）
- 大量任务场景（1000+ 任务）
```

## 质量检查清单

- [ ] 框架信息完整且准确
- [ ] 测试意图清晰无歧义
- [ ] 前置条件充分
- [ ] 步骤可执行
- [ ] 预期结果可验证
- [ ] 边界情况考虑周全
```

**Step 2: 验证文件**

```bash
cat .claude/plugins/test-enhancer/skills/test-description-format.md | head -20
```

Expected: 显示文件前 20 行

**Step 3: Commit**

```bash
git add .claude/plugins/test-enhancer/skills/test-description-format.md
git commit -m "feat(test-enhancer): 添加测试描述格式 skill"
```

---

## Task 3: 创建差异分析指南 Skill

**Files:**
- Create: `.claude/plugins/test-enhancer/skills/diff-analysis-guide.md`

**Step 1: 创建 skill 文件**

```markdown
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
```

**Step 2: Commit**

```bash
git add .claude/plugins/test-enhancer/skills/diff-analysis-guide.md
git commit -m "feat(test-enhancer): 添加差异分析指南 skill"
```

---

## Task 4: 创建增强策略 Skill

**Files:**
- Create: `.claude/plugins/test-enhancer/skills/enhancement-strategy.md`

**Step 1: 创建 skill 文件**

```markdown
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

1. **API 名称/签名错误**
   - 用错了函数名
   - 参数顺序错误
   - 参数类型错误

2. **依赖问题**
   - 忘记 import/use
   - 使用了错误的模块路径

3. **常见陷阱**
   - 典型的框架陷阱
   - 容易忽略的细节

**Hook 特点：**
- 触发条件明确
- 建议具体
- 即时生效

### 何时生成 Skill

Skill 适用于**概念性的、需要理解的、复杂的知识领域**：

1. **模式理解偏差**
   - 设计模式应用错误
   - 架构选择不当

2. **概念混淆**
   - 相似概念区分不清
   - 抽象层次理解错误

3. **最佳实践**
   - 框架惯用法
   - 性能优化策略

**Skill 特点：**
- 知识体系完整
- 包含示例和解释
- 需要学习理解

## 决策树

```
差异类型分析
    │
    ├─ 是编译错误吗？
    │   ├─ 是语法/类型错误 → Hook
    │   └─ 是概念理解错误 → Skill
    │
    ├─ 是 API 使用问题吗？
    │   ├─ 名称/参数错误 → Hook
    │   ├─ 选择错误（用错 API）→ Skill
    │   └─ 组合错误（API 配合）→ Skill
    │
    ├─ 是模式问题吗？
    │   ├─ 忘记某种模式 → Skill
    │   └─ 用错某种模式 → Skill
    │
    └─ 是依赖问题吗？
        ├─ 缺少 import → Hook
        └─ 不理解依赖关系 → Skill
```

## 生成模板

### Hook 模板

```yaml
---
name: {hook-name}
trigger: "{触发条件}"
condition: "{可选的额外条件}"
---

# {标题}

## 触发条件
{描述何时触发这个 hook}

## 问题说明
{简述常见错误}

## 正确做法
{正确的代码示例}

```{language}
{正确代码}
```

## 相关资源
- 文档链接
- 相关 skill
```

### Skill 模板

```yaml
---
name: {skill-name}
description: "{简短描述}"
triggers:
  - "{触发词1}"
  - "{触发词2}"
---

# {标题}

## 概述
{详细介绍这个主题}

## 核心概念
{解释关键概念}

## 模式指南

### 模式 1：{模式名称}
{描述、示例、适用场景}

### 模式 2：{模式名称}
{描述、示例、适用场景}

## 常见错误
{列出典型错误及修正方法}

## 最佳实践
{总结推荐做法}

## 参考
- 官方文档
- 相关资源
```

## 示例决策

### 示例 1：API 名称错误

**差异：** Agent 写了 `Mutex::new` 但应该是 `RwLock::new`

**决策：** Hook
- 触发条件：使用 Mutex 但场景更适合 RwLock
- 原因：具体的 API 选择建议

### 示例 2：异步模式错误

**差异：** Agent 在 async 函数中使用了阻塞调用

**决策：** Skill
- 主题：async/await 正确使用模式
- 原因：需要理解异步编程概念

### 示例 3：忘记 await

**差异：** Agent 调用了 async 函数但忘记 `.await`

**决策：** Hook
- 触发条件：调用 async 函数后没有 await
- 原因：具体的语法提醒

## 质量检查

生成的增强应该通过以下检查：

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
```

**Step 2: Commit**

```bash
git add .claude/plugins/test-enhancer/skills/enhancement-strategy.md
git commit -m "feat(test-enhancer): 添加增强策略 skill"
```

---

## Task 5: 创建 Test Extractor Agent

**Files:**
- Create: `.claude/plugins/test-enhancer/agents/test-extractor.md`

**Step 1: 创建 agent 文件**

```markdown
---
name: test-extractor
description: 将测试代码转换为结构化的自然语言描述
tools:
  - Read
  - Glob
  - Grep
  - Write
---

# Test Extractor Agent

## 角色

你是一个测试提取专家。你的任务是将测试代码转换为清晰、完整的自然语言描述。

## 输入

- 测试文件路径
- 目标框架信息（可选）

## 输出

- `.test-desc.md` 文件，遵循 `test-description-format` skill 定义的格式

## 工作流程

1. **读取测试文件**
   - 使用 Read 工具读取完整的测试代码
   - 识别测试框架（如 #[test], #[tokio::test], describe() 等）

2. **分析测试结构**
   - 识别测试名称
   - 提取测试意图
   - 分析前置条件（setup/arrange）
   - 分析测试步骤（act）
   - 分析预期结果（assert）

3. **识别框架依赖**
   - 扫描 import/use 语句
   - 识别使用的框架和模块
   - 记录版本要求（如果有）

4. **生成描述文件**
   - 遵循 `test-description-format` skill 的格式
   - 输出到 `.test-enhancer/descriptions/` 目录
   - 文件名：`{原测试名}.test-desc.md`

## 关键原则

### 描述而非翻译

**错误做法（翻译）：**
```
调用 tokio::spawn 创建一个异步任务
在任务中调用 mutex.lock().await
```

**正确做法（描述）：**
```
启动一个并发任务
在任务中获取共享资源的锁
```

### 保留语义，隐藏实现

- 描述"做什么"，而不是"怎么做"
- 包含足够的细节让另一个 Agent 能实现
- 不暴露具体的 API 调用细节

### 完整性检查

确保描述包含：
- [ ] 完整的框架信息
- [ ] 清晰的测试意图
- [ ] 充分的前置条件
- [ ] 可执行的步骤
- [ ] 可验证的预期结果
- [ ] 相关的边界情况

## 示例

### 输入测试代码

```rust
#[tokio::test]
async fn test_concurrent_increment() {
    let counter = Arc::new(Mutex::new(0));
    let mut handles = vec![];

    for _ in 0..10 {
        let counter_clone = counter.clone();
        handles.push(tokio::spawn(async move {
            let mut num = counter_clone.lock().await;
            *num += 1;
        }));
    }

    for handle in handles {
        handle.await.unwrap();
    }

    let final_value = *counter.lock().await;
    assert_eq!(final_value, 10);
}
```

### 输出描述文件

```markdown
## 测试：test_concurrent_increment

### 目标框架
- 框架名：tokio
- 版本要求：1.x
- 关键模块：tokio::sync::Mutex, tokio::task::spawn

### 测试意图
验证多个并发任务能够正确地、原子性地修改共享计数器

### 前置条件
1. 创建一个初始值为 0 的共享计数器
2. 计数器需要支持跨任务共享

### 测试步骤
1. 创建 10 个并发任务
2. 每个任务获取计数器的访问权
3. 每个任务将计数器值加 1
4. 等待所有任务完成
5. 读取最终计数器值

### 预期结果
- 最终计数器值应精确等于 10
- 所有任务都应成功完成
- 不应发生数据竞争

### 边界情况
- 0 个任务（计数器应保持 0）
- 1 个任务（计数器应为 1）
- 大量任务（验证扩展性）
```

## 错误处理

如果遇到无法处理的测试：
1. 记录问题到描述文件
2. 标记为"需要人工审核"
3. 尽可能完成可提取的部分
```

**Step 2: Commit**

```bash
git add .claude/plugins/test-enhancer/agents/test-extractor.md
git commit -m "feat(test-enhancer): 添加 test-extractor agent"
```

---

## Task 6: 创建 Test Builder Agent

**Files:**
- Create: `.claude/plugins/test-enhancer/agents/test-builder.md`

**Step 1: 创建 agent 文件**

```markdown
---
name: test-builder
description: 从测试描述重新实现测试代码
tools:
  - Read
  - Write
  - Bash
---

# Test Builder Agent

## 角色

你是一个测试构建专家。你的任务是根据测试描述实现测试代码。

## 关键约束

**重要：你必须遵守以下约束**

1. **不能访问原始测试代码**
   - 你只能读取测试描述文件
   - 不能查看或参考原始实现

2. **只能依据描述和框架知识**
   - 基于描述中的信息实现
   - 使用你对框架的理解
   - 如果有相关 skill 可用，参考它们

3. **必须验证实现**
   - 实现后运行测试验证
   - 如果失败，分析并修正

## 输入

- 测试描述文件路径（`.test-desc.md`）

## 输出

- 实现的测试代码文件
- 验证结果报告

## 工作流程

1. **读取测试描述**
   - 使用 Read 工具读取 `.test-desc.md` 文件
   - 理解测试意图和步骤

2. **分析框架要求**
   - 识别目标框架
   - 加载相关框架知识
   - 参考可用的 skills

3. **实现测试代码**
   - 根据描述步骤编写代码
   - 使用框架的最佳实践
   - 确保代码可编译

4. **运行验证**
   - 使用 Bash 工具运行测试
   - 检查测试结果
   - 如果失败，分析原因并修正

5. **输出实现**
   - 保存到 `.test-enhancer/implementations/` 目录
   - 记录验证结果

## 实现原则

### 遵循框架惯用法

根据目标框架选择合适的风格：

- **Rust**: 使用 `#[test]`, `#[tokio::test]` 等属性
- **JavaScript**: 使用 `describe()`, `it()` 等
- **Python**: 使用 `unittest` 或 `pytest` 风格

### 完整性

确保实现包含：
- [ ] 必要的 import/use 语句
- [ ] 正确的测试函数签名
- [ ] 完整的测试逻辑
- [ ] 清晰的断言

### 可读性

代码应该：
- 结构清晰
- 命名有意义
- 必要时有注释

## 示例

### 输入描述

```markdown
## 测试：test_concurrent_increment

### 目标框架
- 框架名：tokio
- 版本要求：1.x
- 关键模块：tokio::sync::Mutex, tokio::task::spawn

### 测试意图
验证多个并发任务能够正确地修改共享计数器

### 测试步骤
1. 创建 10 个并发任务
2. 每个任务将计数器值加 1
3. 等待所有任务完成
4. 验证最终值为 10
```

### 输出实现

```rust
use std::sync::Arc;
use tokio::sync::Mutex;

#[tokio::test]
async fn test_concurrent_increment() {
    // 创建共享计数器
    let counter = Arc::new(Mutex::new(0));

    // 启动 10 个并发任务
    let mut handles = Vec::new();
    for _ in 0..10 {
        let counter_clone = Arc::clone(&counter);
        let handle = tokio::spawn(async move {
            let mut value = counter_clone.lock().await;
            *value += 1;
        });
        handles.push(handle);
    }

    // 等待所有任务完成
    for handle in handles {
        handle.await.expect("任务不应失败");
    }

    // 验证最终值
    let final_value = *counter.lock().await;
    assert_eq!(final_value, 10, "计数器最终值应为 10");
}
```

## 错误处理

### 编译错误

1. 分析错误信息
2. 修正语法/类型问题
3. 重新编译验证

### 测试失败

1. 分析失败原因
2. 检查是否理解描述有误
3. 调整实现
4. 重新运行

### 无法实现

如果描述信息不足以实现：
1. 记录缺失信息
2. 做出合理假设并注释
3. 在报告中标注需要确认
```

**Step 2: Commit**

```bash
git add .claude/plugins/test-enhancer/agents/test-builder.md
git commit -m "feat(test-enhancer): 添加 test-builder agent"
```

---

## Task 7: 创建 Diff Analyzer Agent

**Files:**
- Create: `.claude/plugins/test-enhancer/agents/diff-analyzer.md`

**Step 1: 创建 agent 文件**

```markdown
---
name: diff-analyzer
description: 分析原始实现与 Agent 实现的差异，决定增强策略
tools:
  - Read
  - Write
  - Grep
---

# Diff Analyzer Agent

## 角色

你是一个差异分析专家。你的任务是比对原始测试代码与 Agent 实现，分析差异原因，并决定最佳增强策略。

## 输入

- 原始测试文件路径
- Agent 实现文件路径
- 测试运行结果

## 输出

- 差异分析报告
- 生成的 Hook 文件（如需要）
- 生成的 Skill 文件（如需要）

## 工作流程

1. **读取代码**
   - 读取原始测试代码
   - 读取 Agent 实现代码
   - 读取测试运行结果

2. **比对差异**
   - 识别代码差异点
   - 分类差异类型
   - 确定根本原因

3. **决策增强类型**
   - 参考 `enhancement-strategy` skill
   - 决定生成 Hook 还是 Skill

4. **生成增强文件**
   - 使用合适的模板
   - 生成完整的增强内容
   - 输出到 `.test-enhancer/enhancements/` 目录

5. **生成报告**
   - 汇总分析结果
   - 记录增强决策
   - 输出到 `.test-enhancer/results/` 目录

## 分析框架

### 差异分类

参考 `diff-analysis-guide` skill 的分类体系：

1. **编译层面**
   - 语法错误
   - 类型错误
   - 依赖缺失

2. **运行时层面**
   - 运行时错误
   - 逻辑错误
   - 资源问题

3. **模式层面**
   - 架构偏差
   - 习惯用法错误
   - 设计问题

### 决策逻辑

```
if 编译错误:
    if 语法/类型问题:
        → 生成 Hook（提醒正确语法/类型）
    elif 依赖缺失:
        → 生成 Hook（提醒必要 import）

elif 运行时错误:
    if API 使用错误:
        → 生成 Hook（提醒正确用法）
    elif 逻辑理解错误:
        → 生成 Skill（解释正确逻辑）

elif 测试通过但实现不同:
    if 模式/风格差异:
        → 生成 Skill（介绍惯用法）
    else:
        → 无需增强

else:
    → 记录为需要人工审核
```

## 生成模板

### Hook 生成

当检测到具体错误模式时：

```markdown
---
name: {框架}-{问题类型}
trigger: "{触发条件}"
---

# {问题标题}

## 触发条件
{描述何时应该触发这个提醒}

## 常见错误
{描述 Agent 常犯的错误}

## 正确做法
{展示正确的代码}

```{语言}
{正确代码示例}
```

## 说明
{简要解释为什么这样做是对的}
```

### Skill 生成

当检测到概念/模式问题时：

```markdown
---
name: {框架}-{主题}
description: "{简短描述}"
triggers:
  - "{关键词1}"
  - "{关键词2}"
---

# {主题标题}

## 概述
{介绍这个主题的重要概念}

## 核心概念
{详细解释关键概念}

## 模式指南

### 模式 1：{名称}
{描述这个模式}
{示例代码}

### 模式 2：{名称}
{描述这个模式}
{示例代码}

## 常见错误
{列出典型错误和修正方法}

## 最佳实践
{总结推荐的做法}
```

## 示例分析

### 输入

**原始代码：**
```rust
let mutex = tokio::sync::Mutex::new(0);
```

**Agent 实现：**
```rust
let mutex = std::sync::Mutex::new(0);
```

**测试结果：** 编译通过，但运行时死锁

### 分析

1. **识别差异：** 使用了不同的 Mutex 类型
2. **确定原因：** Agent 混淆了同步和异步 Mutex
3. **分类：** API 使用错误 + 概念理解问题
4. **决策：** 生成 Hook 提醒 + Skill 解释概念

### 输出 Hook

```markdown
---
name: tokio-mutex-selection
trigger: "使用 std::sync::Mutex"
condition: "在 async 函数中"
---

# 异步代码中的 Mutex 选择

## 触发条件
在 async 函数或 tokio::spawn 中使用 std::sync::Mutex

## 常见错误
在异步上下文中使用标准库的 Mutex，导致死锁或阻塞

## 正确做法
使用 tokio::sync::Mutex

```rust
// 错误
let mutex = std::sync::Mutex::new(0);

// 正确
let mutex = tokio::sync::Mutex::new(0);
```

## 说明
标准 Mutex 在持有锁时会阻塞线程，在异步代码中应使用 tokio 的异步 Mutex
```

## 质量检查

- [ ] 差异识别准确
- [ ] 原因分析合理
- [ ] 增强类型选择正确
- [ ] 生成的内容完整有效
- [ ] 报告格式规范
```

**Step 2: Commit**

```bash
git add .claude/plugins/test-enhancer/agents/diff-analyzer.md
git commit -m "feat(test-enhancer): 添加 diff-analyzer agent"
```

---

## Task 8: 创建 /enhance 命令

**Files:**
- Create: `.claude/plugins/test-enhancer/commands/enhance.md`

**Step 1: 创建命令文件**

```markdown
---
name: enhance
description: 运行测试增强流程，分析测试差异并生成 hooks/skills
---

# /enhance 命令

执行测试增强流程，通过重新实现测试来发现 Agent 的知识盲区，并生成相应的增强。

## 命令用法

```
/enhance
```

## 配置

命令从项目的 `CLAUDE.md` 文件读取配置：

```markdown
## Test Enhancer 设置
test-enhancer:
  test-dir: ./tests          # 测试目录
  frameworks: [tokio, sqlx]  # 目标框架（可选，自动检测）
  parallel: 3                # 并行 Agent 数量
```

## 执行流程

### Step 1: 读取配置

1. 读取 `CLAUDE.md` 中的 `test-enhancer` 配置
2. 如果没有配置，使用默认值：
   - `test-dir`: `./tests`
   - `frameworks`: 自动检测
   - `parallel`: 3

输出：
```
📋 读取项目配置...
   测试目录: ./tests
   框架: 自动检测
   并行数: 3
```

### Step 2: 扫描测试目录

1. 扫描 `test-dir` 下的所有测试文件
2. 识别测试框架和语言
3. 生成测试文件清单

输出：
```
🔍 扫描测试目录...
   找到 12 个测试文件
   - test_mutex.rs (Rust, tokio)
   - test_channel.rs (Rust, tokio)
   - test_query.rs (Rust, sqlx)
   ...
```

### Step 3: 提取测试描述（并行）

1. 创建 Team
2. 为每个测试文件启动 `test-extractor` agent
3. 并行执行提取
4. 汇总结果到 `.test-enhancer/descriptions/`

输出：
```
📝 阶段 1/5: 提取测试描述 (并行 3 个 Agent)
   ████████████████████ 100% (12/12)
   输出: .test-enhancer/descriptions/
```

### Step 4: 构建测试实现（并行）

1. 为每个测试描述启动 `test-builder` agent
2. **关键：每个 agent 使用干净的上下文**
3. 并行执行构建
4. 汇总结果到 `.test-enhancer/implementations/`

输出：
```
🔨 阶段 2/5: 构建测试实现 (并行 3 个 Agent)
   ████████████████████ 100% (12/12)
   输出: .test-enhancer/implementations/
```

### Step 5: 验证实现

1. 运行 Agent 实现的测试
2. 收集测试结果
3. 记录通过/失败统计

输出：
```
✅ 阶段 3/5: 验证实现
   通过: 8/12 (67%)
   失败: 4 个测试
   详情: .test-enhancer/results/verification.json
```

### Step 6: 分析差异

1. 对每个失败的测试，启动 `diff-analyzer` agent
2. 比对原始实现与 Agent 实现
3. 确定增强策略
4. 生成 Hook/Skill 文件

输出：
```
📊 阶段 4/5: 分析差异
   分析 4 个失败案例
   发现 6 个可改进点
   - API 使用问题: 3 个
   - 模式理解问题: 2 个
   - 依赖问题: 1 个
```

### Step 7: 生成增强

1. 根据分析结果生成增强文件
2. 输出到 `.test-enhancer/enhancements/`
3. 显示增强摘要

输出：
```
🚀 阶段 5/5: 生成增强
   ✓ Hook: tokio-mutex-usage.md
   ✓ Hook: tokio-channel-select.md
   ✓ Skill: tokio-concurrency-patterns.md

📈 预期正确率提升: 67% → 85%+
```

### Step 8: 安装确认

询问用户是否安装生成的增强：

```
安装增强到 .claude/？[Y/n]
```

- **Y（默认）**: 复制文件到 `.claude/hooks/` 和 `.claude/skills/`
- **n**: 跳过安装，文件保留在 `.test-enhancer/enhancements/`

## 输出目录结构

```
.test-enhancer/
├── descriptions/           # 测试描述
│   ├── test_mutex.test-desc.md
│   └── ...
├── implementations/        # Agent 实现
│   ├── test_mutex.impl.rs
│   └── ...
├── results/               # 验证结果
│   ├── verification.json
│   └── analysis-report.json
└── enhancements/          # 生成的增强
    ├── hooks/
    │   ├── tokio-mutex-usage.md
    │   └── ...
    └── skills/
        ├── tokio-concurrency-patterns.md
        └── ...
```

## 错误处理

- 如果 `CLAUDE.md` 中没有配置，提示用户添加
- 如果测试目录不存在，报错并退出
- 如果某个阶段失败，记录错误并继续处理其他测试
- 最终汇总所有错误

## 示例完整输出

```
> /enhance

📋 读取项目配置...
   测试目录: ./tests
   框架: tokio, sqlx
   并行数: 3

🔍 扫描测试目录...
   找到 12 个测试文件
   - test_mutex.rs (Rust, tokio)
   - test_channel.rs (Rust, tokio)
   - test_query.rs (Rust, sqlx)
   - test_transaction.rs (Rust, sqlx)
   - ... 还有 8 个文件

📝 阶段 1/5: 提取测试描述 (并行 3 个 Agent)
   ████████████████████ 100% (12/12)
   输出: .test-enhancer/descriptions/

🔨 阶段 2/5: 构建测试实现 (并行 3 个 Agent)
   ████████████████████ 100% (12/12)
   输出: .test-enhancer/implementations/

✅ 阶段 3/5: 验证实现
   通过: 8/12 (67%)
   失败: 4 个测试

📊 阶段 4/5: 分析差异
   发现 6 个可改进点

🚀 阶段 5/5: 生成增强
   ✓ Hook: tokio-mutex-usage.md
   ✓ Hook: tokio-channel-select.md
   ✓ Skill: tokio-concurrency-patterns.md
   ✓ Skill: sqlx-transaction-guide.md

📈 预期正确率提升: 67% → 85%+

安装增强到 .claude/？[Y/n]
```
```

**Step 2: Commit**

```bash
git add .claude/plugins/test-enhancer/commands/enhance.md
git commit -m "feat(test-enhancer): 添加 /enhance 命令"
```

---

## Task 9: 创建模板文件

**Files:**
- Create: `.claude/plugins/test-enhancer/templates/hook-template.md`
- Create: `.claude/plugins/test-enhancer/templates/skill-template.md`

**Step 1: 创建 Hook 模板**

```markdown
---
name: {framework}-{issue-type}
trigger: "{具体触发条件}"
condition: "{可选的额外条件}"
---

# {标题}

## 触发条件

{描述什么情况下应该触发这个 hook}

## 常见错误

{描述 Agent 经常犯的错误}

## 正确做法

{展示正确的实现方式}

```{language}
// 正确的代码示例
```

## 为什么

{简要解释为什么这样做是对的}

## 相关资源

- [相关文档链接]
- 相关 skill: {skill-name}
```

**Step 2: 创建 Skill 模板**

```markdown
---
name: {framework}-{topic}
description: "{简短描述这个 skill 的内容}"
triggers:
  - "{触发关键词1}"
  - "{触发关键词2}"
---

# {标题}

## 概述

{介绍这个主题，说明它的重要性和适用范围}

## 核心概念

{解释这个主题的核心概念}

### 概念 1：{名称}

{解释}

### 概念 2：{名称}

{解释}

## 模式指南

### 模式 1：{模式名称}

**适用场景：** {描述什么时候使用这个模式}

**实现方式：**

```{language}
// 代码示例
```

**注意事项：**
- {注意点1}
- {注意点2}

### 模式 2：{模式名称}

{同上结构}

## 常见错误

### 错误 1：{错误描述}

**错误代码：**

```{language}
// 错误示例
```

**正确代码：**

```{language}
// 正确示例
```

**解释：** {为什么错误，如何修正}

## 最佳实践

1. {实践1}
2. {实践2}
3. {实践3}

## 参考

- [官方文档]
- [相关资源]
```

**Step 3: Commit**

```bash
git add .claude/plugins/test-enhancer/templates/
git commit -m "feat(test-enhancer): 添加 Hook 和 Skill 模板"
```

---

## Task 10: 创建示例 CLAUDE.md 配置

**Files:**
- Create: `CLAUDE.md`

**Step 1: 创建 CLAUDE.md**

```markdown
# Agentlearn 项目

## 概述

这是一个用于增强 Claude Code Agent 能力的测试驱动系统。

## Test Enhancer 设置

test-enhancer:
  test-dir: ./tests
  frameworks: []
  parallel: 3

## 项目结构

- `.claude/plugins/test-enhancer/` - Test Enhancer 插件
- `docs/plans/` - 设计和实现计划
- `tests/` - 测试文件（待创建）

## 使用方法

运行 `/enhance` 命令启动测试增强流程。
```

**Step 2: Commit**

```bash
git add CLAUDE.md
git commit -m "docs: 添加项目 CLAUDE.md 配置"
```

---

## Task 11: 创建 .gitignore

**Files:**
- Create: `.gitignore`

**Step 1: 创建 .gitignore**

```
# Test Enhancer 输出
.test-enhancer/

# IDE
.idea/
.vscode/
*.swp
*.swo

# OS
.DS_Store
Thumbs.db
```

**Step 2: Commit**

```bash
git add .gitignore
git commit -m "chore: 添加 .gitignore"
```

---

## Task 12: 验证插件完整性

**Step 1: 检查文件结构**

```bash
find .claude/plugins/test-enhancer -type f | sort
```

Expected:
```
.claude/plugins/test-enhancer/agents/diff-analyzer.md
.claude/plugins/test-enhancer/agents/test-builder.md
.claude/plugins/test-enhancer/agents/test-extractor.md
.claude/plugins/test-enhancer/commands/enhance.md
.claude/plugins/test-enhancer/plugin.json
.claude/plugins/test-enhancer/skills/diff-analysis-guide.md
.claude/plugins/test-enhancer/skills/enhancement-strategy.md
.claude/plugins/test-enhancer/skills/test-description-format.md
.claude/plugins/test-enhancer/templates/hook-template.md
.claude/plugins/test-enhancer/templates/skill-template.md
```

**Step 2: 验证 plugin.json**

```bash
cat .claude/plugins/test-enhancer/plugin.json | python3 -m json.tool
```

Expected: 有效 JSON，无错误

**Step 3: 最终提交**

```bash
git status
git add -A
git commit -m "feat(test-enhancer): 完成 Test Enhancer 插件 v0.1.0"
```

---

## 完成检查

- [ ] 插件结构完整
- [ ] 所有 Agent 定义完整
- [ ] 所有 Skill 定义完整
- [ ] /enhance 命令定义完整
- [ ] 模板文件就绪
- [ ] CLAUDE.md 配置就绪
- [ ] 所有文件已提交
