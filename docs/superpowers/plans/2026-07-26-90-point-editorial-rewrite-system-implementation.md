# 90分编辑部小说重构系统（一期）Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use `superpowers:subagent-driven-development` to implement this plan task-by-task in the current session, or `superpowers:executing-plans` in a separate implementation session. Use `superpowers:test-driven-development` for every behavior change and `superpowers:verification-before-completion` before declaring a task complete.

**Goal:** 将当前单模型五阶段脚本替换为一套严格执行 v1.7 规格的小说重构系统：只继承核心卖点，通过两个早期AI盲评关口（三评审团）确定路线，锁定同一正文模型串行完成60章，并以结构化事实、独立双审、有限返工、四个检查点和外部ChatGPT评分支撑一期质量验收。

**Architecture:** 保留本地 Python CLI 和文件系统工件，不引入分布式队列、向量数据库或动态Agent集群。系统由一个可恢复调度器协调五个任务角色档位；运行身份、人工决定、模型切换和章节提交进入不可变根清单与追加哈希链；正文、交接单和事实变化以章节事务原子提交。创作运行与外部评分分离，正式验收只读取冻结配置和固定50本清单。

**Tech Stack:** Python 3.10+、OpenAI兼容客户端、PyYAML、Pydantic 2、标准库 `concurrent.futures`、`unittest`、文件系统原子替换。

---

## 执行基线

设计唯一依据：

- `docs/superpowers/specs/2026-07-26-90-point-editorial-rewrite-system-design.md`
- 规格版本：`v1.8`（已通过codex-peer-review，5轮，APPROVED；含分层全书质检、幕级摘要、容量验证、先导审计治理等全部修订）
- 规格 SHA-256：`BEA7E8C0282715AFE7EF22134DE0B49E8289ACDCA2C8AD9D68F8F6A34776FB77`
- 模型与供应商起点：`config.0725-02.yaml`

本文件完整替代旧版“原计划 + 增量”结构。实现时不得再把旧Task正文当作有效要求；规格与本计划冲突时，以规格v1.7为准。**注意：本计划各Task正文仍按v1.6的人工关口撰写，执行前必须先应用下方"v1.7关口AI化变更指令"，该指令覆盖Task正文中所有与之冲突的步骤。**

## v1.7关口AI化变更指令（覆盖Task 7/8/13相关步骤）

规格§4.3/§4.5/§4.8已把两个人工盲选关口替换为AI盲评评审团。对本计划的强制覆盖如下：

1. **新增`gate_judge`档位**（配置schema，Task 1）：三名评审配置，物理模型互异且均不得与`writer`/`architect`相同；违反时配置加载直接拒绝。任务参数新增`gate_review`（温度0.1—0.2、推理高）。`gate_judge`纳入指纹关键档位与自动备用清单（备用同受物理模型约束；关口中途切换则该评审本关口裁决作废、重新完整评审）。
2. **关口执行改造**（Task 7/8）：`export_proposal_gate`/`export_sample_gate`产出的匿名包不再交人工，而是并发分发给三名评审；每名评审输出结构化裁决（逐候选合格/不合格＋固定维度排序＋简短理由，schema校验）；纯程序确定性聚合——合格=≥2票，排序按Borda（第1名得候选数-1分递减），平局按预先固定的评审优先序打破；关口一取合格前2、关口二取第1。全部不合格走既有重生成路径，额度不变。
3. **状态机**（Task 4/13）：`RunStatus`删除`awaiting_human`，合法运行状态为`running / paused / blocked / complete`；关口状态改为"评审中、已裁决、重新生成中"。删除单日人工上限与FIFO排队；关口评审调用计入单本成本止损。
4. **记录**（Task 4/14）：三份裁决原文＋聚合过程＋结果写入哈希链追加记录；创作记录中"人工决定"改为"关口评审决定"；记录指标增加各评审分歧率。
5. **先导新增假设5**（Task 15或先导工序）：先导5本每次关口裁决同步人工盲评复核，AI与人工一致率≥80%（关口一按候选集合、关口二按胜出），不达标改评审细则或换`gate_judge`模型后重新先导——这是全流程唯一的人工介入点。
6. 里程碑"可人工完成两次盲选"改为"关口评审团自动完成两次盲评并锁定样稿"。

项目当前没有 `.git`。各Task末尾保留建议提交点，但在用户明确初始化Git之前只执行测试和文件核验，不执行 `git commit`，也不为完成本计划擅自初始化仓库。

## 范围控制

一期只实现：

- 本地单机、有上限的并发。
- 两个AI盲评关口：立项盲评、样稿盲评（三评审团，见v1.7关口AI化变更指令）。
- 运维层面的暂停、恢复和终止。
- 固定60章生产、检查点返工和六类交付。
- 外部ChatGPT评分包、结果导入、三次中位数和50本验收判定。

一期明确不实现：

- 平台审核反馈回流。
- Redis、Celery、多机调度。
- 向量数据库。
- 在线学习、奖励模型、微调。
- 动态创建Agent或Agent辩论。
- 第三个创作关口。
- 内部最终数字评分。

## 目标文件结构

新建：

- `src/configuration.py`
- `src/schemas.py`
- `src/artifact_store.py`
- `src/model_router.py`
- `src/run_state.py`
- `src/task_executor.py`
- `src/prompts.py`
- `src/editorial_pipeline.py`
- `src/fact_store.py`
- `src/context_builder.py`
- `src/quality_pipeline.py`
- `src/chapter_pipeline.py`
- `src/checkpoint_pipeline.py`
- `src/evaluation_pipeline.py`
- `tests/fakes.py`
- `tests/test_configuration.py`
- `tests/test_schemas.py`
- `tests/test_artifact_store.py`
- `tests/test_model_router.py`
- `tests/test_run_state.py`
- `tests/test_task_executor.py`
- `tests/test_editorial_pipeline.py`
- `tests/test_fact_store.py`
- `tests/test_context_builder.py`
- `tests/test_quality_pipeline.py`
- `tests/test_chapter_pipeline.py`
- `tests/test_checkpoint_pipeline.py`
- `tests/test_engine_integration.py`
- `tests/test_evaluation_pipeline.py`
- `config.090-candidate.yaml`
- `evaluation.090-candidate.yaml`（评分通道选定后由校准流程生成）
- `docs/evaluation-protocol.md`

修改：

- `requirements.txt`
- `src/llm_client.py`
- `src/engine.py`
- `src/main.py`
- `tests/test_config_handling.py`
- `config.example.yaml`
- `README.md`
- `docs/architecture.md`

最终删除：

- `src/agents.py`

不新增 `run_manifest.py`、`source_pipeline.py`、`acceptance.py` 等薄包装模块；相应职责分别归入 `artifact_store.py`、`editorial_pipeline.py` 和 `evaluation_pipeline.py`，控制一期模块数量。

## 阶段验收门

1. **底座门：Task 1—5**
   - 配置、schema、模型身份、事务存储、暂停恢复均可独立测试。
   - 未通过前不得接真实创作流程。
2. **选品门：Task 6—8**
   - 能完整读取原作并停在两个合法人工关口。
   - 胜出前三章被锁定，不能被后续流程改写。
3. **成书门：Task 9—13**
   - 事实、上下文、双审、两轮返工、四个检查点和60章串行提交通过假模型端到端测试。
4. **验收门：Task 14—16**
   - 六类交付、外部评分协议、先导判据和50本数学止损可重复执行。

---

## Phase A：先建立可信运行底座

### Task 1：类型化配置、候选基线和冻结规则

**Status:** Complete（2026-07-27；47项测试通过；规格审查和代码质量审查通过；项目无Git，提交步骤跳过）

**Files:**

- Create: `src/configuration.py`
- Create: `tests/test_configuration.py`
- Create: `config.090-candidate.yaml`
- Modify: `requirements.txt`
- Modify: `config.example.yaml`

- [ ] **Step 1：先写配置失败测试**

测试必须覆盖：

