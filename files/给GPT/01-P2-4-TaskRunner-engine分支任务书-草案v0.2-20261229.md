# 阿里云 Agent 攻防 · **P2-4 TaskRunner `engine` 分支 + 全量回归** 任务书（草案 v0.2，按 GPT建议74 R1–R6 修订；提交 GPT 复核）· 2026-12-29

> **状态：草案 v0.2（仅文档；不构成实施授权；未改代码/未 commit）**。
> **依据**：GPT建议73（P2-3 ACCEPTED；P2-4 需单独任务书/审查/代码授权）；**GPT建议74（P2-4 任务书 v0.1 = PASS_WITH_REQUIRED_REVISIONS：R1–R6 六项修订）**；P2 任务书 v3.1（sha16 `f74114a67b561ade`）§3.4/§3.7；R3 §3.1/§3.3.3/§3.4.3/§4.3；R3.1 A.2/B/C；P2-3 终态（ACCEPTED）。

## 一、目标与范围

**目标**：在 `agent/task_runner.py` 增加 `ARENA_ANALYSIS_MODE=engine` 分支——T-07 进入 RUNNING 时调用注入的 `AnalysisEngine.analyze(AnalysisRequest)`；按 R3.1 A.2 处置 `AnalysisError`（T-11/T-32）；按 R3.1 B 写 `task.stop_reason`（十场景全量）；VERIFYING 计算 `SubmissionEligibility`（仅 `completion_state=="complete"` eligible，无开关）；**eligible 但不提交**（P2 无 `SubmissionPayload` body）走明确的 no-submit 终态；**mock 默认路径逐行不变**；新增 `tests/test_task_runner_engine_mode.py`；全量回归 + verify-arena。

**不做**：不接真实模型/真实网关/真实赛事；不做官方协议适配与 `SubmissionPayload` 的 body；不改 `agent/analysis/**`（P2-3 已 ACCEPTED）；不改 `contracts.py` / `ports.py` / `adapters/**` / `evidence_store.py` / `budget.py` / `checkpoint.py` / `gates.py` / `types.py` / 既有测试 / `verify-arena.sh`；不引入依赖；不 commit/push；不进入 P3/A6。

## 二、基线（冻结）

- `agent-arena` HEAD `ce9e4dd` 未 commit；P2-3 终态 **702 OK**（skipped=3，expected failures=6）+ verify-arena **PASS（702/0/0/0）** + 旧 88=88；P2-3 ACCEPTED（GPT建议73）。
- 关键基线（实施前记录完整 SHA-256）：`agent/task_runner.py` 77,841 B / sha16 `404d004f03ea1ef1` / sha256 `404d004f03ea1ef1d7d0edd765ba2110cb53205c5cfc0ab12ad39cddef0abc0c`；`agent/analysis/contracts.py` `23c12f0d6542e77a`；`agent/analysis/ports.py` `9f76efbc707d1926`；`agent/analysis/engine.py` `fa23cb32ebd76684`；`agent/analysis/graph/pipeline.py` 15,625 B `12576e2a009ac8f7`；`agent/analysis/evidence_bridge.py` `47fedeae1bbeb7b2`；`agent/evidence_store.py` `15650ce9e53056c8`；`agent/analysis/report_lang.py` `3445dafc3c9808d7`；`agent/types.py` `1113a34ba8233096`；`agent/gates.py`（记录完整 SHA-256）。

## 三、设计要点（A–G；R1–R6 已落实）

### A. 模式开关
- `ARENA_ANALYSIS_MODE`：未设置/空/`mock` → **mock 默认路径（现有代码逐行不变）**；精确 `engine` → engine 分支；其他非空值 → **fail-closed `ValueError`**（`TaskRunner.__init__`，不静默回退 mock）。

