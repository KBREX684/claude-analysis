# claw-code 框架研究报告

> Claude Code 架构的 Python 复刻版本深度分析

---

## 执行摘要

| 项目 | 数据 |
|------|------|
| **源码规模** | 66 个 Python 文件，2,138 行代码 |
| **语言** | Python 3.10+ (dataclass, type hints) |
| **架构模式** | 管道模型 + 分层架构 |
| **核心价值** | 清晰的架构抽象，可直接借鉴 |

---

## 第一章：项目定位

### 1.1 什么是 claw-code

claw-code 是 Claude Code 源码的 **Python 复刻/学习版本**：

```
claw-code = Claude Code 架构的 Python 学习版
├── 不是完整实现
├── 是架构学习的蓝图
├── 提取了核心设计模式
└── 可直接移植到其他语言
```

### 1.2 与 Claude Code 的关系

| 维度 | Claude Code | claw-code |
|------|-------------|-----------|
| **语言** | TypeScript (51万行) | Python (2138行) |
| **运行时** | Bun | Python 3.10+ |
| **完整性** | 完整实现 | 架构骨架 |
| **用途** | 生产使用 | 学习研究 |

### 1.3 核心价值

```
1. 架构清晰：66 个文件，易于理解
2. 模式提取：提炼了 Claude Code 的核心设计
3. 可移植：纯 Python dataclass，易于移植到 TypeScript/Go/Rust
4. 测试覆盖：26 个测试用例，覆盖核心流程
```

---

## 第二章：核心架构

### 2.1 分层架构

```
┌─────────────────────────────────────────────────────────────┐
│                       CLI Layer                              │
│  main.py — 入口点，命令行解析                                 │
└─────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────┐
│                     Runtime Layer                            │
│  runtime.py — PortRuntime                                    │
│  ├── route_prompt()        工具路由                          │
│  ├── bootstrap_session()   会话初始化                        │
│  └── run_turn_loop()       多轮执行                          │
└─────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────┐
│                    Query Engine Layer                        │
│  query_engine.py — QueryEnginePort                           │
│  ├── submit_message()      消息提交                          │
│  ├── stream_submit_message() 流式提交                        │
│  ├── compact_messages_if_needed() 自动压缩                   │
│  └── persist_session()     会话持久化                        │
└─────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────┐
│                   Execution Layer                            │
│  execution_registry.py — ExecutionRegistry                   │
│  ├── commands: tuple[MirroredCommand]                        │
│  ├── tools: tuple[MirroredTool]                              │
│  ├── command(name) → MirroredCommand                         │
│  └── tool(name) → MirroredTool                               │
└─────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────┐
│                    Bootstrap Layer                           │
│  setup.py, prefetch.py, deferred_init.py                     │
│  ├── Prefetch (MDM, Keychain, Project Scan)                  │
│  ├── Deferred Init (Plugin, Skill, MCP, Hooks)               │
│  └── Setup Report                                            │
└─────────────────────────────────────────────────────────────┘
```

### 2.2 数据流

```
用户输入
    ↓
CLI 解析 (main.py)
    ↓
路由匹配 (runtime.route_prompt)
    ↓
会话初始化 (runtime.bootstrap_session)
    ├── 构建 Context
    ├── 运行 Setup
    ├── 加载 Registry
    └── 初始化 History
    ↓
Query Engine 处理 (query_engine.submit_message)
    ├── 检查 turn 限制
    ├── 检查 token 预算
    ├── 生成输出
    └── 自动压缩
    ↓
执行工具/命令 (execution_registry)
    ↓
会话持久化 (persist_session)
```

---

## 第三章：核心模块详解

### 3.1 PortRuntime（运行时）

**核心职责**：
- 路由匹配
- 会话初始化
- 多轮执行

**关键方法**：