1. 相对路径按配置文件所在目录解析。
2. `book.total_chapters` 只能为60。
3. 全书硬上限固定为100000有效字符，目标下限为60000。
4. 普通章参考带900—1500、关键章参考带1500—2200；这些字段命名必须包含 `reference`，不得伪装为硬失败阈值。
5. 上下文窗口只能是默认2、动态1—3，目标字符预算为6000—9000。
6. 检查点必须恰为 `[15, 30, 45, 60]`。
7. 章节创作修订上限为2，分幕和全书修复上限各为1。
8. `writer.fallbacks` 非空时拒绝加载。
9. 任务温度超出规格 §11.1 对应区间时拒绝加载。
10. 正式模式下四个关键档位的身份能力不能为 `none`，且必须有冻结身份值。
11. 开发与A/B模式允许 `none`，但配置对象必须带出漂移风险标记。
12. 题材标签必须来自冻结题材注册表；正式模式禁止命令行覆盖标签。
13. `max_cumulative_paused_seconds`、`max_pause_cycles`、单次最长暂停、调用上限和费用上限均必须为正数。
14. 工作目录与输出目录不能相同，也不能与另一实验复用同一路径。
15. 外部评分配置不得出现在创作配置schema中。
16. A/B配置比较忽略允许变化的输入路径、实验ID和输出目录后，只允许一个主要变量组发生变化。
17. 全期预算必须覆盖至少两轮完整正式验收及评分，少于该下限时不能冻结正式基线。

- [ ] **Step 2：确认测试因缺少模块而失败**

Run:

```powershell
python -m unittest tests.test_configuration -v
```

Expected: `ModuleNotFoundError: No module named 'configuration'`。

- [ ] **Step 3：增加依赖并实现严格配置schema**

`requirements.txt` 固定为：

```text
openai>=1.30.0
pyyaml>=6.0
pydantic>=2.7
```

`src/configuration.py` 使用 `extra="forbid"`，至少定义：

- `RunMode = development | ab | pilot | formal`
- `IdentityMode = stable_fingerprint | snapshot_id | none`
- `BookConfig`
- `ProviderConfig`
- `ModelTarget`
- `ProfileConfig`
- `TaskRouteConfig`
- `ContextConfig`
- `QualityConfig`
- `RuntimeConfig`
- `BudgetConfig`
- `HumanGateConfig`
- `GenreRoutingConfig`
- `RewriteConfig`
- `load_rewrite_config(path)`
- `freeze_candidate_config(candidate_path, probe_results, output_path)`
- `compare_experiment_configs(base_path, candidate_path)`

五个档位名称固定为：

```text
utility
architect
writer
editorial_reviewer
continuity_reviewer
```

任务路由至少包含：

```text
extract_source
merge_source_notes
synthesize_market_card
generate_proposal
build_candidate_architecture
write_sample_chapter
build_full_architecture
write_chapter
extract_handoff
extract_fact_delta
editorial_review
continuity_review
patch_chapter
rewrite_chapter
replan_chapter
repair_arc
repair_book
format_deliverables
```

`freeze_candidate_config` 只能在先导身份探测通过后生成正式基线；它写入解析后的模型快照或稳定指纹、配置内容哈希和冻结时间。不得在候选配置里放伪造指纹或未经探测的虚构值。

`compare_experiment_configs` 将模型档位、任务参数、上下文、质检规则和题材路由分别视为主要变量组；一次A/B只允许一个组变化。`writer`组变化时强制新运行ID，并从样稿盲选流程重新执行，禁止中途续接旧正文。

- [ ] **Step 4：建立 `config.090-candidate.yaml`**

配置从 `config.0725-02.yaml` 迁移到五档：

| 档位 | 主模型 | 自动备用 |
|---|---|---|
| `utility` | `deepseek-v4-flash` | 允许冻结清单 |
| `architect` | `openai/gpt-5.4` | 仅技术故障允许 |
| `writer` | `openai/gpt-5.4` | 禁止 |
| `editorial_reviewer` | `glm-5.2` | 允许冻结清单 |
| `continuity_reviewer` | `openai/gpt-4o` | 允许冻结清单 |

任务温度采用规格区间内的单一确定值。候选配置使用 `run_mode: pilot`；正式 `config.090-baseline.yaml` 由冻结命令在Task 16生成，不手工复制。

- [ ] **Step 5：运行配置回归**

Run:

```powershell
python -m unittest tests.test_configuration tests.test_config_handling -v
```

Expected: 全部 `OK`。

- [ ] **Step 6：提交点**

Git已初始化时提交：

```powershell
git add requirements.txt src/configuration.py tests/test_configuration.py config.090-candidate.yaml config.example.yaml
git commit -m "feat: define frozen editorial configuration"
```

---

### Task 2：统一领域schema和确定性字数口径

**Status:** Complete（2026-07-27；91项全量测试通过；规格审查和代码质量审查通过；项目无Git，提交步骤跳过）

**Files:**

- Create: `src/schemas.py`
- Create: `tests/test_schemas.py`

- [ ] **Step 1：写schema校验测试**

测试有效与无效实例，覆盖：

- `MarketValueCard`
- `Proposal`
- `CandidateArchitecture`
- `StoryBible`
- `ChapterContract`
- `ChapterVersion`
- `Handoff`
- `Entity`
- `FactRecord`
- `FactDelta`
- `EvidenceAnchor`
- `ReviewIssue`
- `ReviewDecision`
- `LengthException`
- `RepairPlan`
- `ProvisionalMaterial`
- `ModelSwitch`
- `FeedManifest`
- `ScoreResult`

固定枚举：

```text
ReviewStatus: pass | patch | rewrite | replan
CandidateStatus: qualified | candidate_failed | rejected
RunStatus: running | awaiting_human | paused | blocked | complete
LengthMode: normal | critical
ContinuityMode: reset | normal | continuous
```

特别断言：

1. `ReviewDecision` 不能返回 `blocked`。
2. `FactRecord.subject_entity_id` 必须是稳定ID，不能只给人物姓名。
3. 关系事实必须有主体、客体和关系类型；双向关系通过两条互引记录表达。
4. 状态变化必须包含章节号、正文版本ID和字符区间证据。
5. `supersedes` 只引用旧事实ID，不覆盖旧记录。
6. `ReviewIssue` 必须带类别、严重度、证据范围和建议状态。
7. `ChapterContract` 必须记录契约版本、主动选择、开始/结束状态、章尾驱动力、下一章承接、长度模式、连续模式和早期引用章节。
8. `ProvisionalMaterial` 必须记录架构、候选章、事实库和交接单版本依赖。

- [ ] **Step 2：确认测试失败**

Run:

```powershell
python -m unittest tests.test_schemas -v
```

Expected: 缺少 `schemas` 模块。

- [ ] **Step 3：实现严格Pydantic模型**

所有模型：

- 禁止未知字段。
- ID采用调用方提供的稳定字符串，不在schema内随机生成。
- 时间使用带时区ISO 8601字符串。
- 版本号为正整数。
- 字符区间采用左闭右开 `[start, end)`，且 `start` 不小于0、`start` 小于 `end`、`end` 不大于 `effective_text_length`。

实现：

```text
effective_character_count(markdown_text)
canonical_json_bytes(model_or_mapping)
canonical_field_map(model_or_mapping)
```

`effective_character_count` 去除章节标题、Markdown标题标记、代码围栏和首尾空白，再统计正文全部非空白Unicode字符。测试必须包含中文、标点、数字、拉丁字母、空格和换行。

- [ ] **Step 4：验证**

Run:

```powershell
python -m unittest tests.test_schemas -v
```

Expected: 全部 `OK`。

- [ ] **Step 5：提交点**

```powershell
git add src/schemas.py tests/test_schemas.py
git commit -m "feat: add editorial domain schemas"
```

---

### Task 3：不可变运行清单、哈希链和章节事务

**Status:** Complete（2026-07-27；148项全量测试通过；规格审查和代码质量审查通过；项目无Git，提交步骤跳过）

**Files:**

- Create: `src/artifact_store.py`
- Create: `tests/test_artifact_store.py`

- [ ] **Step 1：写存储失败测试**

覆盖：