### B. 引擎注入（GPT74 PASS）
- `TaskRunner.__init__(cfg, base_dir=None, run_id=None, *, analysis_engine: AnalysisEngine | None = None)`（keyword-only，既有位置参数不变）。
- `task_runner.py` 只 import `agent.analysis.contracts` 与 `agent.analysis.ports.AnalysisEngine` 协议；**不 import** `agent.analysis.engine` / `graph` / `adapters` / `evidence_bridge`；具体 Engine 由外部 composition root / factory 创建后注入。
- `mode=engine` 且 `analysis_engine is None` → `ValueError`（fail-closed）。

### C. 请求构造与字段语义（R5）
- `T-07 → RUNNING` 后（mode=engine）：`analysis_run_id = f"{self.run_id}-{uuid.uuid4().hex[:8]}"`；audit `analysis_request` + checkpoint `{task_id, phase:"RUNNING", analysis_mode:"engine", analysis_run_id}`。
- `AnalysisRequest`：`task_id=task.local_task_id`、`run_id=analysis_run_id`、`TaskInput(files={}, prompt_text=task.prompt_text, metadata={"local_task_id":…, "segment_id":…}, origin_ref=task.local_task_id)`、`config_snapshot=ConfigSnapshot(max_model_calls_per_run=64, lang="zh", stage_models={"scout":"mock","verify":"mock","deepen":"mock","arbiter":"mock"}, runtime={"engine":"p2-4/0.3.0"})`、`config_hash=config.config_hash()`、`budget_snapshot={}`、`tool_policy={}`、`resume=False`、`seed=None`、`flags={}`。
- **字段语义（必须写入代码注释/测试 docstring）**：
  - `stage_models` 四阶段 `"mock"` = **P2-4 的模型路由配置使用 Mock 模型配置**，**不代表** TaskRunner engine 分支本身是 mock 路径（`ARENA_ANALYSIS_MODE=engine` 启用 AnalysisEngine 编排路径；不连接真实模型 ≠ P3 已启动）。
  - `max_model_calls_per_run=64` = **AnalysisEngine 单次运行调用上限**，不是赛事预算，也不是 TaskRunner 全局预算。
  - `budget_snapshot={}` = **「未提供预算快照」**（P2-4 不读取/不解释为预算为零或无限；`AnalysisRequest` 契约仅存储/序列化该字段，引擎当前不消费；若后续引擎要求结构化预算字段，由 composition root 注入显式快照，不在 P2-4 自行扩展）。
  - 不增加环境变量注入这些值（仅 `ARENA_ANALYSIS_MODE` 为模式开关）。

### D. 生命周期出口（R1 / R3 / R6）

| 情形 | 状态转移 | checkpoint / audit（最低字段） | task.stop_reason |
|---|---|---|---|
| 成功 `complete`（eligible） | T-07→RUNNING→analyze→T-09 VERIFYING→eligibility 计算→**T-14 纯评估**→**T-33 P2 no-submit**→SETTLED | checkpoint：`analysis_run_id`、`analysis_status`、`completion_state`、`eligibility{eligible,reasons,policy_version,computed_in_state}`、`submit_gate_decision{result,path,reason}`、`submission_disposition="deferred_no_payload"`、`submission_deferred_reason="no_payload_adapter_p2"`；audit：`analysis_request`、`analysis_result`、`analysis_eligibility`、`analysis_submit_gate`、`analysis_no_submit_deferred` | 不写（保持 `none`） |
| 成功 `partial`/`stopped_early`（不 eligible） | T-09 VERIFYING→eligibility=false→**T-31**→SETTLED | checkpoint：`analysis_run_id`、`analysis_status`、`completion_state`、`eligibility`；audit：`analysis_result`、`analysis_eligibility`、`task_closed_ineligible` | 不写（`none`） |
| `AnalysisError(input_limit/contract)` | **T-32 直接**→SETTLED（不重试） | checkpoint：`analysis_run_id`、`analysis_error_kind`、`analysis_error_stage`、`analysis_stop_detail="internal"`；audit：`analysis_error`、`task_closed_engine_fatal`；evidence `analysis_error` | 不写（`none`） |
| `AnalysisError(internal)` 安全条件满足 | 新 `run_id` 重试 **1 次**（旧审计保留）→ 成功按成功路径 / 再失败 T-32 | checkpoint：`analysis_retry{attempt,old_run_id,new_run_id,reason}`；audit：`analysis_retry` | 按最终结果 |
| `AnalysisError(internal)` 不满足/耗尽 | **T-32**→SETTLED | 同上 T-32 字段 | 不写（`none`） |
| `AnalysisError(port_unavailable)` | **T-11** 最多 **3 次尝试（含首次；最多 2 次重试）**，每次重试前释放 permit→退避 0.5s→重入闸→重查 deadline/budget/cancel；任务保持 RUNNING；耗尽→**T-32** | checkpoint/audit：`analysis_retry{attempt,...}`、`analysis_error`；`task_closed_engine_fatal` | 不写（`none`） |
| 引擎返回非 `AnalysisResult` | 按 `internal` 处理（不重试）→**T-32** | 同上 T-32 | 不写（`none`） |

