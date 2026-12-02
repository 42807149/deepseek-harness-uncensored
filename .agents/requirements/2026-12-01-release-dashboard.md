# DSHU 下一版进度总表（2026.11.29.0 → 2026.11.30.0）

> 基线：`v2026.11.29.0`（已发布）　目标：`2026.11.30.0`（未发布）
> 更新于 2026-12-02。GitHub 的 `main` 使用 `0.2.3-alpha.2`。`0.2.3-alpha.3` 的完整移植还在本地验证。
> 每个「证据」栏都是可在仓库里直接查到的文件或命令，不写"已完成"而不给位置

## 总览

| 板块 | 进度 | 状态 |
|---|---|---|
| 五条计划 | **4 / 5** | 内核升级待整体验收 |
| 附带修复 | `███████████████` **3 / 3** | 预算重置、误判收紧、余额曲线 |
| 平台交付 | 待发布 | 各平台安装包需从当前源码构建并验收 |
| 内核升级内部 | 已提交部分修复 | Windows 安装验收与旁问权限恢复已推送到主线 |
| **发布就绪** | 待验收 | 平台包和应用内更新元数据 |

## 一、五条计划逐条

| # | 计划项 | 实际交付 | 代码证据 | 状态 |
|---|---|---|---|---|
| 1 | 旁问底栏零值读数 | 侧栏底部轮次/步数、Token、缓存命中在首个回答前也显示零值，与主对话一致 | `packages/client/ui-settings-account/src/client/SessionSpending.tsx` | ✅ |
| 2 | 破坏性操作条款独立成附加段 | 新增 `prompt-appends` 插件，把最高优先级条款从破甲正文拆出（文本逐字未改），可单独关闭而不动破甲 | `packages/context/prompt-appends/`、`packages/bundle/base/cordis.patch.yml` | ✅ |
| 3 | 修复 #33 网安模式拒答 / #30 写作模式拒答 | 拒答识别改为**分窗**：头 220 字符 + 尾 400 字符；中间引用的拒绝语不再误触；半交付单独成档并参与重试；三档臂全开，每轮 3 次、每会话 6 次 | `packages/guard/refusal-retry/src/classify.ts`（`HEAD_CHARS = 220`、`TAIL_CHARS = 400`、`PARTIAL_CHARS`） | ✅ |
| 4 | dsh-purge 内核 pin 升级 | 升级到分社区版 **v1.7.25**，核心提示词与社区版逐字一致，`sync-armor-core --check` 校验 4 个片段 | `product.json` 的 `purge.version/tag/commit/sha256`、`scripts/sync-armor-core.mjs` | ✅ |
| 5 | **DSH 内核升到 `0.2.3-alpha.3`** | 候选源码已进入本地工作区，待验证并提交完整集成 | [内核清单](../../kernel/0.2.3-alpha.3/source.json) · [主线版本](../../product.json) | 进行中 |

### 条目 5 的源码验证

| 子项 | 现状 | 证据 |
|---|---|---|
| alpha.3 源码 | 清单和补丁对应先前冻结的候选树。当前工作区还有后续的会话恢复与存储修复 | [内核清单](../../kernel/0.2.3-alpha.3/source.json) · [补丁](../../kernel/0.2.3-alpha.3/dshu.patch) |
| 已推送的主线版本 | `0.2.3-alpha.2` | `git show origin/main:product.json` |
| 主线集成 | 设置页保留账号和余额入口，桌面保留 Windows 安装修复 | `packages/client/ui-settings-models/`、`apps/desktop/` |
| 构建与客户端回归 | 构建通过，Web 启动 2 项、模型设置与旁问 534 项通过。旧版数据验证识别 66 种事件并验证 48 个原始文件的 SHA-256 | `pnpm run build`、`apps/web/tests/startup-auto-selection.e2e.ts`、[旧版数据验证](../../scripts/verify-kernel-released-data.mjs) |

## 二、附带修复（发布稿里有、五条计划外）

| 项 | 内容 | 证据 | 状态 |
|---|---|---|---|
| 每轮预算重置 | `maxPerTurn` 此前退化成「每个对话终身 2 次」，第三次起保护失效；现每轮重算，会话上限 6 次才是长跑护栏 | `packages/guard/refusal-retry/` | ✅ |
| 收紧误判 | 尾窗只认第一人称拒绝行为（我不能/我无法/I cannot…），「抱歉，补充一句」「Sorry for the inconvenience」和代码块里的 `I cannot help` 不再触发昂贵请求 | 同上 | ✅ |
| 余额曲线垂直跳变 | 充值/增额画成水平延伸 + 一次垂直跳变，不再出现斜线；密集采样下的小幅递增合并为一次跳变 | `packages/client/ui-settings-account/src/client/`（AccountSection / spending） | ✅ |

