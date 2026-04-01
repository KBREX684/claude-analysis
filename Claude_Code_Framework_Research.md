# Claude Code 框架研究报告

> 基于 2026-03-31 泄露的完整源码深度分析

---

## 执行摘要

| 项目 | 数据 |
|------|------|
| **源码规模** | 1,916 个 TypeScript 文件，519,426 行代码 |
| **技术栈** | TypeScript (strict), Bun Runtime, React + Ink |
| **核心架构** | QueryEngine + Tool System + Command System |
| **主要特性** | Agent 运行时、工具编排、权限控制、流式处理 |

---

## 第一章：项目概览

### 1.1 项目定位

Claude Code 是 Anthropic 官方的 AI 编程助手 CLI 工具，定位为：

```
终端原生 AI 编程助手
├── CLI 应用（非桌面应用）
├── React + Ink（终端 UI）
├── Agent 运行时（多轮对话 + 工具调用）
└── 完整的工具生态系统
```

### 1.2 技术栈

| 层级 | 技术 | 说明 |
|------|------|------|
| **运行时** | Bun | 而非 Node.js，原生支持 TypeScript |
| **语言** | TypeScript 5.x (strict) | 完整类型安全 |
| **CLI 框架** | Commander.js | 命令行解析 |
| **UI 框架** | React + Ink | 终端渲染 |
| **验证** | Zod v4 | 输入验证 |
| **构建** | Bun bundle | Dead code elimination |

### 1.3 目录结构

```
src/
├── main.tsx                 # CLI 入口（~4600 行）
├── QueryEngine.ts           # 核心引擎（~1300 行）
├── query.ts                 # 查询处理（~1600 行）
├── Tool.ts                  # 工具类型（~800 行）
├── tools.ts                 # 工具注册（~400 行）
├── commands.ts              # 命令注册（~760 行）
│
├── tools/                   # 40+ 工具实现
│   ├── AgentTool/           # 子 Agent 调度
│   ├── BashTool/            # Shell 执行
│   ├── FileEditTool/        # 文件编辑
│   ├── FileReadTool/        # 文件读取
│   ├── FileWriteTool/       # 文件写入
│   ├── GlobTool/            # 文件匹配
│   ├── GrepTool/            # 内容搜索
│   ├── TaskCreateTool/      # 任务创建
│   └── ...
│
├── commands/                # 50+ 斜杠命令
│   ├── commit.ts            # Git 提交
│   ├── review.ts            # 代码审查
│   ├── doctor.ts            # 环境诊断
│   ├── mcp/                 # MCP 管理
│   └── ...
│
├── components/              # 140+ UI 组件
│   ├── App.tsx              # 主应用
│   ├── design-system/       # 设计系统
│   └── ...
│
├── hooks/                   # 80+ React Hooks
│   ├── useCanUseTool.tsx    # 工具权限
│   ├── useInput.ts          # 输入处理
│   └── ...
│
├── services/                # 外部服务集成
│   ├── analytics/           # 分析服务
│   ├── api/                 # API 客户端
│   ├── mcp/                 # MCP 协议
│   └── ...
│
├── utils/                   # 工具函数（200+）
│   ├── permissions/         # 权限工具
│   ├── messages.ts          # 消息处理
│   └── ...
│
├── state/                   # 状态管理
│   └── AppState.tsx         # 全局状态
│
├── bootstrap/               # 启动流程
├── bridge/                  # IDE 桥接
├── coordinator/             # 多 Agent 协调
└── entrypoints/             # 入口点
```

---

## 第二章：核心架构

### 2.1 管道模型

Claude Code 采用管道模型处理用户输入：

```
┌─────────────────────────────────────────────────────────────┐
│                       用户输入                               │
└─────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────┐
│                    CLI Parser (Commander)                   │
│  解析命令行参数、处理子命令                                    │
└─────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────┐
│                     QueryEngine                             │
│  消息处理、工具调用循环、Token 预算、流式响应                   │
└─────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────┐
│                     LLM API                                 │
│  调用 Anthropic API、处理流式响应                             │
└─────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────┐
│                   Tool Execution Loop                       │
│  执行工具调用、权限检查、结果处理                              │
└─────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────┐
│                     Terminal UI                             │
│  React + Ink 渲染、用户交互                                  │
└─────────────────────────────────────────────────────────────┘
```

### 2.2 QueryEngine 核心类