1. 创建运行后生成不可变 `metadata/root.json`。
2. 根清单绑定原作哈希、完整配置快照及哈希、提示词哈希、题材公约哈希、代码内容哈希、允许模型集和备用策略。
3. 人工决定、模型切换和章节提交生成独立不可变事件文件，事件带前序哈希。
4. `metadata/head.json` 通过同目录临时文件和 `os.replace` 原子更新。
5. 篡改任一历史事件或根清单后恢复必须失败。
6. 恢复按最新合法模型切换校验，不错误要求回到初始主模型。
7. 未被头指针引用的 `staging/` 内容在恢复时清理。
8. 同一 `(run_id, chapter_no, prose_version)` 重复提交不产生第二个定稿。
9. 章节正文、交接单、事实变化任一schema失败时，三者都不提交。
10. 工作目录属于另一运行ID时拒绝复用。
11. 每次模型任务输入都能保存 `input_field_manifest`，记录字段路径、规范化值哈希和来源工件。

- [ ] **Step 2：确认失败**

Run:

```powershell
python -m unittest tests.test_artifact_store -v
```

Expected: 缺少 `artifact_store` 模块。

- [ ] **Step 3：实现最小文件协议**

目录固定为：

```text
workspace/{run_id}/
  metadata/root.json
  metadata/head.json
  metadata/events/000001-{event_hash}.json
  metadata/input-manifests/{task_call_id}.json
  gates/
  planning/
  chapters/001/contracts/
  chapters/001/prose/
  chapters/001/reviews/
  chapters/001/commits/
  facts/snapshots/
  staging/
  reports/
```

公开接口固定为：

```text
ArtifactStore.create_run(root_manifest)
ArtifactStore.verify_and_recover(current_environment)
ArtifactStore.append_event(event_type, payload)
ArtifactStore.latest_event(event_type)
ArtifactStore.write_versioned_artifact(relative_dir, version_id, data)
ArtifactStore.stage_chapter_commit(chapter_version, handoff, fact_delta)
ArtifactStore.commit_staged_chapter(idempotency_key)
ArtifactStore.save_input_manifest(task_call_id, fields)
ArtifactStore.invalidate_from(event_sequence, reason)
```

代码版本哈希使用 `src/`、`requirements.txt`、提示词文件和题材公约文件的内容哈希；不依赖Git存在。

- [ ] **Step 4：验证故障恢复**

Run:

```powershell
python -m unittest tests.test_artifact_store -v
```

Expected: 全部 `OK`，测试中途模拟写入失败后，头指针仍指向最后一个完整事件。

- [ ] **Step 5：提交点**

```powershell
git add src/artifact_store.py tests/test_artifact_store.py
git commit -m "feat: add immutable run and atomic chapter storage"
```

---

### Task 4：任务级模型路由、身份核验和漂移处置

**Status:** Complete（2026-07-27；227项全量测试通过；规格审查和代码质量审查通过；项目无Git，提交步骤跳过）

**Files:**

- Modify: `src/llm_client.py`
- Create: `src/model_router.py`
- Create: `tests/test_model_router.py`
- Create: `tests/fakes.py`

- [x] **Step 1：先写路由测试**

覆盖：

1. 每个任务使用配置中的档位、温度、推理强度和输出上限。
2. `write_sample_chapter`、`write_chapter`、`patch_chapter`、`rewrite_chapter` 和修复正文始终使用同一锁定 `writer` 身份。
3. `replan_chapter`、`repair_arc`、`repair_book` 只路由到 `architect`。
4. `writer` 技术失败只重试同一模型，重试耗尽抛出可暂停故障。
5. `architect` 只在技术失败时切到冻结备用；质量问题不能触发切换。
6. `stable_fingerprint` 比较响应稳定指纹。
7. `snapshot_id` 同时比较请求解析结果和响应精确快照ID。
8. 声明身份模式但响应缺少必需字段时拒收。
9. 身份不匹配的响应不得写入暂存。
10. 正式模式拒绝任何关键档位 `none`。
11. 每次合法切换追加 `model_switch` 事件。
12. 四个关键档位漂移抛出 `CriticalModelDrift`；`utility` 漂移抛出 `UtilityModelDrift` 并携带最后一次通过的调用序号。
13. 调用usage进入成本账本；健康探测与失败调用同样计数。
14. 结构化调用在JSON/schema错误时只做技术重试，不消耗创作修订额度。
15. 供应商不支持温度或推理强度时不发送对应参数，但配置仍需通过任务合法区间校验并记录实际生效能力。

- [x] **Step 2：确认失败**

Run:

```powershell
python -m unittest tests.test_model_router -v
```

Expected: 缺少新响应对象与路由器。

- [x] **Step 3：升级通信层**

`LLMClient.chat` 不再返回裸字符串，返回：

```text
content
requested_model
resolved_model
system_fingerprint
prompt_tokens
completion_tokens
provider_request_id
```

不得在 `LLMClient` 内决定创作任务的备用模型；技术重试、身份核验、切换和结构化schema验证由 `ModelRouter` 统一处理。

`ModelRouter` 公开：

```text
call_text(task_name, system_prompt, user_prompt, input_fields)
call_structured(task_name, system_prompt, user_prompt, schema_type, input_fields)
probe_profile(profile_name)
validate_pilot_identity_capabilities()
current_model_identity(profile_name)
```

每次调用在发出请求前保存输入字段清单，成功响应通过身份核验后才返回调用方。

- [x] **Step 4：实现可编程假路由**

`tests/fakes.py` 提供按任务名排队返回结构化对象、记录调用顺序、模拟技术失败、漂移、暂停和费用的 `FakeRouter`。全部后续测试使用它，禁止真实网络请求。

- [x] **Step 5：验证**

Run:

```powershell
python -m unittest tests.test_model_router -v
```

Expected: 全部 `OK`。

- [ ] **Step 6：提交点（项目无Git，跳过）**

```powershell
git add src/llm_client.py src/model_router.py tests/test_model_router.py tests/fakes.py
git commit -m "feat: route models with identity enforcement"
```

---

### Task 5：运行状态、成本止损、自动暂停恢复和有界并发

**Status:** Complete（2026-07-27；311项全量测试通过；规格审查和代码质量审查通过；项目无Git，提交步骤跳过）

**Files:**

- Create: `src/run_state.py`
- Create: `src/task_executor.py`
- Create: `tests/test_run_state.py`
- Create: `tests/test_task_executor.py`

- [x] **Step 1：写运行状态测试**

覆盖：

- 合法运行状态只含 `running / awaiting_human / paused / blocked / complete`。
- 候选失败不会直接把运行标为 `blocked`。
- 只有规格 §9.1 列出的原因可以进入 `blocked`。
- 技术重试耗尽进入 `paused`，不消耗创作修订额度。
- 健康探测成功后自动恢复，同一运行ID和配置继续，技术重试计数清零。
- 单次暂停、累计暂停或暂停循环次数任一超限时自动 `blocked`，原因分别准确记录。
- 操作者可提前恢复或终止，但不新增创作决定。
- 关键模型身份不匹配时保持 `paused`，不能被普通健康探测自动解除；确认误报后记录证据并恢复，确认真实漂移后使正式创作轮失效。
- 调用数或费用达到单本上限时 `blocked`。
- 运行前预算估算包含架构、60章基础调用、返工余量和健康探测预留。
- 状态变更全部追加到运行事件链，不直接覆写历史。

测试注入假时钟，不真实等待。

- [x] **Step 2：写并发执行器测试**

覆盖：

- `map_ordered` 并发执行但结果顺序与输入一致。
- 并发数不超过配置。
- 任一任务失败时取消未开始任务并传播原始异常。
- `parallel_pair` 同时运行编辑审查与连续性检查。
- 关闭执行器后不遗留线程。

- [x] **Step 3：确认失败**

Run:

```powershell
python -m unittest tests.test_run_state tests.test_task_executor -v
```

Expected: 两个模块不存在。

- [x] **Step 4：实现状态和执行器**

公开接口：