```python
class PortRuntime:
    def route_prompt(self, prompt: str, limit: int = 5) -> list[RoutedMatch]:
        """智能路由：匹配最相关的命令和工具"""
        tokens = {token.lower() for token in prompt.replace('/', ' ').replace('-', ' ').split() if token}
        # 收集命令匹配
        command_matches = self._collect_matches(tokens, PORTED_COMMANDS, 'command')
        # 收集工具匹配
        tool_matches = self._collect_matches(tokens, PORTED_TOOLS, 'tool')
        # 交替合并
        selected = []
        for kind in ('command', 'tool'):
            if by_kind[kind]:
                selected.append(by_kind[kind].pop(0))
        return selected[:limit]
    
    def bootstrap_session(self, prompt: str, limit: int = 5) -> RuntimeSession:
        """完整的会话初始化流程"""
        # 1. 构建上下文
        context = build_port_context()
        # 2. 运行 setup
        setup_report = run_setup(trusted=True)
        # 3. 初始化 history
        history = HistoryLog()
        # 4. 路由匹配
        matches = self.route_prompt(prompt, limit=limit)
        # 5. 执行命令和工具
        command_execs = tuple(registry.command(match.name).execute(prompt) for match in matches if match.kind == 'command')
        tool_execs = tuple(registry.tool(match.name).execute(prompt) for match in matches if match.kind == 'tool')
        # 6. 提交消息
        turn_result = engine.submit_message(prompt, command_names, tool_names, denials)
        # 7. 持久化会话
        persisted_session_path = engine.persist_session()
        return RuntimeSession(...)
    
    def run_turn_loop(self, prompt: str, max_turns: int = 3) -> list[TurnResult]:
        """多轮执行循环"""
        results = []
        for turn in range(max_turns):
            result = engine.submit_message(prompt, command_names, tool_names, ())
            results.append(result)
            if result.stop_reason != 'completed':
                break
        return results
```

**设计亮点**：
1. **路由算法**：交替合并 commands 和 tools，保证多样性
2. **评分函数**：基于 token 匹配，简单高效
3. **Turn Loop**：清晰的停止条件检查

### 3.2 QueryEnginePort（查询引擎）

**核心职责**：
- 消息处理
- Token 预算控制
- 自动压缩
- 会话持久化

**配置项**：

```python
@dataclass(frozen=True)
class QueryEngineConfig:
    max_turns: int = 8                    # 最大轮次
    max_budget_tokens: int = 2000         # Token 预算
    compact_after_turns: int = 12         # 压缩阈值
    structured_output: bool = False       # 结构化输出
    structured_retry_limit: int = 2       # 重试限制
```

**核心方法**：

```python
class QueryEnginePort:
    def submit_message(
        self,
        prompt: str,
        matched_commands: tuple[str, ...] = (),
        matched_tools: tuple[str, ...] = (),
        denied_tools: tuple[PermissionDenial, ...] = (),
    ) -> TurnResult:
        # 1. 检查 turn 限制
        if len(self.mutable_messages) >= self.config.max_turns:
            return TurnResult(stop_reason='max_turns_reached', ...)
        
        # 2. 生成输出
        output = self._format_output(summary_lines)
        
        # 3. 检查 token 预算
        projected_usage = self.total_usage.add_turn(prompt, output)
        stop_reason = 'completed'
        if projected_usage.total > self.config.max_budget_tokens:
            stop_reason = 'max_budget_reached'
        
        # 4. 记录消息
        self.mutable_messages.append(prompt)
        self.transcript_store.append(prompt)
        
        # 5. 自动压缩
        self.compact_messages_if_needed()
        
        return TurnResult(stop_reason=stop_reason, ...)
    
    def compact_messages_if_needed(self) -> None:
        """自动压缩：保留最近的 N 条消息"""
        if len(self.mutable_messages) > self.config.compact_after_turns:
            self.mutable_messages[:] = self.mutable_messages[-self.config.compact_after_turns:]
        self.transcript_store.compact(self.config.compact_after_turns)
```

**设计亮点**：
1. **Turn 限制**：防止无限循环
2. **Token 预算**：成本控制
3. **自动压缩**：保持上下文精简
4. **结构化输出**：支持 JSON 输出

### 3.3 ExecutionRegistry（执行注册表）

