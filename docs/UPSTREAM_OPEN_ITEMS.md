# 上游贡献开放项路线图

> 跟踪日期：2026-12-30。基线：`main` `495771c4`（v3.8.0 / CLI 0.11.0）。
> 来源：上游维护者对 PR #28（v3.6.0 代码审查修复，未合并）和 PR #29（英文翻译，未合并）的评论。
> 本页只跟踪上游明确欢迎的聚焦贡献，不是产品路线图；状态以当前 main、PR 和实际验证为准。本页用于本地跟踪，不放进以下聚焦 PR。

## 贡献边界

- 每个 PR 只处理一个具体 bug 或一个子系统，基于当前 main 并附最小回归测试；不把 PR #28 / #29 整包带回。
- 保留中文为主文档和双语 README：`README.en.md` / `cli/README.en.md` 不删除，不翻译中文文档。
- 不重新引入 PR #28 评论拒绝的回归或过度防御限制（例如错误的安全内存读取回退、移除 `outputFormat:"bin"`、改动 `decrypthub-vmp-core` VMP 工具注解 / 缓存默认值、不必要地收紧现有能力、全文件换行重写等）。
- Host-only 验证不写成真机 / 发版验收；Device / Agent 改动先跑主机测试或夹具，真机验证另记。

## 已开 PR 的聚焦项

| 项 | 上游反馈 | 分支 / PR | 范围 | 已做验证 |
|---|---|---|---|---|
| MCP 失败分类保留 | PR #28 明确欢迎 `failureErrorPayload` | `fix/mcp-failure-error-classification` / [#33](https://github.com/decrypthub/AndroidDecryptHub/pull/33) | `daemon/src/mcp.ts`、`daemon/test/mcp_error_classification.test.ts`、`daemon/src/MAP.md`、`docs/implementation/STATE_AND_OPERATIONS.md`、`docs/implementation/index.json` | `npm run typecheck`；定向 11/11；`npm test` 1,136 tests（998 pass / 0 fail / 138 skipped） |
| 过时技术文档事实清理 | PR #29 明确欢迎仅修非翻译技术事实 | `docs/stale-technical-facts` / [#32](https://github.com/decrypthub/AndroidDecryptHub/pull/32) | `docs/SECURITY.md`、`docs/threat-model.md`、`tools/generate_mcp_docs.mjs`、重新生成的 `docs/mcp-tools.md` | `generate_mcp_docs.mjs --check`；`check_docs_index.mjs`；`test_docs_index.mjs` 19/19 |

## 开放项（上游明确欢迎，尚未提交）

### 1. `quick_triage` 捕获分类计数（Host，最小改动）

- 当前 main 在 `daemon/src/quick_triage.ts` 用 `(c as any).cat ?? (c as any).kind ?? 'other'`；实际 capture 记录字段是 `category`，分类计数会落到 `other`。
- 建议：改读 `category`；在 `daemon/test/quick_triage.test.ts` 加带 `category:'crypto'` 的 fixture，断言 `byCategory.crypto === 1` 且没有 `other`。
- 验证：`cd daemon && node test/run.mjs test/quick_triage.test.ts`（并跑涉及的 typecheck）。

### 2. `operations` cancel 别名定位（Host）

- 当前 main `Operations.cancelOperation(id)` 先用 `getOperation(id)`（支持按已记录 `deviceOperationId` 子操作别名定位），但随后 `store.update` 和返回查询仍用原 `id`，写 `data.operations[id]` 会落到 `undefined`。
- 建议：统一用规范 `op.id` 写入与返回；补一个对子 `deviceOperationId` 别名取消的回归（`daemon/test/operations.test.ts` 或相邻测试）。
- 验证：定向 `daemon/test/operations.test.ts` 及涉及的 operation 测试。

### 3. CLI stdio auto-control 快照字段与 stdout 重定向（CLI）

- 当前 `cli/src/adh/stdio.py` 的 `_try_auto_control` 只检查 `owner == "operator"` / `held` / `paused` / `quarantined`；当前 Host `operations(action="snapshot")` 返回 `holders`、`uncertainResources`、`uncertainOperations`，旧字段覆盖不到真实 holder / unknown 阻塞。
- 当前 `_handle_vmp_tool` 直接调用 `dispatch_vmp_tool`；工具或候选脚本写入 stdout 会污染 `adh mcp` 的 JSON-RPC 输出流。
- 建议只做这两项：按当前 snapshot 阻塞字段拒绝自动重试；dispatch 期间用 `contextlib.redirect_stdout(sys.stderr)` 把输出改道。不要带 PR #28 中未获欢迎的 VMP 工具注解 / `use_cache` 默认值覆盖。
- 验证：`cd cli && python -m pytest -q`；在 `cli/tests/test_mcp_ergonomics.py` / `test_stdio_proxy.py` 加 holder、uncertain 与 stdout 污染回归。

### 4. `AgentControllers` renewal 拒绝回滚（Device）