```text
RunState.start_phase(name)
RunState.await_human(gate_name)
RunState.enter_paused(reason, profile)
RunState.record_probe(cost)
RunState.resume_from_probe()
RunState.resolve_model_drift(profile, resolution, evidence)
RunState.block(reason, earliest_chapter)
RunState.complete()
RunState.record_candidate_status(candidate_id, status)
RunState.record_revision(chapter_no, revision_no)
RunState.record_checkpoint_repair(checkpoint)
BudgetLedger.record_call(usage, estimated_cost)
BudgetLedger.ensure_within_limits()
TaskExecutor.map_ordered(fn, items, max_workers)
TaskExecutor.parallel_pair(left_fn, right_fn)
```

自动探测循环放在调度器调用的 `RunState.wait_for_recovery(probe, sleep, clock)` 中；测试传入立即推进的假 `sleep` 和假时钟。

- [x] **Step 5：验证**

Run:

```powershell
python -m unittest tests.test_run_state tests.test_task_executor -v
```

Expected: 全部 `OK`。

- [x] **Step 6：底座门全量验证**

Run:

```powershell
python -m unittest tests.test_configuration tests.test_schemas tests.test_artifact_store tests.test_model_router tests.test_run_state tests.test_task_executor tests.test_config_handling -v
```

Expected: 全部 `OK`，无网络访问。

- [ ] **Step 7：提交点（项目无Git，跳过）**

```powershell
git add src/run_state.py src/task_executor.py tests/test_run_state.py tests/test_task_executor.py
git commit -m "feat: add bounded runtime state and concurrency"
```

---

## Phase B：实现完整阅读和两个早期人工关口

### Task 6：提示词、原著全覆盖分析和核心卖点卡

**Status:** Complete（2026-07-27：374 项全量测试通过；Task 6 规格审查和代码质量审查通过；6 个关键场景连续 10 轮通过；项目无 Git，提交步骤跳过）

**Files:**

- Create: `src/prompts.py`
- Create: `src/editorial_pipeline.py`
- Create: `tests/test_editorial_pipeline.py`

- [x] **Step 1：写原著覆盖测试**

覆盖：

1. UTF-8、GB18030、UTF-16和Big5容错读取保留现有能力。
2. 分块优先按章节边界，超长章再按确定字符边界切分。
3. 源清单记录每块起止偏移、内容哈希和覆盖确认。
4. 分块必须连续、无重叠、无缺口，拼接后哈希与解码原文一致。
5. 分块分析可并发，但输出按原文顺序归位。
6. 每级归并调用前执行token容量预检；超限时增加归并层级。
7. 任一块缺失或失败时不得生成卖点卡。
8. 卖点卡完整包含规格 §4.1 六个字段。
9. 卖点卡之后的创作提示只引用卖点卡，不把原作人物、剧情和文风作为约束。

- [x] **Step 2：确认失败**

Run:

```powershell
python -m unittest tests.test_editorial_pipeline.EditorialSourceTests -v
```

Expected: 缺少编辑部流程。

- [x] **Step 3：实现提示词和分层归并**

`src/prompts.py` 只保存任务系统提示、输入模板和输出schema说明；不得包含模型ID或供应商逻辑。

`EditorialPipeline` 先实现：

```text
read_source(path)
build_source_manifest(text)
extract_source_notes(manifest)
merge_source_notes(notes)
build_market_value_card(merged_notes)
```

源分析工件：

```text
planning/source/manifest.json
planning/source/chunks/{index}.json
planning/source/notes/{index}.json
planning/source/merge/{level}-{index}.json
planning/market-value-card.json
```

- [x] **Step 4：验证**

Run:

```powershell
python -m unittest tests.test_editorial_pipeline.EditorialSourceTests -v
```

Expected: 全部 `OK`。

- [ ] **Step 5：提交点（项目无 Git，跳过）**

```powershell
git add src/prompts.py src/editorial_pipeline.py tests/test_editorial_pipeline.py
git commit -m "feat: read complete source and extract market hook"
```

---

### Task 7：三个隔离立项和人工关口一

**Status:** In progress

**Files:**

- Modify: `src/editorial_pipeline.py`
- Modify: `tests/test_editorial_pipeline.py`

- [ ] **Step 1：写立项与拒绝路径测试**

覆盖：

1. 三个立项分别只收到同一卖点卡和固定立场，不收到其他候选内容。
2. 三个立项并发生成，匿名展示顺序由持久化随机映射决定。
3. 每个立项包含规格 §4.2 全部字段和20/40/60章持续性压力测试结论。
4. 展示包不包含模型、供应商、生成顺序、真实候选ID或配置。
5. 人工逐一标记合格/不合格，再从合格项中选两个。
6. 两个及以上合格时只接受其中两个。
7. 恰好一个合格时锁定它，只补生一个名额；补生候选上下文隔离。
8. 零个合格时三项全部重生。
9. 补位和全量重生合计最多两轮。
10. 两轮后不足两个合格候选时运行 `blocked` 并生成失败原因。
11. 非法匿名ID、重复ID或未合格候选被选择时拒绝决定。
12. 等待人工时状态为 `awaiting_human`，恢复后不重复生成已完成立项。
13. 单日人工关口上限与FIFO排队信息进入关口状态。

- [ ] **Step 2：确认失败**

Run:

```powershell
python -m unittest tests.test_editorial_pipeline.ProposalGateTests -v
```

Expected: 缺少立项关口方法。

- [ ] **Step 3：实现关口一**

公开接口：

```text
EditorialPipeline.generate_proposals()
EditorialPipeline.export_proposal_gate()
EditorialPipeline.apply_proposal_decision(decision_file)
EditorialPipeline.regenerate_proposals_if_required()
```

决定文件schema固定为：

```json
{
  "gate": "proposal_selection",
  "qualified_aliases": ["匿名-17", "匿名-42"],
  "selected_aliases": ["匿名-17", "匿名-42"],
  "submitted_at": "2026-07-27T12:00:00+08:00"
}
```

零或一个合格项时，`selected_aliases` 分别为空数组或只含已锁定项；调度器依据合格数量执行固定重生规则。

- [ ] **Step 4：验证**

Run:

```powershell
python -m unittest tests.test_editorial_pipeline.ProposalGateTests -v
```

Expected: 全部 `OK`。

- [ ] **Step 5：提交点**

```powershell
git add src/editorial_pipeline.py tests/test_editorial_pipeline.py
git commit -m "feat: add blind proposal gate"
```

---

### Task 8：候选架构、串行前三章、人工关口二和样稿锁定

**Files:**

- Modify: `src/editorial_pipeline.py`
- Create: `src/chapter_pipeline.py`
- Modify: `tests/test_editorial_pipeline.py`

- [ ] **Step 1：写候选流程测试**

覆盖：

1. 两个候选之间并发；单个候选内部第1、2、3章严格串行。
2. 候选必须先完成四幕骨架、人物弧、矛盾升级、结局、后续走向、20/40/60压力测试和前三章契约，之后才能写样稿。
3. 第2章读取第1章合格定稿，第3章读取第1—2章合格定稿。
4. 每章先生成临时交接单和事实变化，再并发双审；双审通过后才能作为候选定稿。
5. 候选章同样最多两轮创作修订。
6. 修订耗尽标记 `candidate_failed`，不会直接终止另一个候选。
7. 失败候选整体架构与样稿最多重生一次。
8. 无法形成两套合格候选时运行 `blocked`，不导出残缺人工包。
9. 人工包只展示匿名前三章、后续走向、人物弧、最终高潮和压力测试。
10. 人工可选唯一胜出项，也可拒绝两项。
11. 两项均拒绝时，基于原两个入选立项重生候选最多一轮并使用新匿名ID。
12. 再次拒绝后运行 `blocked`。
13. 胜出第1—3章写入锁定事件；任何普通返工、检查点返工或全书返工都不能创建其新正文版本。

- [ ] **Step 2：确认失败**

Run:

```powershell
python -m unittest tests.test_editorial_pipeline.SampleGateTests -v
```

Expected: 候选样稿方法缺失。

- [ ] **Step 3：实现候选生产和关口二**

本Task先在 `src/chapter_pipeline.py` 建立共享的候选章节生产核心，后续Task 12在同一模块扩展正式第4—60章事务，禁止在 `EditorialPipeline` 内复制一套修订循环。定义 `ChapterReviewer` 协议，测试注入假审查器；Task 11实现的 `QualityPipeline` 必须满足该协议。