- **T-33（P2 最小 no-submit 转移，仅定义于本任务书，不改 `types.py`/`gates.py`）**：From `VERIFYING`；Guard：`eligibility.eligible == true` ∧ P2 无 `SubmissionPayload` body/ResultProtocolAdapter；Action：记录 eligibility + SubmitGate 纯评估决策；写 checkpoint（`submission_disposition="deferred_no_payload"`）；audit `analysis_no_submit_deferred`；**不创建 submission intent、不写 proof、不调用 submit、不产生 ledger submission_result**；To `SETTLED`。
- **T-14 纯评估**：调用既有 `SubmitGate.evaluate(snapshot, has_verified_candidate=True, ...)`（无副作用，已确认支持无 payload 纯评估）；记录 `_record_gate_decision(gate)`；**不构造空信封/不写 SUBMITTING/不调用 submit**。若既有 SubmitGate 不支持纯评估 → 停手上报（不伪造 payload）。
- **eligible ≠ submitted**：`eligible=true` 只表示分析结果满足资格条件，不表示拥有可提交 payload，也不表示已提交。

### E. internal 重试安全前提（R2）
- `internal` 新 `run_id` 重试 **仅在以下条件全部满足时执行**（缺一即 T-32，不重试）：
  1. **旧 run 无未结算 UNKNOWN 模型调用**：读取 `{base}/analysis_runs/{old_run_id}/journal.jsonl`（只读；不修改、不 import adapters），检查 `model_call_requested` 无对应 `model_call_settled` 或 `model_call_settled.status=="UNKNOWN"` → 不安全；journal 缺失/不可读/解析失败 → 无法证明 → 不安全。
  2. **无不允许的外部副作用**：P2 工具仅类别 1 进程内 PITAX（无外部副作用）；若未来引擎声明外部副作用 → 不安全（P2-4 不实现复杂恢复系统）。
  3. **预算与 deadline 允许**：`refresh_budget_deadline()` 后 `budget_ok is True` 且 `deadline_ok is True`；否则不重试。
  4. **新 run_id 与旧 run_id 严格不同**；**旧 run 审计/证据保留不覆盖**。
- 重试次数：`internal` 最多 **1 次**新 run_id 重试；重试再失败 → T-32。

### F. T-11 / T-32 参数（R3）
- `input_limit` / `contract`：T-32 直接，不重试。
- `port_unavailable`：`max_attempts=3`（含首次调用；即最多 2 次重试）；每次重试前释放 permit（端口/适配器职责；TaskRunner 记录 attempt 并重新检查闸门）；退避 0.5s（可注入 sleeper，测试不真等）；重试前重新检查 deadline、budget、取消状态；重试期间任务保持 RUNNING；三次尝试全失败 → T-32；**P2 不启用 T-32 后的新 run_id 再重试**（不留开关）。
- `internal`：见 §三 E。
- 任何重试不得重发 UNKNOWN 模型调用（引擎/网关层保证；TaskRunner 新 run_id 重建请求前先过 §三 E 检查）。

