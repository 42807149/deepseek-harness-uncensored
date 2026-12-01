# DSHU 下一版开发看板

> 数据时间：2026-12-01 09:05（Asia/Shanghai）
> 内核工作树 `dshu-kernel-alpha3-20261130` @ `6a3c97512c`；主线 `main` @ `8bce84afa4`
> 所有数字均可在文末「复现方式」逐条重跑

## 一眼看全貌

| 维度 | 现状 | 进度 | 说明 |
|---|---|---|---|
| 客户端类型错误 | **130**（起点 413） | `██████████░░░░░` 68% | `tsc -b tsconfig.client.json` |
| 客户端包清空 | **58 / 84 包**无类型错误 | `███████████░░░░` 69% | 26 个包仍有错误 |
| `ui-chat` 运行时 | **27 失败 / 1072 用例** | `███████████████` 97% 通过 | 起点 220 失败 |
| `ui-conversation` 运行时 | **37 失败 / 991 用例** | `██████████████░` 96% 通过 | 全包基线首次建立 |
| 其余 82 个包的运行时 | **未测** | `█░░░░░░░░░░░░░░` 2/84 | 发布前必须补齐 |
| 内核 pin（alpha.3） | **未建立** | `░░░░░░░░░░░░░░░` 0% | 仓库只有 alpha.2 |
| 安装包 | **仅 Windows** | `█████░░░░░░░░░░` 33% | macOS / Linux 未产出 |
| 发布就绪度 | **约 35%** | `█████░░░░░░░░░░` | P0 五项全部未完成 |

## 一、已经开发了什么

### 内核移植（代码层）

| 模块 | 状态 | 交付物 |
|---|---|---|
| 客户端工程面 | ✅ | 主/备两套 tsconfig 引用、共享文件归属、`tsc -b` 全工程参与 |
| `ui-chat` | 🟡 | `renderSlot` 补 `conversation.chat.aside`（一次修复恢复 182 用例）、压缩进度的四态渲染、重试行的行结构/图标/受控折叠/「查看」动作 |
| `ui-conversation` | 🟡 | 输入契约与 `InputActions`、引用插入能力探测、草稿召回的浏览态骨架 |
| 压缩预览链路 | ✅ | `compactionRows` 工厂 → 注册处 `inject` → `CompactionNodeView` → `CompactionItem`，运行时可达 |
| 契约层 | ✅ | 新增 `CompactionProgressNode` 并并入 `ConversationNode`、放宽 `ChatNodeDataMap.compaction`、`ChatNodeOwnerProps` 增 `retryFailed` |
| 测试运行时 | ✅ | `mount(plugin, config?)` 恢复 DSHU 第二参数；`syncedConfig` 导出 |
| 文案 | 🟡 | `message.compaction.sidebar` / `preamble` 补齐 8 语言 |
| 其余客户端包 | ✅ | `ui-workspace`、`ui-subagent`、`ui-tool`、`ui-jobs`、`ui-reference`、`ui-plugin-manager`、`ui-settings-models`、`ui-agent-team`、`client-runtime` 等已清零 |

### 十二项自有能力

| 能力 | 代码位置 | 回归确认 |
|---|---|---|
| 四模式 + 模式锁 | 在位 | ⏳ 待手测 |
| 旁问（计费归主会话） | 在位 | ⏳ 待手测 |
| 随问 | 在位 | ⏳ 待手测 |
| 额度 / 余额曲线 | 在位 | ⏳ 待手测 |
| 输入预测 | 在位 | ⏳ 待手测 |
| 跨对话记忆 | 在位 | ⏳ 待手测 |
| 写作资料 | 在位 | ⏳ 待手测 |
| REA 工具 | 在位 | ⏳ 待手测 |
| 破甲 + prompt-appends | 在位 | ⏳ 优先手测 |
| 插件管理 / 代理面板 | 在位 | ⏳ 优先手测 |
| 语音输入 | 在位 | ⏳ 待手测 |
| 目标保护 | 在位 | ⏳ 待手测 |

## 二、还差什么

### P0 发布身份（不解决就不能称「基于 alpha.3」）

| # | 缺口 | 现状 | 下一步 |
|---|---|---|---|
| 1 | alpha.3 内核 pin | 只有 `kernel/0.2.3-alpha.2/` | 产出 `kernel/0.2.3-alpha.3/{source.json,dshu.patch,verification}` |
| 2 | `product.json` 版本声明 | 仍写 `0.2.3-alpha.2` / `b9eae02a14` | 与 pin 同步 |
| 3 | `dshu.patch` | 按 alpha.2 生成 | 针对 alpha.3 重建并验证可应用 |
| 4 | 类型门 | 130 错误 | 收敛到 0，否则 `build:check` 失败 |
| 5 | 全包运行时基线 | 仅 2/84 包已测 | 按包跑 `vitest`，把「已知失败」变成数字 |

