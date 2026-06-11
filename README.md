# 机器人编程游戏 - 执行流程详解

## 目录

1. [项目概述](#项目概述)
2. [整体架构](#整体架构)
3. [完整执行流程](#完整执行流程)
4. [执行引擎详解](#执行引擎详解)
5. [指令块处理机制](#指令块处理机制)
6. [执行状态管理](#执行状态管理)
7. [胜利与失败条件检测](#胜利与失败条件检测)
8. [组件间数据传递与协调](#组件间数据传递与协调)
9. [核心数据结构](#核心数据结构)

---

## 项目概述

这是一个基于 React + TypeScript + Vite 构建的可视化编程教育游戏。玩家通过拖拽指令块组成程序，控制机器人在网格地图上移动，收集星星并到达终点。游戏包含35个预设关卡，支持关卡编辑器和自定义关卡分享。

---

## 整体架构

项目采用**分层架构**设计，主要分为以下几层：

```
┌─────────────────────────────────────────┐
│           UI 层 (React 组件)            │
│  GameScreen / ProgramArea / GameGrid   │
├─────────────────────────────────────────┤
│           引擎层 (纯逻辑)               │
│  GameEngine / blocks / blockUtils      │
├─────────────────────────────────────────┤
│           数据层                        │
│  levels / storage / types              │
└─────────────────────────────────────────┘
```

### 核心文件结构

| 文件路径 | 职责 |
|---------|------|
| [src/App.tsx](file:///d:/code/gy/50/50-未归类-22/50-未归类-22/src/App.tsx) | 应用入口，管理游戏模式切换 |
| [src/components/GameScreen.tsx](file:///d:/code/gy/50/50-未归类-22/50-未归类-22/src/components/GameScreen.tsx) | 游戏主界面，协调运行逻辑 |
| [src/components/blocks/ProgramArea.tsx](file:///d:/code/gy/50/50-未归类-22/50-未归类-22/src/components/blocks/ProgramArea.tsx) | 程序编辑区，管理指令块拖拽 |
| [src/components/game/GameGrid.tsx](file:///d:/code/gy/50/50-未归类-22/50-未归类-22/src/components/game/GameGrid.tsx) | 游戏网格渲染 |
| [src/engine/GameEngine.ts](file:///d:/code/gy/50/50-未归类-22/50-未归类-22/src/engine/GameEngine.ts) | **核心执行引擎** |
| [src/engine/blocks.ts](file:///d:/code/gy/50/50-未归类-22/50-未归类-22/src/engine/blocks.ts) | 指令块配置定义 |
| [src/engine/blockUtils.ts](file:///d:/code/gy/50/50-未归类-22/50-未归类-22/src/engine/blockUtils.ts) | 指令块操作工具函数 |
| [src/engine/levels.ts](file:///d:/code/gy/50/50-未归类-22/50-未归类-22/src/engine/levels.ts) | 关卡数据 |
| [src/engine/types.ts](file:///d:/code/gy/50/50-未归类-22/50-未归类-22/src/engine/types.ts) | TypeScript 类型定义 |
| [src/engine/storage.ts](file:///d:/code/gy/50/50-未归类-22/50-未归类-22/src/engine/storage.ts) | 本地存储管理 |

---

## 完整执行流程

### 第一阶段：程序构建（玩家拖拽指令块）

在玩家点击运行按钮之前，需要先通过拖拽构建程序：

1. **指令面板** ([BlockPalette.tsx](file:///d:/code/gy/50/50-未归类-22/50-未归类-22/src/components/blocks/BlockPalette.tsx)) 显示可用的指令块
2. 玩家从面板拖拽指令块到**程序区域** ([ProgramArea.tsx](file:///d:/code/gy/50/50-未归类-22/50-未归类-22/src/components/blocks/ProgramArea.tsx))
3. 使用 `@dnd-kit` 库处理拖拽交互
4. 每次拖拽结束后，通过 [blockUtils.ts](file:///d:/code/gy/50/50-未归类-22/50-未归类-22/src/engine/blockUtils.ts) 中的工具函数更新程序结构
5. 最终形成 `ProgramBlock[]` 数组，存储在 `mainBlocks` 状态中

### 第二阶段：点击运行按钮

当玩家点击 **▶️ 运行** 按钮时，触发以下流程：

#### 步骤1：触发运行函数

```
玩家点击"运行"按钮
    ↓
GameScreen.tsx 中的 runProgram() 被调用
    ↓
检查 mainBlocks 是否为空
    ↓
调用 generateExecutionPlan(level, program)
```

**关键代码位置**：[GameScreen.tsx 第126-138行](file:///d:/code/gy/50/50-未归类-22/50-未归类-22/src/components/GameScreen.tsx#L126-L138)

#### 步骤2：生成执行计划

`generateExecutionPlan` 是整个游戏的核心函数，它**一次性预计算所有执行步骤**，形成一个完整的执行步骤数组。

> 💡 **设计特点**：采用"预计算 + 逐帧播放"的模式，而非实时解释执行。
> - 优点：可以支持单步调试、回退、进度显示
> - 缺点：无法动态交互（本游戏不需要）

**关键代码位置**：[GameEngine.ts 第156-322行](file:///d:/code/gy/50/50-未归类-22/50-未归类-22/src/engine/GameEngine.ts#L156-L322)

生成执行计划的过程：

```
初始化 ExecutionState (status: idle)
    ↓
将初始状态加入 steps 数组（第0步）
    ↓
从 program.main 中提取函数定义到 functions 对象
    ↓
过滤掉函数定义，得到主程序块 mainBlocks
    ↓
递归执行每个主程序块 (executeBlock)
    ↓
每执行一个动作就记录一个状态快照到 steps
    ↓
全部执行完毕后，检测最终胜负状态
    ↓
将最终状态加入 steps 数组
    ↓
返回完整的 ExecutionStep[] 数组
```

#### 步骤3：动画播放

执行计划生成后，UI 层负责逐帧播放：

```
设置 executionSteps 和 currentStepIndex = 0
    ↓
设置 isRunning = true
    ↓
useEffect 监听到 isRunning 变化
    ↓
使用 setTimeout 定时递增 currentStepIndex
    ↓
每次递增触发组件重新渲染
    ↓
GameGrid 根据当前 robotState 更新机器人位置
    ↓
ProgramArea 根据 highlightedBlockId 高亮当前指令
    ↓
直到 currentStepIndex 到达最后一步
    ↓
设置 isRunning = false，显示结果弹窗
```

**关键代码位置**：[GameScreen.tsx 第140-162行](file:///d:/code/gy/50/50-未归类-22/50-未归类-22/src/components/GameScreen.tsx#L140-L162)

---

## 执行引擎详解

### 核心函数：generateExecutionPlan

函数签名：

```typescript
function generateExecutionPlan(
  level: Level,
  program: Program
): ExecutionStep[]
```

该函数接收关卡数据和程序数据，返回一个执行步骤数组。每个步骤包含当时的完整执行状态。

### 内部函数：executeBlock

`executeBlock` 是一个**递归函数**，负责执行单个指令块并更新状态。

**函数签名**：

```typescript
function executeBlock(
  block: ProgramBlock,
  functions: Record<string, ProgramBlock[]>,
  depth: number = 0
): boolean
```

**返回值**：`true` 表示继续执行，`false` 表示执行失败需终止

**关键代码位置**：[GameEngine.ts 第187-288行](file:///d:/code/gy/50/50-未归类-22/50-未归类-22/src/engine/GameEngine.ts#L187-L288)

### 执行流程详解

```
进入 executeBlock(block)
    ↓
┌─ 深度检查：depth > 100 ? → 失败（防止无限递归）
│
├─ 记录当前块为高亮块
│
├─ 将当前状态快照加入 steps 数组（执行前状态）
│
├─ 根据 block.type 分发处理
│   ├─ move      → 移动机器人
│   ├─ turnLeft  → 左转
│   ├─ turnRight → 右转
│   ├─ loop      → 循环执行子块
│   ├─ ifWall    → 条件判断（前方是墙？）
│   ├─ ifStar    → 条件判断（前方有星？）
│   ├─ ifEmpty   → 条件判断（前方可走？）
│   └─ callFunction → 调用函数
│
└─ 将执行后状态快照加入 steps 数组
    ↓
返回 true（成功）或 false（失败）
```

---

## 指令块处理机制

游戏支持 9 种指令块，分为 4 大类：

### 1. 基础指令类

#### move（前进）
- **作用**：机器人向前移动一格
- **处理逻辑**：
  1. 计算前方位置 `getForwardPosition(robot)`
  2. 检查是否可通行 `isWalkable(level, nextPos)`
  3. 不可通行 → 失败（撞墙）
  4. 可通行 → 更新机器人位置
  5. 检查是否踩到星星 → 收集星星
  6. 检查是否踩到陷阱 → 失败
  7. `currentStep++`

**关键代码位置**：[GameEngine.ts 第204-233行](file:///d:/code/gy/50/50-未归类-22/50-未归类-22/src/engine/GameEngine.ts#L204-L233)

#### turnLeft（左转）
- **作用**：机器人向左转 90 度
- **实现**：`direction = (direction + 3) % 4`
- 不消耗步数？实际上 `currentStep++` 会计步

#### turnRight（右转）
- **作用**：机器人向右转 90 度
- **实现**：`direction = (direction + 1) % 4`

### 2. 流程控制类

#### loop（循环）
- **作用**：重复执行内部指令块指定次数
- **处理逻辑**：
  1. 获取重复次数 `repeatCount`（默认 2）
  2. 循环 `count` 次
  3. 每次循环遍历所有子块，递归调用 `executeBlock`
  4. 任何子块失败 → 立即终止并返回 false

**关键代码位置**：[GameEngine.ts 第245-255行](file:///d:/code/gy/50/50-未归类-22/50-未归类-22/src/engine/GameEngine.ts#L245-L255)

### 3. 条件判断类

三种条件块共享相同的处理模式：

#### ifWall / ifStar / ifEmpty
- **作用**：如果条件成立，则执行内部指令
- **处理逻辑**：
  1. 调用 `evaluateCondition(block, robot)` 判断条件
  2. 条件成立 → 递归执行所有子块
  3. 条件不成立 → 跳过，什么也不做

**条件评估函数** `evaluateCondition`：

| 条件类型 | 判断逻辑 |
|---------|---------|
| ifWall | 前方不可行走（墙或越界） |
| ifStar | 前方有未收集的星星 |
| ifEmpty | 前方可以行走（不是墙） |

**关键代码位置**：[GameEngine.ts 第166-185行](file:///d:/code/gy/50/50-未归类-22/50-未归类-22/src/engine/GameEngine.ts#L166-L185)

### 4. 函数类

#### function（定义函数）
- **作用**：定义一个可重复调用的函数
- **特殊处理**：
  - 在 `generateExecutionPlan` 开始阶段，从 `program.main` 中提取所有 `function` 类型的块
  - 将函数体（children）存入 `functions` 对象，以 `functionId` 为键
  - 主程序执行时会跳过 function 块（已过滤）

**关键代码位置**：[GameEngine.ts 第290-297行](file:///d:/code/gy/50/50-未归类-22/50-未归类-22/src/engine/GameEngine.ts#L290-L297)

#### callFunction（调用函数）
- **作用**：调用已定义的函数
- **处理逻辑**：
  1. 根据 `functionId` 从 `functions` 对象中获取函数体
  2. 递归执行函数体内的所有指令块
  3. 深度 +1（防止无限递归调用）

**关键代码位置**：[GameEngine.ts 第270-278行](file:///d:/code/gy/50/50-未归类-22/50-未归类-22/src/engine/GameEngine.ts#L270-L278)

### 嵌套深度保护

为了防止无限递归（如函数调用自身、循环嵌套过深），引擎设置了**100层深度限制**：

- 每次递归调用 `executeBlock` 时 `depth + 1`
- `depth > 100` 时立即失败，错误信息："嵌套层数过深，可能存在无限循环"

---

## 执行状态管理

### 核心状态：ExecutionState

定义在 [types.ts 第88-96行](file:///d:/code/gy/50/50-未归类-22/50-未归类-22/src/engine/types.ts#L88-L96)

```typescript
interface ExecutionState {
  status: ExecutionStatus;       // 执行状态
  robot: RobotState;             // 机器人状态
  collectedStars: Position[];    // 已收集的星星
  currentStep: number;           // 当前执行步数
  totalSteps: number;            // 预估总步数
  error?: string;                // 错误信息
  highlightedBlockId?: string;   // 当前高亮的指令块ID
}
```

### 执行状态枚举

```typescript
type ExecutionStatus = 'idle' | 'running' | 'paused' | 'success' | 'failed';
```

| 状态 | 含义 |
|------|------|
| idle | 空闲，等待运行 |
| running | 正在执行 |
| paused | 已暂停（当前未使用） |
| success | 成功到达终点 |
| failed | 执行失败 |

### 机器人状态

```typescript
interface RobotState {
  position: Position;    // 当前位置 {x, y}
  direction: Direction;  // 朝向 0=上, 1=右, 2=下, 3=左
  stars: Position[];     // 未收集的星星
}
```

> 💡 **设计细节**：`stars` 存储的是**未收集**的星星，而 `collectedStars` 存储的是**已收集**的星星。两者互补。

### 状态快照机制

执行引擎采用**快照式**状态管理：

1. 每执行一个动作之前，记录一次状态快照（用于高亮当前指令块）
2. 每执行一个动作之后，再记录一次状态快照（用于显示执行结果）
3. 所有快照按顺序存入 `steps` 数组

这样设计的好处：
- 可以精确控制动画节奏
- 支持单步调试
- 可以随时跳转到任意步骤
- UI 渲染是纯函数，只需传入当前状态

---

## 胜利与失败条件检测

### 失败条件

执行过程中可能触发的失败：

| 失败原因 | 触发时机 | 错误信息 |
|---------|---------|---------|
| 撞墙 | move 指令前方是墙 | "机器人撞到了障碍物！" |
| 掉入陷阱 | move 指令踩到 pit 格子 | "机器人掉进了陷阱！" |
| 嵌套过深 | 递归深度超过 100 | "嵌套层数过深，可能存在无限循环" |

### 最终胜负检测

所有指令执行完毕后，进行最终检测：

**关键代码位置**：[GameEngine.ts 第303-315行](file:///d:/code/gy/50/50-未归类-22/50-未归类-22/src/engine/GameEngine.ts#L303-L315)

检测逻辑：

```
如果状态不是 failed：
    如果位置 == 终点：
        如果所有星星都收集了 → success
        否则 → failed（"还有 X 颗星星没有收集！"）
    否则 → failed（"机器人没有到达终点！"）
```

**胜利条件（同时满足）**：
1. 机器人位置与终点位置重合
2. 所有星星都已收集（`robot.stars.length === 0`）

### 结果展示

执行完成后，UI 层会显示结果弹窗：

- **成功**：显示🎉、收集的星星数、执行步数、"下一关"按钮
- **失败**：显示😢、错误信息、已收集星星数、"重试"按钮

---

## 组件间数据传递与协调

### 状态提升与单向数据流

游戏遵循 React 的**单向数据流**原则：

```
App.tsx (顶层状态)
    ↓ level, onBack, onNextLevel
GameScreen.tsx (游戏主逻辑)
    ├─ mainBlocks, setMainBlocks ←→ ProgramArea.tsx
    ├─ currentState.robot ←→ GameGrid.tsx
    └─ executionSteps, currentStepIndex (内部状态)
```

### 核心组件协调

#### 1. GameScreen（协调者）

[GameScreen.tsx](file:///d:/code/gy/50/50-未归类-22/50-未归类-22/src/components/GameScreen.tsx) 是游戏的核心协调组件，维护以下状态：

| 状态 | 类型 | 作用 |
|------|------|------|
| mainBlocks | ProgramBlock[] | 程序指令块数组 |
| executionSteps | ExecutionStep[] | 预计算的执行步骤 |
| currentStepIndex | number | 当前播放到第几步 |
| isRunning | boolean | 是否正在播放 |
| showResult | boolean | 是否显示结果弹窗 |
| speed | number | 动画速度（毫秒） |

#### 2. ProgramArea（程序编辑）

[ProgramArea.tsx](file:///d:/code/gy/50/50-未归类-22/50-未归类-22/src/components/blocks/ProgramArea.tsx) 负责：
- 接收 `blocks` 显示指令块
- 通过 `onBlocksChange` 回调向上传递变更
- 接收 `highlightedBlockId` 高亮当前执行的指令
- 处理拖拽交互（使用 @dnd-kit）

#### 3. GameGrid（游戏渲染）

[GameGrid.tsx](file:///d:/code/gy/50/50-未归类-22/50-未归类-22/src/components/game/GameGrid.tsx) 负责：
- 接收 `level` 渲染地图网格
- 接收 `robotState` 渲染机器人位置和朝向
- 接收 `collectedStars` 显示已收集的星星
- 纯展示组件，无内部状态

### 运行时数据流向

当动画播放时，数据流向如下：

```
setCurrentStepIndex(prev => prev + 1)
    ↓
currentState = executionSteps[currentStepIndex].state
    ↓
├─ GameGrid 接收 robotState → 更新机器人位置
├─ ProgramArea 接收 highlightedBlockId → 高亮当前指令
└─ 顶部信息栏 更新星星数和步数显示
```

### 存储层交互

游戏进度通过 [storage.ts](file:///d:/code/gy/50/50-未归类-22/50-未归类-22/src/engine/storage.ts) 持久化到 localStorage：

```
关卡成功完成
    ↓
updateLevelProgress(levelId, stars, steps)
    ↓
读取现有进度 → 比较并更新最佳记录 → 保存到 localStorage
```

---

## 核心数据结构

### ProgramBlock（指令块）

```typescript
interface ProgramBlock {
  id: string;              // 唯一标识（UUID）
  type: BlockType;         // 块类型
  children?: ProgramBlock[]; // 子块（容器块才有）
  repeatCount?: number;    // 循环次数（loop 才有）
  functionId?: string;     // 函数ID（function/callFunction 才有）
}
```

### Program（程序）

```typescript
interface Program {
  main: ProgramBlock[];                    // 主程序
  functions: Record<string, ProgramBlock[]>; // 函数定义表
}
```

### Level（关卡）

```typescript
interface Level {
  id: string;           // 关卡ID
  name: string;         // 关卡名称
  description: string;  // 关卡描述
  difficulty: number;   // 难度等级
  width: number;        // 地图宽度
  height: number;       // 地图高度
  grid: CellType[][];   // 地图网格
  start: Position;      // 起点位置
  startDirection: Direction; // 起始朝向
  goal: Position;       // 终点位置
  stars: Position[];    // 星星位置
  maxBlocks?: number;   // 最大指令块数
  allowedBlocks: BlockType[]; // 允许使用的指令块
  hint?: string;        // 提示
}
```

### ExecutionStep（执行步骤）

```typescript
interface ExecutionStep {
  state: ExecutionState; // 该步骤的完整状态
  blockId?: string;      // 当前执行的指令块ID（用于高亮）
}
```

---

## 总结：完整时序图

```
玩家                   GameScreen              GameEngine              ProgramArea/GameGrid
 │                        │                       │                           │
 │  拖拽指令块构建程序     │                       │                           │
 │ ──────────────────────>│                       │                           │
 │                        │  更新 mainBlocks      │                           │
 │                        │ ────────────────      │                           │
 │                        │                │      │                           │
 │                        │<───────────────┘      │                           │
 │                        │                       │                           │
 │  点击"运行"按钮        │                       │                           │
 │ ──────────────────────>│                       │                           │
 │                        │                       │                           │
 │                        │  runProgram()         │                           │
 │                        │  ────────────────────>│                           │
 │                        │                       │  generateExecutionPlan   │
 │                        │                       │  ────────────────────    │
 │                        │                       │  │ 递归执行每个指令块 │    │
 │                        │                       │  │ 记录每步状态快照  │    │
 │                        │                       │  │ 检测最终胜负      │    │
 │                        │                       │  ────────────────────>   │
 │                        │<──────────────────────│  返回 steps 数组          │
 │                        │                       │                           │
 │                        │  开始动画播放          │                           │
 │                        │  ────────────────     │                           │
 │                        │                │      │                           │
 │                        │  setCurrentStepIndex  │                           │
 │                        │  ────────────────│    │                           │
 │                        │                │  │   │                           │
 │                        │<───────────────┘  │   │                           │
 │                        │                   │   │                           │
 │                        │  传递当前状态      │   │                           │
 │                        │  ───────────────────────────────────────────────>│
 │                        │                   │   │        渲染更新          │
 │                        │                   │   │<──────────────────────────│
 │                        │                   │   │                           │
 │                        │  (重复直到结束)    │   │                           │
 │                        │                   │   │                           │
 │                        │  显示结果弹窗      │   │                           │
 │                        │  ────────────────     │                           │
 │                        │                │      │                           │
 │<───────────────────────│<───────────────┘     │                           │
 │                        │                       │                           │
```

---

## 关键技术要点

1. **预计算执行模式**：一次性生成所有步骤，再逐帧播放，简化了 UI 层逻辑
2. **快照式状态管理**：每步保存完整状态，支持撤销/重做/单步调试
3. **递归执行模型**：通过递归自然处理嵌套结构（循环、条件、函数）
4. **纯函数引擎**：`generateExecutionPlan` 是纯函数，易于测试和调试
5. **单向数据流**：React 状态提升 + 回调函数，数据流向清晰
6. **深度限制保护**：防止无限递归导致的栈溢出