**核心职责**：
- 统一管理命令和工具
- 提供查找接口

**数据结构**：

```python
@dataclass(frozen=True)
class MirroredCommand:
    name: str
    source_hint: str
    
    def execute(self, prompt: str) -> str:
        return execute_command(self.name, prompt).message

@dataclass(frozen=True)
class MirroredTool:
    name: str
    source_hint: str
    
    def execute(self, payload: str) -> str:
        return execute_tool(self.name, payload).message

@dataclass(frozen=True)
class ExecutionRegistry:
    commands: tuple[MirroredCommand, ...]
    tools: tuple[MirroredTool, ...]
    
    def command(self, name: str) -> MirroredCommand | None:
        lowered = name.lower()
        for command in self.commands:
            if command.name.lower() == lowered:
                return command
        return None
    
    def tool(self, name: str) -> MirroredTool | None:
        lowered = name.lower()
        for tool in self.tools:
            if tool.name.lower() == lowered:
                return tool
        return None
```

**设计亮点**：
1. **大小写不敏感**：用户友好
2. **统一接口**：command() 和 tool() 一致
3. **不可变**：frozen=True，线程安全

### 3.4 ToolPermissionContext（权限上下文）

**核心职责**：
- 权限过滤

**实现**：

```python
@dataclass(frozen=True)
class ToolPermissionContext:
    deny_names: frozenset[str] = field(default_factory=frozenset)
    deny_prefixes: tuple[str, ...] = ()
    
    @classmethod
    def from_iterables(
        cls, 
        deny_names: list[str] | None = None, 
        deny_prefixes: list[str] | None = None
    ) -> 'ToolPermissionContext':
        return cls(
            deny_names=frozenset(name.lower() for name in (deny_names or [])),
            deny_prefixes=tuple(prefix.lower() for prefix in (deny_prefixes or [])),
        )
    
    def blocks(self, tool_name: str) -> bool:
        lowered = tool_name.lower()
        return lowered in self.deny_names or \
               any(lowered.startswith(prefix) for prefix in self.deny_prefixes)
```

**使用示例**：

```python
# 禁止所有 MCP 工具
permission_context = ToolPermissionContext.from_iterables(
    deny_prefixes=['mcp', 'MCP']
)

# 过滤工具
tools = filter_tools_by_permission_context(PORTED_TOOLS, permission_context)
```

### 3.5 TranscriptStore（转录存储）

**核心职责**：
- 对话历史存储
- 自动压缩

**实现**：

```python
@dataclass
class TranscriptStore:
    entries: list[str] = field(default_factory=list)
    flushed: bool = False
    
    def append(self, entry: str) -> None:
        self.entries.append(entry)
        self.flushed = False
    
    def compact(self, keep_last: int = 10) -> None:
        if len(self.entries) > keep_last:
            self.entries[:] = self.entries[-keep_last:]
    
    def replay(self) -> tuple[str, ...]:
        return tuple(self.entries)
    
    def flush(self) -> None:
        self.flushed = True
```

**设计亮点**：
1. **简单有效**：只做必要的事
2. **compact 策略**：保留最近 N 条
3. **flush 标记**：支持持久化状态追踪

### 3.6 HistoryLog（操作日志）

**核心职责**：
- 记录操作历史
- 支持 Markdown 输出

**实现**：

```python
@dataclass
class HistoryLog:
    events: list[HistoryEvent] = field(default_factory=list)
    
    def add(self, title: str, detail: str) -> None:
        self.events.append(HistoryEvent(title=title, detail=detail))
    
    def as_markdown(self) -> str:
        lines = ['# Session History', '']
        lines.extend(f'- {event.title}: {event.detail}' for event in self.events)
        return '\n'.join(lines)
```

### 3.7 Setup 流程

**启动阶段**：

