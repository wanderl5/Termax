# 新增Session菜单SSH清单实施计划

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 在现有新增Session面板中展示已保存SSH连接、SSH Config和最近连接，并支持搜索、去重和点击直连。

**Architecture:** 新增无React依赖的连接清单纯函数模块，负责连接键、分类去重和搜索。`AppLayout`将已加载的连接数据传给`QuickPanel`，面板按来源分类渲染并复用现有连接回调。

**Tech Stack:** TypeScript、React 19、Node内置测试运行器、Vite、Tauri v2

---

### 任务1：实现SSH清单分类纯函数

**文件：**
- 创建：`src/features/connection/sessionConnectionList.ts`
- 创建：`tests/session-connection-list.test.ts`

- [ ] **步骤1：编写失败测试**

测试构造已保存连接、重复SSH Config和最近连接，断言：

```ts
const result = buildSessionConnectionList(saved, sshConfig, recent);
assert.deepEqual(result.saved.map((item) => item.id), ['saved-1']);
assert.deepEqual(result.sshConfig.map((item) => item.id), ['config-2']);
assert.deepEqual(result.recent.map((item) => item.id), ['recent-2']);
```

另测`filterSessionConnectionList(result, 'deploy')`可匹配名称、Host和用户名。

- [ ] **步骤2：运行测试确认失败**

```bash
node --experimental-strip-types --test tests/session-connection-list.test.ts
```

预期：模块或导出函数不存在。

- [ ] **步骤3：实现纯函数**

公开以下API：

```ts
export interface SessionConnectionList {
  saved: ConnectionConfig[];
  sshConfig: ConnectionConfig[];
  recent: ConnectionConfig[];
}

export function connectionIdentity(config: ConnectionConfig): string;
export function buildSessionConnectionList(
  saved: ConnectionConfig[],
  sshConfig: ConnectionConfig[],
  recent: ConnectionConfig[],
): SessionConnectionList;
export function filterSessionConnectionList(
  list: SessionConnectionList,
  query: string,
): SessionConnectionList;
```

连接键使用小写用户名、Host和端口。已保存连接优先；SSH Config按连接键去重；最近连接先按已保存ID去重，再按连接键排除已保存和SSH Config已有连接。

- [ ] **步骤4：运行测试确认通过**

```bash
node --experimental-strip-types --test tests/session-connection-list.test.ts
```

预期：全部清单测试通过。

### 任务2：扩展新增Session面板

**文件：**
- 修改：`src/features/connection/QuickPanel.tsx`
- 修改：`src/app/AppLayout.tsx`

- [ ] **步骤1：扩展属性与数据流**

`QuickPanelProps`增加：

```ts
savedConfigs: ConnectionConfig[];
sshConfigEntries: ConnectionConfig[];
```

删除面板内部的`ipc.config.load()`，仅在打开时读取`sessionStorage`最近连接。`AppLayout`传入已有的`savedConfigs`和`sshConfigEntries`。

- [ ] **步骤2：接入分类和搜索**

使用：

```ts
const connectionList = buildSessionConnectionList(savedConfigs, sshConfigEntries, recent);
const filtered = filterSessionConnectionList(connectionList, search);
```

分类顺序为已保存连接、SSH Config、最近连接。空状态需同时检查三个分类和快捷操作。

- [ ] **步骤3：渲染SSH Config分类**

SSH Config条目复用`QuickItem`，使用独立图标并隐藏SFTP按钮。点击调用：

```ts
onClose();
onConnect(config);
```

已保存连接继续显示SFTP按钮，最近连接保持历史图标。

- [ ] **步骤4：运行类型检查**

```bash
pnpm exec tsc -b --pretty false
```

预期：零错误。

### 任务3：更新新增Session文案

**文件：**
- 修改：`src/i18n/zh-CN.json`
- 修改：`src/i18n/en-US.json`

- [ ] **步骤1：更新标题栏入口**

中文`titleBar.newConnection`改为`新增Session`，英文改为`New Session`。

- [ ] **步骤2：增加SSH Config分类文案**

增加：

```json
"quick": {
  "sshConfig": "SSH Config"
}
```

保留现有快捷操作、已保存和最近连接文案。

- [ ] **步骤3：运行涉及文件ESLint**

```bash
pnpm exec eslint src/features/connection/sessionConnectionList.ts src/features/connection/QuickPanel.tsx src/app/AppLayout.tsx tests/session-connection-list.test.ts
```

预期：零错误。

### 任务4：前端完整验证

**文件：**
- 检查：`src/features/connection/sessionConnectionList.ts`
- 检查：`src/features/connection/QuickPanel.tsx`
- 检查：`src/app/AppLayout.tsx`
- 检查：`src/i18n/zh-CN.json`
- 检查：`src/i18n/en-US.json`
- 检查：`tests/session-connection-list.test.ts`

- [ ] **步骤1：运行Node测试**

```bash
node --experimental-strip-types --test tests/split-state.test.ts tests/session-connection-list.test.ts
```

预期：零失败。

- [ ] **步骤2：运行生产构建**

```bash
pnpm build
```

预期：TypeScript和Vite生产构建成功。

- [ ] **步骤3：检查改动**

```bash
git diff --check
```

预期：无空白错误。

### 任务5：构建Linux二进制

**文件：**
- 输出：`src-tauri/target/release/termax`

- [ ] **步骤1：执行Tauri Linux构建**

```bash
pnpm tauri build --no-bundle
```

预期：命令成功并生成`src-tauri/target/release/termax`。

- [ ] **步骤2：核对产物**

```bash
file src-tauri/target/release/termax
ls -lh src-tauri/target/release/termax
```

预期：文件为Linux ELF可执行程序，并显示非零文件大小。