公开接口：

```text
ChapterPipeline.produce_candidate_chapter(candidate_id, contract, candidate_context)
EditorialPipeline.generate_candidate_packages(selected_proposals)
EditorialPipeline.export_sample_gate()
EditorialPipeline.apply_sample_decision(decision_file)
EditorialPipeline.regenerate_candidates_once()
EditorialPipeline.lock_winning_sample(candidate_id)
```

决定文件只允许两种形态：

```json
{
  "gate": "sample_selection",
  "selected_alias": "样稿-28",
  "reject_all": false,
  "submitted_at": "2026-07-27T12:00:00+08:00"
}
```

```json
{
  "gate": "sample_selection",
  "selected_alias": null,
  "reject_all": true,
  "submitted_at": "2026-07-27T12:00:00+08:00"
}
```

- [ ] **Step 4：实现全书架构扩展**

`build_full_architecture` 必须：

- 从锁定正文提取第1—3章既有事实、状态、伏笔和声音样本。
- 以锁定正文为准修订第1—3章契约版本，不反向修改正文。
- 生成恰好60个连续编号契约。
- 生成世界规则、人物关系、伏笔兑现表、文风禁用表达和全书事实库初始状态。
- 标明15、30、45、60四个强制检查点。
- 必要时允许配置轻量复核点，但不生成固定重型循环。
- 若不能在不改样稿的前提下形成可持续架构，运行 `blocked`，不新增人工关口。

- [ ] **Step 5：选品门验证**

Run:

```powershell
python -m unittest tests.test_editorial_pipeline -v
```

Expected: 原著覆盖、关口一、关口二、样稿锁定和全书架构测试全部 `OK`。

- [ ] **Step 6：提交点**

```powershell
git add src/editorial_pipeline.py tests/test_editorial_pipeline.py
git commit -m "feat: select and lock qualified opening sample"
```

---

## Phase C：实现串行正文、连续性和有限修复

### Task 9：事实库、快照、回滚和下游消费追踪

**Files:**

- Create: `src/fact_store.py`
- Create: `tests/test_fact_store.py`

- [ ] **Step 1：写事实库测试**

覆盖：

1. 人物、地点、物品、势力使用稳定实体ID，别名挂同一实体。
2. 时序变化新增事实并通过 `supersedes` 指向旧事实。
3. 按章节号和活跃正文版本链查询当时有效值。
4. 双向关系必须写两条互引有向事实。
5. 缺正文证据、正文版本错误或证据范围越界时拒绝合并。
6. 每章提交后生成事实快照。
7. 回改第K章时回滚到K-1快照，旧正文版本派生事实从活跃链失效。
8. 重放按章节顺序重建，不把旧新版本事实混在同一活跃链。
9. 既有事实错误的纠正保留原因和来源，不覆写历史。
10. `utility` 结构化产物逐字段规范化比较。
11. 只有变化字段出现在下游输入字段清单时才触发回滚。
12. 回滚点为最早消费变化字段的任务；未消费字段只记录差异。
13. 无法结构化的utility结果只能标为日志/展示用途，禁止成为创作依赖。
14. `format_deliverables` 只能读取最终工件并写交付目录，不得出现在任何创作任务的输入依赖图中；漂移后重跑格式化不触发正文回滚。

- [ ] **Step 2：确认失败**

Run:

```powershell
python -m unittest tests.test_fact_store -v
```

Expected: 缺少事实库。

- [ ] **Step 3：实现事实存储与漂移扩散计划**

公开接口：

```text
FactStore.register_entities(entities)
FactStore.validate_delta(chapter_version, prose, delta)
FactStore.merge_delta(delta)
FactStore.snapshot(chapter_no)
FactStore.query_for_contract(contract)
FactStore.rollback_to(chapter_no)
FactStore.replay(chapter_commits)
FactStore.compare_utility_recompute(old_value, new_value)
FactStore.plan_consumption_rollback(changed_fields, input_manifests)
```

`plan_consumption_rollback` 是确定性图遍历，不调用LLM，不以原始文本哈希直接判断语义等价。

- [ ] **Step 4：验证**

Run:

```powershell
python -m unittest tests.test_fact_store -v
```

Expected: 全部 `OK`。

- [ ] **Step 5：提交点**

```powershell
git add src/fact_store.py tests/test_fact_store.py
git commit -m "feat: add versioned fact store and rollback planning"
```

---

### Task 10：动态上下文、声音样本和确定性裁剪

**Files:**

- Create: `src/context_builder.py`
- Create: `tests/test_context_builder.py`

- [ ] **Step 1：写上下文测试**

覆盖：

- `normal` 使用前2章。
- `continuous` 使用前3章。
- `reset` 使用前1章。
- 第2章只读第1章；第3章读第1—2章。
- 回收旧伏笔时附加契约指定旧章片段。
- 不提供完整60章大纲或整份事实库。
- 相关主要人物各含3—5句已定稿声音样本。
- 第N-1章交接单、章节契约、文风规范和卖点摘要永不裁剪。
- 超过9000字符时严格按“旧片段转摘要 → 前文3降2降1并用交接单替代 → 事实/伏笔只留明确引用”顺序裁剪。
- 每次裁剪进入创作记录。
- 最终上下文目标位于6000—9000字符；不可裁剪项本身超限时技术失败，不静默截断。
- 输入字段清单精确记录序列化进入提示词的字段。
- provisional材料任一依赖版本变化时拒绝使用并重建。

- [ ] **Step 2：确认失败**

Run:

```powershell
python -m unittest tests.test_context_builder -v
```

Expected: 缺少上下文组装器。

- [ ] **Step 3：实现固定上下文段**

顺序固定为：

```text
核心卖点与阅读承诺
文风规范与禁止表达
当前分幕目标与局势
本章契约
下一章承接目标
相关人物、关系、能力、认知与声音样本
相关伏笔和未关闭剧情线
上一章交接单
近期定稿正文
契约指定的旧章节片段
```

公开接口：

```text
ContextBuilder.prepare_provisional(contract, dependency_versions)
ContextBuilder.validate_provisional(material, current_versions)
ContextBuilder.build(contract)
ContextBuilder.trim_to_budget(context_parts)
```

- [ ] **Step 4：验证**

Run:

```powershell
python -m unittest tests.test_context_builder -v
```

Expected: 全部 `OK`。

- [ ] **Step 5：提交点**

```powershell
git add src/context_builder.py tests/test_context_builder.py
git commit -m "feat: build deterministic chapter context"
```

---

### Task 11：独立双审、问题合并和长度例外

**Files:**

- Create: `src/quality_pipeline.py`
- Create: `tests/test_quality_pipeline.py`

- [ ] **Step 1：写质量判定测试**

覆盖：

1. 编辑审查和连续性审查并发、上下文独立。
2. 严重度固定为 `replan > rewrite > patch > pass`。
3. 审查器不能直接返回 `blocked`。
4. 红线至少触发 `rewrite` 或 `replan`。
5. 两个问题只有“类别相同、同一实体或事实、缺陷断言一致”时合并。
6. 合并后保留双方原始诊断。
7. 证据位置重叠但缺陷不同的条目不合并。
8. 连续性审查同时验证临时事实变化的正确性与完整性。
9. 题材公约由预登记标签确定性加载，不能由审查器或操作者临时替换。
10. 章节先审有效事件、状态变化、主线/关系/伏笔推进、追读力，最后才检查长度。
11. 参考带外章节只有给出情节密度理由并生成 `LengthException` 才能 `pass`。
12. 短但完整的章节不自动扩写；长但高密度章节不自动压缩。
13. 全书累计有效字符预计越过100000时必须产生压缩问题，不能进入外部评分。
14. 全书低于60000不自动失败，但全书质检必须明确确认无情节缺失和节奏失衡。
15. 内部结果不包含数字总分或四维加权分。

- [ ] **Step 2：确认失败**

Run:

```powershell
python -m unittest tests.test_quality_pipeline -v
```

Expected: 缺少质量流程。

