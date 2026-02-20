# Agentlearn 项目

## 概述

这是一个用于增强 Claude Code Agent 能力的测试驱动系统。通过重新实现测试来发现 Agent 的知识盲区，并自动生成针对性的 hooks 和 skills 来提高准确率。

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

运行 `/enhance` 命令启动测试增强流程：

```
/enhance
```

该命令将：
1. 扫描测试目录
2. 提取测试描述（并行）
3. 构建 Agent 实现（并行）
4. 验证实现结果
5. 分析差异并生成增强
6. 生成 hooks 和 skills
