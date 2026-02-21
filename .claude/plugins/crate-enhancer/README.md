# Crate Enhancer

通过反向工程方式增强 Agent 实现 Rust crate 的能力。

## 概述

Crate Enhancer 是一个 Claude Code 插件，它通过以下流程发现 Agent 的知识盲区：

1. **提取**：将 Rust 源代码转换为详细的自然语言描述
2. **构建**：让 Agent 根据描述重新实现代码（不接触原始代码）
3. **验证**：编译验证 Agent 实现
4. **分析**：对比原始实现与 Agent 实现，分析差异
5. **增强**：生成 Hooks 和 Skills 来弥补知识盲区

## 与 Test Enhancer 的区别

| 维度 | Test Enhancer | Crate Enhancer |
|------|---------------|----------------|
| 输入 | 测试代码 | 源代码 |
| 验证 | 运行测试 | 编译验证 |
| 范围 | 可部分测试 | 需要完整 crate |
| 目标 | 测试实现知识 | 功能实现知识 |

## 安装

将插件目录复制到项目的 `.claude/plugins/` 目录：

```bash
cp -r crate-enhancer /path/to/your/project/.claude/plugins/
```

## 配置

在项目的 `CLAUDE.md` 文件中添加配置：

```markdown
## Crate Enhancer 设置

crate-enhancer:
  crate-dir: ./src           # 源代码目录
  exclude: [tests, examples] # 排除的目录
  verify-command: check      # 验证命令：check, build, test
  parallel: 3                # 并行 Agent 数量
```

### 配置项说明

| 配置项 | 说明 | 默认值 |
|--------|------|--------|
| `crate-dir` | Rust 源代码目录 | `./src` |
| `exclude` | 要排除的目录列表 | `["tests", "examples", "benches"]` |
| `verify-command` | 验证命令 | `check` |
| `parallel` | 并行 Agent 数量 | `3` |

## 使用

运行 `/enhance-crate` 命令启动增强流程：

```
/enhance-crate
/enhance-crate ./path/to/crate
```

## 输出

插件会在 `.crate-enhancer/` 目录生成以下内容：

```
.crate-enhancer/
├── descriptions/           # 源代码描述
│   ├── lib.code-desc.md
│   └── ...
├── implementations/        # Agent 实现
│   ├── lib.rs
│   └── ...
├── results/               # 验证结果
│   ├── verification.json
│   └── analysis-report.json
└── enhancements/          # 生成的增强
    ├── hooks/
    │   └── ...
    └── skills/
        └── ...
```

## 组件

### Commands

- `/enhance-crate` - 启动 crate 增强流程

### Agents

- `code-extractor` - 将源代码转换为自然语言描述
- `code-builder` - 根据描述重新实现代码
- `diff-analyzer` - 分析差异并生成增强

### Skills

- `code-description-format` - 源代码描述格式规范
- `diff-analysis-guide` - 差异分析框架
- `enhancement-strategy` - Hook vs Skill 选择策略

## 工作原理

### 1. 提取阶段

`code-extractor` agent 分析源代码：
- 识别公共 API
- 提取类型定义和约束
- 生成详细的自然语言描述

### 2. 构建阶段

`code-builder` agent 重新实现：
- **关键约束**：不能访问原始源代码
- 只能根据描述和 Rust 知识实现
- 完成后进行编译验证

### 3. 分析阶段

`diff-analyzer` agent 对比分析：
- 比较原始实现与 Agent 实现
- 分类差异类型（编译/语义/模式）
- 确定增强策略

### 4. 增强生成

根据分析结果生成：
- **Hooks**：针对具体、可检测的错误模式
- **Skills**：针对概念性、需要理解的知识领域

## 示例

```
> /enhance-crate

📋 读取项目配置...
   源代码目录: ./src
   验证命令: cargo check
   并行数: 3

🔍 扫描 Crate 结构...
   找到 12 个源文件

📝 阶段 1/5: 提取代码描述 (并行 3 个 Agent)
   ████████████████████ 100% (12/12)

🔨 阶段 2/5: 构建代码实现 (并行 3 个 Agent)
   ████████████████████ 100% (12/12)

✅ 阶段 3/5: 编译验证
   编译通过: 8/12 (67%)

📊 阶段 4/5: 分析差异
   发现 6 个可改进点

🚀 阶段 5/5: 生成增强
   ✓ Hook: rust-lifetime-hints.md
   ✓ Skill: rust-ownership-patterns.md

📈 预期正确率提升: 67% → 85%+

安装增强到 .claude/？[Y/n]
```

## 最佳实践

1. **从小的 crate 开始**：先在小规模项目上测试
2. **关注失败的案例**：编译失败通常揭示重要的知识盲区
3. **迭代改进**：多次运行可以发现不同层次的问题
4. **结合 Test Enhancer**：两个插件可以互补使用

## 许可证

MIT
