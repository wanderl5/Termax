# 终端递归分屏实施计划

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 将终端分屏从固定双窗格改为作用于当前窗格的递归分屏，支持连续同向或混合方向新增窗格。

**Architecture:** `splitState.ts`保存递归分屏树并提供不可变纯函数操作；`useSplitManager.ts`负责创建、关闭标签页和更新树；`MainArea.tsx`把树递归计算为叶节点矩形和分隔条矩形，同时保持所有`TerminalTab`处于固定React层级。

**Tech Stack:** TypeScript、React 19、Zustand、Node内置测试运行器、Vite

---

## 文件结构

- 修改`src/features/terminal/splitState.ts`：定义递归树类型、树查询、切分、比例更新、子树移除和布局计算。
- 修改`tests/split-state.test.ts`：为所有纯树操作和嵌套布局增加回归测试。
- 修改`src/features/terminal/useSplitManager.ts`：将按钮操作映射到当前活动叶节点，协调隐藏标签页生命周期。
- 修改`src/app/MainArea.tsx`：渲染任意深度的叶节点布局和多个独立分隔条。
- 修改`src/app/AppLayout.tsx`：使用树中的标签ID检查失效节点，并传递分支比例更新及子树关闭回调。

### 任务1：建立递归分屏树

**文件：**
- 修改：`src/features/terminal/splitState.ts`
- 测试：`tests/split-state.test.ts`

- [ ] **步骤1：编写连续切分失败测试**

在测试中构造首次左右切分，再对右侧叶节点上下切分，断言根方向仍为`horizontal`，右子节点为`vertical`分支，并断言叶节点顺序为`A、B、C`。

- [ ] **步骤2：运行测试并确认旧模型失败**

运行：

```bash
node --experimental-strip-types --test tests/split-state.test.ts
```

预期：新增测试因`splitLeaf`、`collectTabIds`等递归树API不存在而失败。

- [ ] **步骤3：实现最小递归树API**

增加以下公开类型和函数：

```ts
export type SplitDirection = 'horizontal' | 'vertical';

export type SplitNode =
  | { type: 'leaf'; tabId: string }
  | {
      type: 'branch';
      id: string;
      direction: SplitDirection;
      ratio: number;
      first: SplitNode;
      second: SplitNode;
    };

export interface SplitState {
  root: SplitNode;
}

export function createSplitState(
  tabId: string,
  newTabId: string,
  direction: SplitDirection,
  branchId: string,
): SplitState;

export function splitLeaf(
  split: SplitState,
  tabId: string,
  newTabId: string,
  direction: SplitDirection,
  branchId: string,
): SplitState;

export function collectTabIds(node: SplitNode): string[];
```

递归替换必须不可变，只修改包含目标叶节点的路径；未找到目标时返回原状态。

- [ ] **步骤4：运行测试并确认通过**

运行：

```bash
node --experimental-strip-types --test tests/split-state.test.ts
```

预期：首次切分、连续同向切分和混合切分测试全部通过。

### 任务2：补齐树查询、比例更新和关闭折叠

**文件：**
- 修改：`src/features/terminal/splitState.ts`
- 测试：`tests/split-state.test.ts`

- [ ] **步骤1：编写查询和关闭失败测试**

覆盖以下行为：

```ts
isSplitActive(split, 'deep-leaf') === true
updateSplitRatio(split, 'nested-branch', 72)
removeSplitSubtree(split, 'nested-branch', 'second')
removeSplitLeaf(split, 'deep-leaf')
```

断言比例限制在`10～90`，只更新目标分支；移除子树时返回被删除的全部标签ID；删除叶节点后父分支折叠为兄弟节点。

- [ ] **步骤2：运行测试并确认失败**

运行：

```bash
node --experimental-strip-types --test tests/split-state.test.ts
```

预期：新增函数不存在或旧`isSplitActive`只能识别固定两窗格。

- [ ] **步骤3：实现查询和折叠纯函数**

增加以下API：

```ts
export function containsTab(node: SplitNode, tabId: string): boolean;
export function firstTabId(node: SplitNode): string;
export function updateSplitRatio(split: SplitState, branchId: string, ratio: number): SplitState;
export function removeSplitLeaf(
  split: SplitState,
  tabId: string,
): { split: SplitState | null; removedTabIds: string[]; remainingTabId: string };
export function removeSplitSubtree(
  split: SplitState,
  branchId: string,
  side: 'first' | 'second',
): { split: SplitState | null; removedTabIds: string[]; remainingTabId: string };
```

`removeSplitSubtree`删除指定侧并以兄弟节点替换目标分支；结果根节点仅为叶节点时返回`split: null`。

- [ ] **步骤4：运行测试并确认通过**

运行：

```bash
node --experimental-strip-types --test tests/split-state.test.ts
```

预期：全部树操作测试通过。

### 任务3：实现嵌套布局计算