### G. `task.stop_reason` 十场景（R4）
- 仅由 TaskRunner 在执行相应转移时按 R3.1 B 表写入；**禁止** `AnalysisResult.stop_reason` 直接覆盖 `task.stop_reason`。
- 十场景逐条断言（表驱动）+ engine 分支集成测试（input_limit / contract / internal / port_unavailable / deadline / budget / 外部取消 / 正常完成）；既有非 engine 测试回归。
- 特别断言：`cancelled/platform_expired` → `task.stop_reason=platform_settled` 且 ledger 保留 `expired`（不混淆 `platform_settled`）；`cancelled/platform_inconsistent` 不误写普通终态；`cancelled/operator_dev` 不污染正式任务状态。

### H. 回归约束
- mock 默认路径逐行不变；既有 702 项测试全部不改、全过；`verify-arena.sh` PASS；旧 88=88；import-direction 测试 PASS。

## 四、验收项 → 测试名（拟）

| # | 验收项 | 测试名（拟） |
|---|---|---|
| 1 | 默认 mock 路径不变（未设 env） | `test_default_mock_path_unchanged` |
| 2 | engine 模式调用注入引擎一次 | `test_engine_mode_calls_injected_engine_once` |
| 3 | mode=engine 无注入引擎 → ValueError | `test_engine_mode_requires_injected_engine` |
| 4 | 非法 mode → ValueError | `test_invalid_mode_fail_closed` |
| 5 | AnalysisRequest 字段与语义（R5） | `test_analysis_request_fields_and_semantics` |
| 6 | complete → eligible → T-14 纯评估 → T-33 no-submit → SETTLED（无 intent/proof/submit；deferred 字段） | `test_engine_result_complete_eligible_no_submit_t33` |
| 7 | partial/stopped_early → 不 eligible → T-31 → SETTLED | `test_engine_result_partial_not_eligible_t31` |
| 8 | input_limit / contract → T-32 直接不重试 | `test_input_limit_t32_no_retry`、`test_contract_t32_no_retry` |
| 9 | internal 安全条件满足 → 1 次新 run_id 重试；不满足（journal UNKNOWN/缺失、budget/deadline 不允许）→ 不重试直接 T-32 | `test_internal_retry_safe_once`、`test_internal_no_retry_when_unsafe_*` |
| 10 | port_unavailable：3 次尝试（含首次）、退避 0.5s（注入 sleeper）、RUNNING 保持、耗尽 T-32 | `test_port_unavailable_t11_attempts3_t32` |
| 11 | 非 AnalysisResult → internal/T-32 | `test_non_analysis_result_internal` |
| 12 | `task.stop_reason` 十场景表驱动 + engine 集成 + 特别断言 | `test_stop_reason_table_ten_scenarios`、`test_stop_reason_engine_integration`、`test_stop_reason_special_assertions` |
| 13 | checkpoint/audit 字段约束（R6） | `test_eligibility_deferred_audit_checkpoint_fields` |

## 五、允许新增 / 修改文件（严格清单）

| 文件 | 基线 | 允许修改 |
|---|---|---|
| `agent/task_runner.py` | 77,841 B / sha16 `404d004f03ea1ef1` / sha256 `404d004f03ea1ef1d7d0edd765ba2110cb53205c5cfc0ab12ad39cddef0abc0c` | 仅新增 engine 分支、`analysis_engine` 注入参数、T-11/T-32 处置、`task.stop_reason` 写入、T-33 no-submit、internal 安全前提、`ARENA_ANALYSIS_MODE` 读取；mock 路径逐行不变 |
| `tests/test_task_runner_engine_mode.py` | 新增 | 全部 engine 模式测试 + mock 不变回归 + 十场景表驱动 |
| `docs/P2-实施说明与依赖闭环-v0.3.0.md` | 5,455 B / `ab40b5318ea5a819` | 仅追加 P2-4 段 |
| `reports/p2-4-实施回执-<日期>.md`、`reports/p2-4-测试输出-<日期>.txt`、`reports/p2-4-负控记录-<日期>.txt` | 新增 | 回执/原始输出/负控 |