### P1 用户可见功能缺口

| 区域 | 数量 | 具体缺失 |
|---|---|---|
| `compaction-item` | 5 | `openCompaction` 的请求流程：一次在飞、忙碌、失败重试、卸载/换 seq 取消 |
| `chat-branch-tails` | 4 | 两项压缩标记、尺寸变体、`retryInFlight`（真实「在飞」信号尚未找到） |
| `composer-history` | 10 | 撤销历史 3（需改走 `applyEdit`/`PASTE_TAG`）、键盘接线 7 |
| `quota-notice` | 7 | 额度通知链路三相缺失（facet 声明在、无人传 `facets`、门禁恒假）——**生产同样不工作** |
| `ui-conversation` 其余 | 15 | input-bar 6、skeleton 5、end-reserve-styles 4 |
| `ui-chat` 其余 | 11 | 提示卡片语义 2、chat-apply 3、apply-inject 3、chat-view 3 |
| `conversation-node-definitions` | 2 | 系统提示卡片的锚点/替换/可见性语义（最难，最后做） |

### P2 需要拍板

| 项 | 影响 | 需要决定 |
|---|---|---|
| `ui-connector-account`（8 项） | Host 远程不在本仓 | 补齐还是排除 |
| 文案缺口 | `ui-schedule` 33 键 × 8 语言等 | 本版补齐还是列入已知限制 |
| `draft` 保留面 | 草稿卸载不释放附件保留 | 是否本版实现 |
| `CurrentVersionRow` 拆分 | 测试按合并版写 | 保留拆分还是回退 |
| `ComposerBarProps` 泛型收窄 | `renderSlot` 不再按 children 收窄 | 恢复能力还是放弃保证 |
| `SessionInputDeps` 缺 `session`/`composerBlock` | 引用插入的数据来源 | 是否恢复 |

### P3 质量门与交付

| 门 | 状态 |
|---|---|
| `typecheck` / `build:check` | 🔴 被 P0-4 阻塞 |
| `test` / `test:coverage` | 🔴 未跑 |
| `test:snapshot`（164 条系统提示夹具） | 🔴 需按 alpha.3 重录 |
| `test:expected` / `test:gui` | 🔴 未跑 |
| `lint` / `hygiene` / `duplication` | 🔴 未跑 |
| Windows 安装包 | ✅ `DSHU-Installers/2026.11.30.0` |
| macOS / Linux 安装包 | 🔴 未产出 |

## 三、下一步（按顺序）

1. 接 alpha.3 pin —— 版本身份的根，且能立刻暴露补丁冲突
2. 收类型到 0 —— `build:check` 是构建门硬条件
3. 按包建运行时基线 —— 把未知变成数字
4. 攻 P1 三块 —— 压缩预览请求流程、重试行、草稿召回
5. 拍板 P2 四项 —— 不纳入的写进发布说明的已知限制
6. 跑 P3 全部门禁 + 出三平台安装包
7. 做 P4 十二项能力手测（旁问、破甲、插件管理优先）

## 四、复现方式

```powershell
# 类型错误与按包分布
cd D:\Coding\dshu-kernel-alpha3-20261130
npx tsc -b tsconfig.client.json --pretty false --force

# 单包运行时
npx vitest run packages/client/ui-chat
npx vitest run packages/client/ui-conversation

# 客户端包总数与干净数
git ls-files 'packages/client/*/package.json'
```

## 五、已知的方法论陷阱（避免重复踩坑）

| 陷阱 | 后果 | 正确做法 |
|---|---|---|
| 用按包 `tsc -b packages/x/tsconfig.json` 判断清零 | 不含 `tests/`，会误判 | 只看聚合日志里该包的条目 |
| 以类型计数判断完成度 | 类型通过 ≠ 功能存在 | 以 spec 结果为准 |
| 组件改对了但测试不动 | 多半是 **测试适配器没传新字段** | 先查适配器，别回头改组件 |
| 只跑一个 spec 就提交 | 一增一减的回归看不见 | 固定同时跑受影响的两个 spec |
| 用 `git add -A` 收尾 | 会把未跟踪的构建产物提交进去 | 用 `git add -u -- <path>` |
| 用 shell 字符串替换改 TS | 静默不匹配 / 变量被展开 | 一律用编辑工具 |