- 当前 `device/daemon/src/main/java/com/adh/daemon/device/AgentControllers.kt` 在派发续租前推进 `renewalSeq`；Agent 明确拒绝后不恢复版本，也没有记录同一 `operationId` 的确定拒绝结果，导致新意图的 CAS 版本被卡住或同 id 重放语义不清。
- 建议：明确拒绝（`DeviceFault` 且 `!uncertain`）时恢复原 `renewalSeq` 并记录该 operationId 的拒绝结果；不确定 / 异常保持 unknown 且不重放；同 id 重放直接返回已记录拒绝，新意图可继续使用原版本。
- 验证：`cd device && ./gradlew :daemon:testDebugUnitTest --tests '*AgentControllersTest*'`（补 PR #28 评论对应的 definite rejection 与 uncertain/no-replay 两条回归）。

### 5. `java_lsplant.cpp` 一次性初始化锁（Agent）

- 当前 `agent/src/hook/java_lsplant.cpp` 用 `g_init_env` 保存调用者的 `JNIEnv*` 配合 `pthread_once`；`JNIEnv` 是线程局部对象，保存并跨线程复用不安全。
- 建议：按 PR #28 的做法改为互斥锁 + attempted 标志，直接把调用线程的 `JNIEnv*` 传给 `do_init`，不再保存全局 env；只做初始化锁这一项，不夹带该 PR 中未被点名的 bridge DEX 校验等额外改动。
- 验证：`bash tools/build_agent.sh`；`bash tools/verify_v42_lsplant.sh` / `verify_v43_javahook.sh`（设备脚本需显式测试机）。

### 6. `jni_onload` 状态字段与 JSON 转义（Agent）

- 当前 `agent/src/runtime/jni_onload.c` 的 `jni_onload status` 在 watch 段误用 `g_onload_skip_original` / `g_onload_return_value`（应为 `g_watch_skip_original` / `g_watch_return_value`）；module / error 未统一 `json_escape`，且 `onload_dispatch`、`send_action_result`、watch extra、watch-miss 的固定缓冲可能截断或拼出非法 JSON。
- 建议：修正状态字段，所有模块 / 路径 / 错误字符串经 `json_escape`，按需要扩大结果缓冲。
- 验证：`bash tools/build_agent.sh`；`bash tools/verify_v57_jni_onload.sh`、`verify_v67_jni_onload_watch.sh`（设备按需）。

### 7. `slot_hooks.c` / `site_hooks.c` 安全读取（Agent）

- 当前 `agent/src/hook/slot_hooks.c` 的 `slots_json` 直接 `*ctx->entries[i].at`，`revert` 用 `adh_mem_read_direct`；`agent/src/hook/site_hooks.c` 的 `stub_jump_target` 直接读 stub / slot，`scan_sites` 直接解引用目标页，`patch_owned_site` 用 direct read，live status 也未报告不可读。目标 `dlclose` / `mprotect` 后可能让目标进程崩溃。
- 建议：统一改用 `adh_mem_read_safe` 并核对整个 `[addr, addr+len)` 位于单个可读映射；`scan_sites` 分块非故障读取；状态 JSON 返回 `"now":"unreadable"` 与 `"unreadable":true`；模块字符串做 `json_escape`。可按 review 拆成 slot / site 两个小 PR。
- 验证：`bash tools/build_agent.sh`；`verify_v70_site_hooks.sh`、`verify_v72_site_hooks_cross.sh`、`verify_v74_slot_object_callback.sh`（真机脚本需显式测试机）。

### 8. `pack_zip.mjs` 保留 Unix 可执行权限（Tooling）

- 当前 `tools/lib/pack_zip.mjs` 只写 entry 数据，不记录 `st_mode`，central directory 的 version-made-by 为 20（非 Unix），解压后会丢失可执行位。
- 建议：walk 时记录 `statSync().mode`，central directory version made by 写成 `(3 << 8) | 20`，external attrs 高 16 位写入 Unix mode；补 Node 回归读取 central directory 或 Python `zipfile` 验证 mode。
- 验证：新增回归 + 涉及的 `tools/test_host_release.mjs` / `test_module_scripts.mjs`。

### 9. GitHub Actions 最小权限（CI）

- 当前 `host.yml` 未声明 `permissions`；`cli-release.yml` 与 `release.yml` 顶层是 `contents: write`；checkout 没有禁 `persist-credentials`；`cli-release` 的 build job 也持有写权限。
- 建议：顶层 `permissions: contents: read`，只在 publish / release job 提权 `contents: write`；所有 `actions/checkout@v4` 加 `persist-credentials: false`；`cli-release` 拆 build 与 publish job，publish 下载 artifact 后安装 twine 再发布。只拿 PR #28 工作流权限部分，不带入无关测试改动。
- 验证：YAML 静态检查 + GitHub Actions 实际运行（本地不伪造）。

## 明确不做

- PR #29 的翻译与删除 `README.en.md` / `cli/README.en.md`：不符合仓库中文主文档 + 双语 README 策略。
- PR #28 中被维护者点名的回归和过度防御限制：保持当前 main 的能力与语义，不整包恢复。