```python
@dataclass(frozen=True)
class WorkspaceSetup:
    python_version: str
    implementation: str
    platform_name: str
    test_command: str = 'python3 -m unittest discover -s tests -v'
    
    def startup_steps(self) -> tuple[str, ...]:
        return (
            'start top-level prefetch side effects',
            'build workspace context',
            'load mirrored command snapshot',
            'load mirrored tool snapshot',
            'prepare parity audit hooks',
            'apply trust-gated deferred init',
        )

def run_setup(cwd: Path | None = None, trusted: bool = True) -> SetupReport:
    root = cwd or Path(__file__).resolve().parent.parent
    # 并行预取
    prefetches = [
        start_mdm_raw_read(),
        start_keychain_prefetch(),
        start_project_scan(root),
    ]
    return SetupReport(
        setup=build_workspace_setup(),
        prefetches=tuple(prefetches),
        deferred_init=run_deferred_init(trusted=trusted),
        trusted=trusted,
        cwd=root,
    )
```

**预取阶段**：

```python
@dataclass(frozen=True)
class PrefetchResult:
    name: str
    started: bool
    detail: str

def start_mdm_raw_read() -> PrefetchResult:
    return PrefetchResult('mdm_raw_read', True, 'Simulated MDM raw-read prefetch')

def start_keychain_prefetch() -> PrefetchResult:
    return PrefetchResult('keychain_prefetch', True, 'Simulated keychain prefetch')

def start_project_scan(root: Path) -> PrefetchResult:
    return PrefetchResult('project_scan', True, f'Scanned project root {root}')
```

**延迟初始化**：

```python
@dataclass(frozen=True)
class DeferredInitResult:
    trusted: bool
    plugin_init: bool
    skill_init: bool
    mcp_prefetch: bool
    session_hooks: bool

def run_deferred_init(trusted: bool) -> DeferredInitResult:
    enabled = bool(trusted)
    return DeferredInitResult(
        trusted=trusted,
        plugin_init=enabled,
        skill_init=enabled,
        mcp_prefetch=enabled,
        session_hooks=enabled,
    )
```

---

## 第四章：数据模型

### 4.1 核心数据类

```python
# 端口模块
@dataclass(frozen=True)
class PortingModule:
    name: str
    responsibility: str
    source_hint: str
    status: str = 'planned'

# 权限拒绝
@dataclass(frozen=True)
class PermissionDenial:
    tool_name: str
    reason: str

# 使用统计
@dataclass(frozen=True)
class UsageSummary:
    input_tokens: int = 0
    output_tokens: int = 0
    
    def add_turn(self, prompt: str, output: str) -> 'UsageSummary':
        return UsageSummary(
            input_tokens=self.input_tokens + len(prompt.split()),
            output_tokens=self.output_tokens + len(output.split()),
        )

# Turn 结果
@dataclass(frozen=True)
class TurnResult:
    prompt: str
    output: str
    matched_commands: tuple[str, ...]
    matched_tools: tuple[str, ...]
    permission_denials: tuple[PermissionDenial, ...]
    usage: UsageSummary
    stop_reason: str

# 路由匹配
@dataclass(frozen=True)
class RoutedMatch:
    kind: str  # 'command' | 'tool'
    name: str
    source_hint: str
    score: int

# 运行时会话
@dataclass
class RuntimeSession:
    prompt: str
    context: PortContext
    setup: WorkspaceSetup
    setup_report: SetupReport
    system_init_message: str
    history: HistoryLog
    routed_matches: list[RoutedMatch]
    turn_result: TurnResult
    command_execution_messages: tuple[str, ...]
    tool_execution_messages: tuple[str, ...]
    stream_events: tuple[dict[str, object], ...]
    persisted_session_path: str
```

---

## 第五章：可学习的架构模式

### 5.1 管道模型

**核心思想**：数据流经多个处理阶段

```
输入 → 解析 → 路由 → 执行 → 输出
```

**优点**：
- 清晰的数据流
- 易于扩展新阶段
- 易于测试每个阶段

### 5.2 工厂模式

**build_execution_registry**：