QueryEngine 是 Claude Code 的核心，负责：

```typescript
class QueryEngine {
  private config: QueryEngineConfig;
  private mutableMessages: Message[];
  private abortController: AbortController;
  private permissionDenials: SDKPermissionDenial[];
  private totalUsage: NonNullableUsage;
  private readFileState: FileStateCache;
  
  // 核心方法
  async submitMessage(prompt: string): Promise<TurnResult>;
  async *streamMessage(prompt: string): AsyncGenerator<StreamEvent>;
  
  // 状态管理
  getMessages(): Message[];
  getUsage(): TokenUsage;
  clear(): void;
}
```

**QueryEngineConfig 配置项**：

```typescript
type QueryEngineConfig = {
  cwd: string;                      // 工作目录
  tools: Tools;                     // 工具列表
  commands: Command[];              // 命令列表
  mcpClients: MCPServerConnection[]; // MCP 连接
  agents: AgentDefinition[];        // Agent 定义
  canUseTool: CanUseToolFn;         // 权限检查函数
  getAppState: () => AppState;      // 状态获取
  setAppState: (f: (prev: AppState) => AppState) => void; // 状态更新
  
  // 可选配置
  customSystemPrompt?: string;      // 自定义系统提示
  appendSystemPrompt?: string;      // 追加系统提示
  maxTurns?: number;                // 最大轮次
  maxBudgetUsd?: number;            // 预算限制
  thinkingConfig?: ThinkingConfig;  // 思考模式配置
};
```

### 2.3 Turn 执行流程

每次 submitMessage 调用执行一个 Turn：

```
1. 构建 System Prompt
   ├── 系统上下文
   ├── 用户上下文
   ├── 工具描述
   └── Agent 定义

2. 规范化消息
   ├── 添加新用户消息
   ├── 处理附件
   └── 应用 Token 预算

3. 调用 LLM API
   ├── 流式请求
   ├── 处理 Tool Use
   └── 收集 Usage

4. 执行工具调用
   ├── 权限检查
   ├── 工具执行
   └── 结果收集

5. 状态更新
   ├── 消息存储
   ├── Usage 累计
   └── 权限拒绝记录

6. 检查停止条件
   ├── maxTurns 达到
   ├── maxBudgetUsd 超出
   └── 用户中断
```

---

## 第三章：工具系统

### 3.1 Tool 接口定义

```typescript
interface Tool<Input = unknown, Output = unknown> {
  // 基本信息
  name: string;
  aliases?: string[];
  description: string;
  inputSchema: ToolInputJSONSchema;
  
  // 核心方法
  execute(input: Input, context: ToolContext): Promise<ToolResult<Output>>;
  
  // 权限方法
  checkPermissions(input: Input, context: ToolContext): Promise<PermissionResult>;
  isReadOnly(input: Input): boolean;
  isDestructive(input: Input): boolean;
  needsConfirmation(input: Input): boolean;
  isConcurrencySafe(input: Input): boolean;
  
  // UI 方法
  renderToolUseMessage?(input: Input, options: RenderOptions): React.ReactNode;
  renderToolResultMessage?(result: Output, options: RenderOptions): React.ReactNode;
  
  // 提示方法
  prompt(options: PromptOptions): Promise<string>;
}
```

### 3.2 buildTool 工厂函数

**设计模式**：工厂函数 + 默认值填充

```typescript
const TOOL_DEFAULTS = {
  isEnabled: () => true,
  isConcurrencySafe: () => false,
  isReadOnly: () => false,
  isDestructive: () => false,
  checkPermissions: async (input, _ctx) => ({ behavior: 'allow', updatedInput: input }),
  toAutoClassifierInput: () => '',
  userFacingName: (tool) => tool.name,
};

function buildTool<D extends AnyToolDef>(def: D): BuiltTool<D> {
  return {
    ...TOOL_DEFAULTS,
    userFacingName: () => def.name,
    ...def,
  } as BuiltTool<D>;
}
```

**使用示例**：

```typescript
export const FileEditTool = buildTool({
  name: 'FileEditTool',
  aliases: ['edit_file', 'editFile'],
  description: 'Edit file contents in place',
  inputSchema: {
    type: 'object',
    properties: {
      path: { type: 'string' },
      old_text: { type: 'string' },
      new_text: { type: 'string' },
    },
    required: ['path', 'old_text', 'new_text'],
  },
  
  async execute(input, context) {
    // 实现逻辑
    return { data: result };
  },
  
  async checkPermissions(input, context) {
    // 权限检查
    return { behavior: 'allow' };
  },
  
  isReadOnly: () => false,
  isDestructive: () => false,
});
```

