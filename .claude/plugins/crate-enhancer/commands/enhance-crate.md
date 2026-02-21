---
name: enhance-crate
description: 运行 crate 增强流程，分析源代码差异并生成 hooks/skills
argument-hint: true
---

# /enhance-crate 命令

执行 crate 增强流程，通过反向工程方式发现 Agent 的知识盲区，并生成相应的增强。

## 命令用法

```
/enhance-crate [path]
```

**参数：**
- `path` - 可选，crate 目录路径。默认为当前目录。

## 配置

命令从项目的 `CLAUDE.md` 文件读取配置：

```markdown
## Crate Enhancer 设置
crate-enhancer:
  crate-dir: ./src           # 源代码目录
  exclude: [tests, examples] # 排除的目录
  verify-command: check      # 验证命令：check, build, test
  parallel: 3                # 并行 Agent 数量
```

## 执行流程

### Step 1: 读取配置

1. 读取 `CLAUDE.md` 中的 `crate-enhancer` 配置
2. 如果没有配置，使用默认值：
   - `crate-dir`: `./src`
   - `exclude`: `["tests", "examples", "benches"]`
   - `verify-command`: `check`
   - `parallel`: 3

输出：
```
📋 读取项目配置...
   源代码目录: ./src
   排除目录: tests, examples, benches
   验证命令: cargo check
   并行数: 3
```

### Step 2: 扫描 Crate 结构

1. 扫描 `crate-dir` 下的所有 Rust 源文件
2. 分析模块结构（mod.rs, lib.rs 等）
3. 识别文件之间的依赖关系
4. 生成处理顺序（按依赖排序）

输出：
```
🔍 扫描 Crate 结构...
   找到 15 个源文件
   模块结构:
   - lib.rs (入口)
     - models/
       - user.rs
       - product.rs
     - services/
       - auth.rs
       - cache.rs
     - utils/
       - helpers.rs
```

### Step 3: 提取代码描述（并行）

1. 创建 Team
2. 为每个源文件启动 `code-extractor` agent
3. **按依赖顺序处理**（先处理被依赖的模块）
4. 并行执行提取（在相同依赖层级）
5. 汇总结果到 `.crate-enhancer/descriptions/`

输出：
```
📝 阶段 1/5: 提取代码描述 (并行 3 个 Agent)
   处理顺序:
   [1/3] lib.rs, utils/helpers.rs, models/user.rs
   [2/3] models/product.rs, services/auth.rs
   [3/3] services/cache.rs, ...
   ████████████████████ 100% (15/15)
   输出: .crate-enhancer/descriptions/
```

### Step 4: 构建代码实现（并行）

1. **关键：为每个描述启动 `code-builder` agent**
2. **每个 agent 使用干净的上下文，无法访问原始代码**
3. 并行执行构建
4. 汇总结果到 `.crate-enhancer/implementations/`

输出：
```
🔨 阶段 2/5: 构建代码实现 (并行 3 个 Agent)
   ████████████████████ 100% (15/15)
   输出: .crate-enhancer/implementations/
```

### Step 5: 编译验证

1. 使用 `cargo check` 验证 Agent 实现
2. 记录编译结果（成功/失败）
3. 收集错误信息

输出：
```
✅ 阶段 3/5: 编译验证
   编译通过: 10/15 (67%)
   编译失败: 5 个文件
   详情: .crate-enhancer/results/verification.json
```

### Step 6: 分析差异

1. 对每个失败/不同的文件，启动 `diff-analyzer` agent
2. 比对原始实现与 Agent 实现
3. 确定增强策略
4. 生成 Hook/Skill 文件

输出：
```
📊 阶段 4/5: 分析差异
   分析 10 个差异案例
   发现 8 个可改进点
   - API 使用问题: 4 个
   - 模式理解问题: 2 个
   - 类型推导问题: 2 个
```

### Step 7: 生成增强

1. 根据分析结果生成增强文件
2. 输出到 `.crate-enhancer/enhancements/`
3. 显示增强摘要

输出：
```
🚀 阶段 5/5: 生成增强
   ✓ Hook: rust-async-trait-usage.md
   ✓ Hook: rust-lifetime-guide.md
   ✓ Skill: rust-error-handling-patterns.md
   ✓ Skill: rust-trait-design.md

📈 预期正确率提升: 67% → 85%+
```

### Step 8: 安装确认

询问用户是否安装生成的增强：

```
安装增强到 .claude/？[Y/n]
```

- **Y（默认）**: 复制文件到 `.claude/hooks/` 和 `.claude/skills/`
- **n**: 跳过安装，文件保留在 `.crate-enhancer/enhancements/`

## 输出目录结构

```
.crate-enhancer/
├── descriptions/           # 代码描述
│   ├── lib.code-desc.md
│   ├── models_user.code-desc.md
│   └── ...
├── implementations/        # Agent 实现
│   ├── lib.rs
│   ├── models/
│   │   └── user.rs
│   └── ...
├── results/               # 验证结果
│   ├── verification.json
│   └── analysis-report.json
└── enhancements/          # 生成的增强
    ├── hooks/
    │   ├── rust-async-trait-usage.md
    │   └── ...
    └── skills/
        ├── rust-error-handling-patterns.md
        └── ...
```

## 错误处理

- 如果 `CLAUDE.md` 中没有配置，使用默认值继续
- 如果源代码目录不存在，报错并退出
- 如果某个阶段失败，记录错误并继续处理其他文件
- 最终汇总所有错误

## 与 test-enhancer 的区别

| 维度 | test-enhancer | crate-enhancer |
|------|---------------|----------------|
| 输入 | 测试代码 | 源代码 |
| 验证 | 运行测试 | 编译验证 |
| 范围 | 可部分测试 | 需要完整 crate |
| 目标 | 测试实现知识 | 功能实现知识 |

## 示例完整输出

```
> /enhance-crate ./my-crate

📋 读取项目配置...
   源代码目录: ./my-crate/src
   排除目录: tests, examples, benches
   验证命令: cargo check
   并行数: 3

🔍 扫描 Crate 结构...
   找到 12 个源文件
   模块结构:
   - lib.rs (入口)
     - models/
       - user.rs
       - product.rs
     - services/
       - auth.rs
       - cache.rs
     - utils/
       - helpers.rs

📝 阶段 1/5: 提取代码描述 (并行 3 个 Agent)
   ████████████████████ 100% (12/12)
   输出: .crate-enhancer/descriptions/

🔨 阶段 2/5: 构建代码实现 (并行 3 个 Agent)
   ████████████████████ 100% (12/12)
   输出: .crate-enhancer/implementations/

✅ 阶段 3/5: 编译验证
   编译通过: 8/12 (67%)
   编译失败: 4 个文件

📊 阶段 4/5: 分析差异
   发现 6 个可改进点

🚀 阶段 5/5: 生成增强
   ✓ Hook: rust-async-trait-usage.md
   ✓ Hook: rust-lifetime-guide.md
   ✓ Skill: rust-error-handling-patterns.md
   ✓ Skill: rust-trait-design.md

📈 预期正确率提升: 67% → 85%+

安装增强到 .claude/？[Y/n]
```
