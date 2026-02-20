# Test Enhancer Plugin

通过测试驱动的方式增强 Agent 使用框架的准确率。

## 概述

Test Enhancer 是一个 Claude Code 插件，它通过以下流程发现并修复 Agent 的知识盲区：

1. **提取测试描述** - 将现有测试代码转换为自然语言描述
2. **重新实现测试** - 让 Agent 根据描述重新实现测试（不接触原始代码）
3. **分析差异** - 对比原始实现与 Agent 实现
4. **生成增强** - 根据差异自动生成 Hooks 和 Skills

## 安装

将此插件目录放置在项目的 `.claude/plugins/test-enhancer/` 下。

## 配置

在项目的 `CLAUDE.md` 中添加配置：

```markdown
## Test Enhancer 设置

test-enhancer:
  test-dir: ./tests          # 测试目录
  frameworks: [tokio, sqlx]  # 目标框架（可选，自动检测）
  parallel: 3                # 并行 Agent 数量
```

## 使用

运行 `/enhance` 命令启动测试增强流程：

```
/enhance
```

## 输出目录结构

```
.test-enhancer/
├── descriptions/           # 测试描述
├── implementations/        # Agent 实现
├── results/               # 验证结果
└── enhancements/          # 生成的增强
    ├── hooks/
    └── skills/
```

## 组件

### 命令

- `/enhance` - 运行完整的测试增强流程

### Agents

- `test-extractor` - 从测试代码提取自然语言描述
- `test-builder` - 根据描述重新实现测试
- `diff-analyzer` - 分析差异并生成增强

### Skills

- `test-description-format` - 测试描述的标准格式规范
- `diff-analysis-guide` - 差异分析方法和分类
- `enhancement-strategy` - Hook vs Skill 生成策略

## 工作原理

```
原始测试 → test-extractor → 测试描述
                              ↓
                          test-builder → Agent 实现
                              ↓
                          diff-analyzer → 差异分析
                              ↓
                          生成 Hook/Skill
```

## 许可证

MIT