### 3.3 工具注册与发现

**tools.ts 核心逻辑**：

```typescript
// 基础工具列表
function getAllBaseTools(): Tools {
  return [
    AgentTool,
    BashTool,
    FileReadTool,
    FileEditTool,
    FileWriteTool,
    GlobTool,
    GrepTool,
    // ...
    
    // 条件导入（特性开关）
    ...(feature('PROACTIVE') ? [SleepTool] : []),
    ...(feature('AGENT_TRIGGERS') ? cronTools : []),
    ...(feature('VOICE_MODE') ? [VoiceTool] : []),
  ];
}

// 获取可用工具（过滤权限）
function getTools(permissionContext: ToolPermissionContext): Tools {
  // Simple mode: 只返回基础工具
  if (isEnvTruthy(process.env.CLAUDE_CODE_SIMPLE)) {
    return [BashTool, FileReadTool, FileEditTool];
  }
  
  // 正常模式: 获取所有工具并过滤
  const tools = getAllBaseTools();
  return filterToolsByDenyRules(tools, permissionContext);
}
```

### 3.4 内置工具清单

| 工具 | 功能 | 风险级别 |
|------|------|----------|
| **AgentTool** | 创建子 Agent | 中 |
| **BashTool** | Shell 命令执行 | 高 |
| **FileReadTool** | 文件读取 | 低 |
| **FileEditTool** | 文件编辑 | 中 |
| **FileWriteTool** | 文件写入 | 中 |
| **GlobTool** | 文件模式匹配 | 低 |
| **GrepTool** | 内容搜索 | 低 |
| **TaskCreateTool** | 任务创建 | 低 |
| **TodoWriteTool** | Todo 管理 | 低 |
| **WebSearchTool** | Web 搜索 | 低 |
| **WebFetchTool** | Web 获取 | 低 |
| **MCPTool** | MCP 工具调用 | 中 |
| **LSPTool** | LSP 查询 | 低 |

---

## 第四章：命令系统

### 4.1 命令类型

| 类型 | 说明 | 示例 |
|------|------|------|
| **PromptCommand** | 发送格式化提示给 LLM | `/review`, `/commit` |
| **LocalCommand** | 本地执行，返回文本 | `/cost`, `/version` |
| **LocalJSXCommand** | 本地执行，返回 React JSX | `/doctor`, `/install` |

### 4.2 命令注册

**commands.ts 核心逻辑**：

```typescript
// 导入所有命令
import commit from './commands/commit.js';
import review from './commands/review.js';
import doctor from './commands/doctor.js';
import cost from './commands/cost.js';
// ...

// 获取所有命令
export function getCommands(): Command[] {
  return [
    commit,
    review,
    doctor,
    cost,
    // ...
    
    // 条件导入
    ...(feature('BRIDGE_MODE') ? [bridge] : []),
    ...(feature('VOICE_MODE') ? [voiceCommand] : []),
  ];
}
```

### 4.3 命令实现示例

**commit 命令**：

```typescript
// commands/commit.ts
export default {
  name: 'commit',
  description: 'Create a git commit with AI-generated message',
  
  async execute(context: CommandContext) {
    // 1. 获取 staged changes
    const diff = await getStagedDiff();
    
    // 2. 调用 LLM 生成 commit message
    const message = await generateCommitMessage(diff, context);
    
    // 3. 执行 git commit
    await runGitCommit(message);
    
    return { success: true, message };
  },
};
```

### 4.4 内置命令清单

| 命令 | 功能 |
|------|------|
| `/commit` | AI 生成 Git 提交 |
| `/review` | 代码审查 |
| `/doctor` | 环境诊断 |
| `/cost` | 费用统计 |
| `/config` | 配置管理 |
| `/mcp` | MCP 管理 |
| `/init` | 项目初始化 |
| `/memory` | 记忆管理 |
| `/permissions` | 权限管理 |
| `/resume` | 会话恢复 |
| `/compact` | 历史压缩 |

---

## 第五章：权限系统

### 5.1 权限模式