- [ ] **Step 3：实现一票、四镜、红线诊断**

公开接口：

```text
QualityPipeline.review_candidate_chapter(contract, prose, handoff, fact_delta)
QualityPipeline.review_chapter(contract, prose, handoff, fact_delta)
QualityPipeline.review_checkpoint(checkpoint_no, review_package)
QualityPipeline.review_book(review_package)
aggregate_review_decisions(editorial, continuity)
merge_review_issues(editorial_issues, continuity_issues)
evaluate_length_exception(contract, prose, density_findings)
```

审查器只诊断，不修改正文。题材公约和审查提示词内容哈希必须已进入根清单。

- [ ] **Step 4：验证**

Run:

```powershell
python -m unittest tests.test_quality_pipeline -v
```

Expected: 全部 `OK`。

- [ ] **Step 5：提交点**

```powershell
git add src/quality_pipeline.py tests/test_quality_pipeline.py
git commit -m "feat: add independent editorial quality review"
```

---

### Task 12：章节事务、两轮创作修订和严格串行定稿

**Files:**

- Modify: `src/chapter_pipeline.py`
- Create: `tests/test_chapter_pipeline.py`

- [ ] **Step 1：写章节状态机测试**

至少覆盖：

1. 初稿直接 `pass`。
2. 第一轮 `patch` 后通过。
3. 第一轮 `rewrite` 后通过。
4. 第一轮 `replan`：architect生成新契约版本，writer整章重写。
5. 第一轮仍失败时，第二轮固定为architect复查契约 + writer最后一次整章重写。
6. 第二轮后仍不通过，运行 `blocked`，下一章不生成。
7. 技术/schema重试不增加创作修订计数。
8. `patch` 只修改定位段落，并做章节边界与结束状态校验。
9. `rewrite` 生成完整新正文版本。
10. 第N章最终正文生成前，第N-1章必须存在已提交定稿。
11. 正文候选后先生成约200—400字临时交接单和临时事实变化，再启动双审。
12. 只有双审 `pass` 后正文、交接单和事实变化才原子提交。
13. 三者任一失败时，事实库和头指针保持原状态。
14. 第1—3章锁定后 `produce(1..3)` 拒绝执行。
15. 正文、局部修补、整章重写和修复正文的模型身份完全一致。
16. 第N+1章 provisional 契约/资料可并发准备，但依赖版本变化后必须失效。
17. 100000有效字符硬上限在提交前检查；越界章先走压缩修订，不能直接提交。
18. writer输出不能把 `normal` 自行改为 `critical`；长度模式变化只能通过architect生成的新契约版本。

- [ ] **Step 2：确认失败**

Run:

```powershell
python -m unittest tests.test_chapter_pipeline -v
```

Expected: 候选章节核心尚不支持正式章节事务、事实库和第4—60章串行约束。

- [ ] **Step 3：实现章节执行顺序**

公开接口：

```text
ChapterPipeline.produce(contract)
ChapterPipeline.generate_candidate(contract, context)
ChapterPipeline.extract_temporary_handoff(chapter_version)
ChapterPipeline.extract_temporary_fact_delta(chapter_version)
ChapterPipeline.repair(contract, chapter_version, decision, revision_no)
ChapterPipeline.commit_passed_chapter(chapter_version, handoff, fact_delta)
ChapterPipeline.rebuild_handoff_and_delta(chapter_version)
```

路由固定：

| 审查结果 | 第一次修订 | 第二次修订 |
|---|---|---|
| `patch` | writer局部修补 | architect复查契约 + writer整章重写 |
| `rewrite` | writer整章重写 | architect复查契约 + writer整章重写 |
| `replan` | architect新契约 + writer整章重写 | architect复查契约 + writer整章重写 |

- [ ] **Step 4：验证**

Run:

```powershell
python -m unittest tests.test_chapter_pipeline -v
```

Expected: 全部 `OK`。

- [ ] **Step 5：提交点**

```powershell
git add src/chapter_pipeline.py tests/test_chapter_pipeline.py
git commit -m "feat: commit serial chapters with bounded repair"
```

---

### Task 13：15/30/45/60检查点、级联重建和样稿根因

**Files:**

- Create: `src/checkpoint_pipeline.py`
- Create: `tests/test_checkpoint_pipeline.py`

- [ ] **Step 1：写检查点测试**

覆盖：

1. 15、30、45执行分幕检查，60只执行全书检查，不叠加分幕修复额度。
2. 轻量复核点只诊断局部风险，不自动获得重型修复额度。
3. 每个强制检查点最多一次修复。
4. architect只生成最小改动计划和受影响章节集合，不写最终正文。
5. writer按章节时间顺序重写。
6. 修复章每章最多一轮，使用新的独立双审上下文。
7. 任一修复章复核失败则整个检查点失败。
8. 从最早回改章K开始回滚事实库到K-1，重建交接单和事实变化。
9. K+1到当前检查点所有未重写章重新双审。
10. 新发现受影响章加入闭包并继续向后，直到无新增。
11. 依赖闭包不增加检查点修复额度。
12. `affected_chapters` 包含1—3章时立即判定“样稿根因”，不得重写。
13. 样稿根因失败只能以新配置、新运行ID从人工关口二重新运行。
14. 普通全书复核失败允许新配置从全书架构阶段二次规划，复用卖点卡和人工决定。
15. utility漂移回滚触及锁定样稿时同样走样稿根因路径。
16. 第60章检查阅读承诺、人物弧、因果、伏笔、文风漂移、红线、章节数、有效字符和格式。
17. 一次全书修复后仍失败，不生成正式成书标记。

- [ ] **Step 2：确认失败**

Run:

```powershell
python -m unittest tests.test_checkpoint_pipeline -v
```

Expected: 缺少检查点流程。

- [ ] **Step 3：实现修复闭包**

公开接口：

```text
CheckpointPipeline.should_run(chapter_no, light_review_points)
CheckpointPipeline.run_arc_checkpoint(chapter_no)
CheckpointPipeline.run_book_checkpoint()
CheckpointPipeline.repair_once(decision)
CheckpointPipeline.compute_dependency_closure(repair_plan, boundary)
CheckpointPipeline.rebuild_from(earliest_chapter, boundary)
CheckpointPipeline.handle_sample_root_failure(reason)
```

修复计划必须包含：

```text
scope
root_cause
earliest_affected_chapter
affected_chapters
contract_revisions
fact_corrections
replay_boundary
sample_root_cause
```

- [ ] **Step 4：成书门模块验证**

Run:

```powershell
python -m unittest tests.test_fact_store tests.test_context_builder tests.test_quality_pipeline tests.test_chapter_pipeline tests.test_checkpoint_pipeline -v
```

Expected: 全部 `OK`。

- [ ] **Step 5：提交点**

```powershell
git add src/checkpoint_pipeline.py tests/test_checkpoint_pipeline.py
git commit -m "feat: repair checkpoints with dependency closure"
```

---

## Phase D：编排、交付和外部验收

### Task 14：替换旧引擎、CLI、断点续传和六类交付

**Files:**

- Modify: `src/engine.py`
- Modify: `src/main.py`
- Create: `tests/test_engine_integration.py`
- Delete: `src/agents.py`

- [ ] **Step 1：写假模型端到端测试**

使用 `FakeRouter` 固定跑60章，覆盖：

1. 首次运行完成原著、卖点卡和三个立项后停在关口一。
2. 提交合法决定后恢复，完成两套合格样稿后停在关口二。
3. 选择胜出样稿后恢复，锁定1—3章、建立60章架构、生成4—60章。
4. 第15、30、45、60章检查点各执行一次。
5. 运行结束恰有60个定稿章节，第1—3章正文哈希与锁定时相同。
6. 人工决定从哈希链恢复，不重复询问。
7. 在第20章提交后模拟进程中断，恢复从第21章开始。
8. 未提交暂存被清理，已提交章不重复调用模型。
9. 第10章创作修订耗尽后 `blocked`，第11章不生成。
10. 技术故障进入 `paused`，探测恢复后从同一任务继续。
11. 暂停边界或成本边界超限后 `blocked`。
12. 关键模型身份漂移暂停正式运行并标记当前验收轮次失效。
13. utility确认漂移后按字段消费记录确定性回滚；人工材料变化时使原决定失效并重新匿名关口。
14. 成功运行输出六类交付；失败运行只有失败报告和中间工件，不生成正式成书。
15. 输出目录与另一实验隔离。

