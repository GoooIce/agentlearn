# Test Enhancer 设计文档

> 创建日期: 2026-02-20

## 概述

Test Enhancer 是一个 Claude Code 插件，通过"测试驱动能力增强"的方式提升 Agent 使用框架的准确率。

**核心理念：** 让 Agent 重新实现测试 → 对比差异 → 生成针对性增强

## 系统架构

### 三阶段流水线

```
测试代码 → [Extractor Agent] → 测试描述 → [Builder Agent] → 新实现 → [Analyzer Agent] → 增强
```

| 阶段 | Agent | 职责 |
|-----|--------|------|
| 1 | test-extractor | 将测试代码转换为自然语言描述 |
| 2 | test-builder | 从描述重新实现测试代码（干净上下文，可并行） |
| 3 | diff-analyzer | 比对差异，决定增强策略，生成 hook/skill |

## 插件结构

```
.claude/plugins/test-enhancer/
├── plugin.json              # 插件清单
├── agents/
│   ├── test-extractor.md    # 阶段1: 测试提取器
│   ├── test-builder.md      # 阶段2: 测试构建器
│   └── diff-analyzer.md     # 阶段3: 差异分析器
├── skills/
│   ├── test-description-format.md   # 测试描述格式规范
│   ├── diff-analysis-guide.md       # 差异分析指南
│   └── enhancement-strategy.md      # 增强策略决策
├── commands/
│   └── enhance.md           # /enhance 命令入口
└── templates/
    ├── hook-template.md     # Hook 生成模板
    └── skill-template.md    # Skill 生成模板
```

## 测试描述格式

```markdown
## 测试：[测试名称]

### 目标框架
- 框架名：tokio
- 版本要求：1.x
- 关键模块：tokio::sync, tokio::task

### 测试意图
验证 Mutex 在多任务并发场景下的正确行为

### 前置条件
1. 创建一个 Arc<Mutex<i32>>
2. 克隆多个句柄

### 测试步骤
1. 启动多个并发任务
2. 每个任务尝试获取锁并修改值
3. 等待所有任务完成

### 预期结果
- 所有修改应该原子性地应用
- 最终值应该等于所有修改的总和
- 不应该发生死锁

### 边界情况
- 空 Mutex 的行为
- 单任务场景
```

## 执行流程

```
用户输入: /enhance
                │
                ▼
┌─────────────────────────────────────────┐
│  Step 1: 读取 CLAUDE.md 配置              │
│  - 测试目录                              │
│  - 目标框架                              │
│  - 并行数量                              │
└─────────────────────────────────────────┘
                │
                ▼
┌─────────────────────────────────────────┐
│  Step 2: 扫描测试目录                     │
│  - 识别所有测试文件                        │
│  - 检测涉及的框架                          │
│  - 生成测试清单                            │
└─────────────────────────────────────────┘
                │
                ▼
┌─────────────────────────────────────────┐
│  Step 3: 并行提取（Extractor Team）       │
│  - 为每个测试文件启动 Extractor Agent     │
│  - 输出 .test-desc.md 文件               │
│  - 汇总到 .test-enhancer/descriptions/   │
└─────────────────────────────────────────┘
                │
                ▼
┌─────────────────────────────────────────┐
│  Step 4: 并行构建（Builder Team）         │
│  - 为每个描述启动 Builder Agent（干净上下文）│
│  - 输出新实现代码                          │
│  - 汇总到 .test-enhancer/implementations/│
└─────────────────────────────────────────┘
                │
                ▼
┌─────────────────────────────────────────┐
│  Step 5: 验证与比对                       │
│  - 运行新实现的测试                        │
│  - 比对原始代码与新实现                    │
│  - 记录差异点                             │
└─────────────────────────────────────────┘
                │
                ▼
┌─────────────────────────────────────────┐
│  Step 6: 差异分析（Analyzer Agent）       │
│  - 分析差异类型                           │
│  - 决定增强策略                           │
│  - 生成 hook/skill 文件                   │
└─────────────────────────────────────────┘
                │
                ▼
┌─────────────────────────────────────────┐
│  Step 7: 安装增强                         │
│  - 将生成的文件放入 .claude/              │
│  - 输出增强报告                           │
│  - 记录正确率变化                         │
└─────────────────────────────────────────┘
```