**文件：**
- 修改：`src/features/terminal/splitState.ts`
- 测试：`tests/split-state.test.ts`

- [ ] **步骤1：编写布局失败测试**

使用归一化`0～100`坐标测试`A｜上下排列的B、C`：

```ts
const layout = calculateSplitLayout(split.root);
```

断言`A`为`x=0、y=0、width=50、height=100`，`B`和`C`位于右半区并各占一半高度，同时生成两个方向不同的分隔条。

- [ ] **步骤2：运行测试并确认失败**

运行：

```bash
node --experimental-strip-types --test tests/split-state.test.ts
```

预期：`calculateSplitLayout`不存在。

- [ ] **步骤3：实现布局计算**

增加：

```ts
export interface SplitRect {
  x: number;
  y: number;
  width: number;
  height: number;
}

export interface SplitDivider extends SplitRect {
  branchId: string;
  direction: SplitDirection;
  branchRect: SplitRect;
}

export function calculateSplitLayout(root: SplitNode): {
  panes: Map<string, SplitRect>;
  dividers: SplitDivider[];
};
```

布局使用百分比坐标。分隔条宽度不在纯函数中扣除，由渲染层以4像素覆盖边界，避免嵌套百分比误差。

- [ ] **步骤4：运行测试并确认通过**

运行：

```bash
node --experimental-strip-types --test tests/split-state.test.ts
```

预期：全部布局断言通过。

### 任务4：将管理器接入递归树

**文件：**
- 修改：`src/features/terminal/useSplitManager.ts`
- 修改：`src/app/AppLayout.tsx`

- [ ] **步骤1：改造`doSplit`**

首次切分调用`createSplitState`；已有分屏且活动标签位于树中时调用`splitLeaf`。每次创建新的隐藏标签，继承`config`、`type`、`splitParentId`和`shellPath`，并保持原窗格活动。

- [ ] **步骤2：暴露比例和关闭操作**

管理器返回：

```ts
updateRatio(branchId: string, ratio: number): void
closePane(tabId?: string): void
closeBranchSide(branchId: string, side: 'first' | 'second'): void
```

删除树节点后移除结果中的隐藏标签页；若活动标签被删除，激活`remainingTabId`。

- [ ] **步骤3：更新失效标签检查**

`AppLayout.tsx`使用`collectTabIds(split.root)`检查树内标签是否仍存在。发现外部关闭的叶节点时调用`closePane(missingTabId)`折叠树，而不是直接退出全部分屏。

- [ ] **步骤4：运行类型检查**

运行：

```bash
pnpm exec tsc -b --pretty false
```

预期：管理器与布局组件尚未完全接入时，只允许出现`MainArea`旧属性相关错误；不得出现树API类型错误。

### 任务5：渲染任意深度分屏和局部分隔条

**文件：**
- 修改：`src/app/MainArea.tsx`
- 修改：`src/app/AppLayout.tsx`

- [ ] **步骤1：替换固定双窗格判断**

使用`calculateSplitLayout(split.root)`获取当前树的窗格和分隔条。叶节点对应的包装层使用：

```ts
{
  position: 'absolute',
  left: `${rect.x}%`,
  top: `${rect.y}%`,
  width: `${rect.width}%`,
  height: `${rect.height}%`,
}
```

不在当前树中的终端继续保持挂载并设置`visibility: hidden`和`pointerEvents: none`。

- [ ] **步骤2：渲染多个分隔条**

每个分隔条根据自身`direction`和边界坐标定位。鼠标按下时保存该分支的实际容器矩形，并将鼠标位置换算为局部比例后调用`updateRatio`。

- [ ] **步骤3：接入局部关闭和重置**

拖至局部区域5％之外时调用`closeBranchSide`保留另一侧；双击只将当前分支比例重置为50。

- [ ] **步骤4：运行Node测试和类型检查**

运行：

```bash
node --experimental-strip-types --test tests/split-state.test.ts
pnpm exec tsc -b --pretty false
```

预期：测试全部通过，TypeScript无错误。

### 任务6：完整验证

**文件：**
- 检查：`src/features/terminal/splitState.ts`
- 检查：`src/features/terminal/useSplitManager.ts`
- 检查：`src/app/MainArea.tsx`
- 检查：`src/app/AppLayout.tsx`
- 检查：`tests/split-state.test.ts`

- [ ] **步骤1：运行分屏回归测试**

```bash
node --experimental-strip-types --test tests/split-state.test.ts
```

预期：零失败。

- [ ] **步骤2：运行代码检查**

```bash
pnpm lint
```

预期：零ESLint错误。

- [ ] **步骤3：运行前端构建**

```bash
pnpm build
```

预期：TypeScript项目构建和Vite生产构建成功。

- [ ] **步骤4：检查改动范围**

```bash
git diff --check
git status --short
```

预期：没有空白错误；仅报告本次文件以及用户原有未提交文件，不回退或覆盖无关改动。