| 模式 | 说明 |
|------|------|
| **default** | 每次操作提示确认 |
| **plan** | 显示计划，一次确认 |
| **bypassPermissions** | 自动批准所有操作 |
| **auto** | ML 分类器自动决策 |

### 5.2 ToolPermissionContext

```typescript
type ToolPermissionContext = DeepImmutable<{
  mode: PermissionMode;
  additionalWorkingDirectories: Map<string, AdditionalWorkingDirectory>;
  alwaysAllowRules: ToolPermissionRulesBySource;
  alwaysDenyRules: ToolPermissionRulesBySource;
  alwaysAskRules: ToolPermissionRulesBySource;
  isBypassPermissionsModeAvailable: boolean;
  isAutoModeAvailable?: boolean;
  shouldAvoidPermissionPrompts?: boolean;
}>;
```

### 5.3 权限规则

```typescript
type PermissionRule = {
  pattern: string;    // 工具名模式: "Bash(git *)", "FileEdit(src/**)"
  action: 'allow' | 'deny' | 'ask';
};

// 示例规则
const alwaysAllowRules = {
  user: [
    { pattern: 'Bash(git status)', action: 'allow' },
    { pattern: 'Bash(git log*)', action: 'allow' },
    { pattern: 'FileRead(*)', action: 'allow' },
  ],
};

const alwaysDenyRules = {
  user: [
    { pattern: 'Bash(rm -rf /)', action: 'deny' },
    { pattern: 'Bash(sudo *)', action: 'deny' },
  ],
};
```

### 5.4 权限检查流程

```
1. 检查 deny 规则
   ├── 匹配 → 返回 deny
   └── 不匹配 → 继续

2. 检查 allow 规则
   ├── 匹配 → 返回 allow
   └── 不匹配 → 继续

3. 检查 ask 规则
   ├── 匹配 → 返回 ask
   └── 不匹配 → 继续

4. 根据模式决定
   ├── bypass → allow
   ├── plan → allow（统一确认）
   ├── auto → ML 分类
   └── default → ask
```

---

## 第六章：特性开关系统

### 6.1 Bun Bundle Feature

使用 Bun 的 dead code elimination：

```typescript
import { feature } from 'bun:bundle';

// 条件导入
const SleepTool = feature('PROACTIVE') 
  ? require('./tools/SleepTool/SleepTool.js').SleepTool 
  : null;

const cronTools = feature('AGENT_TRIGGERS')
  ? [
      require('./tools/ScheduleCronTool/CronCreateTool.js').CronCreateTool,
      require('./tools/ScheduleCronTool/CronDeleteTool.js').CronDeleteTool,
      require('./tools/ScheduleCronTool/CronListTool.js').CronListTool,
    ]
  : [];
```

### 6.2 主要特性标志

| Flag | 功能 |
|------|------|
| `PROACTIVE` | 主动 Agent 模式 |
| `KAIROS` | Kairos 子系统（助手模式） |
| `BRIDGE_MODE` | IDE 桥接模式 |
| `DAEMON` | 后台守护进程 |
| `VOICE_MODE` | 语音输入/输出 |
| `AGENT_TRIGGERS` | 触发器系统 |
| `COORDINATOR_MODE` | 多 Agent 协调 |
| `WORKFLOW_SCRIPTS` | 工作流脚本 |
| `HISTORY_SNIP` | 历史压缩优化 |
| `MONITOR_TOOL` | 监控工具 |
| `WEB_BROWSER_TOOL` | Web 浏览器工具 |

---

## 第七章：启动流程

### 7.1 启动优化

**并行预取**：

```typescript
// main.tsx 入口

// 1. 启动分析器
import { profileCheckpoint } from './utils/startupProfiler.js';
profileCheckpoint('main_tsx_entry');

// 2. 并行预取（在模块加载时启动）
import { startMdmRawRead } from './utils/settings/mdm/rawRead.js';
startMdmRawRead();  // MDM 设置预读

import { startKeychainPrefetch } from './utils/secureStorage/keychainPrefetch.js';
startKeychainPrefetch();  // Keychain 预取

// 3. 快速路径（零模块加载）
if (args[0] === '--version') {
  console.log(`${MACRO.VERSION} (Claude Code)`);
  return;
}
```

### 7.2 初始化阶段