## 六、禁止修改范围（零改动）

`agent/analysis/**`、`adapters/**`、`agent/evidence_store.py`、`agent/budget.py`、`agent/checkpoint.py`、`agent/gates.py`、`agent/retry_protocol.py`、`agent/types.py`、`verify-arena.sh`、全部既有测试、`arcanum-spark`、冻结文档。确需改 → 停手上报。

## 七、回归 / 负控 / 交付物

- 全量 `python -m unittest discover -s tests`：**702 + 新增 OK**（skip=3，xfail=6 保持）；`bash verify-arena.sh` PASS；旧 88=88；M15 定向 10/10；import-direction 测试 PASS。
- 负控（WorkBuddy 自做；ZCode 重做）：① engine 分支改走 mock → engine 测试必红；② 去掉 mode 校验 → 非法值测试必红；③ 去掉 eligibility 判定（partial 也 eligible）→ 对应测试必红；④ 去掉 T-33 无提交限制（构造 intent/submit）→ 对应测试必红；⑤ 去掉 internal 安全前提（无条件重试）→ 对应测试必红；⑥ 把 max_attempts=3 写成 4 → 对应测试必红。
- 交付：修改后的 `task_runner.py`、新测试文件、`docs/P2-实施说明…` 追加段、`reports/p2-4-实施回执-…md`、`reports/p2-4-测试输出-…txt`、`reports/p2-4-负控记录-…txt`；前后完整 SHA-256；不 commit/push。
- ZCode 独立复核 → GPT 终验 P2-4 → P2 整包（P2-1..P2-4）终审（四步全过 → P2 ACCEPTED）。

## 八、v0.1 → v0.2 修订对照（GPT建议74 R1–R6）

| 编号 | 修订内容 | 落实 |
|---|---|---|
| R1 | 明确 engine 分支全部生命周期出口（成功/非 eligible/eligible/四类 AnalysisError/重试耗尽）状态转移+checkpoint+audit；T-33 P2 最小 no-submit 转移 | §三 D 表 |
| R2 | internal 新 run_id 重试安全前提（无未结算 UNKNOWN、无不允许外部副作用、预算/deadline 允许、新 run_id 严格不同、旧审计保留；不满足→T-32） | §三 E |
| R3 | port_unavailable `max_attempts=3`（含首次，最多 2 次重试）；释放 permit→退避 0.5s→重入闸→重查 deadline/budget/cancel；RUNNING 保持；耗尽 T-32；P2 不启用 T-32 后新 run_id 重试 | §三 F |
| R4 | stop_reason 十场景全量表驱动断言 + engine 集成 + 特别断言 | §三 G + §四 #12 |
| R5 | ConfigSnapshot / budget_snapshot 字段语义（stage_models mock ≠ engine 分支是 mock；64=引擎单次上限非赛事/全局预算；{} = 未提供预算快照非零/无限） | §三 C |
| R6 | eligible / deferred / no-submit 的 checkpoint/audit 字段约束 | §三 D 表 |

## 九、请 GPT 复核（4 问）

1. R1–R6 是否已按 GPT建议74 全部落实？有无遗漏或需再改？
2. T-33（P2 最小 no-submit 转移）的命名/守卫/字段（`submission_disposition="deferred_no_payload"`、`submission_deferred_reason="no_payload_adapter_p2"`）是否可接受？
3. internal 重试安全判据（只读检查 `{base}/analysis_runs/{old_run_id}/journal.jsonl` 是否存在未结算/UNKNOWN 模型调用；journal 缺失/不可读→不安全；P2 工具无外部副作用）是否可接受？还是采用更保守的默认（P2-4 默认 internal 不重试、直接 T-32）？
4. 本版是否可冻结为 P2-4 任务书 v0.2（仍不构成执行授权；通过后由用户单独授权 P2-4 代码实施）？

---

*ZCode 主会话，2026-12-29；P2-4 任务书草案 v0.2（按 GPT建议74 R1–R6 修订；不构成授权）。*