## 数据目录结构

```
.test-enhancer/
├── descriptions/           # 测试描述
│   ├── test_mutex.test-desc.md
│   └── test_channel.test-desc.md
├── implementations/        # Agent 实现
│   ├── test_mutex.impl.rs
│   └── test_channel.impl.rs
├── results/               # 验证结果
│   └── run-report.json
└── enhancements/          # 生成的增强
    ├── hooks/
    │   └── tokio-mutex-usage.md
    └── skills/
        └── tokio-concurrency-patterns.md
```

## Agent 定义

### test-extractor

```yaml
name: test-extractor
description: 将测试代码转换为结构化的自然语言描述
tools: [Read, Glob, Grep, Write]
```

### test-builder

```yaml
name: test-builder
description: 从测试描述重新实现测试代码
tools: [Read, Write, Bash]
constraints:
  - 不能访问原始测试代码
  - 只能依据描述和框架知识
```

### diff-analyzer

```yaml
name: diff-analyzer
description: 分析实现差异并生成增强策略
tools: [Read, Write, Grep]
```

## 增强策略

### Hook vs Skill 决策树

```
差异分析结果
    │
    ├─ 编译/运行时错误？
    │   └─ 是 → 生成 Hook
    │
    ├─ API 使用问题？
    │   ├─ 函数名/参数错误 → Hook
    │   ├─ 依赖缺失 → Hook
    │   └─ API 选择不当 → Skill
    │
    ├─ 模式/架构问题？
    │   └─ 是 → 生成 Skill
    │
    └─ 概念理解问题？
        └─ 是 → 生成 Skill
```

### Hook 示例

```yaml
name: tokio-mutex-usage
trigger: "当用户使用 tokio::sync::Mutex"
condition: "在异步上下文中"
action: |
  提醒：在异步代码中，优先使用 tokio::sync::Mutex 而非 std::sync::Mutex。
```

### Skill 示例

```yaml
name: tokio-concurrency-patterns
description: Tokio 并发模式的正确使用指南
triggers:
  - "tokio 并发"
  - "async 多任务"
```

## 命令接口

### `/enhance` 命令

无参数设计，所有配置从 `CLAUDE.md` 读取。

### CLAUDE.md 配置示例

```markdown
## Test Enhancer 设置
test-enhancer:
  test-dir: ./tests
  frameworks: [tokio, sqlx]
  parallel: 3
```

### 交互流程

```
> /enhance

📋 读取项目配置...
   测试目录: ./tests
   框架: tokio, sqlx

🔍 扫描测试目录...
   找到 12 个测试文件

📝 阶段 1/5: 提取测试描述 (并行 3 个 Agent)
   ████████████████████ 100% (12/12)

🔨 阶段 2/5: 构建测试实现 (并行 3 个 Agent)
   ████████████████████ 100% (12/12)

✅ 阶段 3/5: 验证实现
   通过: 8/12 (67%)

📊 阶段 4/5: 分析差异
   发现 4 个可改进点

🚀 阶段 5/5: 生成增强
   ✓ Hook: tokio-mutex-usage.md
   ✓ Skill: tokio-channel-patterns.md

📈 预期正确率提升: 67% → 85%+

安装增强？[Y/n]
```

## 成功指标

- **测试通过率** - Agent 实现的代码能通过原始测试的比例
- **增强有效率** - 生成的 hook/skill 在后续运行中被实际触发并修正行为的比例
- **迭代收敛** - 多轮增强后正确率持续上升直到稳定