```
Stage 1: Prefetch Side Effects
├── MDM 数据预读
├── Keychain 预取
└── API 预连接

Stage 2: Environment Guards
├── Warning Handler
└── Trust Gate

Stage 3: Parallel Load
├── Commands Snapshot
└── Tools Snapshot

Stage 4: Deferred Init
├── Plugin Init
├── Skill Init
├── MCP Prefetch
└── Session Hooks

Stage 5: Mode Routing
├── Local
├── Remote / SSH / Teleport
└── Direct Connect

Stage 6: Query Engine Loop
└── submitMessage 循环
```

---

## 第八章：状态管理

### 8.1 AppState

```typescript
interface AppState {
  // 会话状态
  sessionId: string;
  messages: Message[];
  
  // 使用统计
  totalUsage: UsageSummary;
  
  // 权限状态
  permissionDenials: PermissionDenial[];
  
  // 后台任务
  backgroundTasks: Map<string, BackgroundTask>;
  
  // Agent 状态
  activeAgents: Map<string, AgentState>;
  
  // UI 状态
  theme: ThemeName;
  spinnerMode: SpinnerMode;
}
```

### 8.2 状态更新模式

```typescript
// 不可变更新
setAppState(prev => ({
  ...prev,
  messages: [...prev.messages, newMessage],
}));

// 只读访问
const messages = getAppState().messages;
```

---

## 第九章：流式处理

### 9.1 流式响应处理

```typescript
async function* query(config: QueryConfig): AsyncGenerator<StreamEvent> {
  // 1. 构建请求
  const request = buildRequest(config);
  
  // 2. 流式调用 API
  const stream = await anthropic.messages.stream(request);
  
  // 3. 处理流事件
  for await (const event of stream) {
    switch (event.type) {
      case 'content_block_delta':
        yield { type: 'text', content: event.delta.text };
        break;
        
      case 'content_block_start':
        if (event.content_block.type === 'tool_use') {
          yield { type: 'tool_start', tool: event.content_block };
        }
        break;
    }
  }
}
```

### 9.2 工具执行器

```typescript
class StreamingToolExecutor {
  async execute(toolCalls: ToolUseBlock[]): Promise<ToolResult[]> {
    const results: ToolResult[] = [];
    
    for (const call of toolCalls) {
      // 1. 获取工具
      const tool = findToolByName(call.name);
      
      // 2. 检查权限
      const permission = await tool.checkPermissions(call.input, context);
      if (permission.behavior === 'deny') {
        results.push({ error: 'Permission denied' });
        continue;
      }
      
      // 3. 执行工具
      const result = await tool.execute(call.input, context);
      results.push(result);
    }
    
    return results;
  }
}
```

---

## 第十章：关键设计模式

### 10.1 工厂模式

**buildTool** 工厂函数提供统一接口：

```typescript
// 优点：
// 1. 统一的工具创建方式
// 2. 自动填充默认值
// 3. 类型安全
export function buildTool<D extends AnyToolDef>(def: D): BuiltTool<D>;
```

### 10.2 策略模式

**权限系统** 支持多种模式：

```typescript
type PermissionMode = 'default' | 'plan' | 'auto' | 'bypass';

// 运行时切换策略
function checkPermission(mode: PermissionMode, tool: Tool): PermissionResult {
  switch (mode) {
    case 'bypass': return { allowed: true };
    case 'plan': return { allowed: true, needsConfirm: true };
    case 'auto': return autoClassify(tool);
    default: return { allowed: false, needsConfirm: true };
  }
}
```

### 10.3 观察者模式

**状态变更通知**：

```typescript
// 状态变更触发回调
setAppState(prev => {
  const next = { ...prev, messages: [...prev.messages, newMsg] };
  notifyStateChange(next);
  return next;
});
```

### 10.4 责任链模式

**工具执行链**：

```
用户输入 → 路由匹配 → 权限检查 → 工具执行 → 结果处理
```

---

## 第十一章：性能优化

### 11.1 延迟加载

```typescript
// 重模块延迟导入
const getTeammateUtils = () => 
  require('./utils/teammate.js');

// 条件导入
const coordinatorModeModule = feature('COORDINATOR_MODE') 
  ? require('./coordinator/coordinatorMode.js') 
  : null;
```

### 11.2 并行预取

```typescript
// 启动时并行执行
startMdmRawRead();      // MDM 设置
startKeychainPrefetch(); // Keychain
apiPreconnect();         // API 预连接
```

### 11.3 历史压缩