- [ ] **Step 2：确认旧引擎失败**

Run:

```powershell
python -m unittest tests.test_engine_integration -v
```

Expected: 旧 `RewriteEngine` 不支持新状态与依赖注入。

- [ ] **Step 3：实现单一调度器**

阶段固定为：

```text
source_analysis
proposal_generation
proposal_selection
candidate_generation
sample_selection
full_architecture
chapter_production
book_checkpoint
packaging
complete
```

`RewriteEngine` 只负责阶段推进、恢复和异常转态，不复制各pipeline内部规则。

CLI使用子命令：

```powershell
python src/main.py run --config config.090-candidate.yaml
python src/main.py decide-proposals --config config.090-candidate.yaml --decision decisions/proposal-selection.json
python src/main.py decide-sample --config config.090-candidate.yaml --decision decisions/sample-selection.json
python src/main.py resume --config config.090-candidate.yaml
python src/main.py terminate --config config.090-candidate.yaml --reason "operator requested termination"
python src/main.py resolve-drift --config config.090-candidate.yaml --profile writer --resolution confirmed --evidence reports/writer-drift-evidence.json
python src/main.py inspect --config config.090-candidate.yaml
```

删除运行时 `--chapters`、`--model`、`--api-key`、`--base-url` 覆盖。API Key只从配置声明的环境变量读取。

- [ ] **Step 4：实现成功和失败打包**

成功输出文件名固定为：

```text
成书.md
核心卖点卡.md
全书大纲.md
人物设定.md
内部质检报告.md
创作记录.md
```

内部质检报告必须包含：

- 章节有效字符数。
- 长度例外及密度理由。
- 首次通过率。
- 章节、分幕、全书返工。
- 红线检查。
- 全书有效字符合计与100000硬上限结果。

创作记录必须包含任务结果、人工决定、返工原因、版本变化、模型切换、暂停恢复和失败信息，不保存隐藏推理。

失败输出 `失败报告.md`，包含已完成正文、阻断问题、最早错误章、已尝试修复、配置快照和建议调整项；不得创建 `成书.md`。

- [ ] **Step 5：删除旧Agent流程**

先执行：

```powershell
rg -n "from agents|import agents|AnalystAgent|PlannerAgent|WriterAgent|EditorAgent" src tests
```

Expected: 无新流程引用。随后删除 `src/agents.py`，不保留双轨兼容层。

- [ ] **Step 6：验证**

Run:

```powershell
python -m unittest tests.test_engine_integration -v
```

Expected: 全部 `OK`，无网络调用，60章和四个检查点计数准确。

- [ ] **Step 7：提交点**

```powershell
git add src/engine.py src/main.py tests/test_engine_integration.py
git rm src/agents.py
git commit -m "feat: orchestrate the frozen editorial workflow"
```

---

### Task 15：外部ChatGPT评分包、结果校验和50本验收数学

**Files:**

- Create: `src/evaluation_pipeline.py`
- Create: `tests/test_evaluation_pipeline.py`
- Create: `docs/evaluation-protocol.md`

- [ ] **Step 1：写评分协议测试**

覆盖：

1. 评分配置与创作配置分离。
2. 协议必须固定通道、评委模型精确版本、采样参数、分段字符数、分段数、过程提示和响应schema。
3. 冻结前容量预检必须容纳100000有效字符、固定指令和输出余量。
4. 评分前再次容量预检；失败时禁止摘要、删章或截断。
5. 投喂清单恰有60章，章节号、内容哈希、边界和顺序完整。
6. 缺章、乱序、截断、接收失败或哈希不一致使整会话无效。
7. 响应必须是0—100整数总分、四镜简评和红线判定的固定结构。
8. 拒评或schema错误整会话重投，最多3次。
9. 每本书三次独立会话，取中位数并记录极差。
10. 三次极差大于3时先导协议失败。
11. 3—5本锚定作品中位数排序必须与预标注一致，相邻档差至少3。
12. 评委模型版本变化使当前评分轮全部作废，并要求50本重评；不触发正文重生成。
13. 创作配置变化使正式验收创作轮整体作废。
14. 正式门槛为全部50本：至少45本不低于90，其余不低于85。
15. 10本验证集至少9本不低于90，其余不低于85。
16. 任一本低于85、总体90分数量数学不可达或验证集门槛不可达时立即得出正式轮失败。
17. 操作者选择继续时，后续结果标记 `diagnostic_only`，不能回填正式结论。
18. `blocked` 且无正式成书按未达标计入固定分母。
19. 验证集每本只允许一个正式运行ID，技术续传不创建新ID。
20. 正式50本只能绑定同一份冻结创作基线；逐书只允许输入路径、实验ID、工作目录和输出目录不同。
21. A/B评分除数字结果外必须保存ChatGPT对匿名版本的明确偏好；缺少偏好时该次比较不完整。

- [ ] **Step 2：确认失败**

Run:

```powershell
python -m unittest tests.test_evaluation_pipeline -v
```

Expected: 缺少评分流程。

- [ ] **Step 3：实现传输无关的评分核心**

公开接口：

```text
EvaluationProtocol.freeze(candidate, capacity_probe)
EvaluationPipeline.build_feed_manifest(book_path, protocol)
EvaluationPipeline.export_session_packet(book_id, session_no)
EvaluationPipeline.validate_received_manifest(manifest)
EvaluationPipeline.import_session_response(book_id, session_no, response)
EvaluationPipeline.finalize_book_score(book_id)
AcceptanceRound.record_book_result(result)
AcceptanceRound.can_still_pass()
AcceptanceRound.finalize()
AcceptanceRound.invalidate_generation_round(reason)
AcceptanceRound.invalidate_scoring_round(reason)
```

一期不同时维护两套自动传输。冻结时选择：

- ChatGPT API：适配器自动投喂和收取结构化响应。
- ChatGPT对话界面：工具导出固定会话包并导入原始响应与接收清单。

无论通道，分段、提示词、响应校验和三会话统计共用同一核心。通道尚未实测前只提交协议schema和测试夹具，不伪造正式评委版本；正式协议文件在Task 16先导校准后冻结。

- [ ] **Step 4：编写协议文档**

`docs/evaluation-protocol.md` 明确：

- 一票、四镜、红线的固定评分提示。
- 只提供匿名成书。
- 60章固定顺序与容量预检。
- 三个全新独立会话。
- 无效响应整会话重投上限。
- 中位数、极差、锚定和版本变更规则。
- 50本及验证集门槛。
- 评分配置变更与创作配置变更的不同失效范围。

- [ ] **Step 5：验证**

Run:

```powershell
python -m unittest tests.test_evaluation_pipeline -v
```

Expected: 全部 `OK`。

- [ ] **Step 6：提交点**

```powershell
git add src/evaluation_pipeline.py tests/test_evaluation_pipeline.py docs/evaluation-protocol.md
git commit -m "feat: add external scoring and acceptance rules"
```

---

### Task 16：先导验证、正式冻结、文档迁移和全量核验

**Files:**

- Modify: `src/evaluation_pipeline.py`
- Modify: `tests/test_evaluation_pipeline.py`
- Modify: `README.md`
- Modify: `docs/architecture.md`
- Modify: `config.example.yaml`
- Create during scoring calibration: `evaluation.090-candidate.yaml`
- Create after successful pilot: `config.090-baseline.yaml`
- Create after scoring calibration: `evaluation.090-baseline.yaml`

- [ ] **Step 1：实现先导判据**

新增测试和实现：

