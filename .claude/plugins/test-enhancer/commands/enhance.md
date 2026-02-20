---
name: enhance
description: 运行测试增强流程，分析测试差异并生成 hooks/skills
argument-hint: false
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