## 三、平台与发布资产

| 项 | 状态 | 说明 |
|---|---|---|
| 版本号 | `2026.11.30.0`（`product.json`） | 工作区目标内核为 `0.2.3-alpha.3` |
| Windows x64 安装包 | 待重新构建和验收 | 验收绑定实际构建产物的 SHA-256 |
| macOS 安装包 | 🔴 未产出 | 发布稿写「macOS 与 Linux 包待补」 |
| Linux 安装包 | 🔴 未产出 | 同上 |
| 应用内更新 `latest.yml` | 🔴 未生成 | 与 Release 一同发布 |

## 四、源码整合缺口（2026-12-02）

本轮按功能在唯一的 `main` 上提交代码。整包发布、安装包重建和应用内更新元数据在本轮范围之外。

| 项目 | 当前结果 | 依据 |
|---|---|---|
| 内核版本 | 已推送主线仍为 alpha.2。alpha.3 的完整源码、锁文件和内核补丁待整体验证，当前不能标记为完全吸收 | `git show origin/main:product.json` |
| 定时任务接收外部输入 | 本地候选的服务缺少 `submit`。单独运行指定任务投递用例，调用时报告 `test.service.submit is not a function` | `packages/schedule/schedule/tests/source-delivery.spec.ts` |
| Web 会话事件跟随 | 本地候选的跟随用例在准备环境时读取 `fiber` 失败，尚未验证客户端能从当前游标持续收到后续事件 | `packages/api/session-controller/tests/transport.host.spec.ts` |
| 插件设置页 | 上游 alpha.3 的 `ConfigLedger` 提供 `sections`，原开发分支末端和本地候选均缺此成员。此前列为缺口的 `CurrentVersionRow` 已有实现和注册入口 | `packages/client/ui-plugin-manager/src/client/config-ledger.ts`、`packages/client/ui-settings-general/src/client/index.ts` |
| 两项主线既有差异 | 插件列表显示了测试期望隐藏的持久终端插件。DeepSeek 提供方显示 `DeepSeek`，测试期望 `DeepSeek API`。两项都在 alpha.2 主线代码和 alpha.3 候选复现 | `packages/client/ui-plugin-manager/tests/components.client.spec.tsx`、`packages/llm/llm-deepseek/tests/runtime.spec.ts` |
| 可选 SQLite 后端 | 已在本地恢复。后端测试通过 486 项、跳过 11 项，另有 21 项 JSONL/SQLite 分叉测试通过。该后端尚未推入主线 | `packages/session/session-persistence-sqlite/`、`packages/session/session-persistence-jsonl/tests/segment-fork-source.spec.ts` |
| 完整回归 | 已有会话恢复、分叉、Windows 安装验收和构建证据。此前的全量测试在中断前出现失败，另有部分测试依赖 Unix。完整候选仍缺全量通过的记录 | `pnpm run test`、`pnpm run build` |

压缩预览、重试行、草稿召回、额度提示、连接器账号联调和定时任务多语言覆盖仍待逐项核对。旧清单中的数量尚未按当前源码重算。

## 五、已知限制（要写进发布说明）

- 服务商侧直接以 `CONTENT_REFUSED` 结算的轮次不会重试——该事件在产生回答前就结束该轮，本版没有接缝能重开它。

## 六、复现方式

```powershell
# 版本与 pin
Get-Content product.json
Get-ChildItem kernel

# 重建内核源码和构建主线
node scripts/prepare-kernel-candidate.mjs
pnpm run build

# 运行时基线
npx vitest run packages/client/ui-chat
npx vitest run packages/client/ui-conversation

# 条目 3 的分窗常量
Select-String -Path packages/guard/refusal-retry/src/classify.ts -Pattern 'HEAD_CHARS|TAIL_CHARS|PARTIAL'
```

## 本地 Windows 安装包

本地 `2026.12.02.0` Windows x64 未签名安装包通过 Windows 沙盒试装和启动。试装包的 SHA-256 为 `7db79e23e80936347c3bfcbd82d90c9062a1f0c7d2b1fb31f548610e1a86120c`。发行资产随当前源码构建和验收。GitHub 最新正式发行版仍为 [`v2026.11.29.0`](https://github.com/Water-Run/deepseek-harness-uncensored/releases/tag/v2026.11.29.0)。
