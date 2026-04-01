# Claude Code 架构研究

> Claude Code 与 claw-code 框架深度分析报告

---

## 📚 研究报告

| 报告 | 说明 | 行数 |
|------|------|------|
| [Claude_Code_Framework_Research.md](./Claude_Code_Framework_Research.md) | Claude Code 完整源码分析 | 973 行 |
| [Claw_Code_Framework_Research.md](./Claw_Code_Framework_Research.md) | claw-code Python 复刻版分析 | 905 行 |

---

## 🔍 研究概览

### Claude Code

| 项目 | 数据 |
|------|------|
| **源码规模** | 1,916 个 TypeScript 文件，519,426 行代码 |
| **技术栈** | TypeScript (strict), Bun Runtime, React + Ink |
| **核心架构** | QueryEngine + Tool System + Command System |

### claw-code

| 项目 | 数据 |
|------|------|
| **源码规模** | 66 个 Python 文件，2,138 行代码 |
| **语言** | Python 3.10+ (dataclass, type hints) |
| **核心价值** | 清晰的架构抽象，可直接借鉴 |

---

## 📖 报告结构

### Claude Code 研究报告

```
第一章：项目概览
第二章：核心架构
第三章：工具系统
第四章：命令系统
第五章：权限系统
第六章：特性开关系统
第七章：启动流程
第八章：状态管理
第九章：流式处理
第十章：关键设计模式
第十一章：性能优化
第十二章：错误处理
第十三章：扩展性设计
第十四章：总结与启示
```

### claw-code 研究报告

```
第一章：项目定位
第二章：核心架构
第三章：核心模块详解
第四章：数据模型
第五章：可学习的架构模式
第六章：与 Claude Code 对比
第七章：移植指南
第八章：测试覆盖
第九章：总结与建议
```

---

## 🔑 核心发现

### Claude Code 架构亮点

- **QueryEngine** - 对话生命周期管理的核心
- **buildTool 工厂** - 统一的工具创建模式
- **权限系统** - 4 种模式，细粒度控制
- **特性开关** - Bun dead code elimination
- **并行预取** - 启动性能优化

### claw-code 可借鉴模式

- **清晰的分层架构** - CLI → Runtime → QueryEngine → Execution
- **精简的数据类设计** - dataclass + frozen
- **完整的 Bootstrap 流程** - Prefetch → Setup → Deferred Init
- **可移植性极强** - 纯 Python，无外部依赖

---

## 📅 研究信息

- **研究日期**：2026-04-01
- **作者**：桃子 🍑

---

*基于 2026-03-31 泄露的 Claude Code 源码*