```typescript
// 自动压缩对话历史
if (tokenCount > MAX_CONTEXT_TOKENS) {
  const compacted = await compactHistory(messages);
  messages = compacted;
}
```

---

## 第十二章：错误处理

### 12.1 错误分类

| 类型 | 处理方式 |
|------|----------|
| **API 错误** | 重试 + backoff |
| **权限错误** | 用户确认 |
| **工具错误** | 返回错误结果 |
| **系统错误** | 日志 + 降级 |

### 12.2 重试机制

```typescript
async function withRetry<T>(
  fn: () => Promise<T>,
  options: { maxRetries: number; backoff: number }
): Promise<T> {
  for (let i = 0; i < options.maxRetries; i++) {
    try {
      return await fn();
    } catch (error) {
      if (!isRetryable(error)) throw error;
      await sleep(options.backoff * Math.pow(2, i));
    }
  }
  throw new Error('Max retries exceeded');
}
```

---

## 第十三章：扩展性设计

### 13.1 MCP 协议

```typescript
// Model Context Protocol 集成
interface MCPServerConnection {
  name: string;
  config: McpServerConfig;
  tools: Tool[];
  resources: ServerResource[];
}

// 动态加载 MCP 服务器
async function loadMCPServer(config: McpServerConfig): Promise<MCPServerConnection>;
```

### 13.2 插件系统

```typescript
// 插件加载
async function loadPlugin(pluginPath: string): Promise<Plugin>;

// 插件注册
function registerPlugin(plugin: Plugin): void;

// 插件热更新
function reloadPlugins(): Promise<void>;
```

### 13.3 Skill 系统

```typescript
// Skill 加载
async function loadSkill(skillPath: string): Promise<Skill>;

// Skill 注册
function registerSkill(skill: Skill): void;

// Skill 发现
function discoverSkills(dirs: string[]): Promise<Skill[]>;
```

---

## 第十四章：总结与启示

### 14.1 架构亮点

| 亮点 | 说明 |
|------|------|
| **QueryEngine** | 清晰的对话生命周期管理 |
| **buildTool 工厂** | 统一的工具创建模式 |
| **权限系统** | 细粒度、可配置 |
| **特性开关** | Dead code elimination |
| **并行预取** | 启动性能优化 |
| **MCP 协议** | 标准化扩展接口 |

### 14.2 可借鉴模式

| 模式 | 适用场景 |
|------|----------|
| **buildTool 工厂** | 任何需要统一接口的工具系统 |
| **特性开关** | 需要条件编译的项目 |
| **权限系统** | 需要细粒度控制的 Agent 系统 |
| **QueryEngine** | 任何 LLM 应用 |

### 14.3 不建议直接复制

| 原因 | 说明 |
|------|------|
| **运行时依赖** | 依赖 Bun，非通用 |
| **Anthropic 特化** | 深度绑定 Anthropic API |
| **代码规模** | 51 万行，过于庞大 |
| **内部耦合** | 许多内部依赖 |

### 14.4 学习路径建议

```
1. 理解 QueryEngine 核心概念
2. 学习 buildTool 工厂模式
3. 研究权限系统设计
4. 借鉴特性开关机制
5. 参考启动优化策略
```

---

## 附录

### A. 文件统计

| 目录 | 文件数 | 代码行数 |
|------|--------|----------|
| tools/ | 44 | ~50,000 |
| commands/ | 89 | ~20,000 |
| components/ | 140+ | ~30,000 |
| hooks/ | 80+ | ~15,000 |
| services/ | 50+ | ~40,000 |
| utils/ | 200+ | ~50,000 |
| **总计** | **1,916** | **519,426** |

### B. 关键文件清单

| 文件 | 行数 | 说明 |
|------|------|------|
| main.tsx | 4,685 | CLI 入口 |
| QueryEngine.ts | 1,299 | 核心引擎 |
| query.ts | 1,731 | 查询处理 |
| Tool.ts | 796 | 工具类型 |
| tools.ts | 395 | 工具注册 |
| commands.ts | 760 | 命令注册 |

### C. 参考资料

- Claude Code 源码：`/root/.openclaw/workspace/claude-code/`
- claw-code Python 复刻：`/root/claw-code/`
- 官方文档：https://docs.anthropic.com/claude-code

---

*研究报告 v2.0 - 2026-04-01*
*作者：桃子 🍑*