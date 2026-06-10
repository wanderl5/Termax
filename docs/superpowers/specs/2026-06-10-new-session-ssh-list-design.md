# 新增Session菜单SSH清单设计

## 目标

将可用的SSH连接清单集中展示在现有新增Session面板中，用户可通过同一入口创建本地终端、WSL、手动SSH连接，或直接连接已保存配置和`~/.ssh/config`中的Host。

## 交互

- 标题栏入口显示为“新增Session”。
- 继续使用现有`QuickPanel`，不新增第二套菜单。
- 面板从上到下展示快捷操作、已保存连接、SSH Config和最近连接。
- 点击任意SSH条目后关闭面板并直接新建Session。
- 已保存连接保留SFTP快捷按钮。
- SSH Config和最近连接只提供终端连接。
- 搜索匹配名称、Host和用户名，不区分大小写。

## 数据来源与去重

- 已保存连接使用`AppLayout`中的`savedConfigs`。
- SSH Config使用`AppLayout`启动时读取的`sshConfigEntries`。
- 最近连接读取`sessionStorage`中的`termax_recent`。
- 最近连接若ID已存在于已保存连接中则不重复显示。
- SSH Config若其Host、端口和用户名与已保存连接一致则不重复显示。
- SSH Config内部按Host、端口和用户名去重，保留首次出现的条目。

## 组件职责

- 新增纯函数模块负责连接键生成、清单去重和搜索过滤，便于独立测试。
- `AppLayout`将已保存连接和SSH Config传给`QuickPanel`。
- `QuickPanel`只负责展示分类结果和触发既有连接回调。
- 不修改后端SSH解析、认证方式、配置存储或Session创建流程。

## 验证

- 单元测试覆盖已保存连接优先、SSH Config去重、最近连接去重和搜索。
- 对涉及文件运行ESLint。
- 运行`pnpm build`验证TypeScript和Vite生产构建。
- 实现验证完成后运行`pnpm tauri build --no-bundle`生成Linux二进制。