```python
def build_execution_registry() -> ExecutionRegistry:
    return ExecutionRegistry(
        commands=tuple(MirroredCommand(module.name, module.source_hint) for module in PORTED_COMMANDS),
        tools=tuple(MirroredTool(module.name, module.source_hint) for module in PORTED_TOOLS),
    )
```

**优点**：
- 统一创建逻辑
- 易于测试
- 易于替换实现

### 5.3 策略模式

**权限过滤策略**：

```python
def filter_tools_by_permission_context(
    tools: tuple[PortingModule, ...], 
    permission_context: ToolPermissionContext | None = None
) -> tuple[PortingModule, ...]:
    if permission_context is None:
        return tools
    return tuple(module for module in tools if not permission_context.blocks(module.name))
```

### 5.4 装饰器模式

**HistoryLog** 作为操作追踪层：

```python
history.add('context', f'python_files={context.python_file_count}')
history.add('registry', f'commands={len(PORTED_COMMANDS)}, tools={len(PORTED_TOOLS)}')
history.add('routing', f'matches={len(matches)} for prompt={prompt!r}')
```

### 5.5 数据类模式

**Python dataclass**：
- 自动生成 `__init__`, `__repr__`, `__eq__`
- `frozen=True` 实现不可变
- 类型注解支持 IDE 补全

---

## 第六章：与 Claude Code 对比

### 6.1 架构对比

| 维度 | Claude Code | claw-code |
|------|-------------|-----------|
| **复杂度** | 极高（51万行） | 低（2138行） |
| **抽象层次** | 多层嵌套 | 扁平清晰 |
| **学习曲线** | 陡峭 | 平缓 |
| **可移植性** | 低（绑定 Bun） | 高（纯 Python） |

### 6.2 功能对比

| 功能 | Claude Code | claw-code |
|------|-------------|-----------|
| **QueryEngine** | 完整实现 | 骨架实现 |
| **Tool System** | 40+ 工具 | 元数据映射 |
| **Permission** | 4 种模式 | 简化版 |
| **Streaming** | 完整实现 | 骨架实现 |
| **Persistence** | 完整实现 | 简单实现 |

### 6.3 学习价值

| 方面 | 学习价值 |
|------|----------|
| **架构理解** | ⭐⭐⭐⭐⭐ 清晰的分层 |
| **模式学习** | ⭐⭐⭐⭐⭐ 提取了核心模式 |
| **移植参考** | ⭐⭐⭐⭐⭐ 可直接移植 |
| **实现细节** | ⭐⭐ 不包含具体实现 |

---

## 第七章：移植指南

### 7.1 移植到 TypeScript

```typescript
// QueryEngineConfig
interface QueryEngineConfig {
  maxTurns: number;
  maxBudgetTokens: number;
  compactAfterTurns: number;
  structuredOutput: boolean;
}

// TurnResult
interface TurnResult {
  prompt: string;
  output: string;
  matchedCommands: string[];
  matchedTools: string[];
  permissionDenials: PermissionDenial[];
  usage: UsageSummary;
  stopReason: 'completed' | 'max_turns_reached' | 'max_budget_reached';
}

// QueryEnginePort
class QueryEnginePort {
  private config: QueryEngineConfig;
  private messages: string[] = [];
  private transcriptStore: TranscriptStore = new TranscriptStore();
  
  submitMessage(
    prompt: string,
    matchedCommands: string[] = [],
    matchedTools: string[] = [],
    deniedTools: PermissionDenial[] = []
  ): TurnResult {
    // 检查 turn 限制
    if (this.messages.length >= this.config.maxTurns) {
      return { stopReason: 'max_turns_reached', ... };
    }
    // ...
  }
}
```

### 7.2 移植到 Go

```go
type QueryEngineConfig struct {
    MaxTurns          int
    MaxBudgetTokens   int
    CompactAfterTurns int
    StructuredOutput  bool
}

type TurnResult struct {
    Prompt             string
    Output             string
    MatchedCommands    []string
    MatchedTools       []string
    PermissionDenials  []PermissionDenial
    Usage              UsageSummary
    StopReason         string
}

type QueryEnginePort struct {
    config         QueryEngineConfig
    messages       []string
    transcriptStore *TranscriptStore
}

func (q *QueryEnginePort) SubmitMessage(
    prompt string,
    matchedCommands []string,
    matchedTools []string,
    deniedTools []PermissionDenial,
) *TurnResult {
    // ...
}
```