1. 先导固定从开发集按题材分层选5本。
2. 四个关键档位身份能力全部通过，不允许 `none`。
3. 评委稳定性：每本三评极差不大于3；锚定排序一致且相邻档差至少3。
4. 章节质检可加总性：5本中有2本及以上出现外部指出、全书质检漏检的宏观缺陷时失败。
5. 正文模型可达性：锁定writer在2—3个正文模型样稿PK中胜出，且至少1本先导书达到90。
6. 事实库承载力：后30章独立连续性缺陷率不超过前30章1.5倍；前30章为0时，后30章合计不超过5条。
7. 独立连续性审计读取完整成书正文与事实库终态，使用独立上下文和提示词；逐章检查器结果只作对照。
8. 任一假设失败时不生成正式基线，先修改对应架构并重跑先导。
9. A/B活动清单每轮只允许一个主要变量，正文模型比较最多使用5本先导子集，并按“writer → architect → 审查组合 → 温度/上下文”顺序记录。
10. 正文模型变化必须创建新配置和新运行ID，从样稿盲选流程重新执行，不能继承旧正文。

- [ ] **Step 2：实现冻结命令**

CLI增加：

```powershell
python src/main.py freeze-config --candidate config.090-candidate.yaml --pilot-report reports/pilot-report.json --output config.090-baseline.yaml
python src/main.py freeze-evaluation --candidate evaluation.090-candidate.yaml --calibration-report reports/evaluation-calibration.json --output evaluation.090-baseline.yaml
```

冻结命令必须：

- 校验先导结论全部通过。
- 写入精确模型身份、内容哈希和冻结时间。
- 绑定题材公约注册表和50本清单哈希。
- 把40本开发集和10本验证集身份写入数据集清单。
- 拒绝验证集参与过调参、样稿比较或协议修订的清单。
- 校验全期预算至少覆盖两轮完整50本创作、评分和一次评委基线重建的重评成本。
- 生成只读建议，但不依赖文件只读属性作为安全边界；运行仍以内容哈希校验。

- [ ] **Step 3：更新README和架构文档**

README必须说明：

- 系统只继承核心卖点。
- 固定60章与软长度参考带。
- 两个人工盲选关口及决定文件。
- `paused` 自动恢复和 `blocked` 失败语义。
- 候选配置、先导、冻结基线和正式验收的区别。
- 六类成功交付与失败报告。
- 外部ChatGPT评分不是运行时创作反馈。

架构文档必须与实际模块、状态、哈希链、章节事务和恢复协议一致，删除旧五阶段共享客户端描述。

- [ ] **Step 4：运行全部自动测试**

Run:

```powershell
python -m unittest discover -s tests -v
```

Expected: 全部 `OK`，无真实网络请求。

- [ ] **Step 5：运行编译检查**

Run:

```powershell
python -m compileall src tests
```

Expected: 所有模块编译成功。

- [ ] **Step 6：运行静态约束扫描**

Run:

```powershell
rg -n "context_window_chapters|recent_chapters:\s*4|writer:.*fallback|内部最终评分|weighted_score|from agents|import agents" src config.090-candidate.yaml config.example.yaml README.md docs
rg -n -P "total_chapters:\s*(?!60(?:\D|$))" src config.090-candidate.yaml config.example.yaml README.md docs
```

Expected: 两条命令均无输出，不出现旧四章窗口、可变章节数、正文备用、内部数字评分或旧Agent入口。拒绝测试中的反例不纳入本次生产文件扫描。

- [ ] **Step 7：运行候选配置冒烟测试**

Run:

```powershell
python -c "import sys; sys.path.insert(0, 'src'); from configuration import load_rewrite_config; c=load_rewrite_config('config.090-candidate.yaml'); print(c.run_mode, c.book.total_chapters, c.context.default_recent_chapters, c.profiles['writer'].fallbacks)"
```

Expected:

```text
pilot 60 2 []
```

- [ ] **Step 8：执行真实先导后冻结**

这一步需要有效API凭据、5本已登记开发集、3—5本评分锚定作品和已确定的ChatGPT评分通道。按Task 16判据执行，只有报告全部通过才生成：

```text
config.090-baseline.yaml
evaluation.090-baseline.yaml
```

如果真实先导尚未运行，代码实现可以完成，但一期基线不得宣称已冻结，正式50本验收不得启动。

- [ ] **Step 9：提交点**

```powershell
git add README.md docs/architecture.md config.example.yaml src/evaluation_pipeline.py tests/test_evaluation_pipeline.py
git commit -m "docs: finalize pilot and formal acceptance workflow"
```

真实先导通过后另行提交冻结文件：

```powershell
git add config.090-baseline.yaml evaluation.090-baseline.yaml
git commit -m "chore: freeze phase one editorial baselines"
```

---

## 任务依赖与并行边界

严格依赖：

```text
Task 1 → Task 2 → Task 3 → Task 4 → Task 5
Task 5 → Task 6 → Task 7 → Task 8
Task 3 + Task 8 → Task 9 → Task 10
Task 2 + Task 4 + Task 5 → Task 11
Task 9 + Task 10 + Task 11 → Task 12 → Task 13 → Task 14
Task 14 → Task 15 → Task 16
```

可由不同子代理并行的工作：

- Task 3存储与Task 4模型路由，在Task 1—2完成后并行。
- Task 10上下文与Task 11质量流程，在Task 2、4、5、9的共享接口冻结后并行。
- Task 15评分核心可在Task 14集成测试期间独立开发，但正式冻结仍依赖Task 14产出的完整成书。

禁止并行修改的共享文件：

- `src/engine.py`
- `src/main.py`
- `src/configuration.py`
- `src/schemas.py`

子代理修改这些文件前必须由主执行者分配唯一所有权。

## 每个Task的完成定义

一个Task只有同时满足以下条件才可标记完成：

1. 先看到新增测试按预期失败。
2. 实现后目标测试通过。
3. 相关既有测试通过。
4. 没有真实网络调用混入单元测试。
5. 没有跳过、预期失败或空断言测试。
6. 工件名称、状态枚举和配置字段与Task 1—2统一。
7. 变更未引入一期范围外组件。
8. Git存在时完成单一职责提交；Git不存在时记录验证结果并继续。

## 计划自检

### 规格覆盖

| 冻结规格 | 实施Task |
|---|---|
| 目标、60章、60000—100000、允许失败 | 1、2、11、12、14 |
| 原著完整阅读、分层归并、源覆盖清单 | 6 |
| 三立项与人工关口一全部拒绝/补位 | 7 |
| 两候选、串行前三章、人工关口二、样稿锁定 | 8 |
| 60章架构和章节契约版本 | 2、8 |
| 动态1—3章、声音样本、6000—9000字符 | 10 |
| 临时交接单、事实变化、原子提交 | 2、3、9、12 |
| 一票、四镜、红线、题材公约、长度例外 | 1、11 |
| 两轮章节修订与固定模型职责 | 4、11、12 |
| 15/30/45/60、级联重建、依赖闭包 | 13 |
| 样稿根因和二次规划边界 | 13、14 |
| 五档模型、参数、writer锁定、备用模型 | 1、4 |
| 指纹能力、逐响应核验、utility漂移回滚 | 1、3、4、9、14 |
| 并发允许项与正文串行 | 5、6、7、8、11、12 |
| immutable root、hash chain、resume校验 | 3、14 |
| paused自动探测、三重边界、成本止损 | 1、4、5、14 |
| A/B隔离和单变量规则 | 1、14、16 |
| 外部ChatGPT三评中位数和固定协议 | 15 |
| 5本先导四假设与身份验证 | 16 |
| 40/10、45/50、9/10、数学止损 | 15、16 |
| 六类交付与失败报告 | 14 |

### 占位与过度设计检查

- 计划不要求实现平台反馈、分布式队列、向量库或动态Agent。
- 事实库使用版本化JSON工件，不引入数据库。
- 哈希链、章节事务和模型身份分别只保留一个实现入口。
- 外部评分只在冻结时选择一种传输通道，不长期维护双实现。
- 正式模型身份和评委版本不伪造；必须由真实先导探测后冻结。
- 计划中没有将未实现功能留作延后补齐的生产路径。

### 首次可用里程碑

- Task 5后：可信运行底座。
- Task 8后：可人工完成两次盲选并锁定样稿。
- Task 14后：假模型下可完整生产60章和六类交付。
- Task 16真实先导通过后：才具备冻结一期正式验收基线的资格。