---

## 第八章：测试覆盖

### 8.1 测试分类

| 测试类型 | 数量 | 覆盖内容 |
|----------|------|----------|
| **单元测试** | 26 | 核心流程 |
| **CLI 测试** | 15 | 命令行接口 |
| **集成测试** | 5 | 端到端流程 |

### 8.2 关键测试用例

```python
def test_bootstrap_session_tracks_turn_state(self) -> None:
    from src.runtime import PortRuntime
    
    session = PortRuntime().bootstrap_session('review MCP tool', limit=5)
    self.assertGreaterEqual(len(session.turn_result.matched_tools), 1)
    self.assertIn('Prompt:', session.turn_result.output)
    self.assertGreaterEqual(session.turn_result.usage.input_tokens, 1)

def test_turn_loop_cli_runs(self) -> None:
    result = subprocess.run(
        [sys.executable, '-m', 'src.main', 'turn-loop', 'review MCP tool', '--max-turns', '2'],
        capture_output=True, text=True,
    )
    self.assertIn('## Turn 1', result.stdout)
    self.assertIn('stop_reason=', result.stdout)
```

---

## 第九章：总结与建议

### 9.1 架构亮点

| 亮点 | 说明 |
|------|------|
| **清晰的分层** | CLI → Runtime → QueryEngine → Execution |
| **简洁的数据类** | dataclass + frozen，类型安全 |
| **管道模型** | 数据流清晰，易于扩展 |
| **完整的 Bootstrap** | Prefetch → Setup → Deferred Init |
| **自动压缩** | Token 预算 + 历史压缩 |

### 9.2 可直接借鉴的模式

| 模式 | 应用场景 |
|------|----------|
| **QueryEnginePort** | 任何 LLM 应用 |
| **ExecutionRegistry** | 工具/命令管理 |
| **ToolPermissionContext** | 权限控制 |
| **TranscriptStore** | 对话历史管理 |
| **HistoryLog** | 操作审计 |
| **Bootstrap 流程** | 应用启动 |

### 9.3 不建议直接复制

| 原因 | 说明 |
|------|------|
| **非完整实现** | 只有骨架，无具体逻辑 |
| **Python 特化** | dataclass 等 Python 特性 |
| **模拟数据** | 预取等是模拟的 |

### 9.4 学习路径建议

```
1. 理解 PortRuntime 的职责划分
2. 学习 QueryEnginePort 的消息处理
3. 研究 Bootstrap 流程的阶段划分
4. 借鉴数据类的设计模式
5. 参考测试用例理解核心流程
```

---

## 附录

### A. 文件统计

| 文件 | 行数 | 说明 |
|------|------|------|
| runtime.py | 156 | 运行时核心 |
| query_engine.py | 130 | 查询引擎 |
| setup.py | 80 | 启动流程 |
| execution_registry.py | 52 | 执行注册 |
| tools.py | 110 | 工具管理 |
| commands.py | 100 | 命令管理 |
| permissions.py | 25 | 权限控制 |
| transcript.py | 25 | 转录存储 |
| models.py | 50 | 数据模型 |

### B. 命令行接口

```
python -m src.main summary              # 工作区摘要
python -m src.main bootstrap <prompt>   # 启动会话
python -m src.main turn-loop <prompt>   # 多轮执行
python -m src.main commands             # 命令列表
python -m src.main tools                # 工具列表
python -m src.main route <prompt>       # 路由测试
python -m src.main setup-report         # 启动报告
```

### C. 参考资料

- claw-code 源码：`/root/claw-code/`
- Claude Code 研究：`/root/.openclaw/workspace/docs/Claude_Code_Framework_Research.md`

---

*研究报告 v1.0 - 2026-04-01*
*作者：桃子 🍑*